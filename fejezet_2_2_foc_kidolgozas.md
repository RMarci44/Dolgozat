# 5.2. IPMSM mezőorientált szabályozása (FOC)

Az 5.1. alfejezetben bemutatott differenciálegyenlet-rendszer, a mágneses szaliencia, a differenciális induktivitás tenzor, valamint a kiterjesztett belső indukált feszültség modellje teremti meg a belső állandómágneses szinkronmotorok (IPMSM) korszerű irányításának alapját. Járműipari villamos szervokormány (EPS) alkalmazásokban a szűk motortér és az alacsony fedélzeti feszültség ($12\ \text{V}$ / $24\ \text{V}$) mellett csúcsüzemben nagy fázisáramok ($200\ \text{A}$ – $230\ \text{A}$) mellett is nagy dinamikát kell elérni [[1]](https://doi.org/10.1109/MCS.2003.1251179). A kormányművi nyomatékhullámosságot és zajt minimális szintre kell szorítani az ISO 26262 szerinti legmagasabb **ASIL-D** szinten [[3]](https://www.iso.org/standard/68383.html).

Ezen elvárások kielégítésének korszerű eszköze a forgó koordinátarendszerben megvalósított **mezőorientált szabályozás (Field-Oriented Control, FOC)**. A mezőorientált elv a Park-transzformáció révén az állórész-feszültségeket és áramokat olyan forgó bázisba transzformálja, amelyben a permanens mágneses fluxus iránya ($d$-tengely) és a nyomatékképző áramkomponens ($q$-tengely) egymástól függetlenül, egyenáramú mennyiségekként válik szabályozhatóvá [[16]](https://doi.org/10.1002/9780470876541).

A beágyazott megvalósításban az FOC algoritmus hierarchikus, **két-időléptékű (two-rate) architektúrára** tagolódik:
1. **Felső szintű referencia-generáló réteg ($T_{slow} = 1\ \text{ms}$):** A járműszintű nyomatékigényből a felügyeleti funkciók állítják elő az optimális áramreferenciákat ($i_d^*, i_q^*$). Ez a szint felel a duális háromfázisú nyomatékmegosztásért, az MTPA trajektóriáért, a zárt hurkú feszültségvezérelt mezőgyengítésért (FW), az MTPV határkezelésért, az áramátlagolásért és a hidegindítási reaktív fűtőáram-generálásért [[35]](https://doi.org/10.1109/IECON.2016.7793556).
2. **Alsó szintű diszkrét áramszabályozó és modulációs réteg ($T_s = 100\ \mu\text{s}$):** A PWM periódushoz szinkronizált gyors szint, amely diszkrét áramszabályozást, modellalapú tenzoros szétcsatolást, vektoros feszültségkorlátozást, visszafejtéses anti-windup védelmet, prediktív szögelőretartást, inverter holtidő kompenzációt és térvektor-modulációt (SVPWM) valósít meg [[50]](https://www.autosar.org/).

---

## 5.2.1. Két-időléptékű FOC kaszkád szabályozási architektúra és EPS hajtáslánci beágyazás

A modern elektromechanikus szervokormányok funkcionális biztonsága a hajtáslánc fizikai redundanciájára épül. A kormányművet közös tengelyű, villamosan függetlenített, duális háromfázisú tekercsrendszerrel és két inverterhíddal ellátott IPMSM hajtja meg. Ez garantálja, hogy egyetlen fázis vagy inverterág kiesése esetén se szűnjön meg a rásegítés, hanem a hajtás limp-home módba váltson [[46]](https://doi.org/10.1109/TPEL.2019.2900599), [[51]](https://doi.org/10.1109/jestpe.2025.3643824).

A két-időléptékű FOC kaszkád architektúrát az 5-9. ábra szemlélteti.

![5-9. ábra: A két-időléptékű EPS mezőorientált szabályozási (FOC) kaszkád architektúra](../outputs/figures/chapter2/fig_5_9_foc_cascade_architecture.png)

*5-9. ábra: A két-időléptékű EPS mezőorientált szabályozási (FOC) kaszkád architektúra felépítése: a lassú (1 ms) referencia-generáló szint (nyomatékszintézis, nyomatékmegosztás, MTPA/FW keresőtáblák, fűtőáram és felügyelet) és a gyors (100 µs) diszkrét áramszabályozó hurok (sebességi PI szabályozók, tenzoros szétcsatolás, prediktív szögelőretartás, holtidő-kompenzáció, SVPWM) kapcsolata a duális háromfázisú IPMSM motorral.*

Az 5-9. ábrán látható áttekintő struktúrában a járműszintű dinamika és a villamos hajtás szabályozása világosan elválik egymástól. A kormánymű felügyeleti rétege a torziós rúd nyomatéka ($T_{bar}$), a kormányszög és szögsebesség ($\theta_{sw}, \dot{\theta}_{sw}$), a menetsebesség ($v_{veh}$), a fedélzeti akkumulátorfeszültség ($U_{DC}$), a rendszerszintű hőmérséklet ($T$), valamint a mechanikai rotorpozíció ($\theta_m$) és fordulatszám ($\omega_m$) alapján határozza meg a pillanatnyi segédnyomaték-igényt ($T_{req}$).

A duális háromfázisú tekercsrendszer miatt az eredő nyomatékigényt a nyomatékmegosztó funkció osztja szét a két független inverterhíd (H1 és H2) számára:

$$T_{ref,1} = \alpha_1 T_{req}, \qquad T_{ref,2} = \alpha_2 T_{req}, \qquad \alpha_1 + \alpha_2 = 1 \tag{5.74}$$

ahol $T_{ref,1}$ és $T_{ref,2}$ az egyes csatornák nyomatékparancsai, míg $\alpha_1, \alpha_2$ a dinamikus megosztási súlytényezők. Hibamentes nominális üzemben a terhelésmegosztás teljesen szimmetrikus, vagyis $\alpha_1 = \alpha_2 = 0{,}5$. A két csatorna azonos termikus igénybevételének biztosítására és a közös állórész-vasmagban fellépő egyenáramú fluxusaszimmetria kivédésére a felső réteg csatornaközi áramátlagolást végez: a számított nyers referenciákból közösített $i_{d1,ref} = i_{d2,ref} = (i_{d1}^* + i_{d2}^*)/2$ és $i_{q1,ref} = i_{q2,ref} = (i_{q1}^* + i_{q2}^*)/2$ parancsok képződnek. Bármely inverterfél, gate-meghajtó vagy áramérzékelő meghibásodása esetén az átlagolás azonnal lekapcsol, a hibás hídfél lezár, az ép csatorna pedig $\alpha = 1{,}0$ súlytényezővel, korlátozott nyomatékburkoló mellett biztosítja a biztonságos egycsatornás vészkormányzást (limp-home mód) [[46]](https://doi.org/10.1109/TPEL.2019.2900599).

A két réteg feladatai és végrehajtási sajátosságai az időléptékekhez illeszkednek:
- **1 ms-os lassú referencia-generáló szint ($T_{slow} = 1\ \text{ms}$):** A mechanikai és kormányművi dinamika időléptékéhez igazodva végzi a komplex, számításigényes feladatokat: a felügyeleti nyomatékszintézist, a 2D interpolációt az előre azonosított MTPA és mezőgyengítési fluxustáblázatokból, az elérhető feszültség- és áramkorlátok felügyeletét, az alacsony hőmérsékleten szükséges hidegindítási reaktív fűtőáram generálását, valamint a munkapontfüggő szabályozási erősítések ütemezését.
- **Interfész és zárolt puffertár:** A lassú ($1\ \text{ms}$) és a gyors ($100\ \mu\text{s}$) szabályozási szintek közötti aszinkron adatcserét kettős pufferelésű (double-buffered), megszakításbiztos memóriatár védi. Ez garantálja, hogy a gyors áramszabályozó hurok soha ne olvasson be részben frissült áramreferenciákat vagy inkonzisztens erősítési együtthatókat a felső szint preemptív futása közben.
- **100 µs-os diszkrét áramszabályozó gyorshurok ($T_s = 100\ \mu\text{s}$):** A villamos hajtás gyors dinamikáját kezelő szint, amely közvetlenül a PWM vivőhullám völgypontjához szinkronizálva fut le ($f_{sw} = 10\ \text{kHz}$). Tartalmazza a fázisáramok analóg-digitális konverzióját, a Clarke- és Park-transzformációkat, a sebességi inkrementális PI szabályozókat, a modellalapú tenzoros szétcsatolást, a fázisszögtartó vektoros feszültségkorlátozást, a visszafejtéses anti-windup integrátorkezelést, a prediktív szögelőretartást, az inverter holtidő kompenzációt és a szimmetrikus térvektor-modulációt (SVPWM) [[50]](https://www.autosar.org/).

---

## 5.2.2. Felső szintű áramreferencia-generálás (Current Reference Generator)

A mezőorientált szabályozásban a motor áramvektorát úgy kell megválasztani, hogy a gép a kért nyomatékot minimális rézveszteséggel, a feszültség- és áramkorlátok betartásával szolgáltassa. A felső szintű áramreferencia-generátor feladata a $T_{ref}$ parancsból a szinkron forgó rendszerbeli $i_d^*$ és $i_q^*$ referenciák előállítása.

Az IPMSM működési tartományait a forgó $dq$ áramsíkon az 5-10. ábra szemlélteti.

![5-10. ábra: Az IPMSM motor működési tartományai a forgó dq áramsíkon](../outputs/figures/chapter2/fig_5_10_operating_regions_dq_plane.png)

*5-10. ábra: Az IPMSM motor működési tartományai a forgó dq áramsíkon: az állórész I_max áramkorlát-köre, a villamos szögsebesség növekedésével zsugorodó feszültségellipszisek, az I. zónabeli MTPA trajektória, a II. zónabeli feszültségszabályozott mezőgyengítés (VCL FW), a IV. zónabeli MTPV határgörbe, a hiperbolikus állandó nyomatékvonalak, valamint az állóhelyzeti hidegindítási reaktív fűtőáram munkapontja.*

Az 5-10. ábrán bemutatott állapottér a kísérletileg azonosított kormányművi motorparaméterek ($p=4$, $\Psi_{PM} = 12{,}55\ \text{mWb}$, $L_d = 80{,}6\ \mu\text{H}$, $L_q = 137{,}7\ \mu\text{H}$, $I_{max} = 200\ \text{A}$, $U_{DC} = 12\ \text{V}$, $U_{max} = U_{DC}/\sqrt{3} \approx 6{,}93\ \text{V}$) alapján határozza meg a hajtás megengedett munkapontjait az egyetlen 3-fázisú csatornára (egy hídegységre) vonatkozó áramsíkon:
- **Áramkorlát-kör ($I_{max} = 200\ \text{A}$):** Az állórész-tekercselés termikus határa és az inverter félvezetőinek biztonságos működési tartománya (SOA) által kijelölt körív ($i_d^2 + i_q^2 \le I_{max}^2$).
- **Állandó nyomatéki hiperbolák:** A motor egyetlen 3-fázisú csatornája által kifejtett stacionárius belső nyomaték ($T_{e,1}$) szintvonalai $2\ \text{Nm}$-től $14\ \text{Nm}$-ig terjednek (a duális tekercsrendszer által a motor tengelyére kifejtett teljes villamos nyomaték ennek kétszerese: $T_{e,total} = 2 \cdot T_{e,1}$, amely a csúcsáramhoz tartozó maximális munkapontban eléri a $25{,}7\ \text{Nm}$-es tengelynyomatékot). Mivel a mágneses szaliencia miatt $L_q > L_d$ (szalienciaarány $\xi_0 = L_q/L_d \approx 1{,}71$), a reluktancia-nyomaték $(L_d - L_q) i_d i_q$ pozitív nyomatéktöbbletet biztosít negatív $d$-tengelyű áramok esetén ($i_d < 0$). Ezért az izo-nyomatéki vonalak a negatív $d$-tengely felé hajlanak.
- **Feszültségellipszisek és középpont:** A forgórész villamos szögsebességének ($\omega_e = p \omega_m$) növekedésével a feszültséghatárolt ellipszisek tengelyei ($a = U_{max}/(\omega_e L_d)$, $b = U_{max}/(\omega_e L_q)$) folyamatosan zsugorodnak. Közös geometriai középpontjuk a negatív valós tengelyen fekvő $(-\Psi_{PM}/L_d, 0) = (-155{,}7\ \text{A}, 0)$ pont. Mivel a középpont távolsága az origótól $|-\Psi_{PM}/L_d| = 155{,}7\ \text{A}$ szigorúan kisebb a megengedett csúcsáramnál ($I_{max} = 200\ \text{A}$), a vizsgált gép a **mély mezőgyengítésre képes (infinitely field-weakenable)** IPMSM kategóriába tartozik. Ennek kiemelkedő gyakorlati jelentősége, hogy a feszültségellipszis középpontja az áramkorláton belül helyezkedik el, így a motor villamosan nem rendelkezik elméleti fordulatszám-korláttal, és a mezőgyengítés folyamatosan átvezet az MTPV tartományba.
- **I. Zóna (MTPA trajektória, A és B pont):** Alacsony és közepes fordulatszámokon a szabályozó a zöld MTPA trajektóriát követi. Az A pont egy reprezentatív segédnyomatéki munkapontot jelöl ($T_{e,1} = 4{,}5\ \text{Nm}$, $i_d \approx -20{,}0\ \text{A}$, $i_q \approx 58{,}5\ \text{A}$, $|I| \approx 61{,}8\ \text{A}$). A csúcsáramhoz tartozó B pontban ($I_{max} = 200\ \text{A}$, $i_d = -96{,}8\ \text{A}$, $i_q = 175{,}0\ \text{A}$, $T_{e,1,max} \approx 14\ \text{Nm}$) a motor eléri a maximális áram melletti alapsebességet ($n_{base,max} \approx 700\ \text{min}^{-1}$), ahol a sötétkék $700\ \text{min}^{-1}$-es feszültségellipszis pontosan érinti az MTPA görbe végpontját.
- **II. Zóna (Feszültségvezérelt mezőgyengítés, C pont):** Az alapsebesség felett ($n > 700\ \text{min}^{-1}$ csúcsterhelésnél) a feszültségellipszis metszi az áramkört. A zárt hurkú feszültségszabályozott mezőgyengítés (VCL FW) a kék körív mentén forgatja el az áramvektort a negatív $d$-tengely felé, fenntartva az $I_{max} = 200\ \text{A}$ amplitúdót. A C pont az $n = 1200\ \text{min}^{-1}$ fordulatszámhoz tartozó mezőgyengítési állapotot szemlélteti ($i_d \approx -160\ \text{A}$, $i_q \approx 120\ \text{A}$, $T_{e,1} \approx 11\ \text{Nm}$, azaz csatornánkénti $11\ \text{Nm}$, összesen $22\ \text{Nm}$).
- **IV. Zóna (MTPV trajektória, D és F pont):** A fordulatszám további emelkedésével az áramkör és a feszültségellipszis metszéspontja eléri a narancssárga MTPV görbe D átadási pontját ($n_{MTPV} \approx 1720\ \text{min}^{-1}$, $i_d = -188{,}3\ \text{A}$, $i_q = 67{,}3\ \text{A}$, $T_{e,1} \approx 9{,}4\ \text{Nm}$). E sebesség felett az áramkorlát kerületén maradva a nyomaték drasztikusan visszaesne; az optimális nyomatékképzéshez az áramvektornak el kell hagynia a $200\ \text{A}$-es kört, és a feszültségellipsziseket érintő MTPV pályán kell befelé tartania a $(-155{,}7\ \text{A}, 0)$ feszültségközéppont irányába. Ennek révén a motor a magas fordulatszám-tartományban is jelentős nyomatékot szolgáltat: a névleges $n = 2100\ \text{min}^{-1}$ sebességnél a hajtás az F munkapontban ($i_d = -178{,}4\ \text{A}$, $i_q = 55{,}6\ \text{A}$, $|I| = 186{,}9\ \text{A}$) $T_{e,1} = 7{,}59\ \text{Nm}$ nyomatékot fejt ki (összesen $T_{e,total} \approx 15{,}2\ \text{Nm}$). A dinamikus kormányzási $2500\ \text{min}^{-1}$-es sebességnél $T_{e,1} = 6{,}32\ \text{Nm}$ (összesen $12{,}6\ \text{Nm}$), míg a maximális folyamatos $3000\ \text{min}^{-1}$-es végsebességnél még $T_{e,1} = 5{,}23\ \text{Nm}$ nyomaték érhető el (összesen $10{,}5\ \text{Nm}$).
- **Hidegindítási reaktív fűtési munkapont (E pont):** Dermedt kormánymű esetén ($-20^\circ\text{C}$ alatt) a hajtás álló helyzetben az E pontba áll be ($i_{d,heat} = -150\ \text{A}$, $i_q \approx 0\ \text{A}$), ahol zérus tengelynyomaték mellett, tisztán Joule-hővel előmelegíti a motort és a kormánymechanikát.

### MTPA optimalizálás (I. zóna)

Az alapfordulatszám alatti I. zónában az áramkorlát ($i_d^2 + i_q^2 \le I_{max}^2$) mellett a rézveszteségek minimalizálását a **maximális nyomaték/áram (MTPA)** trajektória biztosítja [[18]](https://doi.org/10.1109/28.60058). Konstans paraméterek mellett az analitikus megoldás az $I_a = \sqrt{i_d^2 + i_q^2}$ áramamplitúdó függvényében:

$$i_d = \frac{\Psi_{PM}}{4(L_q - L_d)} - \sqrt{\frac{\Psi_{PM}^2}{16(L_q - L_d)^2} + \frac{I_a^2}{2}} \tag{5.75}$$

Mivel $L_q > L_d$, a hosszirányú áram negatív ($i_d < 0$). A nyomatékképző keresztirányú áramparancs:

$$i_{q,ref} = \frac{2 T_{ref}}{3 p \left[ \Psi_{PM} + (L_d - L_q) i_{d,ref} \right]} \tag{5.76}$$

A vasmag telítődése és a kereszttelítődés miatt az induktivitások munkapontfüggők ($L_d(i_d, i_q), L_q(i_d, i_q)$) [[39]](https://doi.org/10.1109/TIA.2003.816538). Emiatt a beágyazott szoftver 2D fluxustérképeken előzetesen kiértékelt keresőtáblákra vagy adaptív jelinjektálásra épül [[35]](https://doi.org/10.1109/IECON.2016.7793556), [[52]](https://doi.org/10.1109/TPEL.2012.2195203), [[54]](https://doi.org/10.1109/tte.2016.2528505):

$$(i_d^*, i_q^*) = \arg\min_{(i_d, i_q)} \left( i_d^2 + i_q^2 \right) \quad \text{feltéve, hogy} \quad \frac{3}{2} p \left[ \lambda_d(i_d, i_q) i_q - \lambda_q(i_d, i_q) i_d \right] = T_{ref} \tag{5.77}$$

### Feszültségellipszisek és zárt hurkú mezőgyengítés (II. zóna)

A szögsebesség növekedésével a belső indukált feszültség emelkedik, és SVPWM modulációnál $U_{max} = U_{DC} / \sqrt{3} \approx 6{,}93\ \text{V}$ határt szab:

$$u_d^2 + u_q^2 \le U_{max}^2 \implies \left( R_s i_d - \omega_e \lambda_q \right)^2 + \left( R_s i_q + \omega_e \lambda_d \right)^2 \le \left( \frac{U_{DC}}{\sqrt{3}} \right)^2 \tag{5.78}$$

Elhanyagolható állórész-ellenállás ($R_s \approx 0$) mellett az összefüggés a $(-\Psi_{PM}/L_d, 0) = (-155{,}7\ \text{A}, 0)$ középpontú feszültségellipszisre egyszerűsödik.

Az alapsebesség felett a rendszer zárt hurkú **feszültségszabályozott mezőgyengítést (VCL FW)** alkalmaz [[36]](https://doi.org/10.1109/IPEC.2010.5543323). A feszültségvektor nagyságát ($U_{mag} = \sqrt{u_d^{*2} + u_q^{*2}}$) összevetve a határral:

$$\Delta i_{d,FW} = K_{p,fw} \left( U_{max,ref} - U_{mag} \right) + K_{i,fw} \int \left( U_{max,ref} - U_{mag} \right) dt \tag{5.79}$$

$$i_d^* = \min\left( i_{d,MTPA}^*, \, \Delta i_{d,FW} \right), \qquad U_{max,ref} = k_v \frac{U_{DC}}{\sqrt{3}}$$

ahol $k_v \approx 0{,}90 - 0{,}95$. A negatív $\Delta i_{d,FW}$ áram gyengíti az eredő fluxuskapcsolódást, visszaszorítva a feszültséget az inverter határa alá.

### MTPV határ (IV. zóna) és hidegindítási fűtőáram

Nagy fordulatszámokon ($n > 1720\ \text{min}^{-1}$ csúcsterhelésnél) a feszültségellipszisek szűkülése miatt a munkapont átlép az MTPV trajektóriára [[19]](https://doi.org/10.1109/28.739016), [[53]](https://doi.org/10.1109/ISIE.2010.5637031):

$$i_{d,MTPV} = -\frac{\Psi_{PM}}{L_d} + \frac{L_q \Psi_{PM} - \sqrt{(L_q \Psi_{PM})^2 + 8(L_q - L_d)^2 \left(\frac{U_{max}}{\omega_e}\right)^2}}{4 L_d (L_q - L_d)} \tag{5.80}$$

Az MTPV görbe a feszültségközéppont felé tart, biztosítva a maximális nyomatékot a megengedett feszültségkereten belül.

Hidegindításkor ($-20^\circ\text{C}$ alatt) a hajtás álló helyzetben reaktív $d$-tengelyű fűtőáramot ($i_{d,heat} = -150\ \text{A}$) injektál:

$$i_{d,heat} = -\sqrt{I_{max}^2 - i_q^{*2}} - i_{d,MTPA}^*, \qquad P_{loss} = \frac{3}{2} R_s \left( (i_{d,MTPA}^* + i_{d,heat})^2 + i_q^{*2} \right) \tag{5.81}$$

ahol $R_s$ az állórész-ellenállás. Mivel $i_q \approx 0 \implies T_e \approx 0$, a teljesítmény tisztán Joule-hővé alakul, lökésmentesen melegítve a szerkezetet. Kormányzáskor a fűtőáram azonnal leépül.

---

## 5.2.3. Belső gyors áramszabályozó hurkok és szétcsatolás (Current Control Loop)

A $100\ \mu\text{s}$-os gyorsciklusban futó áramszabályozónak a nemlineáris keresztcsatolásokat kompenzálva kell nagy dinamikájú áramkövetést biztosítania [[37]](https://doi.org/10.1109/28.658735), [[44]](https://doi.org/10.1109/28.845057).

A szétcsatolt áramszabályozó struktúráját az 5-11. ábra szemlélteti.

![5-11. ábra: A szétcsatolt dq áramszabályozó hurok blokkdiagramja](../outputs/figures/chapter2/fig_5_11_decoupled_current_control_loop.png)

*5-11. ábra: A szétcsatolt dq áramszabályozó hurok blokkdiagramja: a sebességi alakú diszkrét PI áramszabályozók, a differenciális induktivitás tenzort és sebességfeszültségeket tartalmazó nemlineáris előrecsatolás, a fázisszöget megőrző vektoros feszültségkorlátozás, a visszafejtéses (back-calculation) integrátor telítésgátlás, valamint a telítésfüggő Gain Scheduling erősítésütemezés integrált felépítése.*

Az 5-11. ábrán látható szabályozási körben a felső rétegből érkező $i_d^*$ és $i_q^*$ áramreferenciákból a mért és Park-transzformált $i_d, i_q$ visszacsatolt jelek levonásával képződik az $e_d, e_q$ hibajel. A szabályozási beavatkozást diszkrét sebességi alakú PI szabályozók végzik. Mivel a motor villamos egyenleteiben a $d$- és $q$-tengelyek között erős fordulatszám- és áramfüggő keresztcsatolás lép fel, a dinamika linearizálására modellalapú előrecsatolás szolgál.

A szabályozó kimenetén összeadódó nyers feszültségparancsokat ($u_d^*, u_q^*$) az inverter véges egyenfeszültsége miatt vektoros feszültségkorlátozó határolja le. Ha az inverter feszültségtelítésbe kerül, a korlátozó által levágott feszültségkülönbség ($\Delta \mathbf{u}$) a visszafejtéses (back-calculation) ágon keresztül dinamikusan visszahat a PI szabályozók integrátortagjaira, megelőzve az integrátortelítődést (anti-windup). Végül a telítéskorrigált feszültségvektor inverz Park-transzformáció és inverter holtidő kompenzáció után jut a térvektor-modulátorhoz (SVPWM). A szabályozási sávszélesség állandóságát a munkapontfüggő differenciális induktivitások alapján működő erősítésütemező (Gain Scheduling) garantálja.

### Diszkrét sebességi alakú PI szabályozó

A beágyazott algoritmus a numerikusan stabil sebességi inkrementális formulát alkalmazza:

$$u_{x,PI}(k) = u_{x,PI}(k-1) + K_p \left[ e_x(k) - e_x(k-1) \right] + K_i T_s e_x(k), \qquad x \in \{d, q\} \tag{5.82}$$

ahol $e_x(k) = i_x^*(k) - i_x(k)$ a hibajel, $T_s = 100\ \mu\text{s}$ a mintavételi idő. A sebességi alak révén erősítésváltáskor az integrált kimenet átskálázható ($u_{int,new} = u_{int,old} \cdot K_{i,new}/K_{i,old}$), elkerülve a tranzienseket.

### Modellalapú nemlineáris szétcsatolás

A tengelyek közötti keresztcsatolások feloldására a differenciális induktivitás tenzort és a 2D fluxuskapcsolódásokat alkalmazó előrecsatolás szolgál:

$$\begin{aligned}
u_d^* &= u_{d,PI} + R_s i_d^* + L_{dd}(i_d, i_q)\frac{di_d^*}{dt} + L_{dq}(i_d, i_q)\frac{di_q^*}{dt} - \omega_e \lambda_q(i_d, i_q) \\
u_q^* &= u_{q,PI} + R_s i_q^* + L_{qq}(i_d, i_q)\frac{di_q^*}{dt} + L_{qd}(i_d, i_q)\frac{di_d^*}{dt} + \omega_e \lambda_d(i_d, i_q)
\end{aligned} \tag{5.83}$$

ahol $R_s$ az állórész-ellenállás. A derivált áramtagok meredekségét gradienskorlát ($|di/dt| \le 120\,000\ \text{A/s}$) korlátozza. A sebességi feszültségek kiolvasása a kereszttelítődés hatását és a térbeli harmonikusokat ($2\theta, 4\theta, 6\theta$) is maradéktalanul kompenzálja [[45]](https://doi.org/10.1109/TPEL.2022.3155243).

### Vektoros feszültségkorlátozás és anti-windup védelem

Inverter-telítéskor a parancsolt feszültség fázisszögét meg kell őrizni. A szabályozó **vektoros feszültségkorlátozást** valósít meg a feszültségkihasználtság ($u_{util} = \|\mathbf u_{dq}^*\| / U_{max}$) alapján:

$$\mathbf u_{dq,sat}^* = \begin{cases} \mathbf u_{dq}^*, & \text{ha } \|\mathbf u_{dq}^*\| \le U_{max} \\ \dfrac{U_{max}}{\|\mathbf u_{dq}^*\|} \mathbf u_{dq}^*, & \text{ha } \|\mathbf u_{dq}^*\| > U_{max} \end{cases} \tag{5.84}$$

Az integrátor telítődését visszafejtéses (back-calculation) kompenzáció akadályozza meg:

$$\mathbf u_{dq,PI,corr} = \mathbf u_{dq,PI} + K_{aw} \left( \mathbf u_{dq,sat}^* - \mathbf u_{dq}^* \right) \tag{5.85}$$

A szabályozó enyhe telítésnél ($1{,}00 < u_{util} \le 1{,}05$) rögzíti a $q$-integrátort a $d$-tengely javára, míg erős túltelítésnél ($u_{util} > 1{,}05$) integrátorlecsengést és vészhelyzeti mezőgyengítési áramot ($-145\ \text{A}$) aktivál [[38]](https://doi.org/10.1109/CPE.2009.5156047).

### Telítésfüggő Gain Scheduling

Az állandó zárt hurkú sávszélességhez IMC elv alapján $K_p = \omega_{bw} L_{diff}$ és $K_i = \omega_{bw} R_s$ szükséges, ahol $R_s$ az állórész-ellenállás. Mivel nagy áramnál a differenciális induktivitás csökken [[39]](https://doi.org/10.1109/TIA.2003.816538), a szoftver **Gain Scheduling** ütemezést végez a differenciális tenzor alapján:

$$K_{p,d}(i_d, i_q) = \omega_{bw} L_{dd}(i_d, i_q), \qquad K_{p,q}(i_d, i_q) = \omega_{bw} L_{qq}(i_d, i_q), \qquad K_i = \omega_{bw} R_s(T) \tag{5.86}$$

garantálva az egyenletes dinamikát a teljes tartományban [[40]](https://doi.org/10.1109/ACCESS.2025.3571610).

---

## 5.2.4. Térvektor-moduláció (SVPWM), inverter-nemidealitások és diszkrét késleltetések

Az áramszabályozó kimenetén kapott feszültségparancsokat térvektor-modulációval (SVPWM) és túbmodulációs eljárásokkal alakítják a MOSFET híd kapcsolójeleivé [[41]](https://doi.org/10.1109/5.301684), [[42]](https://doi.org/10.1109/63.261026).

A modulációs hexagon felépítését és az időzítést az 5-12. ábra szemlélteti.

![5-12. ábra: SVPWM térvektor hexagon, kapcsolási időzítés és a diszkrét végrehajtási késleltetések](../outputs/figures/chapter2/fig_5_12_svpwm_hexagon_timing.png)

*5-12. ábra: SVPWM térvektor moduláció és időzítés: (a) a feszültséghexagon a hat aktív bázisvektorral és a beírt körrel; (b) a szimmetrikus közép-igazított háromszög-vivős PWM kapcsolási hullámformák a T_s kapcsolási periódusban; (c) a diszkrét végrehajtási idővonal az ADC mintavételtől a 68 µs-os számítási ablakon át a PWM frissítésig, szemléltetve az 1,5 T_s (150 µs) effektív késleltetést.*

A parancsolt $\mathbf u_{\alpha\beta}^*$ vektort két szomszédos aktív vektor ($\mathbf V_x, \mathbf V_y$) és nullavektorok időbeli súlyozásával szintetizálják:

$$\mathbf u_{\alpha\beta}^* T_s = \mathbf V_x T_x + \mathbf V_y T_y + \mathbf V_0 T_0, \qquad T_0 = T_s - T_x - T_y \tag{5.87}$$

$$T_x = \frac{\sqrt{3} T_s}{U_{DC}} \|\mathbf u_{\alpha\beta}^*\| \sin\left(\frac{\pi}{3} - \theta_{sec}\right), \qquad T_y = \frac{\sqrt{3} T_s}{U_{DC}} \|\mathbf u_{\alpha\beta}^*\| \sin(\theta_{sec})$$

A digitális megvalósításban a mintavételezés a PWM periódus völgypontjában ($t=0$) történik. A számítás $68\ \mu\text{s}$-ot vesz igénybe, az új kitöltési tényezők a következő periódusban lépnek életbe. Ez egy ciklus számítási és fél ciklus ZOH késleltetést ad [[43]](https://doi.org/10.1109/TIA.2003.810660):

$$G_{delay}(s) = e^{-s T_s} \cdot \frac{1 - e^{-s T_s}}{s T_s} \approx e^{-1{,}5 s T_s} \tag{5.88}$$

A $T_{delay} = 1{,}5 T_s = 150\ \mu\text{s}$ késleltetés fázishibát okozna, ezért a szabályozó **prediktív szögelőretartást** alkalmaz:

$$\theta_e(k + 1{,}5) = \theta_e(k) + 1{,}5\,\omega_e(k) T_s \tag{5.89}$$

Az inverz Park-transzformáció az előrebecsült szöggel számol, kiküszöbölve a fáziskésést.

Az inverter holtidő ($t_d \approx 1{,}25\ \mu\text{s}$) feszültségtorzulást és hatodik harmonikus nyomatékhullámosságot kelt. A kompenzáció forgó rendszerbeli ellenfeszültség hozzáadásával valósul meg [[26]](https://doi.org/10.1109/63.486169), [[27]](https://doi.org/10.1109/TPEL.2004.842953):

$$\Delta \mathbf u_{dq,dt} = \mathbf P^T(\theta_e) \frac{2}{3} U_{DC} \frac{t_d}{T_s} \begin{bmatrix} \operatorname{sgn}(i_a) - \frac{1}{2}\operatorname{sgn}(i_b) - \frac{1}{2}\operatorname{sgn}(i_c) \\ \frac{\sqrt{3}}{2}\operatorname{sgn}(i_b) - \frac{\sqrt{3}}{2}\operatorname{sgn}(i_c) \end{bmatrix} \tag{5.90}$$

A nulla-átmenetek zaja ellen 12 szektoros szigmoid simítás véd. Ez a fejlett inverter holtidő kompenzáció megszünteti a harmonikus rezonanciát [[45]](https://doi.org/10.1109/TPEL.2022.3155243).

---

## 5.2.5. Felügyeleti hurkok és az aktív terhelés szabályozása

A hajtás dinamikai viselkedését a járműszintű felügyelet, próbapadon pedig az aktív terhelésszabályozó határozza meg.

A felügyeleti és terhelésszabályozási struktúrát az 5-13. ábra szemlélteti.

![5-13. ábra: Az EPS felügyeleti nyomatékszabályozás és a dinamométeres aktív terhelésszabályozás felépítése](../outputs/figures/chapter2/fig_5_13_supervisory_and_active_load_control.png)

*5-13. ábra: Az EPS felügyeleti nyomatékszabályozás és a tesztpadi aktív terhelésszabályozás struktúrája: (a) a járműszintű felügyeleti nyomatékszintézis (rásegítési görbék, aktív visszatérítés, sebességfüggő csillapítás és súrlódáskompenzáció); (b) a dinamométeres próbapadi és szimulációs (MIL) aktív terhelési PI sebességszabályozó hurok a tehetetlenségi és súrlódási előrecsatolással.*

A torziós rúdon mért nyomatékból ($T_{bar}$) kiindulva az eredő segédnyomaték-parancs négy tag összegeként áll elő [[47]](https://doi.org/10.1016/S0389-4304(01)00126-6):

$$T_{req} = T_{assist}(T_{bar}, v_{veh}) + T_{return}(\theta_{sw}, v_{veh}) - D_{active}(v_{veh}) \dot\theta_{sw} + T_{friction}(v_{veh}) \tag{5.91}$$

ahol $T_{assist}$ a sebességfüggő rásegítés, $T_{return}$ a középállásba visszatérítő nyomaték, $D_{active}$ az aktív csillapítás, $T_{friction}$ pedig a fogasléc tapadási súrlódását kompenzáló tag.

Model-in-the-Loop (MIL) és dinamométeres vizsgálatoknál a terhelőgép nagy pontosságú sebességszabályozó hurkot valósít meg:

$$T_{load}^* = J_{load} \frac{d\omega_{ref}}{dt} + B_{load} \omega_{ref} + K_{p,spd} (\omega_{ref} - \omega_m) + K_{i,spd} \int (\omega_{ref} - \omega_m) dt \tag{5.92}$$

Az előrecsatolt dinamikai tagok révén a próbapad nyomatékugrások esetén is pontosan tartja a fordulatszámot, lehetővé téve a motor veszteségeinek és hatásfokának vizsgálatát.

---

## 5.2.6. Védelmi funkciók, biztonsági állapotgép és lefutási lecsengés (Ramp-down)

A kormányművi hajtás biztonságkritikus jellege miatt váratlan nyomatékmegszűnés nem fordulhat elő. A rendszer többszintű védelmi logikával és felügyelt lefutási (ramp-down) állapotgéppel rendelkezik.

A termikus leértékelést és az állapotgépet az 5-14. ábra szemlélteti.

![5-14. ábra: Termikus áramleértékelési profilok és a biztonsági ramp-down állapotgép](../outputs/figures/chapter2/fig_5_14_thermal_derating_and_rampdown.png)

*5-14. ábra: Védelmi és biztonsági mechanizmusok: (a) az inverter MOSFET-ek, az állórész-tekercselés és a permanens mágnesek hőmérsékletfüggő termikus áramleértékelési karakterisztikái; (b) a kormányművi biztonsági nyomatéklefutási állapotgép diszkrét állapotai és átmenetei; (c) a hirtelen lekapcsolás és a felügyelt lágy lecsengés összehasonlító dinamikája.*

A túláramvédelem két szinten valósul meg: analóg komparátor tilt le $I_{trip,hw} = 280\ \text{A}$ felett ($< 2\ \mu\text{s}$ alatt), míg szoftveresen a gyorshurok felügyeli a határokat ($I_{trip,sw} = 260\ \text{A}$). Túlfeszültség ($U_{DC} > 16\ \text{V}$) esetén a rekuperáció korlátozódik vagy aktív rövidrezárás lép életbe, feszültségletöréskor ($U_{DC} < 9\ \text{V}$) pedig áramkorlátozás védi a vezérlőt a leállástól.

A túlmelegedés megelőzésére a szoftver folytonos $k_{therm} \in [0, 1]$ leértékelési tényezőt alkalmaz ($I_{max,derated} = k_{therm} I_{max}$) [[48]](https://doi.org/10.1109/OJPEL.2020.3014443), [[49]](https://doi.org/10.26190/unsworks/31194): az inverter $105^\circ\text{C}$ és $135^\circ\text{C}$ között, a tekercselés $120^\circ\text{C}$ és $155^\circ\text{C}$ között kerül leértékelésre, míg a mágneseknél $110^\circ\text{C}$ és $130^\circ\text{C}$ között demagnetizáció elleni korlátozás aktiválódik.

Hiba vagy leállítási kérelem esetén a biztonsági állapotgép felügyelt nyomatéklefutást hajt végre:
- **Normál üzem:** Teljes nyomatékképességű nominális működés.
- **Termikus leértékelés:** Hőmérséklethatár elérésekor az áramkorlát fokozatos redukálása.
- **Biztonsági nyomatéklefutás:** Az áramreferenciák állandó meredekségű ($1{,}0\ \text{A/ms}$) nullára csökkentése $200\ \text{ms}$ alatt, megelőzve a hirtelen kormányművi rántást.
- **Biztonságos leállítás:** Az áramok lecsengése után a híd tiltása.
- **Újraindítás / Készenlét:** Hibatörlés és önteszt után lökésmentes újraindulás.

Ez a védelmi felépítés megóvja a járművezetőt a nyomatéklökésektől, biztosítva a folyamatos uralhatóságot.

---

## Hivatkozott szakirodalom a fejezethez

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** A. T. Zaremba, R. M. Davis, and S. G. Stanczyk, [*"Control challenges for electric power steering,"*](https://doi.org/10.1109/MCS.2003.1251179) IEEE Control Systems Magazine, vol. 23, no. 6, pp. 44–54, Dec. 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[3]](https://www.iso.org/standard/68383.html)** International Organization for Standardization, [*"Road vehicles — Functional safety — Part 1–12,"*](https://www.iso.org/standard/68383.html) ISO Standard 26262:2018, Geneva, Switzerland, 2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul, [*"Control of Electric Machine Drive Systems,"*](https://doi.org/10.1002/9780470876541) Piscataway, NJ: IEEE Press / Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa, and K. Taniguchi, [*"Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity,"*](https://doi.org/10.1109/28.60058) IEEE Transactions on Industry Applications, vol. 26, no. 5, pp. 866–871, Sep./Oct. 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/28.739016)** W. L. Soong and T. J. E. Miller, [*"Field-weakening performance of interior permanent-magnet motors,"*](https://doi.org/10.1109/28.739016) IEEE Transactions on Industry Applications, vol. 34, no. 6, pp. 1303–1309, Nov./Dec. 1998, doi: [10.1109/28.739016](https://doi.org/10.1109/28.739016).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi and S.-K. Sul, [*"Inverter output voltage synthesis using novel dead time compensation,"*](https://doi.org/10.1109/63.486169) IEEE Transactions on Power Electronics, vol. 11, no. 2, pp. 221–227, Mar. 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[27]](https://doi.org/10.1109/TPEL.2004.842953)** N. Urasaki, T. Senjyu, K. Uezato, and T. Funabashi, [*"Dead-time compensation for permanent magnet synchronous motor with carrier-frequency component of inverter output voltage,"*](https://doi.org/10.1109/TPEL.2004.842953) IEEE Transactions on Power Electronics, vol. 20, no. 2, pp. 445–453, Mar. 2005, doi: [10.1109/TPEL.2004.842953](https://doi.org/10.1109/TPEL.2004.842953).
* **[[35]](https://doi.org/10.1109/IECON.2016.7793556)** E. Trancho, E. Ibarra, A. Arias, C. Salazar, I. Lopez, A. Diaz de Guerenu, and A. Peña, [*"IPMSM Torque Control Strategies Based on LUTs and VCT Feedback for Robust Control under Machine Parameter Variations,"*](https://doi.org/10.1109/IECON.2016.7793556) in IECON 2016 - 42nd Annual Conference of the IEEE Industrial Electronics Society, Florence, Italy, pp. 2833–2838, 2016, doi: [10.1109/IECON.2016.7793556](https://doi.org/10.1109/IECON.2016.7793556).
* **[[36]](https://doi.org/10.1109/IPEC.2010.5543323)** J. H. Liaw, Y. H. Liao, C. W. Tung, S. M. Sue, and Y. S. Huang, [*"A Robust Field-Weakening Control Strategy for IPMSM Drives,"*](https://doi.org/10.1109/IPEC.2010.5543323) in 2010 International Power Electronics Conference - ECCE Asia (IPEC), Sapporo, Japan, pp. 605–611, 2010, doi: [10.1109/IPEC.2010.5543323](https://doi.org/10.1109/IPEC.2010.5543323).
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors and H.-P. Nee, [*"Model-based current control of AC machines using the internal model control method,"*](https://doi.org/10.1109/28.658735) IEEE Transactions on Industry Applications, vol. 34, no. 1, pp. 133–141, Jan./Feb. 1998, doi: [10.1109/28.658735](https://doi.org/10.1109/28.658735).
* **[[38]](https://doi.org/10.1109/CPE.2009.5156047)** J. Espina, A. Arias, J. Balcells, and C. Ortega, [*"Speed Anti-Windup PI Strategies Review for Field Oriented Control of Permanent Magnet Synchronous Machines,"*](https://doi.org/10.1109/CPE.2009.5156047) in 2009 Compatibility and Power Electronics (CPE 2009), Badajoz, Spain, pp. 279–285, 2009, doi: [10.1109/CPE.2009.5156047](https://doi.org/10.1109/CPE.2009.5156047).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler, and M. Trlep, [*"Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor,"*](https://doi.org/10.1109/TIA.2003.816538) IEEE Transactions on Industry Applications, vol. 39, no. 5, pp. 1264–1271, Sep./Oct. 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[40]](https://doi.org/10.1109/ACCESS.2025.3571610)** T. D. C. Busarello, A. Bubshait, O. V. S. R. Varaprasad, A. Alsaleem, and M. G. Simões, [*"A Comprehensive Methodology of Field-Oriented Control Design With Parameter Variation Analysis for Interior Permanent Magnet Synchronous Machine Drives,"*](https://doi.org/10.1109/ACCESS.2025.3571610) IEEE Access, vol. 13, pp. 89524–89541, 2025, doi: [10.1109/ACCESS.2025.3571610](https://doi.org/10.1109/ACCESS.2025.3571610).
* **[[41]](https://doi.org/10.1109/5.301684)** J. Holtz, [*"Pulsewidth modulation for electronic power conversion,"*](https://doi.org/10.1109/5.301684) Proceedings of the IEEE, vol. 82, no. 8, pp. 1194–1214, Aug. 1994, doi: [10.1109/5.301684](https://doi.org/10.1109/5.301684).
* **[[42]](https://doi.org/10.1109/63.261026)** J. Holtz, W. Lotzkat, and A. M. Khambadkone, [*"On continuous control of PWM inverters in the overmodulation range including the six-step mode,"*](https://doi.org/10.1109/63.261026) IEEE Transactions on Power Electronics, vol. 8, no. 4, pp. 546–553, Oct. 1993, doi: [10.1109/63.261026](https://doi.org/10.1109/63.261026).
* **[[43]](https://doi.org/10.1109/TIA.2003.810660)** B.-H. Bae and S.-K. Sul, [*"A compensation method for time delay of full-digital synchronous frame current regulator of PWM AC drives,"*](https://doi.org/10.1109/TIA.2003.810660) IEEE Transactions on Industry Applications, vol. 39, no. 3, pp. 802–810, May/Jun. 2003, doi: [10.1109/TIA.2003.810660](https://doi.org/10.1109/TIA.2003.810660).
* **[[44]](https://doi.org/10.1109/28.845057)** F. Briz, M. W. Degner, and R. D. Lorenz, [*"Analysis and design of current regulators using complex vectors,"*](https://doi.org/10.1109/28.845057) IEEE Transactions on Industry Applications, vol. 36, no. 3, pp. 817–825, May/Jun. 2000, doi: [10.1109/28.845057](https://doi.org/10.1109/28.845057).
* **[[45]](https://doi.org/10.1109/TPEL.2022.3155243)** Z. Chen, T. Shi, Z. Lin, Z. Wang, and X. Gu, [*"Analysis and Control of Current Harmonic in IPMSM Field-Oriented Control System,"*](https://doi.org/10.1109/TPEL.2022.3155243) IEEE Transactions on Power Electronics, vol. 37, no. 8, pp. 9571–9585, Aug. 2022, doi: [10.1109/TPEL.2022.3155243](https://doi.org/10.1109/TPEL.2022.3155243).
* **[[46]](https://doi.org/10.1109/TPEL.2019.2900599)** G. Feng, C. Lai, W. Li, J. Tjong, and N. C. Kar, [*"Open-Phase Fault Modeling and Optimized Fault-Tolerant Control of Dual Three-Phase Permanent Magnet Synchronous Machines,"*](https://doi.org/10.1109/TPEL.2019.2900599) IEEE Transactions on Power Electronics, vol. 35, no. 3, pp. 2841–2857, Mar. 2020, doi: [10.1109/TPEL.2019.2900599](https://doi.org/10.1109/TPEL.2019.2900599).
* **[[47]](https://doi.org/10.1016/S0389-4304(01)00126-6)** R. C. Chabaan and L. Y. Wang, [*"Control of electrical power assist systems: H_infinity design, torque estimation and structural stability,"*](https://doi.org/10.1016/S0389-4304(01)00126-6) JSAE Review, vol. 22, no. 4, pp. 435–444, Oct. 2001, doi: [10.1016/S0389-4304(01)00126-6](https://doi.org/10.1016/S0389-4304(01)00126-6).
* **[[48]](https://doi.org/10.1109/OJPEL.2020.3014443)** J. Wölfle, M. Nitzsche, J. Ruthardt, and J. Roth-Stielow, [*"Junction Temperature Control System to Increase the Lifetime of IGBT-Power-Modules in Synchronous Motor Drives Without Affecting Torque and Speed,"*](https://doi.org/10.1109/OJPEL.2020.3014443) IEEE Open Journal of Power Electronics, vol. 1, pp. 308–317, 2020, doi: [10.1109/OJPEL.2020.3014443](https://doi.org/10.1109/OJPEL.2020.3014443).
* **[[49]](https://doi.org/10.26190/unsworks/31194)** M. Gao, [*"Control of a High-speed (50,000 rpm) Interior Permanent Magnet Synchronous Motor,"*](https://doi.org/10.26190/unsworks/31194) Ph.D. dissertation, School of Electrical Engineering and Telecommunications, The University of New South Wales, Sydney, Australia, 2025, doi: [10.26190/unsworks/31194](https://doi.org/10.26190/unsworks/31194).
* **[[50]](https://www.autosar.org/)** AUTOSAR Development Partnership, [*"Specification of Complex Device Driver (CDD), Release 4.4.0,"*](https://www.autosar.org/) Technical Specification, 2018.
* **[[51]](https://doi.org/10.1109/jestpe.2025.3643824)** Q. Geng, C. Song, Z. Zhou, J. Wang, and W. Chen, [*"Sensorless Control of Dual Three-Phase Permanent Magnet Synchronous Motor Based on Asymmetric Inductance Identification,"*](https://doi.org/10.1109/jestpe.2025.3643824) IEEE Journal of Emerging and Selected Topics in Power Electronics, vol. 14, no. 3, pp. 3573–3585, Jun. 2026, doi: [10.1109/jestpe.2025.3643824](https://doi.org/10.1109/jestpe.2025.3643824).
* **[[52]](https://doi.org/10.1109/TPEL.2012.2195203)** S.-M. Kim, Y.-D. Yoon, S.-K. Sul, and K. Ide, [*"Maximum Torque per Ampere (MTPA) Control of an IPM Machine Based on Signal Injection Considering Inductance Saturation,"*](https://doi.org/10.1109/TPEL.2012.2195203) IEEE Transactions on Power Electronics, vol. 28, no. 1, pp. 488–497, Jan. 2013, doi: [10.1109/TPEL.2012.2195203](https://doi.org/10.1109/TPEL.2012.2195203).
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando, and P. Guglielmi, [*"Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range,"*](https://doi.org/10.1109/ISIE.2010.5637031) in 2010 IEEE International Symposium on Industrial Electronics (ISIE), Bari, Italy, pp. 1169–1174, 2010, doi: [10.1109/ISIE.2010.5637031](https://doi.org/10.1109/ISIE.2010.5637031).
* **[[54]](https://doi.org/10.1109/tte.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo, and E. A. Grunditz, [*"Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications,"*](https://doi.org/10.1109/tte.2016.2528505) IEEE Transactions on Transportation Electrification, vol. 2, no. 2, pp. 150–159, Jun. 2016, doi: [10.1109/tte.2016.2528505](https://doi.org/10.1109/tte.2016.2528505).
