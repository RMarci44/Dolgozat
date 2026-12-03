# 2. IPMSM motor modellezése és mezőorientált szabályozása

A szenzor nélküli helyzetbecslő és az áramszabályozó tervezéséhez olyan matematikai motormodellre van szükség, amely a nyomatékképzést, az alapharmonikus feszültségegyensúlyt és a nagyfrekvenciás gerjesztésre adott kisjelű áramválaszt egyaránt leírja. A vizsgált belső állandómágneses szinkronmotornak (IPMSM) két háromfázisú tekercsrendszere van (angolul *dual three-phase*, a továbbiakban kéttekercselésű motor). A 2.1. alfejezet a motor felépítéséből vezeti le az állórészhez és a forgórészhez rögzített koordinátarendszerben érvényes állapotegyenleteket. A mágneses telítődés hatását a differenciális induktivitásmátrix írja le. A második rész (2.2. alfejezet) erre a modellre építve ismerteti a hajtás mezőorientált szabályozását (FOC), a munkaponti áramreferencia-képzést és az inverter nemlinearitásainak hatását.

## 2.1. IPMSM motorok modellezése

A belső állandómágneses szinkronmotorokban a forgórészbe süllyesztett mágnesek irányfüggő mágneses vezetőképességet (szalienciát) hoznak létre. Kis áramoknál a gép viselkedése állandó hossz- és keresztirányú induktivitásokkal ($L_d, L_q$) közelíthető. A vizsgált szervokormány-hajtás nagyáramú üzemi tartományában a vasmag telítődése, a két tengely közötti kereszttelítődés és a horonygeometriából eredő térbeli felharmonikusok jelentősen megváltoztatják a mágneses kört [[39]](https://doi.org/10.1109/TIA.2003.816538), [[24]](https://doi.org/10.1109/IAS.1998.732255). Az alábbi levezetés ezért az általános, áram- és szögfüggő fluxuskapcsolódásból indul ki, amelynek jelleggörbéit a 3. fejezet mérései határozzák meg.

### 2.1.1. A vizsgált motor és a modell feltételei

Az EPS-motor modelljében 12 horony, nyolc beágyazott mágnes és $p=4$ póluspár szerepel (2-1. ábra). Az ABC ($H1$) és az UVW ($H2$) háromfázisú tekercsrendszert külön inverter táplálja. A két tekercsrendszer egy-egy $180^\circ$-os, egymással szemközti mechanikai szektort foglal el. Nyomatékuk a közös forgórészen összeadódik. Közös hornyok hiányában a villamos modell egy rendszerre készül, a szektorok közötti szórt csatolás elhanyagolásával.

![2-1. ábra: Az EPS-motor keresztmetszete](<../abrak/figures/chapter2/fig_2_1b_eps_motor_cross_section.png>)

*2-1. ábra: A vizsgált motor geometriai modellje. A nyilak a mágnesek mágnesezési irányát jelölik.*

A 2-2. ábrán látható hajtásban a nyomatékérzékelő a vezető által a kormánykerékre kifejtett nyomatékról ad jelet az elektronikus vezérlőegységnek (ECU). Az ECU futtatja a mezőorientált szabályozást és a szenzor nélküli becslőt. A kéttekercselésű inverter $28\ \text{V}$-ról táplálja a motort, amely a kormányáttételen keresztül fejti ki nyomatékát. Az Infineon TLE5014SP16D szögadó szenzor nélküli üzemben csak diagnosztikai referencia (jellemzői: 7.1.2. alfejezet).

![2-2. ábra: Az EPS hajtáslánca és rendszerarchitektúrája](<../abrak/figures/chapter2/fig_5_15_eps_drivetrain_architecture.png>)

*2-2. ábra: A villamos szervokormány hajtáslánca.*

A $2\times3$ fázisú inverter villamos topológiáját a 2-3. ábra szemlélteti. Közös $28\ \text{V}$-os közbenső köri sínről és kondenzátorról két független, hatkapcsolós háromfázisú MOSFET-híd táplálja a csillagba kötött ABC ($H1$) és UVW ($H2$) tekercsrendszereket. A két csillagpont ($N_1$ és $N_2$) villamosan elszigetelt egymástól, mindkét hídkimeneten önálló fázisáram-mérés működik, így egycsatornás hiba esetén az ép tekercsrendszer tovább üzemeltethető.

![2-3. ábra: A 2×3 fázisú inverter és a két csillagba kötött tekercsrendszer topológiája](<../abrak/figures/chapter2/fig_2_3_dual_three_phase_inverter_topology.png>)

*2-3. ábra: A két független háromfázisú MOSFET-híd és az elszigetelt csillagpontú ABC ($H1$), illetve UVW ($H2$) tekercsrendszerek villamos topológiája.*

A modell eredő ellenállása a tekercs-, a csatlakozási és a félvezető híd ellenállását is tartalmazza: $R_\Sigma(T)=R_s(T)+R_{\mathrm{csatl}}(T)+R_{\mathrm{FET}}(T)$ (3.2. alfejezet). A hajtás fő adatait a 2-1. táblázat foglalja össze.

**2-1. táblázat: A vizsgált hajtás és a modell főbb adatai.**

| Adat | Érték |
|:---|:---|
| Póluspárszám, mágnesek száma | $p=4$, 8 beágyazott állandómágnes |
| Állórészhornyok száma, tekercsrendszerek | 12 horony, 24 tekercsoldal, két független háromfázisú rendszer |
| Közbenső köri feszültség | $28\ \text{V}$ névleges üzemi érték ($24\ \text{V}$-os haszongépjárműves hálózat generátoros üzemi feszültsége) |
| Áramhatárok (csatornánként) | Névleges (folyamatos) fázisáram: $55\ \text{A}_{\mathrm{eff}}$ ($\|\mathbf i_{dq}\|\approx 77{,}8\ \text{A}$ csúcs), rövid idejű fázisáram: $130\ \text{A}_{\mathrm{eff}}$ ($\|\mathbf i_{dq}\|\approx 183{,}8\ \text{A}$ csúcs), szoftveres $dq$ áramvektor-korlát: $\|\mathbf i_{dq}\|_{\max}=230\ \text{A}$ ($\approx 162{,}6\ \text{A}_{\mathrm{eff}}$) |
| Fordulatszám-adatok | Névleges (folyamatos): $1245\ \text{min}^{-1}$, csúcsteljesítményhez tartozó: $2040\ \text{min}^{-1}$, maximális: $4000\ \text{min}^{-1}$ |
| Teljesítmény és nyomatékhatárok (két tekercsrendszer összege) | Névleges (folyamatos): $1{,}25\ \text{kW}$, $9{,}60\ \text{N}\,\text{m}$, rövid idejű csúcs: $4{,}5\ \text{kW}$, $21{,}09\ \text{N}\,\text{m}$, szabályozói nyomatékkorlát: $24\ \text{N}\,\text{m}$ |
| Permanensmágnes-fluxuskapcsolódás, $\Psi_{\mathrm{PM}}$ | $12{,}482\ \text{mWb}$ (azonosított zérus áramú érték, a tervezési adatlapon $12{,}62\ \text{mWb}$) |
| Differenciális induktivitások, $L_{dd}, L_{qq}$ | Zérus áramnál: $L_{dd}=46{,}7\ \mu\text{H}$, $L_{qq}=84{,}1\ \mu\text{H}$, mezőgyengítési pontban $(-140\ \text{A},0\ \text{A})$: $L_{dd}=84{,}7\ \mu\text{H}$, $L_{qq}=101{,}1\ \mu\text{H}$ |
| Tehetetlenségi nyomaték, $J_m$ | $0{,}002\ \text{kg}\,\text{m}^2$ (az adatlap $\approx 0{,}0018\ \text{kg}\,\text{m}^2$ értékének kerekítése) |
| Áramhurok mintavételi ideje, impulzusszélesség-modulációs (PWM) frekvencia | $100\ \mu\text{s}$, $10\ \text{kHz}$ |
| Fázisellenállás ($22\,{}^\circ\text{C}$-on) | Tekercsellenállás: $R_s=6{,}43\ \text{m}\Omega$ ($22{,}4\ \mu\Omega/\text{K}$), csatlakozásokkal és félvezető híddal vett eredő: $R_\Sigma=7{,}82\ \text{m}\Omega$ (3.2. alfejezet) |

**Szaliencia és reluktanciaelv.** A beágyazott mágnesek miatt a $d$ tengelyű fluxus a kis permeabilitású mágnesen és fluxusgátakon, a $q$ tengelyű fluxus ezeket megkerülve, vasban záródik [[17]](https://doi.org/10.1109/TIA.1986.4504786). Így telítetlenül $\mathcal R_q<\mathcal R_d$, ezért az $L=N^2/\mathcal R$ szerint $L_q>L_d$ ($N$ a menetszám). A szalienciaarány:

$$
\xi=\frac{L_q}{L_d}>1 .
\tag{2.1}
$$

Az $L_q>L_d$ viszony telítésfüggő, ezért munkapontonként ellenőrizendő. A szaliencia egyrészt reluktancianyomatékot hoz létre, amely a maximális nyomaték/áram (MTPA, 2.2.2. alfejezet) vezérlés alapja, másrészt álló helyzetben is helyzetinformációt ad [[20]](https://doi.org/10.1109/28.703973). A geometria $\theta_e$ és $\theta_e+\pi$ helyzetben azonos, ezért a szaliencia a $d$ tengely irányát adja meg, a két mágneses pólus megkülönböztetéséhez pedig a telítési aszimmetria szolgáltat információt.

### 2.1.2. Koordinátarendszerek és skálázás

Az amplitúdóinvariáns Clarke-transzformáció egy háromfázisú tekercsrendszerre vonatkozik. Az $a,b,c$ fázisok a $H1$, az $u,v,w$ fázisok a $H2$ tekercsrendszerhez tartoznak. A transzformáció a $120^\circ$-kal eltolt fázismennyiségeket az állórészi, ortogonális $\alpha\beta$ rendszerbe képezi. Szimmetrikus, zérussorrend nélküli áramra ($i_a+i_b+i_c=0$): $i_\alpha=\tfrac23(i_a-\tfrac12i_b-\tfrac12i_c)=i_a$, $i_\beta=\tfrac1{\sqrt3}(i_b-i_c)$. A Park-transzformáció az $\alpha\beta$ rendszert a forgórész $\theta_e=p\theta_m$ villamos szögével forgó $dq$ rendszerbe viszi, ahol az állandósult szinuszos mennyiségek állandó komponensekké válnak:

$$
\begin{gathered}
\mathbf P(\theta_e)=
\begin{bmatrix}\cos\theta_e&-\sin\theta_e\\
\sin\theta_e&\cos\theta_e\end{bmatrix},\\
\mathbf x_{\alpha\beta}=\mathbf P(\theta_e)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf P^T(\theta_e)\mathbf x_{\alpha\beta}.
\end{gathered}
\tag{2.2}
$$

A forgó rendszer időderiváltja $\dot{\mathbf P}=\omega_e\mathbf P\mathbf J$, ahol $\mathbf J=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ a $+90^\circ$-os forgatómátrix. A mechanikai és villamos mennyiségek kapcsolata $\theta_e=p\theta_m$, $\omega_e=p\omega_m$. A $\tfrac23$-os Clarke-normálás miatt a $dq$ vektor hossza a fázismennyiség csúcsértéke. A teljesítményben ezért $\tfrac32$ szorzó szerepel: $p_{\mathrm{el}}=\tfrac32(u_di_d+u_qi_q)=\tfrac32\mathbf u_{dq}^T\mathbf i_{dq}$ [[16]](https://doi.org/10.1002/9780470876541).

A $W(x)$ operátor a szöget a $[0;2\pi)$, a $W_\pi(x)$ a szögkülönbséget a $[-\pi;\pi)$ tartományba hajtja vissza (a fő rövidítéseket és jelöléseket az F.2. függelék F-1. és F-2. táblázata foglalja össze).

### 2.1.3. Teljes fluxusmodell és áramdinamika

Egy háromfázisú tekercsrendszer állórészi feszültségegyenlete $\mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}+\dot{\boldsymbol\lambda}_{\alpha\beta}$. A (2.2) Park-transzformációval és $\dot{\mathbf P}(\theta_e)=\omega_e\mathbf P(\theta_e)\mathbf J$ időderiváltjával a forgó $dq$ rendszer általános feszültségegyenlete [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541):

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\dot{\boldsymbol\lambda}_{dq}
+\omega_e\mathbf J\boldsymbol\lambda_{dq}.
\tag{2.3}
$$

A telítődés és a kereszttelítődés miatt az átlagfluxus ($\bar{\boldsymbol\lambda}(\mathbf i_{dq})$) nemlineárisan függ az áramtól. Erre páros rendű térbeli fluxus-felharmonikusok rakódnak. Forrásuk a fázisaszimmetria ($2\theta_e$), az egytekercses gerjesztés félkerületi aszimmetriája ($4\theta_e$), valamint a $12$ horony és a $8$ pólus kölcsönhatása ($6\theta_e$). A $h\in\{2,4,6\}$ rendű összetevőket a 3.4. alfejezet tárgyalja, a teljes kifejezést az F.3.1. alfejezet adja meg [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541), [[98]](https://doi.org/10.1109/TPEL.2021.3084558). A fluxus időderiváltját a láncszabály $\dot{\boldsymbol\lambda}_{dq}=\mathbf L_{dq}\dot{\mathbf i}_{dq}+\omega_e(\partial\boldsymbol\lambda_{dq}/\partial\theta_e)$ alakban bontja fel, ahol $\mathbf L_{dq}$ a $2\times2$-es differenciális induktivitásmátrix:

$$
\mathbf L_{dq}=
\left.\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{2.4}
$$

Behelyettesítve adódik a forgó $dq$ rendszerű áramdinamikai egyenlet:

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\mathbf L_{dq}\dot{\mathbf i}_{dq}
+\omega_e\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}\right).
\tag{2.5}
$$

A (2.5) egyenletet balról $\mathbf P(\theta_e)$-vel szorozva és a $\dot{\mathbf i}_{dq}=\mathbf P^T(\theta_e)\dot{\mathbf i}_{\alpha\beta}-\omega_e\mathbf J\mathbf i_{dq}$ összefüggést behelyettesítve adódik az állórészi induktivitásmátrixszal ($\mathbf L_{\alpha\beta}=\mathbf P\mathbf L_{dq}\mathbf P^T$) felírt állapotegyenlet:

$$
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}
+\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}
+\omega_e\mathbf P(\theta_e)\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}
-\mathbf L_{dq}\mathbf J\mathbf i_{dq}\right).
\tag{2.6}
$$

A zárójelbeli tag a $\mathbf w_{dq}$ sebességi vektor. A (2.3), (2.5) és (2.6) együtt adja a 3. fejezet azonosítási, a 4–5. fejezet megfigyelői és a 6. fejezet szimulációs modelljét.

**A lineáris, telítetlen határeset.** Szögfüggetlen fluxustérkép, zérus kereszttagok és állandó $L_d$, $L_q$ mellett:

$$
\lambda_d=L_di_d+\Psi_{\mathrm{PM}},\qquad \lambda_q=L_qi_q .
\tag{2.7}
$$

Ekkor a (2.5) egyenlet $u_d=R_si_d+L_d\dot i_d-\omega_eL_qi_q$ és $u_q=R_si_q+L_q\dot i_q+\omega_eL_di_d+\omega_e\Psi_{\mathrm{PM}}$ alakú, és nagy fordulatszámon az $\omega_e\Psi_{\mathrm{PM}}$ feszültségnövekedés miatt negatív $i_d$ áramú mezőgyengítés szükséges. A vizsgált nagy áramsűrűségű EPS-motoron azonban ez a lineáris kép nagy nyomatéknál felborul: a keresztirányú $L_{qq}$ differenciális induktivitás a vasmag telítődése miatt a harmadára eshet vissza, a kereszttelítődés ($L_{dq}$) pedig akár $\pm45^\circ$-kal elforgatja az anizotrópia főtengelyét (3.6. és 4.7. alfejezet). A szenzor nélküli becslő ezért a teljes (2.4)–(2.6) nemlineáris leírást igényli.

### 2.1.4. Nyomaték és mechanika

Az áramfüggő mágneses koenergiából számított teljes pillanatnyi nyomaték tartalmazza a szögderiváltas fogazási és reluktancia-összetevőt is [[15]](https://doi.org/10.1002/9781118524336), [[57]](https://doi.org/10.1109/CDC.2014.7040330). A szögátlagolt fluxustérképben a szögderivált nulla, így egy tekercsrendszer munkaponti átlagnyomatéka, illetve annak (2.7) szerinti lineáris felbontása [[17]](https://doi.org/10.1109/TIA.1986.4504786), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
T_{e,1}=\frac32p(\lambda_di_q-\lambda_qi_d),
\tag{2.8}
$$

$$
T_{e,1}=\frac32p\left[\Psi_{\mathrm{PM}}i_q+(L_d-L_q)i_di_q\right].
\tag{2.9}
$$

Az első tag az $i_q$-val arányos mágnesnyomaték, a második a reluktancianyomaték, amely $L_d<L_q$ és $i_d<0$ mellett növeli az eredő nyomatékot. A két tekercsrendszer összegzett $T_{e,\Sigma}=T_{e,1}+T_{e,2}$ nyomatékából, a $T_L$ terhelőnyomatékból és a $B$ viszkózus csillapításból a forgórész mozgásegyenlete $J_m\dot\omega_m=T_{e,\Sigma}-T_L-B\omega_m$ (F.3.1. alfejezet).

### 2.1.5. Mágneses telítődés és inverter-nemlinearitások

Telítődő vasmagban a látszólagos (szekáns) induktivitástól ($L_{q,\mathrm{app}}=\lambda_q/i_q$) elválik a (2.4) differenciális induktivitásmátrix [[15]](https://doi.org/10.1002/9781118524336), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). Konzervatív mezőben a mátrix szimmetrikus ($L_{dq}=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538) és pozitív definit ($L_{dd}>0$, $L_{dd}L_{qq}-L_{dq}^2>0$). A kísérleti térképeken mutatkozó látszólagos aszimmetria az ellenállás- és inverterhibára utal (3.6. és 5.1.2. alfejezet).

A komplementer hídági kapcsolók közötti $t_d$ holtidő [[26]](https://doi.org/10.1109/63.486169) a fázisáram előjelétől függő átlagos feszültséghibát okoz:

$$
\Delta v_x\approx-\operatorname{sgn}(i_x)\,d_{dt}U_{\mathrm{DC}},
\qquad d_{dt}=\frac{t_d}{T_{\mathrm{PWM}}},
\qquad x\in\{a,b,c\}.
\tag{2.10}
$$

ahol $T_{\mathrm{PWM}}=1/f_{\mathrm{PWM}}$ a kapcsolási periódusidő, $U_{\mathrm{DC}}$ pedig a közbenső köri feszültség. Az áram előjelváltásai miatt a $dq$ rendszerben hatodik rendű feszültséghullámosság is megjelenik, amely kis sebességen és azonosításkor külön kompenzációt igényel.

### 2.1.6. A nagyfrekvenciás áramválasz

Álló helyzetben és kis fordulatszámon a rotorhelyzet nagyfrekvenciás feszültséginjektálással ($\mathbf u_{\alpha\beta,h}$) becsülhető [[20]](https://doi.org/10.1109/28.703973). Szimmetrikus $\mathbf L_{dq}$ mátrix ($L_{dq}=L_{qd}$) esetén a (2.2) hasonlósági forgatás $2\theta_e$-vel változó állórészi mátrixot ad [[23]](https://doi.org/10.1109/TIA.2006.882646):

$$
\begin{gathered}
\mathbf L_{\alpha\beta}(\mathbf i_{dq},\theta_e)
=\mathbf P(\theta_e)\mathbf L_{dq}\mathbf P^T(\theta_e)
=L_\Sigma\mathbf I
+L_\Delta\begin{bmatrix}\cos2\theta_e&\sin2\theta_e\\\sin2\theta_e&-\cos2\theta_e\end{bmatrix}
\\
{}+L_{dq}\begin{bmatrix}-\sin2\theta_e&\cos2\theta_e\\\cos2\theta_e&\sin2\theta_e\end{bmatrix},
\end{gathered}
\tag{2.11}
$$

ahol $L_\Sigma=(L_{dd}+L_{qq})/2$ és $L_\Delta=(L_{dd}-L_{qq})/2$. Nagy frekvencián és kis fordulatszámon a (2.6) injektált különbségi egyenletéből az ohmos és sebességfüggő tag elhagyható, így a munkaponti $\mathbf L_{\alpha\beta,0}$ induktivitásmátrixszal a $T_h$ lépés alatti áramnövekmény [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552):

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\mathbf L_{\alpha\beta,0}^{-1}
\int_t^{t+T_h}\mathbf u_{\alpha\beta,h}(\tau)\,\mathrm d\tau
\approx T_h\mathbf L_{\alpha\beta,0}^{-1}\mathbf u_{\alpha\beta,h}.
\tag{2.12}
$$

Kereszttelítődéskor ($L_{dq}\ne 0$) a kisebb induktivitású főtengely $\psi_{\min}=-\varphi_\Delta\pmod\pi$ szöggel elfordul, ahol $\varphi_\Delta=\tfrac12\operatorname{atan2}(2L_{dq},L_{qq}-L_{dd})$ (4.4. és 5.1.2. alfejezet) [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361). Közel izotróp munkapontban ($L_\Delta\approx 0$, $L_{dq}\approx 0$) a szögérzékenység gyenge. Ezek mellett az áramválaszt az örvényáramok [[31]](https://doi.org/10.1109/TIA.2008.921380), a holtidő és a mintavétel [[33]](https://doi.org/10.1109/TIA.2005.844411) is módosítja.

### Hivatkozott szakirodalom

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, Hoboken, NJ, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman és T. W. Neumann: „Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives”. *IEEE Transactions on Industry Applications*, IA-22(4), 738–747, 1986, doi: [10.1109/TIA.1986.4504786](https://doi.org/10.1109/TIA.1986.4504786).
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002, doi: [10.1109/TIA.2002.803013](https://doi.org/10.1109/TIA.2002.803013).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[24]](https://doi.org/10.1109/IAS.1998.732255)** N. Bianchi és S. Bolognani: „Magnetic models of saturated interior permanent magnet motors based on finite element analysis”. *Conference Record of the 1998 IEEE Industry Applications Conference (IAS)*, 1, 27–34, 1998, doi: [10.1109/IAS.1998.732255](https://doi.org/10.1109/IAS.1998.732255).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[31]](https://doi.org/10.1109/TIA.2008.921380)** F. Briz, M. W. Degner, J. M. Guerrero és A. B. Diez: „Temperature Estimation in Inverter-Fed Machines Using High-Frequency Carrier Signal Injection”. *IEEE Transactions on Industry Applications*, 44(3), 799–808, 2008, doi: [10.1109/TIA.2008.921380](https://doi.org/10.1109/TIA.2008.921380).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control (CDC)*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[92]](https://doi.org/10.1109/TEC.2021.3093361)** B. Shuang, Z. Q. Zhu és X. Wu: „Improved Cross-coupling Effect Compensation Method for Sensorless Control of IPMSM With High Frequency Voltage Injection”. *IEEE Transactions on Energy Conversion*, 37(1), 347–358, 2022, doi: [10.1109/TEC.2021.3093361](https://doi.org/10.1109/TEC.2021.3093361).
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021, doi: [10.1109/TPEL.2021.3084558](https://doi.org/10.1109/TPEL.2021.3084558).
