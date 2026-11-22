# 9. Szimulációs modellezés és MIL vizsgálatok

Az 5–6. fejezet a motor mágneses modelljét és a mezőorientált szabályozást (FOC) mutatta be. A 7–8. fejezet erre építette a kiinduló, majd a teljes fluxustérképes helyzetbecslőt. Mindkettő nagyfrekvenciás feszültséginjektálást (HFI) és csúszómód-megfigyelőt (SMO) használ. Ebben a fejezetben a motor, a szabályozó és a becslő együtt fut a különböző időléptékeken működő modell a hurokban (MIL) szimulációban.

## 9.1. A szimuláció szerepe és a teljes hajtáskörnyezet

### 9.1.1. Vizsgálati cél és a saját fejlesztés határa

A szenzor nélküli szabályozás a becsült rotorszöggel transzformálja az áramokat és a feszültségeket. A szöghiba ezért megváltoztatja a következő árammintákat és a tengelynyomatékot. Egy pólustévesztés vagy átváltási tranziens a próbapadon erős fékező nyomatéklökést okozhat, még olyan munkaponton is, ahol a becslő nyílt hurokban pontosan követi a szöget.

A MIL első feladata ezért a zárt hurkú működés ellenőrzése a próbapadi vizsgálat előtt. A motormodellből ismert rotorszög és össznyomaték alapján külön vizsgálhatók a becslő, a mágneses modell és a mérőlánc hibái.

A kiinduló környezetben már rendelkezésre állt az aktív terhelésű hajtásmodell, az 5. fejezet referencia-generátora, a C-alapú motorvezérlő illesztése és a 7. fejezet helyzetbecslője. A dolgozat saját fejlesztése a mérési táblákra épülő motormodellek (6. fejezet), az inverter-holtidő modellje, a teljes fluxustérképes becslő integrációja (8. fejezet), valamint a nyílt és zárt hurkú próbák és a párosított kontrollok közös vizsgálati kerete.

### 9.1.2. A teljes jelút

A hajtásmodell a 9-1. ábra szerint épül fel. A villamos szervokormány (EPS) motorját nyomatékra szabályozza, a vele közös tengelyen lévő terhelőgépet sebességszabályozott aktív terhelés képviseli (5.2.5. alfejezet).

A referencia-generátor a kért nyomatékból áramreferenciákat számít. A C-alapú FOC az árammérésből és a visszacsatolt szögből feszültségparancsot állít elő. A moduláció és az invertermodell ebből képzi a motormodell kapocsfeszültségeit. A szöget nyílt hurkú próbában a motormodell, zárt hurkú próbában a becslő szolgáltatja.

Az aktív terhelés diszkrét arányos–integráló–differenciáló szabályozója az alapjel közelében tartja a tengely fordulatszámát. Ez hibás szögbecslésből eredő, ellentétes irányú motornyomaték mellett is lehetséges. A helyes fordulatszám ezért önmagában kevés a nyomatékirány ellenőrzéséhez.

A redundáns EPS-motor két háromfázisú tekercsrendszere ugyanarra a forgórészre hat. A két ág külön szabályozóval és inverterrel a nyomatékkérés felét-felét állítja elő. A vizsgálat az elektromágneses nyomatékaik összegét értékeli.

![A kéttekercselésű hajtás és az aktív mechanikai terhelés](<../abrak/figures/chapter9/fig_9_1_mil_dual_winding_architecture.png>)

*9-1. ábra: A kéttekercselésű EPS-hajtás és az aktív terhelés jelútja.*

### 9.1.3. Inverter, mérési jelek és visszacsatolás

A moduláció késleltetése és az inverter holtideje miatt a feszültségparancs és a motor kapcsain megjelenő feszültség eltér (7.7. alfejezet). Az átlagolt invertermodell a közbenső köri $U_{\mathrm{DC}}$ egyenfeszültségből és az előző ciklus $d_x\in[0;1]$ kitöltési tényezőiből számítja a fázisok ($x\in\{a,b,c\}$) középponthoz viszonyított feszültségét.

$$
u_{x,k}
=\bigl(d_{x,k-1}-0{,}5\bigr)\,U_{\mathrm{DC}},
\qquad x\in\{a,b,c\}.
\tag{9.1}
$$

A $k-1$ index egy $T_s$ hosszúságú késleltetést jelöl. Egy új parancs hatása a következő szabályozási ciklusban jelenik meg a motor kapcsain. A három fázisfeszültség Clarke- és Park-transzformációja adja a motormodell $\mathbf u_{dq}$ bemenetét (5.1.2. alfejezet).

A kiinduló becslő próbáiban az inverter holtidő nélkül működik. A kapcsolók holtidejének modelljét a 9.6.1. alfejezet tárgyalja. A mérési ág áramkorlátot, valamint próbától függően áram- és szögkvantálást, valamint áramzajt tartalmaz (9.4. és 9.6.4. alfejezet).

## 9.2. A motor szimulációs modellváltozatai

A három motormodell az állandó paraméteres közelítéstől a méréssel azonosított fluxustérképig egyre részletesebben írja le a motor mágneses viselkedését (9-2. ábra). Mindhárom a feszültségegyenlet integrálásával frissíti a forgórészhez kötött fluxust, majd abból számítja az állórészáramot.

![A három motorreprezentáció elvi összevetése](<../abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

*9-2. ábra: A három MIL-motormodell mágneses leírása és adatforrásai.*

### 9.2.1. A paraméteres kiinduló motor

Az örökölt modell a forgórészhez kötött rendszerben írja fel a feszültségegyenletet az (5.26) és (5.17) szerint. Az $L_d$ és $L_q$ induktivitást, az $R_s$ állórész-ellenállást és a $\Psi_{\mathrm{PM}}$ permanensmágnes-fluxust állandónak veszi (5.1.3. alfejezet).

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
i_d=\frac{\lambda_d-\Psi_{\mathrm{PM}}}{L_d},
\qquad
i_q=\frac{\lambda_q}{L_q}.
\tag{9.2}
$$

A feszültségegyenlet integrálásából adódik a $\boldsymbol\lambda_{dq}$ fluxusvektor, ebből pedig lineárisan számítható az $(i_d,i_q)$ áram. Ez az ideális alapdinamikát írja le. A főfluxus-telítődés, a kereszttelítődés és a mágneses főtengely elfordulásának vizsgálatához mért mágneses felületek szükségesek.

### 9.2.2. Külön kis- és nagyfrekvenciás modellág

A második modell két párhuzamos ágon számolja az alapharmonikus (LF) választ és a nagyfrekvenciás injektálásra adott (HF) választ (9-2. és 12-2. ábra). A $\mathbf u_{dq}$ kapocsfeszültség alapharmonikus és nagyfrekvenciás részét $f_c=500\ \text{Hz}$ törésponti frekvenciájú elsőrendű szűrőpár választja szét ($\omega_c=2\pi f_c$). Az alapharmonikus rész jele $\mathbf u_{dq}^{\mathrm{LF}}$, a nagyfrekvenciás rész pedig a maradék, $\mathbf u_{dq}^{\mathrm{HF}}=\mathbf u_{dq}-\mathbf u_{dq}^{\mathrm{LF}}$.

Az LF-ág az (5.26) egyenletet integrálja, majd a mért fluxusfelületből képzett kétdimenziós inverz keresőtáblából ($\mathbf g_{\mathrm{LF}}$) számítja az áramot. A HF-ág az (5.48) egyenlet injektálással gerjesztett és gerjesztés nélküli alakjának különbségéből adódik. A sebességfüggő tag nagyfrekvenciás változása elhanyagolható, így az induktív és az ohmos tag marad. A HF-ág ezzel az (5.84) impulzusválaszát terjeszti ki az ellenállás hatására.

$$
\begin{aligned}
\dot{\boldsymbol\lambda}_{dq}^{\mathrm{LF}}
&=\mathbf u_{dq}^{\mathrm{LF}}-R_s\mathbf i_{dq}^{\mathrm{LF}}-\omega_e\mathbf J\boldsymbol\lambda_{dq}^{\mathrm{LF}}, &
\mathbf i_{dq}^{\mathrm{LF}}
&=\mathbf g_{\mathrm{LF}}\!\left(\boldsymbol\lambda_{dq}^{\mathrm{LF}}\right),\\[4pt]
\dot{\mathbf i}_{dq}^{\mathrm{HF}}
&=\left[\mathbf L_{dq}^{\mathrm{HF}}\!\left(\mathbf i_{dq}^{\mathrm{LF}}\right)\right]^{-1}
\!\left(\mathbf u_{dq}^{\mathrm{HF}}-R_s\mathbf i_{dq}^{\mathrm{HF}}\right), &
\mathbf i_{dq}
&=\mathbf i_{dq}^{\mathrm{LF}}+\mathbf i_{dq}^{\mathrm{HF}}.
\end{aligned}
\tag{9.3}
$$

Az állórészáramot a két ág összege adja. A HF-ág szimmetrikus $\mathbf L_{dq}^{\mathrm{HF}}(\mathbf i_{dq}^{\mathrm{LF}})$ differenciális induktivitásmátrixa $1850\ \text{Hz}$-es próbapadi mérésből származik. Az injektálás $2{,}5\ \text{kHz}$-en történik. A MIL ebben a konfigurációban egyetlen frekvencián azonosított induktivitástáblát használ. Mindkét táblacsalád a $12\times21$-es áramrácson érhető el ($i_d\in[-200;+20]\ \text{A}$, $i_q\in[-200;+200]\ \text{A}$). A mérési maszk és az interpoláció táblacsaládonként eltér.

### 9.2.3. Közös fluxusállapotú, harmonikus motor

A harmadik leírás közös fluxusállapotban írja le a főfluxus-telítődést, a szögfüggő térbeli felharmonikusok ($\mathcal H=\{2,4,6\}$) hatását és a nagyfrekvenciás áramválaszt [[23]](https://doi.org/10.1109/TIA.2006.882646), [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). A modell a 6. fejezet átlagos és harmonikus fluxustábláit használja ((6.1)–(6.2)). A fluxusállapotot az (5.26) egyenlet adja. Az áramot a (6.1) szögfüggő fluxustérkép numerikus inverze, $\mathbf g_\lambda$ adja meg (9-3. ábra).

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
\mathbf i_{dq}
=\mathbf g_\lambda\!\left(\boldsymbol\lambda_{dq},\theta_e\right).
\tag{9.4}
$$

![A közös harmonikus fluxusmodell áramrekonstrukciója](<../abrak/figures/chapter9/fig_9_4_common_harmonic_flux_plant.png>)

*9-3. ábra: Áramrekonstrukció a közös fluxusállapotú motormodellben.*

Az inverzió tíz lépésből álló, csillapított Newton-módszerrel történik. Ha a motor és a becslő ugyanazt a fluxustérképet használja, a próba az algoritmus belső konzisztenciáját vizsgálja. Eltérő táblákkal a modellhibára való érzékenység is vizsgálható (9.6.4. alfejezet).

A $\mathbf g_\lambda$ numerikus inverzió egyértelműségének feltétele, hogy a fluxustérkép szimmetrizált Jacobi-mátrixa pozitív definit legyen. Ez a $200\ \text{A}$-es üzemi körön belül teljesül. A szimuláció átlagfluxustáblája $442$ darab $20\ \text{A}$-es cellából áll, és $i_q=\pm260\ \text{A}$-ig terjed. A cellaközépponti bilineáris Jacobi-mátrix szimmetrikus részének két, üzemi körön kívüli cellában van nem pozitív sajátértéke ($i_d=-60\ldots-40\ \text{A}$, $i_q=\pm(240\ldots260)\ \text{A}$). A legkisebb érték $-0{,}774\ \mu\text{H}$. A kereszttagok eltérése az egész rácson legfeljebb $57{,}7\ \mu\text{H}$ ($\lvert L_{dq}-L_{qd}\rvert$).

Az állandó paraméteres modell az örökölt hajtás és a referencia-generátor alapja. A 7. fejezet kiinduló becslője a külön LF/HF modellhez tartozik (9.4–9.5. alfejezet), a 8. fejezet teljes fluxustérképes becslője a közös harmonikus modellhez (9.6. alfejezet).

## 9.3. A C-alapú vezérlés integrációja és időzítése

A Simulink C Function blokkjai a kézzel karbantartott motorvezérlő C-függvényeket hívják. A MIL és az elektronikus vezérlőegység (ECU) így közös matematikai alapra épül. A referencia-generátor $1\ \text{ms}$-onként fut. A gyors szabályozás, a megfigyelő és a diagnosztikai mintavétel periódusa $100\ \mu\text{s}$. A motormodell harmadrendű, rögzített lépésközű megoldóval, $10\ \mu\text{s}$-onként frissül.

Az ECU-kód a szimulációs C-kódból fejlődött tovább. A teljes fluxustérképes HFI-predikció, a Super-Twisting SMO és a hiszterézises állapotgép közös maradt. A valós idejű futtatás és a próbapadi tapasztalatok miatt változott az ütemezés, az erőforrás-kezelés, az indítás, a kalibráció és a becslő feszültségbemenete. A nagy sebességű SMO-t érintő módosításokat is a 9-1. táblázat foglalja össze.

**9-1. táblázat: A szimulációs és a célhardveres motorvezérlő C-kód összevetése.**

| Szempont | Szimuláció (MIL) | Célhardver (ECU) |
|---|---|---|
| **A két tekercsrendszer helyzetbecslése** | Mindkét tekercsrendszeren önállóan fut a helyzetbecslő, így az SMO egy szabályozási ciklusban kétszer is lefuthat. | A megszakítási időkeret és a veremkeret miatt csak az első tekercsrendszer számít becsült szöget, a ciklus elején rögzített adatokból. A második átveszi ezt a szöget, és szinkronizálja a saját nagyfrekvenciás vivőjét (8.2.1. alfejezet). |
| **Futásidő és veremmemória** | A lebegőpontos PC-szimuláció futását nem korlátozza az ECU megszakítási időkerete és veremkerete. | A vezérlés $100\ \mu\text{s}$ periódusú megszakításban fut, és a hardveres memóriavédelemmel határolt veremkeret $1024\ \text{B}$. |
| **Kezdeti tengelykeresés és behúzás** | A becslő álló helyzetben több szögjelölt vizsgálatával keresi a forgórész mágneses tengelyét. | A becslő segédszenzoros előtöltés nélkül, nulla kezdőszögből és kezdősebességből indul. A nyeregpontból való kilépést szögkorrekció segíti. A behúzás végén a sebességintegrátor nullázódik (8.3.4–8.3.5. alfejezet). |
| **Indulási pólusazonosítás** | A vizsgált módszer az ellentétes pólus illesztési költségét ellenőrzi, és passzív másodharmonikus korrelációt használ. | Nullán tartott áramreferencia mellett a vezérlő bipoláris feszültségimpulzust ad a becsült $d$ tengely mentén, majd az áramválaszból számított energiaarány alapján dönt (8.3.4–8.3.5. alfejezet). |
| **Induktivitási keresőtáblák** | A becslő a 6. fejezet forgó méréséből származó nyers referenciatáblákat használja. | A becslő a próbapadi áramválaszhoz kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ keresőtáblát használja, súlyozott kereszttag-korrekcióval és $2{,}5\ \text{kHz}$-re elforgatott induktivitási adatokkal (8.1.2–8.1.3. alfejezet). |
| **Hatodik térbeli felharmonikus** | A felharmonikus az SMO-ágban is bekapcsolható diagnosztikai vizsgálathoz. | A felharmonikust kizárólag a HFI-prediktor használja, közös középponti árammal és középszöggel (8.1.2–8.1.3. alfejezet). |
| **Feszültségút és árammintavétel** | A feszültségkiadás, a PWM-tartás és az árammintavétel szinkron, szögelőretartás nélkül (5.2.4. alfejezet). A becslő feszültségbemenetét a modell a térvektor-moduláció utáni kitöltési tényezőkből, az inverter-holtidő hatását figyelembe véve számítja vissza. | A modulátor végzi a holtidő-kompenzációt. A vezérlő a vivőt közvetlenül az $\alpha\beta$ feszültségparancshoz adja, és eltárolja a parancsot. A PWM-perióduson belüli $51{,}8\ \mu\text{s}$-os árammintavételi eltolást $w_u=0{,}568$ időbeli feszültségsúlyozás veszi figyelembe (8.2.3. alfejezet). |
| **Nagy sebességű SMO és átváltás** | Az SMO alapváltozata előrelépő Euler-integrálást használ. | A nagy sebességű pontosság és stabilitás érdekében az SMO felharmonikus-lekérdezés nélküli középponti, nem ohmos feszültségmodellt, $0{,}25$-ös forgórendszerbeli áramderivált-csillapítást és normamegőrző Cayley-integrátort használ. A HFI–SMO átadáskor a vivő kioltása is megtörténik (8.4. és 8.5.2. alfejezet). |

## 9.4. A szimulációs vizsgálatok módszertana

**Alapbeállítások.** A 9-2. táblázatban szereplő $8{,}0\ \text{m}\Omega$ névleges ellenállás a MIL összevont beállítása. A 6.2. alfejezetben mért tekercsellenállás $6{,}43\ \text{m}\Omega$. A csatlakozásokkal és a félvezető-híddal együtt számított $R_\Sigma(22\,{}^\circ\text{C})=7{,}82\ \text{m}\Omega$ közel áll a MIL-ben használt értékhez.

A kiinduló becslő (7. fejezet) próbái a külön LF/HF modellen, holtidőmentes inverterrel futottak (9.2.2. és 9.5. alfejezet). Az alapfutások áramkvantálási lépésköze $0{,}1554\ \text{A}$, a szögkvantálásé $0{,}000767\ \text{rad}$. A próbapadi analóg–digitális átalakító (ADC) felbontása körülbelül $0{,}125\ \text{A/LSB}$. A teljes fluxustérképes becslő vizsgálatai a közös harmonikus fluxusmodellre épülnek (9.2.3. alfejezet). A kapcsolók holtidejének és a vezérlő kompenzációjának beállításait a 9.6.1. alfejezet ismerteti.

**9-2. táblázat: A MIL-vizsgálatok alapbeállításai.**

| Beállítás vagy próbatípus | Érték és alkalmazás |
|:---|:---|
| **Villamos alapbeállítások** | |
| Névleges közbenső köri feszültség | $28\ \text{V}$ |
| Állórész-ellenállás a motormodellben | $8{,}0\ \text{m}\Omega$, állandó |
| Az impulzusszélesség-moduláció (PWM) frekvenciája | $10\ \text{kHz}$ |
| HFI-injektálás | $5\ \text{V}$ amplitúdó, $2{,}5\ \text{kHz}$ vivőfrekvencia |
| A teljes hajtás nyomatékkorlátja | $24\ \text{N}\,\text{m}$ (a MIL referencia-generátor korlátja; próbapadon $25\ \text{N}\,\text{m}$, 10-1. táblázat) |
| Hozzáadott áramzaj az alapfutásokban | nulla |

**Szöghiba és pólushelyesség.** A tényleges és a becsült villamos szög különbségét az 5.1.2. alfejezet $W_\pi$ operátora hajtja vissza. Így adódik a teljes villamos szöghiba ($\tilde\theta_e$). A szalienciaalapú HFI hibajele $\pi$ ($180^\circ$) szerint periodikus, ezért a mágneses tengely követését és a pólus helyességét külön kell értékelni. A tengelyhiba ($\tilde\theta_{\mathrm{axis}}$) a teljes eltérést a $[-\pi/2;\pi/2)$ tartományba hajtja vissza.

$$
\tilde\theta_e(t)=W_\pi\bigl(\theta_e(t)-\hat\theta_e(t)\bigr),
\qquad
\tilde\theta_{\mathrm{axis}}(t)=W_{\pi/2}\bigl(\tilde\theta_e(t)\bigr).
\tag{9.5}
$$

Az idődiagramok visszahajtás nélkül mutatják a szöghibát, így a görbe folytonos marad. A számszerű kiértékelés a (9.5) szerinti visszahajtott értékeket használja. Egy $N$ mintás ablakban a teljes villamos szöghiba négyzetes középértékét (RMS) a (9.6) egyenlet adja. A tengelyhiba RMS-értéke ugyanígy számítható.

$$
\theta_{\mathrm{RMS}}
=\sqrt{\frac{1}{N}\sum_{k=1}^{N}\tilde\theta_{e,k}^{\,2}}.
\tag{9.6}
$$

A $180^\circ$-hoz közeli $\theta_{\mathrm{RMS}}$ és a kicsi $\tilde\theta_{\mathrm{axis}}$ együtt azt jelzi, hogy a becslő követi a mágneses tengelyt, de az ellenkező pólusra állt be.

## 9.5. A kiinduló helyzetbecslő MIL-vizsgálata és hibadiagnosztikája

A 7. fejezetben levezetett korlátokat a teljes kijelölt fordulatszám- és nyomatéktartományban ellenőrizték (7.7. alfejezet, 12-6. táblázat). A 9-3. táblázat $111$ munkaponti és átváltási esetének mindegyikéhez egy nyílt és egy zárt hurkú futás tartozott. Ezekkel a 8. fejezet fejlesztéseit indokoló hibák is azonosíthatók.

A nyílt és a zárt hurok itt a helyzetbecslő visszacsatolására vonatkozik. Az áramszabályozás mindkét esetben zárt hurkú. A nyílt hurkú futásban a szabályozó a motormodellből kapja a szöget és a sebességet, a becslő a háttérben fut. A zárt hurkú futásban a becsült értékeket használja, ezért a szöghiba az áramra és a nyomatékra is visszahat. A két futásból kiderül, mely közelítések vezetnek tengelyvesztéshez, nyomatékmegforduláshoz vagy numerikus leálláshoz (7.4–7.6. alfejezet).

**9-3. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya.**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékkérés |
|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ ($5$ érték) | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ ($9$ érték) |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ ($6$ érték) | A HFI-munkapontokkal azonos $9$ nyomatékérték |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, $2$ forgásirány, $2$ rámpameredekség ($50$ és $500\ \text{min}^{-1}/\text{s}$) | $3$ állandó nyomatékérték ($0$, $+20$, $-20\ \text{N}\,\text{m}$) |
| Öt kormányzási profil és három terhelési próba | A próbához tartozó fordulatszám-idősor | A próbához tartozó nyomatékkérés-idősor |

A fordulatszám- és nyomatékkombinációkból $5\times9=45$ HFI- és $6\times9=54$ SMO-munkapont adódott. A két forgásirány, a két rámpameredekség és a három nyomatékszint $2\times2\times3=12$ átváltási esetet adott. A motormodell $10\ \mu\text{s}$-os állapotait a becslő $100\ \mu\text{s}$-os időrácsára illesztették a kiértékeléshez.

Az állandó alapjelű próbák $0{,}5\ \text{s}$-ig futottak. A kiértékelés a $0{,}4\ldots0{,}5\ \text{s}$ közötti ablakot használta. Az $500\ \text{min}^{-1}/\text{s}$ meredekségű átváltási próbákból a teljes $2{,}2\ \text{s}$-os futás került az értékelésbe.

### 9.5.1. Előzetes HFI-, SMO- és átváltási próbák

A munkaponti mátrix előtt négy próba készült, pontos kezdeti szöggel és sebességgel (12-7. táblázat). Az állóhelyzeti és a terhelt HFI-próba az injektálást és a pólusdöntést vizsgálta. A terhelt SMO-próba mérsékelt terhelésű, nagyobb sebességű munkapontot, a terheletlen sebességrámpa a két becslőág közötti átadást ellenőrizte.

**Kis sebességű HFI és a polaritásdöntés hatása.**

Terheletlen, nyílt hurkú állóhelyzeti próbában a becsült sebesség a rotor nyugalmi helyzetében is ingadozott. Az RMS-szöghiba $3{,}34^\circ$ volt (12-7. táblázat).

A $100\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es próbában mindkét futásban a rossz pólust választotta a becslő (9-4. ábra). Egy pólusteszt $52\ \text{ms}$-ig tartott. Zárt hurokban az első teszt végén született döntés, nyílt hurokban egy ismétlés után, körülbelül $104\ \text{ms}$-nál. A (7.17) szerinti $\pi$-periodikus HFI-detektor $\hat\theta_H$-nál és $\hat\theta_H+\pi$-nél ugyanazt a hibajelet adja, így a téves döntés a követés során is fennmaradt.

Nyílt hurokban a mágneses tengely RMS-hibája $1{,}00^\circ$, a teljes szöghibáé pedig a rossz pólus miatt $179{,}21^\circ$ volt. A valódi rotorszöggel működő áramszabályozás $+5{,}532\ \text{N}\,\text{m}$ átlagnyomatékot állított elő. A $+0{,}532\ \text{N}\,\text{m}$ többlet a referencia-generátor állandó paraméteres MTPA-közelítése és a nemlineáris LF-fluxustábla közötti eltérésből származik ((5.89), 5-1. táblázat).

Zárt hurokban a becsült koordinátarendszer közel $180^\circ$-kal elfordult. Az ebben szabályozott $i_q$ fékezőnyomatékot hozott létre ($\bar T=-4{,}643\ \text{N}\,\text{m}$), a tengelyhiba pedig $27{,}08^\circ$-ra nőtt. A fordulatszámot az aktív terhelés tartotta $100\ \text{min}^{-1}$ közelében. A nyomatékmegfordulás okát a 9.5.4. alfejezet külön vizsgálja.

![A terhelt HFI-próba nyílt és zárt hurkú futásának összehasonlítása](<../abrak/figures/chapter9/pilot/pilot_hfi_open_closed_100rpm_5nm.png>)

*9-4. ábra: A terhelt nyílt és zárt hurkú HFI-próba visszahajtás nélküli villamos szöghibája (balra) és össznyomatéka (jobbra). A pontozott vonalak a végső pólusdöntéseket, az árnyékolás az RMS-kiértékelés ablakát jelöli.*

**Nagyobb sebességű SMO.**

Az $1000\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es SMO-próbában mindkét futás helyes nyomatékirányt adott (12-7. táblázat). Nyílt hurokban az RMS-szöghiba $0{,}383^\circ$, az átlagnyomaték $5{,}505\ \text{N}\,\text{m}$ volt. Zárt hurokban $0{,}472^\circ$ és $5{,}485\ \text{N}\,\text{m}$ adódott. Ennél a mérsékelt terhelésnél ($i_q^*\approx35{,}1\ \text{A}$ tekercsrendszerenként) a kereszttelítődés hatása és az ellenálláshiba $0{,}15\ \text{V}$-os ohmos feszültségeltérése is kicsi az $5{,}23\ \text{V}$-os mozgási indukált feszültséghez képest. A (7.27) szerinti skalár megfigyelő így stabilan működött zárt hurokban.

**HFI–SMO átváltás.**

A terheletlen $200\to600\to200\ \text{min}^{-1}$ rámpa ($500\ \text{min}^{-1}/\text{s}$) átlépte a $450$ és a $350\ \text{min}^{-1}$-es hiszterézisküszöböt (7.6. alfejezet, 12-7. táblázat). A $2{,}2\ \text{s}$-os futás RMS-szöghibája nyílt és zárt hurokban rendre $10{,}791^\circ$ és $10{,}838^\circ$ volt. A nyomatékkövetési RMS-hiba hasonlóan alakult ($1{,}129$ és $1{,}047\ \text{N}\,\text{m}$). Gyorsításkor a keverési súly zárt hurokban körülbelül $12\ \text{ms}$-mal korábban kezdett változni (9-5. ábra).

A nyílt hurkú futásban a lassításkori, $350\ \text{min}^{-1}$-es visszaváltás elején a két becsült szög között $\Delta\theta_{HS}=-1{,}63^\circ$ volt az eltérés. A (7.44) alapján már ez is $13{,}6\ \text{min}^{-1}$-es látszólagos sebességugrást kelt az $5\ \text{ms}$-os lineáris áttűnés alatt. A fáziszárt hurok lengésével együtt a sebességhiba csúcsa $63{,}8\ \text{min}^{-1}$, a szöghibáé $8{,}72^\circ$ volt. Terhelés alatt a két becslés nagyobb szögeltérése miatt az átváltás stabilitásához a becslési minőséget is figyelembe kell venni.

![A kiinduló helyzetbecslő nyílt és zárt hurkú átváltása gyorsításkor és lassításkor](<../abrak/figures/chapter9/pilot/pilot_hybrid_handover_open_closed.png>)

*9-5. ábra: A terheletlen sebességrámpa átváltási időablakai a kiinduló helyzetbecslő nyílt és zárt hurkú futásában.*

### 9.5.2. A teljes munkaponti mátrix eredményei

A munkaponti mátrix külön mutatja meg a HFI, az SMO és az átváltás hibáit. Az eredmények a 7.4–7.7. alfejezetben tárgyalt közelítések hatásait teszik számszerűvé.

**HFI-munkapontok.** Kis terhelésű forgó indításkor pontos tengelykövetés mellett is előfordulhat pólustévesztés. Nagy terhelésen a tengelykövetés zárt hurokban helyes induló pólussal is megszűnhet.

A $45$ nyílt hurkú futásból $18$-ban közel $180^\circ$-os teljes RMS-szöghiba adódott, miközben a tengelyhiba RMS-e minden ponton legfeljebb $6{,}05^\circ$ maradt. Forgás közben $17/36$, álló helyzetben $1/9$ munkaponton jelentkezett pólustévesztés (9-6a. ábra). A forgás hatását a 9.5.4. alfejezet vizsgálja.

A $36$ végigfutó, terhelt zárt hurkú pontból $19$-ben fordult meg az átlagnyomaték. A nyílt hurokban helyes pólussal követett $27$ pontból zárt hurokban $4$ numerikusan leállt, $15$-ben a tengelyhiba RMS-e elérte a $39{,}43^\circ$-ot, a maradék $8$ ponton legfeljebb $12{,}17^\circ$ volt. Mind a $19$ súlyos hiba $|T|\ge10\ \text{N}\,\text{m}$ mellett jelentkezett, köztük mind a $10$ darab $\pm20\ \text{N}\,\text{m}$-es ponton.

![A HFI-munkapontok villamos RMS-szöghibája nyílt és zárt hurokban](<../abrak/figures/chapter9/comparison/comparison_hfi_angle_rms_open_closed.png>)

*9-6a. ábra: A kiinduló becslő HFI-munkapontjainak villamos RMS-szöghibája a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. Balra a nyílt, jobbra a zárt hurkú próbák eredményei láthatók. A szürke cella numerikus leállást, a vörös keret a kéréssel ellentétes előjelű átlagnyomatékot jelöl.*

Nagy nyomatéknál a (7.18) szerinti diagonális szalienciamodell elveszti érvényességét. A teljes $\mathbf L_{dq}^{\mathrm{HF}}$ differenciális induktivitásmátrix szerint $0$-tól $\pm20\ \text{N}\,\text{m}$-ig a relatív anizotrópia erős marad ($\rho_L=0{,}263\to0{,}344$, 7-3. ábra). $\pm20\ \text{N}\,\text{m}$-nél tekercsrendszerenként $i_d^*=-14{,}4\ \text{A}$ és $i_q^*=\pm138{,}8\ \text{A}$. A keresztirányú telítődés miatt $L_{qq}=63{,}5\ \mu\text{H}$ az $L_{dd}=67{,}2\ \mu\text{H}$ érték alá csökken. A csak a főátlót használó detektor meredeksége így $k_H=+0{,}416$-ról $-0{,}058$-ra vált. A kereszttelítődéshez tartozó $L_{dq}=\mp22{,}4\ \mu\text{H}$ a mágneses főtengelyt $\varphi_\Delta=\mp47{,}4^\circ$-kal fordítja el (7.19).

Nyílt hurokban a valódi szög az MTPA-pályán tartja a munkapontot, így a becslő tudja követni a tengelyt. Zárt hurokban az elforduló áramvektor és az előjelet váltó detektor pozitív visszacsatolást hoz létre. Ennek stabilizálásához kevés az utólagos, $30\ \text{A}$-es rácson tárolt $\varphi_\Delta$ korrekció. Ez indokolja a teljes $2\times2$-es differenciális induktivitásmátrixot használó áramválasz-előrejelzést és az érzékenységi kaput (8.3.2. és 8.3.3. alfejezet).

**SMO-munkapontok.** Üresjáratban $\pm500$, $\pm1000$ és $\pm2000\ \text{min}^{-1}$ mellett az RMS-szöghiba rendre $0{,}57^\circ$, $1{,}96^\circ$ és $4{,}25^\circ$ volt. Ugyanezeken a pontokon egy mintavételi lépés alatt $1{,}20^\circ$, $2{,}40^\circ$ és $4{,}80^\circ$ villamos elfordulás adódik. A szöghiba növekedése összhangban van három lehetséges időzítési hibával. Ezek a moduláció előtti feszültségparancs késése, az explicit Euler-integrálás és a megfigyelő ciklusonkénti kétszeri frissítése (7.7. alfejezet, 12-6. táblázat 8., 9. és 12. pont). A 8. fejezet megoldása a ciklus elején rögzített adatokkal dolgozik, $w_u=0{,}568$ feszültségsúlyt, implicit trapéz-megfigyelőt és normamegőrző Cayley-forgatást használ (8.2.1., 8.2.3. és 8.4.2. alfejezet).

Terhelés alatt a nyílt hurkú RMS-szöghiba legfeljebb $13{,}84^\circ$ volt. Zárt hurokban a $24$ motoros pont közül $10$-ben megfordult az átlagnyomaték. Mind a $24$ generátoros ponton helyes maradt az előjel (9-6b. ábra). A tíz motoros esetből nyolcban $95{,}3^\circ\ldots134{,}9^\circ$ volt az RMS-szöghiba. A két $\pm1000\ \text{min}^{-1}$-es, azonos előjelű $\pm10\ \text{N}\,\text{m}$-es ponton kisebb, $28{,}72^\circ$ és $29{,}00^\circ$ hiba adódott. Ezeken a nyomaték a minták $40\%$-ában, illetve $31\%$-ában mutatott a kéréssel ellentétes irányba.

![Az SMO-munkapontok villamos RMS-szöghibája nyílt és zárt hurokban](<../abrak/figures/chapter9/comparison/comparison_smo_angle_rms_open_closed.png>)

*9-6b. ábra: A kiinduló becslő SMO-munkapontjainak villamos RMS-szöghibája a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. Balra a nyílt, jobbra a zárt hurkú próbák eredményei láthatók. A vörös keret a kéréssel ellentétes előjelű átlagnyomatékot jelöl.*

A 7.5. alfejezetben tárgyalt három modellhiba motoros üzemben azonos irányban módosítja a megfigyelt feszültség fázisát.

- **Állórész-ellenállás hibája:** a megfigyelő $R_s^r=3{,}75\ \text{m}\Omega$ értéke a motormodell $8{,}0\ \text{m}\Omega$-jához képest $20\ \text{N}\,\text{m}$-nél ($\|\mathbf i_{dq}\|\approx139{,}6\ \text{A}$) $\Delta u_R=0{,}59\ \text{V}$ feszültséghibát okoz. Ez $500\ \text{min}^{-1}$-en ($\omega_e\Psi_{\mathrm{PM}}=2{,}61\ \text{V}$) $12{,}8^\circ$-kal, $1000\ \text{min}^{-1}$-en $6{,}5^\circ$-kal forgatja el a megfigyelt feszültségvektort.
- **Gyengített csúszómód-integrátor:** a (7.31) szerinti $k_s=0{,}001\ \text{A}^{-1}$ szigmoid-meredekség ezredére gyengíti az integrátort. A fennmaradó $\mathbf s\ne\mathbf 0$ áramhiba a (7.28)-ban elhanyagolt $\omega_e(L_d^r-L_q^r)\mathbf J\mathbf s$ csatoláson keresztül további fázistolást okoz.
- **Kereszttelítődési ellentmondás:** a (7.27) megfigyelő $L_{dq}=0$-val számol, ami ellentmond az utólagos (7.35) $\vartheta_{\mathrm{flux}}$ korrekciónak ($20\ \text{N}\,\text{m}$-nél $+12{,}5^\circ$).

A nagy szöghibájú futások egyik lehetséges magyarázata, hogy a nyomaték felfutásakor az együttes fázishiba túllépi a $2\theta$-detektor $\pm90^\circ$-os vonzási tartományát. A becslés így a $180^\circ$-kal eltolt egyensúly felé tart. A HFI- és SMO-ág $84$ végigfutó, terhelt zárt hurkú próbájából összesen $29$ adott ellentétes előjelű átlagnyomatékot. Az SMO átbillenése indokolja a teljes fluxustérképes $\mathbf v(\theta_c)$ feszültségmodellt, az eredő $8{,}0\ \text{m}\Omega$-os modell-ellenállást és a $2\pi$-periodikus, véges differenciás fázisdetektort (8.4.1. és 8.4.3. alfejezet).

**HFI–SMO átváltás.** Mind a négy terheletlen zárt hurkú rámpa végigfutott, $4{,}16^\circ\ldots11{,}40^\circ$ RMS-szöghibával. A nyolc terhelt rámpából nyílt hurokban hat indult helyes pólussal. Zárt hurokban mind a nyolc terhelt próba sikertelen volt (12-3. ábra). Két lassú rámpa az átváltás után numerikusan leállt. A hat végigfutó próba RMS-szöghibája $63{,}07^\circ\ldots102{,}53^\circ$ volt. Az eredeti koordinátor a sebességküszöb és az $5\ \text{ms}$-os áttűnési idő alapján kapcsolt, ami ismételt oda-vissza váltást okozott (7.6. alfejezet). A továbbfejlesztett koordinátor a becslések minőségét is figyelembe veszi (8.5.1. és 8.5.2. alfejezet).

### 9.5.3. Az eredeti üzemi profilok

Az öt kormányzási és a három célzott terhelési profil tervezett időtartama összesen $133{,}51\ \text{s}$ volt. A változó fordulatszámú és nyomatékkérésű futások a munkaponti mátrixban azonosított hibákat ellenőrizték (9-7. ábra, az idősorok a 12-4. ábrán). Az öt kormányzási profil zárt hurkú RMS-szöghibája $2{,}70^\circ$ és $6{,}74^\circ$ között maradt. A kétágú becslő tehát a vizsgált kormányzási manővereken működött, amíg a hajtás a nagy telítési és a terhelt átváltási tartományon kívül maradt.

A célzott terhelési profilokban három korábban azonosított hiba jelent meg.

- **Kis sebességű terhelési profil.** Nyílt hurokban $2{,}79^\circ$ volt a szöghiba RMS-e. Zárt hurokban a diagonális HFI-modell nagy nyomatéknál elvesztette a követést. A szöghiba RMS-e $113{,}62^\circ$, a nyomatékkövetési hibáé $16{,}14\ \text{N}\,\text{m}$ lett.
- **Nagy sebességű terhelési profil.** A $350\ \text{min}^{-1}$-ről induló nyílt hurkú futásban az SMO a HFI hibás pólusát vette át ($175{,}15^\circ$ RMS). Az SMO $\pi$-periodikus, kétszeres szögű detektora ezt nem javította ki (7.5. alfejezet). Zárt hurokban $103{,}91^\circ$ szöghiba és $18{,}28\ \text{N}\,\text{m}$ nyomatékhiba adódott.
- **Terhelt átváltási profil.** Az átváltási sáv ismételt keresztezésekor a zárt hurkú próba $t=7{,}13\ \text{s}$-nál numerikus túlcsordulással leállt.

![A nyolc üzemi profil villamos szög- és nyomatékkövetési hibája](<../abrak/figures/chapter9/fig_9_operating_profiles_matrix.png>)

*9-7. ábra: A végigfutott MIL-próbák teljes időtartamára számított villamos RMS-szöghiba és nyomatékkövetési RMS-hiba. Az időoszlop a profilok tervezett időtartamát adja meg. A szürke cellák numerikus leállást jelölnek.*

### 9.5.4. A polaritáshiba célzott diagnosztikája

A $100\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es munkaponton megfigyelt nyomatékmegfordulás okát az indulási terhelést és a pólusteszt próbatengelyének továbbvezetését módosító külön kontrollok vizsgálták (9-9. ábra). Az eredeti, rögzített tengelyű teszt álló helyzetben $+5\ \text{N}\,\text{m}$ kérésnél még helyes pólust választott ($\theta_{\mathrm{RMS}}=1{,}15^\circ$, $\bar T=+5{,}54\ \text{N}\,\text{m}$), $100\ \text{min}^{-1}$-en viszont már nulla nyomatékkérésnél is megjelent a félfordulatos hiba ($\theta_{\mathrm{RMS}}=178{,}50^\circ$, $\tilde\theta_{\mathrm{axis,RMS}}=1{,}59^\circ$).

A forgó, terhelt ponton a rögzített próbatengelyű teszt $152{,}94^\circ$ RMS-szöghibát adott, és amikor a próbatengely a PLL becsült sebességével mozgott, $20\ \text{ms}$ várakozás után $152{,}76^\circ$, $100\ \text{ms}$ után $152{,}94^\circ$ adódott (mindhárom esetben $-4{,}64\ \text{N}\,\text{m}$ átlagnyomatékkal). Amikor azonban egy további kontrollban a modellből ismert sebesség csak a próbatengelyt mozgatta, miközben az áramszabályozás továbbra is a becsült szöget használta, helyreállt a szögkövetés és a nyomatékirány ($\theta_{\mathrm{RMS}}=0{,}60^\circ$, $\bar T=+5{,}53\ \text{N}\,\text{m}$).

Ezek a kontrollok közvetlenül igazolják a próba közbeni rotormozgás szerepét a téves döntésben. Négy póluspárral ($p=4$) $100\ \text{min}^{-1}$-en $\omega_e=2400^\circ/\text{s}$, $300\ \text{min}^{-1}$-en $7200^\circ/\text{s}$ a villamos szögsebesség, így a 7.4. alfejezet pólustesztjében a két ellentétes impulzus kezdete között eltelő $16\ \text{ms}$ alatt a rotor rendre $38{,}4^\circ$-ot és $115{,}2^\circ$-ot fordul, és a próba két iránya a rotorhoz képest eltér a feltételezett $180^\circ$-tól (a $20\ \text{ms}$-os stabilizálással együtt a teljes $52\ \text{ms}$-os ciklus alatt $124{,}8^\circ$ és $374{,}4^\circ$ az elfordulás). A 8.3.5. alfejezet eljárása ezért $16$ ciklusra ($1{,}6\ \text{ms}$-ra) rövidíti a bipoláris pólusimpulzust, és a próbatengelyt mintánként a követett $\hat d$ tengelyhez igazítja.

Az alapáram az előmágnesezést is megváltoztatja, hiszen indulási nyomatékzár nélkül ($\mathbf i_{\mathrm{ref}}\ne\mathbf 0$) a pozitív próbaimpulzus $32$ szabályozási cikluson át az LF-inverz tábla $i_d=+20\ \text{A}$-es vágási határa fölé vitte az áramot (9.2.2. alfejezet). A továbbfejlesztett vezérlő emiatt a pólus megerősítéséig nullán tartja az áramreferenciát ($\mathbf i_{\mathrm{ref}}=\mathbf 0$, 8.3.4. alfejezet).

A kezdeti tengelybefogást a $\pm45^\circ$-os nyeregpont-kiléptetés segíti, amely a pólus megerősítése előtt elmozdítja a becslést a $q$ tengely közeléből, ahol a kis HFI-hibajel lassítaná a befogást (8.3.4. alfejezet).

![A polaritáskontrollok szöghibája és előjeles átlagnyomatéka](<../abrak/figures/chapter9/fig_9_polarity_control_results.png>)

*9-9. ábra: A pólusteszt kontrollpróbái a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. A nyomatékoszlopban a kék és a sárga rendre a kéréssel egyező és ellentétes előjelet, a szürke a nulla nyomatékkérést jelöl.*

### 9.5.5. A kiinduló helyzetbecslő MIL-vizsgálatának következtetései

A mérsékelt terhelésű kormányzási profilok, a terheletlen átváltások és a mérsékelten terhelt SMO-próba alapján érdemes megtartani a kétágú HFI–SMO felépítést (9.5.1–9.5.3. alfejezet). Forgó indításkor, nagy nyomatékon és terhelt átváltáskor a hibák a motor és a becslő leírásából, a paraméterezésből és az ütemezésből adódtak. Ezért az erősítéshangoláson túl a becslő szerkezetét is módosítani kellett. A 9-4. táblázat a feltárt okokat a 8. fejezetben kidolgozott megoldásokhoz rendeli.

**9-4. táblázat: A MIL-vizsgálat hibajelenségei és a tervezési válaszok.**

| Hibajelenség | Fő hibaforrás | Tervezési válasz |
|:---|:---|:---|
| HFI-pólustévesztés forgó indításkor | A rotor elfordulása a két próbaimpulzus között. | Indulási nyomatékzár és a követett tengelyhez igazított bipoláris pólusteszt (8.3.4. és 8.3.5. alfejezet). |
| HFI-tengelyvesztés nagy terhelésen | A diagonális detektor előjelváltása és az induktivitásmátrix főtengelyének elfordulása. | Teljes induktivitásmátrixra épülő áramválasz-előrejelzés és érzékenységi kapu (8.3.2. és 8.3.3. alfejezet). |
| Fordulatszámmal növekvő SMO-szöghiba üresjáratban | A feszültségút késése, valamint az ütemezés és a diszkretizáció hibái. | Időben illesztett feszültségbemenet és normatartó Cayley-forgatás (8.2.3. és 8.4.2. alfejezet). |
| Ellentétes előjelű SMO-átlagnyomaték motoros üzemben | Terhelésfüggő fázishiba és $\pi$-periodikus fázisdetektor. | Teljes fluxustérképes feszültségmodell és $2\pi$-periodikus fázisdetektor (8.4.1. és 8.4.3. alfejezet). |
| Instabil HFI–SMO átváltás terhelés alatt | Rögzített idejű áttűnés az eltérő ági becslések között. | A becslési minőséghez kötött átváltás, inaktív ági előtöltés és ugrásvédelem (8.5. alfejezet). |

## 9.6. A teljes fluxustérképes helyzetbecslő MIL-vizsgálata

A továbbfejlesztett becslő MIL-próbái azt vizsgálják, hogyan kezeli a 9.5. alfejezetben feltárt pólustévesztést, terhelés alatti követésvesztést és bizonytalan átváltást. A futások a szimulációs C-kód egymást követő változataival készültek. A végleges ECU aktív pólustesztjét és Cayley-forgatású SMO-ját a 10. fejezet vizsgálja próbapadon. A két megvalósítás eltéréseit a 9-1. táblázat foglalja össze.

A 9.6.2–9.6.3. alfejezet többpontos próbái az archivált alapváltozatot vizsgálták felharmonikusok nélkül és három térbeli felharmonikussal. Az állóhelyzeti indításhoz külön javítási jelölt is készült. A 9.6.4–9.6.5. alfejezet futásai a későbbi, holtidő-kompenzációt tartalmazó MIL-változatot használják (a négy szoftverváltozatot a 9-4a. táblázat különíti el).

**9-4a. táblázat: A 9.6. alfejezetben és a 10. fejezetben vizsgált szoftverváltozatok fő jellemzői.**

| Változat (alfejezet) | Inverter-holtidő kezelése | Mágneses modell és előrejelző / megfigyelő | Indulási pólusazonosítás |
|:---|:---|:---|:---|
| Archivált MIL-alapváltozat (9.6.2–9.6.3.) | Nincs C-kódos holtidő-kompenzáció | $0$ vagy $3$ harmonikus (közös motor + becslő) | Költségellenőrzés nélküli indulás |
| MIL indulási javítási jelölt (9.6.2.) | Nincs C-kódos holtidő-kompenzáció | $3$ harmonikus + átlagfluxusos becslő | $24$ szög + ellenpólus-költség ($C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$) |
| Holtidő-kompenzált MIL-változat (9.6.4–9.6.5.) | `(9.7)` holtidő + C-kód kompenzáció | Hermite-tábla, RK4 HFI, H6-kompenzált SMO | Névleges táblák és párosított kontrollok |
| Végleges célhardveres ECU (8. és 10. fejezet) | Előremeneti SVPWM holtidő-komp., $w_u=0{,}568$ | Kalibrált átlagos + középszögű H6 HFI, átlagfluxusos Cayley-SMO | $16$ ciklusos $\pm\hat d$ aktív pólusimpulzus |

- **Állóhelyzeti indítás (9.6.2. alfejezet).** A pólus azonosítása 16 kezdőszögről, majd a javítási jelölt ellenőrzése a hibás és néhány további szögön.
- **Terhelt HFI-követés (9.6.2. alfejezet).** Három zajos állóhelyzeti pont, egy 9 pontos irányváltási profil és egy 34 pontos kis sebességű rámpasorozat szög- és nyomatékeredményei.
- **Átváltás és zavarelhárítás (9.6.3. alfejezet).** Átadás egy $600\ \text{min}^{-1}$-ig gyorsító rámpán, majd helyreállás szöglökések és vivőkimaradások után egy külön, 15 munkapontos profilon.
- **Paraméterérzékenység (9.6.4. alfejezet).** Az ellenállás, a mágneses táblák, a tápfeszültség és az árammérés eltéréseinek szűrése 18 futásban, két profilon. A fluxustábla hatását külön sorozat vizsgálja nagyobb terhelésen és fordulatszámon, a szög- és nyomatékhibát együtt értékelve.
- **Párosított kontrollok és kormányzási profil (9.6.5. alfejezet).** A névleges futáshoz képest az egyik kontroll az SMO hatodik harmonikus korrekcióját kapcsolja ki, a másik a negyedrendű Runge–Kutta (RK4) HFI-prediktort cseréli Euler-változatra. A dinamikus próbát egy $120^\circ/\text{s}$-os parkolási profil adja.

### 9.6.1. Inverter-holtidő és feszültségrekonstrukció a MIL-ben

A holtidő alatt mindkét kapcsoló kikapcsolt állapotban van (a 9-9a. ábra sárga sávjai). A fázisáram előjele határozza meg, hogyan tér el a hídláb átlagfeszültsége az ideális értéktől [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). A MIL-ben a (9.1) egyenlet névleges $d_x$ kitöltése helyett az effektív $d_{x,\mathrm{eff}}$ érték szerepel. A holtidőarány $D_{\mathrm{dead}}=0{,}02425$, az áramfüggő korrekció telítési határa $I_{\mathrm{slope}}=5{,}0\ \text{A}$.

$$
d_{x,\mathrm{eff}}
=d_x-\frac{D_{\mathrm{dead}}}{2}\,\operatorname{sat}_{[-1;\,1]}\!\left(\frac{\bar i_x}{I_{\mathrm{slope}}}\right),
\qquad
x\in\{a,b,c\},
\tag{9.7}
$$

A $\bar i_x$ változó az $x$ fázisáram átlaga a $200\ \mu\text{s}$-os fél vivőperiódus alatt. A $\operatorname{sat}_{[-1;\,1]}$ operátor a bemenetét a megadott tartományra korlátozza. A C-kód a PWM-kitöltésekből és a holtidő-korrekcióból számolja ki a három hídláb átlagfeszültségét [[13]](https://doi.org/10.1109/TPEL.2017.2783920). A megfigyelő ezek Clarke-transzformáltját kapja $\alpha\beta$ feszültségként. A C-kód kompenzációja a 9.6.4–9.6.5. alfejezet futásaiban aktív. A 9.6.2–9.6.3. alfejezet archivált próbái az ezt megelőző kóddal készültek.

![A kapcsolók holtideje, a feszültségimpulzus rövidülése és az átlagfeszültség korrekciója](<../abrak/figures/chapter9/fig_9_dead_time_voltage_paths.png>){width=80%}

*9-9a. ábra: Inverter-holtidő és feszültségrekonstrukció a MIL-ben.*

### 9.6.2. Állóhelyzeti indulás, kezdőszög-függés és dinamikus HFI-rámpák

**Állóhelyzeti indítás.** A HFI-nek álló helyzetben a mágneses tengelyt és a pólust is azonosítania kell [[88]](https://doi.org/10.1109/TIA.2008.921418). A terheletlen próbában a rotor $16$ különböző villamos szögről, a becslő mindig $0^\circ$-ról indult. Az állóhelyzeti szakasz utolsó $0{,}15\ \text{s}$-ában mindkét tekercsrendszeren végig megerősített pólus, normál becslőállapot és legfeljebb $30^\circ$-os villamos szöghiba kellett a sikeres minősítéshez.

Az alapváltozattal $9$ indulás sikerült. A másik hét kezdőszögön a becslés az ellenkező pólus közelében maradt. A becslő hibaállapotba került, a hajtás pedig nem képzett nyomatékot (12-6. ábra és 12-8. táblázat). A javítási jelölt $24$ szöget vizsgál, majd összeveti a kiválasztott pólus $C_\mathrm{p}$ és az ellenpólus $C_\mathrm{o}$ illesztési költségét. Ha $C_\mathrm{p}<1{,}0$ és $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$, $180^\circ$-kal átfordítja a becsült szöget.

A javítási jelölt mind a hét korábban hibás kezdőszögön sikeresen indult (9-10. ábra). A rövid, terheletlen sorozat $12$ futása a hét hibás szöget, négy kontrollszöget és egy további szöget fedett le. A teljes, $1{,}6\ \text{s}$-os profil $20\ \text{N}\,\text{m}$-es terheléslépcsőt is tartalmazott, és $10$ szögön futott le (a hét korábban hibás és három kontrollszögön). Mindkét sorozat minden indulása sikerült. A szögeket a 12.4.2. alfejezet közli.

A teljes profil $20\ \text{N}\,\text{m}$-es lépcsőjén négy kezdőszögnél ($45^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) $21{,}52\ldots21{,}92\ \text{N}\,\text{m}$ átlagnyomaték adódott. Ezeken a szögeken a beállt szöghiba legfeljebb $0{,}68^\circ$, mind a tíz futást figyelembe véve legfeljebb $1{,}10^\circ$ volt. A nyomatéktöbblet oka, hogy az állandó paraméteres MTPA-referencia-generátor (5.2.2. alfejezet) és a harmonikus fluxustérkép eltérően írja le a motort. A fluxustérkép álló helyzetben is függ a rotorszögtől. Hasonló modellkülönbség a 9.5.1. alfejezetben is nyomatékeltérést okozott. A végleges ECU aktív pólusimpulzusát a 8.3.5. alfejezet, a hozzá tartozó próbapadi eredményeket a 10.5. alfejezet mutatja be.

A beállási időt a futás kezdetétől addig az időpontig mérték, amelytől az állóhelyzeti szakasz végéig mindhárom indulási feltétel folyamatosan teljesült. A teljes profilon az első tekercsrendszer $19{,}5\ldots29{,}1\ \text{ms}$ alatt állt be. Mind a tíz futásban ez egybeesett a pólus megerősítésével (12-5. ábra).

![Az állóhelyzeti indulás sikeressége a rotor kezdeti villamos szöge szerint](<../abrak/figures/chapter9/fig_9_21_startup_angle_sweep.png>){width=90%}

*9-10. ábra: Beállt villamos csúcsszöghiba a kezdeti rotorszög szerint, az első tekercsrendszeren.*

**Terheléses HFI-próbák.** Az áramszabályozás mindhárom próbában a HFI becsült szögét használta. A zajos állóhelyzeti próbában a kezdeti rotorszög $270^\circ$, a hozzáadott áramzaj RMS-e $0{,}1\ \text{A}$ volt. A kilencpontos próba az irányváltásokat vizsgálta (12-7. ábra), a négynegyedes sorozat a terhelt és a terheletlen rámpákat.

**Munkaponti feltételek.** A terhelési profilokban minden rámpát $0{,}2\ \text{s}$-os türelmi idő követett. Az ezután kezdődő ablakban mindkét tekercsrendszeren teljesülniük kellett a szög-, sebesség- és fázisáramcsúcsra megadott határoknak.

$$
|\Delta\theta_e|\le 10{,}0^\circ,
\qquad
|\Delta\omega_e|\le 5{,}0\ \text{rad/s},
\qquad
i_{\mathrm{peak}}\le 200\ \text{A}.
\tag{9.8}
$$

A (9.8) egyenletben $\Delta\theta_e=\tilde\theta_e$ a (9.5) szerinti villamos szöghiba, $\Delta\omega_e=\omega_e-\hat\omega_e$ a villamos sebességhiba, $i_{\mathrm{peak}}$ pedig a fázisáram csúcsértéke. Négy póluspárnál az $5\ \text{rad/s}$-os határ $11{,}9\ \text{min}^{-1}$ mechanikai fordulatszám-eltérésnek felel meg. A pólusfeltétel a teljes munkapontra vonatkozik. A kiértékelés az átlagnyomaték eltérését ($\Delta M=\bar T-T_{\mathrm{ref}}$) külön rögzíti, mivel a nyílt hurkú referencia-generátor és a szögfüggő fluxustérkép közötti modellkülönbség pontos szögkövetés mellett is okozhat nyomatéktöbbletet. A becslő megfelelőségét a pólusfeltétel és a (9.8) határai alapján értékelik.

**Munkaponti eredmények.** A három profil felharmonikusok nélkül ($0$ felharmonikus) és a $\mathcal H=\{2,4,6\}$ felharmonikusokkal futott. A motor és a becslő felharmonikustartalma együtt változott. A 9-10a. ábra a kért profil alatt, a munkapontok sorrendjében mutatja a csúcsszöghibát és a minősítést.

Felharmonikusok nélkül az állóhelyzeti próba $1/3$, az irányváltás $8/9$, a rámpasorozat $33/34$ munkapontja felelt meg. Három felharmonikussal ugyanezek az arányok $3/3$, $9/9$ és $34/34$. A két konfiguráció eredménye a motor és a becslő együttes változtatását jellemzi. A felharmonikus-kompenzáció önálló hatását a 9.6.5. alfejezet vizsgálja rögzített motormodellen. Négy munkapont becslői feltételt sértett, további két ponton az átlagnyomaték tért el a kéréstől.

- **Villamos sebességhiba.** Felharmonikusok nélkül a zajos állóhelyzeti próba $0$ és $20\ \text{N}\,\text{m}$-es pontján $5{,}36$ és $5{,}19\ \text{rad/s}$ csúcshiba jelentkezett. A rámpasorozatban a $0{,}1\ \text{s}$-os rámpával elért, terheletlen $-400\ \text{min}^{-1}$-es ponton $15{,}79\ \text{rad/s}$ adódott. Mindhárom érték átlépte az $5\ \text{rad/s}$-os határt.
- **Pólusfeltétel.** A kilencpontos irányváltás 5. pontján ($-400\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$) felharmonikusok nélkül $0{,}18^\circ$ volt a beállt csúcshiba. A pólusmegerősítés a rámpa vagy a türelmi idő alatt megszakadt, ezért a munkapont nem felelt meg.
- **Átlagnyomaték.** Három felharmonikussal a rámpasorozat mindkét $-20\ \text{N}\,\text{m}$-es állóhelyzeti pontja teljesítette a becslői feltételeket, $1{,}1^\circ$ alatti beállt szöghibával. Az átlagnyomaték mindkét rámpaidővel körülbelül $-21{,}85\ \text{N}\,\text{m}$ volt. Az eltérést a referencia-generátor és a harmonikus fluxustérkép eltérő nyomatékmodellje okozza.

![A három HFI-próba kért fordulatszám- és nyomatékprofiljai, valamint az alattuk azonos sorrendben elhelyezett munkaponti csúcsszöghibák és a sérült feltételek](<../abrak/figures/chapter9/fig_9_hfi_profile_point_diagnostics.png>){width=100%}

*9-10a. ábra: Terheléses HFI-próbák a MIL-ben. A mátrix a két tekercsrendszer közül a nagyobb beállt villamos csúcsszöghibát mutatja. A piros keret becslői feltételsértést jelöl. V a villamos sebességhiba határértékének túllépését, P a pólusfeltétel sérülését jelöli.*

### 9.6.3. HFI–SMO átváltási profilok és nagy szöglökésből való helyreállás

**Gyors HFI–SMO átváltás.** A próbában a HFI átadta a szögbecslést az előszinkronizált Super-Twisting SMO-nak [[87]](https://doi.org/10.3390/electronics15163526). A rotor $270^\circ$ villamos szögről indult. A kért profilt és a kiértékelési ablakokat a 9-11. ábra mutatja.

Az első tekercsrendszer indulási csúcshibája felharmonikusok nélkül $5{,}45^\circ$, három felharmonikussal $30{,}45^\circ$ volt. Az utóbbi a kezdeti tengelybefogáskor átlépte a 4.2. alfejezet $30^\circ$-os pillanatnyi célértékét. Ebben a MIL-változatban a hatodik harmonikust még a középszögű kiértékelés bevezetése előtt vizsgálták (8.3.2. alfejezet).

A 9.6.2. alfejezet beállási feltételeit a tranziens utáni ablakokra alkalmazták. Ezekben a csúcshiba mindkét konfigurációban $4^\circ$ alatt, a $600\ \text{min}^{-1}$-es ponton $1{,}02^\circ$ volt. Ezen a ponton a három felharmonikussal futó becslő átmenetileg helyreállítási módba lépett, így az üzemiállapot-feltétel sérült (9-11. ábra). Ez az eredmény is az átlagos keresőtáblát használó ECU-SMO megvalósítását támasztja alá (8.1.3. és 8.4.1. alfejezet).

![A HFI–SMO átváltási próba kérései és a beállt szöghiba kiértékelési ablakai](<../abrak/figures/chapter9/fig_9_21_handover_and_evaluation_time_compact.png>){width=84%}

*9-11. ábra: HFI–SMO átváltási próba. A szürke sávok a kiértékelési ablakokat jelölik. A cellák az első tekercsrendszer ablakonkénti csúcshibáit adják meg. Az S jel a normál üzem feltételének sérülését mutatja, amelyet ezen a munkaponton a helyreállítási módba váltás okozott.*

**Zavarelhárítás.** A $15$ munkapontból álló profil hat $\pm90^\circ$-os szöglökéssel és három vivőkimaradással vizsgálta a becslő és a hiszterézises koordinátor együttműködését. A kilenc zavart mindkét tekercsrendszeren értékelték. Három felharmonikussal mind a $15$ munkapont és mind a $18$ tekercsrendszerenként értékelt esemény megfelelt. Az első tekercsrendszer $15{,}6\ldots127{,}4\ \text{ms}$ alatt zárt újra, az elengedési szöghiba $0{,}04^\circ\ldots0{,}82^\circ$ volt (9-12. ábra).

Felharmonikusok nélkül csak az első három munkapont felelt meg. Az első $+90^\circ$-os szöglökéskor a becslő mindkét tekercsrendszeren helyreállítási módba lépett, és a zavar kiértékelési ablakában ott maradt. A későbbi zavarok így már megszakadt követés közben érkeztek, és az első tekercsrendszeren az üzemiállapot- és a pólusfeltétel is sérült. A motor és a becslő felharmonikustartalma együtt változott. Az eredmény az archivált MIL-változat helyreállítási küszöbének érzékenységét mutatja. A kompenzáció önálló hatásához rögzített motormodellű kontroll szükséges (9.6.5. alfejezet).

A 9-12. ábra (c) panelje külön diagnosztikai futást mutat. Ebben a helyreállítás sikertelen volt, ezért az állapotgép hibaállapotba lépett.

![A zavarelhárítási próba kérései, zavareseményei, munkaponti minősítése és újrazárási eredményei](<../abrak/figures/chapter9/fig_9_22_full_lut_recovery_and_clean_current.png>){width=100%}

*9-12. ábra: Zavarelhárítás a MIL-ben. (a) A + és − jel a $90^\circ$-os szöglökés irányát, a C a vivőkimaradást mutatja. A piros cellákban P a pólusfeltétel, S az üzemiállapot-feltétel sérülését jelöli az első tekercsrendszeren. (b) Újrazárási idő a zavar végétől, alatta az elengedési szöghiba. Mindkét mennyiség a három felharmonikusos futás első tekercsrendszerére vonatkozik. (c) Külön diagnosztikai futás, amelyben a helyreállítási módot hibaállapot követte.*

### 9.6.4. Paraméter-érzékenységi és robusztussági vizsgálat

**Paraméter-érzékenységi szűrés.** A két profil egy állóhelyzeti HFI-próba ($0\to20\ \text{N}\,\text{m}$) és egy terhelt HFI–SMO átváltás ($0\to600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$). Mindkettő névleges beállítással és a 9-13. ábra nyolc eltérésével futott. A becslő változatlan paramétereket használt. A mágneses eltérést mind a 15 fluxus- és induktivitástáblára alkalmazták. A HFI-próba munkapontjai $0{,}6\ \text{s}$-ig, a hibrid próba munkapontjai $0{,}8\ \text{s}$-ig tartottak. A beállt szöghibát minden esetben az utolsó $0{,}15\ \text{s}$ alapján számították. A modell tartalmazta a (9.7) szerinti inverter-holtidőt, a C-kód pedig annak kompenzációját.

A $18$ futásból $16$ teljesítette a becslői feltételeket és $2{,}5^\circ$ alatti beállt RMS-szöghibát adott (9-13. ábra). A két hibás futásban a névleges $0{,}1554\ \text{A}$-es ADC-lépésköz négyszeresére ($\approx0{,}62\ \text{A}$) nőtt. Ez elnyomta a nagyfrekvenciás áramválasz kis amplitúdójú irányinformációját. Mindkét profilon megszakadt a követés. A beállt RMS-szöghiba a HFI-próbában $46{,}50^\circ$, az átváltási próbában $91{,}47^\circ$ volt. A teljes futások mintáinak rendre $45{,}5\%$-ában és $53{,}5\%$-ában haladta meg a szöghiba a $30^\circ$-ot (12-9. táblázat).

Az állóhelyzeti HFI-próbában a mágneses táblák $\pm10\%$-os skálázásával $1{,}15^\circ$ és $1{,}30^\circ$ RMS-szöghiba adódott. Az átlagnyomaték így is $1{,}69$, illetve $2{,}34\ \text{N}\,\text{m}$-rel tért el a kéréstől. A részletes mutatókat és a holtidő-kompenzáció előtti kóddal való összevetést a 12-9. táblázat közli.

![A beállt villamos RMS-szöghiba a két üzemi profilon](<../abrak/figures/chapter9/fig_9_perturbation_matrix.png>)

*9-13. ábra: Beállt villamos RMS-szöghiba fokban az állóhelyzeti és a hibrid profilon. A sárga háttér legalább $2{,}5^\circ$-os RMS-szöghibát jelöl.*

**Fluxustábla-eltérés nagy terhelésen és fordulatszámon.** A holtidő-kompenzáció előtti kóddal a $-10\%$-os mágneses eltérés mindkét profilon követésvesztést okozott (12-9. táblázat). A kvantálási hibán kívül erre az eltérésre volt legérzékenyebb a becslő, ezért külön fluxusskálázási sorozat készült. A becslő paraméterei állandók maradtak. A sorozat az eltérés fokozatos hatását, a szög- és nyomatékhiba kapcsolatát, valamint a nagyobb terhelés és fordulatszám hatását vizsgálta.

A próbák a közös fluxusállapotú motormodell folytonos deriváltú, Hermite-interpolációs keresőtábláit használják (9.2.3. alfejezet). A motor lépésköze $10\ \mu\text{s}$, a szabályozás periódusa $100\ \mu\text{s}$, a HFI amplitúdója $5\ \text{V}$, a kezdeti szög $0^\circ$. Hozzáadott áramzaj nincs. Az itt vizsgált SMO harmonikus modellt használ, ezért a számszerű eredmények erre a változatra érvényesek. Az ECU átlagfluxus-táblára épülő változatát a 8. fejezet ismerteti.

A 9-15. ábra (a) panelje adja meg a hibrid profil fordulatszám- és nyomatékkérését. Az állóhelyzeti HFI-profil ennek első két munkapontját fedi le ($0$–$1{,}6\ \text{s}$). A 9-14. ábrán minden munkapont utolsó $0{,}15\ \text{s}$-ából számított hibák szerepelnek.

![A fluxusmodell skálázásának hatása a villamos szög- és nyomatékhibára](<../abrak/figures/chapter9/fig_9_flux_model_error_comparison.png>)

*9-14. ábra: A szimulált motor fluxustábláinak skálázási próbái. A nyomatékhiba a $10\ \mu\text{s}$-onként számított össznyomaték átlagának abszolút eltérése a kéréstől.*

A névleges, a $0{,}95$-ös és a $0{,}90$-es HFI-futás stabilan követte a szöget, helyes pólussal és $15\ \text{min}^{-1}$-en belüli fordulatszámhibával. A HFI- és a hibrid profil közös állóhelyzeti, $20\ \text{N}\,\text{m}$-es pontján a $0{,}90$-es skálázás helyes pólust és $0{,}355^\circ$ RMS-szöghibát adott ($[1{,}45;1{,}60]\ \text{s}$). Az átlagnyomaték eközben $18{,}2314\ \text{N}\,\text{m}$ volt, vagyis az eltérés $1{,}7686\ \text{N}\,\text{m}$.

A nyomatékeltérés oka itt is a nyílt hurkú nyomaték-előrecsatolás (9-14. ábra). A referencia-generátor a névleges fluxushoz tartozó áramot kéri. A motor kisebb fluxusa ugyanennél az áramnál kisebb mágneses nyomatékot ad az (5.65) szerint. A kisebb szöghiba tehát önmagában nem biztosít pontosabb nyomatékképzést.

A 9-15. ábra a névleges és a $0{,}90$-es fluxusskálázású hibrid futást hasonlítja össze. A $0{,}90$-es futásban, $20\ \text{N}\,\text{m}$-en az SMO beállt szöghibája $800\ \text{min}^{-1}$-en $5{,}88^\circ$, $1400\ \text{min}^{-1}$-en $6{,}04^\circ$ volt (9-14. ábra). A szűrővizsgálatban a $600\ \text{min}^{-1}$-es, $10\ \text{N}\,\text{m}$-es ponton $2{,}44^\circ$ adódott (12-9. táblázat). Az eltérés értelmezésénél a nagyobb terhelés és fordulatszám mellett a Hermite-interpolációs táblakészletet is figyelembe kell venni.

A névleges futás első gyorsítórámpáján a becslő $t=1{,}6333\ \text{s}$-nál, mintegy $108\ \text{min}^{-1}$-en helyreállítási módba lépett. Körülbelül $32\ \text{ms}$ után visszatért a normál követésbe. A 9-15. ábra (b) paneljén látszik, hogy a váltás előtt $0{,}4\ \text{ms}$-mal ($t=1{,}6329\ \text{s}$) a szűrt HFI-költség $0{,}02082$ volt, vagyis éppen átlépte a $0{,}02$-es érvényességi küszöböt. A $0{,}90$-es futás költsége a küszöb alatt maradt.

![Fluxusmodell-eltérés hatása](<../abrak/figures/chapter9/fig_9_24_current_paired_diagnostics_linked_zoom.png>)

*9-15. ábra: A névleges és a $0{,}90$-es motorfluxusú hibrid futás. (a) A kért fordulatszám- és nyomatékprofil, alatta az első tekercsrendszer villamos szöghibája. A függőleges vonal a névleges futás első helyreállításának kezdetét jelöli. (b) A szűrt HFI-költség a helyreállítás kezdetéhez igazítva, logaritmikus skálán. A jelölt minta az első küszöbtúllépés, az alsó sáv a követés és a helyreállítás időszakát mutatja.*

### 9.6.5. Párosított algoritmuskontrollok és dinamikus profilkövetés

A párosított kontroll egyetlen becslőelemet változtat meg. Így mérhető annak önálló hatása, miközben a motor, a profil, a kezdeti feltételek és a kiértékelési ablakok azonosak. A 9.6.2–9.6.3. alfejezetben a motor és a becslő felharmonikustartalma együtt változott. A következő próbák rögzített motormodellen futnak.

A referencia a 9.6.4. alfejezet névleges hibrid futása. A motor három térbeli felharmonikussal ($\mathcal H=\{2,4,6\}$) és Hermite-interpolációs keresőtáblával működik. A $0{,}8\ \text{s}$-os munkapontok között $0{,}25\ \text{s}$-os rámpa vezet (9-15. ábra (a) panel). A mérőszámokat a munkapont utolsó $0{,}15\ \text{s}$-ából számítják. A HFI referenciaprediktora RK4-integrálást, az SMO hatodik harmonikus korrekciót használ. A kontrollfutások C-forrása csak a vizsgált becslőelemet megvalósító fájlokban tér el (9-5. táblázat).

**9-5. táblázat: A párosított kontrollok beállt villamos RMS-szöghibája munkapontonként. A kontrolloszlopok csak a fejlécben megnevezett becslőelemben térnek el a referenciától. Az Euler-kontroll a csak HFI-t használó, kétpontos profilon futott.**

| Kért munkapont [min⁻¹ / N m] | Kiválasztott becslőág | Referencia [°] | Euler-prediktor [°] | SMO hatodik harmonikus korrekció nélkül [°] |
|---|---|---:|---:|---:|
| 0 / 0 | HFI | 1,550 | 0,344 | 1,550 |
| 0 / 20 | HFI | 0,592 | 2,175 | 0,592 |
| 800 / 20 | SMO | 0,695 | — | 1,212 |
| 1400 / 20 | SMO | 0,833 | — | 0,960 |
| 0 / 0 (visszatérés) | HFI | 3,443 | — | 3,453 |

**Az SMO hatodik harmonikus korrekciója.** A korrekció a két mozgó munkapontban $79{,}26\%$-kal és $83{,}03\%$-kal csökkentette a szöghiba hatodik harmonikusának amplitúdóját (9-6. táblázat). A teljes RMS-szöghiba $1{,}212^\circ$-ról $0{,}695^\circ$-ra, illetve $0{,}960^\circ$-ról $0{,}833^\circ$-ra csökkent. Az össznyomaték hatodik harmonikusa $10{,}4\%$-kal, illetve $3{,}5\%$-kal lett kisebb. Az átlagos nyomatékhiba eltérése $0{,}0065$ és $0{,}0060\ \text{N}\,\text{m}$ volt. Az össznyomaték hatodik harmonikusát ezekben a próbákban elsősorban a motor térbeli fluxus-felharmonikusa határozza meg.

Álló helyzetben a HFI adja a szögbecslést. A $t=1{,}6333\ \text{s}$-os helyreállítás mindkét futásban azonos időpontban kezdődött (9.6.4. alfejezet), az ezután megfigyelt különbség a korrekció hatását mutatja. A teljes RMS-szöghiba legfeljebb $0{,}52^\circ$-kal javult, a nyomatékképzés érdemben alig változott. Ez alátámasztja az ECU-SMO átlagfluxus-táblára épülő megvalósítását (9-1. táblázat, 8.4.1. alfejezet).

**9-6. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának hatása $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó egyoldalas (nem csúcstól csúcsig számított) érték.**

| Fordulatszám [min⁻¹] | Szöghiba H6-amplitúdója, korrekció nélkül [°] | Szöghiba H6-amplitúdója, korrekcióval [°] | Csökkenés [%] | Össznyomaték H6-amplitúdója, nélküle / vele [N m] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 0,498 / 0,447 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,667 / 0,644 |

**A HFI-áramválasz előrejelzése.** A kontroll az RK4-prediktor helyére a korábbi, előrelépő Euler-változatot tette, a jelenlegi feszültség-időablakhoz és Hermite-interpolációs táblához illesztve. A két függvény más numerikus részletekben is eltér, így a próba a két teljes megvalósítást hasonlítja össze. Üresjáratban az Euler-, a $20\ \text{N}\,\text{m}$-es ponton az RK4-prediktor ad kisebb hibát (9-5. táblázat). Terhelésen a csúcshiba RK4-gyel $1{,}047^\circ$, Eulerrel $3{,}386^\circ$ volt. Mindkét érték a $30^\circ$-os határ alatt maradt.

A MIL-referencia az RK4-prediktort használja, mert a terhelt ponton az Euler-változat hibája több mint háromszoros. A végleges ECU-n a (8.18) szerinti, szakaszonként egy középponti kiértékelésből álló prediktor fut.

**Parkolási profil követése.** A névleges becslő zárt hurokban követte a 10. fejezet $120^\circ/\text{s}$-os parkolási profiljának első $1{,}6\ \text{s}$-át a tárolt fordulatszám- és nyomatékkéréssel. A becslő $25{,}9\ \text{ms}$ után állt normál üzembe. A kérés folyamatosan változott, így a kiértékelés egyetlen, indulás utáni $[0{,}2;1{,}6]\ \text{s}$-os ablakot használ. Ebben az RMS-szöghiba $1{,}017^\circ$, a csúcs $2{,}49^\circ$ volt. Az átlagos abszolút nyomatékhiba (MAE) $0{,}482\ \text{N}\,\text{m}$, a fordulatszám RMS-hibája $2{,}04\ \text{min}^{-1}$ lett. Az indulással együtt $1{,}117^\circ$ RMS- és $4{,}47^\circ$ csúcshiba adódott, a teljes futás a $30^\circ$-os szöghatár alatt maradt.

### 9.6.6. A kiinduló és a továbbfejlesztett eljárás MIL-összevetése

**Az összevetés feltételei.** A kiinduló becslő külön LF/HF motormodellen, holtidőmentes inverterrel futott (9.2.2. és 9.5. alfejezet). Az alapjelek $0{,}5\ \text{s}$-ig állandók voltak, a kiértékelés a $[0{,}40;0{,}50]\ \text{s}$-os ablakra vonatkozott. A továbbfejlesztett becslő próbái a közös harmonikus fluxusmodellt (9.2.3. alfejezet) és a (9.7) szerinti holtidőt használták. A munkapontokat $0{,}25\ \text{s}$-os rámpa előzte meg, a $0{,}8\ \text{s}$-os pontok utolsó $0{,}15\ \text{s}$-a került az értékelésbe (9.6.1–9.6.5. alfejezet).

A két sorozatban eltér a motormodell, a gerjesztés előzménye és a kiértékelési ablak. A 9-7. táblázat ezért az egyes becslőváltozatok működését mutatja be jellemző üzemállapotokban. A 9-8. táblázat a 9-4. táblázatban azonosított hibák szerint összesíti a zárt hurkú eredményeket. A MIL és az ECU eltéréseit a 9-1. táblázat adja meg.

**Öt jellemző üzemállapot.** Az összevetés az állóhelyzeti üresjáratot és a $+20\ \text{N}\,\text{m}$-es terhelést, a nagy sebességű motoros üzemet ($+20\ \text{N}\,\text{m}$), a terhelt átváltást és a $120^\circ/\text{s}$-os parkolást fedi le (9-7. táblázat).

**9-7. táblázat: A kiinduló és a továbbfejlesztett helyzetbecslő zárt hurkú MIL-eredményei reprezentatív munkapontokban és üzemi profilokon.**

| Üzemállapot és kérés | Becslőváltozat (kiértékelési ablak) | Szög-RMS [°] | Átlagos össznyomaték [N m] | Nyomatékirány és üzemi állapot |
|:---|:---|---:|---:|:---|
| Állóhelyzeti üresjárat ($0\ \text{min}^{-1}$, $0\ \text{N}\,\text{m}$, HFI) | Kiinduló ($0{,}40\text{–}0{,}50\ \text{s}$) | 3,998 | 0,000 | Megfelelő állóhelyzeti követés |
| | Fejlesztett, referencia / Euler ($0{,}65\text{–}0{,}80\ \text{s}$) | 1,550 / 0,344 | 0,001 | Megfelelő állóhelyzeti követés |
| Állóhelyzeti névleges terhelés ($0\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$, HFI) | Kiinduló ($0{,}40\text{–}0{,}50\ \text{s}$) | 106,287 | −13,879 | Ellentétes ($k_H$ előjelváltás, tengelyvesztés) |
| | Fejlesztett, HFI- és hibrid közös szakasz ($1{,}45\text{–}1{,}60\ \text{s}$) | 0,592 | 20,148 | Helyes (stabil teljes mátrixos követés) |
| Nagy sebességű motoros terhelés ($+20\ \text{N}\,\text{m}$, SMO) | Kiinduló, $1000\ \text{min}^{-1}$ ($0{,}40\text{–}0{,}50\ \text{s}$) | 116,548 | −15,984 | Ellentétes (fázistolás és $2\theta$-átbillenés) |
| | Fejlesztett, $800$ / $1400\ \text{min}^{-1}$ ($2{,}25\text{–}2{,}40$ / $3{,}05\text{–}3{,}20\ \text{s}$) | 0,695 / 0,833 | 20,973 / 21,005 | Helyes (stabil $2\pi$-periodikus követés) |
| Terhelt HFI–SMO átváltási rámpa | Kiinduló, $200\to 600\to 200\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$ ($0\text{–}2{,}20\ \text{s}$) | 63,072 | 1,946 | Sikertelen átadás, követésvesztés |
| | Fejlesztett, $0\to 600\ \text{min}^{-1}$, $+10\ \text{N}\,\text{m}$ (beállt ablakok) | 1,270 | 10,389 | Helyes (tranziens RMS: $1{,}481^\circ$) |
| Dinamikus parkolási profil ($120^\circ/\text{s}$) | Kiinduló, teljes profil ($0\text{–}34{,}2\ \text{s}$) | 4,561 | — | Megfelelő (nyomaték-RMS-hiba: $1{,}439\ \text{N}\,\text{m}$) |
| | Fejlesztett, kezdeti szakasz ($0{,}20\text{–}1{,}60\ \text{s}$) | 1,017 | — | Megfelelő (nyomaték-MAE: $0{,}482\ \text{N}\,\text{m}$) |

- **Nagy terhelésű HFI.** Az állóhelyzeti $+20\ \text{N}\,\text{m}$-es ponton az $L_{qq}<L_{dd}$ feltétel mellett a diagonális detektor meredeksége negatív lett ($k_H=-0{,}058$), a mágneses főtengely pedig $\varphi_\Delta=-47{,}4^\circ$-kal elfordult. Ez magyarázza a kiinduló becslő tengelyvesztését és a fékezőnyomatékot (9.5.2. alfejezet). A teljes $2\times2$-es $\mathbf L_{dq}$ differenciális induktivitásmátrixot és érzékenységi kaput használó becslő ugyanezen a terhelésen $1^\circ$ alatti RMS-szöghibát és helyes átlagnyomaték-irányt adott.
- **Motoros SMO-üzem.** $+20\ \text{N}\,\text{m}$-nél a modellhibák együttes fázistolása túllépte a $2\theta$-detektor $\pm90^\circ$-os vonzási tartományát. A kiinduló becslő az $1000\ \text{min}^{-1}$-es pont mellett $500$ és $2000\ \text{min}^{-1}$-en is elvesztette a követést ($113{,}951^\circ$, illetve $95{,}279^\circ$ RMS). A teljes fluxustérképes feszültségmodell és a $2\pi$-periodikus, véges differenciás fázisdetektor $800$ és $1400\ \text{min}^{-1}$-en $1^\circ$ alatti hibával tartotta a helyes nyomatékirányt. A körülbelül $+1\ \text{N}\,\text{m}$-es nyomatéktöbblet a 9.6.2. alfejezetben ismertetett modellkülönbségből adódik.
- **Terhelt átváltás és dinamikus követés.** A rögzített $5\ \text{ms}$-os áttűnés terhelés alatt követésvesztést és hibás nyomatékképzést okozott. Az előszinkronizált koordinátor, amely a költség és az érzékenység alapján engedélyezi az átváltást, a terhelt rámpán és a $120^\circ/\text{s}$-os parkolási profilon is $1{,}5^\circ$ alatti RMS-szöghibát adott.

**A teljes vizsgálatsorozatok összevetése.** A 9-8. táblázat a hibajelenségek és a robusztussági próbák szerint rendezi az eredményeket. A kiinduló becslő $84$ terhelt próbája külön vizsgálatsorozat. A továbbfejlesztett becslő eredményei a ténylegesen lefuttatott profilokra és munkapontokra vonatkoznak.

**9-8. táblázat: A kiinduló és a továbbfejlesztett helyzetbecslő összesített MIL-eredményei eltérő vizsgálatsorozatokban.**

| Vizsgálati szempont | Kiinduló becslő (9.5. alfejezet) | Továbbfejlesztett becslő (9.6. alfejezet) |
|:---|:---|:---|
| Indulási polaritás | $18/45$ ($40{,}0\%$) nyílt hurkú HFI-ponton fordított pólus | Alapváltozat: $9/16$, javítási jelölt: $12/12$ és $10/10$ sikeres ($19{,}5\ldots 29{,}1\ \text{ms}$) |
| Nagy terhelésű HFI-követés | $19/27$ zárt hurkú összeomlás ($\pm 20\ \text{N}\,\text{m}$-en $10/10$, $4$ leállás) | $46/46$ megfelelő pont ($3/3$, $9/9$, $34/34$), csúcshiba $<2{,}21^\circ$ |
| Ellentétes nyomatékirány | $29/84$ ($34{,}5\%$) terhelt zárt hurkú pont ($19/36$ HFI, $10/24$ SMO) | $0$ eset a vizsgált terhelt sorozatokban (a $4\times$ ADC-eset kivételével) |
| Terhelt átváltás és helyreállás | $8/8$ sikertelen terhelt átváltás ($63{,}07^\circ\ldots 102{,}53^\circ$ RMS, $2$ leállás) | Stabil átadás ($1{,}27^\circ$ RMS), $15/15$ zavarelhárítási pont ($15{,}6\ldots 127{,}4\ \text{ms}$) |
| Paraméterérzékenység | Nincs külön vizsgálat ($R_s$-eltérés névlegesen is átbillenéshez vezetett) | $16/18$ futás $<2{,}5^\circ$ RMS, $0{,}90$-es fluxusskálázásnál HFI $0{,}355^\circ$ RMS |

## 9.7. Összegzés és próbapadi folytatás

A zárt hurkú MIL-próbákban a becslő és a hajtásmodell együtt futott: a feszültség- és áramjelek a szimulációból származtak, nem mért feszültség- és áramjelek megfigyelőalapú újrafeldolgozása történt, ezért minden ebben a fejezetben közölt adat szimulációs és nem próbapadi eredmény. A következtetések a vizsgált konfigurációkra és profilokra érvényesek.

1. **Zárt hurkú működés.** A kiinduló becslő forgó indítási, nagy terhelésű és átváltási hibáit a 7. fejezet modell- és ütemezési közelítései magyarázzák. A 8. fejezet fejlesztései a vizsgált próbákon kezelték ezeket a hibákat. A nagy terhelésű HFI, a motoros SMO, a terhelt átváltás és a zavarelhárítás működését a 9-7. és 9-8. táblázat foglalja össze. A továbbfejlesztett becslő terhelt sorozatai helyes átlagnyomaték-irányt adtak a durva ADC-kvantálású esetet kivéve.
2. **Érzékenység és nyomatékképzés.** A négyszer durvább ADC-kvantálás elnyomta az irányinformációt és követésvesztést okozott. A $0{,}90$-es fluxusskálázásnál a HFI stabilan követte a szöget. A nyílt hurkú áramreferencia miatt az átlagnyomaték abszolút eltérése így is $1{,}769\ \text{N}\,\text{m}$ volt. A nagy terhelésű SMO szöghibája $5{,}88^\circ\ldots6{,}04^\circ$-ra nőtt (9.6.4. alfejezet).
3. **A becslőelemek hatása.** Rögzített motormodellen az SMO korrekciója erősen csillapította a szöghiba hatodik harmonikusát. A teljes RMS-szöghiba legfeljebb $0{,}52^\circ$-kal javult, ami összhangban van a végleges ECU átlagfluxus-táblás SMO-jával. A HFI-prediktor eredménye munkapontfüggő. Terhelésen az RK4-, üresjáratban az Euler-változat volt pontosabb (9.6.5. alfejezet).
4. **További szimulációk.** A párosított kontrollok áramzaj nélkül futottak. A zaj hatását az állóhelyzeti, három munkapontos próba vizsgálta. A továbbfejlesztett becslőt még ellenőrizni kell a kiinduló sorozat mind a $84$ terhelt munkapontján. A további feladatok közé tartozik az átváltási küszöbök és más becslőelemek párosított vizsgálata, valamint a zajos próbák ismétlése eltérő zajsorozatokkal és egyidejű paramétereltérésekkel.

A 10. fejezet a kéttekercselésű hajtás próbapadi eredményeit mutatja be a végleges ECU-kóddal, amely Infineon AURIX TriCore TC36x mikrovezérlőn fut.

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz: „Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”. *IEEE Transactions on Industry Applications*, 44(4), 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
