# 5. IPMSM motor modellezése és mezőorientált szabályozása

## 5.1. IPMSM motorok modellezése

A motorleírásnak egy jelölésrendszerben kell megadnia a nyomatékképzést, az áramdinamikát és a helyzetinformációt hordozó kisjelű választ. A vizsgált motor nagyáramú tartományában az állandó induktivitásokkal felírt modell nem elegendő: a telítődés, a kereszttelítődés és a forgórészhelyzettől függő fluxuskomponensek együttes leírása szükséges [[39]](https://doi.org/10.1109/TIA.2003.816538), [[24]](https://doi.org/10.1109/IAS.1998.732255). A fejezet ezért fluxuskapcsolódás-alapú modellt alkalmaz, amelynek paramétereit a 6. fejezet mérései szolgáltatják.

### 5.1.1. A vizsgált motor és a modell feltételei

Az EPS-motor végeselemes geometriai modellje 12 állórészhoronnyal és nyolc beágyazott állandómágnessel rendelkezik, póluspárszáma $p=4$ (5-1. ábra). Két háromfázisú tekercsrendszere (ABC és UVW) két szemközti, $180^\circ$-os mechanikai szektorban (hat-hat egymás melletti fogtekercsben) helyezkedik el, külön inverterről táplálva, közös forgórészükön pedig a nyomatékok összeadódnak. Mivel a két rendszer nem osztozik közös hornyokon, az alábbi villamos modell egy tekercsrendszerre vonatkozik, a szektorok közötti szórt csatolást elhanyagolva.

![5-1. ábra: Az EPS-motor keresztmetszete](<../abrak/figures/chapter2/fig_2_1b_eps_motor_cross_section.png>)

*5-1. ábra: A vizsgált motor végeselemes geometriai modellje. Az ABC és UVW jelölések a két háromfázisú tekercsrendszert, a nyilak a mágnesek mágnesezési irányát jelölik.*

Az 5-2. ábra szerint a vezetői nyomatékigényt a kormánykerék és a nyomatékérzékelő adja az elektronikus vezérlőegységnek (ECU), amely a mezőorientált szabályozást és a szenzor nélküli helyzetbecslőt futtatja. A kétrendszerű inverter a $28\ \text{V}$ névleges közbenső körből táplálja a motort, amely a szervokormány-áttételen keresztül fejti ki a nyomatékot. Az Infineon TLE5014SP16D mágneses szögadó szenzor nélküli üzemben kizárólag diagnosztikai referenciajelként szolgál (jellemzőit a 10.1.2. alfejezet adja).

![5-2. ábra: Az EPS hajtáslánca és rendszerarchitektúrája](<../abrak/figures/chapter2/fig_5_15_eps_drivetrain_architecture.png>)

*5-2. ábra: Az elektromos szervokormány hajtáslánca. A szaggatott vonal a referenciaként használt szögérzékelőt jelöli.*

A fázisellenállás értéke a vizsgálattól és a szoftverváltozattól függ. A modell a tekercsellenállás mellett a csatlakozások és a félvezető-híd ellenállását is tartalmazó $R_\Sigma=R_s+R_{\mathrm{csatl}}+R_{\mathrm{FET}}$ eredőt használja, a dolgozatban előforduló négy értéket a 6. fejezet 6-2. táblázata különíti el. A vizsgált hajtás és a modell főbb adatait az 5-1. táblázat gyűjti össze.

*5-1. táblázat: A vizsgált hajtás és a modell főbb adatai.*

| Adat | Érték |
|:---|:---|
| Póluspárszám, mágnesek száma | $p=4$, 8 beágyazott állandómágnes (kétszeresen lépcsőzött ferdeségű forgórész) |
| Állórészhornyok száma, tekercsrendszerek, geometria | 12 horony, 24 tekercsoldal, két háromfázisú rendszer, $\varnothing 150\ \text{mm}\times 41\ \text{mm}$ lemezcsomag, $0{,}8\ \text{mm}$ légrés |
| Közbenső köri feszültség | $28\ \text{V}$ névleges üzemi érték ($24\ \text{V}$-os haszongépjárműves hálózat generátoros üzemi feszültsége), a 9. fejezet $24\ \text{V}$ és $32\ \text{V}$ értékkel vizsgálja az érzékenységet |
| Áramhatárok | Névleges (folyamatos): $2\times 55\ \text{A}_{\mathrm{eff}}$ ($\approx 77{,}8\ \text{A}$ csúcs/csatorna), rövid idejű: $2\times 130\ \text{A}_{\mathrm{eff}}$ ($\approx 183{,}8\ \text{A}$ csúcs/csatorna), szoftveres csatornánkénti áramvektor-korlát: $230\ \text{A}$ |
| Fordulatszám-adatok | Névleges (folyamatos): $1245\ \text{min}^{-1}$, csúcsteljesítményhez tartozó: $2040\ \text{min}^{-1}$ (szimulációban $2100\ \text{min}^{-1}$, mérésfeldolgozásban $2000\ \text{min}^{-1}$), maximális: $4000\ \text{min}^{-1}$ |
| Teljesítmény és nyomatékhatárok (két tekercsrendszer összege) | Névleges (folyamatos): $1{,}25\ \text{kW}$, $9{,}60\ \text{N}\,\text{m}$, rövid idejű csúcs: $4{,}5\ \text{kW}$, $21{,}09\ \text{N}\,\text{m}$, szabályozói nyomatékkorlát: $24\ \text{N}\,\text{m}$ (MIL, $12\ \text{N}\,\text{m}$/csatorna), illetve $25\ \text{N}\,\text{m}$ (próbapad) |
| Permanensmágnes-fluxuskapcsolódás, $\Psi_{PM}$ | $12{,}482\ \text{mWb}$ (a 6. fejezet azonosított zérus áramú értéke, a tervezési adatlapon $12{,}62\ \text{mWb}$) |
| Differenciális induktivitás az $(i_d,i_q)=(-140\,\text{A},0)$ pontban | $L_{dd}=84{,}7\ \mu\text{H}$, $L_{qq}=101{,}1\ \mu\text{H}$ |
| Tehetetlenségi nyomaték, $J_m$ | $0{,}002\ \text{kg}\,\text{m}^2$ (az adatlap $\approx 0{,}0018\ \text{kg}\,\text{m}^2$ értékének kerekítése) |
| Áramhurok mintavételi ideje, impulzusszélesség-modulációs (PWM) frekvencia | $100\ \mu\text{s}$, $10\ \text{kHz}$ |
| Fázisellenállás-értékek | 6-2. táblázat |

**Szaliencia és reluktancia-elv.**

A beágyazott mágnesek miatt a forgórész mágneses vezetőképessége a pólustengely ($d$) és a pólusközi tengely ($q$) irányában eltér. A $d$ irányú fluxus útjába a kis permeabilitású mágnes és a fluxusgátak nagy reluktanciát iktatnak, a $q$ irányú fluxus ezeket megkerülve vasban záródik [[17]](https://doi.org/10.1109/TIA.1986.4504786). Telítetlen állapotban ezért $\mathcal R_q<\mathcal R_d$, az $L=N^2/\mathcal R$ összefüggés szerint pedig $L_q>L_d$ ($N$ a menetszám). A szalienciaarány:

$$
\xi=\frac{L_q}{L_d}>1 .
\tag{5.5}
$$

Az $L_q>L_d$ viszony a telítettségtől is függ, ezért munkapontonként ellenőrizendő. A szaliencia két következménnyel jár. Egyrészt a mágnesnyomaték mellett reluktancianyomaték is képződik, amely a maximális nyomaték/áram (MTPA) munkapont (5.2.2. alfejezet) alapja. Másrészt a forgórészhelyzettől függő impedancia álló helyzetben is helyzetinformációt hordoz [[20]](https://doi.org/10.1109/28.703973). Kisjelű, telítetlen közelítésben az $\alpha\beta$ rendszerbeli tenzor $\mathbf L_{\alpha\beta}=\mathbf P\,\mathrm{diag}(L_d,L_q)\,\mathbf P^T=L_\Sigma\mathbf I+L_\Delta\mathbf S(2\theta_e)$, ahol $L_\Sigma=(L_d+L_q)/2$, $L_\Delta=(L_d-L_q)/2$ és $\mathbf S(2\theta_e)=[\cos2\theta_e,\ \sin2\theta_e;\ \sin2\theta_e,\ -\cos2\theta_e]$. A tenzor $\theta_e$ és $\theta_e+\pi$ esetén azonos, ezért a geometriai szaliencia csak a tengely irányát adja, $\pi$ villamos szög szerinti kétértelműséggel, a polaritáshoz további aszimmetria szükséges. A telített tenzor teljes alakját a 8.1.1. alfejezet adja.

### 5.1.2. Koordinátarendszerek és skálázás

Az amplitúdóinvariáns Clarke-transzformáció szimmetrikus, zérussorrend nélküli áramokra a következő: $i_\alpha=\tfrac23(i_a-\tfrac12i_b-\tfrac12i_c)$ és $i_\beta=\tfrac1{\sqrt3}(i_b-i_c)$. Az $\alpha\beta$ rendszer állórészi, a $dq$ rendszer a forgórészhez kötött. A pozitív forgatás:

$$
\mathbf P(\theta_e)=
\begin{bmatrix}\cos\theta_e&-\sin\theta_e\\
\sin\theta_e&\cos\theta_e\end{bmatrix},
\qquad
\mathbf x_{\alpha\beta}=\mathbf P(\theta_e)\mathbf x_{dq}.
\tag{5.17}
$$

A visszatranszformáció $\mathbf x_{dq}=\mathbf P^T\mathbf x_{\alpha\beta}$, a negyedfordulat-mátrix $\mathbf J=[\,0,-1\,;\,1,0\,]$. A mechanikai és villamos mennyiségeket $\theta_e=p\theta_m$ és $\omega_e=p\omega_m$ kapcsolja össze. Szinuszos üzemben a $dq$ vektornorma a fázismennyiség csúcsértéke, nem effektív értéke. Egy tekercsrendszer villamos teljesítménye így $\tfrac32\mathbf u_{dq}^T\mathbf i_{dq}$ [[16]](https://doi.org/10.1002/9780470876541).

### 5.1.3. Teljes fluxusmodell és áramdinamika

A motorleírás szögátlagolt felületeket és áramfüggő Fourier-együtthatókat kapcsol össze:

$$
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)\right],
\qquad \mathcal H=\{2,4,6\}.
\tag{5.31}
$$

A rendek a villamos szögre vonatkoznak, az $\mathbf a_h$ és $\mathbf b_h$ a koszinuszos és szinuszos fluxusegyütthatók kételemű vektorai (6.4. alfejezet). A hatodik rend a 12 horony és 8 pólus kombinációjából adódik (a 12 és 8 legkisebb közös többszöröse 24 periódus fordulatonként, azaz $24/p=6$ villamos periódus). A forgó $dq$ rendszerben a második rend ($2\theta_e$) az állórészi negatív sorrendű alapharmonikusnak (ellenállás-, holtidő- és áramszenzor-aszimmetria), a negyedik rend ($4\theta_e$) pedig az egyetlen $180^\circ$-os tekercsszektor gerjesztésekor fellépő félkerületi és telítési aszimmetriának felel meg. Az áram szerinti Jacobi-mátrix a differenciális induktivitás tenzor:

$$
\mathbf L_{dq}=
\left.\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{5.35}
$$

A tenzort félkövér $\mathbf L_{dq}$ jelöli, elemei a két indexű $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ (kereszttagok: $L_{dq}$, $L_{qd}$), az egyindexű $L_d$ és $L_q$ pedig a lineáris modell állandó induktivitása. A fluxus teljes időderiváltjából:

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\mathbf L_{dq}\dot{\mathbf i}_{dq}
+\omega_e\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}\right).
\tag{5.36}
$$

A szögderivált rögzített áram mellett értendő. Harmonikus modellnél ez általában nem zérus, elhagyása periodikus feszültséghibát okozhat. Az állórészi áramdinamika felírásához $\mathbf L_{\alpha\beta}=\mathbf P\mathbf L_{dq}\mathbf P^T$ és az alábbi sebességi vektor szükséges:

$$
\mathbf w_{dq}=
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}
-\mathbf L_{dq}\mathbf J\mathbf i_{dq}.
\tag{5.48}
$$

$$
\mathbf e_{\alpha\beta}^{\mathrm{LUT}}
=\omega_e\mathbf P(\theta_e)\mathbf w_{dq}.
\tag{5.49}
$$

Ekkor $\mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}+\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}+\mathbf e_{\alpha\beta}^{\mathrm{LUT}}$, ahol a $\mathrm{LUT}$ index a keresőtáblából számított mennyiséget jelöli: a fluxus és szögderiváltja táblázatból származik. Az (5.48) egyenlet utolsó tagja a koordinátarendszer-váltás következménye, ezért nem adható hozzá ismét a forgó rendszer (5.36) egyenletéhez.

**A lineáris, telítetlen határeset.**

Szögfüggetlen fluxustérkép, zérus kereszttagok és állandó $L_d$, $L_q$ esetén a fluxusmodell a klasszikus alakra egyszerűsödik:

$$
\lambda_d=L_di_d+\Psi_{PM},\qquad \lambda_q=L_qi_q .
\tag{5.40}
$$

Zérus szögderivált mellett az (5.36) egyenletből $u_d=R_si_d+L_d\dot i_d-\omega_eL_qi_q$ és $u_q=R_si_q+L_q\dot i_q+\omega_eL_di_d+\omega_e\Psi_{PM}$ adódik. A sebességfüggő keresztcsatolás nagy sebességnél az ohmos feszültségesést is meghaladhatja, ezért előrecsatolt kompenzációja javítja az áramszabályozást. A $q$ tengelyen megjelenő $e_q=\omega_e\Psi_{PM}$ mozgási feszültség a sebességgel lineárisan nő, és az inverter feszültséghatárának elérésekor negatív $d$ áramú mezőgyengítést tesz szükségessé.

### 5.1.4. Nyomaték és mechanika

Konzervatív mágneses modellben a nyomatékot a koenergia mechanikai szög szerinti deriváltja adja. Szögfüggő $dq$ koenergia esetén:

$$
T_{e,1}=p\left[
\frac32(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}
\right].
\tag{5.64}
$$

Itt $T_{e,1}$ egy tekercsrendszer nyomatéka, $W'_{dq}(\mathbf i_{dq},\theta_e)=\tfrac32\int_{\mathbf 0}^{\mathbf i_{dq}}\boldsymbol\lambda_{dq}(\mathbf i',\theta_e)\cdot d\mathbf i'$ pedig a $\tfrac32$ szorzót is tartalmazó koenergia, amely konzervatív modellben az integrálási úttól független. Fluxustáblából numerikus integrálással számítható.

A szögfüggetlen határesetben:

$$
T_{e,1}=\frac32p(\lambda_di_q-\lambda_qi_d).
\tag{5.65}
$$

Ez a szögátlagolt munkapontkeresés alapja, de a $\partial W'_{dq}/\partial\theta_e$ tagot nem tartalmazza, ezért az áram nélküli fogazási nyomatékot és a nyomatékhullámosságot nem adja, a harmonikus korrekció nyomatékhatása pedig csak közelítésként értelmezhető.

**Lineáris nyomatékfelbontás.**

Az (5.40) fluxusmodellt az (5.65) összefüggésbe helyettesítve a nyomaték két tagra bomlik [[17]](https://doi.org/10.1109/TIA.1986.4504786), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
T_{e,1}=\frac32p\left[\Psi_{PM}i_q+(L_d-L_q)i_di_q\right].
\tag{5.66}
$$

Az első tag a mágnesnyomaték, amely csak $i_q$-tól függ. A második a reluktancianyomaték, amely $L_d=L_q$ esetén eltűnik. Szokásos $L_d<L_q$ mellett $i_d<0$ esetén az előjele megegyezik $i_q$ előjelével, ezért mindkét nyomatékirányban növeli a nyomaték abszolút értékét. A kedvező negatív $i_d$ nagyságát az MTPA-feltétel, a feszültséghatár és a lemágnesezési korlát szabja meg (5.2.2. alfejezet).

A közös forgórész mechanikai egyenlete:

$$
J_m\dot\omega_m=T_{e,\Sigma}-T_L-B\omega_m.
\tag{5.67}
$$

Itt $T_{e,\Sigma}=T_{e,1}+T_{e,2}$ a két tekercsrendszer eredő nyomatéka (azonos áramoknál $2T_{e,1}$), $J_m$ a tehetetlenségi nyomaték, $B$ a viszkózus súrlódási tényező. A pozitív $T_L$ fékező irányú terhelés.

### 5.1.5. Fizikai és numerikus korlátok

A differenciális induktivitás helyi meredekség, nem azonos a fluxus és áram hányadosából számított szekáns induktivitással [[62]](https://doi.org/10.1109/TMAG.2008.2001419). Sima, konzervatív koenergia esetén $L_{dq}=L_{qd}$, szimmetrikus tenzornál pedig a pozitív kisjelű energiatárolás feltétele $L_{dd}>0$ és $\det\mathbf L_{dq}>0$. Mért felületeken a kereszttagok különbsége mérési, feszültségmodellezési és deriválási hibát is hordozhat.

A modell nem tartalmaz külön frekvenciafüggő vasveszteségi ágat. A holtidő, a kapcsolási veszteségek és a jelkésleltetés nem helyettesíthetők általánosan egyetlen ellenállással.

**Inverter holtidő.**

Az egy hídághoz tartozó két kapcsoló egyidejű vezetésének megakadályozására a komplementer vezérlőjelek közé holtidőt ($t_d$) iktatnak [[26]](https://doi.org/10.1109/63.486169). Ennek ideje alatt a fázisáram előjele dönti el, melyik sínre záródik a hídág kimenete, ezért a PWM-periódusra átlagolt hídágfeszültség eltér a parancsolttól:

$$
\Delta v_x\approx-\operatorname{sgn}(i_x)\,d_{dt}U_{DC},
\qquad d_{dt}=\frac{t_d}{T_{\mathrm{PWM}}},
\qquad x\in\{a,b,c\}.
\tag{5.76}
$$

Itt $i_x$ az invertertől a motor felé pozitív fázisáram, $d_{dt}$ pedig effektív, dimenziótlan tényező, mert a vezetési feszültségesés és a kapcsolási késedelmek a képletben nem szerepelnek. A szinuszos áram előjelváltásai miatt ötödik és hetedik rendű összetevő is jelentkezik, amely a $dq$ rendszerben az alapfrekvencia hatszorosával változó hullámosságot ad. Kis parancsolt feszültségnél a hiba a feszültségigény nagyobb hányada, ezért a paraméterazonosításnál (6. fejezet) és a szenzor nélküli becslésnél (7–8. fejezet) a ténylegesen alkalmazott feszültség modellje szükséges.

### 5.1.6. A nagyfrekvenciás áramválasz

Rövid gerjesztési szakaszon, közel rögzített munkapont és forgórészhelyzet mellett:

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\mathbf L_{\alpha\beta,0}^{-1}
\int_t^{t+T_h}\mathbf u_{\alpha\beta,h}(\tau)\,d\tau
\approx T_h\mathbf L_{\alpha\beta,0}^{-1}\mathbf u_{\alpha\beta,h}.
\tag{5.84}
$$

A közelítésben az ohmos és sebességi tag a nagyfrekvenciás induktív feszültségnél kisebb, az áramnövekmény pedig a lokális linearizálás tartományában marad. A tenzor irányfüggése helyzetinformációt hordoz, közel izotróp munkapontban azonban ez meggyengül. A kvázistatikus fluxustérkép deriváltja nem igazolja önmagában a kilohertzes frekvencián érvényes motorválaszt: a frekvenciafüggő veszteség, az inverter és a mintavétel hatását külön kell értékelni.

### Hivatkozott szakirodalom

* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011.
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman és T. W. Neumann: „Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives”. *IEEE Transactions on Industry Applications*, IA-22(4), 738–747, 1986.
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002.
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998.
* **[[24]](https://doi.org/10.1109/IAS.1998.732255)** N. Bianchi és S. Bolognani: „Magnetic models of saturated interior permanent magnet motors based on finite element analysis”. *Conference Record of the 1998 IEEE Industry Applications Conference (IAS)*, 1, 27–34, 1998.
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996.
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003.
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
