# Összefoglaló

A villamos szervokormány (EPS) mezőorientált szabályozásához ismerni kell a forgórész helyzetét. A forgórész szögének helyzetszenzor nélküli becslését kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozatban vizsgált belső állandómágneses szinkronmotornak két háromfázisú tekercsrendszere van. A fejlesztés célja olyan hibrid helyzetbecslő kialakítása volt, amely mindkét tekercsrendszer szabályozásához közös szögjelet ad.

A helyzetbecslő alapja a motor méréssel azonosított fluxustérképe. Kis fordulatszámon a becslő nagyfrekvenciás feszültséginjektálást (HFI) alkalmaz. A szögbecslést aszerint korrigálja, hogy a mért áramválasz mennyire egyezik a teljes fluxustérképből származtatott differenciális induktivitásmátrix alapján várt válasszal. Nagyobb fordulatszámon az áramfüggő átlagfluxus-térképet használó csúszómód-megfigyelő (SMO) becsüli a forgórész helyzetét. Közös koordinátor kezeli az állóhelyzeti indulást, a két becslő közötti átváltást és a követés helyreállítását.

A beágyazott algoritmust szimulációban és motorpróbapadon vizsgálták. A végleges vezérlőszoftver mind a 35 próbapadi állóhelyzeti indításnál helyesen azonosította a mágneses polaritást, és a két becslő közötti 56 mért átváltás is hibajelzés nélkül zajlott le. Az öt próbapadi kormányzási profil követési mintáin a villamos szöghiba effektív értéke (RMS) $4{,}02^\circ$ volt. A $100\ \mu\text{s}$-os szabályozási perióduson belül az első tekercsrendszer gyors motorvezérlő hívásának leghosszabb mért futásideje a $39\ldots42\ \mu\text{s}$-os tartományba esett.

Egy próbapadi profil szimulációs visszajátszásakor mind a hat becslőágváltás a próbapadon mért időponthoz képest $20\ \text{ms}$-on belül következett be. A próbapadi szöghiba nagysága és terhelésfüggése eltért a szimulációban kapott eredménytől. Egy szimulációs kontrollvizsgálatban a mágneses modell eltérése jó helyzetkövetés mellett is növelte a nyomatékhibát. A próbapadi eredmények egyetlen motor vizsgálatán alapulnak, ezért más motorokon és üzemi körülmények között további ellenőrzés szükséges.

---

# Abstract

Field-oriented control of an electric power steering (EPS) drive requires knowledge of rotor position. Sensorless estimation is limited by weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis develops and evaluates a hybrid rotor-position observer for an interior permanent-magnet synchronous motor with two three-phase winding systems. Both winding systems use the same estimated rotor angle for control.

At low speeds, the estimator uses high-frequency voltage injection (HFI) to measure the current response. It corrects the rotor angle estimate by comparing this response with predictions from the differential inductance matrix derived from the measured motor flux map. At higher speeds, a sliding-mode observer (SMO) estimates the rotor position using a current-dependent mean flux map. A common coordinator manages standstill startup, transitions between the two estimators and tracking recovery.

The embedded algorithm was evaluated in simulation and on a motor test bench. The final control software correctly identified the magnetic polarity in all 35 standstill starts, and all 56 transitions between the estimators took place without an error flag. The root-mean-square (RMS) electrical angle error was $4.02^\circ$ over the tracking intervals of the five steering profiles. With a control period of $100\ \mu\text{s}$, the measured peak execution time of the fast motor-control routine for the first winding system was in the range of $39$–$42\ \mu\text{s}$.

In a closed-loop simulation replay of a measured bench profile, all six estimator transitions occurred within $20\ \text{ms}$ of their measured times. The magnitude and load dependence of the angle error differed between the simulation and the bench test. In a controlled simulation, a mismatch in the magnetic model increased the torque error even when position tracking remained accurate. The bench results are based on a single motor, so further verification is needed for other motors and operating conditions.

---

# Függelék

## F.1. Nyilatkozat generatív mesterséges intelligencia alkalmazásáról

☐ Nem használtam semmilyen generatív MI segédeszközt.

☒ Használtam generatív MI segédeszközt. Az MI-vel generált tartalmakat ellenőriztem, a generált kimenetek valóságtartalmáról meggyőződtem, az alábbi táblázatban megfelelően jelöltem minden használatot.

| Felhasználási módok | Generatív MI eszköz(ök) neve | Érintett részek (fejezet, oldalszám, hivatkozás) | Használat becsült aránya (felhasználási módonként) |
|---|---|---|---|
| Irodalomkutatás | Google Antigravity | 1.1. és 4.1. alfejezet, Irodalomjegyzék | 10% |
| **Prompt lényegi része** | Szakirodalmi hivatkozások DOI- és metaadat-ellenőrzése, duplikátumok szűrése. | | |
| Programkód generálása | Google Antigravity, OpenAI Codex | 6–7. fejezet és F.3–F.5. alfejezet Python-szkriptjei | 15% |
| **Prompt lényegi része** | Adatfeldolgozó, kiértékelő és formai ellenőrző Python-szkriptek írása (a beágyazott C-kód és a Simulink-modell saját munka). | | |
| Új ötletek, megoldási javaslatok generálása | – | – | – |
| **Prompt lényegi része** | – | | |
| Vázlat létrehozása (szövegstruktúra, vázlatpontok) | – | – | – |
| **Prompt lényegi része** | – | | |
| Szövegblokkok létrehozása | Google Antigravity, OpenAI Codex | Összefoglaló, Abstract, 1–7. fejezet, Függelék | 10% |
| **Prompt lényegi része** | A megírt szakaszok tömörítése, szakszótári egységesítése és az összefoglalók nyelvi hangolása. | | |
| Képek generálása illusztrációs célból | OpenAI képgeneráló | F.3.2. alfejezet, F-2. ábra | 2% (1 ábra) |
| **Prompt lényegi része** | Sematikus négyvezetékes ellenállásmérési elrendezés készítése megadott bekötési leírás alapján. | | |
| Adatvizualizáció, grafikonok generálása adatpontok alapján | Google Antigravity | 2–7. fejezet és Függelék ábrái | 15% |
| **Prompt lényegi része** | Mért és szimulált adatsorok egységes stílusú Matplotlib-ábrázolása nyers adatokból. | | |
| Prezentáció készítése | – | – | – |
| **Prompt lényegi része** | – | | |
| Egyéb (nevezze meg): Nyelvi és formai ellenőrzés | Google Antigravity, OpenAI Codex | Teljes dolgozat és függelék | 15% |
| **Prompt lényegi része** | Helyesírási, jelölés- és kereszthivatkozás-ellenőrzés a forrásfájlokon és a PDF-en. | | |
| **Összesített százalékos érték (a feladat érdemi részére nézve)** | | | **10%** |
| **Összesített érték rövid, szöveges indoklása:** | A dolgozat érdemi mérnöki része (matematikai modell, HFI/SMO algoritmusok, beágyazott C-kód, Simulink MIL-integráció és próbapadi mérések) teljes egészében önálló munka. Az MI-támogatás a segédszkriptekre, az ábragenerálásra és a nyelvi-formai egységesítésre korlátozódott. | | |

Minden műszaki tartalom, kód, mérés és számszerű állítás ellenőrzött, hitelességükért teljes körű szakmai felelősségvállalás érvényes.

## F.2. Rövidítés- és jelölésjegyzék

Az F-1. táblázat a dolgozatban használt rövidítéseket, az F-2. táblázat az egyes fejezetekben azonos jelentéssel használt fő jelöléseket foglalja össze.

**F-1. táblázat: A dolgozatban használt rövidítések.**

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

**F-2. táblázat: A főszöveg legfontosabb jelölései.**

| Jelölés | Jelentés |
|:---|:---|
| $\mathbf i_{dq}$, $\mathbf u_{dq}$, $\boldsymbol\lambda_{dq}$ | az áram-, a feszültség- és a fluxusvektor a forgórészhez kötött $dq$ rendszerben |
| $\theta_m$, $\omega_m$ | mechanikai szög és szögsebesség |
| $\theta_e$, $\omega_e$ | tényleges villamos szög és szögsebesség, $\theta_e=p\theta_m$ és $\omega_e=p\omega_m$ |
| $\hat\theta_e$, $\hat\omega_e$ | a villamos szög és szögsebesség becslése |
| $\tilde\theta_e$, $\Delta\theta_{\mathrm{diag}}$ | szimulációs szöghiba (tényleges mínusz becsült), illetve ECU-diagnosztikai szöghiba (időben korrigált becslés mínusz szenzor) |
| $R_s$, $R_\Sigma$ | állórész-tekercsellenállás, illetve a csatlakozásokkal és félvezető-híddal vett eredő ellenállás (3.2. alfejezet) |
| $U_{\mathrm{DC}}$, $U_{\mathrm{inj}}$ | közbenső köri feszültség, illetve a HFI-vivő feszültségamplitúdója |
| $\mathbf P(\varphi)$, $\mathbf J$ | a $dq\to\alpha\beta$ forgatás mátrixa a $\varphi$ szögön, illetve a pozitív negyedfordulat-mátrix |
| $W$, $W_\pi$ | szög visszahajtása a $[0;2\pi)$, illetve a $[-\pi;\pi)$ tartományba |
| $\boldsymbol\lambda^\perp$, $\mathbf w_{dq}$ | a forgási fluxusvektor $\mathbf J\boldsymbol\lambda_{dq}$, illetve az állórészi feszültségegyenlet (2.6) szerinti sebességi vektora |
| $\Psi_{\mathrm{PM}}$ | permanensmágneses alapfluxus |
| $E_{1,\mathrm{LL,pk}}$, $E_{1,\mathrm{LL,rms}}$ | a vonali üresjárási feszültség alapharmonikusának csúcs-, illetve effektív értéke (3.2. alfejezet) |
| $\mathbf L_{dq}$, $\mathbf L_{\alpha\beta}$ | differenciális induktivitásmátrix a forgó és az álló rendszerben |
| $\mathbf L_{dq,\mathrm{obs}}$, $\bar{\mathbf L}_{dq,\mathrm{obs}}$ | kalibrált megfigyelői mátrix, illetve annak átlagos, harmonikus korrekció előtti alakja |
| $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ | differenciális mátrixelemek. $L_d$ és $L_q$ az állandóparaméterű modell induktivitása, $L_\Sigma=(L_{dd}+L_{qq})/2$ az átlagos, $L_\Delta=(L_{dd}-L_{qq})/2$ a különbségi induktivitás |
| $\mathbf a_h$, $\mathbf b_h$ | a fluxus $h$-adrendű koszinuszos, illetve szinuszos együtthatóvektora |
| $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ | a fluxuskorrekció feszültségalakjának együtthatói (3. fejezet) |
| $T_s$ | az áramhurok mintavételi ideje ($100\ \mu\text{s}$) |
| $h$, $\eta_{\mathrm{pol}}$ | harmonikus rend, illetve a HFI pólusimpulzusának dimenziótlan energia-aszimmetriája |
| $\theta_0$, $\theta_c$ | a HFI válaszablakának, illetve az SMO időlépésének középszöge |
| $\delta$, $\delta_s$ | a HFI- és SMO-szögjelöltek középtől vett távolsága |
| $\dot{\mathbf i}_{\alpha\beta,\mathrm{obs}}$ | az SMO álló rendszerű, súlyozott áramderiváltja (5.18) |
| $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}$ | az árammegfigyelő álló rendszerű differenciális induktivitásmátrixa (5.18) |
| $e_0$, $e_{\mathrm H}$, $e_{\mathrm S}$ | nyers HFI-költséggradiens, a HFI-hurok skálázott hibajele és a radiánban megadott SMO-fáziskorrekció |
| $\mathbf e_i$ | az SMO áramhibavektora az álló rendszerben |
| $\xi_\omega$, $\omega_{\mathrm{int}}$ | a fáziszárt hurok sebességintegrátorának állapota, illetve az SMO belső szögléptetési sebessége |
| $K_P$, $K_I$, $K_A$ | a HFI harmadrendű fáziszárt hurkának arányos, integráló és gyorsulásbecslő erősítése |

## F.3. A paraméterazonosítás és a helyzetbecslő megvalósításának kiegészítései

### F.3.1. Az IPMSM-modell és a mezőorientált szabályozás

**A teljes fluxustérkép és a differenciális induktivitásmátrix kiegészítő alakjai.** A 2.1.3. alfejezetben bevezetett forgórendszerbeli fluxuskapcsolódás a szögátlagolt alapfelületből ($\bar{\boldsymbol\lambda}(\mathbf i_{dq})$) és az áramfüggő térbeli felharmonikusokból ($h\in\{2,4,6\}$) áll össze [[15]](https://doi.org/10.1002/9781118524336), [[98]](https://doi.org/10.1109/TPEL.2021.3084558):

$$
\begin{gathered}
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
\\
{}+\sum_{h\in\mathcal H}
\left[\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)\right],
\qquad \mathcal H=\{2,4,6\}.
\end{gathered}
\tag{F.1}
$$

A konzervatív $W'_{dq}(\mathbf i_{dq},\theta_e)=\tfrac32\int_{\mathbf 0}^{\mathbf i_{dq}}\boldsymbol\lambda_{dq}(\mathbf i',\theta_e)\cdot d\mathbf i'$ mágneses koenergiából számított pillanatnyi egyrendszerű nyomaték (az explicit $\theta_e$-deriválttal) és a közös forgórész mechanikai mozgásegyenlete [[15]](https://doi.org/10.1002/9781118524336), [[57]](https://doi.org/10.1109/CDC.2014.7040330):

$$
T_{e,1}=p\left[
\frac32(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}
\right],
\tag{F.2}
$$

$$
J_m\dot\omega_m=T_{e,\Sigma}-T_L-B\omega_m.
\tag{F.3}
$$

Az áram szerinti integrál referenciaértéke zérus áramnál nulla minden szögön. Az áramtól független fogazási nyomatékhoz külön $W_0(\theta_e)$ koenergia-tag tartozna, amelyet az (F.2) alak nem tartalmaz.

**A mezőorientált szabályozás két időléptékű felépítése és munkaponti egyenletei.** A 2.2.1. alfejezetben tárgyalt két időléptékű referencia-generáló ($1\ \text{ms}$) és belső áramszabályozó ($100\ \mu\text{s}$) szint funkcionális felépítését az F-1. ábra mutatja.

![F-1. ábra: A mezőorientált szabályozás funkcionális felépítése](<../abrak/figures/chapter2/fig_5_9_foc_cascade_architecture.png>)

*F-1. ábra: A kéttekercselésű EPS-hajtás referencia-generáló és áramszabályozó szintje.*

A 2.2.2. alfejezetben hivatkozott, szögátlagolt fluxustérképre épülő MTPA-munkapontkeresés feltételes minimalizálása [[54]](https://doi.org/10.1109/tte.2016.2528505), a mezőgyengítő PI-korrekció ($U_{\mathrm{lim}}=k_v U_{\max}$) [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013) és a veszteségmentes lineáris MTPV-határpálya ($C=U_{\mathrm{lim}}/|\omega_e|$) [[53]](https://doi.org/10.1109/ISIE.2010.5637031):

$$
\begin{aligned}
\mathbf i_{dq,\mathrm{MTPA}}^*
&=\arg\min_{\mathbf i_{dq}\in\mathcal D_{\mathrm{LUT}}}
(i_d^2+i_q^2),\\
\bar T_{e,1}(\mathbf i_{dq})&=T_{\mathrm{ref}},
\qquad i_d^2+i_q^2\le I_{\max}^2,
\end{aligned}
\tag{F.4}
$$

$$
\begin{aligned}
e_U&=U_{\mathrm{lim}}-U_{\mathrm{mag}},\\
\Delta i_{d,\mathrm{FW}}
&=\operatorname{sat}_{[\Delta i_{d,\min},0]}
\left(K_{p,\mathrm{fw}}e_U+
K_{i,\mathrm{fw}}\int e_U\,dt\right),\\
i_d^*&=\operatorname{sat}_{[i_{d,\min},i_{d,\max}]}
(i_{d,\mathrm{MTPA}}^*+\Delta i_{d,\mathrm{FW}}),
\end{aligned}
\tag{F.5}
$$

$$
i_{d,\mathrm{MTPV}}=
-\frac{\Psi_{\mathrm{PM}}}{L_d}
+\frac{L_q\Psi_{\mathrm{PM}}-
\sqrt{(L_q\Psi_{\mathrm{PM}})^2+8(L_q-L_d)^2C^2}}
{4L_d(L_q-L_d)}.
\tag{F.6}
$$

A 2.2.3. alfejezet belső áramszabályozójának teljes fluxustérképes feszültség-előrecsatolása és iránytartó feszültségkorlátozása [[16]](https://doi.org/10.1002/9780470876541):

$$
\begin{aligned}
u_d^*&=u_{d,\mathrm{PI}}+R_\Sigma(T)i_d^*
+L_{dd}\dot i_d^*+L_{dq}\dot i_q^*
+\omega_e\left(\frac{\partial\lambda_d}{\partial\theta_e}-\lambda_q\right),\\
u_q^*&=u_{q,\mathrm{PI}}+R_\Sigma(T)i_q^*
+L_{qd}\dot i_d^*+L_{qq}\dot i_q^*
+\omega_e\left(\frac{\partial\lambda_q}{\partial\theta_e}+\lambda_d\right),
\end{aligned}
\tag{F.7}
$$

$$
\mathbf u_{dq,\mathrm{sat}}^*=
\begin{cases}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|\le U_{\mathrm{lim}},\\
\dfrac{U_{\mathrm{lim}}}{\|\mathbf u_{dq}^*\|}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|>U_{\mathrm{lim}}.
\end{cases}
\tag{F.8}
$$

### F.3.2. Mérési elrendezés és szögfüggő fluxusbontás

**A klímakamrás ellenállásmérés és a B típusú bizonytalansági táblázatok.** A 3.2. alfejezetben összegzett négyvezetékes (Kelvin) vonali ellenállásmérés elrendezését az F-2. ábra, a $-40\,{}^\circ\text{C}$, $22\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ hőmérsékleten rögzített fázisellenállások statisztikáját pedig az F-3. táblázat tartalmazza [[15]](https://doi.org/10.1002/9781118524336), [[60]](https://doi.org/10.1109/TPEL.2018.2856589).

![F-2. ábra: A vonali ellenállás négyvezetékes mérésének sematikus elrendezése](<../abrak/figures/chapter6/fig_6_1_kelvin_measurement_schematic.png>)

*F-2. ábra: A vonali ellenállás négyvezetékes (Kelvin) mérésének sematikus elrendezése. A kijelzőn szereplő $13{,}03\ \text{m}\Omega$ szemléltető érték.*

**F-3. táblázat: A klímakamrás mérés összevont fázisellenállásai és szórása.**

| Hőmérséklet | Fázisértékek száma | Átlag | Szórás (12 fázisérték) |
|:---:|:---:|:---:|:---:|
| $-40\,{}^\circ\text{C}$ | 12 | $4{,}966\ \text{m}\Omega$ | $0{,}072\ \text{m}\Omega$ |
| $22\,{}^\circ\text{C}$ | 12 | $6{,}467\ \text{m}\Omega$ | $0{,}045\ \text{m}\Omega$ |
| $85\,{}^\circ\text{C}$ | 12 | $7{,}799\ \text{m}\Omega$ | $0{,}075\ \text{m}\Omega$ |

Az ellenállás- és árammérés műszerhibájából adódó B típusú standard és kiterjesztett bizonytalanságokat [[110]](https://doi.org/10.6028/NIST.tn.1297) az F-4. táblázat foglalja össze.

**F-4. táblázat: Az ellenállás- és árammérés számszerűsített bizonytalansági hozzájárulásai ($1000\ \text{min}^{-1}$, $i=260\ \text{A}$).**

| Hibaforrás | Bemeneti hibahatár $\pm a$ | Bemeneti standard bizonytalanság $u$ | Fluxusra átszámított standard bizonytalanság |
|:---|:---:|:---:|:---:|
| METRAHIT IM XTRA 4L ellenállásmérő pontossága | $\pm113\ \mu\Omega$ | $65{,}3\ \mu\Omega$ | $40{,}5\ \mu\text{Wb}$ |
| Árammérés kvantálása | $\pm0{,}062\ \text{A}$ | $0{,}036\ \text{A}$ | $4{,}0\ \mu\text{Wb}$ |

**A szögfüggő fluxuskomponensek levezetése.** A 3.4. alfejezet eljárásában minden árammintához hozzátartozik a forgórész $\theta_e$ villamos szöge. A forgó $dq$ rendszerben a fázisaszimmetriák, a lokális telítés és a horonyharmonikusok páros, $h\in\{2,4,6\}$ rendű összetevőkként jelennek meg [[98]](https://doi.org/10.1109/TPEL.2021.3084558). Egy adott rendhez tartozó $\mathbf e_{I,h}$ $[\text{A}]$ áramhiba közelítése:

$$
\mathbf e_{I,h}(\theta_e)
\approx\mathbf e_{c,h}\cos(h\theta_e)
+\mathbf e_{s,h}\sin(h\theta_e).
\tag{F.9}
$$

Itt $\mathbf e_{c,h}$ és $\mathbf e_{s,h}$ $[\text{A}]$ a koszinuszos és szinuszos együtthatóvektor, amelyeket a mintaátlag leválasztása után egy $2\times2$-es központosított Gram-mátrixszal határoz meg a legkisebb négyzetes becslés [[68]](https://doi.org/10.1007/978-0-387-40065-5_10). A (2.5) feszültségegyenletet a munkapont körül linearizálva ($\delta\mathbf i=\mathbf e_{I,h}$, $\delta\boldsymbol\lambda=\mathbf L_{dq}\mathbf e_{I,h}$), az $\mathbf e_{I,h}$ áramhiba kialakításához szükséges feszültségkorrekció [[15]](https://doi.org/10.1002/9781118524336):

$$
\delta\mathbf u_h=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\mathbf e_{I,h}+\mathbf L_{dq}\dot{\mathbf e}_{I,h}.
\tag{F.10}
$$

Állandó $\omega_e$ mellett az (F.9) deriváltja:

$$
\dot{\mathbf e}_{I,h}
=h\omega_e\big[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\big].
\tag{F.11}
$$

A köztes fluxusamplitúdókat ($\mathbf U_{c,h}$ és $\mathbf U_{s,h}$ $[\text{Wb}]$) a villamos sebességgel osztott feszültségkorrekcióból vezeti be az eljárás:

$$
\frac{\delta\mathbf u_h}{\omega_e}
=\mathbf J\big[\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)\big].
\tag{F.12}
$$

A (3.5) stacionárius feszültségegyensúlyból $\delta\bar{\mathbf u}_{dq}=\omega_e\mathbf J\Delta\bar{\boldsymbol\lambda}=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\delta\bar{\mathbf i}_{dq}$:

$$
\delta\bar{\mathbf u}_{dq}=\omega_e\mathbf J\Delta\bar{\boldsymbol\lambda}
=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\delta\bar{\mathbf i}_{dq}.
\tag{F.13}
$$

Mivel $\delta\bar{\mathbf i}_{dq}=\mathbf S\Delta\bar{\boldsymbol\lambda}$, az érzékenység inverze [[63]](https://doi.org/10.1109/TIA.2013.2258876):

$$
\mathbf S^{-1}
=(\omega_e\mathbf J)^{-1}(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})
=\mathbf L_{dq}-\frac{R_\Sigma}{\omega_e}\mathbf J.
\tag{F.14}
$$

Az (F.10) egyenletet $(\omega_e\mathbf J)^{-1}$-gyel balról szorozva és az (F.11)–(F.14) összefüggéseket behelyettesítve:

$$
\begin{gathered}
\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)
=\mathbf S^{-1}\bigl[\mathbf e_{c,h}\cos(h\theta_e)+\mathbf e_{s,h}\sin(h\theta_e)\bigr]
\\
{}+h\mathbf J^{-1}\mathbf L_{dq}\bigl[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\bigr].
\end{gathered}
\tag{F.15}
$$

A koszinuszos és szinuszos együtthatókat külön összevetve ($\mathbf J^{-1}=-\mathbf J$):

$$
\mathbf U_{c,h}=\mathbf S^{-1}\mathbf e_{c,h}-h\mathbf J\mathbf L_{dq}\mathbf e_{s,h},
\qquad
\mathbf U_{s,h}=\mathbf S^{-1}\mathbf e_{s,h}+h\mathbf J\mathbf L_{dq}\mathbf e_{c,h}.
\tag{F.16}
$$

Az $\mathbf M=-\mathbf J\mathbf L_{dq}$ $[\text{H}]$ csatolómátrix a mért érzékenységből számítható:

$$
\mathbf M=-\mathbf J\mathbf L_{dq}=\frac{R_\Sigma}{\omega_e}\mathbf I-\mathbf J\mathbf S^{-1},
\tag{F.17}
$$

amelyből a köztes amplitúdók:

$$
\begin{aligned}
\mathbf U_{c,h}&=\mathbf S^{-1}\mathbf e_{c,h}
+h\mathbf M\mathbf e_{s,h},\\
\mathbf U_{s,h}&=\mathbf S^{-1}\mathbf e_{s,h}
-h\mathbf M\mathbf e_{c,h}.
\end{aligned}
\tag{F.18}
$$

A $\Delta\boldsymbol\lambda_{dq,h}=\Delta\mathbf a_h\cos(h\theta_e)+\Delta\mathbf b_h\sin(h\theta_e)$ fluxusmódosítás szögderiváltja:

$$
\frac{\partial\Delta\boldsymbol\lambda_{dq,h}}{\partial\theta_e}
=-h\Delta\mathbf a_h\sin(h\theta_e)+h\Delta\mathbf b_h\cos(h\theta_e).
\tag{F.19}
$$

Ezt a (2.5) egyenlet $\partial\Delta\boldsymbol\lambda_{dq,h}/\partial\theta_e+\mathbf J\Delta\boldsymbol\lambda_{dq,h}$ tagjába helyettesítve a $\delta\mathbf u_h/\omega_e$ feszültségkorrekcióra:

$$
\frac{\delta\mathbf u_h}{\omega_e}
=(\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h)\cos(h\theta_e)
+(\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h)\sin(h\theta_e).
\tag{F.20}
$$

Az (F.12) definícióval egyenlővé téve, majd $\mathbf J^{-1}=-\mathbf J$-vel balról szorozva [[98]](https://doi.org/10.1109/TPEL.2021.3084558):

$$
\mathbf J\mathbf U_{c,h}=\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h,
\qquad
\mathbf J\mathbf U_{s,h}=\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h,
\tag{F.21}
$$

$$
\begin{aligned}
\mathbf U_{c,h}&=\Delta\mathbf a_h-h\mathbf J\Delta\mathbf b_h,\\
\mathbf U_{s,h}&=\Delta\mathbf b_h+h\mathbf J\Delta\mathbf a_h.
\end{aligned}
\tag{F.22}
$$

Végül a második összefüggést az elsőbe helyettesítve ($\mathbf J^2=-\mathbf I$) adódik a páros $h\in\{2,4,6\}$ rendekre nem szinguláris fluxuskorrekció [[98]](https://doi.org/10.1109/TPEL.2021.3084558), [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160):

$$
\Delta\mathbf a_h=
\frac{\mathbf U_{c,h}+h\mathbf J\mathbf U_{s,h}}{1-h^2},
\qquad
\Delta\mathbf b_h=
\frac{\mathbf U_{s,h}-h\mathbf J\mathbf U_{c,h}}{1-h^2}.
\tag{F.23}
$$

**Egy munkapont kétlépcsős azonosításának mérési idősora.** Az F-3. ábrán követhető, hogyan változott a fluxusbecslés és az áramhiba a 3.6. alfejezetben vizsgált $(i_d^*,i_q^*)=(0,+20)\ \text{A}$ munkapontban.

![F-3. ábra: Egy munkapont átlagfluxus- és harmonikus fluxusazonosításának mért konvergenciája](<../abrak/figures/chapter6/fig_6_autotune_point_convergence_compact.png>)

*F-3. ábra: Mért fluxusazonosítás az $(i_d^*,i_q^*)=(0,+20)\ \text{A}$ munkapontban ($1000\ \text{min}^{-1}$, $31{,}6\,{}^\circ\text{C}$). (a–b) Átlagfluxus, (c–d) felharmonikusok, (e–f) szinkronátlagolt áramhiba. Szürke sáv jelzi az elvetett próbákat, üres jelölő a nem elfogadott állapotokat.*

### F.3.3. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton Gauss–Newton-iterációval hangolja a fluxusértéket. A hiba az áramreferencia és a szög szerint átlagolt, mért $d$-$q$ áram különbségvektorának normája. A szoftver a pontot kiváló minősítéssel zárja, ha a hiba mindkét tengelyen legfeljebb $0{,}25\ \text{A}$, és konvergált minősítéssel, ha a hibacsökkenés öt egymást követő iterációban $1{,}0\ \text{A}$ alatt marad. Az utóbbi feltétel az iteráció leállításáról dönt. Kis hibacsökkenés mellett az áramhiba még meghaladhatja az elfogadási küszöböt. A rosszabbodó lépést a szoftver elveti, és csökkentett lépésközzel újrapróbálja.

A két értékelhető próbapadi futás $1000\ \text{min}^{-1}$, illetve $1500\ \text{min}^{-1}$ névleges fordulatszámon egyaránt $220$ rácspontot járt be mintegy nyolc perc alatt. Ezek a futások az átlagfluxus azonosítására korlátozódtak (F-5. táblázat).

**F-5. táblázat: A paraméterazonosító rácspontonkénti konvergenciája két próbapadi futásban ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$). A hiba a $d$-$q$ áramkülönbség-vektor normája, a p90 a 90. percentilis.**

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

*F-4. ábra: Az áramhiba változása az átlagfluxus-illesztés első és utolsó érvényes iterációja között. A rögzített adatállományból csak a bejárási sorrend állapítható meg megbízhatóan. A negatív érték javulást jelent. A színskála nulla körül lineáris, azon kívül logaritmikus.*

A két futás statisztikája hasonló, a pontok mindegyike konvergált vagy kiváló minősítéssel zárult, romló vagy iterációkorlátos lezárás nem fordult elő. Az utolsó érvényes hiba a $440$ pont $60\%$-ában kisebb az elsőnél, a medián $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent. A fordulatszám-eltérés jelzőbit $15$ pontban ($3{,}4\%$) átmenetileg beállt, a futás ezután is végigért a rácson. A pontokon belül a hibasor nem monoton, az eredményjelző szerint javuló és csökkentett lépésközzel megismételt lépések váltakoznak, ezért a pontonkénti legkisebb hiba mediánja ($3{,}12\ \text{A}$) kisebb az utolsó értékénél. A pontok $97\%$-a a leállási feltétellel, nem a $0{,}25\ \text{A}$-es elfogadási küszöbbel zárult.

Az állórész-ellenállás rögzített értéke a futások első és utolsó tizedének mediánja szerint $6{,}84\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($40{,}2\to50{,}4\,{}^\circ\text{C}$), illetve $6{,}89\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($42{,}7\to51{,}0\,{}^\circ\text{C}$) nőtt. Ez egyezik a 3. fejezet $R_s$ modelljével ($6{,}43\ \text{m}\Omega$ $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$), amely ezeken a hőmérsékleteken $6{,}84$, $7{,}07$, $6{,}89$, illetve $7{,}08\ \text{m}\Omega$ értéket ad. Az egyezés a rögzített érték modellalapú eredetére utal, nem független ellenállásmérés.

### F.3.4. A kiinduló helyzetbecslő fejlesztési lépései és részletes levezetése

A 4. fejezetben összefoglalt kiinduló hibrid architektúra az azonos kísérleti EPS-hajtáson végzett előzetes szimulációs és próbapadi vizsgálatok során öt, egymásra épülő lépésben alakult ki (F-6. táblázat).

**F-6. táblázat: A vizsgált megoldások és az önálló fejlesztések az EPS-hajtásban.**

| Megoldás | Szerep a fejlesztésben | Választási szempont vagy megvalósítás | Kapcsolódó szakirodalom |
|:---|:---|:---|:---|
| Pulzáló szinuszos HFI ($\alpha$-tengely, $800\ \text{Hz}$) | Első kis sebességű próbálkozás | A demodulációs és egyenösszetevő-szűrők lassították a követést, és $\approx 100\ \text{min}^{-1}$ felett romlott a frekvenciaszétválasztás. | [[115]](https://doi.org/10.1109/TIA.2013.2293000), [[81]](https://doi.org/10.1109/TIA.2003.813734) |
| Luenberger-megfigyelő | Vizsgált nagy sebességű változat | Az állandó $K$ erősítés a zajérzékenységet és a követési sávszélességet ellentétesen befolyásolta. | [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) |
| MRAS | Vizsgált nagy sebességű változat | A rögzített referenciamodell motorparaméter-eltérésekre való érzékenysége korlátozta az alkalmazhatóságot. | [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136), [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590) |
| EKF | Vizsgált nagy sebességű változat | A négyállapotú változatban a kovarianciamátrix és a Kálmán-erősítés ciklusonkénti frissítése többletszámítást igényel. | [[74]](https://doi.org/10.1109/41.744410), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927) |
| Hagyományos és teljesrendű SMO | Vizsgált SMO-változatok | A hagyományos változatnál kapcsolási rezgés és szűrési késés, a teljesrendűnél nagyobb számítási igény és szöghiba jelentkezett. | [[75]](https://doi.org/10.1109/41.184818), [[119]](https://doi.org/10.3390/en13246511), [[14]](https://doi.org/10.1109/TIE.2019.2952824) |
| Super-Twisting SMO és $2\theta$-PLL | Kiinduló SMO-ág | A simított másodrendű korrekció mérsékelte a rezgést, a kétszeres szögű detektor pedig irányváltáskor is stabil maradt. | [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), [[78]](https://doi.org/10.1109/41.824128) |
| Négyszöghullámú HFI ($\hat d$-tengely, $2{,}5\ \text{kHz}$) | Kiinduló HFI-ág | A négy-/hatütemes vivő és a hárommintás demoduláció külön aluláteresztő szűrő nélkül adta a hibajelet. | [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[80]](https://doi.org/10.1109/TPEL.2016.2569418), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) |
| Fluxustáblás HFI | A dolgozat saját HFI-ága | Utólagos szögtábla helyett közvetlen áramválasz-előrejelzés a teljes $\mathbf L_{dq}$ mátrixból és a 6. felharmonikusból (5.3. alfejezet). | [[92]](https://doi.org/10.1109/TEC.2021.3093361), [[98]](https://doi.org/10.1109/TPEL.2021.3084558) |
| Fluxustáblás SMO | A dolgozat saját SMO-ága | Redukált EEMF-modell helyett szögátlagolt fluxus- és induktivitástáblát használó megfigyelő holtidő-kompenzált feszültségbemenettel és rögzített összevont modell-ellenállással (5.4. alfejezet). | [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[103]](https://doi.org/10.1109/VSS.2018.8460395) |
| Hibrid koordinátor | A dolgozat saját állapotgépe | Időalapú áttűnés helyett minőségkapuzott állapotátadás és előtöltés (5.5. alfejezet). | [[86]](https://doi.org/10.3390/electronics11223747), [[96]](https://doi.org/10.1109/TPEL.2022.3151769) |

1. **Első kis sebességű próbálkozás (állórészi $\alpha$ tengelyen pulzáló szinuszos HFI):** A fejlesztés első lépéseként az állórészi $\alpha$ tengely mentén injektált, $800\ \text{Hz}$-es szinuszos feszültséget ($v_{\alpha h}=U_h\cos\omega_h t$, $v_{\beta h}=0$) vizsgálták [[115]](https://doi.org/10.1109/TIA.2013.2293000). A nagyfrekvenciás áramválasz amplitúdója a rotorhelyzet kétszeresével ($2\theta_e$) változott, az $\alpha$-komponensben azonban a hasznos szalienciajelre egy nagy, pozíciótól független átlagos összetevő is rárakódott. A $2\cos\omega_h t$ vivővel végzett szinkron demoduláció után ezt az eltolást külön, nagy időállandójú aluláteresztő szűrővel (LPF) kellett leválasztani a PLL előtt, a mágneses polaritást pedig kis $\hat d$-irányú egyenáram-impulzus hatására fellépő amplitúdóváltozás jelölte ki [[115]](https://doi.org/10.1109/TIA.2013.2293000). A két egymás utáni szűrés $\approx 57\ \text{Hz}$-re szűkítette a PLL sávszélességét, a $800\ \text{Hz}$-es vivő pedig csak $\approx 100\ \text{min}^{-1}$-ig (a $2040\ \text{min}^{-1}$-es csúcsteljesítmény-fordulatszám $\approx 5\%$-áig, illetve az $1245\ \text{min}^{-1}$-es névleges fordulatszám $\approx 8\%$-áig) biztosított tiszta frekvenciaszétválasztást. Próbapadon ($0\ \text{N}\,\text{m}$ és $\pm 6\ \text{N}\,\text{m}$, $\pm 100\ \text{min}^{-1}$) a becslés $\pm 0{,}5\ \text{rad}$ ($\approx\pm 28{,}6^\circ$) szöghibát és terhelésfüggő eltolódást, $1\ \text{N}\,\text{m}$-es és $3\ \text{N}\,\text{m}$-es nyomatéklépcsőknél pedig $-0{,}4\ldots+0{,}2\ \text{rad}$, illetve $-0{,}5\ldots+0{,}25\ \text{rad}$ tranziens kilengést mutatott, így a módszer dinamikája nem bizonyult elegendőnek.
2. **A nagy sebességű megfigyelőcsalád kiválasztása:** A közepes és nagy fordulatszámú tartományhoz a négy fő állapotmegfigyelő (MRAS, Luenberger-megfigyelő, EKF és SMO) felépítését és szakirodalmi összehasonlító eredményeit kellett mérlegelni [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927). Az MRAS két párhuzamos modellje és PI-adaptációja kevés számítást igényel, de a rögzített referenciamodell miatt érzékeny a motorparaméterek változására [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136). A Luenberger-megfigyelő gyors követéséhez nagy értéket kell választani az állandó $K$ erősítésnek. Emiatt a mérési zaj is erősebben jelentkezik a becslésben [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441). Az EKF a folyamat- és a mérési zaj kovarianciáját is figyelembe veszi [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927), ám a vizsgált négyállapotú felépítésben minden ciklusban frissíteni kell a kovarianciamátrixot és a Kálmán-erősítést [[74]](https://doi.org/10.1109/41.744410). A $100\ \mu\text{s}$-os ciklusidő mellett ezért az egyszerűbb felépítésű SMO-ra esett a választás, amely a becsült és a mért áram eltéréséből állítja elő az indukált feszültség becslését [[75]](https://doi.org/10.1109/41.184818).
3. **Az SMO-topológia és az irányváltás-tűrő PLL kiválasztása:** A következő lépésben három SMO-változat, vagyis a hagyományos (CSMO) [[75]](https://doi.org/10.1109/41.184818), a teljesrendű (FOSMO) [[119]](https://doi.org/10.3390/en13246511) és a másodrendű Super-Twisting (STA-SMO) [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), valamint két kapcsolófüggvény ($\operatorname{sgn}$ és szigmoid) és három PLL (normálatlan alap PLL, $\mathbf e/\|\mathbf e\|$ normált PLL és kétszeres szögű $2\theta$-PLL [[118]](https://doi.org/10.3390/en12071225)) zárt hurkú összevetése következett $200\ldots 2000\ \text{min}^{-1}$ között, szimulációban és próbapadon. Üresjáratban ($0\ \text{N}\,\text{m}$) a CSMO normálatlan PLL-lel mindkét környezetben $\pm 0{,}5\ \text{rad}$ hibát adott, normált PLL-lel a hiba szimulációban $\pm 0{,}05\ \text{rad}$-ra, próbapadon $+0{,}25\ \text{rad}$-ra csökkent, forgásirány-váltáskor azonban az indukált feszültség előjelváltása $180^\circ$-os fázisugrást okozott [[118]](https://doi.org/10.3390/en12071225). A FOSMO nagyobb számítási igény mellett is $+0{,}07\ \text{rad}$ (szimuláció), illetve $+0{,}27\ \text{rad}$ (próbapad) hibát mutatott. A legjobb eredményt a szigmoiddal simított STA-SMO és a kétszeres szögű ($2\theta$) PLL párosítása [[118]](https://doi.org/10.3390/en12071225) adta: szimulációban $+0{,}03\ \text{rad}$, próbapadon $+0{,}09\ \text{rad}$ állandósult hibával, kapcsolási rezgés nélkül és negatív fordulatszámon is stabil irányváltással működött. $1000\ \text{min}^{-1}$-en, $0\to 20\ \text{N}\,\text{m}$ terhelésrámpán azonban állandó induktivitású szimulált motornál $+0{,}28\ \text{rad}$ ($\approx 16^\circ$), telítődő (keresőtáblás) motornál pedig szimulációban $+0{,}86\ldots+0{,}88\ \text{rad}$ ($\approx 50^\circ$), próbapadon $+0{,}80\ \text{rad}$ (CSMO-nál $+1{,}1\ \text{rad}$, FOSMO-nál $+0{,}83\ \text{rad}$) szöghiba jelent meg, amely utólagos induktivitás-kompenzációval is $+0{,}60\ \text{rad}$ (szimuláció), illetve $+0{,}50\ \text{rad}$ (próbapad) maradt.
4. **Áttérés a $\hat d$-tengelyű négyszöghullámú HFI-re, PI-PLL sebességképzés és hibrid átváltás:** Az $\alpha$-tengelyű szinuszos HFI szűrőkésleltetésének és sebességkorlátjának feloldására a fejlesztés a $10\ \text{kHz}$-es szabályozási ciklussal szinkron, becsült $\hat d$-tengelyű négyszöghullámú injektálásra tért át, kezdetben kétütemes ($+U_{\mathrm{inj}}/-U_{\mathrm{inj}}$) impulzusokkal [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $180^\circ$-os polaritás-kétértelműséget a $\pm U_d$ csúcsáram-összevetés oldotta fel [[73]](https://doi.org/10.1109/TIA.2004.840978), a sebességképzéshez mindkét ágban zárt hurkú PI-PLL sebességmegfigyelő készült [[78]](https://doi.org/10.1109/41.824128), valamint megvalósult a sebességhiszterézises átváltás [[86]](https://doi.org/10.3390/electronics11223747).
5. **Négy-/hatütemes vivő, hárommintás alapáram-kioltás és az induktivitásmérés tanulságai:** A kétütemes ($5\ \text{kHz}$-es) vivő éles akusztikai csúcsa és az alapáram-növekmény általi elnyomás miatt a kiinduló eljárás négyütemes ($(+,+,-,-)$, $2{,}5\ \text{kHz}$-es) alapperiódusra és hárommintás demodulációra [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) tért át, $50\%\text{–}50\%$ arányban váltogatható négy- és hatütemes akusztikai szekvenciával [[80]](https://doi.org/10.1109/TPEL.2016.2569418). A motor differenciális induktivitásmérése ($5\ \text{min}^{-1}$, $0\ldots 7{,}5\ \text{N}\,\text{m}$) megmutatta a 2., 4. és 6. rendű térbeli felharmonikusokat és a kereszttelítődés okozta főtengely-elfordulást, utóbbit a kiinduló konfiguráció (F-7. táblázat) utólagos $\varphi_\Delta$ szögtáblával korrigálta.

**F-7. táblázat: A kiinduló konfiguráció fő beállításai.**

| Rész | Beállítás |
|:---|:---|
| Gyors ciklus, HFI-hordozó | $T_s=100\ \mu\text{s}$, $(+,+,-,-)$ sorozat, $2{,}5\ \text{kHz}$ |
| HFI-amplitúdó | $U_{\mathrm{inj}}^{*}=2\ \text{V}$ |
| HFI fáziszárt hurok (PLL) | Arányos erősítés: $K_{P,H}=350\ \text{rad/s}$, integráló erősítés: $K_{I,H}=2\cdot10^5\ \text{rad/s}^2$ (üresjáratban $\omega_{n,H}\approx298\ \text{rad/s}$, $\zeta_H\approx0{,}26$) |
| SMO-modell | Munkapontfüggő $L_d^r,L_q^r$ ($L_{dd},L_{qq}$ táblából, $L_{dq}=0$), állandó ellenállás: $R_s^r=3{,}75\ \text{m}\Omega$ |
| SMO-korrekció | Gyökös erősítés: $K_1=10\ \text{V}/\sqrt{\text{A}}$, integráló erősítés: $K_2=10^4\ldots2\cdot10^5\ \text{V/s}$ ($400\ldots4000\ \text{min}^{-1}$ között), szigmoid-meredekség: $k_s=0{,}001\ \text{A}^{-1}$ |
| SMO fáziszárt hurok (PLL) | Arányos erősítés: $K_{P,S}=502\ \text{rad/s}$, integráló erősítés: $K_{I,S}\approx6{,}3\cdot10^4\ \text{rad/s}^2$ ($\omega_{n,S}\approx251\ \text{rad/s}$, $\zeta_S\approx1{,}0$) |
| Átváltás | $350/450\ \text{min}^{-1}$ hiszterézis, $50$ ütemes ($5\ \text{ms}$-os) áttűnés |

**A kiinduló HFI-ág köztes levezetése.** A 4.4. alfejezetben bevezetett (4.2) hárommintás demodulátor mintavételi időzítését az F-5. ábra szemlélteti.

![F-5. ábra: Négyszöghullámú injektálási parancs és hárommintás demoduláció](<../abrak/figures/chapter7/fig_7_2_hfi_timing.png>)

*F-5. ábra: A négyszöghullámú feszültségparancs, az áramválasz három mintavételi helye és a hozzájuk tartozó demodulációs súlyok.*

Egyetlen $T_s$ ciklus alatt a $j$-edik mintaköz nagyfrekvenciás áramnövekménye $\delta\mathbf i_{j,h}\approx T_s\mathbf L_{\alpha\beta}^{-1}\mathbf u_{\alpha\beta,h}$. Mivel a gerjesztés a $\hat\theta_H$ szögű becsült $\hat d$ tengely irányába mutat, $\bar s_j\in\{+1,-1\}$ előjellel és $U_{\mathrm{inj}}$ amplitúdóval, a (4.2) három mintaközére behelyettesítve adódik a demodulált nagyfrekvenciás válasz:

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\kappa_HT_sU_{\mathrm{inj}}
\mathbf L_{\alpha\beta}^{-1}
\begin{bmatrix}\cos\hat\theta_H\\\sin\hat\theta_H\end{bmatrix},
\qquad
\kappa_H=\bar s_0-\frac12(\bar s_1+\bar s_2).
\tag{F.24}
$$

Késleltetés nélkül az $(\bar s_0,\bar s_1,\bar s_2)=(+1,+1,-1)$ előjelekből $\kappa_H=+1$, egy ciklusnyi digitális és PWM-késleltetésnél viszont $(\bar s_0,\bar s_1,\bar s_2)=(-1,+1,+1)$, ami $\kappa_H=-2$ szorzót és előjelváltást eredményez [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246). Az (F.24) választ $\mathbf P^T(\hat\theta_H)$-val a becsült $\hat d\hat q$ rendszerbe forgatva és a $\mathbf P^T(\hat\theta_H)\mathbf P(\theta_e)=\mathbf P(\tilde\theta_H)$ azonosságot felhasználva ($\tilde\theta_H=\theta_e-\hat\theta_H$), diagonális $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$ modellben a (2.11) szerinti $L_\Sigma=(L_d+L_q)/2$ és $L_\Delta=(L_d-L_q)/2$ jelöléssel adódik a becsült rendszerbeli áramválasz [[71]](https://doi.org/10.1109/TIA.2011.2126552), amelyből normálással a (4.3) hibajel következik:

$$
\Delta\mathbf i_{\hat d\hat q}
\approx\frac{\kappa_HT_sU_{\mathrm{inj}}}{L_dL_q}
\begin{bmatrix}
L_\Sigma-L_\Delta\cos(2\tilde\theta_H)\\
-L_\Delta\sin(2\tilde\theta_H)
\end{bmatrix}.
\tag{F.25}
$$

**A kiinduló EEMF-SMO és az átváltás köztes egyenletei.** A 4.5. alfejezet kiinduló SMO-ága a (2.5) forgó $dq$ feszültségegyenletnek a (2.7) lineáris, kereszttelítődést és térbeli felharmonikusokat elhanyagoló alakjából ($\partial\boldsymbol\lambda_{dq}/\partial\theta_e=\mathbf 0$, $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$) indul ki:

$$
\begin{bmatrix}u_d\\u_q\end{bmatrix}
=R_s\begin{bmatrix}i_d\\i_q\end{bmatrix}
+\begin{bmatrix}L_d&0\\0&L_q\end{bmatrix}
\begin{bmatrix}\dot i_d\\\dot i_q\end{bmatrix}
+\omega_e\begin{bmatrix}-L_q i_q\\L_d i_d+\Psi_{\mathrm{PM}}\end{bmatrix}.
\tag{F.26}
$$

A kiterjesztett indukált feszültségmodell (EEMF) [[22]](https://doi.org/10.1109/TIE.2003.809391) mindkét áramderivált együtthatójaként $L_d$-t használja az $\omega_e L_d i_d=\omega_e L_q i_d+\omega_e(L_d-L_q)i_d$ és $L_q\dot i_q=L_d\dot i_q-(L_d-L_q)\dot i_q$ felbontással:

$$
\begin{gathered}
\begin{bmatrix}u_d\\u_q\end{bmatrix}
=\begin{bmatrix}R_s&-\omega_e L_q\\\omega_e L_q&R_s\end{bmatrix}
\begin{bmatrix}i_d\\i_q\end{bmatrix}
+L_d\begin{bmatrix}\dot i_d\\\dot i_q\end{bmatrix}
+\begin{bmatrix}0\\E_{\mathrm{ext}}\end{bmatrix},\\
E_{\mathrm{ext}}=\omega_e\bigl[\Psi_{\mathrm{PM}}+(L_d-L_q)i_d\bigr]-(L_d-L_q)\dot i_q.
\end{gathered}
\tag{F.27}
$$

Az állórészi rendszerre áttérve ($\mathbf P(\theta_e)\dot{\mathbf i}_{dq}=\dot{\mathbf i}_{\alpha\beta}-\omega_e\mathbf J\mathbf i_{\alpha\beta}$) a $q$-irányú $E_{\mathrm{ext}}$ a helyzetinformációt hordozó $\mathbf e_{\alpha\beta}$ vektorrá alakul [[22]](https://doi.org/10.1109/TIE.2003.809391), amelyre a (4.6) megfigyelő épül:

$$
\begin{gathered}
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}
+L_d\dot{\mathbf i}_{\alpha\beta}
-\omega_e(L_d-L_q)\mathbf J\mathbf i_{\alpha\beta}
+\mathbf e_{\alpha\beta},\\
\mathbf e_{\alpha\beta}=\mathbf P(\theta_e)
\begin{bmatrix}0\\E_{\mathrm{ext}}\end{bmatrix}
=E_{\mathrm{ext}}
\begin{bmatrix}-\sin\theta_e\\\cos\theta_e\end{bmatrix}.
\end{gathered}
\tag{F.28}
$$

A megfigyelt feszültségvektort normálva ($\mathbf e^n=\hat{\mathbf e}_{\alpha\beta}/\|\hat{\mathbf e}_{\alpha\beta}\|$), a hagyományos PLL hibajele [[78]](https://doi.org/10.1109/41.824128):

$$
\varepsilon_S
=-e_\alpha^n\cos\hat\theta_{\mathrm{PLL}}
-e_\beta^n\sin\hat\theta_{\mathrm{PLL}}
=\sin(\theta_e-\hat\theta_{\mathrm{PLL}})
\approx\theta_e-\hat\theta_{\mathrm{PLL}},
\tag{F.29}
$$

amely negatív fordulatszámon előjelet váltana, ezért a kiinduló kód a kétszeres szögű, $\varepsilon_S=\tfrac12\sin[2(\theta_e-\hat\theta_{\mathrm{PLL}})]$ detektort alkalmazza [[118]](https://doi.org/10.3390/en12071225).

A 4.6. alfejezetben ismertetett hiszterézises átváltás során a $w\in[0;1]$ súlyozás a $[-\pi;\pi)$ tartományba visszahajtó $W_\pi(\cdot)$ operátorral képezi a rövidebb köríven értelmezett kimeneti szöget és a HFI $\to$ SMO felváltás indulásakor az (F.27)–(F.28) szerinti állandósult indukált feszültséggel tölti elő az SMO integrátorát:

$$
\Delta\theta_{HS}=W_\pi
(\hat\theta_{H,\mathrm{out}}-\hat\theta_S),
\qquad
\hat\theta_M=W
(\hat\theta_S+w\Delta\theta_{HS}),
\tag{F.30}
$$

$$
\hat{\mathbf e}_{\alpha\beta}=\mathbf z
=\hat\omega_H(\lambda_d-L_q^ci_d)
\begin{bmatrix}-\sin\hat\theta_{H,\mathrm{out}}\\
\cos\hat\theta_{H,\mathrm{out}}\end{bmatrix}.
\tag{F.31}
$$

### F.3.5. Keresőtáblák ellenőrzése, kalibráció és cikluslépések

Az alfejezet az 5. fejezetben bevezetett teljes fluxustérképes helyzetbecslő keresőtábláinak numerikus ellenőrzését, a beágyazott kalibrációs állandókat (F-8. táblázat), a $100\ \mu\text{s}$-os megszakítási ciklus végrehajtási sorrendjét (F-9. táblázat) és a kiinduló eljárás korlátaira adott tizenkét tervezési választ (F-10. táblázat) foglalja össze.

**A kalibrált differenciális induktivitástábla numerikus ellenőrzése.** A tárolt átlagos és hatodik rendű differenciális induktivitástáblák bilineáris interpolációját a teljes táblatartomány rácspontjain és cellafelező koordinátáin, $35\times 53$ árampáron és $5^\circ$-os lépéssel $72$ villamos szögön, összesen $133\,560$ mátrixon ellenőrizték. A legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$, a szimmetrikus rész legkisebb sajátértéke pedig $\lambda_{\min}=8{,}46\ \mu\text{H}>0$ volt. A pozitivitás így az adott táblaváltozat valamennyi ellenőrzött pontjára igazolt. A folytonos tartomány egészére vonatkozó állításhoz külön analitikus bizonyítás kellene.

**F-8. táblázat: A továbbfejlesztett helyzetbecslő fő kalibrációs paraméterei.**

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
| **SMO** | Áramderivált-csillapítás | $\gamma_{\mathrm{SMO}}$ | $0{,}25$ | Forgórendszerbeli áramderivált súlyozása az (5.17)–(5.18) feszültségmodellben |
| **SMO** | Áramhiba-határréteg | $\varepsilon$ | $8{,}3\ \text{A}$ | Az implicit Super-Twisting simított határréteg-szélessége |
| **SMO** | Super-Twisting erősítések | $K_1$, $K_2$ | $4{,}4\ \text{V}/\sqrt{\text{A}}$, $41\,441\ \text{V/s}$ | Super-Twisting gyökös és integrális erősítések |
| **SMO** | Detektorlépés | $\delta_s$ | $0{,}33^\circ$ | Véges differenciás keresőtáblás feszültségérzékenység lépésköze ($\|\mathbf s\|>0{,}1\ \text{V/rad}$) |
| **SMO** | Arányos és integrális PLL-erősítés | $K_{P,\mathrm{S}}$, $K_{I,\mathrm{S}}$ | $209\ \text{s}^{-1}$, $55\,674\ \text{s}^{-2}$ | Nagy sebességű PI-PLL erősítések ($\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$, mechanikai fordulatszámban $6000\ \text{min}^{-1}$) |
| **Koordinátor** | Helyreállítási áramhatár | $I_{\mathrm{rec,max}}$, $i_{d,\mathrm{rec,min}}$ | $280$ / $-205\ \text{A}$ | A véglegesített mérés áramvédelmi küszöbei (korábbi: $250 / -185\ \text{A}$, illetve $265 / -195\ \text{A}$) |

**F-9. táblázat: A $100\ \mu\text{s}$-os gyors megszakítási ciklus végrehajtási sorrendje.**

| # | Eljárás | Tekercs | Művelet és adatkapcsolat |
|:---:|:---|:---:|:---|
| **1.** | Mérési adatok beolvasása | Közös | Ciklusfrissítési jelző törlése, fázisáramok és 1 referencia-szögminta beolvasása ($>500\ \text{min}^{-1}$ felett a második szinkron soros szögolvasás elmarad) |
| **2.** | Cikluskezdeti pillanatkép | Első | Belépéskor alaphelyzetbe állítás $(0\ \text{rad}, 0\ \text{rad/s})$-ra, majd a szög, a sebesség és a nyomatékengedély rögzítése mindkét tekercsrendszer számára |
| **3.** | Szögadatok előállítása | Első | Az előző ciklus végén előállított $\theta_{H1}$ és a hozzá tartozó $\sin/\cos$ értékek átvétele a mezőorientált szabályozáshoz |
| **4.** | Megfigyelőfrissítés | Első | Áramtár léptetése, az aktív becslő számítása és az inaktív ág előtöltése, majd az állapotgép és a $\Delta\theta_{\mathrm{diag}}$ frissítése |
| **5.** | Áramszűrés és áramszabályozás | Első | Kétpontos FIR vivőkioltás ($\mathbf i_{\mathrm{clean}}$), $dq$ PI-szabályozás és előrecsatolás. A pólusmegerősítés lezárásáig $\mathbf i_{\mathrm{ref}}=\mathbf 0,\ \omega_{\mathrm{ctrl}}=0$ |
| **6.** | Közvetlen $\alpha\beta$ injektálás és moduláció | Első | Inverz Park-transzformáció után a vivő és a $\pm\hat d$ pólusimpulzus közvetlen hozzáadása az $\alpha\beta$ feszültséghez, mentés az $\mathbf u_0$ tárba, majd SVPWM holtidő-kompenzációval |
| **7.** | Követő tekercsrendszer szabályozása | Második | A közös pillanatképből képzett $\theta_{H2}$, saját áramtár és szinkronizált, elforgatott $\alpha\beta$ vivőlépés használata, külön megfigyelőhívás nélkül |

**F-10. táblázat: Tervezési válaszok a kiinduló helyzetbecslő korlátaira.**

| # | Ág | A kiinduló eljárás korlátja | A továbbfejlesztett teljes fluxustérképes architektúra megoldása | Egyenlet / Alfejezet |
|:---:|:---:|:---|:---|:---:|
| **1.** | HFI | $k_H=1-L_{dd}/L_{qq}$ eltűnik vagy előjelet vált nagy terhelésen | Teljes $2\times 2$-es $\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq})$ mátrixos 3-intervallumos áramválasz-predikció két szögjelöltre ($\theta_0\pm 5^\circ$) és skálafüggetlen LS-illesztés | (5.12), (5.13), (F.40)–(F.41), 5.3.2–5.3.3. |
| **2.** | HFI | Téves zárás izotróp tartományban ($\rho_L\to 0$) | Explicit irány-érzékenységi mérték ($S$), kapuzás ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$) és szűrt érzékenységi hiszterézis | (5.13), (5.14), (F.42), 5.3.3. |
| **3.** | HFI | Maradó szöghiba kereszttelítődés és horony-felharmonikusok miatt | Súlyozott kereszttag-korrekcióval és nagyfrekvenciás elforgatással kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ + közös középponti áramú és középszögű 6. felharmonikus közvetlenül a prediktorban | (5.3), (5.4), (F.35)–(F.37), 5.1.2–5.1.3. |
| **4.** | HFI | $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése, $52\ \text{ms}$-os zavarérzékeny impulzusteszt | Kezdeti $\pm 45^\circ$-os $q$-tengelyi nyeregpont-kiléptetés, behúzás végi integrátor-nullázás, szinkronizált 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ impulzus, nyomatékzár és fésűszűrt energia-aszimmetria ($\eta_{\mathrm{pol}}$) | (5.10), (5.15), (5.16), (F.44), 5.3.1, 5.3.4–5.3.5. |
| **5.** | SMO | A differenciális $L_{dd},L_{qq}$ értékek behelyettesítése konstans induktivitású EEMF-egyenletbe | Középponti, teljes fluxustérképes nem ohmos feszültségmodell $\mathbf v(\theta_c)$ ($0{,}25$-ös forgórendszerbeli $\dot{\mathbf i}_{dq}$ csillapítással) és az $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}=\mathbf P\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T$ álló rendszerű induktivitásmátrix | (5.17)–(5.18), 5.4.1. |
| **6.** | SMO | Az $\mathbf e$ és az aktív fluxus iránya eltér, külön $\vartheta_{\mathrm{flux}}$ táblakorrekció | A megfigyelt $\mathbf v_{\mathrm{obs}}$ közvetlen összevetése a $\mathbf v(\theta_c\pm 0{,}33^\circ)$ véges differenciás keresőtáblás fázisdetektorral | (5.23), 5.4.3. |
| **7.** | SMO | Állandó $R_s^r=3{,}75\ \text{m}\Omega$ miatti hőmérsékletfüggő feszültséghiba | A 3.2. alfejezetben azonosított eredő ellenálláshoz igazított $R_s=8{,}0\ \text{m}\Omega$ modell-ellenállás használata mindkét megfigyelőben (továbbfejlesztés: 7.8. alfejezet) | (5.12), (5.21), 5.3–5.4. |
| **8.** | SMO | SVPWM előtti feszültségparancs bemenet és mintavételi fázishiba | Közvetlen $\alpha\beta$ feszültséginjektálás és tárolás (MIL-ben SVPWM utáni kitöltésvisszaszámítás) és $w_u=0{,}568$ időbeli feszültség-súlyozás | (5.7)–(5.8), 5.2.3. |
| **9.** | SMO | Az $1/k_s=1000\ \text{A}$ simítási sáv és az explicit Euler-integrátor fázis-/amplitúdóhibája | LPF nélküli implicit trapéz-megfigyelő (0. lépés + $1\times$ Newton), normatartó Cayley-forgatású $\mathbf z_r$ integrátorral | (5.19)–(5.21), (5.22), (F.45), 5.4.2. |
| **10.** | Váltás | Minőségkapu nélküli, pusztán időzítőre épülő $5\ \text{ms}$-os áttűnés | 8-állapotú koordinátor, vivőmentes Cayley-előforgatású SMO-előtöltés, HFI→SMO átadási vivőkioltás, 8 ciklusos szűrő-inicializált előtöltés és $>30^\circ$ ugrásvédelem | (5.21), (5.25), (5.26), (F.46), 5.5.1–5.5.2. |
| **11.** | Váltás | Kevert szögből képzett sebességlökés és PI-szabályozó tranziens | Korlátozott PI-sebesség, kétpontos FIR vivőkioltás, dinamikus irányváltási PLL-erősítés és szabályozói koordinátakeret-váltás | (5.6), (5.15), (5.24), 5.2.2, 5.3.4. |
| **12.** | Ütem | A két tekercsrendszer és a kétszeres SMO-hívás időzítési kétértelműsége | A ciklus elején mindkét szabályozó ugyanazt az állapotot veszi át. Az első tekercsrendszerben számított, a második által követett szög és ágválasztás | (5.5), F-9. táblázat, 5.2.1. |

### F.3.6. A becslő pszeudokódja és a HFI-hurok egyenletei

A pszeudokód a koordinátor átmeneteit és a két becslőág ciklusonkénti műveleteit foglalja össze. A megszakítás hívási sorrendjét az F-9. táblázat, a küszöböket és erősítéseket az F-8. táblázat adja.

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
      nem megerősített polaritás vagy nem konvergált
        → Újrazárás
      |ω| ≥ ω_high (400 min⁻¹)
        és konvergált HFI → SMO-befogás / SMO-követés
    SMO-ágú állapot: |ω| < ω_low (300 min⁻¹)
      → Átváltási előtöltés (8 ciklus) → HFI-követés
    SMO-ugrás |Δθ| > 30°:
      elvetés, θ_pred visszaállítása:
      ha |ω| ≤ 1200 min⁻¹ → Újrazárás (7 ciklus HFI-előtöltés)
      ha |ω| > 1200 min⁻¹ → SMO_ELOTOLTES(), SMO-befogás
```

```
HFI_LEPES()
  // A_eff = 2,5 V, majd 5,0 V
  u_vivő = A_eff · s[k mod 4]
  ha a polaritás nem megerősített és a PLL behúzott:
    u_d = +1,75 V (k_pol = 0..3, 12..15)
    u_d = −1,75 V (k_pol = 4..11)           // 16 ciklus
  m = (i_0 − 3·i_1 + 3·i_2 − i_3) / 4
  θ_0 = W(θ_pred − 1,5·ω·T_s), θ± = θ_0 ± 5°
  p± = előrejelzés: átlagos LUT(i_dq,±)
       + közös H6(i_dq,0, 6θ_0)
  s±, J± = legkisebb négyzetes illesztés (m, p±)
  ha S ≤ S_min = 0,12 rad⁻¹: e = 0
  ha kezdeti behúzás és 0,5·(J− + J+) > 3,5·J_lock:
    θ ← W(θ ± 45°), v = 0, a = 0
    // q-tengelyi kiléptetés
  (θ, ω) = harmadrendű PLL (w_dyn irányváltási erősítéssel,
                           20 ciklus kapu)
  a 16 ciklusos pólusteszt végén:
    η_pol = (E_+d − E_−d) / (E_+d + E_−d)
    ha η_pol < −0,004·b: θ ← W(θ + π)
    egyébként a pólusirány marad
    pólus megerősítése, a nyomatékzár feloldása
```

```
SMO_LEPES()
  θ_c = W(θ + 0,5·ω·T_s), i_dq és 0,25-tel csillapított di_dq/dt
  χ = ω · T_s / 2
  z_r = (I − χJ)⁻¹ (I + χJ) z               // Cayley
  átadási cikluson:
    i_bar = 0,5·(i_0 + i_2)
    u_bar = 0,5·(u_1,2 + u_3,4)
  Δu = u_bar − (L/T_s)(i_bar − i_hat)
       − 0,5·R_s(i_bar + i_hat) − z_r
  (L/T_s + 0,5·R_s·I + K_2·T_s/ε·I) e_i^(0) = Δu
  // kezdőlépés
  [L/T_s + 0,5·R_s·I + diag(f')] (e_i − e_i^(0)) = maradék
  // 1× Newton
  z, v_obs frissítése, (θ, ω) = fázisdetektor (θ_c ± 0,33°)
                               + PI-PLL
```

A pszeudokód nem tartalmazza a hibakezelést, azt az 5.5.2. alfejezet írja le.

**A HFI hibajel normálása és a minőségi mutatók.** Az 5.3.3. alfejezet ($S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$) $e_{\mathrm H}$ hibajelét az $\alpha_q=0{,}05$ (mintegy $2\ \text{ms}$ időállandójú) elsőrendű szűrők egészítik ki az irányérzékenységre ($S_f$), a négyzetes hibára ($\overline{e_{\mathrm H}^2}$) és az illesztési költségátlagra ($\bar J$). A csúcskövető $S_*$ gyorsan követi a növekedést és lassan engedi vissza az érzékenységet, míg az amplitúdótényező $b=\operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,U_{\mathrm{inj}})$ ($U_{\mathrm{inj}}=5\ \text{V}$-nál $0{,}5$). A befogási küszöbnél a célhardver az $m_{\mathrm H}$ mutatót még $(qb)^2$-tel súlyozza, így a hibamutatóra vonatkozó befogási feltétel $m_{\mathrm H}(qb)^2<e_{\mathrm{lock}}^2$.

$$
\begin{aligned}
S_* &= \max\!\bigl(S,\; S_f+\alpha_q(S-S_f)\bigr),
\qquad
q = \min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S_*,S_{\mathrm{lim}})}\right),\\
e_p &= e_{\mathrm H}\min\!\left(1,\frac{S_{\mathrm{ref}}}{S_*}\right),
\qquad
m_{\mathrm H} = \overline{e_{\mathrm H}^2}\,q^2.
\end{aligned}
\tag{F.32}
$$

Az $S_{\mathrm{ref}}<S<S_{\mathrm{lim}}$ sávban $q\approx S_{\mathrm{ref}}/S$, így a befogásnál összehasonlított $qb\sqrt{m_{\mathrm H}}\approx b S_{\mathrm{ref}}^2|\tilde\theta_e|$ mutató kompenzálja a hibajel meredekségének érzékenységfüggését.

**Erősítésütemezés, telítésgátlás és publikált sebesség.** Az (5.15) harmadrendű fáziszárt hurok alapértékeit (F-8. táblázat) a $g$ érzékenységi szorzó skálázza, a befogó és követő értékek közötti $10\ \text{ms}$-os átmenetet pedig megerősített polaritás mellett, gyors irányváltáskor átmeneti erősítés- és gyorsuláskorlát-emelés ($w_{\mathrm{dyn}}$) egészíti ki. A $\xi_\omega$ sebességintegrátor korlátja $\pm\omega_{\mathrm{H,max}}=\pm 3\omega_{\mathrm{high}}=\pm 502{,}65\ \text{rad/s}$, az $a$ gyorsulásállapot alapkorlátja $a_{\max}=2000\ \text{rad/s}^2$. Mindkét integrátort közös feltételes telítésgátlás védi: a kimeneti sebesség telítésekor csak akkor frissülnek, ha a hibajel visszafelé hajtja a korlátról. A koordinátorhoz továbbított $\hat\omega_e^+$ sebességjel a teljes $K_P e_{\mathrm H}$ tag helyett csak egy kis csillapítású arányos tagot ($K_\omega e_p b$) ad a $\xi_\omega^+$ állapothoz.

$$
g = \operatorname{sat}_{[1;\,4]}\!\left[\left(\frac{S_{\mathrm{lim}}}{S_*}\right)^{\!2}\right],
\qquad
\hat\omega_e^+ = \operatorname{sat}_{\omega_{\mathrm{H,max}}}\!\bigl(\xi_\omega^+ + K_\omega e_p b\bigr).
\tag{F.33}
$$

**Az átlagos és a hatodik felharmonikus keresőtáblák előkészítő és kalibráló egyenletei.** A differenciális induktivitásmátrix invertálhatóságát a $|i_d|,|i_q|\le 350\ \text{A}$ tartományon belül a determináns alsó korlátja szavatolja:

$$
D=\det\mathbf L_{dq,\mathrm{obs}}=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{F.34}
$$

Az (5.3) szerinti szimmetrizált mátrix főiránya ($\theta_{\mathrm{p}}$), a két tagból álló $\alpha_{\mathrm{kal}}$ forgatási szög és az ebből számított, hasonlósági transzformációval kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ mátrix:

$$
\begin{gathered}
\theta_{\mathrm{p}}(\mathbf L)
=\frac{1}{2}\operatorname{atan2}\bigl(L_{dq}+L_{qd},\ L_{dd}-L_{qq}\bigr),\\
\alpha_{\mathrm{kal}}(i_d,i_q)
=\alpha_{\mathrm{kis}}\bigl(I_{\mathrm{mag}},i_q\bigr)
+\alpha_{\mathrm{nagy}}\bigl(I_{\mathrm{mag}},i_q\bigr),
\end{gathered}
\tag{F.35}
$$

$$
\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
=\mathbf P\bigl(\alpha_{\mathrm{kal}}\bigr)
\begin{bmatrix}
L_{dd,0} & \bar L_{dq,\mathrm{sym}}\\
\bar L_{dq,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf P^T\bigl(\alpha_{\mathrm{kal}}\bigr).
\tag{F.36}
$$

A hatodik rendű differenciális induktivitásjárulékok előforgatott tagjaiból ($\tilde{\mathbf H}_{A6},\tilde{\mathbf H}_{B6}$) a próbapadi maradék hullámokra illesztett amplitúdóskálázás ($g_6\in[0{,}65;1{,}20]$) és fáziseltolás ($\phi_6$, legfeljebb $-30^\circ$) alakítja ki az (5.4) táblatagjait [[121]](https://doi.org/10.1109/TIE.2014.2327590):

$$
\begin{gathered}
\mathbf H_{A6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\cos\phi_6-\tilde{\mathbf H}_{B6}\sin\phi_6\bigr),\\
\mathbf H_{B6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\sin\phi_6+\tilde{\mathbf H}_{B6}\cos\phi_6\bigr).
\end{gathered}
\tag{F.37}
$$

**A HFI-gerjesztés, a kétjelöltes predikció és az illesztési kapuzás részletei.** A négylépéses, óramutató járásával megegyező irányban forgó, $-2{,}5\ \text{kHz}$-es vivőfeszültség-vektor az egymást követő ciklusokban ($k\bmod 4 = 0,1,2,3$) [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552):

$$
\mathbf u_{\mathrm{HFI},k}=
\begin{bmatrix}
u_{\alpha,\mathrm{HFI},k}\\
u_{\beta,\mathrm{HFI},k}
\end{bmatrix}
\in
\left\{
\begin{bmatrix}0\\-U_{\mathrm{inj,eff}}\end{bmatrix},\ 
\begin{bmatrix}-U_{\mathrm{inj,eff}}\\0\end{bmatrix},\ 
\begin{bmatrix}0\\+U_{\mathrm{inj,eff}}\end{bmatrix},\ 
\begin{bmatrix}+U_{\mathrm{inj,eff}}\\0\end{bmatrix}
\right\},
\tag{F.38}
$$

ahol $U_{\mathrm{inj,eff}}=2{,}5\ \text{V}$ az indítási $k=0,1$ lépésekben, majd $U_{\mathrm{inj}}=5{,}0\ \text{V}$. A négymintás ablak felezőpontjához képzett $\theta_0$ középszög és a $\pm\delta$ jelöltszögek, valamint a háromintervallumos $\Delta\mathbf i_{\alpha\beta,m}$ válaszokból az (5.11) szűrővel egyenértékű súlyozással képzett $\mathbf p_\pm$ prediktált áramválasz [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[115]](https://doi.org/10.1109/TIA.2013.2293000):

$$
\begin{gathered}
\theta_0=W\bigl(\theta_{\mathrm{pred}}-1{,}5\,\hat\omega_e T_s\bigr),
\\
\theta_-=\theta_0-\delta,
\qquad
\theta_+=\theta_0+\delta,
\qquad
\delta=5{,}0^\circ,
\end{gathered}
\tag{F.39}
$$

$$
\mathbf p_\pm
=\frac{1}{4}\Delta\mathbf i_{\alpha\beta,3}
-\frac{1}{2}\Delta\mathbf i_{\alpha\beta,2}
+\frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}.
\tag{F.40}
$$

A négy vivőlépésen ($n\in\{0,1,2,3\}$) összegzett energia- és korrelációmennyiségek, a közös skálahibát kiejtő $s_\pm$ amplitúdótényező és a normált $J_\pm\in[0;0{,}5]$ irányhiba [[68]](https://doi.org/10.1007/978-0-387-40065-5_10):

$$
\begin{aligned}
M&=\sum_{n=0}^3\|\mathbf m_n\|^2,
\qquad
P_\pm=\sum_{n=0}^3\|\mathbf p_{\pm,n}\|^2,
\qquad
C_\pm=\sum_{n=0}^3\mathbf p_{\pm,n}^T\mathbf m_n,\\[4pt]
s_\pm&=\frac{C_\pm}{P_\pm},
\qquad
J_\pm=\frac{1}{2M}\sum_{n=0}^3\bigl\|\mathbf m_n-s_\pm\mathbf p_{\pm,n}\bigr\|^2
=\frac{M-s_\pm C_\pm}{2M}.
\end{aligned}
\tag{F.41}
$$

A szögkorrekció akkor engedélyezett, ha négy érvényes minta gyűlt össze, $s_\pm>0$, és az érzékenység meghaladja a kapuhatárt, míg az üzemmódváltáshoz a szűrt $\bar J$ és $m_{\mathrm H}$ mutatókat vizsgálja a hurok:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1},
\tag{F.42}
$$

$$
\bar J=\overline{\frac{J_-+J_+}{2}},
\qquad
m_{\mathrm H}=q^2\,\overline{e_{\mathrm H}^2}.
\tag{F.43}
$$

**A HFI-hurok kisjelű stabilitásvizsgálata és a pólusteszt energiaaránya.** Az (5.15) fáziszárt hurok telítésmentes, folytonos idejű közelítésében állandó $\omega_e$ és rögzített érzékenység mellett $e_{\mathrm H}\approx\kappa\tilde\theta_e$ ($\kappa=S^2\min(1,S_{\mathrm{lim}}/S)$), így a karakterisztikus polinom $s^3+K_P\kappa s^2+K_I\kappa s+K_A\kappa$, amely a Routh–Hurwitz-feltétel szerint $K_PK_I\kappa>K_A$ esetén stabil. Követő módban, irányváltási rásegítés nélkül a $\zeta=-\operatorname{Re}(s_{\mathrm{p}})/|s_{\mathrm{p}}|$ csillapítási tényező $S=0{,}70\ \text{rad}^{-1}$-nél ($g=1$) $\zeta\approx0{,}63$, az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) pedig $\zeta\approx0{,}21$ (F-6. ábra). Mivel a $0{,}35$ és $0{,}70\ \text{rad}^{-1}$ közötti sávban az (F.33) szerinti $g=(S_{\mathrm{lim}}/S)^2$ szorzó kompenzálja a $\kappa=S^2$ meredekségcsökkenést, a $g\kappa$ szorzat itt állandó marad, $0{,}35\ \text{rad}^{-1}$ alatt pedig a telítődő $g=4$ mellett csökken a csillapítás az (F.42) kapuhatárig.

![F-6. ábra: A HFI-hurok csillapítása az irányérzékenység függvényében](<../abrak/figures/chapter8/fig_8_3b_hfi_loop_dynamics.png>)

*F-6. ábra: A folytonos idejű kisjelű modell komplex póluspárjának csillapítása követő üzemmódban, irányváltási rásegítés nélkül. A szürke sávban a szögkorrekció inaktív. A nyitott pont a kapuhatár jobb oldali határértéke.*

A 16 ciklusos pólusteszt a 4–7. ($+d$) és a 12–15. ($-d$) minták fésűszűrt vivőenergiájából és a nulla áramra számított modellválaszból képzi az $E_{+d},E_{-d}$ arányokat és az $\eta_{\mathrm{pol}}$ aszimmetriamutatót [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131):

$$
\mathcal E(\mathbf x)=\frac{1}{2}\sum_{n=0}^1\bigl\|\mathbf x_n-\mathbf x_{n+2}\bigr\|^2,
\qquad
E=\frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})},
\qquad
\eta_{\mathrm{pol}}=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
\tag{F.44}
$$

**Az SMO Cayley-normatartása, kétlépéses implicit megoldója és előtöltése.** Az (5.20) Cayley-forgatási mátrix oszlopainak közös hossznégyzete $\bigl[(1-\chi^2)^2+(2\chi)^2\bigr]/(1+\chi^2)^2=1$, a mátrix két oszlopa pedig merőleges egymásra, így a lépés trigonometrikus függvényhívások nélkül is pontosan megőrzi a vektor hosszát, szemben a $4000\ \text{min}^{-1}$-en $+1{,}4\%$-os normanövekedést okozó explicit Euler-lépéssel (F-7. ábra) [[123]](https://doi.org/10.1109/TPEL.2010.2041256), [[124]](https://doi.org/10.1007/3-540-30666-8).

![F-7. ábra: A vektornorma változása egy forgatási lépés alatt](<../abrak/figures/chapter8/fig_8_4_cayley_norm.png>)

*F-7. ábra: A vektornorma számított relatív változása egy $100\ \mu\text{s}$-os forgatási lépés alatt, négy póluspár esetén.*

Az (5.21) nemlineáris implicit egyenlet megoldásához a szoftver rögzített műveletszámmal először a zérus hiba körüli lineáris meredekséggel ($\mathbf f(\mathbf e_i)\approx\frac{K_2 T_s}{\varepsilon}\mathbf e_i$) meghatározza az $\mathbf e_i^{(0)}$ kezdőbecslést, majd egyetlen Newton–Raphson-lépéssel pontosítja azt:

$$
\begin{gathered}
\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\frac{K_2 T_s}{\varepsilon}\mathbf I\right)\mathbf e_i^{(0)}=\Delta\mathbf u,\\[4pt]
\left[\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\operatorname{diag}\!\bigl(f'(e_{i,\alpha}^{(0)}),\ f'(e_{i,\beta}^{(0)})\bigr)\right]\bigl(\mathbf e_i-\mathbf e_i^{(0)}\bigr)=\\{} \Delta\mathbf u-\mathbf f\bigl(\mathbf e_i^{(0)}\bigr)\\
{}-\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I\right)\mathbf e_i^{(0)}.
\end{gathered}
\tag{F.45}
$$

HFI üzemmód alatt a koordinátor a legutóbbi négy minta átlagából, keresőtábla-hívás és Newton-lépés nélkül tölti elő az SMO állapotait, a négymintás ablak $1{,}5\,T_s$-os középponti késleltetését pedig a $\chi_{\mathrm{init}}=0{,}75\,\hat\omega_e^+ T_s$ fél szöggel végzett (5.20) Cayley-előforgatással kompenzálja:

$$
\begin{gathered}
\hat{\mathbf i}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j,
\\
\mathbf z=\bigl(\mathbf I-\chi_{\mathrm{init}}\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi_{\mathrm{init}}\mathbf J\bigr)\!\left(\frac{1}{4}\sum_{j=0}^3\mathbf u_j-R_s\hat{\mathbf i}\right),\\
\theta_{\mathrm{SMO}}=\hat\theta_e^+,
\\
\xi_{\omega,\mathrm{SMO}}=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\hat\omega_e^+).
\end{gathered}
\tag{F.46}
$$

## F.4. Kiegészítő szimulációs (MIL) eredmények

### F.4.1. Mérési adatutak és a kiinduló becslő kiegészítő vizsgálatai

A három MIL-motormodell mágneses leírását és adatforrásait az F-8. ábra, a közös fluxusállapotú modell áramrekonstrukcióját az F-9. ábra, a kis- és nagyfrekvenciás mérési adatutak eredetét pedig az F-10. ábra szemlélteti.

![A három motorreprezentáció elvi összevetése](<../abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

*F-8. ábra: A három MIL-motormodell mágneses leírása és adatforrásai.*

![A közös harmonikus fluxusmodell áramrekonstrukciója](<../abrak/figures/chapter9/fig_9_4_common_harmonic_flux_plant.png>)

*F-9. ábra: Áramrekonstrukció a közös fluxusállapotú motormodellben.*

![A kis- és nagyfrekvenciás mérési adatok eredete](<../abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

*F-10. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter adatútja.*

Az F-11. táblázat a kiinduló helyzetbecslő $111$ munkaponti és átváltási esetét, az F-12. táblázat az előzetes szimulációs próbákat sorolja fel. Az átváltási rámpák teljes profilra számított hibáját az F-11. ábra mutatja. Az F-13. ábra a terheletlen sebességrámpa átváltási ablakait mutatja. A nyolc üzemi profil idősorai az F-12. ábrán, összesített hibamutatóik az F-14. ábrán szerepelnek.

**F-11. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya.**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékreferencia |
|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ ($5$ érték) | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ ($9$ érték) |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ ($6$ érték) | A HFI-munkapontokkal azonos $9$ nyomatékérték |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, $2$ forgásirány, $2$ rámpameredekség ($50$ és $500\ \text{min}^{-1}/\text{s}$) | $3$ állandó nyomatékérték ($0$, $+20$, $-20\ \text{N}\,\text{m}$) |
| Öt kormányzási profil és három terhelési próba | A próbához tartozó fordulatszám-idősor | A próbához tartozó nyomatékreferencia-idősor |

**F-12. táblázat: A kiinduló helyzetbecslő előzetes MIL-próbáinak eredményei (6.5. alfejezet).** A HFI- és SMO-munkapontok értékelési ablaka $0{,}4\ldots0{,}5\ \text{s}$, az átváltási rámpáé $0\ldots2{,}2\ \text{s}$. A gondolatjel a nem közölt értékeket jelöli.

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

*F-11. ábra: Az átváltási rámpák teljes profilra számított villamos RMS-szöghibája a rámpameredekség és a visszacsatolás módja szerint. A szürke cella numerikus leállást jelöl.*

![A nyolc üzemi profil fordulatszám-, nyomaték- és szöghibagörbéi nyílt és zárt hurokban](<../abrak/figures/chapter9/fig_9_operating_profile_timeseries.png>){width=100%}

*F-12. ábra: A kiinduló becslő nyolc üzemi profiljának tényleges fordulatszáma, össznyomatéka és villamos szöghibája. Egy sor három paneljén az időskála közös, a függőleges skálák próbánként eltérnek. A szöghiba a $[-180^\circ;180^\circ)$ tartományban látható. A görbék a kiinduló becslő szimulációs eredményeiből származnak. A terhelt átváltás zárt hurkú futása $7{,}13\ \text{s}$-nál leállt, erről nincs mentett idődiagram.*

![A kiinduló helyzetbecslő nyílt és zárt hurkú átváltása gyorsításkor és lassításkor](<../abrak/figures/chapter9/pilot/pilot_hybrid_handover_open_closed.png>)

*F-13. ábra: A terheletlen sebességrámpa átváltási időablakai a kiinduló helyzetbecslő nyílt és zárt hurkú futásában.*

![A nyolc üzemi profil villamos szög- és nyomatékkövetési hibája](<../abrak/figures/chapter9/fig_9_operating_profiles_matrix.png>)

*F-14. ábra: A végigfutott MIL-próbák teljes időtartamára számított villamos RMS-szöghiba és nyomatékkövetési RMS-hiba. Az időoszlop a profilok tervezett időtartamát adja meg. A szürke cellák numerikus leállást jelölnek.*

### F.4.2. Kezdőszögvizsgálat és kilencpontos HFI-profil

Az alapváltozat $16$ kezdeti villamos szögön vizsgálta az indulást: $0^\circ\ldots330^\circ$ között $30^\circ$-onként, továbbá $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szögnél. A becslő kezdőszöge minden futásban $0^\circ$ volt, a szimulátor pedig $0{,}1^\circ$ tűréssel ellenőrizte a beállított rotorpozíciót. A motor felharmonikus fluxustagokat, a becslő átlagos fluxustáblákat használt, hozzáadott áramzaj nélkül. A terheletlen indulás az alapváltozattal $9/16$ szögön sikerült (6-6. ábra).

A rövid javított profil a hét sikertelen szögön, négy kontrollszögön ($0^\circ$, $45^\circ$, $270^\circ$, $300^\circ$) és egy kiegészítő szögön ($135^\circ$) futott, és mind a $12$ indulás sikerült. A teljes, $1{,}6\ \text{s}$-os javított profil a hét sikertelen szöget és a $0^\circ$, $45^\circ$, $270^\circ$ kontrollt vizsgálta: mind a tíz esetben sikerült az indulás és pozitív volt a fizikai átlagnyomaték a terhelt lépcsőn. A $20\ \text{N}\,\text{m}$-es kéréshez képest négy szögön ($45^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) és a $60^\circ$-os alapfutásban $21{,}52\ldots 21{,}92\ \text{N}\,\text{m}$-es átlagnyomaték adódott $<0{,}7^\circ$-os szöghiba mellett, ami a nemlineáris, szögfüggő fluxustérkép és a referenciagenerátor eltéréséből ered (F-15. ábra).

![A pólusmegerősítés ideje, a szöghiba és az átlagnyomaték a kezdeti rotorszög függvényében](<../abrak/figures/chapter9/fig_9_initial_angle_diagnostics.png>)

*F-15. ábra: Az alapfutások és a javított teljes profil HFI-indulási mutatói az első tekercsrendszeren.*

**Az ellentétes pólusú költségellenőrzés nélküli ablációs vizsgálat.** A 6.6.2. alfejezet MIL-jelöltjének $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ költségellenőrzését külön ablációs sorozat vizsgálta (F-16. ábra és F-13. táblázat). Költségellenőrzés nélkül hét kezdőszögön a becslés a fordított pólus közelében maradt ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba), és a szűrt költség ($0{,}0059\ldots 0{,}53$) nem csökkent a $0{,}005$-ös zárolási küszöb alá. Három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) a hiba a motor átlagos fluxustábláival ($161{,}0^\circ\ldots 175{,}8^\circ$ legnagyobb hibával) és $0{,}1\ \text{A}$ áramzajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennmaradt, a becslőt a valós szögről indítva viszont a $90^\circ$-os és $180^\circ$-os eset hibátlanul beállt ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít, így mind a hét sikertelen kezdőszögön teljesül a szögkövetési és pólusmegerősítési feltétel.

![Állóhelyzeti indulás jelei](<../abrak/figures/chapter9/fig_9_21b_startup_failure_signals.png>){width=95%}

*F-16. ábra: Az állóhelyzeti HFI-indulás első $60\ \text{ms}$-a pólus-helyreállítás és hozzáadott áramzaj nélkül. A $270^\circ$-os indulás sikeres. $90^\circ$-nál a fordított pólus fennmarad, $105^\circ$-nál ismétlődő újrairányítás következik be. A zárolási küszöb $0{,}005$.*

**F-13. táblázat: A hét kritikus kezdőszög és a $270^\circ$-os kontroll az alapváltozatban és a továbbfejlesztett indulási pólus-helyreállítással (névleges táblák, hozzáadott áramzaj nélkül). Az újrairányítás előtti és utáni szög a $3\ \text{ms}$-nál rögzített HFI-becslés. A javított változat szöghibája a $0{,}6\ \text{s}$-os indulási profil, az átlagnyomaték a teljes $1{,}6\ \text{s}$-os profil $20\ \text{N}\,\text{m}$-es szakaszának értéke.**

| Kezdőszög [°] | Alapváltozat: szög az újrairányítás előtt → után [°] | Alapváltozat: átlagnyomaték [N m] | Javított változat: szög az újrairányítás előtt → után [°] | Javított változat: legnagyobb szöghiba [°] | Javított változat: átlagnyomaték [N m] |
|---|---|---|---|---|---|
| 90 | 340,5 → 270,0 | 0,00 | 340,5 → 90,0 | 3,19 | 21,52 |
| 105 | 329,8 → 285,0 | 0,00 | 329,8 → 105,0 | 3,35 | 21,46 |
| 120 | 329,7 → 300,0 | 0,00 | 329,7 → 120,0 | 1,06 | 20,61 |
| 150 | 342,7 → 330,0 | 0,00 | 342,7 → 150,0 | 1,00 | 20,01 |
| 180 | nincs újrairányítás | 0,00 | 359,7 → 179,7 | 1,81 | 20,13 |
| 210 | 11,5 → 30,0 | 0,00 | 11,5 → 210,0 | 0,93 | 21,02 |
| 240 | 23,7 → 60,0 | 0,00 | 23,7 → 240,0 | 2,30 | 21,68 |
| 270 (kontroll) | 344,7 → 270,0 | 21,52 | 344,7 → 270,0 | 3,06 | 21,52 |

A 6.6.2. alfejezetben vizsgált kilencpontos dinamikus irányváltási HFI-profil ($0$, $+400$ és $-400\ \text{min}^{-1}$-es fordulatszám-lépcsők $\pm 20\ \text{N}\,\text{m}$ terheléssel) teljes idősorait az F-17. ábra mutatja az első tekercsrendszeren.

![A kilencpontos dinamikus HFI-profil teljes idősorai](<../abrak/figures/chapter9/fig_9_21_nine_point_hfi_time_series.png>){width=88%}

*F-17. ábra: A kilencpontos dinamikus HFI-profil fordulatszáma, nyomatéka és villamos szöghibája az első tekercsrendszeren.*

### F.4.3. A paraméter-perturbációs vizsgálat részletes eredményei

A 6.6.4. alfejezet 18 futása (kilenc forgatókönyv, két profil) az aktuális szoftverállapoton készült, amely a 6.6.1. alfejezet holtidő-modelljét és a C-kódbeli holtidő-kompenzációt is tartalmazza. Ugyanez a sorozat a kompenzációt bevezető módosítás előtti állapoton is lefutott (F-14. táblázat).

Az aktuális kódállapoton a $4\times$ ADC-kvantálás kivételével minden esetben $2{,}5^\circ$ alatti a beállt hiba mindkét profilban, míg a korábbi állapoton a $0{,}9$-es fluxus- és induktivitásskálázás, valamint a $4\times$ ADC-kvantálás lépi át a határt. A névleges beállt hiba az aktuális kódállapoton nagyobb ($1{,}100^\circ$ és $1{,}270^\circ$ a korábbi $0{,}16^\circ$ és $0{,}21^\circ$ helyett), ami a (6.7) holtidő-modell és a MIL C nyelvű kitöltésvisszaszámításos kompenzációjának maradék eltérésével áll összhangban. Kikapcsolt holtidő-modellel és kompenzációval a HFI-profil névleges beállt hibája $0{,}149^\circ$, a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás pedig $114{,}4^\circ$ RMS lett. A HFI-profil rámpaideje $0{,}15\ \text{s}$, a hibrid profilé $0{,}25\ \text{s}$. Az átlagnyomaték-eltérés a munkapontonként átlagolt össznyomaték és a nyomatékreferencia közötti abszolút különbség maximuma, a $30^\circ$-ot meghaladó szöghiba mintaaránya a teljes futásra vonatkozik.

**F-14. táblázat: A vizsgált MIL-szoftverváltozat 18 paraméter-perturbációs futásának részletes eredményei és a holtidő-kompenzáció előtti kódállapot beállt RMS-szöghibája. A két tekercsrendszer eredményei azonosak. A tr. a tranziens ablakot jelöli, $\lvert\Delta\bar T\rvert$ az átlagnyomaték abszolút eltérése.**

| Profil | Perturbáció | Beállt RMS [°] | Korábbi kód RMS [°] | Beállt max. [°] | Tr. RMS [°] | Max. $\lvert\Delta\bar T\rvert$ [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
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

**A vizsgált szoftverváltozatok, a holtidő-modell és a kiegészítő MIL-kontrollok.** A 6.6. alfejezetben és a 7. fejezetben vizsgált négy egymásra épülő szoftverváltozatot az F-15. táblázat különíti el, a 6.6.1. alfejezet (6.7) holtidő-modelljét és feszültségrekonstrukcióját pedig az F-18. ábra szemlélteti.

**F-15. táblázat: A 6.6. alfejezetben és a 7. fejezetben vizsgált szoftverváltozatok fő jellemzői.**

| Változat (alfejezet) | Inverter-holtidő kezelése | Mágneses modell és előrejelző / megfigyelő | Indulási pólusazonosítás |
|:---|:---|:---|:---|
| Archivált MIL-alapváltozat (6.6.2–6.6.3.) | Nincs C nyelvű holtidő-kompenzáció | $0$ vagy $3$ harmonikus (közös motor + becslő) | Költségellenőrzés nélküli indulás |
| MIL indulási javítási jelölt (6.6.2.) | Nincs C nyelvű holtidő-kompenzáció | $3$ harmonikus + átlagfluxusos becslő | $24$ szög + ellenpólus-költség ($C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$) |
| Holtidő-kompenzált MIL-változat (6.6.4–6.6.5.) | (6.7) holtidő + C-kód kompenzáció | Hermite-tábla, RK4 HFI, H6-kompenzált SMO | Névleges táblák és párosított kontrollok |
| Végleges célhardveres ECU (5. és 7. fejezet) | Előremeneti SVPWM holtidő-komp., $w_u=0{,}568$ | Kalibrált átlagos + középszögű H6 HFI, átlagfluxusos Cayley-SMO | $16$ ciklusos $\pm\hat d$ aktív pólusimpulzus |

![A kapcsolók holtideje, a feszültségimpulzus rövidülése és az átlagfeszültség korrekciója](<../abrak/figures/chapter9/fig_9_dead_time_voltage_paths.png>){width=80%}

*F-18. ábra: Inverter-holtidő és feszültségrekonstrukció a MIL-ben.*

A 6.6.4. alfejezet fluxusskálázási sorozatának munkaponti hibaösszevetését az F-19. ábra, a 6.6.5. alfejezet szimulációs SMO hatodik harmonikus korrekciójának $20\ \text{N}\,\text{m}$-es egyoldalas amplitúdóértékeit pedig az F-16. táblázat mutatja.

![A fluxusmodell skálázásának hatása a villamos szög- és nyomatékhibára](<../abrak/figures/chapter9/fig_9_flux_model_error_comparison.png>)

*F-19. ábra: A szimulált motor fluxustábláinak skálázási próbái. A nyomatékhiba a $10\ \mu\text{s}$-onként számított össznyomaték átlagának abszolút eltérése a kéréstől.*

**F-16. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának hatása $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó egyoldalas (nem csúcstól csúcsig számított) érték.**

| Fordulatszám [min⁻¹] | Szöghiba H6-amplitúdója, korrekció nélkül [°] | Szöghiba H6-amplitúdója, korrekcióval [°] | Csökkenés [%] | Össznyomaték H6-amplitúdója, nélküle / vele [N m] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 0,498 / 0,447 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,667 / 0,644 |

## F.5. Kiegészítő próbapadi eredmények és mérési feltételek

### F.5.1. Mérési feltételek, reprodukciós alapelvek és referencia-korlátok

![F-20. ábra: A próbapadi hajtáslánc sematikus ábrázolása](<../abrak/figures/chapter10/fig_10_2_test_bench_schematic_single_panel.png>)

*F-20. ábra: A próbapadi hajtáslánc és az EPS-motor vezérlőegysége (hivatkozás: 7.1. alfejezet).*

**Szimulációs reprodukciós feltételek.** A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozás és a diagnosztika egyaránt $100\ \mu\text{s}$-os periódussal futott, a kezdeti villamos szög $0^\circ$ volt, a hozzáadott fázisáram-zaj pedig nulla (a zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$). A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

**Próbapadi feldolgozási elvek és kódelérhetőség.** A nyomatékot Kistler 4503B sorozatú nyomatékmérő, a szögreferenciát az Infineon TLE5014SP16D mágneses szögadó szolgáltatta (7.1.2. alfejezet). A próbapadi statisztikák számításakor minden érvényes minta azonos súlyt kapott. A szórás a teljes vizsgált mintahalmazra vonatkozik. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás, az állapotkód ezt nem helyettesíti. A processzorterhelés egyes mintáit a legutóbbi, legfeljebb $3\ \text{ms}$ korú állapotminta alapján sorolták csoportba. A fejlesztési alapfelvételek $2\ \text{ms}$-os lassú szögcsatornáján a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya $94{,}86\ldots 99{,}77\%$ volt, és a feldolgozás a hézagokat minták beszúrása nélkül, a tényleges időbélyegekre építve kezeli. A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek. Az ECU-szoftver fordítója a HighTec TriCore GCC 4.6.6.1, az áramvédelmi helyreállítási küszöbök fejlődését az F-8. táblázat rögzíti.

**A próbapadi referenciajelek értelmezési korlátai.** A rendelkezésre álló felvételekben a szögreferencia és a feszültség–áram mintapárok fizikai mintavételi időpontja külön nem azonosítható. Az első gyors ellenőrző hibrid felvételen a $+4000$ és $-4000\ \text{min}^{-1}$ körüli átlagos SMO-szöghiba félösszege $-0{,}29^\circ$, félkülönbsége $-0{,}21^\circ$. Az utóbbi nagysága mintegy $2{,}2\ \mu\text{s}$ időeltolásnak felel meg (7.2. alfejezet). Ez a szöghiba előjel szerinti felbontása. A referencia és a becslő időzítési hozzájárulásának elkülönítéséhez szinkronizált szög-, áram- és PWM-adatok, valamint egymástól függetlenül változtatott fordulatszám és terhelés szükséges.

A nyomatékkövetés értékelése a korrigált terhelőgép-nyomaték állandósult ablakaira vonatkozik (F.5.3. alfejezet). A két tekercsrendszer között közel fele-fele arányú megosztás adódott ($\lvert I_{q1}-I_{q2}\rvert<0{,}3\ \text{A}$). A nyomatékmérő lánc független hitelesítéséhez a két tekercsrendszert külön és együttesen terhelő, közös időalapú vizsgálat szükséges.

### F.5.2. A 100 μs-os ellenőrző és végleges méréssorozatok összesítése

Az alapfelvételeket két, $100\ \mu\text{s}$-os szög- és állapottelemetriával rögzített méréssorozat követte: az első ellenőrző sorozat már tartalmazta a Cayley-forgatást és az ági előtöltéseket, míg a végleges sorozat ECU-változata irányváltáskor módosítja a fáziszárt hurok erősítését. A statikus veremvizsgálat külön nyilvántartott objektumfájlokon alapult. Az állapotváltások száma a szomszédos gyors minták eltérő állapotértékeinek száma, míg az ágváltás a HFI és az SMO közötti teljes átmenet.

A forgó hajtásból induló előtöltéssel a tizenkét jelenetes ellenőrző hidegindítási felvételen mind a $12$ jelenet hibakód nélkül futott le: az állóhelyzeti indulás $13{,}91\ \text{ms}$, a 11 forgó indulás ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ alatt zárolt, és a zárolás előtti legnagyobb szöghiba $\le 6{,}5^\circ$ maradt. A $\pm 4000\ \text{min}^{-1}$-es terheletlen szakaszokon a végleges hibrid és nagy sebességű felvételek SMO-hibájának RMS-értéke $0{,}94\ldots 1{,}04^\circ$ között maradt, és az első ellenőrző sorozat nagy sebességű profilján észlelt két átmeneti hibajelzés a végleges sorozatban már nem jelent meg. A két gyors sorozat fő felvételeit és az öt kormányzási profil aktív ablakos eredményeit az F-17. táblázat foglalja össze.

**F-17. táblázat: A $100\ \mu\text{s}$-os ellenőrző és végleges méréssorozatok fő felvételei és az öt próbapadi EPS-kormányzási profil szöghiba-statisztikája (zárójelben az első ellenőrző méréssorozat megfelelő értékei, ahol a véglegesített ECU-kód új mérést tartalmaz).**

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

A végleges próbapadi sorozat három jellemző terhelési és kormányzási profilját az F-21. ábra, a hosszú hibrid fejlesztési felvétel terheletlen és $5\ \text{N}\,\text{m}$-es visszajátszásának idősorát pedig az F-22. ábra mutatja be (hivatkozás: 7.1.3. és 7.6. alfejezet).

![F-21. ábra: A végleges próbapadi terhelési és kormányzási profilok](<../abrak/figures/chapter10/fig_10_2a_bench_profile_overview.png>)

*F-21. ábra: A végleges próbapadi terhelési és kormányzási profilok. A (c) panel sorrendje: parkolás ($120$, $250$ és $350^\circ/\text{s}$), kitérés ($540^\circ/\text{s}$), nyolcas profil.*

![F-22. ábra: A hosszú hibrid felvétel terheletlen és 5 N·m-es szakaszának visszajátszása](<../abrak/figures/chapter10/fig_10_10_m2_mil_replay_s2_s3.png>){width=85%}

*F-22. ábra: A próbapadi és a szimulált szöghiba terheletlen futásban (balra) és $5\ \text{N}\,\text{m}$-es fordulásban (jobbra), a mért fordulatszámmal és nyomatékreferenciával. A pontozott vonalak az átváltásokat, a szürke sáv a kiértékelésből kizárt kezdeti szakaszt jelöli.*

### F.5.3. Alapfelvételek, hidegindítás és hatodik felharmonikus

**Az öt fejlesztési alapfelvétel összesítése.** A $2\ \text{ms}$-os szögcsatornájú öt alapfelvétel együtt $509{,}8\ \text{s}$ szenzor nélküli visszacsatolású időt tartalmaz (F-18. táblázat). Mintasúlyozottan a HFI-ág RMS-szöghibája $4{,}31^\circ$, az SMO-ágé $3{,}77^\circ$ volt, a rövid hibrid, a $\pm 2000\ \text{min}^{-1}$-es és a hosszú hibrid profil pedig végig hibakódmentes maradt ($409{,}8\ \text{s}$ szenzor nélküli üzem). A legfeljebb $3\ \text{ms}$-os mintaközű, szenzor nélküli $50$ érvényes átváltási pár ($29$ HFI → SMO, $21$ SMO → HFI) között az előjeles szomszédos hibaváltozás átlaga $+0{,}08^\circ$, illetve $-0{,}65^\circ$ volt ($i_q\in[-185{,}7;\,+188{,}0]\ \text{A}$ mellett, medián mintaköz $1{,}8\ \text{ms}$ és $2{,}3\ \text{ms}$, maximum $2{,}7\ \text{ms}$).

**F-18. táblázat: Az öt fejlesztési alapfelvétel szenzor nélküli visszacsatolású mintáinak diagnosztikai villamos szöghibája. A cellák értékei sorrendben az RMS, a 95. percentilis és az abszolút maximum.**

| Felvétel | Szenzor nélküli idő [s] | HFI: RMS / p95 / max [°] | SMO: RMS / p95 / max [°] | Átváltási pár |
| --- | ---: | ---: | ---: | ---: |
| Rövid hibrid | 113,2 | 5,17 / 10,59 / 18,3 | 2,66 / 4,92 / 10,2 | 13 |
| ±2000 min⁻¹ | 146,2 | 3,53 / 7,41 / 21,3 | 2,94 / 4,77 / 9,3 | 12 |
| Hosszú hibrid | 150,4 | 3,70 / 7,95 / 21,2 | 3,91 / 6,67 / 27,4 | 17 |
| Nagy sebességű | 57,9 | 6,22 / 12,91 / 19,5 | 5,79 / 10,08 / 24,6 | 7 |
| Hidegindítás | 42,1 | 3,65 / 7,35 / 25,8 | 3,58 / 4,73 / 13,7 | 1 |
| Együtt | 509,8 | 4,31 / 9,20 / 25,8 | 3,77 / 6,76 / 27,4 | 50 |

**A terhelésfüggő SMO-eltolás áramsávonként.** A hosszú hibrid felvétel $500\ldots 2500\ \text{min}^{-1}$ közötti sávjainak eredményeit a rövid hibrid és a $\pm 2000\ \text{min}^{-1}$-es profil átlagával az F-19. táblázat veti össze. A sávon belüli szórás $0{,}65\ldots 1{,}18^\circ$, vagyis a hiba főként a munkaponttal együtt változó eltolás. A terheletlen tartományban ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le 2500\ \text{min}^{-1}$) az átlag és a szórás a hosszú hibrid profilban $-0{,}13^\circ$ és $0{,}94^\circ$ (RMS $0{,}95^\circ$), a legfelső sáv ($120\ldots 230\ \text{A}$) viszont a hosszú felvételben csak a $25\ \text{N}\,\text{m}$-es, $500\ldots 1016\ \text{min}^{-1}$-es munkapontokból ($i_q=168\ldots 197\ \text{A}$) áll, így az áram és a fordulatszám hatása ott nem választható szét.

**F-19. táblázat: Az SMO-ág diagnosztikai szöghibája a hosszú hibrid felvételen $500\ldots2500\ \text{min}^{-1}$ között, az $\lvert i_q\rvert$ szerinti sávokban.**

| Áramsáv [A] | Átlag [°] | Szórás [°] | RMS [°] | p95 [°] | Rövid hibrid [°] | ±2000 min⁻¹ [°] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 … 20 | −0,11 | 0,85 | 0,86 | 1,70 | −0,16 | −0,10 |
| 20 … 60 | +3,25 | 0,65 | 3,31 | 4,36 | +3,02 | +3,13 |
| 60 … 120 | +4,14 | 0,67 | 4,19 | 5,25 | +3,40 | +3,89 |
| 120 … 230 | +7,16 | 1,18 | 7,26 | 9,51 | +4,85 | +4,18 |

**Az alapfelvételek alapján módosított szoftverfunkciók.** Az alapfelvételeken azonosított hibák nyomán négy ponton módosult a becslő.
1. *Visszaváltáskori sebességszűrő-előtöltés:* a nagy sebességű alapfelvételen ($t=56{,}1251\ \text{s}$) a szenzoros visszacsatolásra váltáskor a szűrt sebesség $900\ \mu\text{s}$-ra nullára esett, ami két helyreállítási hibajelzést okozott.
2. *Forgó indulási előtöltés:* a forgó hajtásból induló szenzor nélküli üzem bekapcsolásakor mindkét megfigyelő előtöltése és a pólus megőrzése megszüntette a forgó indulások nyomatékvesztését és hibajelzését.
3. *Cayley-forgatású integrátor:* az álló keretbeli integrátor mezőgyengítés közbeni utánfutása $\pm 4000\ \text{min}^{-1}$-en $\pm 5{,}14^\circ$ szöghibát és $10{,}12\ \text{A}$ belső áramhibát okozott, amelyet a normamegőrző forgatás elméletileg $0{,}00^\circ$-ra csökkent.
4. *SMO áramderivált-csillapítás és harmonikus szűrés:* a nagy sebességű alapfelvétel $\lvert n\rvert<625\ \text{min}^{-1}$, $\lvert i_q\rvert\ge 120\ \text{A}$ munkapontjain a hatodik felharmonikus miatt $9{,}04^\circ$ szöghibaszórás jelent meg, amelyet a $0{,}25$-ös forgórendszerbeli deriváltcsillapítás és a harmonikus korrekció mérsékel.

**A hidegindítási alapfelvétel jelenetenkénti eredményei.** A 7.5. alfejezetben összegzett tizenkét jelenetes hidegindítási alapfelvételen az engedélyezési él és a szenzor nélküli visszacsatolás kezdete $2\ \text{ms}$, a hibakódcsatorna pedig $100\ \mu\text{s}$ felbontású. A B szakasz az átkapcsolást követő első $1{,}5\ \text{s}$, a C szakasz a szenzor nélküli üzem teljes fennmaradó része a második munkaponttal együtt (F-20. táblázat). Az 1. jelenetben az öt $90^\circ$ feletti minta ellenére sem lépett fel hibakód, míg a 2. és 10. jelenetben az előtöltés hiánya miatt átmeneti ugrásindítási és helyreállítási hibajelzés jelent meg ($41\ \text{ms}$-os, illetve rövid kezdeti eltérés után). A 11. jelenet kikapcsolt harmonikus korrekcióval futott.

**F-20. táblázat: A hidegindítási alapfelvétel jelenetenkénti kiegészítő mutatói. A kezdeti hiba az engedélyezés utáni első naplózott mintához tartozik, amikor a szenzoros visszacsatolás még aktív. A C szakasz mutatói a teljes szakaszra, a $\Delta M$ (a javított terhelőgép-nyomaték és a kért nyomaték különbsége) és az $I_q$ a második munkapont állandósult ablakára vonatkoznak.**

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

Az F-20. táblázatban a 4–6. jelenet nagy kezdeti hibája nem polaritáshibás indulást jelent, mivel a szenzor nélküli visszacsatolású szakaszban egyetlen minta sem haladta meg a $90^\circ$-ot. A terhelőgép nyomatékjelének CANape-beli konverziós tényezője a felvételen a valós érték fele volt, így a táblázat a kétszeres tényezővel javított jelet közli. A javított nyomaték a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a, ami megerősíti az átváltási arányt, de független kalibrációt nem helyettesít, a $6\ \text{ms}$-os CAN-mintavétel miatt pedig csak az állandósult ablak átlagára érvényes.

**A hatodik harmonikus amplitúdóösszesítése.** A próbapadi amplitúdóösszesítésben hat munkaponton a hatodik rend volt a legnagyobb a közölt második, negyedik és hatodik rend közül. A hatodik rend amplitúdója $2{,}17\ldots9{,}00^\circ$ volt, a másodiké legfeljebb $1{,}46^\circ$, a negyediké legfeljebb $0{,}43^\circ$. Az összesítés az egyéb rendeket és a zajt nem tartalmazza.

A próbapadi vizsgálat azonos névleges fordulatszámon és terhelésen hasonlította össze a HFI két változatát. Az egyik az átlagos induktivitástáblát használta, a másik ezt a közös középszögnél számított hatodik harmonikus korrekcióval egészítette ki. Az F-21. táblázat a próbapadi fejlesztési naplóban megőrzött amplitúdókat közli. A százalékos csökkenés alapja a korrekció nélküli amplitúdó.

**F-21. táblázat: A diagnosztikai villamos szöghiba hatodik harmonikusának amplitúdója három névleges munkaponton, $50\ \text{min}^{-1}$ fordulatszámon.**

| Nyomaték [N m] | Korrekció nélkül [°] | Korrekcióval [°] | Csökkenés [%] |
|---:|---:|---:|---:|
| 0 | 6,09 | 1,74 | 71 |
| 5 | 7,32 | 3,12 | 57 |
| 15 | 9,00 | 4,13 | 54 |
