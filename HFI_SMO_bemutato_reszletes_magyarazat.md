# Teljes fluxustérképre épülő hibrid (HFI + SMO) szenzor nélküli helyzetbecslő — Részletes elméleti, algoritmikus és próbapadi bemutató

**Dátum:** 2026. 11. 10.  
**Kódállapot:** Véglegesített beágyazott ECU-szoftver (`EPS_AuC_MSW_mainline/src`, közvetlen $\alpha\beta$ feszültséginjektálás, $q$-tengelyi nyeregpont-kiléptetés, dinamikus irányváltási PLL-erősítés, forgórendszerbeli SMO áramderivált-csillapítás és átadási vivőkioltás)  
**Célhardver:** Infineon AURIX TriCore TC36x ($300\ \text{MHz}$, AUTOSAR CDD, $T_s = 100\ \mu\text{s}$ gyors megszakítás, $1024\ \text{B}$ MPU-védett veremkeret)  
**Vizsgált motor:** $24\ \text{V}$-os haszongépjármű villamos szervokormány (EPS) hajtás, $p = 4$ póluspárú, 12 állórészhornyú (24 tekercsoldalas), két független háromfázisú tekercsrendszerű (`H1`, `H2`) belső állandómágneses szinkronmotor (IPMSM).

---

## 0. Ötperces előadói vezérfonal

Ha a bemutatón röviden, képletek nélkül kell összefoglalni, hogyan működik a rendszer elejétől a végéig, az alábbi **két kulcsgondolatot** érdemes először felvázolni:

### A) Mit mér a két ág, és miből korrigál?
A hagyományos algoritmusok a mért áramból vagy feszültségből próbálnak közvetlenül (`atan2`-vel) szöget számolni, ami terhelt IPMSM-en szögeltolást okozhat, mert a telítődés és a kereszttelítődés ($L_{dq} \ne 0$) elforgatja az ellipszist és az indukált feszültséget.
Ezzel szemben a mi architektúránkban **a HFI és az SMO pontosan ugyanazt a 4 lépéses logikai sémát követi**:

| Lépés | Kis sebességű ág: **HFI (`< 400 RPM`)** | Nagy sebességű ág: **SMO (`>= 400 RPM`)** |
|:---|:---|:---|
| **1. Mit mérünk / rekonstruálunk a motorból?** | A $2{,}5\ \text{kHz}$-es forgó vivőre adott **nagyfrekvenciás áramválaszt ($\mathbf m$)** emeljük ki egy 4-pontos harmadik differencia FIR-szűrővel. | A **teljes nem-ohmos (induktív + forgási) állórész-feszültséget ($\mathbf v_{\mathrm{obs}}$)** rekonstruáljuk egy implicit Super-Twisting árammegfigyelővel. |
| **2. Mit kérdezünk a keresőtáblás (LUT) modelltől?** | *„Mekkora $\mathbf p_-$ és $\mathbf p_+$ vivőáram-választ adna a motor a $\theta_0 - 5^\circ$ és $\theta_0 + 5^\circ$ szögjelölteken?”* (Kalibrált $\mathbf L_{\mathrm{mean}}$ + közös középponti 6. harmonikus). | *„Mekkora $\mathbf v(\theta_c)$ és $\mathbf v(\theta_c \pm 0{,}33^\circ)$ nem-ohmos feszültséget adna a motor a középszögön és a $\pm 0{,}33^\circ$ jelölteken?”* (Átlagos LUT + $0{,}25$-ös $\dot{\mathbf i}_{dq}$ csillapítás). |
| **3. Hogyan képezzük a szöghibát és a kapuzást?** | Skálafüggetlen LS-illesztési költséget ($J_-, J_+$) számolunk a két jelöltre: a hibajel a költségkülönbség ($e_0 = \frac{J_- - J_+}{2\delta}$), amelyet az $S > 0{,}12\ \text{rad}^{-1}$ érzékenységi kapu véd. | A feszültségeltérést ($\mathbf r = \mathbf v_{\mathrm{obs}} - \mathbf v(\theta_c)$) rávetítjük a két jelöltből számított $\mathbf s = \frac{\mathbf v_+ - \mathbf v_-}{2\delta_s}$ szögérzékenységi vektorra ($e = \frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2}$), amelyet az $\|\mathbf s\| > 0{,}1\ \text{V/rad}$ kapu véd. |
| **4. Hogyan frissítjük a szöget és sebességet?** | **Harmadrendű (Type-3) PLL** (befogó/követő erősítésekkel és dinamikus irányváltási erősítésnöveléssel) + induláskor 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ pólusteszt. | **PI-PLL** ($\pm 10^\circ$ bemeneti telítéssel és $6000\ \text{min}^{-1}$ anti-winduppal), ahol a tiszta integrátorállapot ($v^+$) adja a publikált sebességet. |

### B) Mi történik időrendben, amikor a vezető elfordítja a kormányt $0\ \text{min}^{-1}$-ről $4000\ \text{min}^{-1}$-ig?
1. **`t = 0 ms` — Bekapcsolás álló helyzetben (`OFF -> DQ_CONTROL`):**
   - A megfigyelő fizikai szögszenzor-olvasás nélkül **`(0 rad, 0 rad/s)` kezdőállapotból** indul (`STARTUP -> HFI_START`).
   - Amíg a mágneses pólus nincs megerősítve (`!IsTorqueAllowed`), a szabályozó **$\mathbf i_{\mathrm{ref}} = \mathbf 0$** áramreferenciát és **$\omega_{\mathrm{ctrl}} = 0$** előrecsatolást kap (így a motor garantáltan nem ránthat hibás irányba).
2. **`t = 0 .. ~10 ms` — HFI tengelybefogás és $q$-tengelyi nyeregpont-kiléptetés (`Locking = 1`):**
   - Elindul a $2{,}5\ \text{kHz}$-es ($5\ \text{V}$-os) $\alpha\beta$ forgó feszültségvivő (az első 2 lépésben fél amplitúdóval, $2{,}5\ \text{V}$-tal, hogy ne legyen DC áramlökés).
   - Ha a rotor véletlenül $\pm 90^\circ$-ra ($q$-tengelyre, nyeregpontba) áll a $0\ \text{rad}$ kezdőszögtől, az átlagköltség magas ($\frac{1}{2}(J_-+J_+) > 3{,}5\,J_{\mathrm{lock}}$): a PLL azonnal **$\pm 45^\circ$-ot ugrik** a jobb jelölt felé, így nem ragad be a nyeregpontba.
   - A magas erősítésű (`LockingPGain = 400`, `LockingIGain = 35000`) PLL $\sim 8\ldots 10\ \text{ms}$ alatt rááll a mágneses $d$-tengelyre, és 20 hibamentes ciklus ($2\ \text{ms}$) után átvált követő módba (`Locking: 1 -> 0`). Ebben a pillanatban **lenullázzuk a behúzás alatt felhúzott sebesség- és gyorsulásintegrátort ($v=0, a=0$)**, hogy ne lőjön túl a szög!
3. **`t = ~10 .. ~12,5 ms` — 16 ciklusos ($1{,}6\ \text{ms}$) bipoláris $\pm\hat d$ pólusazonosítás:**
   - Most már a $d$-tengelyen vagyunk, de még nem tudjuk, hogy az északi ($\theta_e$) vagy a déli ($\theta_e + 180^\circ$) póluson.
   - A szoftver egy 16 ciklusos ($+4\text{ ciklus } +1{,}75\ \text{V} \to 8\text{ ciklus } -1{,}75\ \text{V} \to +4\text{ ciklus } +1{,}75\ \text{V}$, nulla átlagú) $d$-irányú feszültségimpulzust ad a vivőre.
   - Ha az északi póluson vagyunk, a $+d$ impulzus telíti a vasat $\Rightarrow$ csökken az $L_{dd}$ $\Rightarrow$ megnő a vivőáram energiája ($E_{+d} > E_{-d}$). Ha a déli póluson vagyunk, $E_{+d} < E_{-d}$ ($h < -0{,}004\,b$), és az algoritmus egyetlen lépésben **$+180^\circ$-ot fordít a szögön**.
   - Beáll a `PoleConfirmed = TRUE` (`MainState = 3 = HFI`), és ~**$12{,}5\ \text{ms}$** után felszabadul a nyomatékkérés!
4. **`0 .. 400 RPM` — Zárt hurkú HFI üzem és párhuzamos SMO-előtöltés (`BEMF_Track`):**
   - A PI áramszabályozó a kétpontos FIR fésűszűrővel ($\frac{1}{2}(\mathbf i_0 + \mathbf i_2)$) megtisztított áramot szabályozza.
   - A HFI minden $100\ \mu\text{s}$-ban követi a szalienciát (a közös középponti 6. harmonikus korrekcióval és dinamikus irányváltási erősítésnöveléssel), miközben a háttérben $0$ LUT-hívással, a 4-mintás vivőmentes átlagból ($\bar{\mathbf u} - R_s\bar{\mathbf i}$, $1{,}5\omega T_s$ Cayley-előforgatással) folyamatosan előtölti az inaktív SMO állapotát.
5. **`>= 400 RPM` — Lökésmentes átváltás SMO-ra (`HFI -> BEMF`, `400 .. 4000 RPM`):**
   - $400\ \text{min}^{-1}$ elérésekor a HFI-vivő leáll. Az első SMO-cikluson egy **két félperiódusos ($2{,}5\ \text{kHz}$-es) vivőkioltó átlagolás** kiszűri az előzménytárban maradt utolsó HFI-impulzust, így az átváltási szöglökés mediánja mindössze **$0{,}04\ldots 0{,}11^\circ$**!
   - Az SMO normatartó **Cayley-forgatással** vezeti a Super-Twisting integrátort, így $\pm 4000\ \text{min}^{-1}$-en is $0^\circ$ körül ($\text{RMS} \approx 1{,}0^\circ$) tartja a szöghibát.
6. **`< 300 RPM` — Visszaváltás HFI-re 8 ciklusos (`0,8 ms`) előtöltéssel (`BEMF -> TRANS -> HFI`):**
   - Lassításkor $300\ \text{min}^{-1}$ alatt visszakapcsol a $2{,}5\ \text{kHz}$-es vivő: 8 ciklusig ($0{,}8\ \text{ms}$, `TRANS`) a szög az utolsó ismert sebességgel ($\theta + \omega T_s$) halad előre, amíg az áram/feszültség FIFO-k és a 4-mintás válaszpuffer feltöltődnek tiszta vivőmintákkal, majd a 9. cikluson lökésmentesen ($0{,}02\ldots 0{,}07^\circ$ lépéssel) visszaveszi az irányítást a HFI.

---

## 1. Mérnöki kontextus és alapgondolat: Miért van szükség teljes fluxustérképes hibrid becslőre?

### 1.1. A fizikai alaphelyzet az EPS-hajtásban
A mezőorientált szabályozás (FOC) az állórész háromfázisú áramait és feszültségeit a forgórésszel együtt forgó $dq$ koordináta-rendszerben szabályozza. Ha a becsült villamos szög $\Delta\theta = \hat\theta_e - \theta_e$ hibával tér el a valódi rotorhelyzettől, a szabályozó által előírt nyomatékképző $i_q^*$ áramnak csak $\cos\Delta\theta$-szorosa marad a valódi $q$ tengelyen, míg $\sin\Delta\theta$-szorosa átkerül a $d$ tengelyre. Nagy terhelésen ($25\ \text{N}\,\text{m}$, ahol már jelentős negatív $i_d^* \approx -104\ \text{A}$ mezőgyengítő/reluktanciaáram is folyik) a pozitív szöghiba tovább növeli a lemágnesező $-i_d$ áramot és meredeken rontja a nyomatékot.

Egyetlen fizikai jelenség sem alkalmas a rotorhelyzet becslésére a teljes $[0;\ \pm 4000\ \text{min}^{-1}]$ fordulatszám- és $[0;\ \pm 25\ \text{N}\,\text{m}]$ ($\lvert i_q\rvert \le 220\ \text{A}$) nyomatéktartományban:
1. **Álló helyzetben és kis fordulatszámon ($0\ldots 400\ \text{min}^{-1}$):** a forgási indukált feszültség ($\omega_e\boldsymbol\lambda^\perp$) nulla vagy az állórész-ellenállás ($R_s \approx 6{,}43\ \text{m}\Omega$, híd- és csatlakozási ellenállással $R_\Sigma \approx 7{,}82\ldots 8{,}0\ \text{m}\Omega$) és az inverter holtidő-hibájának zajszintje alá esik. Itt **nagyfrekvenciás feszültséginjektálással (HFI)** a forgórész mágneses anizotrópiáját (a differenciális induktivitás irányfüggését) kell letapogatni.
2. **Közepes és nagy fordulatszámon ($\ge 300\ldots 400\ \text{min}^{-1}$):** a forgási indukált feszültség már elegendően nagy jel–zaj viszonyt ad, a HFI-vivő pedig felesleges akusztikus zajt, veszteséget és feszültségtartalék-vesztést okozna. Itt egy injektálásmentes, **Super-Twisting csúszómód megfigyelő (SMO)** rekonstruálja a nem-ohmos feszültségvektort.

### 1.2. Milyen korlátai vannak a klasszikus skalár ($L_d, L_q = \text{konstans}$) modellnek ezen a motoron?
A hagyományos szakirodalmi HFI és EEMF-SMO algoritmusok feltételezik, hogy a $d$ és $q$ tengelyű induktivitások állandók ($L_d < L_q$) és nincs kereszttelítődés ($L_{dq} = 0$). A vizsgált kompakt EPS IPMSM-ben azonban a 24 V-os feszültségkorlát miatt a $25\ \text{N}\,\text{m}$ csúcsnyomatékhoz $>200\ \text{A}$ fázisáram tartozik, ami szélsőséges mágneses telítődést okoz:
- **Főfluxus-telítődés és szaliencia-inverzió:** terheletlenül ($i_d=0,\ i_q=0\ \text{A}$) $L_{dd} = 46{,}66\ \mu\text{H}$ és $L_{qq} = 84{,}13\ \mu\text{H}$ ($L_{dd} < L_{qq}$). Már közepes és nagy nyomatékkérésnél ($i_d=0,\ i_q=140\ \text{A}$) a $q$-tengelyű vasmag annyira telítődik, hogy $L_{dd} = 52{,}73\ \mu\text{H}$ és $L_{qq} = 41{,}32\ \mu\text{H}$ lesz, vagyis **$L_{dd} > L_{qq}$: a diagonális szaliencia előjelet vált!** Egy klasszikus diagonális HFI-detektor ($k_{\mathrm{diag}} \propto L_q - L_d$) az izotróp átmenetben ($L_{dd} \approx L_{qq}$) megvakul, felette pedig $90^\circ$-kal hibás tengelyre ($q$-tengelyre) zár rá.
- **Erős kereszttelítődés ($L_{dq} = L_{qd} \ne 0$):** $i_q = 140\ \text{A}$-nél a keresztinduktivitás $L_{dq} = L_{qd} = -20{,}17\ \mu\text{H}$, ami a minimális induktivitás főtengelyét körülbelül **$33^\circ$-kal elforgatja** a geometriai $d$-tengelyhez képest.
- **Térbeli horony-felharmonikusok ($6\theta_e$):** a 12 állórészhorony (24 tekercsoldal) és a 8 pólus ($p=4$) kölcsönhatása villamos periódusonként 6 horonyperiódust eredményez. Ez a forgó $dq$ keretben erős **hatodik rendű ($6\theta_e$) fluxus- és induktivitás-hullámzást** kelt, ami kompenzáció nélkül $6\ldots 9^\circ$ amplitúdójú ($12\ldots 18^\circ$ csúcs–csúcs) szöghibát okoz kis fordulatszámon.
- **Zárt hurkú pozitív visszacsatolás nagy terhelésen:** $25\ \text{N}\,\text{m}$-nél ($i_d^* \approx -104\ \text{A},\ i_q^* \approx 182{,}5\ \text{A}$) a szöghiba által elforgatott áramvektor tovább tolja a fizikai szalienciatengelyt ugyanabban az irányban, ami $\approx 2{,}1\times$-es zárt hurkú szöghiba-erősítést eredményez, ha a megfigyelő nem a valódi $2\times 2$-es differenciális induktivitásmátrixot használja.

**A megoldás alapelve:** Mind a kis sebességű HFI-prediktort, mind a nagy sebességű Super-Twisting SMO-t közvetlenül a motoron (6. fejezet, automatikus paraméterazonosítással) kimért, **$18 \times 27$ rácspontos, kétdimenziós $(i_d, i_q)$ fluxus- és differenciális induktivitás-keresőtáblákra (LUT)** építjük fel, közös nyolcállapotú koordinátorral és ciklusszinkron előtöltéssel.

![A teljes fluxustérképes hibrid HFI és SMO architektúra jelútja](<abrak/figures/chapter8/fig_8_1_full_lut_architecture.png>)

*1. ábra: A teljes fluxustérképre épülő hibrid HFI + Super-Twisting SMO helyzetbecslő jelútja, a közvetlen $\alpha\beta$ feszültséginjektálással (`Emotor_Sensorless_Main_Inject`), a kéttekercselésű (`H1`/`H2`) cikluskezdeti pillanatképpel és az $1024\ \text{B}$-os MPU-veremkereten belüli $240\ \text{B}$ / $224\ \text{B}$ statikus veremfelhasználással.*

![Az ECU átlagos differenciális induktivitás-térképei](<abrak/figures/chapter6/fig_6_differential_inductance.png>)

*2. ábra: A motoron azonosított $18\times 27$-es átlagos differenciális induktivitás-térképek ($L_{dd}, L_{dq}, L_{qd}, L_{qq}$): jól látható a $q$-tengelyi főfluxus-telítődés ($L_{qq}$ meredek esése és az $L_{dd} > L_{qq}$ szaliencia-inverzió nagy $i_q$-nál), valamint az erős $L_{dq} \approx -20\ \mu\text{H}$ kereszttelítődés.*

---

## 2. Áttekintés: Mi változott a legutóbbi ECU-kódban és miért?

A diplomamunka korábbi fejezetváltozata óta az ECU C-kód (`src/SWCs/CDD_EMotorControl/Sensorless/`) több lényeges egyszerűsítésen és próbapadi optimalizáción esett át:

| # | Modul | Korábbi megoldás / Probléma | Új ECU-megoldás (`2026-11-10`) | Műszaki hatás a próbapadon |
|:---:|:---|:---|:---|:---|
| **1.** | **Main / Feszültségút** (`sensorless_main.c`, `emotor_control.c`) | A HFI-vivőt $dq$-ban adtuk hozzá, majd az SVPWM után a korlátozott PWM kitöltési tényezőkből és egy közelítő `FastTanh` holtidő-levonásból (`SetPWMVoltage`) számoltuk vissza az $\mathbf u_0$ kapocsfeszültséget. | **Közvetlen $\alpha\beta$ feszültséginjektálás (`Emotor_Sensorless_Main_Inject`):** a `DQvoltage` ($dq \to \alpha\beta$) után a HFI-vivő és az indulási $\pm\hat d$ impulzus közvetlenül az `*pVoltageAB` vektorra szummázódik (az `ABvoltage` és az `SVM` előtt), és a H1-en közvetlenül ez az `ABvoltage` íródik az `UaUbFifo[0]`-ba. | Megszűnt a `SetPWMVoltage` és a `FastTanh` közelítési hibája; az SVPWM már a vivővel növelt feszültséget kompenzálja a pontos `DTData` holtidő-táblával; kisebb CPU- és veremigény (`Main_Inject`: $0\ \text{B}$ verem). |
| **2.** | **Main / Indulási architektúra** (`sensorless_main.c`, `emotor_control.c`) | Három külön kapcsoló (`UseSensorAngle`, `HFI_Enabled`, `SMO_Enabled`); induláskor a kezdeti szöget a fizikai szenzorból vette át. | **Egyetlen `Sensorless_Enabled` főkapcsoló (alapértelmezetten `1`):** `OFF/ERROR -> DQ_CONTROL` belépéskor a megfigyelő fizikai szögszenzor nélkül `(0 rad, 0 rad/s)`-ról indul `STARTUP -> HFI_START` állapotba. A `SensorlessTorqueAllowed` kapu a 16 ciklusos pólusmegerősítésig (`PoleConfirmed`) $\mathbf i_{\mathrm{ref}}=\mathbf 0$-t és $\omega_{\mathrm{ctrl}}=0$-t kényszerít. | Valódi, szögszenzor-függés nélküli állóhelyzeti hidegindítás; nem épülhet fel hibás előjelű nyomaték vagy előrecsatolási feszültséglökés a pólusazonosítás lezárása előtt. |
| **3.** | **HFI / 6. harmonikus** (`sensorless_hfi.c`) | Egy közbenső egyszerűsítésnél a 6. harmonikust a $\theta_0\pm 5^\circ$-os jelöltáramokon ($\bar{\mathbf i}_{dq,\pm}$) értékelték ki. | **Közös középponti áramú és középszögű `CenterH6` (`HFI_LookupCandidateFlux`):** az átlagos tábla a jelölt saját $\bar{\mathbf i}_{dq,\pm}$ áramán, de a 6. harmonikus mindkét jelöltre **ugyanazon a középponti $(\bar{\mathbf i}_{dq,0}, 6\theta_0)$ ponton** értékelődik ki. | Megszűnt a $6\times$-os térbeli és áramgradiens-torzítás a két jelölt különbségében; $50\ \text{min}^{-1}$, $15\ldots 25\ \text{N}\,\text{m}$ alatt is stabil, előjelhelyes `PllError`. |
| **4.** | **HFI / Nyeregpont-kiléptetés** (`sensorless_hfi.c`) | Ha a rotor álló helyzetben $\Delta\theta_0 \approx \pm 90^\circ$-ra ($q$-tengelyre) állt a $0\ \text{rad}$ kezdőbecsléstől, a nyeregpont közelében a gradiens kicsi volt, így a behúzás $43\ldots 57\ \text{ms}$-ig elhúzódott. | **Kezdeti $q$-tengelyi nyeregpont-kiléptetés (`HFI_UpdatePLL`):** állóhelyzeti behúzás alatt (`Locking && !PoleConfirmed`), ha a 4-mintás átlagköltség $\frac{1}{2}(J_-+J_+) > 3{,}5\,J_{\mathrm{lock}}$ ($0{,}098$), a PLL egyszeri $\pm 45^\circ$-os szöglépést tesz az alacsonyabb költségű jelölt felé, nullázza az integrátorokat és újratölti az ablakot. | A $q$-tengelyi ($\pm 90^\circ$ körüli) behúzási idő **$48{,}9\ \text{ms}$-ról $13{,}8\ \text{ms}$-ra ($3{,}5\times$ gyorsabbra)** csökkent; mind a 35 kezdőszög-sorozatbeli indítás $10{,}6\ldots 16{,}9\ \text{ms}$ alatt zárol ($1{,}85^\circ$ beállt üresjárati RMS-sel)! |
| **5.** | **HFI / Behúzás lezárása és pólusteszt** (`sensorless_hfi.c`) | A nagy erősítésű (`LockingIGain = 35000`) kezdeti behúzás végén (`Locking: 1 -> 0`) az integrátorban maradt $\sim 42\ \text{rad/s}$ sebesség $+23{,}4^\circ$-os túllövést okozott a pólusteszt alatt. | **Kezdeti behúzás végi integrátor-nullázás és fázisszinkron:** amikor `!PoleConfirmed` mellett a `Locking` $1 \to 0$-ba vált, `Integrator = 0`, `AccelEstimate = 0`, valamint `InjectionStep = 0` és `ResponseIndex = 0` szinkronizálja a 16 ciklusos $\pm\hat d$ impulzust. Ha a $+d$ félperiódus bizonyítéka nem pozitív, az impulzus a vivő megszakítása nélkül újraindul. | A kezdeti túllövés $+23{,}4^\circ$-ról $\le 3{,}4^\circ$-ra esett vissza; **35/35 (`100%`) hibátlan északi pólusfelismerés** a kezdőszög-sorozaton (terheletlen beállt ablakon **$1{,}85^\circ$**, a $+10\ \text{N}\,\text{m}$-es lépcsővel együtt **$2{,}29^\circ$** RMS). |
| **6.** | **HFI / Dinamikus irányváltási erősítés és izotróp hiszterézis** (`sensorless_hfi.c`) | Gyors kormányzási irányváltásoknál a követési PLL-erősítés ($K_P=220, K_I=15000$) lemaradt; az $i_d\approx -66\ \text{A}, i_q\approx 151\ \text{A}$ izotróp völgyben 3 ciklusnyi `RECOVERY` visszalépés jelentkezett. | **Dinamikus irányváltási súly (`dynamicWeight`):** a szög-ekvivalens gyors hibamutató (`fastErrorSq`) alapján $w_{\mathrm{dyn}}\in[0;1]$ simán megemeli az erősítéseket ($K_P+80w_{\mathrm{dyn}}$, $K_I+30000w_{\mathrm{dyn}}$, $K_A(1+7w_{\mathrm{dyn}})$, $a_{\max}(1+3w_{\mathrm{dyn}})$). A `HFI_IsConverged` elfogadja a szűrt `FilteredSensitivity > S_min` feltételt is, és tranziens `Locking` alatt megtartja a `PoleConfirmed` zászlót. | A gyors vezetési ciklusokon (Parkolás $350^\circ/\text{s}$, Kitérő $540^\circ/\text{s}$) a megfelelő aktív profilablakokban a HFI szöghiba-RMS **$8{,}36^\circ \to 6{,}07^\circ$** (teljes ciklus: $5{,}05^\circ \to 4{,}06^\circ$), illetve **$13{,}57^\circ \to 10{,}95^\circ$** (teljes ciklus: $5{,}15^\circ \to 4{,}40^\circ$) értékre csökkent; **0 `RECOVERY` ciklus**! |
| **7.** | **SMO / Forgórendszerbeli $\dot{\mathbf i}_{dq}$ csillapítás** (`sensorless_bemf.c`) | A fázisdetektor 1-ciklusos $(\mathbf i_0-\mathbf i_1)/T_s$ áramderiváltja $6\times$-osan kiemelte a $6\theta_e$ és PWM áramhullámosságot ($\sim 54\,000\ \text{A/s}$ zaj); ha viszont az árammegfigyelőben is csillapítottuk, $25\ \text{N}\,\text{m}$-en megugrott a `SlidingIntegrator`. | **Szétválasztott deriváltkezelés:** a `BEMF_EvaluateMidpointModel` fázisdetektor-modelljében a forgórendszerbeli $\dot{\mathbf i}_{dq,\mathrm{phys}}$ deriváltat **$0{,}25$-ös tényezővel csillapítjuk**, miközben a `BEMF_SolveObserverStep` árammegfigyelő lépése (`EstimatedCurrentAB - currentSample`) **100%-ban csillapítatlan** marad! | Az SMO szöghiba csúcs–csúcs értéke $10\ldots 11^\circ$-kal, az SMO RMS a validációs mérésen **$3{,}73^\circ \to 2{,}96^\circ$-ra**, a vezetési ciklusokon **$4{,}12^\circ \to 3{,}80^\circ$-ra** javult, $25\ \text{N}\,\text{m}$ leoldás nélkül! |
| **8.** | **SMO / Átadási vivőkioltás és pergésmentesítés** (`sensorless_bemf.c`, `sensorless_main.c`) | HFI $\to$ SMO ($400\ \text{min}^{-1}$) váltáskor az utolsó $2{,}5\ \text{kHz}$-es HFI vivőimpulzus bekerült az SMO-ba; nagy terhelésen az `SMOMaxCorrection` ($\pm 10^\circ$) egy-egy ciklusos érintése `BEMF <-> BEMF_START` pergést okozott; $>1200\ \text{min}^{-1}$ feletti ugrás HFI-be kényszerített. | **HFI $\to$ SMO vivőkioltó szűrés:** az átadási cikluson az SMO két félperiódus átlagával ($\frac{1}{2}(\mathbf i_0+\mathbf i_2)$ és $\frac{1}{2}(\bar{\mathbf u}_{1,2}+\bar{\mathbf u}_{3,4})$) kiszűri a vivőt. A már elért `BEMF` állapotot megtartja, amíg $\|\mathbf s\|>0{,}1\ \text{V/rad}$ és `!SpeedSaturated`. $>1200\ \text{min}^{-1}$ feletti $>30^\circ$ ugrásnál `BEMF_Track`-kel újra-előtölt `BEMF_START`-ban. | Az állapotváltások száma a vezetési ciklusokon **$75\,259 \to 54$-re (`-99,93%`)** csökkent; az $100\ \mu\text{s}$-os HFI $\to$ SMO váltási szöglökés mediánja **$0{,}04\ldots 0{,}11^\circ$**! |

---

## 3. A közös teljes fluxustérképes (LUT) motorleírás és kalibráció

### 3.1. Koordináta-transzformációk és a keresőtábla (LUT) előjelkonvenciója
Az álló $\alpha\beta$ és a becsült $\theta$ villamos szöggel forgó $dq$ koordináta-rendszerek közötti transzformációt az ortogonális $\mathbf R(\theta)$ forgatómátrix, a $+90^\circ$-os ($\pi/2$) elforgatást pedig a $\mathbf J$ mátrix írja le:

$$
\mathbf R(\theta)=
\begin{bmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{bmatrix},
\qquad
\mathbf J=
\begin{bmatrix}
0 & -1\\
1 & 0
\end{bmatrix},
\qquad
\mathbf x_{\alpha\beta}=\mathbf R(\theta)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf R(\theta)^T\mathbf x_{\alpha\beta}.
\tag{1}
$$

> **Fizikai értelmezés:** Mivel $\frac{\mathrm d}{\mathrm dt}\mathbf R(\theta) = \omega\mathbf R(\theta)\mathbf J$, bármely forgó rendszerbeli $\boldsymbol\psi_{dq} = [\psi_d, \psi_q]^T$ fluxusvektor álló rendszerbeli időderiváltja két tagból áll: a forgó rendszerbeli megváltozásból ($\dot{\boldsymbol\psi}_{dq}$) és a koordináta-rendszer forgásából származó $\omega\mathbf J\boldsymbol\psi_{dq} = \omega[-\psi_q, \psi_d]^T$ forgási indukált feszültségből.

Az ECU keresőtáblái ($18\times 27$ rácspont: $i_d\in[-260; +80]\ \text{A}$, $i_q\in[-260; +260]\ \text{A}$, $20\ \text{A}$-es lépésközzel) közvetlenül ezt a **$\boldsymbol\lambda^\perp = \mathbf J\boldsymbol\psi_{dq}$ forgási fluxusvektort** (`lamD`, `lamQ`) és a **$\mathbf L = \partial\boldsymbol\psi_{dq}/\partial\mathbf i_{dq}$ differenciális induktivitásmátrixot** (`lamDD`, `lamDQ`, `lamQD`, `lamQQ`) tárolják:

$$
\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta)=
\begin{bmatrix}
\lambda^\perp_D\\
\lambda^\perp_Q
\end{bmatrix}
=
\begin{bmatrix}
-\psi_q(\mathbf i_{dq},\theta)\\
+\psi_d(\mathbf i_{dq},\theta)
\end{bmatrix},
\qquad
\mathbf L(\mathbf i_{dq},\theta)=
\begin{bmatrix}
L_{dd} & L_{dq}\\
L_{qd} & L_{qq}
\end{bmatrix}
=\frac{\partial(\psi_d,\psi_q)}{\partial(i_d,i_q)}.
\tag{2}
$$

Ezzel a konvencióval a sztátor feszültségegyenlete a forgó $dq$ rendszerben rendkívül kompakt és közvetlenül programozható alakot ölt:

$$
\mathbf u_{dq} = R_s\mathbf i_{dq} + \mathbf L(\mathbf i_{dq},\theta)\dot{\mathbf i}_{dq} + \omega\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta).
\tag{3}
$$

A megfigyelőkben az $\mathbf L$ mátrix invertálásához és a keresőtábla kiértékeléséhez két biztonsági kapu tartozik:
1. **Fizikai áramhatár-védelem (`HFI_CurrentInBounds`, `BEMF_CurrentInBounds`):** az elforgatott $i_d, i_q$ komponenseknek végesnek és a $[-350\ \text{A};\ +350\ \text{A}]$ tartományon belülinek kell lenniük (a bilineáris LUT-indexelő ezután a $[-260; +80]\times[-260; +260]\ \text{A}$ rács szélére telít, így nagy szöghiba alatt sem ad `0` determinánst).
2. **Determinánskapu:** az inverz csak pozitív definit, jól kondicionált mátrix esetén használható:

$$
D = \det\mathbf L = L_{dd}L_{qq} - L_{dq}L_{qd} > D_{\min} = 10^{-10}\ \text{H}^2.
\tag{4}
$$

### 3.2. Kereszttag-szimmetrizálás és $2{,}5\ \text{kHz}$-es hasonlósági szögforgatás
Konzervatív mágneses koenergia ($W_{\mathrm{co}}(i_d,i_q)$) esetén a Schwarz-tétel miatt a kereszttagoknak meg kell egyezniük ($L_{dq} = \partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q = L_{qd}$). A forgó mérési azonosításból származó nyers táblákra ezért egy mezőgyengítési súlyfüggvénnyel ($w_{Id}$) szimmetrizálást, majd a $2{,}5\ \text{kHz}$-es HFI-vivőfrekvencián fellépő vaslemezbeli örvényáramú árnyékolás és lokális főtengely-eltolódás kompenzálására kétkomponensű ($\alpha_{\mathrm{bump}} + \alpha_{\mathrm{eddy}}$) **ortogonális hasonlósági forgatást** alkalmazunk:

$$
w_{Id}(i_d)=\frac{1}{2}\left[1+\tanh\!\left(\frac{i_d+180\ \text{A}}{10\ \text{A}}\right)\right],
\qquad
L_{dq,\mathrm{sym}}=L_{qd,\mathrm{sym}}
=L_{dq,0}+w_{Id}\frac{L_{qd,0}-L_{dq,0}}{2},
\tag{5}
$$

$$
\begin{aligned}
\alpha_{\mathrm{bump}}(i_d,i_q)
&=-9{,}5^\circ\,\frac{i_q}{25\ \text{A}}
\exp\!\left[-\left(\frac{i_q}{32\ \text{A}}\right)^2-\left(\frac{i_d}{38\ \text{A}}\right)^2\right],\\
\alpha_{\mathrm{eddy}}(i_d,i_q)
&=+6{,}5^\circ\,\tanh\!\left(\frac{i_q}{40\ \text{A}}\right)
\frac{1}{2}\left[1+\tanh\!\left(\frac{\sqrt{i_d^2+i_q^2}-125\ \text{A}}{30\ \text{A}}\right)\right],\\
\alpha(i_d,i_q)
&=\bigl[\alpha_{\mathrm{bump}}(i_d,i_q)+\alpha_{\mathrm{eddy}}(i_d,i_q)\bigr]w_{Id}(i_d),
\end{aligned}
\tag{6}
$$

$$
\mathbf L_{\mathrm{mean}}(\mathbf i_{dq})
=\mathbf R\bigl(\alpha(i_d,i_q)\bigr)^T
\begin{bmatrix}
L_{dd,0} & L_{dq,\mathrm{sym}}\\
L_{qd,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf R\bigl(\alpha(i_d,i_q)\bigr).
\tag{7}
$$

> **Miért hasonlósági transzformációval forgatunk?** Mivel $\mathbf R(\alpha)$ ortogonális mátrix, a (7) művelet **pontosan megőrzi az induktivitásmátrix nyomát ($L_{dd}+L_{qq}$), determinánsát ($D$) és sajátértékeit ($\lambda_{1,2}$)**, kizárólag az anizotrópia főtengelyének irányát igazítja a $2{,}5\ \text{kHz}$-es próbapadi méréshez (amely a DC szöghibát $-13{,}1^\circ$-ról $\pm 0{,}5^\circ$ alá csökkentette).

### 3.3. Közös középponti áramú és középszögű 6. térbeli felharmonikus kompenzáció (`CenterH6`)
A csillagba kötött háromfázisú, 12-hornyú / 8-pólusú gépben az 5. és 7. térbeli mezőharmonikus a forgó $dq$ rendszerben **hatodik rendű ($6\theta_e$) induktivitás- és fluxusmodulációként** jelenik meg (a próbapadi Fourier-analízis szerint a szöghiba-hullámzás energiájának $94\ldots 99\%$-át a 6. rend adja, míg a nyers 2. és 4. rendű táblák forgó mérési aszimmetria-műterméket hordoznak, ezért csak a 6. rendet használjuk).

Ha a HFI két szögjelöltjében ($\theta_\pm = \theta_0 \pm 5^\circ$) külön-külön értékelnénk ki a $\cos(6\theta_\pm), \sin(6\theta_\pm)$ és $\bar{\mathbf i}_{dq,\pm}$ szerinti 6. harmonikust, akkor a $6(\theta_0 \pm 5^\circ) = 6\theta_0 \pm 30^\circ$ argumentum **$60^\circ$-os fázisugrást** és $6\times$-os térbeli deriváltat vinne a két jelölt különbségébe, ami nagy terhelésen megfordítja a `PllError` előjelét!

**A megoldás (`HFI_LookupCandidateFlux`):** Mindkét $\theta_\pm$ szögjelölt a **saját** $\bar{\mathbf i}_{dq,\pm}$ átlagáramán olvassa ki az átlagos táblát (hogy a globális kereszttelítődést és az izotróp völgyet feloldja a $2\delta = 10^\circ$-os bázison), de **ugyanazt a középponti áramon ($\bar{\mathbf i}_{dq,0}$) és középszögön ($6\theta_0$) kiértékelt 6. harmonikus korrekciót** kapja meg:

$$
(\boldsymbol\lambda^\perp,\mathbf L)_\pm
=(\boldsymbol\lambda^\perp,\mathbf L)_{\mathrm{mean}}\bigl(\bar{\mathbf i}_{dq,\pm}\bigr)
+\bigl(\Delta\boldsymbol\lambda^\perp_6(\bar{\mathbf i}_{dq,0},6\theta_0),\ \Delta\mathbf L_6(\bar{\mathbf i}_{dq,0},6\theta_0)\bigr).
\tag{8}
$$

A $\cos(6\theta_0)$ és $\sin(6\theta_0)$ értékeket az `EMotorLUT_AddFluxLinkHarm` közvetlenül $\cos\theta_0, \sin\theta_0$-ból, trigonometrikus függvényhívás nélkül (Chebyshev-rekurzióval, $0\ \text{B}$ veremigénnyel) állítja elő.

![Induktivitás-szimmetrizálás, anizotrópia és 6. térbeli felharmonikus kompenzáció](<abrak/figures/chapter8/fig_8_2_lut_symmetrization_and_h6.png>)

*3. ábra: A 6. térbeli felharmonikus ($6\theta_e$) hatása a fluxus- és induktivitástérképre, valamint a közös középponti (`CenterH6`) kompenzáció elve.*

![A diagnosztikai szöghiba munkapontfüggése](<abrak/figures/chapter10/fig_10_4_lut_calibration_and_center_h6_bench.png>)

*4. ábra: A diagnosztikai szöghiba áram- és fordulatszámfüggése az alapfelvételeken. A H6-korrekció három munkaponti amplitúdópárját a dolgozat 12-34. táblázata közli.*

---

## 4. Végrehajtási keret, kéttekercselésű szinkronizáció és jelút (`sensorless_main.c`)

### 4.1. A $100\ \mu\text{s}$-os megszakítás felépítése és a H1/H2 mester–követő architektúra
Az AURIX TC36x mikrovezérlőn a gyors motorvezérlő megszakítás (`SCUERUSR0_ISR`, $T_s = 100\ \mu\text{s}$) CAT1 típusú, vagyis közvetlenül a félbeszakított operációsrendszer-taszk **`1024 B`-os MPU-védett vermén** fut. Emiatt:
1. A két háromfázisú tekercsrendszer (`H1` és `H2`) közül **kizárólag az első (`H1`) futtatja a helyzetbecslőt** (`HFI_Calculate` vagy `BEMF_Calculate`, soha nem mindkettőt egyszerre!).
2. A ciklus elején a `BeginCycle` egyetlen atomi pillanatképben (`SensorlessCycleEstimate` és `SensorlessTorqueAllowed`) rögzíti a H1 szögét, sebességét és nyomatékengedélyét. A második tekercsrendszer (`H2`) ugyanezt a sebességet és a tekercseltolással ($\Delta\theta_{\mathrm{winding}}$) elforgatott szöget kapja:

$$
\theta_{H2} = W\bigl(\theta_{H1} + \Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2} = \omega_{H1}.
\tag{9}
$$

3. $500\ \text{min}^{-1}$ felett, amikor a `Sensorless_Enabled = 1` aktív, a szenzorolvasó modul (`CDD_MotAgSnsr`) kihagyja a második szinkron SPI-lekérdezést (`+13,7 µs` megtakarítás), miközben az első `Die1` olvasás továbbra is kiszolgálja a valós idejű $\Delta\theta_{\mathrm{diag}}$ diagnosztikát.

### 4.2. Egyetlen $100\ \mu\text{s}$-os ciklus pontos végrehajtási sorrendje
1. **`InvalidateUpdate` és mérési mintavétel:** az ISR törli a ciklusfrissítési jelzőt, majd beolvassa a két tekercsrendszer fázisáramait (`Ia, Ib, Ic`) és a diagnosztikai referencia-szöget.
2. **`BeginCycle` (H1):** `OFF/ERROR -> DQ_CONTROL` belépéskor alaphelyzetbe állítja mindkét tekercs becslőjét (`Main_Init(H1)`, `Main_Init(H2)`), fizikai szögszenzor nélkül `(0 rad, 0 rad/s)`-ról `STARTUP` állapotba lép, és rögzíti a cikluskezdeti $(\theta, \omega)$ pillanatképet, valamint a `SensorlessTorqueAllowed` engedélyt.
3. **`GetEstimate` és `CalculateThetaData` (H1):** a FOC átveszi az előző ciklus végén kiszámított szög-pillanatképet a Park-transzformációkhoz.
4. **`Main_Update` (H1):** Clarke-transzformációval előállítja az $\mathbf i_0 = [i_\alpha, i_\beta]^T$ áramvektort, belépteti az ötelemű `IaIbFifo[0..4]` tárba, majd a sebességhiszterézis alapján lefuttatja **vagy** a `HFI_Calculate` (+ `BEMF_Track`), **vagy** a `BEMF_Calculate` (+ `HFI_Track`) ágat, és kiszámítja a diagnosztikai szöghibát ($\Delta\theta_{\mathrm{diag}}$).
5. **`GetCleanCurrent` és `DQCurrentCtrl` (H1):**
   - Ha az indulási pólusmegerősítés még nem zárult le (`!IsTorqueAllowed`), a szabályozó **$\mathbf i_{\mathrm{ref}} = \mathbf 0$** áramreferenciát és **$\omega_{\mathrm{ctrl}} = 0$** előrecsatolási sebességet kap.
   - Aktív HFI-injektálás (`InjectionActive && HFICarrierTicks >= 3`) alatt a $2{,}5\ \text{kHz}$-es vivőáramot kétpontos FIR fésűszűrő távolítja el a PI-szabályozó bemenetéről:

$$
\mathbf i_{\mathrm{clean}} = \frac{\mathbf i_0 + \mathbf i_2}{2},
\qquad
H_1(z) = \frac{1 + z^{-2}}{2}.
\tag{10}
$$

   - *Fizikai magyarázat:* mivel a $2{,}5\ \text{kHz}$-es vivő periódusa $4T_s = 400\ \mu\text{s}$, a fél periódussal ($2T_s = 200\ \mu\text{s}$) eltolt $\mathbf i_0$ és $\mathbf i_2$ mintákban a vivőáram pontosan ellentétes előjelű, így az átlagolás kioltja ($|H_1(e^{j\pi/2})| = 0$).
6. **`DQvoltage` $\to$ `Main_Inject` $\to$ `ABvoltage` $\to$ `SVM` (H1):**
   - Az inverz Park-transzformáció (`Emotor_DQvoltage`) előállítja a szabályozó $\mathbf u_{\alpha\beta,\mathrm{ctrl}}$ feszültségvektorát.
   - Az `Emotor_Sensorless_Main_Inject` (ha a H1 nem BEMF állapotban van) **közvetlenül az $\alpha\beta$ feszültségvektorra (`*pVoltageAB`) szummázza** a $2{,}5\ \text{kHz}$-es HFI-vivőt és az indulási $\pm\hat d$ pólusimpulzust, majd a H1-en belépteti a teljes $\mathbf u_0 = \mathbf u_{\alpha\beta}$ vektort az ötelemű `UaUbFifo[0..4]` tárba.
   - Ezután az `Emotor_ABvoltage` és az `Emotor_SVM` elvégzi a fázistranszformációt, az inverter holtidő-kompenzációját (`DTData`) és a térvektor-modulációt.
7. **Második tekercsrendszer (`H2 FastProc`):** átveszi a $\theta_{H2}$ szöget a közös pillanatképből, frissíti a saját `IaIbFifo`-ját (a saját `GetCleanCurrent` vivőszűréséhez), lefuttatja a saját `DQCurrentCtrl`-ját, és az `Inject`-ben ugyanazt a H1-gyel fázisszinkronizált, $\Delta\theta_{\mathrm{winding}}$-gal elforgatott HFI-vivőt adja a saját $\alpha\beta$ feszültségéhez (második megfigyelőfuttatás és második `UaUbFifo` nélkül).

### 4.3. GTM–ADC mintavételi fázis ($w_u = 0{,}568$) és diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$)
A mikrovezérlő időzítőmodulja (GTM) a $100\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja az ADC-konverziót, ami az analóg szűrővel és átalakítással együtt $t_{\mathrm{sample}} \approx 56{,}8\ \mu\text{s}$ effektív mintavételi időpontot jelent. Emiatt két egymást követő áramminta ($\mathbf i_m \to \mathbf i_{m-1}$) közötti $100\ \mu\text{s}$-os intervallum **$43{,}2\%$-ban a korábbi $\mathbf u_{m+1}$, és $56{,}8\%$-ban az újabb $\mathbf u_m$ PWM-feszültségvektort** integrálja:

$$
\bar{\mathbf u}_m = (1 - w_u)\mathbf u_{m+1} + w_u\mathbf u_m,
\qquad
w_u = 0{,}568.
\tag{11}
$$

*(Amikor a `0_2cost.mf4` mérés előtt $w_u = 1{,}0$-val számoltunk, a HFI illesztési költsége $0{,}19$-re ugrott és $\sim 17^\circ$-os állandósult szöghiba lépett fel; a $w_u = 0{,}568$ bevezetésével a költség $0{,}005$-re csökkent és az eltolás megszűnt.)*

A fizikai TLE5014SP16D referencia-szögszenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) figyelembe veszi a megfigyelő $0{,}5\,T_s = 50\ \mu\text{s}$-os predikciós fázissietését és az SPI-kiolvasás $1{,}0\,T_s = 100\ \mu\text{s}$-os késleltetését (összesen $1{,}5\,T_s = 150\ \mu\text{s}$):

$$
\Delta\theta_{\mathrm{diag}}
= W_\pi\!\left(\theta^+ - 1{,}5\,\omega^+ T_s - W(\theta_{\mathrm{sensor}})\right).
\tag{12}
$$

![Statikus veremkeret és processzorterhelés az AURIX TC36x vezérlőn](<abrak/figures/chapter10/fig_10_2_ecu_stack_and_cpuload.png>)

*5. ábra: A gyors motorvezérlő megszakítás (`Emotor_FastProc`) statikus veremfelépítése ($240\ \text{B}$ HFI és $224\ \text{B}$ SMO az $1024\ \text{B}$-os MPU-határon belül) és az állapotonként naplózott processzorterhelés.*

---

## 5. A kis sebességű ág: Teljes fluxustérképes HFI (`sensorless_hfi.c`)

### 5.1. Négylépéses $-2{,}5\ \text{kHz}$-es vivőinjektálás és bipoláris $\pm\hat d$ pólusimpulzus
A HFI az álló $\alpha\beta$ koordináta-rendszerben egy négylépéses ($T_c = 4T_s = 400\ \mu\text{s}$, $f_c = 2{,}5\ \text{kHz}$), negatív forgásirányú ortogonális feszültségvektor-sorozatot injektál:

$$
\mathbf u_{\mathrm{HFI},k} = A_{\mathrm{eff}}\,\mathbf s_{k \bmod 4},
\qquad
(\mathbf s_0, \mathbf s_1, \mathbf s_2, \mathbf s_3) =
\left(
\begin{bmatrix}0\\-1\end{bmatrix},
\begin{bmatrix}-1\\0\end{bmatrix},
\begin{bmatrix}0\\+1\end{bmatrix},
\begin{bmatrix}+1\\0\end{bmatrix}
\right),
\tag{13}
$$

ahol a névleges amplitúdó $A = 5{,}0\ \text{V}$.
- **Félamplitúdós bekapcsolás (`HFICarrierTicks < 2`):** az első két lépésben ($k=0, 1$, azaz $-\beta$ és $-\alpha$ irányban) $A_{\mathrm{eff}} = A/2 = 2{,}5\ \text{V}$, a 3. lépéstől ($k \ge 2$) $A_{\mathrm{eff}} = A = 5{,}0\ \text{V}$. Ez fizikailag biztosítja, hogy az induktív áramválasz azonnal szimmetrikusan ($\pm\Delta i/2$ között) induljon, tranziens egyenáramú (DC) eltolódás nélkül.
- **16 ciklusos bipoláris $\pm\hat d$ pólusimpulzus (`!PoleConfirmed && !Locking`):** mivel a mágneses anizotrópia $\pi$ ($180^\circ$) periódusú, a HFI önmagában nem lát különbséget az északi ($\theta$) és a déli ($\theta+\pi$) pólus között. Miután a PLL behúzott a mágneses tengelyre (`Locking == FALSE`), a megfigyelő egy 16 ciklusos ($1{,}6\ \text{ms}$), nulla feszültségterületű ($+4\ /\ -8\ /\ +4$ ciklus) $d$-irányú feszültségimpulzust ad a vivőhöz:

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}] =
\begin{cases}
+0{,}35\,A = +1{,}75\ \text{V}, & k_{\mathrm{pol}} \in \{0, 1, 2, 3\} \cup \{12, 13, 14, 15\},\\[4pt]
-0{,}35\,A = -1{,}75\ \text{V}, & k_{\mathrm{pol}} \in \{4, 5, 6, 7, 8, 9, 10, 11\}.
\end{cases}
\tag{14}
$$

Az eredő injektált feszültség az $\alpha\beta$ rendszerben: $\mathbf u_{\mathrm{inj}} = \mathbf u_{\mathrm{HFI},k} + \mathbf R(\theta)[u_{d,\mathrm{pol}}, 0]^T$. A $+4/-8/+4$ elrendezés integrálja egy háromszög alakú $i_d$ áramhullámot hoz létre, amelynek pozitív ($+i_d$) csúcsa a $4\ldots 7$. ciklusra, negatív ($-i_d$) csúcsa a $12\ldots 15$. ciklusra esik, a 16. ciklus végére pedig az áram pontosan visszatér nullára.

### 5.2. Áramdemoduláció: 4-pontos harmadik differencia (binom) FIR-szűrő
A legutóbbi négy $\alpha\beta$ árammintából ($\mathbf i_0, \mathbf i_1, \mathbf i_2, \mathbf i_3$) egy harmadik rendű véges differenciaszűrő emeli ki a $2{,}5\ \text{kHz}$-es mért nagyfrekvenciás áramválaszt ($\mathbf m$):

$$
\mathbf m = \frac{\mathbf i_0 - 3\mathbf i_1 + 3\mathbf i_2 - \mathbf i_3}{4}
= \frac{1}{4}\Delta\mathbf i_{\alpha\beta,1} - \frac{1}{2}\Delta\mathbf i_{\alpha\beta,2} + \frac{1}{4}\Delta\mathbf i_{\alpha\beta,3},
\qquad
\Delta\mathbf i_{\alpha\beta,m} = \mathbf i_{m-1} - \mathbf i_m.
\tag{15}
$$

> **Miért harmadik differenciaszűrőt használunk (`HFI_FilterCurrent`)?**
> Álló és lassan forgó motorban a fázisáram tartalmaz egy nagy alapharmonikus (DC + rámpa + szinuszos ív) komponenst, valamint a kicsiny ($\sim 1\ldots 3\ \text{A}$-es) $2{,}5\ \text{kHz}$-es vivőválaszt. A $(1 - z^{-1})^3 / 4$ átvitelű harmadik differenciaszűrőnek háromszoros zérusa van $z=1$-ben ($\omega=0$), így **egzaktul kiolt minden konstans (DC), lineáris rámpa ($t$) és másodfokú ($t^2$) alapharmonikus áramtrendet** a $300\ \mu\text{s}$-os ablakon, miközben a $2{,}5\ \text{kHz}$-es ($z = -j$) vivőkomponenst ismert fázissal és amplitúdóval átengedi!

### 5.3. Két szögjelölt ($\theta_0 \pm 5^\circ$) háromintervallumos, teljes fluxustérképes predikciója
Ahelyett, hogy a mért $\mathbf m$ válaszból analitikus trigonometriai közelítéssel próbálnánk szöget számolni (ami a kereszttelítődés és a $L_{dd} > L_{qq}$ inverzió miatt lehetetlen), **megfordítjuk a kérdést (modellalapú előrejelzés)**:
*„Mekkora $\mathbf p_-$ és $\mathbf p_+$ harmadik differenciás áramválaszt adna a motor teljes, nemlineáris keresőtáblás modellje, ha a rotor a becsült $\theta_0$ középszög mínusz $\delta = 5^\circ$, illetve plusz $\delta = 5^\circ$ szögben állna az elmúlt 3 PWM-intervallum alatt?”*

1. **Ablakközépponti szög és két szögjelölt (`HFI_ModelPredictPair`):**
   Mivel a $(\mathbf i_0, \mathbf i_1, \mathbf i_2, \mathbf i_3)$ négy minta három $100\ \mu\text{s}$-os intervallumot ($m=3$: $t_{k-3}\to t_{k-2}$, $m=2$: $t_{k-2}\to t_{k-1}$, $m=1$: $t_{k-1}\to t_k$) fog át, az ablak időbeli középpontja $1{,}5\,T_s$-sel korábban van az előrebecsült $\theta_{\mathrm{pred}} = W(\theta + \omega T_s)$ szögnél:

$$
\theta_0 = W\bigl(\theta_{\mathrm{pred}} - 1{,}5\,\omega T_s\bigr),
\qquad
\theta_- = \theta_0 - \delta,
\qquad
\theta_+ = \theta_0 + \delta,
\qquad
\delta = 5{,}0^\circ\ (0{,}087266\ \text{rad}).
\tag{16}
$$

2. **Vivőmentes 4-mintás átlagáram és LUT-kiértékelés:**
   A négymintás ablak átlagárama $\bar{\mathbf i}_{\alpha\beta} = \frac{1}{4}\sum_{j=0}^3 \mathbf i_j$ (amelyből a 4-lépéses szimmetrikus vivő kiesik). Ezt beforgatjuk a középszögbe ($\bar{\mathbf i}_{dq,0} = \mathbf R(\theta_0)^T\bar{\mathbf i}_{\alpha\beta}$) és a két jelöltszögbe ($\bar{\mathbf i}_{dq,\pm} = \mathbf R(\theta_\pm)^T\bar{\mathbf i}_{\alpha\beta}$). *(Megjegyzés: a 16 ciklusos indulási pólusteszt alatt, amikor `!PoleConfirmed && !Locking`, a LUT-referenciaáramot $\bar{\mathbf i}_{dq} = \mathbf 0$-n tartjuk, hogy a prediktált energia kizárólag az $L_0$ alapszalienciát tükrözze.)*
   Ezután a (8) egyenlet szerint mindkét jelöltre kiolvassuk a $(\boldsymbol\lambda^\perp, \mathbf L)_\pm$ mátrixot és annak $D^{-1} = (\det\mathbf L)^{-1}$ reciprok determinánsát.

3. **Háromintervallumos integrálás (`HFI_IntegrateCandidateFromFlux`):**
   Mindkét $\theta_c \in \{\theta_-, \theta_+\}$ jelöltre végiglépkedünk a három $100\ \mu\text{s}$-os intervallumon ($m = 3, 2, 1$). Az $m$-edik intervallum középpontjában a szög $\theta_m = \theta_c + (2 - m)\omega T_s$, a középponti áram $\bar{\mathbf i}_m = \frac{1}{2}(\mathbf i_m + \mathbf i_{m-1})$, az effektív feszültség pedig a (11) szerinti $\bar{\mathbf u}_m = (1-w_u)\mathbf u_{m+1} + w_u\mathbf u_m$ (ahol a feszültségindex 1-gyel eltolt a `UaUbFifo[1]` bázis miatt). Beforgatva $\theta_m$-mel $dq$-ba ($\mathbf i_{dq,m}, \mathbf u_{dq,m}$):
   - A forgási fluxusvektort elsőrendű Taylor-sorfejtéssel aktualizáljuk a jelölt $\bar{\mathbf i}_{dq,\pm}$ átlagárama körül ($\Delta\mathbf i_m = \mathbf i_{dq,m} - \bar{\mathbf i}_{dq,\pm}$, figyelembe véve a $\lambda^\perp_D = -\psi_q$, $\lambda^\perp_Q = +\psi_d$ előjelet):

$$
\lambda^\perp_{D,m} = \lambda^\perp_D - L_{qd}\Delta i_{d,m} - L_{qq}\Delta i_{q,m},
\qquad
\lambda^\perp_{Q,m} = \lambda^\perp_Q + L_{dd}\Delta i_{d,m} + L_{dq}\Delta i_{q,m}.
\tag{17}
$$

   - Ebből az induktív feszültségesés $\mathbf u_{L,dq,m} = \mathbf u_{dq,m} - R_s\mathbf i_{dq,m} - \omega\boldsymbol\lambda^\perp_m$, amiből a $2\times 2$-es inverz induktivitásmátrixszal megkapjuk a forgó rendszerbeli áramderiváltat, majd visszaforgatjuk az álló $\alpha\beta$ rendszerbeli áramnövekménybe:

$$
\dot{\mathbf i}_{dq,m} = \mathbf L^{-1}\bigl(\mathbf u_{dq,m} - R_s\mathbf i_{dq,m} - \omega\boldsymbol\lambda^\perp_m\bigr),
\qquad
\Delta\mathbf i_{\alpha\beta,m} = T_s\mathbf R(\theta_m)\bigl(\dot{\mathbf i}_{dq,m} + \omega\mathbf J\mathbf i_{dq,m}\bigr).
\tag{18}
$$

   - Végül a három intervallum prediktált áramnövekményét pontosan a (15) harmadik differenciaszűrő súlyaival ($+1/4, -1/2, +1/4$) kombináljuk:

$$
\mathbf p_\pm = \frac{1}{4}\Delta\mathbf i_{\alpha\beta,3} - \frac{1}{2}\Delta\mathbf i_{\alpha\beta,2} + \frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}.
\tag{19}
$$

### 5.4. Skálafüggetlen legkisebb négyzetes (LS) illesztés, érzékenységi kapu és hibajel
A 4-lépéses vivőperiódus ($n \in \{0, 1, 2, 3\}$ gyűrűpuffer) mért $\mathbf m_n$ és prediktált $\mathbf p_{\pm,n}$ válaszvektorait **skálafüggetlen (irány-normalizált) legkisebb négyzetes illesztéssel** hasonlítjuk össze (`HFI_FitResponse`, `HFI_CalculateCorrection`):

$$
M = \sum_{n=0}^3 \|\mathbf m_n\|^2,
\qquad
P_\pm = \sum_{n=0}^3 \|\mathbf p_{\pm,n}\|^2,
\qquad
C_\pm = \sum_{n=0}^3 \mathbf p_{\pm,n}^T \mathbf m_n,
\tag{20}
$$

$$
s_\pm = \frac{C_\pm}{P_\pm},
\qquad
J_\pm = \frac{1}{2M}\sum_{n=0}^3 \|\mathbf m_n - s_\pm\mathbf p_{\pm,n}\|^2 = \frac{M - s_\pm C_\pm}{2M} = \frac{1}{2}\left(1 - \cos^2\varphi_\pm\right).
\tag{21}
$$

> **Miért skálafüggetlen ($s_\pm$) az illesztés?**
> Ha a motor tényleges nagyfrekvenciás induktivitásának abszolút nagysága hőmérséklet, gyártási szórás vagy örvényáram miatt pl. $10\%$-kal eltér a LUT-tól, az mindkét jelölt válaszának amplitúdóját egyformán skálázza. Az optimális $s_\pm = C_\pm / P_\pm$ amplitúdó-skálatényező ezt a közös skálahibát kiejti, így a $J_\pm \in [0;\ 0{,}5]$ reziduális költség **tisztán a mért és a prediktált áramválasz-ellipszis iránybeli (fázisbeli) eltérését méri**! Az $s_+ > 0$ és $s_- > 0$ feltétel egyúttal kizárja a $180^\circ$-kal ellentétes vivőfázisú illesztést.

A két skálázott jelöltválasz különbségéből adódik a lokális **szögérzékenység ($S$, egysége $\text{rad}^{-1}$)**, a két jelölt költségkülönbségéből pedig a **PLL költséggradiens hibajele ($e_0$, egysége $\text{rad}^{-1}$)**:

$$
S = \frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3 \|s_+\mathbf p_{+,n} - s_-\mathbf p_{-,n}\|^2}{M}},
\qquad
e_0 = \frac{J_- - J_+}{2\delta}.
\tag{22}
$$

- **Fizikai kapcsolat a szöghibával:** Kis $\Delta\theta = \theta_{\mathrm{rotor}} - \theta_0$ szöghiba környezetében $J(\theta_0 \pm \delta) \approx \frac{1}{2}S^2(\Delta\theta \mp \delta)^2$, amiből:
  $$
  e_0 = \frac{J_- - J_+}{2\delta} \approx S^2\,\Delta\theta.
  $$
  Ha a rotor előrébb jár a becslésnél ($\Delta\theta > 0$), akkor a $+\delta$ jelölt van közelebb a rotorhoz ($J_+ < J_-$), tehát $e_0 > 0$, ami előrefelé hajtja a PLL-t.
- **Érzékenységi kapu ($\mathcal C$):** Ha a motor lokálisan izotróp munkaponton halad át, $s_+\mathbf p_+ \approx s_-\mathbf p_-$, így $S \to 0$. A korrekció csak akkor engedélyezett ($\mathcal C = \text{igaz}$), ha:

$$
\mathcal C:\quad \text{ResponseFull} \ \land\ (s_- > 0) \ \land\ (s_+ > 0) \ \land\ \bigl(S > S_{\min} = 0{,}12\ \text{rad}^{-1}\bigr).
\tag{23}
$$

Ha $\neg\mathcal C$, akkor $e_0 = 0$ és a gyorsulásbecslő is nullázódik ($a = 0$), így a PLL nyílt hurkú sebességtartással ($\theta^+ = W(\theta + v T_s)$) simán átsiklik az izotróp zónán.

### 5.5. Harmadrendű (Type-3) PLL, $q$-tengelyi nyeregpont-kiléptetés és dinamikus irányváltási erősítés (`HFI_UpdatePLL`)

1. **Érzékenység-normalizálás és minőségszűrők ($\alpha_q = 0{,}05$, $\sim 2\ \text{ms}$ időállandó):**
   Ahhoz, hogy a nagy anizotrópiájú munkapontok ($S > S_{\mathrm{lim}} = 0{,}70\ \text{rad}^{-1}$) ne gerjesszék túl a PLL-t, a hibajelet felülről korlátozzuk, a befogási/feloldási küszöböket pedig az $S_{\mathrm{ref}} = 0{,}45\ \text{rad}^{-1}$ referencia-érzékenységre normáljuk:

$$
\begin{aligned}
S_f^+ &= S_f + \alpha_q(S - S_f), \qquad S_* = \max(S, S_f^+),\\
e &= e_0\min\!\left(1,\ \frac{S_{\mathrm{lim}}}{S}\right), \qquad
e_p = e\min\!\left(1,\ \frac{S_{\mathrm{ref}}}{S_*}\right),\\
q &= \min\!\left(1,\ \frac{S_{\mathrm{ref}}}{\min(S_*, S_{\mathrm{lim}})}\right), \qquad
b = \operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,A),\\
\overline{e^2}^{\,+} &= \overline{e^2} + \alpha_q(e^2 - \overline{e^2}), \qquad
\bar J^+ = \bar J + \alpha_q\!\left(\frac{J_- + J_+}{2} - \bar J\right), \qquad
m = \overline{e^2}^{\,+} q^2.
\end{aligned}
\tag{24}
$$

2. **Kezdeti $q$-tengelyi ($\Delta\theta_0 \approx \pm 90^\circ$) nyeregpont-kiléptetés:**
   Állóhelyzeti induláskor (`Locking && !PoleConfirmed`), ha a becsült szög a valódi $d$-tengelyre merőleges $q$-tengely ($\pm 90^\circ$) közelében indul, a költségfüggvény lokális maximumon (nyeregpontban) ül, ahol az átlagos illesztési költség magas ($\frac{1}{2}(J_- + J_+) > 3{,}5\,J_{\mathrm{lock}} = 0{,}098$), de a gradiens kicsi. Ilyenkor a PLL **egyszeri $\pm 45^\circ$-os ($\pm\pi/4$) szöglépést** hajt végre a kisebb költségű jelölt irányába, lenullázza az integrátorokat ($v=0, a=0$) és újrafeltölti a 4-mintás ablakot:

$$
\text{Ha }\ \mathcal C \land \text{Locking} \land \neg\text{PoleConfirmed} \land \frac{J_- + J_+}{2} > 3{,}5\,J_{\mathrm{lock}}:
\quad
\theta^+ = W\bigl(\theta + \operatorname{sgn}(e)\,\tfrac{\pi}{4}\bigr).
\tag{25}
$$

3. **Hiszterézises váltás a befogó (`Locking = 1`) és követő (`Locking = 0`) mód között ($20\ \text{ciklus} = 2{,}0\ \text{ms}$ megerősítéssel):**
   - **Befogás $\to$ Követés (`Locking: 1 -> 0`):** ha 20 egymást követő cikluson át $\mathcal C$ igaz, $m q^2 b^2 < e_{\mathrm{lock}}^2 = (0{,}015)^2$ és $\bar J^+ < J_{\mathrm{lock}} = 0{,}028$.
     *Újdonság:* ha ez az első állóhelyzeti behúzás végén történik (`!PoleConfirmed`), a PLL **lenullázza a behúzás alatt felhalmozódott sebesség- és gyorsulásintegrátort ($v=0,\ a=0$)**, valamint szinkronizálja a vivőlépést (`InjectionStep = 0`, `ResponseIndex = 0`) a 16 ciklusos pólusteszt indításához!
   - **Követés $\to$ Befogás (`Locking: 0 -> 1`):** ha 20 egymást követő cikluson át $\neg\mathcal C$, vagy $m > e_{\mathrm{unlock}}^2 = (0{,}105)^2$, vagy $\bar J^+ > 4\,J_{\mathrm{lock}} = 0{,}112$.
     *Újdonság:* a már igazolt `PoleConfirmed` zászló csak akkor törlődik, ha a `HFI_IsConverged` is hamissá válik; egyszerű mechanikai sebességtranziens alatt a pólusmegerősítés és a nyomatékengedély megmarad!

4. **Ütemezett erősítések, dinamikus irányváltási erősítésnövelés (`dynamicWeight`) és integrátor-frissítés:**
   Követési módban (`PoleConfirmed && CorrectionEnabled`) a gyors kormányzási irányváltások leküzdésére egy szög-ekvivalens gyors hibamutatót ($e_{\mathrm{fast}}^2$) képezünk a szűrt és a pillanatnyi hibából ($S_{\mathrm{floor}} = \operatorname{sat}_{[0{,}225;\,S_{\mathrm{lim}}]}(S_*)$, $\gamma = (S_{\mathrm{ref}}/S_{\mathrm{floor}})^2$):

$$
e_{\mathrm{fast}}^2 = \max\!\left(\overline{e^2}^{\,+}\gamma^2,\ \frac{1}{2}(e\gamma)^2\right),
\qquad
w_{\mathrm{dyn}} = \operatorname{sat}_{[0;\,1]}\!\left(\frac{e_{\mathrm{fast}}^2 - 2{,}5\,e_{\mathrm{lock}}^2}{5{,}5\,e_{\mathrm{lock}}^2}\right).
\tag{26}
$$

A $w \in [0; 1]$ befogási súly $10\ \text{ms}$ alatt változik, az effektív súly pedig $w_{\mathrm{eff}} = \max(w, w_{\mathrm{dyn}})$. Amikor az érzékenység $S_{\mathrm{lim}}$ alá csökken, a hurokerősítéseket kvadratikusan ($g \in [1; 4]$) megemeljük, hogy a zárt hurok sávszélessége ($f_n \approx 11\ \text{Hz}, \zeta \approx 0{,}78$) állandó maradjon:

$$
\begin{aligned}
g &= \operatorname{sat}_{[1{,}0;\,2{,}0]}\!\left(\frac{S_{\mathrm{lim}}}{S_*}\right)^2, \qquad
a_{\mathrm{lim,eff}} = a_{\max}(1 + 3w_{\mathrm{dyn}}),\\
K_P &= g\bigl[220 + w_{\mathrm{eff}}(400 - 220) + 80\,w_{\mathrm{dyn}}\bigr],\\
K_I &= g\bigl[15\,000 + w_{\mathrm{eff}}(35\,000 - 15\,000) + 30\,000\,w_{\mathrm{dyn}}\bigr],\\
K_A &= g \cdot 10\,000\,(1 + 7w_{\mathrm{dyn}}).
\end{aligned}
\tag{27}
$$

Az integrátorok és a kimeneti szög/sebesség frissítése feltételes anti-winduppal ($\omega_{\max} = 3\omega_{\mathrm{high}} = 1200\ \text{min}^{-1} = 502{,}65\ \text{rad/s}$, $a_{\max} = 2000\ \text{rad/s}^2$):

$$
\begin{aligned}
a^* &= \operatorname{sat}_{a_{\mathrm{lim,eff}}}(a + K_A e T_s), \qquad
v^* = \operatorname{sat}_{\omega_{\max}}\bigl[v + (K_I e + a)T_s\bigr],\\
\theta^+ &= W\!\left[\theta + \operatorname{sat}_{\omega_{\max}}(v^+ + K_P e)T_s\right], \qquad
\omega^+ = \operatorname{sat}_{\omega_{\max}}\bigl(v^+ + 0{,}1\cdot 220\,e_p b\bigr).
\end{aligned}
\tag{28}
$$

### 5.6. Fésűszűrős energiaarányon alapuló északi/déli pólusmegerősítés (`HFI_UpdatePolarity`)
A 16 ciklusos bipoláris $\pm\hat d$ impulzus alatt a 4-mintás gyűrűpufferben két félperiódussal eltolt válaszok különbsége ($\mathbf x_n - \mathbf x_{n+2}$) fésűszűrőként működik a $2{,}5\ \text{kHz}$-es vivőre, miközben kiejti az impulzus lassabb fel- és lefutási tranziensét:

$$
\mathcal E(\mathbf x) = \frac{1}{2}\sum_{n=0}^1 \|\mathbf x_n - \mathbf x_{n+2}\|^2,
\qquad
\bar{\mathbf p}_n = \frac{\mathbf p_{-,n} + \mathbf p_{+,n}}{2},
\qquad
E = \frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})}.
\tag{29}
$$

- A $+d$ áramcsúcs ablakának végén (a 4. ciklus végén, a $4\ldots 7$. mintákból) eltároljuk az $E_{+d}$ normált energiát (`PolePulseEvidence = E_+d`).
- A $-d$ áramcsúcs ablakának végén (a 12. ciklus végén, a $12\ldots 15$. mintákból) kiszámítjuk az $E_{-d}$ energiát, és képezzük a normált mágneses telítési aszimmetriamutatót ($h$):

$$
h = \frac{E_{+d} - E_{-d}}{E_{+d} + E_{-d}},
\qquad
\text{Ha }\ h < -0{,}004\,b \quad\Longrightarrow\quad \theta^+ \leftarrow W(\theta + \pi).
\tag{30}
$$

> **Fizikai magyarázat:** Ha a becsült $\hat d$ tengely a **valódi északi pólus** ($\theta_e$) irányába mutat, akkor a $+d$ impulzus a permanens mágnes fluxusával azonos irányú, tehát **jobban telíti a vasmagot** $\Rightarrow$ csökken az $L_{dd}$ differenciális induktivitás $\Rightarrow$ megnő a $2{,}5\ \text{kHz}$-es vivőáram amplitúdója ($E_{+d} > E_{-d} \Rightarrow h > 0$). Ha viszont a PLL a **déli pólusra** ($\theta_e + \pi$) állt rá, akkor a $+d$ impulzus lemágnesezi a vasmagot ($L_{dd}$ nő, $E_{+d} < E_{-d} \Rightarrow h < -0{,}004\,b$), amit az algoritmus érzékel és egyetlen lépésben $+\pi$-vel ($180^\circ$-kal) átfordítja a szöget, majd beállítja a `PoleConfirmed = TRUE` zászlót!

![A HFI költségfüggvénye, szögjelöltjei és a bipoláris pólusazonosítás](<abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

*6. ábra: A skálafüggetlen HFI illesztési költségtáj ($J(\hat\theta_e)$), a $\theta_0 \pm 5^\circ$ szögjelöltek, a $\pm 90^\circ$-os $q$-tengelyi nyeregpont (ahonnan a $\pm 45^\circ$-os kiléptetés azonnal kimozdítja a PLL-t) és a 16 ciklusos bipoláris $\pm\hat d$ pólusteszt működése.*

---

## 6. A nagy sebességű ág: Implicit, teljes fluxustérképes Super-Twisting SMO (`sensorless_bemf.c`)

### 6.1. Középponti nem-ohmos keresőtáblás feszültségmodell és a forgórendszerbeli $\dot{\mathbf i}_{dq}$ $0{,}25$-ös csillapítása
Amikor a fordulatszám eléri a $400\ \text{min}^{-1}$-et ($\ge 300\ \text{min}^{-1}$ visszaváltási hiszterézissel), a HFI-vivőinjektálás leáll, és az SMO veszi át a szögbecslést. A hagyományos EEMF-megfigyelőkkel szemben itt **nincs konstans $L_d, L_q$ feltevés és nincs külön $\vartheta_{\mathrm{flux}}$ táblakorrekció**: az SMO közvetlenül a teljes nem-ohmos (induktív + forgási) $\mathbf v(\theta_c)$ feszültségvektort hasonlítja össze a keresőtáblából számított modellfeszültséggel.

Az aktuális $100\ \mu\text{s}$-os lépés időbeli középpontjában a szög $\theta_c = W(\theta + 0{,}5\,\omega T_s)$, a középponti áram pedig $\bar{\mathbf i}_{\alpha\beta} = \frac{1}{2}(\mathbf i_0 + \mathbf i_1)$. Beforgatva $\theta_c$-vel $dq$-ba ($\mathbf i_{dq} = \mathbf R(\theta_c)^T\bar{\mathbf i}_{\alpha\beta}$), kiolvassuk az átlagos keresőtáblát (`EMotorLUT_GetFluxLinkMean`: $\boldsymbol\lambda^\perp, \mathbf L$).

**Kulcsfontosságú újítás (`BEMF_EvaluateMidpointModel`):**
Az álló rendszerbeli 1-ciklusos áramkülönbség $\dot{\mathbf i}_{\alpha\beta} = (\mathbf i_0 - \mathbf i_1)/T_s$ a forgó $dq$ keretbe vetítve két részből áll: a valódi forgórendszerbeli $\dot{\mathbf i}_{dq,\mathrm{phys}}$ áramváltozásból és az $\omega\mathbf J\mathbf i_{dq}$ forgási tagból:

$$
\mathbf R(\theta_c)^T\frac{\mathbf i_0 - \mathbf i_1}{T_s} \approx \dot{\mathbf i}_{dq,\mathrm{phys}} + \omega\mathbf J\mathbf i_{dq}.
\tag{31}
$$

Mivel $10\ \text{kHz}$-en az 1-ciklusos $(\mathbf i_0 - \mathbf i_1)/T_s$ differencia a $6\theta_e$ térbeli felharmonikus és a PWM áramhullámosságát $6\omega$-szorosan felerősíti ($\sim 54\,000\ \text{A/s}$ deriváltzaj!), a fázisdetektor modelljében a forgórendszerbeli $\dot{\mathbf i}_{dq,\mathrm{phys}}$ tagot **$0{,}25$-ös tényezővel csillapítjuk**, miközben az $\omega\mathbf J\mathbf i_{dq}$ forgási tagot $100\%$-ban megtartjuk:

$$
\begin{aligned}
\dot{\mathbf i}_{dq,\mathrm{raw}} &= \mathbf R(\theta_c)^T\frac{\mathbf i_0 - \mathbf i_1}{T_s},\\
\dot{\mathbf i}_{dq,\mathrm{mod}} &= 0{,}25\,\dot{\mathbf i}_{dq,\mathrm{raw}} + 0{,}75\,\omega\mathbf J\mathbf i_{dq}
\approx 0{,}25\,\dot{\mathbf i}_{dq,\mathrm{phys}} + \omega\mathbf J\mathbf i_{dq},\\
\mathbf u_L &= \mathbf L\dot{\mathbf i}_{dq,\mathrm{mod}},\\
\mathbf v(\theta_c) &= \mathbf R(\theta_c)\bigl[\mathbf u_L + \omega(\boldsymbol\lambda^\perp - \mathbf L\mathbf J\mathbf i_{dq})\bigr]
\approx \mathbf R(\theta_c)\bigl[0{,}25\,\mathbf L\dot{\mathbf i}_{dq,\mathrm{phys}} + \omega\boldsymbol\lambda^\perp\bigr].
\end{aligned}
\tag{32}
$$

> **Miért zseniális ez az algebrai azonosság?**
> Mint a (32) utolsó alakjából látszik, a $+0{,}75\,\omega\mathbf L\mathbf J\mathbf i_{dq}$ és a $-\omega\mathbf L\mathbf J\mathbf i_{dq}$ tagok összege pontosan **kiejti az állandósult $\omega\mathbf L\mathbf J\mathbf i_{dq}$ kereszttagot**, így állandósult üzemben ($\dot{\mathbf i}_{dq,\mathrm{phys}} = \mathbf 0$) a modellfeszültség **egzaktul $\mathbf v(\theta_c) = \omega\mathbf R(\theta_c)\boldsymbol\lambda^\perp$**, tranziensben pedig a nagyfrekvenciás $\dot{\mathbf i}_{dq,\mathrm{phys}}$ deriváltzaj $75\%$-át elnyomja a $\mathbf v(\theta_c \pm \delta_s)$ érzékenységszámításban!

A középső jelöltszögnél ($\theta_c$), ha $D = \det\mathbf L > D_{\min}$, előállítjuk az álló $\alpha\beta$ rendszerbeli induktivitás/időlépés mátrixot ($\mathbf B$, egysége $\Omega$) és az induktív feszültségvektort is:

$$
\mathbf B = \frac{\mathbf R(\theta_c)\mathbf L\mathbf R(\theta_c)^T}{T_s} =
\begin{bmatrix}
B_\alpha & B_{\alpha\beta}\\
B_{\beta\alpha} & B_\beta
\end{bmatrix},
\qquad
\mathbf u_{L,\alpha\beta} = \mathbf R(\theta_c)\mathbf u_L.
\tag{33}
$$

### 6.2. Normatartó Cayley-forgatású integrátor és HFI $\to$ SMO átadási vivőkioltó szűrés (`BEMF_SolveObserverStep`)
1. **Cayley-forgatás a Super-Twisting $\mathbf z$ integrátorállapotán (`BEMF_RotateCayley`):**
   Az álló $\alpha\beta$ koordináta-rendszerben az indukált feszültségvektor $\omega$ szögsebességgel forog. Ha a Super-Twisting megfigyelő $\mathbf z$ integrátorállapota nem forogna együtt a rotorral, akkor $\pm 4000\ \text{min}^{-1}$-en ($\omega \approx 1675\ \text{rad/s}$) a megfigyelőnek ciklusonként $34{,}3\ \text{kV/s}$ sebességgel kellene utánhúznia az integrátort, ami a $K_2 = 41\,441\ \text{V/s}$ erősítés $83\%$-át felemészti és $\pm 5{,}14^\circ$ utánfutási szöghibát okoz. Az egyszerű explicit Euler-forgatás ($(\mathbf I + \omega T_s\mathbf J)\mathbf z$) viszont minden lépésben $\sqrt{1 + (\omega T_s)^2} > 1$ arányban növelné a vektor hosszát (instabil amplitúdónövekedés).
   Ezért a másodrendű, **egzaktul ortogonális és normatartó ($\|\mathbf z_r\| \equiv \|\mathbf z\|$) Cayley-forgatást** alkalmazzuk $h = \frac{1}{2}\omega T_s$ paraméterrel:

$$
\mathbf z_r = \bigl(\mathbf I - h\mathbf J\bigr)^{-1}\bigl(\mathbf I + h\mathbf J\bigr)\mathbf z
= \frac{1}{1 + h^2}
\begin{bmatrix}
1 - h^2 & -2h\\
2h & 1 - h^2
\end{bmatrix}
\mathbf z,
\qquad
h = \frac{\omega T_s}{2}.
\tag{34}
$$

2. **HFI $\to$ SMO átadási $2{,}5\ \text{kHz}$-es vivőkioltó szűrés:**
   Normál SMO-ciklusokban az aktuális áramminta $\mathbf i_{\mathrm{cur}} = \mathbf i_0$, az intervallumfeszültség pedig $\bar{\mathbf u} = (1-w_u)\mathbf u_2 + w_u\mathbf u_1$. Amikor azonban a koordinátor $400\ \text{min}^{-1}$-nél HFI-ből SMO-ba lép át (`InjectionActive && HFICarrierTicks >= 4`), az előzménytárban még ott van az utolsó $2{,}5\ \text{kHz}$-es HFI-vivőperiódus. Ezen az átadási cikluson az SMO két félperiódus ($k$ és $k-2$) átlagolásával **pontosan kiejti a $2{,}5\ \text{kHz}$-es vivőt**:

$$
\mathbf i_{\mathrm{cur}} = \frac{\mathbf i_0 + \mathbf i_2}{2},
\qquad
\bar{\mathbf u} = \frac{1}{2}\Bigl[(1-w_u)(\mathbf u_2 + \mathbf u_4) + w_u(\mathbf u_1 + \mathbf u_3)\Bigr].
\tag{35}
$$

### 6.3. Implicit Super-Twisting árammegfigyelő és 1-lépéses $2\times 2$ Newton–Raphson megoldó
A Super-Twisting algoritmus mindkét álló tengelyen ($x \in \{\alpha, \beta\}$) egy $\varepsilon = 8{,}3\ \text{A}$ határréteg-szélességű, analitikusan differenciálható kapcsolófüggvényt ($\sigma(e_x)$) és az abból felépülő korrekciós függvényt ($f(e_x)$) használ ($K_1 = 4{,}4\ \text{V}/\sqrt{\text{A}}$, $K_2 = 41\,441\ \text{V/s}$):

$$
\sigma(e_x) = \frac{e_x}{\sqrt{e_x^2 + \varepsilon^2}},
\qquad
f(e_x) = \bigl(K_1\sqrt{|e_x|} + K_2 T_s\bigr)\sigma(e_x),
\tag{36}
$$

$$
f'(e_x) = \frac{\mathrm df}{\mathrm de_x}
= \frac{\bigl(K_1\sqrt{|e_x|} + K_2 T_s\bigr)\bigl(1 - \sigma(e_x)^2\bigr) + \frac{1}{2}K_1\sqrt{|e_x|}}{\sqrt{e_x^2 + \varepsilon^2}} > 0.
\tag{37}
$$

Az új $\mathbf e = \hat{\mathbf i}^+ - \mathbf i_{\mathrm{cur}}$ áramhibára felírt **implicit (trapéz / backward-Euler) megfigyelőegyenlet** (ahol a $\hat{\mathbf i} - \mathbf i_{\mathrm{cur}}$ áramlépés 100%-ban csillapítatlan!):

$$
\mathbf A_o\mathbf e + \mathbf f(\mathbf e) = \mathbf b,
\qquad
\mathbf A_o = \mathbf B + \frac{1}{2}R_s\mathbf I,
\qquad
\mathbf b = \mathbf B(\hat{\mathbf i} - \mathbf i_{\mathrm{cur}}) + \bar{\mathbf u} - \frac{1}{2}R_s(\hat{\mathbf i} + \mathbf i_{\mathrm{cur}}) - \mathbf z_r.
\tag{38}
$$

A (38) nemlineáris $2\times 2$-es egyenletrendszert iterációs ciklus nélkül, **két zárt lépésben** (`BEMF_Solve2x2Jacobian`) oldjuk meg:
1. **0. (linearizált) lépés:** az $e_x = 0$ origóbeli meredekséggel ($f'(0) = K_2 T_s / \varepsilon$, négyzetgyökvonás nélkül):
   $$
   \mathbf e^{(0)} = \left(\mathbf A_o + \frac{K_2 T_s}{\varepsilon}\mathbf I\right)^{-1}\mathbf b.
   \tag{39}
   $$
2. **1. egzakt $2\times 2$-es Newton–Raphson finomító lépés:** az $\mathbf e^{(0)}$ pontban kiértékelt $\mathbf H$ Jacobi-mátrixszal:
   $$
   \mathbf H = \mathbf A_o + \operatorname{diag}\!\bigl(f'(e_\alpha^{(0)}),\ f'(e_\beta^{(0)})\bigr), \qquad \mathbf e = \mathbf e^{(0)} - \mathbf H^{-1}\bigl[\mathbf A_o\mathbf e^{(0)} + \mathbf f(\mathbf e^{(0)}) - \mathbf b\bigr].
   \tag{40}
   $$

Ebből **fáziskésést okozó aluláteresztő szűrő (LPF) nélkül** adódik a frissített becsült áram, a Super-Twisting integrátor és a megfigyelt nem-ohmos feszültségvektor ($\mathbf v_{\mathrm{obs}}$):

$$
\hat{\mathbf i}^+ = \mathbf i_{\mathrm{cur}} + \mathbf e,
\qquad
\mathbf z^+ = \mathbf z_r + K_2 T_s\boldsymbol\sigma(\mathbf e),
\qquad
\mathbf v_{\mathrm{obs}} = K_1\sqrt{|\mathbf e|}\odot\boldsymbol\sigma(\mathbf e) + \mathbf z^+ + \mathbf u_{L,\alpha\beta}.
\tag{41}
$$

### 6.4. Véges differenciás keresőtáblás fázisdetektor, PI-PLL és pergésmentes állapotmegtartás
Ahelyett, hogy az indukált feszültséget tisztán $q$-irányúnak feltételeznénk ($\operatorname{atan2}$), a középponti keresőtáblás feszültségmodellt kiértékeljük $\theta_c - \delta_s$ és $\theta_c + \delta_s$ szögeknél is ($\delta_s = 0{,}33^\circ = 0{,}00576\ \text{rad}$, egyetlen $\sin/\cos$ forgatással előállítva a jelöltszögeket!). Ebből a modellfeszültség lokális **szögérzékenységi vektora ($\mathbf s$, egysége $\text{V/rad}$)**, a feszültségreziduum ($\mathbf r$) és a regularizált legkisebb négyzetes szöghiba ($e$, egysége $\text{rad}$):

$$
\mathbf s = \frac{\mathbf v(\theta_c + \delta_s) - \mathbf v(\theta_c - \delta_s)}{2\delta_s},
\qquad
\mathbf r = \mathbf v_{\mathrm{obs}} - \mathbf v(\theta_c),
\tag{42}
$$

$$
e_{\mathrm{raw}} = \frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2 + 10^{-6}},
\qquad
e = \operatorname{sat}_{10^\circ}(e_{\mathrm{raw}}).
\tag{43}
$$

- **Megfigyelhetőségi kapu:** korrekció csak $\|\mathbf s\| > S_{\mathrm{SMO,\min}} = 0{,}1\ \text{V/rad}$ esetén engedélyezett (különben $e=0$).
- **PI-PLL (`BEMF_UpdatePLL`):** $K_{P,\mathrm{S}} = 209\ \text{s}^{-1}$, $K_{I,\mathrm{S}} = 55\,674\ \text{s}^{-2}$, $\omega_{\max} = 2513{,}27\ \text{rad/s}$ ($6000\ \text{min}^{-1}$):

$$
v^* = \operatorname{sat}_{\omega_{\max}}\bigl(v + K_{I,\mathrm{S}} e T_s\bigr),
\qquad
\omega_{\mathrm{int}}^+ = \operatorname{sat}_{\omega_{\max}}\bigl(v^+ + K_{P,\mathrm{S}} e\bigr),
\qquad
\theta^+ = W\bigl(\theta + \omega_{\mathrm{int}}^+ T_s\bigr).
\tag{44}
$$

A koordinátor és a FOC felé publikált sebesség **magának a $v^+$ integrátornak az értéke** ($\omega^+ = v^+$), így a proporcionális korrekció ($K_{P,\mathrm{S}}e$) zaja nem jut át a sebességjelbe!
- **Konvergált `BEMF` állapot pergésmentes megtartása:** az SMO akkor lép `BEMF_START (2) -> BEMF (5)` állapotba, ha $\|\mathbf s\| > 0{,}1\ \text{V/rad}$, $|e_{\mathrm{raw}}| \le 10^\circ$ és a sebesség nem telített; ha azonban már elérte a `BEMF (5)` állapotot, akkor egy-egy ciklusnyi $\pm 10^\circ$-os korrekciótelítés alatt is **megtartja a `BEMF (5)` állapotot**, amíg $\|\mathbf s\| > 0{,}1\ \text{V/rad}$ és `!SpeedSaturated`.

![Az implicit, teljes fluxustérképes Super-Twisting SMO működési elve](<abrak/figures/chapter8/fig_8_4_midpoint_smo_and_cayley.png>)

*7. ábra: Az implicit, LPF nélküli Super-Twisting SMO felépítése: a normatartó Cayley-forgatású $\mathbf z_r$ integrátor, az 1-lépéses $2\times 2$-es Newton–Raphson árammegfigyelő és a $\theta_c \pm 0{,}33^\circ$ véges differenciás keresőtáblás fázisdetektor.*

---

## 7. A 8-állapotú hibrid koordinátor, inaktív ági előtöltés és ugrásvédelem (`sensorless_main.c`)

### 7.1. Sebességhiszterézis és a 8 állapot (`tSensorlessMainState`)
A két megfigyelőág közötti váltást $300\ \text{min}^{-1}$ ($\omega_{\mathrm{low}} = 125{,}66\ \text{rad/s}$) és $400\ \text{min}^{-1}$ ($\omega_{\mathrm{high}} = 167{,}55\ \text{rad/s}$) közötti hiszterézis vezérli:
- **Felváltás (`HFI -> SMO`):** csak konvergált, megerősített pólusú HFI állapotból (`MainState == SENSORLESS_MAIN_STATE_HFI`), ha $|\omega| \ge 400\ \text{min}^{-1}$.
- **Visszaváltás (`SMO -> HFI`):** ha az előző állapot `BEMF` vagy `BEMF_START` volt és $|\omega| < 300\ \text{min}^{-1}$, a koordinátor $N_{\mathrm{warm}} = 8$ ciklusos ($0{,}8\ \text{ms}$) `TRANS (4)` előtöltéssel vált vissza HFI-re.

### 7.2. Inaktív ági előtöltés (`BEMF_Track`, `HFI_Track`) és ugrásvédelem
1. **`BEMF_Track` (SMO előtöltése HFI üzem alatt, $0$ LUT-hívással, $0\ \text{B}$ veremmel):**
   Míg a HFI aktív, a négymintás ablak átlagából (amelyből a $2{,}5\ \text{kHz}$-es vivő kiesik) ciklusonként előtöltjük az SMO áramát és Super-Twisting integrátorát, majd a $2$-ciklusos átlagkésést $1{,}5\,\omega T_s$ Cayley-forgatással előretoljuk az aktuális intervallum-középpontra:

$$
\hat{\mathbf i}_{\mathrm{SMO}} = \frac{1}{4}\sum_{j=0}^3 \mathbf i_j,
\qquad
\mathbf z_{\mathrm{SMO}} = \mathbf R_{\mathrm{Cayley}}(1{,}5\,\omega T_s)\!\left(\frac{1}{4}\sum_{j=0}^3 \mathbf u_j - R_s\hat{\mathbf i}_{\mathrm{SMO}}\right).
\tag{45}
$$

2. **`HFI_Track` és 8 ciklusos `TRANS` előtöltés (SMO $\to$ HFI visszaváltáskor):**
   SMO üzem alatt a HFI átveszi az SMO szögét és sebességét, és megőrzi a már igazolt `PoleConfirmed = TRUE` zászlót. Amikor $|\omega| < 300\ \text{min}^{-1}$ alá csökken, elindul a $2{,}5\ \text{kHz}$-es vivőinjektálás: az első 4 előtöltési ciklusban (`HFIWarmupTicks = 8..5`) csak az áram/feszültség FIFO-k töltődnek fel (LUT-hívás nélkül), a második 4 ciklusban (`4..1`) feltöltődik a `ResponseBuffer`, az utolsó (`1.`) előtöltési cikluson pedig a tényleges 4-mintás költséggel és érzékenységgel inicializálódnak a PLL szűrői (`FilteredCost`, `FilteredErrorSquared`, `FilteredSensitivity`), majd a 9. cikluson lökésmentesen záródik a HFI-PLL!
3. **SMO szögugrás-védelem ($\Delta\theta_{\mathrm{jump}} > 30^\circ$):**
   Ha egy SMO-ciklusban $|W_\pi(\theta_{\mathrm{SMO}}^+ - \theta_{\mathrm{pred}})| > 30^\circ$, a koordinátor elveti a hibás szöget és visszaállítja $\theta_{\mathrm{pred}}$-et:
   - Ha $|\omega| \le 1200\ \text{min}^{-1}$ (a HFI sebességhatárán belül): 7 ciklusos HFI `RECOVERY (6)` előtöltést indít.
   - Ha $|\omega| > 1200\ \text{min}^{-1}$: nem kényszerít HFI-visszaváltást (ami $1200\ \text{min}^{-1}$-re csonkolná a sebességet), hanem `BEMF_Track`-kel újra-előtölti az SMO-t az előrejelzett szögön és `BEMF_START (2)` állapotban marad.

![A 8-állapotú hibrid koordinátor és a lökésmentes előtöltés](<abrak/figures/chapter8/fig_8_5_state_machine_and_isr_timing.png>)

*8. ábra: A 8-állapotú hibrid koordinátor (`tSensorlessMainState`), a $300 / 400\ \text{min}^{-1}$-es sebességhiszterézis, az inaktív ági előtöltés (`BEMF_Track` és 8 ciklusos `TRANS` HFI-előtöltés), valamint a $>30^\circ$-os szögugrás-védelem.*

---

## 8. Próbapadi validációs eredmények és kulcsszámok a bemutatóhoz

A véglegesített C-kódot a kéttekercselésű EPS-próbapadon négy átfogó, $100\ \mu\text{s}$-os ($10\ \text{kHz}$-es) gyors XCP-telemetriájú méréssel igazoltuk (összesen **$586{,}8\ \text{s}$ / $5\,868\,037$ gyors minta**), és a dokumentált profilablakok és mérőszámok szerint összevetettük a korábbi első $100\ \mu\text{s}$-os ellenőrző méréssorozattal:

| Próbapadi mérés (véglegesített ECU-kód vs. első ellenőrző mérés) | Időtartam / Mintaszám | Hibamentes arány (`Err == 0`) | `RECOVERY` (`MainState=6`) | HFI $\Delta\theta$ átlag ± szórás (**RMS**) | SMO $\Delta\theta$ átlag ± szórás (**RMS**) | $100\ \mu\text{s}$ váltási lökés medián (max.) | H1 CPU-terhelés átlag / csúcs |
|:---|---:|---:|---:|---:|---:|---:|---:|
| **1. Hibrid validáció** ($\pm 4000\ \text{min}^{-1}$, $25\ \text{N}\,\text{m}$-ig) | $151{,}6\ \text{s}$ ($1\,516\,231$) | **$100\%$** (`STABLE`, 28 állapotváltás) | **$0\ \text{ciklus}$** | $+1{,}07^\circ \pm 3{,}40^\circ$ (**$3{,}56^\circ$**)<br>*(első mérés: $3{,}56^\circ$)* | $+1{,}73^\circ \pm 2{,}41^\circ$ (**$2{,}96^\circ$**)<br>*(első mérés: $3{,}73^\circ$; $\pm 4000\ \text{min}^{-1}$ üresj.: **$0{,}94\ldots 0{,}96^\circ$**)* | HFI$\to$SMO: $0{,}11^\circ$ ($0{,}20^\circ$)<br>SMO$\to$HFI 1. lépés: $0{,}07^\circ$ ($0{,}12^\circ$), 8 ciklus: $0{,}21^\circ$ | $9{,}43\%$ ($28\ldots 31\ \mu\text{s}$) / $13\%$ ($39\ldots 42\ \mu\text{s}$) |
| **2. Nagy sebességű profil** ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$) | $62{,}9\ \text{s}$ ($629\,142$) | **$100\%$** (`STABLE`, 14 váltás; első mérés: $99{,}99\%$) | **$0\ \text{ciklus}$** | $+0{,}23^\circ \pm 5{,}71^\circ$ (**$5{,}72^\circ$**)<br>*(első mérés: $5{,}74^\circ$)* | $-0{,}33^\circ \pm 5{,}43^\circ$ (**$5{,}44^\circ$**)<br>*(első mérés: $5{,}97^\circ$; $\pm 4000\ \text{min}^{-1}$ üresj.: **$0{,}98\ldots 1{,}04^\circ$**)* | HFI$\to$SMO: $0{,}04^\circ$ ($0{,}11^\circ$)<br>SMO$\to$HFI 1. lépés: $0{,}02^\circ$ ($0{,}03^\circ$), 8 ciklus: $0{,}11^\circ$ | $9{,}18\%$ ($27\ldots 31\ \mu\text{s}$) / $13\%$ ($39\ldots 42\ \mu\text{s}$) |
| **3. Öt EPS vezetési ciklus** (Parkolás 120/250/350, Kitérő 540, Nyolcas pálya) | $122{,}1\ \text{s}$ ($1\,221\,105$) | **$100\%$** (`STABLE`, 53 állapotváltás) | **$0\ \text{ciklus}$** (első mérés: 3 ciklus) | $-1{,}37^\circ \pm 4{,}18^\circ$ (**$4{,}39^\circ$**)<br>*(első mérés: $4{,}67^\circ$)* | $-0{,}03^\circ \pm 3{,}80^\circ$ (**$3{,}80^\circ$**)<br>*(első mérés: $4{,}12^\circ$; Teljes RMS: **$4{,}02^\circ$** vs. $4{,}32^\circ$)* | HFI$\to$SMO: $0{,}10^\circ$ ($0{,}24^\circ$)<br>SMO$\to$HFI 1. lépés: $0{,}06^\circ$ ($0{,}10^\circ$), 8 ciklus: $0{,}20^\circ$ | $8{,}88\%$ ($26\ldots 30\ \mu\text{s}$) / $13\%$ ($39\ldots 42\ \mu\text{s}$) |
| **4. Kezdőszög-sorozat** (35 állóhelyzeti hidegindítás a teljes villamos perióduson) | $250{,}2\ \text{s}$ ($2\,501\,559$) | **$100\%$** (`STABLE`) | **$0\ \text{ciklus}$** | Beállt ablak: **$1{,}85^\circ$ RMS** (első mérés: $2{,}04^\circ$)<br>Teljes ($+10\ \text{N}\,\text{m}$-rel): $+0{,}70^\circ \pm 2{,}18^\circ$ (**$2{,}29^\circ$**, első mérés: $2{,}61^\circ$) | — | **35/35 (`100%`) északi pólus**<br>Behúzás: **$10{,}6\ldots 16{,}9\ \text{ms}$** (medián $11{,}71\ \text{ms}$, átlag $12{,}58\ \text{ms}$; első mérés max: $42{,}81\ \text{ms}$) | $8{,}42\%$ ($25\ldots 28\ \mu\text{s}$) / $13\%$ ($39\ldots 42\ \mu\text{s}$) |

### Az 5 próbapadi EPS-kormányzási profil külön-külön értékelése (a két felvétel megfelelő aktív profilablakain):
1. **Parkolási kormányzás, $120\ ^\circ/\text{s}$ ($2{,}50\ldots 37{,}65\ \text{s}$, $35{,}1\ \text{s}$, $\pm 700\ \text{min}^{-1}$, $\pm 20\ \text{N}\,\text{m}$):** HFI $\text{RMS} = 4{,}22^\circ$ (első mérés: $4{,}32^\circ$), SMO $\text{RMS} = 3{,}83^\circ$ (első mérés: $3{,}75^\circ$), teljes $\text{RMS} = \mathbf{3{,}88^\circ}$ (első mérés: $3{,}81^\circ$).
2. **Parkolási kormányzás, $250\ ^\circ/\text{s}$ ($39{,}84\ldots 56{,}65\ \text{s}$, $16{,}8\ \text{s}$, $\pm 1400\ \text{min}^{-1}$, $\pm 20\ \text{N}\,\text{m}$):** HFI $\text{RMS} = 5{,}91^\circ$ (első mérés: $6{,}28^\circ$), SMO $\text{RMS} = 4{,}04^\circ$ (első mérés: $4{,}77^\circ$), teljes $\text{RMS} = \mathbf{4{,}20^\circ}$ (első mérés: $4{,}89^\circ$).
3. **Parkolási kormányzás, $350\ ^\circ/\text{s}$ ($58{,}84\ldots 73{,}35\ \text{s}$, $14{,}5\ \text{s}$, $\pm 2050\ \text{min}^{-1}$, $\pm 20{,}6\ \text{N}\,\text{m}$):** HFI $\text{RMS} = 6{,}07^\circ$ (első mérés: $8{,}36^\circ$), SMO $\text{RMS} = 3{,}86^\circ$ (első mérés: $4{,}69^\circ$), teljes $\text{RMS} = \mathbf{4{,}06^\circ}$ (első mérés: $5{,}05^\circ$).
4. **Kitérő manőver, $540\ ^\circ/\text{s}$ ($75{,}45\ldots 83{,}35\ \text{s}$, $7{,}9\ \text{s}$, $\pm 2750\ \text{min}^{-1}$, $\pm 11{,}2\ \text{N}\,\text{m}$):** HFI $\text{RMS} = 10{,}95^\circ$ (első mérés: $13{,}57^\circ$), SMO $\text{RMS} = 3{,}21^\circ$ (első mérés: $3{,}53^\circ$), teljes $\text{RMS} = \mathbf{4{,}40^\circ}$ (első mérés: $5{,}15^\circ$).
5. **Nyolcas alakú profil ($85{,}57\ldots 120{,}77\ \text{s}$, $35{,}2\ \text{s}$, $\pm 2730\ \text{min}^{-1}$ + tartós HFI ívmenet):** HFI $\text{RMS} = 4{,}78^\circ$ (első mérés: $4{,}96^\circ$), SMO $\text{RMS} = 3{,}62^\circ$ (első mérés: $3{,}82^\circ$), teljes $\text{RMS} = \mathbf{4{,}46^\circ}$ (első mérés: $4{,}64^\circ$).

*(Megjegyzés: ha a ciklusok közötti $2{,}2\ \text{s}$-os állóhelyzeti HFI-szüneteket is beleszámítjuk a ciklusablakokba, a HFI RMS $3{,}53\ldots 5{,}01^\circ$, a teljes ciklus-RMS pedig $3{,}77\ldots 4{,}45^\circ$; a teljes $122{,}1\ \text{s}$-os felvétel egyesített RMS-hibája mindkét bontásban pontosan **$4{,}02^\circ$** az első ellenőrző mérés $4{,}32^\circ$-os értékével szemben.)*

![A 100 us-os próbapadi ellenőrző méréssorozatok összehasonlítása](<abrak/figures/chapter10/fig_10_11_final_v2_verification.png>)

*9. ábra: A két próbapadi kampány összevetése. (a) Indításonkénti HFI-RMS a követésbe lépés után $0{,}25\ldots0{,}75\ \text{s}$ között. (b) Behúzási idő indításonként. (c) Terheletlen SMO-követési minták fordulatszámsávonkénti átlaga és szórása. (d) Az aktív kormányzási ablakok és a teljes felvételek követési mintáinak RMS-értéke.*

![A hosszú hibrid alapfelvétel szöghibájának eloszlása és áramfüggése](<abrak/figures/chapter10/fig_10_3_startup_polarity_and_high_torque_hfi.png>)

*10. ábra: A teljes üzemi tartományú hibrid validációs profil szöghiba-eloszlása és áramfüggő statisztikája a próbapadon.*

### Beágyazott erőforrásmérleg (AURIX TC36x, Core 1 CAT1 ISR):
- **Statikus veremigény (`tricore-gcc -O2 -mcpu=tc36xx -fno-short-enums`):**
  - `Emotor_FastProc`: **$96\ \text{B}$** | `Emotor_DQCurrentCtrl`: **$32\ \text{B}$** | `Emotor_Sensorless_Main_Update` / `Inject` / `BEMF_Track`: **$0\ \text{B}$**.
  - `Emotor_Sensorless_HFI_Calculate` fa: **$144\ \text{B}$** ($120\ \text{B}$ + $24\ \text{B}$ `HFI_IntegrateCandidateFromFlux`) $\Rightarrow$ teljes `FastProc + HFI` részlánc: **$240\ \text{B}$** (a $1024\ \text{B}$-os MPU-keret $23{,}4\%$-a).
  - `Emotor_Sensorless_BEMF_Calculate` fa: **$128\ \text{B}$** ($96\ \text{B}$ + $32\ \text{B}$ `BEMF_EvaluateMidpointModel`) $\Rightarrow$ teljes `FastProc + SMO` részlánc: **$224\ \text{B}$** (a $1024\ \text{B}$-os MPU-keret $21{,}9\%$-a).
- **Futásidő:** a H1 `FastProc` átlagos futásideje $26{,}6\ldots29{,}6\ \mu\text{s}$ (a négy felvétel mintaszámmal súlyozott CPU-mérőszáma $8{,}86\%$), abszolút csúcsa mind a $5{,}87$ millió mintán **$13\%$ ($39\ldots 42\ \mu\text{s}$)** a $100\ \mu\text{s}$-os periódusból.
