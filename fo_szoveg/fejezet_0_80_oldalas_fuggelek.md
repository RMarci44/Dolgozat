# Összefoglaló

A villamos szervokormány (EPS) mezőorientált szabályozásához ismerni kell a forgórész helyzetét. A helyzetszenzor nélküli szögbecslést kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél pedig a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozatban vizsgált belső állandómágneses szinkronmotornak két háromfázisú tekercsrendszere van. A fejlesztés célja olyan hibrid helyzetbecslő kialakítása volt, amely mindkét tekercsrendszer szabályozásához közös szögjelet ad.

A helyzetbecslő alapja a motor méréssel azonosított fluxustérképe. Kis fordulatszámon a becslő nagyfrekvenciás feszültséginjektálást (HFI) alkalmaz. A szögbecslést aszerint korrigálja, hogy a mért áramválasz mennyire egyezik a teljes fluxustérképből származtatott differenciális induktivitásmátrix alapján várt válasszal. Nagyobb fordulatszámon az áramfüggő átlagfluxus-térképet használó csúszómód-megfigyelő (SMO) becsüli a forgórész helyzetét. Közös koordinátor kezeli az állóhelyzeti indulást, a két becslő közötti átváltást és a követés helyreállítását.

A beágyazott algoritmus működését szimulációs vizsgálatok és motorpróbapadi mérések igazolták. A végleges vezérlőszoftver mind a 35 próbapadi állóhelyzeti indításnál helyesen azonosította a mágneses polaritást, és a két becslő közötti 56 mért átváltás is hibajelzés nélkül zajlott le. Az öt próbapadi kormányzási profil követési mintáin a villamos szöghiba effektív értéke (RMS) $4{,}02^\circ$ volt. A $100\ \mu\text{s}$-os szabályozási perióduson belül az első tekercsrendszer gyors motorvezérlő hívásának leghosszabb mért futásideje a $39\ldots42\ \mu\text{s}$-os tartományba esett.

Egy próbapadi profil szimulációs visszajátszásakor mind a hat becslőágváltás a próbapadon mért időponthoz képest $20\ \text{ms}$-on belül következett be. A próbapadi szöghiba nagysága és terhelésfüggése eltért a szimulációban kapott eredménytől. Egy szimulációs kontrollvizsgálatban a mágneses modell eltérése jó helyzetkövetés mellett is növelte a nyomatékhibát. A próbapadi eredmények egyetlen motor vizsgálatán alapulnak, ezért más motorokon és üzemi körülmények között további ellenőrzés szükséges.

---

# Abstract

Field-oriented control of an electric power steering (EPS) drive requires knowledge of rotor position. Sensorless estimation is limited by weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis develops and evaluates a hybrid rotor-position observer for an interior permanent-magnet synchronous motor with two three-phase winding systems. Both winding systems use the same estimated rotor angle for control.

The estimator is built on the motor's experimentally identified flux map. At low speeds, it uses high-frequency voltage injection (HFI) to measure the current response and corrects the rotor angle by comparing this response with predictions from the differential inductance matrix derived from the flux map. At higher speeds, a sliding-mode observer (SMO) estimates the rotor position using a current-dependent mean flux map. A common coordinator manages standstill startup, transitions between the two estimators and tracking recovery.

The embedded algorithm was validated in closed-loop simulation and on a motor test bench. The final control software correctly identified the magnetic polarity in all 35 standstill starts, and all 56 transitions between the estimators took place without an error flag. The root-mean-square (RMS) electrical angle error was $4.02^\circ$ over the tracking intervals of the five steering profiles. With a control period of $100\ \mu\text{s}$, the measured peak execution time of the fast motor-control routine for the first winding system was in the range of $39\ldots42\ \mu\text{s}$.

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
| HF | nagyfrekvenciás összetevő (high-frequency), indexben |
| HFI | nagyfrekvenciás feszültséginjektálás (high-frequency injection) |
| IMC | belső modellen alapuló szabályozás (internal model control) |
| INFORM | indirekt fluxusdetektálás online reaktanciaméréssel (indirect flux detection by on-line reactance measurement) |
| IPMSM | belső állandómágneses szinkronmotor |
| LF | alapharmonikus összetevő (low-frequency), indexben |
| LPF | aluláteresztő szűrő (low-pass filter) |
| LS | legkisebb négyzetek módszere (least squares) |
| LSB | legkisebb helyiértékű bit (least significant bit) |
| LUT | keresőtábla (look-up table) |
| MAE | átlagos abszolút hiba (mean absolute error) |
| MDF4 | mérésiadat-formátum (measurement data format, 4. változat) |
| MI | mesterséges intelligencia |
| MIL | modellkörnyezetben végzett (model-in-the-loop) szimuláció |
| MOSFET | fém–oxid–félvezető térvezérlésű tranzisztor |
| MPU | memóriavédelmi egység (memory protection unit) |
| MRAS | modellreferenciás adaptív rendszer (model reference adaptive system) |
| MTPA | maximális nyomaték/áram munkapont (maximum torque per ampere) |
| MTPV | maximális nyomaték/feszültség munkapont (maximum torque per volt) |
| p90, p95 | 90., illetve 95. percentilis |
| PI | arányos–integráló szabályozó |
| PID | arányos–integráló–deriváló szabályozó |
| PLL | fáziszárt hurok (phase-locked loop) |
| PM | állandómágneses (permanent magnet), indexben |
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
| $\mathbf P(\varphi)$, $\mathbf J$, $J_m$ | a $dq\to\alpha\beta$ forgatás mátrixa a $\varphi$ szögön, a $+90^\circ$-os forgatómátrix és a közös forgórész tehetetlenségi nyomatéka (F.3) |
| $W$, $W_\pi$ | szög visszahajtása a $[0;2\pi)$, illetve a $[-\pi;\pi)$ tartományba |
| $\boldsymbol\lambda^\perp$, $\mathbf w_{dq}$ | a forgási fluxusvektor $\mathbf J\boldsymbol\lambda_{dq}$, illetve az állórészi feszültségegyenlet (2.6) szerinti sebességi vektora |
| $\Psi_{\mathrm{PM}}$ | permanensmágneses alapfluxus |
| $E_{1,\mathrm{LL,pk}}$, $E_{1,\mathrm{LL,rms}}$ | a vonali üresjárási feszültség alapharmonikusának csúcs-, illetve effektív értéke (3.2. alfejezet) |
| $\mathbf L_{dq}$, $\mathbf L_{\alpha\beta}$ | differenciális induktivitásmátrix a forgó és az álló rendszerben |
| $\mathbf L_{dq,\mathrm{obs}}$, $\bar{\mathbf L}_{dq,\mathrm{obs}}$ | kalibrált megfigyelői mátrix, illetve annak átlagos, harmonikus korrekció előtti alakja |
| $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ | differenciális mátrixelemek. $L_d$ és $L_q$ az állandó paraméterű modell induktivitása, $L_\Sigma=(L_{dd}+L_{qq})/2$ az átlagos, $L_\Delta=(L_{dd}-L_{qq})/2$ a különbségi induktivitás |
| $\mathbf a_h$, $\mathbf b_h$ | a fluxus $h$-adrendű koszinuszos, illetve szinuszos együtthatóvektora |
| $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ | a fluxuskorrekció feszültségalakjának együtthatói (3. fejezet) |
| $T_s$, $T_{d,\mathrm{kal}}$, $w_u$ | az áramhurok mintavételi ideje ($100\ \mu\text{s}$), a kalibrált feszültség–áram késleltetés ($211\ \mu\text{s}$) és az időbeli feszültségsúly ($0{,}568$) |
| $\hat d$, $\hat q$ | a becsült forgórészszög által kijelölt hossz- és keresztirányú tengelyek |
| $h$, $\eta_{\mathrm{pol}}$ | harmonikus rend, illetve a HFI pólusimpulzusának dimenziótlan energia-aszimmetriája |
| $\theta_0$, $\theta_c$ | a HFI válaszablakának, illetve az SMO időlépésének középszöge |
| $\delta$, $\delta_s$ | a HFI- és SMO-szögjelöltek középtől vett távolsága |
| $\tilde{\mathbf d}_{i,\alpha\beta}$ | az SMO álló rendszerű, súlyozott áramderivált-becslése (5.18) |
| $\gamma_{\mathrm{SMO}}$ | az SMO forgórendszerbeli áramderivált-csillapítási tényezője (5.17)–(5.18) |
| $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}$ | az árammegfigyelő álló rendszerű differenciális induktivitásmátrixa (5.18) |
| $e_0$, $e_{\mathrm H}$, $e_{\mathrm S}$ | nyers HFI-költséggradiens, a HFI-hurok skálázott hibajele és a radiánban megadott SMO-fáziskorrekció |
| $\mathbf e_i$ | az SMO áramhibavektora az álló rendszerben |
| $\xi_\omega$, $\omega_{\mathrm{int}}$ | a fáziszárt hurok sebességintegrátorának állapota, illetve az SMO belső szögléptetési sebessége |
| $K_P$, $K_I$, $K_A$ | a HFI harmadrendű fáziszárt hurkának arányos, integráló és gyorsulásbecslő erősítése |
| $N_\pm$, $\mathcal J_\pm$, $\bar{\mathcal J}$, $\mathcal J_{\mathrm{lock}}$ | a HFI mért és jelölt szerinti áramválaszának korrelációösszege, normált illesztési költsége, szűrt átlaga és befogási küszöbe |
| $S$, $S_{\min}$, $S_{\mathrm{ref}}$, $S_{\mathrm{lim}}$ | a HFI irányérzékenysége, kapuhatára, valamint normálási és csillapítási küszöbe (5.13)–(5.14) |
| $\mathcal C$, $k_q$, $b$ | a HFI irányérzékenységi kapuja ($S>S_{\min}$), az érzékenységnormáló tényező és a vivőamplitúdó-tényező |
| $m_{\mathrm H}$, $e_{\mathrm{lock}}$, $e_{\mathrm{unlock}}$ | a HFI-hurok normált, szűrt négyzetes hibamutatója, valamint a befogási és újrakeresési hibaküszöbök |

## F.3. A paraméterazonosítás és a helyzetbecslő megvalósításának kiegészítései

### F.3.1. Az IPMSM-modell és a mezőorientált szabályozás

**A teljes fluxustérkép és a differenciális induktivitásmátrix kiegészítő alakjai.** A 2.1.3. alfejezetben bevezetett forgórendszerbeli fluxuskapcsolódás szögátlagolt alapfelületből és páros ($h\in\{2,4,6\}$) térbeli felharmonikusokból épül fel [[15]](https://doi.org/10.1002/9781118524336), [[98]](https://doi.org/10.1109/TPEL.2021.3084558):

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

A konzervatív $W'_{dq}(\mathbf i_{dq},\theta_e)=\tfrac32\int_{\mathbf 0}^{\mathbf i_{dq}}\boldsymbol\lambda_{dq}(\mathbf i',\theta_e)\cdot \mathrm d\mathbf i'$ mágneses koenergiából számított pillanatnyi egyrendszerű nyomaték és a közös forgórész mechanikai mozgásegyenlete [[15]](https://doi.org/10.1002/9781118524336), [[57]](https://doi.org/10.1109/CDC.2014.7040330):

$$
T_{e,1}=p\left[
\frac32(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}
\right],
\tag{F.2}
$$

$$
J_m\frac{\mathrm d\omega_m}{\mathrm dt}=T_{e,\Sigma}-T_L-B\omega_m.
\tag{F.3}
$$

Az áram szerinti integrál zérus áramnál nulla minden szögön, a fogazási nyomatékhoz tartozó külön $W_0(\theta_e)$ koenergia-tagot pedig az (F.2) alak nem tartalmazza.

**A mezőorientált szabályozás két időléptékű felépítése és munkaponti egyenletei.** A 2.2.1. alfejezet referencia-generáló ($1\ \text{ms}$) és belső áramszabályozó ($100\ \mu\text{s}$) szintjének felépítését az F-1. ábra mutatja.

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
K_{i,\mathrm{fw}}\int e_U\,\mathrm dt\right),\\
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
+L_{dd}\frac{\mathrm di_d^*}{\mathrm dt}+L_{dq}\frac{\mathrm di_q^*}{\mathrm dt}
+\omega_e\left(\frac{\partial\lambda_d}{\partial\theta_e}-\lambda_q\right),\\
u_q^*&=u_{q,\mathrm{PI}}+R_\Sigma(T)i_q^*
+L_{qd}\frac{\mathrm di_d^*}{\mathrm dt}+L_{qq}\frac{\mathrm di_q^*}{\mathrm dt}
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

*F-2. ábra: A vonali ellenállás négyvezetékes (Kelvin) mérésének sematikus elrendezése.*

**F-3. táblázat: A klímakamrás mérés összevont fázisellenállásai és szórása.**

| Hőmérséklet | Fázisértékek száma | Átlag | Szórás (12 fázisérték) |
|:---:|:---:|:---:|:---:|
| $-40\,{}^\circ\text{C}$ | 12 | $4{,}966\ \text{m}\Omega$ | $0{,}072\ \text{m}\Omega$ |
| $22\,{}^\circ\text{C}$ | 12 | $6{,}467\ \text{m}\Omega$ | $0{,}045\ \text{m}\Omega$ |
| $85\,{}^\circ\text{C}$ | 12 | $7{,}799\ \text{m}\Omega$ | $0{,}075\ \text{m}\Omega$ |

Az ellenállás- és árammérés műszerhibájából adódó B típusú standard bizonytalanságokat [[110]](https://doi.org/10.6028/NIST.tn.1297) az F-4. táblázat foglalja össze.

**F-4. táblázat: Az ellenállás- és árammérés számszerűsített bizonytalansági hozzájárulásai ($1000\ \text{min}^{-1}$, $i=260\ \text{A}$).**

| Hibaforrás | Bemeneti hibahatár $\pm a$ | Bemeneti standard bizonytalanság $u$ | Fluxusra átszámított standard bizonytalanság |
|:---|:---:|:---:|:---:|
| METRAHIT IM XTRA 4L ellenállásmérő pontossága | $\pm113\ \mu\Omega$ | $65{,}3\ \mu\Omega$ | $40{,}5\ \mu\text{Wb}$ |
| Árammérés kvantálása | $\pm0{,}062\ \text{A}$ | $0{,}036\ \text{A}$ | $4{,}0\ \mu\text{Wb}$ |

**A szögfüggő fluxuskomponensek levezetése.** A 3.4. alfejezet eljárásában a fázisaszimmetriák, a lokális telítés és a horonyharmonikusok a forgó $dq$ rendszerben páros, $h\in\{2,4,6\}$ rendű összetevőkként jelennek meg [[98]](https://doi.org/10.1109/TPEL.2021.3084558). Az adott rendhez tartozó $\mathbf e_{I,h}$ $[\text{A}]$ áramhiba közelítése az $\mathbf e_{c,h},\mathbf e_{s,h}$ $[\text{A}]$ együtthatókkal (amelyeket a mintaátlag leválasztása után $2\times2$-es legkisebb négyzetes becslés ad [[68]](https://doi.org/10.1007/978-0-387-40065-5_10)):

$$
\mathbf e_{I,h}(\theta_e)
\approx\mathbf e_{c,h}\cos(h\theta_e)
+\mathbf e_{s,h}\sin(h\theta_e).
\tag{F.9}
$$

A (2.5) feszültségegyenletet a munkapont körül linearizálva ($\delta\mathbf i=\mathbf e_{I,h}$, $\delta\boldsymbol\lambda=\mathbf L_{dq}\mathbf e_{I,h}$), majd állandó $\omega_e$ mellett deriválva adódik a feszültségkorrekció [[15]](https://doi.org/10.1002/9781118524336):

$$
\delta\mathbf u_h=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\mathbf e_{I,h}+\mathbf L_{dq}\frac{\mathrm d\mathbf e_{I,h}}{\mathrm dt},
\tag{F.10}
$$

$$
\frac{\mathrm d\mathbf e_{I,h}}{\mathrm dt}
=h\omega_e\big[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\big].
\tag{F.11}
$$

A köztes $\mathbf U_{c,h},\mathbf U_{s,h}$ $[\text{Wb}]$ fluxusamplitúdók és a (3.5) stacionárius egyensúly kis eltérései az $\mathbf S$ érzékenység inverzét adják [[63]](https://doi.org/10.1109/TIA.2013.2258876):

$$
\frac{\delta\mathbf u_h}{\omega_e}
=\mathbf J\big[\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)\big],
\tag{F.12}
$$

$$
\delta\bar{\mathbf u}_{dq}=\omega_e\mathbf J\Delta\bar{\boldsymbol\lambda}
=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\delta\bar{\mathbf i}_{dq},
\tag{F.13}
$$

$$
\mathbf S^{-1}
=(\omega_e\mathbf J)^{-1}(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})
=\mathbf L_{dq}-\frac{R_\Sigma}{\omega_e}\mathbf J.
\tag{F.14}
$$

Az (F.10) egyenletet $(\omega_e\mathbf J)^{-1}$-gyel balról szorozva és az (F.11)–(F.14) összefüggéseket behelyettesítve ($\mathbf J^{-1}=-\mathbf J$):

$$
\begin{gathered}
\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)
=\mathbf S^{-1}\bigl[\mathbf e_{c,h}\cos(h\theta_e)+\mathbf e_{s,h}\sin(h\theta_e)\bigr]
\\
{}+h\mathbf J^{-1}\mathbf L_{dq}\bigl[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\bigr],
\end{gathered}
\tag{F.15}
$$

$$
\mathbf U_{c,h}=\mathbf S^{-1}\mathbf e_{c,h}-h\mathbf J\mathbf L_{dq}\mathbf e_{s,h},
\qquad
\mathbf U_{s,h}=\mathbf S^{-1}\mathbf e_{s,h}+h\mathbf J\mathbf L_{dq}\mathbf e_{c,h}.
\tag{F.16}
$$

Az $\mathbf M=-\mathbf J\mathbf L_{dq}$ $[\text{H}]$ csatolómátrix a mért érzékenységből számítható, amivel a köztes amplitúdók:

$$
\mathbf M=-\mathbf J\mathbf L_{dq}=\frac{R_\Sigma}{\omega_e}\mathbf I-\mathbf J\mathbf S^{-1},
\tag{F.17}
$$

$$
\begin{aligned}
\mathbf U_{c,h}&=\mathbf S^{-1}\mathbf e_{c,h}
+h\mathbf M\mathbf e_{s,h},\\
\mathbf U_{s,h}&=\mathbf S^{-1}\mathbf e_{s,h}
-h\mathbf M\mathbf e_{c,h}.
\end{aligned}
\tag{F.18}
$$

A $\Delta\boldsymbol\lambda_{dq,h}=\Delta\mathbf a_h\cos(h\theta_e)+\Delta\mathbf b_h\sin(h\theta_e)$ fluxusmódosítás szögderiváltját a (2.5) egyenlet $\partial\Delta\boldsymbol\lambda_{dq,h}/\partial\theta_e+\mathbf J\Delta\boldsymbol\lambda_{dq,h}$ tagjába helyettesítve adódik a feszültségkorrekció:

$$
\frac{\partial\Delta\boldsymbol\lambda_{dq,h}}{\partial\theta_e}
=-h\Delta\mathbf a_h\sin(h\theta_e)+h\Delta\mathbf b_h\cos(h\theta_e),
\tag{F.19}
$$

$$
\frac{\delta\mathbf u_h}{\omega_e}
=(\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h)\cos(h\theta_e)
+(\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h)\sin(h\theta_e).
\tag{F.20}
$$

Az (F.12) definícióval egyenlővé téve és $\mathbf J^{-1}=-\mathbf J$-vel balról szorozva ($\mathbf J^2=-\mathbf I$) adódik a páros $h\in\{2,4,6\}$ rendekre nem szinguláris fluxuskorrekció [[98]](https://doi.org/10.1109/TPEL.2021.3084558), [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160):

$$
\mathbf J\mathbf U_{c,h}=\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h,
\qquad
\mathbf J\mathbf U_{s,h}=\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h,
\tag{F.21}
$$

$$
\begin{aligned}
\mathbf U_{c,h}&=\Delta\mathbf a_h-h\mathbf J\Delta\mathbf b_h,\\
\mathbf U_{s,h}&=\Delta\mathbf b_h+h\mathbf J\Delta\mathbf a_h,
\end{aligned}
\tag{F.22}
$$

$$
\Delta\mathbf a_h=
\frac{\mathbf U_{c,h}+h\mathbf J\mathbf U_{s,h}}{1-h^2},
\qquad
\Delta\mathbf b_h=
\frac{\mathbf U_{s,h}-h\mathbf J\mathbf U_{c,h}}{1-h^2}.
\tag{F.23}
$$

**Egy munkapont kétlépcsős azonosításának mérési idősora.** Az F-3. ábra a 3.6. alfejezetben vizsgált $(i_d^*,i_q^*)=(0,+20)\ \text{A}$ munkapont mért konvergenciáját mutatja be.

![F-3. ábra: Egy munkapont átlagfluxus- és harmonikus fluxusazonosításának mért konvergenciája](<../abrak/figures/chapter6/fig_6_autotune_point_convergence_compact.png>)

*F-3. ábra: Mért fluxusazonosítás az $(i_d^*,i_q^*)=(0,+20)\ \text{A}$ munkapontban ($1000\ \text{min}^{-1}$, $31{,}6\,{}^\circ\text{C}$). Szürke sáv jelzi az elvetett próbákat, üres jelölő a nem elfogadott állapotokat.*

### F.3.3. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton lépéselutasítással kiegészített Gauss–Newton-iterációval hangolja a fluxusértéket. A hibamérték az áramreferencia és a szög szerint átlagolt, mért $dq$ áram különbségvektorának normája. A rosszabbodó lépést az eljárás elveti, majd csökkentett lépésközzel újrapróbálja. Az iterációt a céláramhoz tartozó elfogadási küszöb mellett konvergencia-leállási feltétel zárja le, amely az egymást követő lépések közötti kis hibacsökkenés esetén akkor is befejezi a keresést, ha a maradó áramhiba még meghaladja az elfogadási határt.

A két értékelhető próbapadi futás $1000\ \text{min}^{-1}$, illetve $1500\ \text{min}^{-1}$ névleges fordulatszámon egyaránt $220$ rácspontot járt be mintegy nyolc perc alatt, az átlagfluxus azonosítására korlátozódva (F-5. táblázat).

**F-5. táblázat: A paraméterazonosító rácspontonkénti konvergenciája két próbapadi futásban ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$). A hiba a $dq$ áramkülönbség-vektor normája, a p90 a 90. percentilis.**

| Mutató | 1000 min⁻¹ | 1500 min⁻¹ |
| --- | --- | --- |
| Futásidő [s] | 480,6 | 468,5 |
| Hőmérséklet, kezdet → vég [°C] | 39,1 → 50,3 | 41,6 → 50,7 |
| Iterációszám: medián / p90 / max. | 7 / 17 / 43 | 8 / 18 / 46 |
| Első érvényes hiba, medián [A] | 8,72 | 8,14 |
| Utolsó hiba: medián / p90 / max. [A] | 6,50 / 15,59 / 23,92 | 5,17 / 11,24 / 23,09 |
| Pontonkénti legkisebb hiba, medián [A] | 4,39 | 2,32 |
| Utolsó hiba kisebb az elsőnél [pont] | 123 | 142 |
| Utolsó hiba $<5\ \text{A}$ [pont] | 75 | 103 |
| Utolsó hiba $<1\ \text{A}$ [pont] | 8 | 7 |
| Lezárás konvergált / kiváló minősítéssel [pont] | 214 / 6 | 214 / 6 |
| Fordulatszám-eltérés jelzőbit [pont] | 5 | 10 |

![Az áramhiba változása a két teljes fluxusillesztési futás munkapontsorrendjében](<../abrak/figures/chapter6/fig_6_autotune_error_change_by_point.png>)

*F-4. ábra: Az áramhiba változása az átlagfluxus-illesztés első és utolsó érvényes iterációja között. A negatív érték javulást jelent. A színskála nulla körül lineáris, azon kívül logaritmikus.*

A két futás statisztikája hasonló, romló vagy iterációkorlátos lezárás egyik ponton sem fordult elő, és a záró hiba mediánja $8{,}72\ \text{A}$-ről $6{,}50\ \text{A}$-re ($1000\ \text{min}^{-1}$), illetve $8{,}14\ \text{A}$-ről $5{,}17\ \text{A}$-re ($1500\ \text{min}^{-1}$) csökkent. Az iterációk során a hiba nem csökken monoton módon, mert javuló és csökkentett lépésközű újrapróbálkozások váltják egymást, így a pontonkénti legkisebb hiba mediánja ($4{,}39\ \text{A}$, illetve $2{,}32\ \text{A}$) alacsonyabb a záró értékénél. A pontok $97\%$-a a konvergencia-leállási feltétellel, nem a $0{,}25\ \text{A}$-es elfogadási küszöbbel zárult.

### F.3.4. A kiinduló helyzetbecslő fejlesztési lépései és részletes levezetése

A 4. fejezetben összefoglalt kiinduló hibrid architektúra az azonos kísérleti EPS-hajtáson végzett előzetes szimulációs és próbapadi vizsgálatok során öt, egymásra épülő lépésben alakult ki (F-6. táblázat).

**F-6. táblázat: A vizsgált megoldások és az önálló fejlesztések az EPS-hajtásban.**

| Megoldás | Szerep a fejlesztésben | Választási szempont vagy megvalósítás | Kapcsolódó szakirodalom |
|:---|:---|:---|:---|
| Pulzáló szinuszos HFI ($\alpha$ tengely, $800\ \text{Hz}$) | Első kis sebességű próbálkozás | A demodulációs és egyenösszetevő-szűrők lassították a követést, és $\approx 100\ \text{min}^{-1}$ felett romlott a frekvenciaszétválasztás. | [[115]](https://doi.org/10.1109/TIA.2013.2293000), [[81]](https://doi.org/10.1109/TIA.2003.813734) |
| Luenberger-megfigyelő | Vizsgált nagy sebességű változat | Az állandó $K$ erősítés a zajérzékenységet és a követési sávszélességet ellentétesen befolyásolta. | [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) |
| MRAS | Vizsgált nagy sebességű változat | A rögzített referenciamodell motorparaméter-eltérésekre való érzékenysége korlátozta az alkalmazhatóságot. | [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136), [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590) |
| EKF | Vizsgált nagy sebességű változat | A négyállapotú változatban a kovarianciamátrix és a Kálmán-erősítés ciklusonkénti frissítése többletszámítást igényel. | [[74]](https://doi.org/10.1109/41.744410), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927) |
| Hagyományos és teljesrendű SMO | Vizsgált SMO-változatok | A hagyományos változatnál kapcsolási rezgés és szűrési késés, a teljesrendűnél nagyobb számítási igény és szöghiba jelentkezett. | [[75]](https://doi.org/10.1109/41.184818), [[119]](https://doi.org/10.3390/en13246511), [[14]](https://doi.org/10.1109/TIE.2019.2952824) |
| Super-Twisting SMO és $2\theta$-PLL | Kiinduló SMO-ág | A simított másodrendű korrekció mérsékelte a rezgést, a kétszeres szögű detektor pedig irányváltáskor is stabil maradt. | [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), [[78]](https://doi.org/10.1109/41.824128) |
| Négyszöghullámú HFI ($\hat d$ tengely, $2{,}5\ \text{kHz}$) | Kiinduló HFI-ág | A négy-/hatütemes vivő és a hárommintás demoduláció külön aluláteresztő szűrő nélkül adta a hibajelet. | [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[80]](https://doi.org/10.1109/TPEL.2016.2569418), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) |
| Fluxustáblás HFI | A dolgozat saját HFI-ága | Utólagos szögtábla helyett közvetlen áramválasz-előrejelzés a teljes $\mathbf L_{dq}$ mátrixból és a 6. felharmonikusból (5.3. alfejezet). | [[92]](https://doi.org/10.1109/TEC.2021.3093361), [[98]](https://doi.org/10.1109/TPEL.2021.3084558) |
| Fluxustáblás SMO | A dolgozat saját SMO-ága | Redukált EEMF-modell helyett szögátlagolt fluxus- és induktivitástáblát használó megfigyelő holtidő-kompenzált feszültségbemenettel és rögzített összevont modell-ellenállással (5.4. alfejezet). | [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[103]](https://doi.org/10.1109/VSS.2018.8460395) |
| Hibrid koordinátor | A dolgozat saját állapotgépe | Időalapú áttűnés helyett minőségkapuzott állapotátadás és előtöltés (5.5. alfejezet). | [[86]](https://doi.org/10.3390/electronics11223747), [[96]](https://doi.org/10.1109/TPEL.2022.3151769) |

1. **Első kis sebességű próbálkozás (állórészi $\alpha$ tengelyen pulzáló szinuszos HFI):** A fejlesztés első lépéseként az állórészi $\alpha$ tengely mentén injektált $800\ \text{Hz}$-es szinuszos gerjesztés ($v_{\alpha h}=U_h\cos\omega_h t$, $v_{\beta h}=0$) volt a kiinduló eljárás [[115]](https://doi.org/10.1109/TIA.2013.2293000). A szinkron demoduláció után a pozíciófüggetlen egyenösszetevőt külön aluláteresztő szűrővel (LPF) kellett leválasztani a PLL előtt, ami $\approx 57\ \text{Hz}$-re szűkítette a hurok sávszélességét és $\approx 100\ \text{min}^{-1}$-re korlátozta a sebességtartományt. Próbapadon ($0$ és $\pm 6\ \text{N}\,\text{m}$, $\pm 100\ \text{min}^{-1}$) a becslés $\pm 0{,}5\ \text{rad}$-os ($\approx\pm 28{,}6^\circ$) szöghibát, $1$ és $3\ \text{N}\,\text{m}$-es nyomatéklépcsőknél pedig $-0{,}5\ldots+0{,}25\ \text{rad}$ közötti tranziens kilengést mutatott, így a módszer dinamikája elégtelennek bizonyult.
2. **A nagy sebességű megfigyelőcsalád kiválasztása:** A közepes és nagy fordulatszámú tartományhoz négy fő állapotmegfigyelő (MRAS, Luenberger-megfigyelő, EKF és SMO) összevetése készült [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927). Az MRAS paraméterérzékenysége [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136), a Luenberger-megfigyelő állandó erősítéséből eredő zajérzékenysége [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) és a négyállapotú EKF ciklusonkénti kovarianciafrissítési igénye [[74]](https://doi.org/10.1109/41.744410) miatt a $100\ \mu\text{s}$-os ciklusidő mellett az egyszerűbb felépítésű SMO-ra esett a választás [[75]](https://doi.org/10.1109/41.184818).
3. **Az SMO-topológia és az irányváltás-tűrő PLL kiválasztása:** Három SMO-változat (CSMO [[75]](https://doi.org/10.1109/41.184818), FOSMO [[119]](https://doi.org/10.3390/en13246511) és STA-SMO [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225)) és három PLL zárt hurkú összevetésében ($200\ldots 2000\ \text{min}^{-1}$) üresjáratban a szigmoiddal simított STA-SMO és a kétszeres szögű ($2\theta$) PLL párosítása [[118]](https://doi.org/10.3390/en12071225) bizonyult a legpontosabbnak (szimulációban $+0{,}03\ \text{rad}$, próbapadon $+0{,}09\ \text{rad}$ hiba, stabil irányváltással). A $0\to 20\ \text{N}\,\text{m}$-es terhelésrámpán ($1000\ \text{min}^{-1}$) azonban a telítődő hajtáson még utólagos induktivitás-kompenzációval is $+0{,}60\ \text{rad}$ (szimuláció), illetve $+0{,}50\ \text{rad}$ (próbapad) szöghiba maradt fenn.
4. **Áttérés a $\hat d$ tengelyű négyszöghullámú HFI-re, PI-PLL sebességképzés és hibrid átváltás:** A szűrési késleltetés és a sebességkorlát feloldására a fejlesztés a $10\ \text{kHz}$-es ciklussal szinkron, $\hat d$ tengelyű négyszöghullámú gerjesztésre [[71]](https://doi.org/10.1109/TIA.2011.2126552), a $\pm U_d$ csúcsáram-összevetéses polaritásdöntésre [[73]](https://doi.org/10.1109/TIA.2004.840978), a két ág közös PI-PLL sebességmegfigyelőjére [[78]](https://doi.org/10.1109/41.824128) és a sebességhiszterézises átváltásra [[86]](https://doi.org/10.3390/electronics11223747) tért át.
5. **Négy-/hatütemes vivő, hárommintás alapáram-kioltás és az induktivitásmérés tanulságai:** A kétütemes ($5\ \text{kHz}$-es) vivő éles akusztikai csúcsa miatt a kiinduló eljárás négyütemes ($(+,+,-,-)$, $2{,}5\ \text{kHz}$) alapperiódusra (és váltogatható négy-/hatütemes akusztikai szekvenciára [[80]](https://doi.org/10.1109/TPEL.2016.2569418)), valamint hárommintás demodulációra [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) tért át. A kereszttelítődés miatti főtengely-elfordulást az eljárás utólagos $\varphi_\Delta$ szögtáblával kezelte (F-7. táblázat).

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
\begin{bmatrix}\mathrm di_d/\mathrm dt\\\mathrm di_q/\mathrm dt\end{bmatrix}
+\omega_e\begin{bmatrix}-L_q i_q\\L_d i_d+\Psi_{\mathrm{PM}}\end{bmatrix}.
\tag{F.26}
$$

A kiterjesztett indukált feszültségmodell (EEMF) [[22]](https://doi.org/10.1109/TIE.2003.809391) mindkét áramderivált együtthatójaként $L_d$-t használja az $\omega_e L_d i_d=\omega_e L_q i_d+\omega_e(L_d-L_q)i_d$ és $L_q\,\mathrm di_q/\mathrm dt=L_d\,\mathrm di_q/\mathrm dt-(L_d-L_q)\,\mathrm di_q/\mathrm dt$ felbontással:

$$
\begin{gathered}
\begin{bmatrix}u_d\\u_q\end{bmatrix}
=\begin{bmatrix}R_s&-\omega_e L_q\\\omega_e L_q&R_s\end{bmatrix}
\begin{bmatrix}i_d\\i_q\end{bmatrix}
+L_d\begin{bmatrix}\mathrm di_d/\mathrm dt\\\mathrm di_q/\mathrm dt\end{bmatrix}
+\begin{bmatrix}0\\E_{\mathrm{ext}}\end{bmatrix},\\
E_{\mathrm{ext}}=\omega_e\bigl[\Psi_{\mathrm{PM}}+(L_d-L_q)i_d\bigr]-(L_d-L_q)\frac{\mathrm di_q}{\mathrm dt}.
\end{gathered}
\tag{F.27}
$$

Az állórészi rendszerre áttérve ($\mathbf P(\theta_e)\,\mathrm d\mathbf i_{dq}/\mathrm dt=\mathrm d\mathbf i_{\alpha\beta}/\mathrm dt-\omega_e\mathbf J\mathbf i_{\alpha\beta}$) a $q$-irányú $E_{\mathrm{ext}}$ a helyzetinformációt hordozó $\mathbf e_{\alpha\beta}$ vektorrá alakul [[22]](https://doi.org/10.1109/TIE.2003.809391), amelyre a (4.6) megfigyelő épül:

$$
\begin{gathered}
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}
+L_d\frac{\mathrm d\mathbf i_{\alpha\beta}}{\mathrm dt}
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

A 4.6. alfejezetben ismertetett hiszterézises átváltás során a $w\in[0;1]$ súlyozás a $[-\pi;\pi)$ tartományba visszahajtó $W_\pi(\cdot)$ operátorral képezi a rövidebb köríven értelmezett kimeneti szöget, és a HFI $\to$ SMO felváltás indulásakor az (F.27)–(F.28) szerinti állandósult indukált feszültséggel tölti elő az SMO integrátorát:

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

### F.3.5. A teljes fluxustérképes helyzetbecslő kalibrációs és diszkrét egyenletei

Az alfejezet az 5. fejezetben bemutatott teljes fluxustérképes helyzetbecslő keresőtábla-kalibrációs összefüggéseit, valamint a nagyfrekvenciás feszültséginjektálási (HFI) és a csúszómód-megfigyelői (SMO) ág diszkrét egyenleteit foglalja össze.

**1. A keresőtáblák invertálhatósága és kalibrációs összefüggései (5.1. alfejezet).** A tárolt átlagos és hatodik rendű differenciális induktivitástáblák bilineáris interpolációjának ellenőrzése a teljes táblatartomány rácspontjain és cellafelező koordinátáin ($35\times 53$ árampár, $5^\circ$-os lépéssel $72$ villamos szögön, összesen $133\,560$ mátrixon) történt meg. A legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$, a szimmetrikus rész legkisebb sajátértéke pedig $\lambda_{\min}=8{,}46\ \mu\text{H}>0$ volt. A pozitivitás az ellenőrzött pontokra igazolt, míg a folytonos tartomány egészére külön analitikus bizonyítás szükséges. A differenciális induktivitásmátrix invertálhatóságát a $|i_d|,|i_q|\le 350\ \text{A}$ tartományban a determináns alsó korlátja szavatolja:

$$
D=\det\mathbf L_{dq,\mathrm{obs}}=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{F.32}
$$

Az (5.3) szerinti szimmetrizált mátrix főirányából ($\theta_{\mathrm p}$) és a teljes áramamplitúdóra ($I_{\mathrm{mag}}=\sqrt{i_d^2+i_q^2}$) illesztett $\alpha_{\mathrm{kal}}$ forgatási szögből az ortogonális hasonlósági transzformáció állítja elő a kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ mátrixot:

$$
\begin{gathered}
\theta_{\mathrm p}(\mathbf L)
=\frac{1}{2}\operatorname{atan2}\bigl(L_{dq}+L_{qd},\ L_{dd}-L_{qq}\bigr),\\
\alpha_{\mathrm{kal}}(i_d,i_q)
=\alpha_{\mathrm{kis}}\bigl(I_{\mathrm{mag}},i_q\bigr)
+\alpha_{\mathrm{nagy}}\bigl(I_{\mathrm{mag}},i_q\bigr),
\end{gathered}
\tag{F.33}
$$

$$
\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
=\mathbf P\bigl(\alpha_{\mathrm{kal}}\bigr)
\begin{bmatrix}
L_{dd,0} & \bar L_{dq,\mathrm{sym}}\\
\bar L_{dq,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf P^T\bigl(\alpha_{\mathrm{kal}}\bigr).
\tag{F.34}
$$

A hatodik rendű differenciális induktivitásjárulékok előforgatott tagjaiból ($\tilde{\mathbf H}_{A6},\tilde{\mathbf H}_{B6}$) a próbapadi maradék hullámokra illesztett amplitúdóskálázás ($g_6\in[0{,}65;1{,}20]$) és fáziseltolás ($\phi_6$, legfeljebb $-30^\circ$) alakítja ki az (5.4) táblatagjait [[121]](https://doi.org/10.1109/TIE.2014.2327590):

$$
\begin{gathered}
\mathbf H_{A6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\cos\phi_6-\tilde{\mathbf H}_{B6}\sin\phi_6\bigr),\\
\mathbf H_{B6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\sin\phi_6+\tilde{\mathbf H}_{B6}\cos\phi_6\bigr).
\end{gathered}
\tag{F.35}
$$

**2. A HFI-ág diszkrét egyenletei, kisjelű stabilitása és pólustesztje (5.3. alfejezet).** A négylépéses, óramutató járásával megegyező irányban forgó, $-2{,}5\ \text{kHz}$-es vivőfeszültség-vektor az egymást követő ciklusokban ($k\bmod 4 = 0,1,2,3$) [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552):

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
\tag{F.36}
$$

ahol $U_{\mathrm{inj,eff}}=2{,}5\ \text{V}$ az indítási $k=0,1$ lépésekben, majd $U_{\mathrm{inj}}=5{,}0\ \text{V}$. A négymintás ablak felezőpontjához képzett $\theta_0$ középszög és a $\pm\delta$ jelöltszögek, valamint a háromintervallumos (5.12) $\Delta\mathbf i_{\alpha\beta,m}$ válaszokból az (5.11) szűrővel egyenértékű súlyozással képzett $\mathbf p_\pm$ prediktált áramválasz [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[115]](https://doi.org/10.1109/TIA.2013.2293000):

$$
\begin{gathered}
\theta_0=W\bigl(\theta_{\mathrm{pred}}-1{,}5\,\hat\omega_e T_s\bigr),\\
\theta_-=\theta_0-\delta,
\qquad
\theta_+=\theta_0+\delta,
\qquad
\delta=5{,}0^\circ,
\end{gathered}
\tag{F.37}
$$

$$
\mathbf p_\pm
=\frac{1}{4}\Delta\mathbf i_{\alpha\beta,3}
-\frac{1}{2}\Delta\mathbf i_{\alpha\beta,2}
+\frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}.
\tag{F.38}
$$

A négy vivőlépésen ($n\in\{0,1,2,3\}$) összegzett energia- és korrelációmennyiségek, a közös skálahibát kiejtő $s_\pm$ amplitúdótényező és a normált $\mathcal J_\pm\in[0;0{,}5]$ irányhiba [[68]](https://doi.org/10.1007/978-0-387-40065-5_10):

$$
\begin{aligned}
M&=\sum_{n=0}^3\|\mathbf m_n\|^2,
\qquad
P_\pm=\sum_{n=0}^3\|\mathbf p_{\pm,n}\|^2,
\qquad
N_\pm=\sum_{n=0}^3\mathbf p_{\pm,n}^T\mathbf m_n,\\[4pt]
s_\pm&=\frac{N_\pm}{P_\pm},
\qquad
\mathcal J_\pm=\frac{1}{2M}\sum_{n=0}^3\bigl\|\mathbf m_n-s_\pm\mathbf p_{\pm,n}\bigr\|^2
=\frac{M-s_\pm N_\pm}{2M}.
\end{aligned}
\tag{F.39}
$$

A szögkorrekció akkor engedélyezett, ha négy érvényes minta gyűlt össze, $s_\pm>0$, és az (5.13) irányérzékenység meghaladja a kapuhatárt:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1}.
\tag{F.40}
$$

Az 5.3.3–5.3.4. alfejezetben ($S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$) az üzemmódváltáshoz a $k_q$ érzékenységi szorzó és a $b=\operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,U_{\mathrm{inj}})$ amplitúdótényező ($U_{\mathrm{inj}}=5\ \text{V}$-nál $b=0{,}5$) adja a kompenzált $e_p$ hibát, a szűrt $\bar{\mathcal J}$ átlagköltséget és az $m_{\mathrm H}$ normált hibamutatót:

$$
\begin{aligned}
k_q &= \min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S,S_{\mathrm{lim}})}\right),
&\qquad
e_p &= e_{\mathrm H}\min\!\left(1,\frac{S_{\mathrm{ref}}}{S}\right),\\
\bar{\mathcal J} &= \overline{\frac{\mathcal J_-+\mathcal J_+}{2}},
&\qquad
m_{\mathrm H} &= k_q^2\,\overline{e_{\mathrm H}^2}.
\end{aligned}
\tag{F.41}
$$

Az $S_{\mathrm{ref}}<S<S_{\mathrm{lim}}$ sávban $k_q\approx S_{\mathrm{ref}}/S$, így a befogásnál használt $m_{\mathrm H}(k_q b)^2<e_{\mathrm{lock}}^2$ feltétel ($e_{\mathrm{lock}}=0{,}015\ \text{rad}^{-1}$, kilépés $e_{\mathrm{unlock}}=0{,}105\ \text{rad}^{-1}$, $\mathcal J_{\mathrm{lock}}=0{,}028$) kompenzálja a hibajel meredekségének érzékenységfüggését ($k_q b\sqrt{m_{\mathrm H}}\approx b S_{\mathrm{ref}}^2|\tilde\theta_e|$). Az (5.15) harmadrendű fáziszárt hurok erősítéseit a $g$ érzékenységi szorzó ütemezi, a koordinátorhoz továbbított $\hat\omega_e^+$ sebességjel pedig a $\xi_\omega^+$ állapothoz csak egy csillapított arányos tagot ($K_\omega e_p b$) ad, közös feltételes telítésgátlással ($\pm\omega_{\mathrm{H,max}}=\pm 502{,}65\ \text{rad/s}$ és $a_{\max}=2000\ \text{rad/s}^2$ korláton):

$$
g = \operatorname{sat}_{[1;\,4]}\!\left[\left(\frac{S_{\mathrm{lim}}}{S}\right)^{\!2}\right],
\qquad
\hat\omega_e^+ = \operatorname{sat}_{\omega_{\mathrm{H,max}}}\!\bigl(\xi_\omega^+ + K_\omega e_p b\bigr).
\tag{F.42}
$$

Az (5.15) fáziszárt hurok telítésmentes, folytonos idejű közelítésében állandó $\omega_e$ és rögzített érzékenység mellett $e_{\mathrm H}\approx\kappa\tilde\theta_e$ ($\kappa=S^2\min(1,S_{\mathrm{lim}}/S)$), így a karakterisztikus polinom $s^3+K_P\kappa s^2+K_I\kappa s+K_A\kappa$, amely a Routh–Hurwitz-feltétel szerint $K_PK_I\kappa>K_A$ esetén stabil. Követő módban, irányváltási rásegítés nélkül a $\zeta=-\operatorname{Re}(s_{\mathrm p})/|s_{\mathrm p}|$ csillapítási tényező $S=0{,}70\ \text{rad}^{-1}$-nél ($g=1$) $\zeta\approx0{,}63$, az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) pedig $\zeta\approx0{,}21$ (F-6. ábra). A $0{,}35$ és $0{,}70\ \text{rad}^{-1}$ közötti sávban az (F.42) szerinti $g=(S_{\mathrm{lim}}/S)^2$ szorzó kompenzálja a $\kappa=S^2$ meredekségcsökkenést, alatta pedig a telítődő $g=4$ mellett csökken a csillapítás az (F.40) kapuhatárig.

![F-6. ábra: A HFI-hurok csillapítása az irányérzékenység függvényében](<../abrak/figures/chapter8/fig_8_3b_hfi_loop_dynamics.png>)

*F-6. ábra: A folytonos idejű kisjelű modell komplex póluspárjának csillapítása követő üzemmódban, irányváltási rásegítés nélkül. A szürke sávban a szögkorrekció inaktív. A nyitott pont a kapuhatár jobb oldali határértéke.*

A 16 ciklusos pólusteszt a 4–7. ($+d$) és a 12–15. ($-d$) minták fésűszűrt vivőenergiájából és a nulla áramra számított modellválaszból képzi az $E_{+d},E_{-d}$ arányokat és az $\eta_{\mathrm{pol}}$ aszimmetriamutatót [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131):

$$
\mathcal E(\mathbf x)=\frac{1}{2}\sum_{n=0}^1\bigl\|\mathbf x_n-\mathbf x_{n+2}\bigr\|^2,
\qquad
E=\frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})},
\qquad
\eta_{\mathrm{pol}}=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
\tag{F.43}
$$

**3. Az SMO normatartása, kétlépéses implicit megoldója és előtöltése (5.4–5.5. alfejezet).** Az (5.20) Cayley-forgatási mátrix oszlopainak közös hossznégyzete $\bigl[(1-\chi^2)^2+(2\chi)^2\bigr]/(1+\chi^2)^2=1$, a mátrix két oszlopa pedig merőleges egymásra, így a lépés trigonometrikus függvényhívások nélkül is pontosan megőrzi a vektor hosszát, szemben a $4000\ \text{min}^{-1}$-en $+1{,}4\%$-os normanövekedést okozó explicit Euler-lépéssel (F-7. ábra) [[123]](https://doi.org/10.1109/TPEL.2010.2041256), [[124]](https://doi.org/10.1007/3-540-30666-8).

![F-7. ábra: A vektornorma változása egy forgatási lépés alatt](<../abrak/figures/chapter8/fig_8_4_cayley_norm.png>)

*F-7. ábra: A vektornorma számított relatív változása egy $100\ \mu\text{s}$-os forgatási lépés alatt, négy póluspár esetén.*

Az (5.21) nemlineáris implicit egyenlet megoldásához a szoftver rögzített műveletszámmal először a zérus hiba körüli lineáris meredekséggel ($\mathbf f(\mathbf e_i)\approx\frac{K_2 T_s}{\varepsilon}\mathbf e_i$) meghatározza az $\mathbf e_i^{(0)}$ kezdőbecslést, majd egyetlen Newton–Raphson-lépéssel pontosítja azt:

$$
\begin{gathered}
\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\frac{K_2 T_s}{\varepsilon}\mathbf I\right)\mathbf e_i^{(0)}=\Delta\mathbf u,\\[4pt]
\left[\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\operatorname{diag}\!\bigl(f'(e_{i,\alpha}^{(0)}),\ f'(e_{i,\beta}^{(0)})\bigr)\right]\bigl(\mathbf e_i-\mathbf e_i^{(0)}\bigr)=\\{} \Delta\mathbf u-\mathbf f\bigl(\mathbf e_i^{(0)}\bigr)\\
{}-\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I\right)\mathbf e_i^{(0)}.
\end{gathered}
\tag{F.44}
$$

HFI üzemmód alatt a koordinátor a legutóbbi négy minta átlagából, keresőtábla-hívás és Newton-lépés nélkül tölti elő az SMO állapotait, a négymintás ablak $1{,}5\,T_s$-os középponti késleltetését pedig a $\chi_{\mathrm{init}}=0{,}75\,\hat\omega_e^+ T_s$ fél szöggel végzett (5.20) Cayley-előforgatással kompenzálja:

$$
\begin{gathered}
\hat{\mathbf i}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j,\\
\mathbf z=\bigl(\mathbf I-\chi_{\mathrm{init}}\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi_{\mathrm{init}}\mathbf J\bigr)\!\left(\frac{1}{4}\sum_{j=0}^3\mathbf u_j-R_s\hat{\mathbf i}\right),\\
\theta_{\mathrm{SMO}}=\hat\theta_e^+,
\qquad
\xi_{\omega,\mathrm{SMO}}=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\hat\omega_e^+).
\end{gathered}
\tag{F.45}
$$

## F.4. Kiegészítő szimulációs (MIL) eredmények

### F.4.1. Mérési adatutak és a kiinduló becslő kiegészítő vizsgálatai

A három MIL-motormodell mágneses leírását és adatforrásait az F-8. ábra, a kis- és nagyfrekvenciás mérési adatutak eredetét az F-9. ábra, a közös fluxusállapotú modell áramrekonstrukcióját pedig az F-10. ábra szemlélteti (6.2. alfejezet).

![A három motorreprezentáció elvi összevetése](<../abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

*F-8. ábra: A három MIL-motormodell mágneses leírása és adatforrásai.*

![A kis- és nagyfrekvenciás mérési adatok eredete](<../abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

*F-9. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter adatútja.*

![A közös harmonikus fluxusmodell áramrekonstrukciója](<../abrak/figures/chapter9/fig_9_4_common_harmonic_flux_plant.png>)

*F-10. ábra: Áramrekonstrukció a közös fluxusállapotú motormodellben.*

Az F-8. táblázat a kiinduló helyzetbecslő $111$ munkaponti és átváltási esetét, az F-9. táblázat az előzetes szimulációs próbákat foglalja össze (6.5. alfejezet). A terheletlen sebességrámpa átváltási időablakait az F-11. ábra, az átváltási rámpák teljes profilra számított hibamátrixát az F-12. ábra, a nyolc üzemi profil összesített hibamutatóit az F-13. ábra, idősorait pedig az F-14. ábra mutatja.

**F-8. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya.**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékreferencia |
|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ ($5$ érték) | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ ($9$ érték) |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ ($6$ érték) | A HFI-munkapontokkal azonos $9$ nyomatékérték |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, $2$ forgásirány, $2$ rámpameredekség ($50$ és $500\ \text{min}^{-1}/\text{s}$) | $3$ állandó nyomatékérték ($0$, $+20$, $-20\ \text{N}\,\text{m}$) |
| Öt kormányzási profil és három terhelési próba | A próbához tartozó fordulatszám-idősor | A próbához tartozó nyomatékreferencia-idősor |

**F-9. táblázat: A kiinduló helyzetbecslő előzetes MIL-próbáinak eredményei (6.5. alfejezet).** A HFI- és SMO-munkapontok értékelési ablaka $0{,}4\ldots0{,}5\ \text{s}$, az átváltási rámpáé $0\ldots2{,}2\ \text{s}$. A gondolatjel a nem közölt értékeket jelöli.

| Eset és hurok | Szöghiba RMS [°] | Tengelyhiba RMS [°] | Sebességhiba RMS [min⁻¹] | Nyomatékkövetési hiba RMS [N m] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|---|---:|---:|---:|---:|---:|---:|
| HFI, állóhelyzet, nyílt | 3,336 | — | 6,420 | 0,014 | — | — |
| HFI, 100 min⁻¹, +5 N m, nyílt | 179,205 | 0,995 | 6,339 | 0,532 | 100,929 | 5,532 |
| HFI, 100 min⁻¹, +5 N m, zárt | 152,941 | 27,079 | — | — | 99,234 | −4,643 |
| SMO, 1000 min⁻¹, +5 N m, nyílt | 0,383 | — | 1,510 | 0,505 | 1000,884 | 5,505 |
| SMO, 1000 min⁻¹, +5 N m, zárt | 0,472 | — | — | — | 1000,881 | 5,485 |
| Terheletlen átváltási rámpa, nyílt | 10,791 | — | 13,553 | 1,129 | — | — |
| Terheletlen átváltási rámpa, zárt | 10,838 | — | 13,731 | 1,047 | — | — |

![A kiinduló helyzetbecslő nyílt és zárt hurkú átváltása gyorsításkor és lassításkor](<../abrak/figures/chapter9/pilot/pilot_hybrid_handover_open_closed.png>)

*F-11. ábra: A terheletlen sebességrámpa átváltási időablakai a kiinduló helyzetbecslő nyílt és zárt hurkú futásában.*

![A HFI–SMO rámpapróbák villamos szöghibája forgásirány, terhelés és rámpameredekség szerint](<../abrak/figures/chapter9/fig_9_hybrid_ramp_matrix.png>)

*F-12. ábra: Az átváltási rámpák teljes profilra számított villamos RMS-szöghibája a rámpameredekség és a visszacsatolás módja szerint. A szürke cella numerikus leállást jelöl.*

![A nyolc üzemi profil villamos szög- és nyomatékkövetési hibája](<../abrak/figures/chapter9/fig_9_operating_profiles_matrix.png>)

*F-13. ábra: A végigfutott MIL-próbák teljes időtartamára számított villamos RMS-szöghiba és nyomatékkövetési RMS-hiba. Az időoszlop a profilok tervezett időtartamát adja meg. A szürke cellák numerikus leállást jelölnek.*

![A nyolc üzemi profil fordulatszám-, nyomaték- és szöghibagörbéi nyílt és zárt hurokban](<../abrak/figures/chapter9/fig_9_operating_profile_timeseries.png>){width=100%}

*F-14. ábra: A kiinduló becslő nyolc üzemi profiljának fordulatszáma, össznyomatéka és villamos szöghibája ($[-180^\circ;180^\circ)$). Egy sorban közös az időskála, a terhelt átváltás zárt hurkú futása $7{,}13\ \text{s}$-nál leállt.*

### F.4.2. Szoftverváltozatok, holtidő-modell, indulási és HFI-próbák

A 6.6. alfejezetben és a 7. fejezetben vizsgált négy egymásra épülő szoftverváltozatot az F-10. táblázat különíti el, a 6.6.1. alfejezet (6.7) holtidő-modelljét és feszültségrekonstrukcióját pedig az F-15. ábra szemlélteti.

**F-10. táblázat: A 6.6. alfejezetben és a 7. fejezetben vizsgált szoftverváltozatok fő jellemzői.**

| Változat (alfejezet) | Inverter-holtidő kezelése | Mágneses modell és előrejelző / megfigyelő | Indulási pólusazonosítás |
|:---|:---|:---|:---|
| Archivált MIL-alapváltozat (6.6.2–6.6.3.) | Nincs C nyelvű holtidő-kompenzáció | $0$ vagy $3$ harmonikus (közös motor + becslő) | Költségellenőrzés nélküli indulás |
| MIL indulási javítási jelölt (6.6.2.) | Nincs C nyelvű holtidő-kompenzáció | $3$ harmonikus + átlagfluxusos becslő | $24$ szög + ellenpólus-költség ($C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$) |
| Holtidő-kompenzált MIL-változat (6.6.4–6.6.5.) | (6.7) holtidő + C-kód kompenzáció | Hermite-interpolációs keresőtábla, RK4 HFI, hatodik harmonikussal kompenzált SMO | Névleges táblák és párosított kontrollok |
| Végleges célhardveres ECU (5. és 7. fejezet) | Előremeneti SVPWM holtidő-kompenzáció, $w_u=0{,}568$ | Kalibrált átlagos + középszögű hatodik harmonikus HFI, átlagfluxusos Cayley-SMO | $16$ ciklusos $\pm\hat d$ aktív pólusimpulzus |

![A kapcsolók holtideje, a feszültségimpulzus rövidülése és az átlagfeszültség korrekciója](<../abrak/figures/chapter9/fig_9_dead_time_voltage_paths.png>){width=80%}

*F-15. ábra: Inverter-holtidő és feszültségrekonstrukció a MIL-ben.*

**Indulási kezdőszög-sorozat és ablációs ellenőrzés.** A 6.6.2. alfejezet $16$ kezdeti villamos szögön vizsgált indulása a $0^\circ\ldots330^\circ$ közötti $30^\circ$-os rácsot, valamint a $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szögeket járta be ($0^\circ$-os becslőkezdéssel, $0{,}1^\circ$-os pozíciótűréssel, hozzáadott áramzaj nélkül). A rövid javított sorozat a hét sikertelen szöget négy kontrollszöggel ($0^\circ$, $45^\circ$, $270^\circ$, $300^\circ$) és egy kiegészítő szöggel ($135^\circ$) egészítette ki. A $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ költségellenőrzés nélküli ablációs vizsgálatban (F-16. ábra, F-11. táblázat) a becslés a hét kritikus szögön a fordított póluson maradt ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba, szűrt költség $0{,}0059\ldots 0{,}53$ a $0{,}005$-ös zárolási küszöb felett). Három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) a hiba a motor átlagos fluxustábláival ($161{,}0^\circ\ldots 175{,}8^\circ$) és $0{,}1\ \text{A}$ áramzajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennmaradt, míg a valós szögről indított becslő a $90^\circ$-os és $180^\circ$-os esetben hibátlanul beállt ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel a hét kritikus kezdőszögön az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít (F-17. ábra).

![Állóhelyzeti indulás jelei](<../abrak/figures/chapter9/fig_9_21b_startup_failure_signals.png>){width=95%}

*F-16. ábra: Az állóhelyzeti HFI-indulás első $60\ \text{ms}$-a pólus-helyreállítás és hozzáadott áramzaj nélkül. A $270^\circ$-os indulás sikeres. $90^\circ$-nál a fordított pólus fennmarad, $105^\circ$-nál ismétlődő újrairányítás következik be. A zárolási küszöb $0{,}005$.*

**F-11. táblázat: A hét kritikus kezdőszög és a $270^\circ$-os kontroll az alap- és a javított pólus-helyreállítási változatban (névleges táblák, zaj nélkül, szögek $3\ \text{ms}$-nál, szöghiba $0{,}6\ \text{s}$-os, átlagnyomaték $1{,}6\ \text{s}$-os $20\ \text{N}\,\text{m}$-es profilon).**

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

![A pólusmegerősítés ideje, a szöghiba és az átlagnyomaték a kezdeti rotorszög függvényében](<../abrak/figures/chapter9/fig_9_initial_angle_diagnostics.png>)

*F-17. ábra: Az alapfutások és a javított teljes profil HFI-indulási mutatói az első tekercsrendszeren.*

A 6.6.2. alfejezetben vizsgált kilencpontos dinamikus irányváltási HFI-profil ($0$, $+400$ és $-400\ \text{min}^{-1}$-es fordulatszám-lépcsők $\pm 20\ \text{N}\,\text{m}$ terheléssel) teljes idősorait az F-18. ábra mutatja az első tekercsrendszeren.

![A kilencpontos dinamikus HFI-profil teljes idősorai](<../abrak/figures/chapter9/fig_9_21_nine_point_hfi_time_series.png>){width=88%}

*F-18. ábra: A kilencpontos dinamikus HFI-profil fordulatszáma, nyomatéka és villamos szöghibája az első tekercsrendszeren.*

### F.4.3. A paraméter-perturbációs vizsgálat részletes eredményei

A 6.6.4. alfejezet $18$ paraméter-perturbációs futásának részletes eredményeit a holtidő-kompenzáció bevezetése előtti és utáni C-kódállapotra az F-12. táblázat foglalja össze. Kikapcsolt holtidő-modellel és kompenzációval a HFI-profil névleges beállt hibája $0{,}149^\circ$, a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás pedig $114{,}4^\circ$ RMS lett. A HFI-profil rámpaideje $0{,}15\ \text{s}$, a hibrid profilé $0{,}25\ \text{s}$. Az átlagnyomaték-eltérés a munkapontonként átlagolt össznyomaték és a nyomatékreferencia közötti abszolút különbség maximuma, a $30^\circ$-ot meghaladó szöghiba mintaaránya pedig a teljes futásra vonatkozik.

**F-12. táblázat: A vizsgált MIL-szoftverváltozat 18 paraméter-perturbációs futásának részletes eredményei és a holtidő-kompenzáció előtti kódállapot beállt RMS-szöghibája. A két tekercsrendszer eredményei azonosak. A tr. a tranziens ablakot jelöli, $\lvert\Delta\bar T\rvert$ az átlagnyomaték abszolút eltérése.**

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

A 6.6.4. alfejezet fluxusskálázási sorozatának munkaponti hibaösszevetését az F-19. ábra, a 6.6.5. alfejezet szimulációs SMO hatodik harmonikus korrekciójának $20\ \text{N}\,\text{m}$-es egyoldalas amplitúdóértékeit pedig az F-13. táblázat mutatja.

![A fluxusmodell skálázásának hatása a villamos szög- és nyomatékhibára](<../abrak/figures/chapter9/fig_9_flux_model_error_comparison.png>)

*F-19. ábra: A szimulált motor fluxustábláinak skálázási próbái. A nyomatékhiba a $10\ \mu\text{s}$-onként számított össznyomaték átlagának abszolút eltérése a kéréstől.*

**F-13. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának hatása $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó egyoldalas (nem csúcstól csúcsig számított) érték.**

| Fordulatszám [min⁻¹] | Szöghiba 6. harmonikus amplitúdója, korrekció nélkül [°] | Szöghiba 6. harmonikus amplitúdója, korrekcióval [°] | Csökkenés [%] | Össznyomaték 6. harmonikus amplitúdója, nélküle / vele [N m] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 0,498 / 0,447 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,667 / 0,644 |

## F.5. Kiegészítő próbapadi eredmények és mérési feltételek

### F.5.1. Mérési feltételek, reprodukciós alapelvek és referencia-korlátok

![F-20. ábra: A próbapadi hajtáslánc sematikus ábrázolása](<../abrak/figures/chapter10/fig_10_2_test_bench_schematic_single_panel.png>)

*F-20. ábra: A próbapadi hajtáslánc és az EPS-motor vezérlőegysége (hivatkozás: 7.1. alfejezet).*

**Szimulációs reprodukciós feltételek.** A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozás és a diagnosztika egyaránt $100\ \mu\text{s}$-os periódussal futott, a kezdeti villamos szög $0^\circ$ volt, a hozzáadott fázisáram-zaj pedig nulla. A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

**Próbapadi feldolgozási elvek és kódelérhetőség.** A nyomatékot Kistler 4503B sorozatú nyomatékmérő, a szögreferenciát az Infineon TLE5014SP16D mágneses szögadó szolgáltatta (7.1.2. alfejezet). A próbapadi statisztikák számításakor minden érvényes minta azonos súlyt kapott, a szórás a teljes vizsgált mintahalmazra vonatkozik, a szenzor nélküli kiválasztás feltétele pedig a becsült szög szerinti visszacsatolás. A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek.

**A próbapadi referenciajelek értelmezési korlátai.** A rendelkezésre álló felvételekben a szögreferencia és a feszültség–áram mintapárok fizikai mintavételi időpontja külön nem azonosítható. Az első gyors ellenőrző hibrid felvételen a $+4000$ és $-4000\ \text{min}^{-1}$ körüli átlagos SMO-szöghiba félösszege $-0{,}29^\circ$, félkülönbsége $-0{,}21^\circ$. Az utóbbi nagysága mintegy $2{,}2\ \mu\text{s}$ időeltolásnak felel meg (7.2. alfejezet). A referencia és a becslő időzítési hozzájárulásának elkülönítéséhez szinkronizált szög-, áram- és PWM-adatok, valamint egymástól függetlenül változtatott fordulatszám és terhelés szükséges.

A nyomatékkövetés értékelése az állandósult ablakokra vonatkozik. A két tekercsrendszer között közel fele-fele arányú megosztás adódott ($\lvert I_{q1}-I_{q2}\rvert<0{,}3\ \text{A}$). A nyomatékmérő lánc (Kistler 4503B) és a szögadó (TLE5014SP16D) fizikai pontossági korlátait a 7.1.2. alfejezet rögzíti, míg a nyomatéklánc független hitelesítéséhez a két tekercsrendszert külön és együttesen terhelő, közös időalapú vizsgálat szükséges.

### F.5.2. A 100 μs-os ellenőrző és végleges méréssorozatok összesítése

Az alapfelvételeket két, $100\ \mu\text{s}$-os szög- és állapottelemetriával rögzített méréssorozat követte: az első ellenőrző sorozat már tartalmazta a Cayley-forgatást és az ági előtöltéseket, míg a végleges sorozat ECU-változata irányváltáskor módosítja a fáziszárt hurok erősítését. Az állapotváltások száma a szomszédos gyors minták eltérő állapotértékeinek száma, míg az ágváltás a HFI és az SMO közötti teljes átmenet.

A forgó hajtásból induló előtöltéssel a tizenkét jelenetes ellenőrző hidegindítási felvételen mind a $12$ jelenet hibakód nélkül futott le: az állóhelyzeti indulás $13{,}91\ \text{ms}$, a 11 forgó indulás ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ alatt zárolt, és a zárolás előtti legnagyobb szöghiba $\le 6{,}5^\circ$ maradt. A $\pm 4000\ \text{min}^{-1}$-es terheletlen szakaszokon a végleges hibrid és nagy sebességű felvételek SMO-hibájának RMS-értéke $0{,}94\ldots 1{,}04^\circ$ között maradt, és az első ellenőrző sorozat nagy sebességű profilján észlelt két átmeneti hibajelzés a végleges sorozatban már nem jelent meg. A végleges sorozat három jellemző terhelési és kormányzási profilját az F-21. ábra, a két gyors sorozat fő felvételeit és az öt kormányzási profil aktív ablakos eredményeit az F-14. táblázat, a hosszú hibrid felvétel szimulációs visszajátszásának idősorát pedig az F-22. ábra mutatja (7.1.3. és 7.6. alfejezet).

![F-21. ábra: A végleges próbapadi terhelési és kormányzási profilok](<../abrak/figures/chapter10/fig_10_2a_bench_profile_overview.png>)

*F-21. ábra: A végleges próbapadi terhelési és kormányzási profilok. A (c) panel sorrendje: parkolás ($120$, $250$ és $350^\circ/\text{s}$), kitérés ($540^\circ/\text{s}$), nyolcas profil.*

**F-14. táblázat: A $100\ \mu\text{s}$-os ellenőrző és végleges méréssorozatok fő felvételei és az öt próbapadi EPS-kormányzási profil szöghiba-statisztikája (zárójelben az első ellenőrző méréssorozat megfelelő értékei, ahol a véglegesített ECU-kód új mérést tartalmaz).**

| Felvétel / Vezetési ciklus | Időtartam [s] | Hibamentes arány [%] | HFI RMS [°] | SMO RMS [°] | Teljes RMS [°] | $100\ \mu\text{s}$ váltási lökés max. (HFI→SMO / SMO→HFI) [°] |
|---|---:|---:|---:|---:|---:|---:|
| Kezdőszög-sorozat — beállt üresjárat / teljes $+10\ \text{N}\,\text{m}$-rel (35 / 48 indítás) | 250,2 (226,4) | 100 | 1,85 / 2,29 (2,04 / 2,61) | — | 1,85 / 2,29 (2,04 / 2,61) | — |
| Hibrid validációs felvétel (46 lépés, végleges / első) | 151,6 (152,0) | 100 | 3,56 (3,56) | 2,96 (3,73) | 3,33 (3,63) | 0,20 / 0,12 (0,33 / 0,37) |
| Hidegindítási ellenőrző felvétel (12 jelenet) | 80,7 | 100 | 3,14 | 3,98 | 3,70 | 2,73 / 0,23 |
| Nagy sebességű felvétel ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$, végleges / első) | 62,9 (63,4) | 100 (99,99) | 5,72 (5,74) | 5,44 (5,97) | 5,58 (5,86) | 0,11 / 0,03 (0,21 / 0,64) |
| Vezetésiciklus-felvétel — teljes mérés (végleges / első) | 122,1 (126,1) | 100 | 4,39 (4,67) | 3,80 (4,12) | 4,02 (4,32) | 0,24 / 0,10 (0,39 / 1,09) |
| ↳ 1. Parkolási kormányzás, $120^\circ/\text{s}$ (aktív ablak) | 35,1 | 100 | 4,22 (4,32) | 3,83 (3,75) | 3,88 (3,81) | — |
| ↳ 2. Parkolási kormányzás, $250^\circ/\text{s}$ (aktív ablak) | 16,8 | 100 | 5,91 (6,28) | 4,04 (4,77) | 4,20 (4,89) | — |
| ↳ 3. Parkolási kormányzás, $350^\circ/\text{s}$ (aktív ablak) | 14,5 | 100 | 6,07 (8,36) | 3,86 (4,69) | 4,06 (5,05) | — |
| ↳ 4. Kitérő manőver, $540^\circ/\text{s}$ (aktív ablak) | 7,9 | 100 | 10,95 (13,57) | 3,21 (3,53) | 4,40 (5,15) | — |
| ↳ 5. Nyolcas alakú profil (aktív ablak) | 35,2 | 100 | 4,78 (4,96) | 3,62 (3,82) | 4,46 (4,64) | — |

![F-22. ábra: A hosszú hibrid felvétel terheletlen és 5 N·m-es szakaszának visszajátszása](<../abrak/figures/chapter10/fig_10_10_m2_mil_replay_s2_s3.png>){width=85%}

*F-22. ábra: A próbapadi és a szimulált szöghiba terheletlen futásban (balra) és $5\ \text{N}\,\text{m}$-es fordulásban (jobbra), a mért fordulatszámmal és nyomatékreferenciával. A pontozott vonalak az átváltásokat, a szürke sáv a kiértékelésből kizárt kezdeti szakaszt jelöli.*

### F.5.3. Terhelésfüggő SMO-eltolás és hatodik felharmonikus

**A terhelésfüggő SMO-eltolás áramsávonként.** A hosszú hibrid felvétel $500\ldots 2500\ \text{min}^{-1}$ közötti sávjainak eredményeit a rövid hibrid és a $\pm 2000\ \text{min}^{-1}$-es profil átlagával az F-15. táblázat veti össze. A sávon belüli szórás $0{,}65\ldots 1{,}18^\circ$, vagyis a hiba főként a munkaponttal együtt változó eltolás. A terheletlen tartományban ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le 2500\ \text{min}^{-1}$) az átlag és a szórás a hosszú hibrid profilban $-0{,}13^\circ$ és $0{,}94^\circ$ (RMS $0{,}95^\circ$), a legfelső sáv ($120\ldots 230\ \text{A}$) viszont a hosszú felvételben csak a $25\ \text{N}\,\text{m}$-es, $500\ldots 1016\ \text{min}^{-1}$-es munkapontokból ($i_q=168\ldots 197\ \text{A}$) áll, így az áram és a fordulatszám hatása ott nem választható szét.

**F-15. táblázat: Az SMO-ág diagnosztikai szöghibája a hosszú hibrid felvételen $500\ldots2500\ \text{min}^{-1}$ között, az $\lvert i_q\rvert$ szerinti sávokban.**

| Áramsáv [A] | Átlag [°] | Szórás [°] | RMS [°] | p95 [°] | Rövid hibrid [°] | ±2000 min⁻¹ [°] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 … 20 | −0,11 | 0,85 | 0,86 | 1,70 | −0,16 | −0,10 |
| 20 … 60 | +3,25 | 0,65 | 3,31 | 4,36 | +3,02 | +3,13 |
| 60 … 120 | +4,14 | 0,67 | 4,19 | 5,25 | +3,40 | +3,89 |
| 120 … 230 | +7,16 | 1,18 | 7,26 | 9,51 | +4,85 | +4,18 |

**A hatodik harmonikus amplitúdóösszesítése.** A próbapadi amplitúdóösszesítésben hat munkaponton a hatodik rend volt a legnagyobb a közölt második, negyedik és hatodik rend közül. A hatodik rend amplitúdója $2{,}17\ldots9{,}00^\circ$ volt, a másodiké legfeljebb $1{,}46^\circ$, a negyediké legfeljebb $0{,}43^\circ$. Az összesítés az egyéb rendeket és a zajt nem tartalmazza.

A próbapadi vizsgálat azonos névleges fordulatszámon és terhelésen hasonlította össze a HFI két változatát. Az egyik az átlagos induktivitástáblát használta, a másik ezt a közös középszögnél számított hatodik harmonikus korrekcióval egészítette ki. Az F-16. táblázat a próbapadi vizsgálatokon rögzített amplitúdókat közli. A százalékos csökkenés alapja a korrekció nélküli amplitúdó.

**F-16. táblázat: A diagnosztikai villamos szöghiba hatodik harmonikusának amplitúdója három névleges munkaponton, $50\ \text{min}^{-1}$ fordulatszámon.**

| Nyomaték [N m] | Korrekció nélkül [°] | Korrekcióval [°] | Csökkenés [%] |
|---:|---:|---:|---:|
| 0 | 6,09 | 1,74 | 71 |
| 5 | 7,32 | 3,12 | 57 |
| 15 | 9,00 | 4,13 | 54 |
