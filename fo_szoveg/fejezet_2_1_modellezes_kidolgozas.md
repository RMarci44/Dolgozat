# 5. IPMSM motor modellezése és mezőorientált szabályozása

A szenzor nélküli helyzetbecslő és az áramszabályozó tervezéséhez olyan matematikai motormodellre van szükség, amely a nyomatékképzést, az alapharmonikus feszültségegyensúlyt és a nagyfrekvenciás gerjesztésre adott kisjelű áramválaszt egységes keretben írja le. A fejezet első része (5.1. alfejezet) a vizsgált kéttekercselésű belső állandómágneses szinkronmotor (IPMSM) fizikai felépítéséből kiindulva vezeti le az álló és a forgórészhez rögzített koordináta-rendszerbeli állapotegyenleteket, majd a mágneses telítődést a differenciális induktivitásmátrixszal veszi figyelembe. A második rész (5.2. alfejezet) erre a modellre építve ismerteti a hajtás mezőorientált szabályozását (FOC), a munkaponti áramreferencia-képzést és az inverter nemlinearitásainak hatását.

## 5.1. IPMSM motorok modellezése

A belső állandómágneses szinkronmotorokban a forgórészbe süllyesztett mágnesek irányfüggő mágneses vezetőképességet (szalienciát) hoznak létre. Kis áramoknál a gép viselkedése állandó hossz- és keresztirányú induktivitásokkal ($L_d, L_q$) is közelíthető, a vizsgált szervokormány-hajtás nagyáramú üzemi tartományában azonban a vasmag telítődése, a két tengely közötti kereszttelítődés és a horonygeometriából eredő térbeli felharmonikusok jelentősen megváltoztatják a mágneses kört [[39]](https://doi.org/10.1109/TIA.2003.816538), [[24]](https://doi.org/10.1109/IAS.1998.732255). Az alábbi levezetés ezért az általános, áram- és szögfüggő fluxuskapcsolódásból indul ki, amelynek jelleggörbéit a 6. fejezet mérései határozzák meg.

### 5.1.1. A vizsgált motor és a modell feltételei

Az EPS-motor modelljében 12 horony, nyolc beágyazott mágnes és $p=4$ póluspár szerepel (5-1. ábra). Az ABC és UVW háromfázisú tekercsrendszer külön invertert kap, egymással szemközti, $180^\circ$-os mechanikai szektorban helyezkedik el, nyomatékuk a közös forgórészen összeadódik. Közös hornyok hiányában a villamos modell egy rendszerre készül, a szektorok közötti szórt csatolás elhanyagolásával.

![5-1. ábra: Az EPS-motor keresztmetszete](<../abrak/figures/chapter2/fig_2_1b_eps_motor_cross_section.png>)

*5-1. ábra: A vizsgált motor típusának geometriai modellje. Az ABC és UVW jelölések a két háromfázisú tekercsrendszert, a nyilak a mágnesek mágnesezési irányát jelölik.*

Az 5-2. ábrán a kormánykerék és a nyomatékérzékelő nyomatékigénye az elektronikus vezérlőegységhez (ECU) jut. Az ECU futtatja a mezőorientált szabályozást és a szenzor nélküli becslőt. A kétrendszerű inverter $28\ \text{V}$-ról táplálja a motort, amely a kormányáttételen keresztül fejti ki nyomatékát. Az Infineon TLE5014SP16D szögadó szenzor nélküli üzemben csak diagnosztikai referencia (jellemzői: 10.1.2. alfejezet).

![5-2. ábra: Az EPS hajtáslánca és rendszerarchitektúrája](<../abrak/figures/chapter2/fig_5_15_eps_drivetrain_architecture.png>)

*5-2. ábra: Az elektromos szervokormány hajtáslánca. A szaggatott vonal a referenciaként használt szögérzékelőt jelöli.*

A modell eredő ellenállása a tekercs-, csatlakozási és félvezető-híd-ellenállást tartalmazza: $R_\Sigma(T)=R_s(T)+R_{\mathrm{csatl}}(T)+R_{\mathrm{FET}}(T)$ (6.2. alfejezet). A hajtás fő adatait az 5-1. táblázat foglalja össze.

*5-1. táblázat: A vizsgált hajtás és a modell főbb adatai.*

| Adat | Érték |
|:---|:---|
| Póluspárszám, mágnesek száma | $p=4$, 8 beágyazott állandómágnes (kétszeresen lépcsőzött ferdeségű forgórész) |
| Állórészhornyok száma, tekercsrendszerek | 12 horony, 24 tekercsoldal, két független háromfázisú rendszer |
| Közbenső köri feszültség | $28\ \text{V}$ névleges üzemi érték ($24\ \text{V}$-os haszongépjárműves hálózat generátoros üzemi feszültsége), a 9. fejezet $24\ \text{V}$ és $32\ \text{V}$ értékkel vizsgálja az érzékenységet |
| Áramhatárok (csatornánként) | Névleges (folyamatos) fázisáram: $55\ \text{A}_{\mathrm{eff}}$ ($\|\mathbf i_{dq}\|\approx 77{,}8\ \text{A}$ csúcs), rövid idejű fázisáram: $130\ \text{A}_{\mathrm{eff}}$ ($\|\mathbf i_{dq}\|\approx 183{,}8\ \text{A}$ csúcs), szoftveres $dq$ áramvektor-korlát: $\|\mathbf i_{dq}\|_{\max}=230\ \text{A}$ ($\approx 162{,}6\ \text{A}_{\mathrm{eff}}$) |
| Fordulatszám-adatok | Névleges (folyamatos): $1245\ \text{min}^{-1}$, csúcsteljesítményhez tartozó: $2040\ \text{min}^{-1}$, maximális: $4000\ \text{min}^{-1}$ |
| Teljesítmény és nyomatékhatárok (két tekercsrendszer összege) | Névleges (folyamatos): $1{,}25\ \text{kW}$, $9{,}60\ \text{N}\,\text{m}$, rövid idejű csúcs: $4{,}5\ \text{kW}$, $21{,}09\ \text{N}\,\text{m}$, szabályozói nyomatékkorlát: $24\ \text{N}\,\text{m}$ ($12\ \text{N}\,\text{m}$/csatorna) |
| Permanensmágnes-fluxuskapcsolódás, $\Psi_{\mathrm{PM}}$ |$12{,}482\ \text{mWb}$ (a 6. fejezet azonosított zérus áramú értéke, a tervezési adatlapon $12{,}62\ \text{mWb}$) |
| Differenciális induktivitások, $L_{dd}, L_{qq}$ | Zérus áramnál $(0\ \text{A},0\ \text{A})$: $L_{dd}=46{,}7\ \mu\text{H}$, $L_{qq}=84{,}1\ \mu\text{H}$ (mágnes által előmágnesezett), mezőgyengítési munkapontban $(-140\ \text{A},0\ \text{A})$: $L_{dd}=84{,}7\ \mu\text{H}$, $L_{qq}=101{,}1\ \mu\text{H}$ |
| Tehetetlenségi nyomaték, $J_m$ | $0{,}002\ \text{kg}\,\text{m}^2$ (az adatlap $\approx 0{,}0018\ \text{kg}\,\text{m}^2$ értékének kerekítése) |
| Áramhurok mintavételi ideje, impulzusszélesség-modulációs (PWM) frekvencia | $100\ \mu\text{s}$, $10\ \text{kHz}$ |
| Fázisellenállás ($22\,{}^\circ\text{C}$-on) | Tekercsellenállás: $R_s=6{,}43\ \text{m}\Omega$ ($22{,}4\ \mu\Omega/\text{K}$), csatlakozásokkal és félvezető-híddal vett eredő: $R_\Sigma=7{,}82\ \text{m}\Omega$ (6.2. alfejezet) |

**Szaliencia és reluktancia-elv.**

A beágyazott mágnesek miatt a $d$ tengelyű fluxus a kis permeabilitású mágnesen és fluxusgátakon, a $q$ tengelyű fluxus ezeket megkerülve, vasban záródik [[17]](https://doi.org/10.1109/TIA.1986.4504786). Így telítetlenül $\mathcal R_q<\mathcal R_d$, ezért az $L=N^2/\mathcal R$ szerint $L_q>L_d$ ($N$ a menetszám). A szalienciaarány:

$$
\xi=\frac{L_q}{L_d}>1 .
\tag{5.5}
$$

Az $L_q>L_d$ viszony telítésfüggő, ezért munkapontonként ellenőrizendő. A szaliencia egyrészt reluktancianyomatékot hoz létre, amely az MTPA (5.2.2. alfejezet) alapja, másrészt álló helyzetben is helyzetinformációt ad [[20]](https://doi.org/10.1109/28.703973). A geometria $\theta_e$ és $\theta_e+\pi$ helyzetben azonos, ezért önmagában csak a $d$ tengely iránya határozható meg. Az északi és déli pólus megkülönböztetéséhez telítési aszimmetria kell.

### 5.1.2. Koordinátarendszerek és skálázás

Az amplitúdóinvariáns Clarke-transzformáció a $120^\circ$-kal eltolt $a,b,c$ mennyiségeket az állórészi, ortogonális $\alpha\beta$ rendszerbe képezi. Szimmetrikus, zérussorrend nélküli áramra ($i_a+i_b+i_c=0$): $i_\alpha=\tfrac23(i_a-\tfrac12i_b-\tfrac12i_c)=i_a$, $i_\beta=\tfrac1{\sqrt3}(i_b-i_c)$. A Park-transzformáció az $\alpha\beta$ rendszert a forgórész $\theta_e=p\theta_m$ villamos szögével forgó $dq$ rendszerbe viszi, ahol az állandósult szinuszos mennyiségek állandó komponensekké válnak:

$$
\mathbf P(\theta_e)=
\begin{bmatrix}\cos\theta_e&-\sin\theta_e\\
\sin\theta_e&\cos\theta_e\end{bmatrix},
\qquad
\mathbf x_{\alpha\beta}=\mathbf P(\theta_e)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf P^T(\theta_e)\mathbf x_{\alpha\beta}.
\tag{5.17}
$$

A forgó rendszer deriváltja $\dot{\mathbf P}=\omega_e\mathbf P\mathbf J$, ahol $\mathbf J=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ a $+90^\circ$-os forgató mátrix. A mechanikai és villamos mennyiségek kapcsolata $\theta_e=p\theta_m$, $\omega_e=p\omega_m$. A $\tfrac23$-os Clarke-normálás miatt a $dq$ vektor hossza a fázismennyiség csúcsértéke. A teljesítményben ezért $\tfrac32$ szorzó szerepel: $p_{\mathrm{el}}=\tfrac32(u_di_d+u_qi_q)=\tfrac32\mathbf u_{dq}^T\mathbf i_{dq}$ [[16]](https://doi.org/10.1002/9780470876541).

A $W(x)$ operátor a szöget a $[0;2\pi)$, a $W_\pi(x)$ a szögkülönbséget a $[-\pi;\pi)$ tartományba hajtja vissza.

### 5.1.3. Teljes fluxusmodell és áramdinamika

Egy háromfázisú tekercsrendszer állórészi feszültségegyenlete az $\alpha\beta$ koordináta-rendszerben az ohmos feszültségesés és a $\boldsymbol\lambda_{\alpha\beta}$ fluxuskapcsolódás időderiváltjának összege, $\mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}+\dot{\boldsymbol\lambda}_{\alpha\beta}$. A (5.17) Park-transzformációt és a $\dot{\mathbf P}(\theta_e)=\omega_e\mathbf P(\theta_e)\mathbf J$ deriváltat alkalmazva a forgó $dq$ rendszer általános feszültségegyenlete [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541):

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\frac{d\boldsymbol\lambda_{dq}}{dt}
+\omega_e\mathbf J\boldsymbol\lambda_{dq}.
\tag{5.26}
$$

Itt $\boldsymbol\lambda_{dq}=[\lambda_d,\lambda_q]^T$ a forgórészhez kötött fluxuskapcsolódás-vektor, $\omega_e\mathbf J\boldsymbol\lambda_{dq}=[-\omega_e\lambda_q,\,\omega_e\lambda_d]^T$ pedig a koordináta-rendszer forgásából származó mozgási indukált feszültség. Ideális, telítetlen és térbeli felharmonikusoktól mentes gépben a $\boldsymbol\lambda_{dq}$ fluxus csak az áramoktól függene, a valóságos IPMSM-ben azonban a vasmag telítődése és a tengelyek közötti kereszttelítődés miatt az átlagfluxus nemlineáris felületet alkot az $(i_d,i_q)$ áramsíkon, amelyre a hornyolásból és a lokális mágneses telítésből eredő, a $\theta_e$ villamos szöggel periodikus hullámosság szuperponálódik. E két hatást a teljes fluxusmodell egy szögátlagolt alapfelület ($\bar{\boldsymbol\lambda}(\mathbf i_{dq})$) és árammunkaponttól függő Fourier-együtthatók összegeként írja le:

$$
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)\right],
\qquad \mathcal H=\{2,4,6\}.
\tag{5.31}
$$

A $h\in\{2,4,6\}$ harmonikus rendek a $\theta_e$ villamos szögre vonatkoznak, az $\mathbf a_h=[a_{d,h},a_{q,h}]^T$ és $\mathbf b_h=[b_{d,h},b_{q,h}]^T$ pedig a koszinuszos és szinuszos fluxusegyütthatók kételemű vektorai, amelyek kísérleti azonosítását a 6.4. alfejezet tárgyalja. Mivel a $dq$ koordináta-rendszer a $+\theta_e$ alapharmonikussal szinkronban forog, az állórészhez kötött térbeli felharmonikusok és fázisaszimmetriák a forgó keretbe transzformálva páros villamos rendű ($2\theta_e, 4\theta_e, 6\theta_e$) fluxushullámzásként jelennek meg [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541), [[98]](https://doi.org/10.1109/TPEL.2021.3084558):
- **2. rend ($2\theta_e$):** az állórész fázisai közötti ellenállás-, holtidő- vagy áramszenzor-aszimmetriából eredő, $-\theta_e$ irányban forgó (negatív sorrendű) alapharmonikus összetevő a $+\theta_e$ szögű $dq$ rendszerből szemlélve $2\theta_e$ periódussal változik.
- **4. rend ($4\theta_e$):** a vizsgált duális tekercselésben egyetlen háromfázisú rendszer (ABC vagy UVW) gerjesztésekor az áramok csak egy $180^\circ$-os állórész-szektort foglalnak el, az ebből és a lokális vasmagtelítésből adódó félkerületi aszimmetria hozza létre a $4\theta_e$ komponenst.
- **6. rend ($6\theta_e$):** a szimmetrikus háromfázisú tekercselés $-5.$ és $+7.$ térbeli felharmonikusa, valamint a 12 állórészhorony és a 8 pólus ($p=4$) mágneses kölcsönhatása egyaránt $6\theta_e$ periódusú fluxus- és induktivitáshullámzást eredményez (a 12 és 8 legkisebb közös többszöröse 24 horonyperiódus mechanikai fordulatonként, azaz $24/p=6$ periódus villamos periódusonként).

A feszültségegyenlet felírásához a fluxuskapcsolódás idő szerinti deriváltjára van szükség, amely a láncszabály szerint $\dot{\boldsymbol\lambda}_{dq}=(\partial\boldsymbol\lambda_{dq}/\partial\mathbf i_{dq})\dot{\mathbf i}_{dq}+\omega_e(\partial\boldsymbol\lambda_{dq}/\partial\theta_e)$ alakban bontható fel. Ebben a fluxus áram szerinti Jacobi-mátrixa adja a $2\times2$-es differenciális induktivitásmátrixot:

$$
\mathbf L_{dq}=
\left.\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{5.35}
$$

Az induktivitásmátrixot félkövér $\mathbf L_{dq}$ jelöli, elemei a két indexű $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ (kereszttagok: $L_{dq}$, $L_{qd}$), az egyindexű $L_d$ és $L_q$ pedig a lineáris modell állandó induktivitása. A fluxus teljes időderiváltjából:

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\mathbf L_{dq}\dot{\mathbf i}_{dq}
+\omega_e\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}\right).
\tag{5.36}
$$

A $\partial\boldsymbol\lambda_{dq}/\partial\theta_e$ szögderivált rögzített áram mellett értendő, harmonikus modellnél ez általában nem zérus, elhagyása periodikus feszültséghibát okozhat. Míg az áramszabályozás a forgó $dq$ rendszer (5.36) egyenletét használja, a nagy sebességű helyzetbecslő (7.5. és 8.4. alfejezet) az állórészhez rögzített $\alpha\beta$ rendszerben fut. Az (5.36) egyenletet balról $\mathbf P(\theta_e)$-vel szorozva és a $\dot{\mathbf i}_{dq}=\mathbf P^T(\theta_e)\dot{\mathbf i}_{\alpha\beta}-\omega_e\mathbf J\mathbf i_{dq}$ összefüggést behelyettesítve, az állórészi induktivitásmátrixszal ($\mathbf L_{\alpha\beta}=\mathbf P\mathbf L_{dq}\mathbf P^T$) felírt feszültségegyenlet a következő alakot ölti:

$$
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}
+\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}
+\omega_e\mathbf P(\theta_e)\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}
-\mathbf L_{dq}\mathbf J\mathbf i_{dq}\right).
\tag{5.48}
$$

Az (5.48) zárójeles mennyisége a $\mathbf w_{dq}$ sebességi vektor. Az álló rendszerben $\omega_e\mathbf P(\theta_e)\mathbf w_{dq}$ a sebességfüggő feszültségtag. Az (5.26), (5.36) és (5.48) ugyanazt a feszültségegyenleget írja le. Ezekből adódik a 6. fejezet azonosítási modellje, a 7–8. fejezet két becslőága és a 9. fejezet fluxusállapotú szimulációs modellje. Az utolsó, $-\mathbf L_{dq}\mathbf J\mathbf i_{dq}$ tag kizárólag az állórészi $\dot{\mathbf i}_{\alpha\beta}$ deriváltra való áttérés következménye, ezért a forgó rendszer (5.36) egyenletében nem szerepel.

**A lineáris, telítetlen határeset.**

Szögfüggetlen fluxustérkép, zérus kereszttagok és állandó $L_d$, $L_q$ esetén a fluxusmodell a klasszikus alakra egyszerűsödik:

$$
\lambda_d=L_di_d+\Psi_{\mathrm{PM}},\qquad \lambda_q=L_qi_q .
\tag{5.40}
$$

Zérus szögderivált mellett az (5.36) egyenletből $u_d=R_si_d+L_d\dot i_d-\omega_eL_qi_q$ és $u_q=R_si_q+L_q\dot i_q+\omega_eL_di_d+\omega_e\Psi_{\mathrm{PM}}$ adódik. A sebességfüggő keresztcsatolás nagy sebességnél az ohmos feszültségesést is meghaladhatja, ezért előrecsatolt kompenzációja javítja az áramszabályozást. A $q$ tengelyen megjelenő $e_q=\omega_e\Psi_{\mathrm{PM}}$ mozgási feszültség a sebességgel lineárisan nő, és az inverter feszültséghatárának elérésekor negatív $d$ áramú mezőgyengítést tesz szükségessé.

### 5.1.4. Nyomaték és mechanika

Az (5.26) feszültségegyenletet az áramvektorral megszorozva a $p_{\mathrm{el}}=\tfrac32(u_di_d+u_qi_q)$ felvett villamos teljesítmény három részre bomlik: az ohmos rézveszteségre, a mágneses térben tárolt energia időbeli megváltozására és a $P_{\mathrm{mech}}=T_{e,1}\omega_m$ mechanikai teljesítményre [[15]](https://doi.org/10.1002/9781118524336). Ha a mágneses kör tulajdonságai a $\theta_e$ forgórészhelyzettől is függenek (hornyolás, térbeli felharmonikusok), akkor állandó $i_d, i_q$ áramok mellett is változik a tárolt mágneses energia az elfordulás során. Ennek és a mechanikai munkának a szétválasztását a konzervatív (hiszterézismentes) $W'_{dq}(\mathbf i_{dq},\theta_e)=\tfrac32\int_{\mathbf 0}^{\mathbf i_{dq}}\boldsymbol\lambda_{dq}(\mathbf i',\theta_e)\cdot d\mathbf i'$ mágneses koenergia biztosítja, amellyel egy tekercsrendszer pillanatnyi nyomatéka [[15]](https://doi.org/10.1002/9781118524336), [[57]](https://doi.org/10.1109/CDC.2014.7040330):

$$
T_{e,1}=p\left[
\frac32(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}
\right].
\tag{5.64}
$$

Itt az első tag a forgási indukált feszültségből származó fő nyomatékösszetevő, a második ($\partial W'_{dq}/\partial\theta_e$) pedig az áram nélküli fogazási nyomatékot és a mágneses vezetőképesség szögfüggéséből eredő nyomatékhullámosságot írja le [[57]](https://doi.org/10.1109/CDC.2014.7040330). Szögátlagolt fluxustérkép ($\partial W'_{dq}/\partial\theta_e=0$) esetén a nyomaték a szokásos alakra egyszerűsödik:

$$
T_{e,1}=\frac32p(\lambda_di_q-\lambda_qi_d).
\tag{5.65}
$$

Ez az összefüggés a szögátlagolt munkapontkeresés (5.2.2. alfejezet) alapja, a fogazási nyomatékot és a koenergia szögderiváltjából eredő nyomatékhullámosságot azonban nem tartalmazza.

**Lineáris nyomatékfelbontás.**

Az (5.40) fluxusmodellt az (5.65) összefüggésbe helyettesítve a nyomaték két tagra bomlik [[17]](https://doi.org/10.1109/TIA.1986.4504786), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
T_{e,1}=\frac32p\left[\Psi_{\mathrm{PM}}i_q+(L_d-L_q)i_di_q\right].
\tag{5.66}
$$

Az első tag a mágnesnyomaték, amely csak $i_q$-tól függ. A második a reluktancianyomaték, amely $L_d=L_q$ esetén eltűnik. Szokásos $L_d<L_q$ mellett $i_d<0$ esetén az előjele megegyezik $i_q$ előjelével, ezért mindkét nyomatékirányban növeli a nyomaték abszolút értékét. A kedvező negatív $i_d$ nagyságát az MTPA-feltétel, a feszültséghatár és a lemágnesezési korlát szabja meg (5.2.2. alfejezet).

A közös forgórész mechanikai egyenlete:

$$
J_m\dot\omega_m=T_{e,\Sigma}-T_L-B\omega_m.
\tag{5.67}
$$

Itt $T_{e,\Sigma}=T_{e,1}+T_{e,2}$ a két tekercsrendszer eredő nyomatéka (azonos áramoknál $2T_{e,1}$), $J_m$ a tehetetlenségi nyomaték, $B$ a viszkózus súrlódási tényező. A pozitív $T_L$ fékező irányú terhelés.

### 5.1.5. Mágneses telítődés és inverter-nemlinearitások

**Mágneses telítődés és a differenciális induktivitásmátrix.**

Telítődő vasmagban meg kell különböztetni a véges áramhoz tartozó látszólagos (szekáns) induktivitást (például $L_{q,\mathrm{app}}=\lambda_q/i_q$) és a (5.35) differenciális induktivitásmátrixot [[15]](https://doi.org/10.1002/9781118524336), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). A szekáns induktivitás az origótól a munkapontig vett átlagos meredekséget adja meg, míg az áramdinamikát és a nagyfrekvenciás áramválaszt a fluxus–áram jelleggörbe munkaponti érintője, vagyis a differenciális induktivitás határozza meg. Konzervatív (veszteségmentes) mágneses mezőben a koenergia kétszeres deriváltjainak egyezése miatt a két kereszttag egyenlő ($L_{dq}=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538). A passzív kisjelű energiatárolás és az áramdinamikai egyenlet invertálhatóságának feltétele, hogy a szimmetrikus induktivitásmátrix pozitív definit legyen ($L_{dd}>0$ és $L_{dd}L_{qq}-L_{dq}^2>0$). Kísérletileg mért fluxustérképeken az $L_{dq}$ és $L_{qd}$ között az ohmos feszültségesés és az inverter feszültséghibájának pontatlansága miatt látszólagos aszimmetria léphet fel, amelyet a 6.6. és a 8.1.2. alfejezet elemez.

**Inverter holtidő.**

Az egy hídághoz tartozó két kapcsoló egyidejű vezetésének megakadályozására a komplementer vezérlőjelek közé holtidőt ($t_d$) iktatnak [[26]](https://doi.org/10.1109/63.486169). Ennek ideje alatt a fázisáram előjele dönti el, melyik sínre záródik a hídág kimenete, ezért a PWM-periódusra átlagolt hídágfeszültség eltér a parancsolttól:

$$
\Delta v_x\approx-\operatorname{sgn}(i_x)\,d_{dt}U_{\mathrm{DC}},
\qquad d_{dt}=\frac{t_d}{T_{\mathrm{PWM}}},
\qquad x\in\{a,b,c\}.
\tag{5.76}
$$

Itt $i_x$ az invertertől a motor felé pozitív fázisáram, $d_{dt}$ pedig effektív, dimenziótlan tényező, mert a vezetési feszültségesés és a kapcsolási késedelmek a képletben nem szerepelnek. A szinuszos áram előjelváltásai miatt ötödik és hetedik rendű összetevő is jelentkezik, amely a $dq$ rendszerben az alapfrekvencia hatszorosával változó hullámosságot ad. Kis parancsolt feszültségnél a hiba a feszültségigény nagyobb hányada, ezért a paraméterazonosításnál (6. fejezet) és a szenzor nélküli becslésnél (7–8. fejezet) a ténylegesen alkalmazott feszültség modellje szükséges.

### 5.1.6. A nagyfrekvenciás áramválasz

Álló helyzetben és kis fordulatszámon a forgási indukált feszültség elenyésző, ezért a forgórész szöghelyzetének meghatározásához az alapharmonikus feszültségparancsra nagyfrekvenciás gerjesztés ($\mathbf u_{\alpha\beta,h}$) szuperponálódik [[20]](https://doi.org/10.1109/28.703973). Szimmetrikus differenciális induktivitásmátrix ($L_{dq}=L_{qd}$) esetén az állórészhez rögzített $\alpha\beta$ rendszerbeli induktivitásmátrixot a (5.17) forgatási mátrixszal végzett hasonlósági transzformáció állítja elő. Mivel a bal és jobb oldali $\mathbf P(\theta_e)$ szorzásban megjelenő másodfokú szögfüggvények a $\cos^2\theta_e-\sin^2\theta_e=\cos2\theta_e$ és $2\sin\theta_e\cos\theta_e=\sin2\theta_e$ azonosságokkal kétszeres szögű tagokká alakulnak, az induktivitásmátrix [[23]](https://doi.org/10.1109/TIA.2006.882646):

$$
\mathbf L_{\alpha\beta}(\mathbf i_{dq},\theta_e)
=\mathbf P(\theta_e)\mathbf L_{dq}\mathbf P^T(\theta_e)
=L_\Sigma\mathbf I
+L_\Delta\begin{bmatrix}\cos2\theta_e&\sin2\theta_e\\\sin2\theta_e&-\cos2\theta_e\end{bmatrix}
+L_{dq}\begin{bmatrix}-\sin2\theta_e&\cos2\theta_e\\\cos2\theta_e&\sin2\theta_e\end{bmatrix}.
\tag{5.80}
$$

Itt $L_\Sigma=(L_{dd}+L_{qq})/2$ az átlagos, $L_\Delta=(L_{dd}-L_{qq})/2$ a főtengelyi különbségi, $L_{dq}$ pedig a kereszttelítődési induktivitás (telítetlen határesetben $L_{dq}=0$, $L_{dd}=L_d$ és $L_{qq}=L_q$). Ha a gerjesztés frekvenciája jóval nagyobb a villamos alapfrekvenciánál, és a nagyfrekvenciás induktív reaktancia meghaladja az ohmos ellenállást, akkor egy rövid $T_h$ gerjesztési lépés alatt az (5.48) gerjesztett egyenletéből kivonható az injektálás nélküli munkapont egyenlete. Rögzített $\mathbf L_{\alpha\beta,0}$ mellett a különbség $\mathbf u_{\alpha\beta,h}\approx R_s\mathbf i_{\alpha\beta,h}+\mathbf L_{\alpha\beta,0}\dot{\mathbf i}_{\alpha\beta,h}+\Delta(\omega_e\mathbf P\mathbf w_{dq})$. Az utolsó tag a sebességfüggő feszültség injektálás okozta változása. Kis fordulatszámnál és nagy induktív reaktanciánál a két kisebb hozzájárulást elhagyva az integrálás a következő áramnövekményt adja [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552):

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\mathbf L_{\alpha\beta,0}^{-1}
\int_t^{t+T_h}\mathbf u_{\alpha\beta,h}(\tau)\,d\tau
\approx T_h\mathbf L_{\alpha\beta,0}^{-1}\mathbf u_{\alpha\beta,h}.
\tag{5.84}
$$

Az $\mathbf L_{\alpha\beta,0}^{-1}$ inverz mátrix $2\theta_e$ szerinti irányfüggése miatt a $\Delta\mathbf i_{\alpha\beta,h}$ áramnövekmény közvetlenül hordozza a forgórész szöghelyzetét, nemzérus $L_{dq}$ kereszttelítődés esetén azonban a kisebb sajátértékhez tartozó mágneses főtengely szöge a geometriai $d$-tengelyhez képest $\psi_{\min}=-\varphi_\Delta$ modulo $\pi$, ahol $\varphi_\Delta=\tfrac12\operatorname{atan2}(2L_{dq},L_{qq}-L_{dd})$ a kompenzáló forgatás szöge (7.4. és 8.1.2. alfejezet) [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361), közel izotróp munkapontban ($L_\Delta\approx 0,\ L_{dq}\approx 0$) pedig az irányfüggés meggyengül. Mivel a kilohertzes frekvencián érvényes motorválaszt a vaslemezbeli örvényáramok [[31]](https://doi.org/10.1109/TIA.2008.921380), az inverter holtideje és a mintavétel időzítése [[33]](https://doi.org/10.1109/TIA.2005.844411) is módosítja, ezek hatását a 7–8. fejezetben külön kell figyelembe venni.

### Hivatkozott szakirodalom

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011.
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman és T. W. Neumann: „Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives”. *IEEE Transactions on Industry Applications*, IA-22(4), 738–747, 1986.
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002.
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998.
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[24]](https://doi.org/10.1109/IAS.1998.732255)** N. Bianchi és S. Bolognani: „Magnetic models of saturated interior permanent magnet motors based on finite element analysis”. *Conference Record of the 1998 IEEE Industry Applications Conference (IAS)*, 1, 27–34, 1998.
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996.
* **[[31]](https://doi.org/10.1109/TIA.2008.921380)** F. Briz, M. W. Degner, J. M. Guerrero és A. B. Diez: „Temperature Estimation in Inverter-Fed Machines Using High-Frequency Carrier Signal Injection”. *IEEE Transactions on Industry Applications*, 44(3), 799–808, 2008, doi: [10.1109/TIA.2008.921380](https://doi.org/10.1109/TIA.2008.921380).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003.
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control (CDC)*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[92]](https://doi.org/10.1109/TEC.2021.3093361)** B. Shuang, Z. Q. Zhu és X. Wu: „Improved Cross-coupling Effect Compensation Method for Sensorless Control of IPMSM With High Frequency Voltage Injection”. *IEEE Transactions on Energy Conversion*, 37(1), 347–358, 2022, doi: [10.1109/TEC.2021.3093361](https://doi.org/10.1109/TEC.2021.3093361).
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021, doi: [10.1109/TPEL.2021.3084558](https://doi.org/10.1109/TPEL.2021.3084558).
