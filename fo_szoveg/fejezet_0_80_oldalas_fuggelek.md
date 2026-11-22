# 2. Összefoglaló

A villamos szervokormány (EPS) mezőorientált szabályozásához ismerni kell a forgórész helyzetét. Szenzor nélküli becslését kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozat egy két háromfázisú tekercsrendszerű, belső állandómágneses szinkronmotor hibrid helyzetbecslőjének fejlesztését és vizsgálatát mutatja be.

A helyzetbecslő alapja a motor méréssel azonosított fluxustérképe. Kis fordulatszámon a nagyfrekvenciás feszültséginjektáláson (HFI) alapuló becslő a mért áramválaszt a teljes fluxustérképből származtatott differenciális induktivitásmátrixszal számított válasszal veti össze. Nagyobb fordulatszámon az áramfüggő átlagfluxus-térképet használó csúszómód-megfigyelő (SMO) becsüli a forgórész helyzetét. Közös koordinátor kezeli az állóhelyzeti indulást, a két becslő közötti átváltást és a követés helyreállítását.

A beágyazott algoritmus vizsgálata szimulációban és motorpróbapadon történt. A végleges vezérlőszoftver mind a 35 próbapadi állóhelyzeti indításnál helyesen azonosította a mágneses polaritást, és a két becslő közötti 56 mért átváltás is hibajelzés nélkül zajlott le. Az öt próbapadi kormányzási profil követési mintáin a villamos szöghiba effektív értéke (RMS) $4{,}02^\circ$ volt. Az első tekercsrendszer gyors motorvezérlő hívásának mért csúcsa a $39\ldots42\ \mu\text{s}$-os tartományba esett, $100\ \mu\text{s}$-os szabályozási periódus mellett.

Egy mért próbapadi profil szimulációs visszajátszásában hat becslőágváltás időpontja $20\ \text{ms}$-on belül egyezett a mért időponttal. A próbapadi szöghiba nagysága és terhelésfüggése eltért a szimulációban kapott eredménytől. Egy szimulációs kontrollvizsgálatban a mágneses modell eltérése jó helyzetkövetés mellett is növelte a nyomatékhibát. A próbapadi eredmények egyetlen motor vizsgálatán alapulnak, ezért más motorokon és üzemi körülmények között további ellenőrzés szükséges.

---

# 3. Abstract

Field-oriented control of an electric power steering (EPS) drive requires knowledge of rotor position. Sensorless estimation is limited by weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis presents the development and evaluation of a hybrid rotor-position observer for a dual three-phase interior permanent-magnet synchronous motor.

At low speeds, the high-frequency voltage injection (HFI) estimator compares the measured current response with a prediction based on the differential inductance matrix derived from the experimentally identified full motor flux map. At higher speeds, a sliding-mode observer (SMO) estimates the rotor position using a current-dependent mean flux map. A common coordinator manages standstill startup, transitions between the two estimators and tracking recovery.

The embedded algorithm was evaluated in simulation and on a motor test bench. The final control software correctly identified the magnetic polarity in all 35 standstill starts, and all 56 transitions between the estimators completed without error flags. The root-mean-square (RMS) electrical angle error was $4.02^\circ$ across the tracking samples of the five steering profiles. The measured peak execution time of the fast motor-control call for the first winding system fell within the $39$–$42\ \mu\text{s}$ interval, with a $100\ \mu\text{s}$ control period.

In a closed-loop simulation replay of a measured bench profile, the timing of six estimator transitions was reproduced within $20\ \text{ms}$. The magnitude and load dependence of the angle error differed between the simulation and the bench test. In a controlled simulation, a mismatch in the magnetic model increased the torque error even when position tracking remained accurate. The bench results are based on a single motor, so further verification is needed for other motors and operating conditions.

---

# 12. Függelék

## 12.1. Nyilatkozat generatív mesterséges intelligencia alkalmazásáról

☐ Nem használtam semmilyen generatív MI segédeszközt.

☒ Használtam generatív MI segédeszközt. Az MI-vel generált tartalmakat ellenőriztem, a generált kimenetek valóságtartalmáról meggyőződtem, az alábbi táblázatban megfelelően jelöltem minden használatot.

| Felhasználási módok | Generatív MI eszköz(ök) neve | Érintett részek (fejezet, oldalszám, hivatkozás) | Használat becsült aránya (felhasználási módonként) |
|---|---|---|---|
| Irodalomkutatás | Google Antigravity, GitHub Copilot | Szakirodalmi áttekintés és irodalomjegyzék | 10% |
| **Prompt lényegi része** | Források, DOI-k és bibliográfiai adatok ellenőrzése, hivatkozások egyeztetése. | | |
| Programkód generálása | Google Antigravity, GitHub Copilot, OpenAI Codex | Kiértékelő, szimulációfuttató, ábrageneráló és ellenőrző szkriptek (a beágyazott C-kód saját munka) | 15% |
| **Prompt lényegi része** | Adatfeldolgozó, ábrageneráló és ellenőrző szkriptek írása a szerző módszere szerint. | | |
| Új ötletek, megoldási javaslatok generálása | Google Antigravity, GitHub Copilot | Szimulációs és próbapadi értékelés, érvényességi korlátok | 5% |
| **Prompt lényegi része** | Elkészült fejezetek kritikai áttekintése, kiegészítő kontrollok és korlátok felvetése. | | |
| Vázlat létrehozása (szövegstruktúra, vázlatpontok) | Google Antigravity, GitHub Copilot | Főszöveg és függelék szerkezeti tagolása | 10% |
| **Prompt lényegi része** | A fejezetek és a függelék szerkezetének áttekintése, felesleges ismétlések azonosítása. | | |
| Szövegblokkok létrehozása | Google Antigravity, GitHub Copilot, OpenAI Codex | Nyelvi-stilisztikai finomítás a dolgozatban és a függelékben | 10% |
| **Prompt lényegi része** | A szerző által megírt szöveg tömörítése, nyelvi és terminológiai egységesítése. | | |
| Képek generálása illusztrációs célból | OpenAI képgeneráló | 1 sematikus mérési elrendezési illusztráció | 2% (1 ábra) |
| **Prompt lényegi része** | Sematikus mérési elrendezési illusztráció készítése a szerző leírása alapján. | | |
| Adatvizualizáció, grafikonok generálása adatpontok alapján | Google Antigravity, GitHub Copilot | Mérési és szimulációs grafikonok | 15% |
| **Prompt lényegi része** | Mérési és szimulációs adatsorok ábrázolása és formázása a szerző adatai alapján. | | |
| Prezentáció készítése | – | – | – |
| **Prompt lényegi része** | – | | |
| Egyéb (nevezze meg): Nyelvi és utólagos ellenőrzés | Google Antigravity, GitHub Copilot, OpenAI Codex | Teljes dolgozat és függelék | 15% |
| **Prompt lényegi része** | Helyesírási, képlet-, kereszthivatkozás- és számszerű konzisztencia-ellenőrzés a kész szövegen. | | |
| **Összesített százalékos érték (a feladat érdemi részére nézve)** | | | **10%** |
| **Összesített érték rövid, szöveges indoklása:** | A matematikai kidolgozás, az algoritmusfejlesztés, a beágyazott C-nyelvű megvalósítás, a MIL-integráció és a próbapadi mérések teljes egészében a szerző önálló munkái. A generatív MI-eszközök támogatása az adatfeldolgozó és ábrageneráló szkriptekre, a szerkezeti-nyelvi finomításra és az utólagos ellenőrzésekre korlátozódott, ami a feladat érdemi részének mintegy 10%-át teszi ki. | | |

Minden matematikai levezetésért, algoritmikus és műszaki döntésért, szimulációs modellért, beágyazott C-kódért, próbapadi mérésért, valamint a dolgozat állításainak hitelességéért a szerző teljes körű felelősséget vállal. A felhasznált eszközök a Google Antigravity, a GitHub Copilot, az OpenAI Codex és az OpenAI képgeneráló voltak, és a szerző minden kimenetet a forrásokkal és mérésekkel ellenőrzött.

## 12.2. Rövidítés- és jelölésjegyzék

A rövidítések első előfordulásukkor a főszövegben is ki vannak fejtve. A 12-1. táblázat a dolgozatban használt rövidítéseket, a 12-2. táblázat az egyes fejezetekben azonos jelentéssel használt fő jelöléseket foglalja össze.

**12-1. táblázat: A dolgozatban használt rövidítések.**

| Rövidítés | Jelentés |
|:---|:---|
| ADC | analóg–digitális átalakító |
| AUT | Automatizálási és Alkalmazott Informatikai Tanszék |
| AUTOSAR | gépjárműipari szabványos szoftverarchitektúra (automotive open system architecture) |
| CAN | járműipari buszrendszer (controller area network) |
| CANape | mérési és kalibrációs szoftver (Vector CANape) |
| CDD | komplex eszközmeghajtó (complex device driver) |
| CPU | központi feldolgozóegység (central processing unit) |
| CSMO | hagyományos csúszómód-megfigyelő (conventional sliding mode observer) |
| ECU | elektronikus vezérlőegység |
| EEMF | kiterjesztett indukált feszültség (extended electromotive force) |
| EKF | kiterjesztett Kálmán-szűrő (extended Kalman filter) |
| EPS | villamos szervokormány (electric power steering) |
| FIR | véges impulzusválaszú szűrő (finite impulse response) |
| FOC | mezőorientált szabályozás (field-oriented control) |
| FOSMO | teljesrendű csúszómód-megfigyelő (full-order sliding mode observer) |
| FW | mezőgyengítés (field weakening), indexben |
| GTM | általános időzítőmodul (generic timer module) |
| HF, LF | nagyfrekvenciás, illetve alapharmonikus (low-frequency) összetevő, indexben |
| HFI | nagyfrekvenciás feszültséginjektálás (high-frequency injection) |
| IMC | belső modellen alapuló szabályozás (Internal Model Control) |
| INFORM | indirekt fluxusdetektálás online reaktanciaméréssel (Indirect Flux Detection by On-line Reactance Measurement) |
| IPMSM | belső állandómágneses szinkronmotor |
| LPF | aluláteresztő szűrő (low-pass filter) |
| LS | legkisebb négyzetek módszere (least squares) |
| LSB | legkisebb helyiértékű bit (least significant bit) |
| LUT | keresőtábla (look-up table) |
| MAE | átlagos abszolút hiba (mean absolute error) |
| MDF4 | mérésiadat-formátum (measurement data format, 4. változat) |
| MI | mesterséges intelligencia |
| MIL | modellkörnyezetben végzett (Model-in-the-Loop) szimuláció |
| MOSFET | fém–oxid–félvezető térvezérlésű tranzisztor |
| MPU | memóriavédelmi egység (memory protection unit) |
| MRAS | modellreferenciás adaptív rendszer (model reference adaptive system) |
| MTPA, MTPV | maximális nyomaték/áram, illetve maximális nyomaték/feszültség munkapont |
| p90, p95 | 90., illetve 95. percentilis |
| PI | arányos–integráló szabályozó |
| PLL | fáziszárt hurok (phase-locked loop) |
| PMSM | állandómágneses szinkronmotor (permanent magnet synchronous motor) |
| PWM | impulzusszélesség-moduláció |
| RK4 | negyedrendű Runge–Kutta-módszer |
| RMS | négyzetes középérték |
| SMO | csúszómód-megfigyelő (sliding mode observer) |
| SPI | soros periféria-illesztő (serial peripheral interface) |
| STA-SMO | Super-Twisting algoritmusú csúszómód-megfigyelő |
| SVPWM | térvektor-moduláció (space vector PWM) |
| TLE5014 | mágneses szögérzékelő típusjele (Infineon TLE5014), a próbapadi referencia-szögadó |
| WCET | legrosszabb esetű végrehajtási idő (worst-case execution time) |
| XCP | univerzális mérési és kalibrációs protokoll (universal measurement and calibration protocol) |

**12-2. táblázat: A főszövegben használt fő jelölések.**

| Jelölés | Jelentés |
|:---|:---|
| $\mathbf i_{dq}$, $\mathbf u_{dq}$, $\boldsymbol\lambda_{dq}$ | az áram-, a feszültség- és a fluxusvektor a forgórészhez kötött $dq$ rendszerben |
| $\theta_m$, $\omega_m$ | mechanikai szög és szögsebesség |
| $\theta_e$, $\omega_e$ | tényleges villamos szög és szögsebesség, $\theta_e=p\theta_m$ és $\omega_e=p\omega_m$ |
| $\hat\theta_e$, $\hat\omega_e$ | a villamos szög és szögsebesség becslése |
| $\tilde\theta_e$, $\Delta\theta_{\mathrm{diag}}$ | szimulációs szöghiba (tényleges mínusz becsült), illetve ECU-diagnosztikai szöghiba (időben korrigált becslés mínusz szenzor) |
| $R_s$, $R_\Sigma$ | állórész-tekercsellenállás, illetve a csatlakozásokkal és félvezető-híddal vett eredő ellenállás (6.2. alfejezet) |
| $U_{\mathrm{DC}}$, $U_{\mathrm{inj}}$ | közbenső köri feszültség, illetve a HFI-vivő feszültségamplitúdója |
| $\mathbf P(\varphi)$, $\mathbf J$ | a $dq\to\alpha\beta$ forgatás mátrixa a $\varphi$ szögön, illetve a pozitív negyedfordulat-mátrix |
| $W$, $W_\pi$ | szög visszahajtása a $[0;2\pi)$, illetve a $[-\pi;\pi)$ tartományba |
| $\boldsymbol\lambda^\perp$, $\mathbf w_{dq}$ | a forgási fluxusvektor $\mathbf J\boldsymbol\lambda_{dq}$, illetve az állórészi feszültségegyenlet (5.48) szerinti sebességi vektora |
| $\Psi_{\mathrm{PM}}$ | permanensmágneses alapfluxus |
| $\mathbf L_{dq}$, $\mathbf L_{\alpha\beta}$ | differenciális induktivitásmátrix a forgó és az álló rendszerben |
| $\mathbf L_{dq,\mathrm{obs}}$, $\bar{\mathbf L}_{dq,\mathrm{obs}}$ | kalibrált megfigyelői mátrix, illetve annak átlagos, harmonikus korrekció előtti alakja |
| $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ | differenciális mátrixelemek. $L_d$ és $L_q$ az állandóparaméterű modell induktivitása, $L_\Sigma=(L_{dd}+L_{qq})/2$ az átlagos, $L_\Delta=(L_{dd}-L_{qq})/2$ a különbségi induktivitás |
| $\mathbf a_h$, $\mathbf b_h$ | a fluxus $h$-adrendű koszinuszos, illetve szinuszos együtthatóvektora |
| $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ | a fluxuskorrekció feszültségalakjának együtthatói (6. fejezet) |
| $T_s$ | az áramhurok mintavételi ideje ($100\ \mu\text{s}$) |
| $h$, $\eta_{\mathrm{pol}}$ | harmonikus rend, illetve a HFI pólusimpulzusának dimenziótlan energia-aszimmetriája |
| $\theta_0$, $\theta_c$ | a HFI válaszablakának, illetve az SMO időlépésének középszöge |
| $\delta$, $\delta_s$ | a HFI- és SMO-szögjelöltek középtől vett távolsága |
| $\dot{\mathbf i}_{\alpha\beta,\mathrm{obs}}$ | az SMO álló rendszerű, súlyozott áramderiváltja (8.28) |
| $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}$ | az árammegfigyelő álló rendszerű differenciális induktivitásmátrixa (8.28) |
| $e_0$, $e_{\mathrm H}$, $e_{\mathrm S}$ | nyers HFI-költséggradiens, a HFI-hurok skálázott hibajele és a radiánban megadott SMO-fáziskorrekció |
| $\mathbf e_i$ | az SMO áramhibavektora az álló rendszerben |
| $\xi_\omega$, $\omega_{\mathrm{int}}$ | a fáziszárt hurok sebességintegrátorának állapota, illetve az SMO belső szögléptetési sebessége |
| $K_P$, $K_I$, $K_A$ | a HFI harmadrendű fáziszárt hurkának arányos, integráló és gyorsulásbecslő erősítése |

## 12.3. A paraméterazonosítás és a helyzetbecslő megvalósításának kiegészítései

### 12.3.1. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton Gauss–Newton-iterációval hangolja a fluxusértéket. A pontonkénti hiba a pont áramreferenciája és a szög szerint átlagolt mért $d$-$q$ áram különbségvektorának normája. A szoftver a pontot kiváló minősítéssel zárja, ha a hiba mindkét tengelyen legfeljebb $0{,}25\ \text{A}$, és konvergált minősítéssel, ha a hibacsökkenés öt egymást követő iterációban $1{,}0\ \text{A}$ alatt marad. Ez leállási, nem pontossági feltétel. A rosszabbodó lépést a szoftver elveti, és csökkentett lépésközzel újrapróbálja.

A két értékelhető próbapadi futás $1000\ \text{min}^{-1}$, illetve $1500\ \text{min}^{-1}$ névleges fordulatszámon egyaránt $220$ rácspontot járt be mintegy nyolc perc alatt. A felharmonikus fázis nem futott (12-3. táblázat).

**12-3. táblázat: A paraméterazonosító rácspontonkénti konvergenciája két próbapadi futásban ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$). A hiba a $d$-$q$ áramkülönbség-vektor normája, a p90 a 90. percentilis.**

| Mutató | 1000 min⁻¹ | 1500 min⁻¹ | Együtt |
| --- | --- | --- | --- |
| Rácspontok száma | 220 | 220 | 440 |
| Futásidő [s] | 480,6 | 468,5 | 949,1 |
| Hőmérséklet, kezdet → vég [°C] | 39,1 → 50,3 | 41,6 → 50,7 | 39,1 … 50,7 |
| Iterációszám: medián / p90 / max. | 7 / 17 / 43 | 8 / 18 / 46 | 8 / 18 / 46 |
| Első érvényes hiba, medián [A] | 8,72 | 8,14 | 8,23 |
| Utolsó hiba: medián / p90 / max. [A] | 6,50 / 15,59 / 23,92 | 5,17 / 11,24 / 23,09 | 5,87 / 14,21 / 23,92 |
| Pontonkénti legkisebb hiba, medián [A] | 4,39 | 2,32 | 3,12 |
| Utolsó hiba kisebb az elsőnél [pont] | 123 | 142 | 265 |
| Utolsó hiba $<5\ \text{A}$ [pont] | 75 | 103 | 178 |
| Utolsó hiba $<1\ \text{A}$ [pont] | 8 | 7 | 15 |
| Lezárás konvergált / kiváló minősítéssel [pont] | 214 / 6 | 214 / 6 | 428 / 12 |
| Fordulatszám-eltérés jelzőbit [pont] | 5 | 10 | 15 |

![Az áramhiba változása a két teljes fluxusillesztési futás munkapontsorrendjében](<../abrak/figures/chapter6/fig_6_autotune_error_change_by_point.png>)

*12-1. ábra: Az áramhiba változása az átlagfluxus-illesztés első és utolsó érvényes iterációja között. A rögzített adatállományból csak a bejárási sorrend állapítható meg megbízhatóan. A negatív érték javulást jelent. A színskála nulla körül lineáris, azon kívül logaritmikus.*

A két futás statisztikája hasonló, a pontok mindegyike konvergált vagy kiváló minősítéssel zárult, romló vagy iterációkorlátos lezárás nem fordult elő. Az utolsó érvényes hiba a $440$ pont $60\%$-ában kisebb az elsőnél, a medián $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent. A fordulatszám-eltérés jelzőbit $15$ pontban ($3{,}4\%$) átmenetileg beállt, a futás ezután is végigért a rácson. A pontokon belül a hibasor nem monoton, az eredményjelző szerint javuló és csökkentett lépésközzel megismételt lépések váltakoznak, ezért a pontonkénti legkisebb hiba mediánja ($3{,}12\ \text{A}$) kisebb az utolsó értékénél. A pontok $97\%$-a a leállási feltétellel, nem a $0{,}25\ \text{A}$-es elfogadási küszöbbel zárult.

Az állórész-ellenállás rögzített értéke a futások első és utolsó tizedének mediánja szerint $6{,}84\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($40{,}2\to50{,}4\,{}^\circ\text{C}$), illetve $6{,}89\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($42{,}7\to51{,}0\,{}^\circ\text{C}$) nőtt. Ez egyezik a 6. fejezet $R_s$ modelljével ($6{,}43\ \text{m}\Omega$ $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$), amely ezeken a hőmérsékleteken $6{,}84$, $7{,}07$, $6{,}89$, illetve $7{,}08\ \text{m}\Omega$ értéket ad. Az egyezés a rögzített érték modellalapú eredetére utal, nem független ellenállásmérés.

### 12.3.2. A keresőtáblák numerikus ellenőrzése, a kalibráció és a végrehajtási sorrend

Az alfejezet a 8. fejezetben bevezetett teljes fluxustérképes helyzetbecslő keresőtábláinak numerikus ellenőrzését, a beágyazott kalibrációs állandókat (12-4. táblázat), a $100\ \mu\text{s}$-os megszakítási ciklus végrehajtási sorrendjét (12-5. táblázat) és a kiinduló eljárás korlátaira adott tizenkét tervezési választ (12-6. táblázat) foglalja össze.

**A kalibrált differenciális induktivitástábla numerikus ellenőrzése.** A tárolt átlagos és hatodik rendű differenciális induktivitástáblák bilineáris interpolációját a teljes táblatartomány rácspontjain és cellafelező koordinátáin, $35\times 53$ árampáron és $5^\circ$-os lépéssel $72$ villamos szögön, összesen $133\,560$ mátrixon ellenőrizték. A legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$, a szimmetrikus rész legkisebb sajátértéke pedig $\lambda_{\min}=8{,}46\ \mu\text{H}>0$ volt, nempozitív érték nem fordult elő. Ez az adott táblaváltozat véges mintájú numerikus ellenőrzése, nem folytonos tartománybeli analitikus bizonyítás.

**12-4. táblázat: A továbbfejlesztett helyzetbecslő fő kalibrációs paraméterei.**

| Modul | Paraméter | Jelölés | Érték | Fizikai szerep és méretezési alap |
|:---|:---|:---:|:---:|:---|
| **Koordinátor** | Feszültség-időablak súlya | $w_u$ | $0{,}568$ | Az újabb PWM-feszültség súlya az $51{,}8\ \mu\text{s}$-os GTM–ADC mintavételhez |
| **Koordinátor** | Alsó / felső váltási küszöb | $\omega_{\mathrm{low}}$, $\omega_{\mathrm{high}}$ | $300$ / $400\ \text{min}^{-1}$ | SMO $\leftrightarrow$ HFI váltási hiszterézis ($125{,}66 / 167{,}55\ \text{rad/s}$) |
| **Koordinátor** | Átváltási előtöltés | $N_{\mathrm{warm}}$ | $8$ ciklus ($0{,}8\ \text{ms}$) | Visszaváltáskori HFI-pufferfeltöltés $\omega_{\mathrm{low}}$ alatt |
| **Koordinátor** | SMO-szögugrás határa | $\Delta\theta_{\max}$ | $30{,}0^\circ$ | Egyciklusos SMO szögugrás-korlát a HFI-újrazáráshoz vagy SMO-előtöltéshez |
| **HFI** | Vivőamplitúdó | $U_{\mathrm{inj}}$ | $5{,}0\ \text{V}$ | A $-2{,}5\ \text{kHz}$-es forgó vivő amplitúdója (első 2 ciklusban $2{,}5\ \text{V}$) |
| **HFI** | Jelölttávolság | $\delta$ | $5{,}0^\circ$ | A két keresőtáblás szögjelölt ($\theta_0\pm\delta$) félátfogása ($0{,}0873\ \text{rad}$) |
| **HFI** | Érzékenységi kapu és normálás | $S_{\min}$, $S_{\mathrm{lim}}$, $S_{\mathrm{ref}}$ | $0{,}12$, $0{,}70$, $0{,}45\ \text{rad}^{-1}$ | Minimális irány-érzékenységi kapu ($\mathcal C$) és hibajel-normálási határok |
| **HFI** | Arányos / integrális / gyorsulási erősítés | $K_P$, $K_I$, $K_A$ | $220\ \text{rad}^2/\text{s}$, $15\,000\ \text{rad}^2/\text{s}^2$, $10\,000\ \text{rad}^2/\text{s}^3$ | Ütemezett harmadrendű PLL-erősítések (befogáskor $400$, $35\,000$, $10\,000$) |
| **HFI** | Befogási / újrakeresési hibaküszöb | $e_{\mathrm{lock}}$, $e_{\mathrm{unlock}}$ | $0{,}015$ / $0{,}105\ \text{rad}^{-1}$ | Behúzás $\leftrightarrow$ követés normált hibaküszöbei |
| **HFI** | Modellköltség küszöbe | $J_{\mathrm{lock}}$ | $0{,}028$ | Belépési modellköltség-küszöb (kilépési határ: $4 J_{\mathrm{lock}}=0{,}112$) |
| **HFI** | Pólusfordítás küszöbe | $\eta_{\mathrm{pol,flip}}$ | $0{,}004$ | A 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ pólusteszt fordítási küszöbe |
| **SMO** | Áramderivált-csillapítás | $\gamma_{\mathrm{SMO}}$ | $0{,}25$ | Forgórendszerbeli áramderivált súlyozása a (8.27)–(8.28) feszültségmodellben |
| **SMO** | Áramhiba-határréteg | $\varepsilon$ | $8{,}3\ \text{A}$ | Az implicit Super-Twisting simított határréteg-szélessége |
| **SMO** | Super-Twisting erősítések | $K_1$, $K_2$ | $4{,}4\ \text{V}/\sqrt{\text{A}}$, $41\,441\ \text{V/s}$ | Super-Twisting gyökös és integrális erősítések |
| **SMO** | Detektorlépés | $\delta_s$ | $0{,}33^\circ$ | Véges differenciás keresőtáblás feszültségérzékenység lépésköze ($\|\mathbf s\|>0{,}1\ \text{V/rad}$) |
| **SMO** | Arányos és integrális PLL-erősítés | $K_{P,\mathrm{S}}$, $K_{I,\mathrm{S}}$ | $209\ \text{s}^{-1}$, $55\,674\ \text{s}^{-2}$ | Nagy sebességű PI-PLL erősítések ($\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$, mechanikai fordulatszámban $6000\ \text{min}^{-1}$) |
| **Koordinátor** | Helyreállítási áramhatár | $I_{\mathrm{rec,max}}$, $i_{d,\mathrm{rec,min}}$ | $280$ / $-205\ \text{A}$ | A véglegesített mérés áramvédelmi küszöbei (korábbi: $250 / -185\ \text{A}$, illetve $265 / -195\ \text{A}$) |

**12-5. táblázat: A $100\ \mu\text{s}$-os gyors megszakítási ciklus végrehajtási sorrendje.**

| # | Eljárás | Tekercs | Művelet és adatkapcsolat |
|:---:|:---|:---:|:---|
| **1.** | Mérési adatok beolvasása | Közös | Ciklusfrissítési jelző törlése, fázisáramok és 1 referencia-szögminta beolvasása ($>500\ \text{min}^{-1}$ felett a második szinkron soros szögolvasás elmarad) |
| **2.** | Cikluskezdeti pillanatkép | Első | Belépéskor alaphelyzetbe állítás $(0\ \text{rad}, 0\ \text{rad/s})$-ra, majd a szög, a sebesség és a nyomatékengedély rögzítése mindkét tekercsrendszer számára |
| **3.** | Szögadatok előállítása | Első | Az előző ciklus végén előállított $\theta_{H1}$ és a hozzá tartozó $\sin/\cos$ értékek átvétele a mezőorientált szabályozáshoz |
| **4.** | Megfigyelőfrissítés | Első | Áramtár léptetése, az aktív becslő számítása és az inaktív ág előtöltése, majd az állapotgép és a $\Delta\theta_{\mathrm{diag}}$ frissítése |
| **5.** | Áramszűrés és áramszabályozás | Első | Kétpontos FIR vivőkioltás ($\mathbf i_{\mathrm{clean}}$), $dq$ PI-szabályozás és előrecsatolás. A pólusmegerősítés lezárásáig $\mathbf i_{\mathrm{ref}}=\mathbf 0,\ \omega_{\mathrm{ctrl}}=0$ |
| **6.** | Közvetlen $\alpha\beta$ injektálás és moduláció | Első | Inverz Park-transzformáció után a vivő és a $\pm\hat d$ pólusimpulzus közvetlen hozzáadása az $\alpha\beta$ feszültséghez, mentés az $\mathbf u_0$ tárba, majd SVPWM holtidő-kompenzációval |
| **7.** | Követő tekercsrendszer szabályozása | Második | A közös pillanatképből képzett $\theta_{H2}$, saját áramtár és szinkronizált, elforgatott $\alpha\beta$ vivőlépés használata, külön megfigyelőhívás nélkül |

**12-6. táblázat: Tervezési válaszok a kiinduló helyzetbecslő korlátaira.**

| # | Ág | A kiinduló eljárás korlátja | A továbbfejlesztett teljes fluxustérképes architektúra megoldása | Egyenlet / Alfejezet |
|:---:|:---:|:---|:---|:---:|
| **1.** | HFI | $k_H=1-L_{dd}/L_{qq}$ eltűnik vagy előjelet vált nagy terhelésen | Teljes $2\times 2$-es $\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq})$ mátrixos 3-intervallumos áramválasz-predikció két szögjelöltre ($\theta_0\pm 5^\circ$) és skálafüggetlen LS-illesztés | (8.18)–(8.21), 8.3.2–8.3.3. |
| **2.** | HFI | Téves zárás izotróp tartományban ($\rho_L\to 0$) | Explicit irány-érzékenységi mérték ($S$), kapuzás ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$) és szűrt érzékenységi hiszterézis | (8.21)–(8.23), 8.3.3. |
| **3.** | HFI | Maradó szöghiba kereszttelítődés és horony-felharmonikusok miatt | Súlyozott kereszttag-korrekcióval és nagyfrekvenciás elforgatással kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ + közös középponti áramú és középszögű 6. felharmonikus közvetlenül a prediktorban | (8.4)–(8.8), 8.1.2–8.1.3. |
| **4.** | HFI | $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése, $52\ \text{ms}$-os zavarérzékeny impulzusteszt | Kezdeti $\pm 45^\circ$-os $q$-tengelyi nyeregpont-kiléptetés, behúzás végi integrátor-nullázás, szinkronizált 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ impulzus, nyomatékzár és fésűszűrt energia-aszimmetria ($\eta_{\mathrm{pol}}$) | (8.15), (8.24)–(8.26), 8.3.1, 8.3.4–8.3.5. |
| **5.** | SMO | A differenciális $L_{dd},L_{qq}$ értékek behelyettesítése konstans induktivitású EEMF-egyenletbe | Középponti, teljes fluxustérképes nem-ohmos feszültségmodell $\mathbf v(\theta_c)$ ($0{,}25$-ös forgórendszerbeli $\dot{\mathbf i}_{dq}$ csillapítással) és az $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}=\mathbf P\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T$ álló rendszerű induktivitásmátrix | (8.27)–(8.28), 8.4.1. |
| **6.** | SMO | Az $\mathbf e$ és az aktív fluxus iránya eltér, külön $\vartheta_{\mathrm{flux}}$ táblakorrekció | A megfigyelt $\mathbf v_{\mathrm{obs}}$ közvetlen összevetése a $\mathbf v(\theta_c\pm 0{,}33^\circ)$ véges differenciás keresőtáblás fázisdetektorral | (8.34), 8.4.3. |
| **7.** | SMO | Állandó $R_s^r=3{,}75\ \text{m}\Omega$ miatti hőmérsékletfüggő feszültséghiba | A 6.2. alfejezetben azonosított eredő ellenálláshoz igazított $R_s=8{,}0\ \text{m}\Omega$ modell-ellenállás használata mindkét megfigyelőben (továbbfejlesztés: 10.8. alfejezet) | (8.18), (8.31), 8.3–8.4. |
| **8.** | SMO | SVPWM előtti feszültségparancs bemenet és mintavételi fázishiba | Közvetlen $\alpha\beta$ feszültséginjektálás és tárolás (MIL-ben SVPWM utáni kitöltésvisszaszámítás) és $w_u=0{,}568$ időbeli feszültség-súlyozás | (8.11)–(8.12), 8.2.3. |
| **9.** | SMO | Az $1/k_s=1000\ \text{A}$ simítási sáv és az explicit Euler-integrátor fázis-/amplitúdóhibája | LPF nélküli implicit trapéz-megfigyelő (0. lépés + $1\times$ Newton), normatartó Cayley-forgatású $\mathbf z_r$ integrátorral | (8.29)–(8.33), 8.4.2. |
| **10.** | Váltás | Minőségkapu nélküli, pusztán időzítőre épülő $5\ \text{ms}$-os áttűnés | 8-állapotú koordinátor, vivőmentes Cayley-előforgatású SMO-előtöltés, HFI→SMO átadási vivőkioltás, 8 ciklusos szűrő-inicializált előtöltés és $>30^\circ$ ugrásvédelem | (8.31), (8.36)–(8.38), 8.5.1–8.5.2. |
| **11.** | Váltás | Kevert szögből képzett sebességlökés és PI-szabályozó tranziens | Korlátozott PI-sebesség, kétpontos FIR vivőkioltás, dinamikus irányváltási PLL-erősítés és szabályozói koordinátakeret-váltás | (8.10), (8.24), (8.35), 8.2.2, 8.3.4. |
| **12.** | Ütem | A két tekercsrendszer és a kétszeres SMO-hívás időzítési kétértelműsége | Cikluskonzisztens cikluskezdeti pillanatkép. Az első tekercsrendszerben számított, a második által követett szög és ágválasztás | (8.9), 12-5. táblázat, 8.2.1. |

### 12.3.3. A szenzor nélküli algoritmus pszeudokódja és a HFI-hurok részletes egyenletei

A pszeudokód a koordinátor átmeneteit és a két becslőág ciklusonkénti műveleteit foglalja össze. A megszakítás hívási sorrendjét a 12-5. táblázat, a küszöböket és erősítéseket a 12-4. táblázat adja.

```
KOORDINATOR_LEPES()
  i_0..i_4 tár léptetése
  HFI-ágú állapot: HFI_LEPES(), SMO_ELOTOLTES()
  SMO-ágú állapot: SMO_LEPES(), HFI_ELOTOLTES()
  átmenet:
    Kikapcsolt → Inicializálás → HFI-befogás
    HFI-befogás:
      ha pólus kész és konvergált → HFI-követés
    HFI-követés, Átváltási előtöltés, Újrazárás:
      nem megerősített polaritás vagy nem konvergált → Újrazárás
      |ω| ≥ ω_high (400 min⁻¹)
        és konvergált HFI → SMO-befogás / SMO-követés
    SMO-ágú állapot: |ω| < ω_low (300 min⁻¹)
      → Átváltási előtöltés (8 ciklus) → HFI-követés
    SMO-ugrás |Δθ| > 30°:
      elvetés, θ_pred visszaállítása:
      ha |ω| ≤ 1200 min⁻¹ → Újrazárás (7 ciklus HFI-előtöltés)
      ha |ω| > 1200 min⁻¹ → SMO_ELOTOLTES(), SMO-befogás

HFI_LEPES()
  // A_eff = 2,5 V, majd 5,0 V
  u_vivő = A_eff · s[k mod 4]
  ha a polaritás nem megerősített és a PLL behúzott:
    u_d = +1,75 V (k_pol = 0..3, 12..15)
    u_d = −1,75 V (k_pol = 4..11)           // 16 ciklus
  m = (i_0 − 3·i_1 + 3·i_2 − i_3) / 4
  θ_0 = W(θ_pred − 1,5·ω·T_s), θ± = θ_0 ± 5°
  p± = előrejelzés: átlagos LUT(i_dq,±) + közös H6(i_dq,0, 6θ_0)
  s±, J± = legkisebb négyzetes illesztés (m, p±)
  ha S ≤ S_min = 0,12 rad⁻¹: e = 0
  ha kezdeti behúzás és 0,5·(J− + J+) > 3,5·J_lock:
    θ ← W(θ ± 45°), v = 0, a = 0            // q-tengelyi kiléptetés
  (θ, ω) = harmadrendű PLL (w_dyn irányváltási erősítéssel, 20 ciklus kapu)

SMO_LEPES()
  θ_c = W(θ + 0,5·ω·T_s), i_dq és 0,25-tel csillapított di_dq/dt
  χ = ω · T_s / 2
  z_r = (I − χJ)⁻¹ (I + χJ) z               // Cayley
  átadási cikluson: i_bar = 0,5·(i_0 + i_2), u_bar = 0,5·(u_1,2 + u_3,4)
  Δu = u_bar − (L/T_s)(i_bar − i_hat) − 0,5·R_s(i_bar + i_hat) − z_r
  (L/T_s + 0,5·R_s·I + K_2·T_s/ε·I) e_i^(0) = Δu            // kezdőlépés
  [L/T_s + 0,5·R_s·I + diag(f')] (e_i − e_i^(0)) = maradék  // 1× Newton
  z, v_obs frissítése, (θ, ω) = fázisdetektor (θ_c ± 0,33°) + PI-PLL
```

A pszeudokód nem tartalmazza a hibakezelést, azt a 8.5.2. alfejezet írja le.

**A HFI hibajel normálása és a minőségi mutatók.** A 8.3.3. alfejezet ($S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$) $e_{\mathrm H}$ hibajelét az $\alpha_q=0{,}05$ (mintegy $2\ \text{ms}$ időállandójú) elsőrendű szűrők egészítik ki az irányérzékenységre ($S_f$), a négyzetes hibára ($\overline{e_{\mathrm H}^2}$) és az illesztési költségátlagra ($\bar J$). A csúcskövető $S_*$ gyorsan követi a növekedést és lassan engedi vissza az érzékenységet, míg az amplitúdótényező $b=\operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,U_{\mathrm{inj}})$ ($U_{\mathrm{inj}}=5\ \text{V}$-nál $0{,}5$). A befogási küszöbnél a célhardver az $m_{\mathrm H}$ mutatót még $(qb)^2$-tel súlyozza, így a hibamutatóra vonatkozó befogási feltétel $m_{\mathrm H}(qb)^2<e_{\mathrm{lock}}^2$.

$$
\begin{aligned}
S_* &= \max\!\bigl(S,\; S_f+\alpha_q(S-S_f)\bigr),
\qquad
q = \min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S_*,S_{\mathrm{lim}})}\right),\\
e_p &= e_{\mathrm H}\min\!\left(1,\frac{S_{\mathrm{ref}}}{S_*}\right),
\qquad
m_{\mathrm H} = \overline{e_{\mathrm H}^2}\,q^2.
\end{aligned}
\tag{12.1}
$$

Az $S_{\mathrm{ref}}<S<S_{\mathrm{lim}}$ sávban $q\approx S_{\mathrm{ref}}/S$, így a befogásnál összehasonlított $qb\sqrt{m_{\mathrm H}}\approx b S_{\mathrm{ref}}^2|\tilde\theta_e|$ mutató kompenzálja a hibajel meredekségének érzékenységfüggését.

**Erősítésütemezés, telítésgátlás és publikált sebesség.** A (8.24) harmadrendű fáziszárt hurok alapértékeit (12-4. táblázat) a $g$ érzékenységi szorzó skálázza, a befogó és követő értékek közötti $10\ \text{ms}$-os átmenetet pedig megerősített polaritás mellett, gyors irányváltáskor átmeneti erősítés- és gyorsuláskorlát-emelés ($w_{\mathrm{dyn}}$) egészíti ki. A $\xi_\omega$ sebességintegrátor korlátja $\pm\omega_{\mathrm{H,max}}=\pm 3\omega_{\mathrm{high}}=\pm 502{,}65\ \text{rad/s}$, az $a$ gyorsulásállapot alapkorlátja $a_{\max}=2000\ \text{rad/s}^2$. Mindkét integrátort közös feltételes telítésgátlás védi: a kimeneti sebesség telítésekor csak akkor frissülnek, ha a hibajel visszafelé hajtja a korlátról. A koordinátorhoz továbbított $\hat\omega_e^+$ sebességjel a teljes $K_P e_{\mathrm H}$ tag helyett csak egy kis csillapítású arányos tagot ($K_\omega e_p b$) ad a $\xi_\omega^+$ állapothoz.

$$
g = \operatorname{sat}_{[1;\,4]}\!\left[\left(\frac{S_{\mathrm{lim}}}{S_*}\right)^{\!2}\right],
\qquad
\hat\omega_e^+ = \operatorname{sat}_{\omega_{\mathrm{H,max}}}\!\bigl(\xi_\omega^+ + K_\omega e_p b\bigr).
\tag{12.2}
$$

## 12.4. Kiegészítő szimulációs (MIL) eredmények

### 12.4.1. Mérési adatutak és a kiinduló becslő kiegészítő vizsgálatai

A 12-2. ábra a kis- és nagyfrekvenciás mérési adatutak eredetét szemlélteti a szimulációs motorváltozatok felépítéséhez. A kiinduló helyzetbecslő előzetes szimulációs próbáit a 12-7. táblázat, az átváltási rámpák teljes profilra számított hibáját a 12-3. ábra, a nyolc üzemi profil részletes idősorait pedig a 12-4. ábra foglalja össze.

![A kis- és nagyfrekvenciás mérési adatok eredete](<../abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

*12-2. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter adatútja.*

**12-7. táblázat: A kiinduló helyzetbecslő előzetes MIL-próbáinak eredményei (9.5. alfejezet).** A HFI- és SMO-munkapontok értékelési ablaka $0{,}4\ldots0{,}5\ \text{s}$, az átváltási rámpáé $0\ldots2{,}2\ \text{s}$. A gondolatjel a nem közölt értékeket jelöli.

| Eset és hurok | Szöghiba RMS [°] | Tengelyhiba RMS [°] | Sebességhiba RMS [min⁻¹] | Nyomatékkövetési hiba RMS [N m] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|---|---:|---:|---:|---:|---:|---:|
| HFI, állóhelyzet, nyílt | 3,336 | — | 6,420 | 0,014 | — | — |
| HFI, 100 min⁻¹, +5 N m, nyílt | 179,205 | 0,995 | 6,339 | 0,532 | 100,929 | 5,532 |
| HFI, 100 min⁻¹, +5 N m, zárt | 152,941 | 27,079 | — | — | 99,234 | −4,643 |
| SMO, 1000 min⁻¹, +5 N m, nyílt | 0,383 | — | 1,510 | 0,505 | 1000,884 | 5,505 |
| SMO, 1000 min⁻¹, +5 N m, zárt | 0,472 | — | — | — | 1000,881 | 5,485 |
| Terheletlen átváltási rámpa, nyílt | 10,791 | — | 13,553 | 1,129 | — | — |
| Terheletlen átváltási rámpa, zárt | 10,838 | — | 13,731 | 1,047 | — | — |

![A HFI–SMO rámpapróbák villamos szöghibája forgásirány, terhelés és rámpameredekség szerint](<../abrak/figures/chapter9/fig_9_hybrid_ramp_matrix.png>)

*12-3. ábra: Az átváltási rámpák teljes profilra számított villamos RMS-szöghibája a rámpameredekség és a visszacsatolás módja szerint. A szürke cella numerikus leállást jelöl.*

![A nyolc üzemi profil fordulatszám-, nyomaték- és szöghibagörbéi nyílt és zárt hurokban](<../abrak/figures/chapter9/fig_9_operating_profile_timeseries.png>){width=100%}

*12-4. ábra: A kiinduló becslő nyolc üzemi profiljának tényleges fordulatszáma, össznyomatéka és villamos szöghibája. Egy sor három paneljén az időskála közös, a függőleges skálák próbánként eltérnek. A szöghiba a $[-180^\circ;180^\circ)$ tartományban látható. A görbék a kiinduló becslő szimulációs eredményeiből származnak. A terhelt átváltás zárt hurkú futása $7{,}13\ \text{s}$-nál leállt, erről nincs mentett idődiagram.*

### 12.4.2. Állóhelyzeti indulás kezdőszög-vizsgálata és a kilencpontos dinamikus HFI-profil

Az alapváltozat $16$ kezdeti villamos szögön vizsgálta az indulást: $0^\circ\ldots330^\circ$ között $30^\circ$-onként, továbbá $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szögnél. A becslő kezdőszöge minden futásban $0^\circ$ volt, a szimulátor pedig $0{,}1^\circ$ tűréssel ellenőrizte a beállított rotorpozíciót. A motor felharmonikus fluxustagokat, a becslő átlagos fluxustáblákat használt, hozzáadott áramzaj nélkül. A terheletlen indulás az alapváltozattal $9/16$ szögön sikerült (9-10. ábra).

A rövid javított profil a hét sikertelen szögön, négy kontrollszögön ($0^\circ$, $45^\circ$, $270^\circ$, $300^\circ$) és egy kiegészítő szögön ($135^\circ$) futott, és mind a $12$ indulás sikerült. A teljes, $1{,}6\ \text{s}$-os javított profil a hét sikertelen szöget és a $0^\circ$, $45^\circ$, $270^\circ$ kontrollt vizsgálta: mind a tíz esetben sikerült az indulás és pozitív volt a fizikai átlagnyomaték a terhelt lépcsőn. A $20\ \text{N}\,\text{m}$-es kéréshez képest négy szögön ($45^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) és a $60^\circ$-os alapfutásban $21{,}52\ldots 21{,}92\ \text{N}\,\text{m}$-es átlagnyomaték adódott $<0{,}7^\circ$-os szöghiba mellett, ami a nemlineáris, szögfüggő fluxustérkép és a referenciagenerátor eltéréséből ered (12-5. ábra).

![A pólusmegerősítés ideje, a szöghiba és az átlagnyomaték a kezdeti rotorszög függvényében](<../abrak/figures/chapter9/fig_9_initial_angle_diagnostics.png>)

*12-5. ábra: Az alapfutások és a javított teljes profil HFI-indulási mutatói az első tekercsrendszeren.*

**Az ellentétes pólusú költségellenőrzés nélküli ablációs vizsgálat.** A 9.6.2. alfejezet MIL-jelöltjének $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ költségellenőrzését külön ablációs sorozat vizsgálta (12-6. ábra és 12-8. táblázat). Költségellenőrzés nélkül hét kezdőszögön a becslés a fordított pólus közelében maradt ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba), és a szűrt költség ($0{,}0059\ldots 0{,}53$) nem csökkent a $0{,}005$-ös zárolási küszöb alá. Három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) a hiba a motor átlagos fluxustábláival ($161{,}0^\circ\ldots 175{,}8^\circ$ legnagyobb hibával) és $0{,}1\ \text{A}$ áramzajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennmaradt, a becslőt a valós szögről indítva viszont a $90^\circ$-os és $180^\circ$-os eset hibátlanul beállt ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít, így mind a hét sikertelen kezdőszögön teljesül a szögkövetési és pólusmegerősítési feltétel.

![Állóhelyzeti indulás jelei](<../abrak/figures/chapter9/fig_9_21b_startup_failure_signals.png>){width=95%}

*12-6. ábra: Az állóhelyzeti HFI-indulás első $60\ \text{ms}$-a pólus-helyreállítás és hozzáadott áramzaj nélkül. A $270^\circ$-os indulás sikeres. $90^\circ$-nál a fordított pólus fennmarad, $105^\circ$-nál ismétlődő újrairányítás következik be. A zárolási küszöb $0{,}005$.*

**12-8. táblázat: A hét kritikus kezdőszög és a $270^\circ$-os kontroll az alapváltozatban és a továbbfejlesztett indulási pólus-helyreállítással (névleges táblák, hozzáadott áramzaj nélkül). Az újrairányítás előtti és utáni szög a $3\ \text{ms}$-nál rögzített HFI-becslés. A javított változat szöghibája a $0{,}6\ \text{s}$-os indulási profil, az átlagnyomaték a teljes $1{,}6\ \text{s}$-os profil $20\ \text{N}\,\text{m}$-es szakaszának értéke.**

| Kezdőszög [°] | Alapváltozat: újrairányítás előtte → utána [°] | Alapváltozat: átlagnyomaték [N m] | Javított változat: újrairányítás előtte → utána [°] | Javított változat: legnagyobb szöghiba [°] | Javított változat: átlagnyomaték [N m] |
|---|---|---|---|---|---|
| 90 | 340,5 → 270,0 | 0,00 | 340,5 → 90,0 | 3,19 | 21,52 |
| 105 | 329,8 → 285,0 | 0,00 | 329,8 → 105,0 | 3,35 | 21,46 |
| 120 | 329,7 → 300,0 | 0,00 | 329,7 → 120,0 | 1,06 | 20,61 |
| 150 | 342,7 → 330,0 | 0,00 | 342,7 → 150,0 | 1,00 | 20,01 |
| 180 | nincs újrairányítás | 0,00 | 359,7 → 179,7 | 1,81 | 20,13 |
| 210 | 11,5 → 30,0 | 0,00 | 11,5 → 210,0 | 0,93 | 21,02 |
| 240 | 23,7 → 60,0 | 0,00 | 23,7 → 240,0 | 2,30 | 21,68 |
| 270 (kontroll) | 344,7 → 270,0 | 21,52 | 344,7 → 270,0 | 3,06 | 21,52 |

A 9.6.2. alfejezetben vizsgált kilencpontos dinamikus irányváltási HFI-profil ($0$, $+400$ és $-400\ \text{min}^{-1}$-es fordulatszám-lépcsők $\pm 20\ \text{N}\,\text{m}$ terheléssel) teljes idősorait a 12-7. ábra mutatja az első tekercsrendszeren.

![A kilencpontos dinamikus HFI-profil teljes idősorai](<../abrak/figures/chapter9/fig_9_21_nine_point_hfi_time_series.png>){width=88%}

*12-7. ábra: A kilencpontos dinamikus HFI-profil fordulatszáma, nyomatéka és villamos szöghibája az első tekercsrendszeren.*

### 12.4.3. A paraméter-perturbációs vizsgálat részletes eredményei

A 9.6.4. alfejezet 18 futása (kilenc forgatókönyv, két profil) az aktuális szoftverállapoton készült, amely a 9.6.1. alfejezet holtidő-modelljét és a C-kódbeli holtidő-kompenzációt is tartalmazza. Ugyanez a sorozat a kompenzációt bevezető módosítás előtti állapoton is lefutott (12-9. táblázat).

Az aktuális kódállapoton a $4\times$ ADC-kvantálás kivételével minden esetben $2{,}5^\circ$ alatti a beállt hiba mindkét profilban, míg a korábbi állapoton a $0{,}9$-es fluxus- és induktivitásskálázás, valamint a $4\times$ ADC-kvantálás lépi át a határt. A névleges beállt hiba az aktuális kódállapoton nagyobb ($1{,}100^\circ$ és $1{,}270^\circ$ a korábbi $0{,}16^\circ$ és $0{,}21^\circ$ helyett), ami a (9.7) holtidő-modell és a MIL C-kód kitöltésvisszaszámításos kompenzációjának maradék eltérésével áll összhangban. Kikapcsolt holtidő-modellel és kompenzációval a HFI-profil névleges beállt hibája $0{,}149^\circ$, a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás pedig $114{,}4^\circ$ RMS lett. A HFI-profil rámpaideje $0{,}15\ \text{s}$, a hibrid profilé $0{,}25\ \text{s}$. Az átlagnyomaték-eltérés a munkapontonként átlagolt össznyomaték és a nyomatékkérés közötti abszolút különbség maximuma, a $30^\circ$-ot meghaladó szöghiba mintaaránya a teljes futásra vonatkozik.

**12-9. táblázat: A vizsgált MIL-szoftverváltozat 18 paraméter-perturbációs futásának részletes eredményei és a holtidő-kompenzáció előtti kódállapot beállt RMS-szöghibája. A két tekercsrendszer értékei azonosak.**

| Profil | Perturbáció | Beállt RMS [°] | Korábbi kód RMS [°] | Beállt max. [°] | Tranziens RMS [°] | Max. átlagnyomaték-eltérés [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **HFI (0 min⁻¹, 20 N m)** | Névleges eset | 1,100 | 0,16 | 1,574 | 1,488 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,814 | 0,28 | 1,253 | 1,371 | 0,345 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,066 | 0,22 | 1,508 | 1,561 | 0,356 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 1,149 | 39,66 | 1,934 | 1,693 | 1,693 | 2,94 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,302 | 0,33 | 1,862 | 1,592 | 2,343 | 3,58 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,819 | 0,26 | 1,301 | 1,363 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,067 | 0,25 | 1,532 | 1,551 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,018 | 0,39 | 2,040 | 1,454 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $4\times$ ADC-kvantálás | **46,500** | **39,99** | **111,435** | 81,792 | 20,000 | 0,00 | **45,5** |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Névleges eset | 1,270 | 0,21 | 1,566 | 1,481 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,979 | 0,24 | 1,302 | 1,269 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,260 | 0,22 | 1,506 | 1,497 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 2,437 | **73,90** | 3,623 | 2,454 | 0,666 | 1,39 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,447 | 1,10 | 1,903 | 1,514 | 1,430 | 1,71 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,987 | 0,27 | 1,319 | 1,228 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,331 | 0,27 | 1,828 | 1,510 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,215 | 0,41 | 2,627 | 1,474 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $4\times$ ADC-kvantálás | **91,468** | **74,06** | **179,998** | 71,815 | 18,712 | 1,22 | **53,5** |

## 12.5. Kiegészítő próbapadi eredmények és mérési feltételek

### 12.5.1. Mérési feltételek, reprodukciós alapelvek és referencia-korlátok

![A próbapad fényképe](<../abrak/figures/chapter10/fig_10_1b_test_bench_overview_photographs.png>)

*12-8. ábra: A próbapad nyitott védőburkolattal. Középen az EPS-motor és vezérlőegysége, kétoldalt a terhelőgépek és a nyomatékmérők.*

**Szimulációs reprodukciós feltételek.** A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozás és a diagnosztika egyaránt $100\ \mu\text{s}$-os periódussal futott, a kezdeti villamos szög $0^\circ$ volt, a hozzáadott fázisáram-zaj pedig nulla (a zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$). A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

**Próbapadi feldolgozási elvek és kódelérhetőség.** A nyomatékot Kistler 4503B sorozatú nyomatékmérő, a szögreferenciát az Infineon TLE5014SP16D mágneses szögadó szolgáltatta (10.1.2. alfejezet). A próbapadi statisztikák véges minták azonos súlyú, populációs mutatói. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás, az állapotkód ezt nem helyettesíti. A CPU állapotonkénti csoportosítása oksági tartást használ, legfeljebb $3\ \text{ms}$ korú állapotmintával. A fejlesztési alapfelvételek $2\ \text{ms}$-os lassú szögcsatornáján a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya $94{,}86\ldots 99{,}77\%$ volt, és a feldolgozás a hézagokat minták beszúrása nélkül, a tényleges időbélyegekre építve kezeli. A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek. Az ECU-szoftver fordítója a HighTec TriCore GCC 4.6.6.1, az áramvédelmi helyreállítási küszöbök fejlődését a 12-4. táblázat rögzíti.

**A próbapadi referenciajelek értelmezési korlátai.** A rendelkezésre álló felvételekben a szögreferencia és a feszültség–áram mintapárok fizikai mintavételi időpontja külön nem azonosítható. Az első gyors ellenőrző hibrid felvételen a $+4000$ és $-4000\ \text{min}^{-1}$ körüli átlagos SMO-szöghiba félösszege $-0{,}29^\circ$, félkülönbsége $-0{,}21^\circ$. Az utóbbi nagysága mintegy $2{,}2\ \mu\text{s}$ időeltolásnak felel meg (10.2. alfejezet). Ez a szöghiba előjel szerinti felbontása. A referencia és a becslő időzítési hozzájárulásának elkülönítéséhez szinkronizált szög-, áram- és PWM-adatok, valamint egymástól függetlenül változtatott fordulatszám és terhelés szükséges.

A nyomatékkövetés értékelése a korrigált terhelőgép-nyomaték állandósult ablakaira vonatkozik (12.5.3. alfejezet). A két tekercsrendszer között közel fele-fele arányú megosztás adódott ($\lvert I_{q1}-I_{q2}\rvert<0{,}3\ \text{A}$). A nyomatékmérő lánc független hitelesítéséhez a két tekercsrendszert külön és együttesen terhelő, közös időalapú vizsgálat szükséges.

### 12.5.2. A $100\ \mu\text{s}$-os ellenőrző és végleges méréssorozatok összesítése

Az alapfelvételeket két, $100\ \mu\text{s}$-os szög- és állapottelemetriával rögzített méréssorozat követte: az első ellenőrző sorozat már tartalmazta a Cayley-forgatást és az ági előtöltéseket, míg a végleges sorozat ECU-változata irányváltáskor módosítja a fáziszárt hurok erősítését. A statikus veremvizsgálat külön nyilvántartott objektumfájlokon alapult. Az állapotváltások száma a szomszédos gyors minták eltérő állapotértékeinek száma, míg az ágváltás a HFI és az SMO közötti teljes átmenet.

A forgó hajtásból induló előtöltéssel a tizenkét jelenetes ellenőrző hidegindítási felvételen mind a $12$ jelenet hibakód nélkül futott le: az állóhelyzeti indulás $13{,}91\ \text{ms}$, a 11 forgó indulás ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ alatt zárolt, és a zárolás előtti legnagyobb szöghiba $\le 6{,}5^\circ$ maradt. A $\pm 4000\ \text{min}^{-1}$-es terheletlen szakaszokon a végleges hibrid és nagy sebességű felvételek SMO-hibájának RMS-értéke $0{,}94\ldots 1{,}04^\circ$ között maradt, és az első ellenőrző sorozat nagy sebességű profilján észlelt két átmeneti hibajelzés a végleges sorozatban már nem jelent meg. A két gyors sorozat fő felvételeit és az öt kormányzási profil aktív ablakos eredményeit a 12-10. táblázat foglalja össze.

**12-10. táblázat: A $100\ \mu\text{s}$-os ellenőrző és végleges méréssorozatok fő felvételei és az öt próbapadi EPS-kormányzási profil szöghiba-statisztikája (zárójelben az első ellenőrző méréssorozat megfelelő értékei, ahol a véglegesített ECU-kód új mérést tartalmaz).**

| Felvétel / Vezetési ciklus | Időtartam [s] | Hibamentes arány [%] | HFI RMS [°] | SMO RMS [°] | Teljes RMS [°] | $100\ \mu\text{s}$ váltási lökés max. (HFI→SMO / SMO→HFI) [°] |
|---|---:|---:|---:|---:|---:|---:|
| Kezdőszög-sorozat — beállt üresj. / teljes $+10\ \text{N}\,\text{m}$-rel (35 / 48 indítás) | 250,2 (226,4) | 100 | 1,85 / 2,29 (2,04 / 2,61) | — | 1,85 / 2,29 (2,04 / 2,61) | — |
| Hibrid validációs felvétel (46 lépés, végleges / első) | 151,6 (152,0) | 100 | 3,56 (3,56) | 2,96 (3,73) | 3,33 (3,63) | 0,20 / 0,12 (0,33 / 0,37) |
| Hidegindítási ellenőrző felvétel (12 jelenet) | 80,7 | 100 | 3,14 | 3,98 | 3,70 | 2,73 / 0,23 |
| Nagy sebességű felvétel ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$, végleges / első) | 62,9 (63,4) | 100 (99,99) | 5,72 (5,74) | 5,44 (5,97) | 5,58 (5,86) | 0,11 / 0,03 (0,21 / 0,64) |
| Vezetésiciklus-felvétel — teljes mérés (végleges / első) | 122,1 (126,1) | 100 | 4,39 (4,67) | 3,80 (4,12) | 4,02 (4,32) | 0,24 / 0,10 (0,39 / 1,09) |
| ↳ 1. Parkolási kormányzás, 120 fok/s (aktív ablak) | 35,1 | 100 | 4,22 (4,32) | 3,83 (3,75) | 3,88 (3,81) | — |
| ↳ 2. Parkolási kormányzás, 250 fok/s (aktív ablak) | 16,8 | 100 | 5,91 (6,28) | 4,04 (4,77) | 4,20 (4,89) | — |
| ↳ 3. Parkolási kormányzás, 350 fok/s (aktív ablak) | 14,5 | 100 | 6,07 (8,36) | 3,86 (4,69) | 4,06 (5,05) | — |
| ↳ 4. Kitérő manőver, 540 fok/s (aktív ablak) | 7,9 | 100 | 10,95 (13,57) | 3,21 (3,53) | 4,40 (5,15) | — |
| ↳ 5. Nyolcas alakú profil (aktív ablak) | 35,2 | 100 | 4,78 (4,96) | 3,62 (3,82) | 4,46 (4,64) | — |

### 12.5.3. A fejlesztési alapfelvételek, a hidegindítás és a hatodik harmonikus kiegészítő táblázatai

**Az öt fejlesztési alapfelvétel összesítése.** A $2\ \text{ms}$-os szögcsatornájú öt alapfelvétel együtt $509{,}8\ \text{s}$ szenzor nélküli visszacsatolású időt tartalmaz (12-11. táblázat). Mintasúlyozottan a HFI-ág RMS-szöghibája $4{,}31^\circ$, az SMO-ágé $3{,}77^\circ$ volt, a rövid hibrid, a $\pm 2000\ \text{min}^{-1}$-es és a hosszú hibrid profil pedig végig hibakódmentes maradt ($409{,}8\ \text{s}$ szenzor nélküli üzem). A legfeljebb $3\ \text{ms}$-os mintaközű, szenzor nélküli $50$ érvényes átváltási pár ($29$ HFI → SMO, $21$ SMO → HFI) között az előjeles szomszédos hibaváltozás átlaga $+0{,}08^\circ$, illetve $-0{,}65^\circ$ volt ($i_q\in[-185{,}7;\,+188{,}0]\ \text{A}$ mellett, medián mintaköz $1{,}8\ \text{ms}$ és $2{,}3\ \text{ms}$, maximum $2{,}7\ \text{ms}$).

**12-11. táblázat: Az öt fejlesztési alapfelvétel szenzor nélküli visszacsatolású mintáinak diagnosztikai villamos szöghibája. A cellák értékei sorrendben az RMS, a 95. percentilis és az abszolút maximum.**

| Felvétel | Szenzor nélküli idő [s] | HFI: RMS / p95 / max [°] | SMO: RMS / p95 / max [°] | Átváltási pár |
| --- | ---: | ---: | ---: | ---: |
| Rövid hibrid | 113,2 | 5,17 / 10,59 / 18,3 | 2,66 / 4,92 / 10,2 | 13 |
| ±2000 min⁻¹ | 146,2 | 3,53 / 7,41 / 21,3 | 2,94 / 4,77 / 9,3 | 12 |
| Hosszú hibrid | 150,4 | 3,70 / 7,95 / 21,2 | 3,91 / 6,67 / 27,4 | 17 |
| Nagy sebességű | 57,9 | 6,22 / 12,91 / 19,5 | 5,79 / 10,08 / 24,6 | 7 |
| Hidegindítás | 42,1 | 3,65 / 7,35 / 25,8 | 3,58 / 4,73 / 13,7 | 1 |
| Együtt | 509,8 | 4,31 / 9,20 / 25,8 | 3,77 / 6,76 / 27,4 | 50 |

**A terhelésfüggő SMO-eltolás áramsávonként.** A hosszú hibrid felvétel $500\ldots 2500\ \text{min}^{-1}$ közötti sávjainak eredményeit a rövid hibrid és a $\pm 2000\ \text{min}^{-1}$-es profil átlagával a 12-12. táblázat veti össze. A sávon belüli szórás $0{,}65\ldots 1{,}18^\circ$, vagyis a hiba főként a munkaponttal együtt változó eltolás. A terheletlen tartományban ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le 2500\ \text{min}^{-1}$) az átlag és a szórás a hosszú hibrid profilban $-0{,}13^\circ$ és $0{,}94^\circ$ (RMS $0{,}95^\circ$), a legfelső sáv ($120\ldots 230\ \text{A}$) viszont a hosszú felvételben csak a $25\ \text{N}\,\text{m}$-es, $500\ldots 1016\ \text{min}^{-1}$-es munkapontokból ($i_q=168\ldots 197\ \text{A}$) áll, így az áram és a fordulatszám hatása ott nem választható szét.

**12-12. táblázat: Az SMO-ág diagnosztikai szöghibája a hosszú hibrid felvételen $500\ldots2500\ \text{min}^{-1}$ között, az $\lvert i_q\rvert$ szerinti sávokban.**

| Áramsáv [A] | Átlag [°] | Szórás [°] | RMS [°] | p95 [°] | Rövid hibrid [°] | ±2000 min⁻¹ [°] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 … 20 | −0,11 | 0,85 | 0,86 | 1,70 | −0,16 | −0,10 |
| 20 … 60 | +3,25 | 0,65 | 3,31 | 4,36 | +3,02 | +3,13 |
| 60 … 120 | +4,14 | 0,67 | 4,19 | 5,25 | +3,40 | +3,89 |
| 120 … 230 | +7,16 | 1,18 | 7,26 | 9,51 | +4,85 | +4,18 |

**A fejlesztési alapfelvételekből feltárt szoftverfinomítások.** A későbbi mérések négy fő fejlesztését az alapfelvételek hibajelenségei indokolták:
1. *Visszaváltáskori sebességszűrő-előtöltés:* a nagy sebességű alapfelvételen ($t=56{,}1251\ \text{s}$) a szenzoros visszacsatolásra váltáskor a szűrt sebesség $900\ \mu\text{s}$-ra nullára esett, ami két helyreállítási hibajelzést okozott.
2. *Forgó indulási előtöltés:* a forgó hajtásból induló szenzor nélküli üzem bekapcsolásakor mindkét megfigyelő előtöltése és a pólus megőrzése megszüntette a forgó indulások nyomatékvesztését és hibajelzését.
3. *Cayley-forgatású integrátor:* az álló keretbeli integrátor mezőgyengítés közbeni utánfutása $\pm 4000\ \text{min}^{-1}$-en $\pm 5{,}14^\circ$ szöghibát és $10{,}12\ \text{A}$ belső áramhibát okozott, amelyet a normamegőrző forgatás elméletileg $0{,}00^\circ$-ra csökkent.
4. *SMO áramderivált-csillapítás és harmonikus szűrés:* a nagy sebességű alapfelvétel $\lvert n\rvert<625\ \text{min}^{-1}$, $\lvert i_q\rvert\ge 120\ \text{A}$ munkapontjain a hatodik felharmonikus miatt $9{,}04^\circ$ szöghibaszórás jelent meg, amelyet a $0{,}25$-ös forgórendszerbeli deriváltcsillapítás és a harmonikus korrekció mérsékel.

**A hidegindítási alapfelvétel jelenetenkénti eredményei.** A 10.5. alfejezetben összegzett tizenkét jelenetes hidegindítási alapfelvételen az engedélyezési él és a szenzor nélküli visszacsatolás kezdete $2\ \text{ms}$, a hibakódcsatorna pedig $100\ \mu\text{s}$ felbontású. A B szakasz az átkapcsolást követő első $1{,}5\ \text{s}$, a C szakasz a szenzor nélküli üzem teljes fennmaradó része a második munkaponttal együtt (12-13. táblázat). Az 1. jelenetben az öt $90^\circ$ feletti minta ellenére sem lépett fel hibakód, míg a 2. és 10. jelenetben az előtöltés hiánya miatt átmeneti ugrásindítási és helyreállítási hibajelzés jelent meg ($41\ \text{ms}$-os, illetve rövid kezdeti eltérés után). A 11. jelenet kikapcsolt harmonikus korrekcióval futott.

**12-13. táblázat: A hidegindítási alapfelvétel jelenetenkénti kiegészítő mutatói. A kezdeti hiba az engedélyezés utáni első naplózott mintához tartozik, amikor a szenzoros visszacsatolás még aktív. A C szakasz mutatói a teljes szakaszra, a $\Delta M$ (a javított terhelőgép-nyomaték és a kért nyomaték különbsége) és az $I_q$ a második munkapont állandósult ablakára vonatkoznak.**

| Sz. | $M_1\to M_2$ [N m] | Kezdeti hiba [°] | Hiba-kód | C átlag / max. [°] | $\Delta M$ [N m] | $I_q$ [A] |
| --- | --- | ---: | --- | --- | ---: | ---: |
| 0 | 0 → 10 | −7,2 | – | 0,42 / 4,57 | −0,18 | 71,8 |
| 1 | 5 → 15 | −166,0 | – | 0,77 / 5,78 | −0,11 | 105,6 |
| 2 | 5 → 5 | −91,3 | ugrásindítási, helyreállítási | 2,74 / 3,94 | −0,13 | 35,5 |
| 3 | 0 → 10 | 1,8 | – | 3,47 / 5,99 | −0,11 | 70,2 |
| 4 | 5 → 20 | 130,8 | – | 3,94 / 5,88 | −0,24 | 145,5 |
| 5 | −5 → −15 | −99,4 | – | −3,89 / 5,63 | +0,14 | −106,4 |
| 6 | 15 → 20 | −172,3 | – | 3,74 / 5,49 | −0,23 | 146,9 |
| 7 | −15 → −15 | 31,6 | – | −4,51 / 12,29 | +0,13 | −105,9 |
| 8 | 10 → 10 | 3,3 | – | 1,98 / 7,76 | −0,07 | 69,7 |
| 9 | 10 → 10 | 3,6 | – | 3,72 / 5,37 | −0,10 | 71,2 |
| 10 | 10 → 20 | 94,3 | ugrásindítási, helyreállítási | 5,67 / 16,11 | −0,41 | 144,8 |
| 11 | 10 → 10 | 3,2 | – | 3,80 / 5,03 | −0,15 | 70,4 |

A 12-13. táblázatban a 4–6. jelenet nagy kezdeti hibája nem polaritáshibás indulást jelent, mivel a szenzor nélküli visszacsatolású szakaszban egyetlen minta sem haladta meg a $90^\circ$-ot. A terhelőgép nyomatékjelének CANape-beli konverziós tényezője a felvételen a valós érték fele volt, így a táblázat a kétszeres tényezővel javított jelet közli. A javított nyomaték a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a, ami megerősíti az átváltási arányt, de független kalibrációt nem helyettesít, és a $6\ \text{ms}$-os CAN-mintavétel miatt csak az állandósult ablak átlagára érvényes.

**A hatodik harmonikus amplitúdóösszesítése.** A próbapadi amplitúdóösszesítésben hat munkaponton a hatodik rend volt a legnagyobb a közölt második, negyedik és hatodik rend közül. A hatodik rend amplitúdója $2{,}17\ldots9{,}00^\circ$ volt, a másodiké legfeljebb $1{,}46^\circ$, a negyediké legfeljebb $0{,}43^\circ$. Az összesítés az egyéb rendeket és a zajt nem tartalmazza.

A korábbi próbapadi összevetés azonos névleges fordulatszámú és terhelésű szakaszokon hasonlította össze az átlagos induktivitástáblát használó HFI-t a közös középszögű hatodik harmonikus korrekcióval kiegészített változattal. A 12-14. táblázat a próbapadi fejlesztési naplóban megőrzött amplitúdókat közli. A százalékos csökkenés alapja a korrekció nélküli amplitúdó.

**12-14. táblázat: A diagnosztikai villamos szöghiba hatodik harmonikusának amplitúdója három névleges munkaponton, $50\ \text{min}^{-1}$ fordulatszámon.**

| Nyomaték [N m] | Korrekció nélkül [°] | Korrekcióval [°] | Csökkenés [%] |
|---:|---:|---:|---:|
| 0 | 6,09 | 1,74 | 71 |
| 5 | 7,32 | 3,12 | 57 |
| 15 | 9,00 | 4,13 | 54 |
