## 5.2. IPMSM mezőorientált szabályozása

A mezőorientált szabályozás a nyomatékigényt megengedett árammunkaponttá, az áramhibát pedig inverterfeszültséggé alakítja. A forgórészhez kötött rendszerben közel állandó alapfrekvenciás áramok arányos–integráló (PI) szabályozókkal követhetők [[16]](https://doi.org/10.1002/9780470876541), míg a nemlineáris motorcsatolásokat a teljes fluxusmodellből képzett előrecsatolás kezeli.

A rendszerszintű veszélyelemzés az [ISO 26262-3:2018](https://www.iso.org/standard/68385.html) koncepciófázisához tartozik, terminológiáját az ISO 26262-1:2018 rögzíti [[3]](https://www.iso.org/standard/68383.html). Az alábbi leírás a funkcionális biztonság igazolását nem helyettesíti.

### 5.2.1. Két időléptékű felépítés

A szabályozás két időléptékű felépítését az 5-3. ábra foglalja össze: a referencia-generálás periódusa $1\ \text{ms}$, a belső áramhuroké $T_s=100\ \mu\text{s}$. A vizsgált konfiguráció PWM-frekvenciája $10\ \text{kHz}$, de az azonos periódusidő önmagában nem határozza meg az analóg–digitális átalakító (ADC) mintája és a PWM-frissítés relatív időzítését.

![5-3. ábra: A mezőorientált szabályozás funkcionális felépítése](<../abrak/figures/chapter2/fig_5_9_foc_cascade_architecture.png>)

*5-3. ábra: A duális háromfázisú EPS-hajtás referencia-generáló és gyors áramszabályozó szintje. A mezőgyengítés a lassabb szint feladata.*

Az áramszabályozó és a szenzor nélküli becslő kapcsolatát az 5-4. ábra mutatja. Az $\mathbf i^*_{dq}$ áramreferenciát (MTPA vagy mezőgyengítés) a dq PI-szabályozó követi, kimenetét az inverz Park-transzformáció és a térvektoros PWM (SVPWM) alakítja kapcsolójelekké. A hibrid HFI+SMO helyzetbecslő a feszültségparancsból és a fázisáramból adja a $\hat\theta$ és $\hat\omega$ értéket, a HFI-injektálás pedig a feszültségparancsra szuperponálódik.

![5-4. ábra: A mezőorientált és szenzor nélküli szabályozás blokkvázlata](<../abrak/figures/chapter2/fig_5_16_foc_sensorless_block_diagram.png>)

*5-4. ábra: Az áramszabályozó és a hibrid szenzor nélküli helyzetbecslő blokkvázlata. A szaggatott nyíl a HFI-injektálást jelöli a feszültségparancson.*

A nyomatékigény csatornánként megosztható, de egy megmaradó csatornára csak annak áram-, feszültség- és hőterhelhetősége erejéig rendelhető át. A kettős tekercselés önmagában nem biztosít hiba utáni továbbműködést, a hibás ág leválaszthatósága és a közös tápellátás is meghatározó.

### 5.2.2. Áramreferencia és üzemi tartomány

A maximális nyomaték/áram munkapont adott nyomatékhoz a legkisebb áramnormát keresi. Szimmetrikus tekercselésnél és adott ellenállásnál ez egyben a rézveszteség minimuma, de nem feltétlenül a vas- és inverterveszteséget is tartalmazó teljes veszteségé. A telítődés, a kereszttelítődés és a hőmérséklet a klasszikus, állandó induktivitású MTPA-összefüggést módosítja [[54]](https://doi.org/10.1109/tte.2016.2528505), a feszültséghatárhoz tartozó nyomatékmaximumot pedig a fluxusalapú szabályozás közvetlenül kezelheti [[53]](https://doi.org/10.1109/ISIE.2010.5637031). A szögátlagolt fluxustérkép nyomatékával:

$$
\begin{aligned}
\mathbf i_{dq,\mathrm{MTPA}}^*
&=\arg\min_{\mathbf i_{dq}\in\mathcal D_{\mathrm{LUT}}}
(i_d^2+i_q^2),\\
\bar T_{e,1}(\mathbf i_{dq})&=T_{\mathrm{ref}},
\qquad i_d^2+i_q^2\le I_{\max}^2 .
\end{aligned}
\tag{5.91}
$$

A $\bar T_{e,1}$ egy tekercsrendszer nyomatéka az (5.65) összefüggés szögátlagolt alakjában, $\mathcal D_{\mathrm{LUT}}$ az érvényes táblatartomány. Megengedett munkapont hiányában az igényt korlátozni kell. Az ECU kódja a nyomatékigényt közvetlenül áramreferenciává alakítja, míg a MIL-keret diagnosztikai nyomatéka a (8.2) szerinti $\boldsymbol\lambda^\perp=[-\lambda_q,\lambda_d]^T$ forgási fluxusvektorral számítja az (5.65) összefüggést ($\tfrac32p(\lambda_D^\perp i_d+\lambda_Q^\perp i_q)=\tfrac32p(\lambda_di_q-\lambda_qi_d)$).

Telítetlen, állandó $L_d<L_q$ paraméterű határesetben az (5.66) nyomaték adott $I_a$ áramamplitúdónál $i_d$ szerint maximalizálható, ahol $i_q=\sqrt{I_a^2-i_d^2}$. A szélsőérték-feltétel másodfokú egyenletének negatív gyöke:

$$
i_{d,\mathrm{MTPA}}=
\frac{\Psi_{PM}}{4(L_q-L_d)}
-\sqrt{\frac{\Psi_{PM}^2}{16(L_q-L_d)^2}+\frac{I_a^2}{2}} .
\tag{5.89}
$$

Az $L_q\to L_d$ határesetben $i_d\to0$, szaliencia és telítődés mellett azonban az $i_d=0$ választás általában nem MTPA. Telítődő motorban az (5.89) helyett az (5.91) térképalapú keresés szükséges.

Ideális SVPWM esetén a minden irányban kihasználható feszültségnorma $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. A $28\ \text{V}$ közbenső köri feszültséghez $16{,}17\ \text{V}$ fáziscsúcs tartozik, amelyből a holtidő, a minimális impulzusszélesség és a tranziensek számára tartalék szükséges. Az ellenállás elhanyagolása kisfeszültségű, nagyáramú hajtásban nem minden esetben megengedhető. Állandó $L_d$, $L_q$ paraméterekkel és elhanyagolt ellenállással az $\omega_e\ne0$ mellett érvényes feszültségkorlát a $dq$ áramsíkon ellipszis:

$$
\left(\Psi_{PM}+L_di_d\right)^2+\left(L_qi_q\right)^2
\le\left(\frac{U_{\max}}{|\omega_e|}\right)^2 .
\tag{5.94}
$$

Középpontja $(-\Psi_{PM}/L_d,0)$, féltengelyei $U_{\max}/(|\omega_e|L_d)$ és $U_{\max}/(|\omega_e|L_q)$, ezért a sebesség növekedésével az ellipszis a középpontja felé zsugorodik. A középpont a zérus fluxusú állapot, az ehhez tartozó áramnorma a karakterisztikus áram, $I_{\mathrm{ch}}=\Psi_{PM}/L_d$. Az 5-1. táblázat $L_d=L_{dd}=84{,}7\ \mu\text{H}$ és $\Psi_{PM}=12{,}482\ \text{mWb}$ értékével ez $I_{\mathrm{ch}}\approx147\ \text{A}$, a $230\ \text{A}$-es áramkorlát alatt. Ez csak szemléltető érték: a $-140\ \text{A}$ munkapontbeli differenciális induktivitást és a zérus áramú fluxuskapcsolódást keveri, az 5.2.3. alfejezet $L_d=40{,}8\ \mu\text{H}$ állandójával pedig $I_{\mathrm{ch}}\approx306\ \text{A}$ adódna, az áramkorlát fölött. A tényleges érték a fluxustérkép $\lambda_d=0$ pontjából számítható.

A feszültségkihasználtság növekedésekor a mezőgyengítés negatívabb $d$ referenciát képez [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013). Pozitív PI-erősítésekkel egy korrekciós felírás:

$$
\begin{aligned}
e_U&=U_{\max,\mathrm{ref}}-U_{\mathrm{mag}},\\
\Delta i_{d,\mathrm{FW}}
&=\operatorname{sat}_{[\Delta i_{d,\min},0]}
\left(K_{p,\mathrm{fw}}e_U+
K_{i,\mathrm{fw}}\int e_U\,dt\right),\\
i_d^*&=\operatorname{sat}_{[i_{d,\min},i_{d,\max}]}
(i_{d,\mathrm{MTPA}}^*+\Delta i_{d,\mathrm{FW}}).
\end{aligned}
\tag{5.95}
$$

Itt $U_{\max,\mathrm{ref}}=k_vU_{\max}$, $0<k_v<1$. A visszacsatolásnak a korlátozás előtti igényt vagy annak kihasználtsági hibáját kell megőriznie. A módosított $d$ referencia mellett a $q$ komponenst ismét a nyomaték- és áramkorláthoz kell illeszteni.

Nagyobb sebességnél az áramkorlát inaktívvá válhat, és a maximális nyomaték/feszültség munkapont (MTPV) jelöli a feszültségkorlát menti optimumot. Ez elméleti határ, nem végrehajtott szabályozói funkció. Az ideális modellben a feszültséghatár a fluxussíkon $C=U_{\max}/|\omega_e|$ sugarú kör, az (5.66) nyomaték pedig $T_{e,1}=\tfrac{3p}{2L_dL_q}\lambda_q\left[L_q\Psi_{PM}-(L_q-L_d)\lambda_d\right]$ alakú. A pozitív nyomatéki ágon a kör mentén a nyomaték egyetlen változó szerint maximalizálható, a szélsőérték-feltétel negatív gyökéből [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013), [[53]](https://doi.org/10.1109/ISIE.2010.5637031):

$$
i_{d,\mathrm{MTPV}}=
-\frac{\Psi_{PM}}{L_d}
+\frac{L_q\Psi_{PM}-
\sqrt{(L_q\Psi_{PM})^2+8(L_q-L_d)^2C^2}}
{4L_d(L_q-L_d)} .
\tag{5.97}
$$

A hozzá tartozó $i_q$ a körből adódik, és a munkapont csak $i_d^2+i_q^2\le I_{\max}^2$ esetén követhető. Ha $I_{\mathrm{ch}}<I_{\max}$, a zérus fluxusú pont az áramhatáron belül elérhető, ezért az ideális modellben nincs véges üresjárási sebességhatár. Ebből nem következik korlátlan sebességen fenntartható nyomaték, mert az MTPV mentén a nyomaték a sebességgel csökken. A telítődő motornál a pályát a fluxustérképből kell keresni, az ohmos feszültségesés figyelembevételével.

Az 5-5. ábra az állandó paraméterű és a szögátlagolt fluxustáblákon alapuló, telítődést és kereszttelítődést is figyelembe vevő nemlineáris modell munkapontgörbéit hasonlítja össze azonos áramkorláttal és egyenfeszültséggel. A konstans modell differenciális induktivitásai az 5-1. táblázat $(i_d,i_q)=(-140\,\text{A},0)$ pontbeli értékei, a $\Psi_{PM}$ a zérus áramú fluxuskapcsolódásból származik. A feszültséghatár $U_{\mathrm{lim}}=0{,}89\,U_{\mathrm{DC}}/\sqrt3\approx14{,}4\ \text{V}$, $U_{\mathrm{DC}}=28\ \text{V}$ mellett. Az ábra egy motorfélre vonatkozik (a teljes hajtás $24\ \text{N}\,\text{m}$-es korlátja csatornánként $12\ \text{N}\,\text{m}$). A táblás modell $230\ \text{A}$ mellett körülbelül $14{,}3\ \text{N}\,\text{m}$ nyomatékot ad motorfelenként, ezért az ábra a modell képességét mutatja, nem a nyomatékkorlátos üzemi pályát. Az $n=4500\ \text{min}^{-1}$ görbe az 5-1. táblázat $4000\ \text{min}^{-1}$-es maximuma fölötti extrapoláció, a $230\ \text{A}$-es áramkorlát pedig a rövid idejű csúcsáram ($183{,}8\ \text{A}$) fölött van, ezért ezek a szakaszok a hajtás képességét nem jellemzik.

![5-5. ábra: Projektparaméteres állandó modell és szögátlagolt fluxustáblák munkapontgörbéinek összehasonlítása](<../abrak/figures/chapter2/fig_5_10_operating_regions_dq_plane.png>)

*5-5. ábra: Egy motorfél munkapontgörbéi a dq áramsíkon: (a) állandó paraméterű modell, (b) a szögátlagolt fluxustáblákon alapuló nemlineáris modell. A zöld pálya az MTPA, a kék a mezőgyengítés, a narancssárga a feszültségoptimum (MTPV) szakasz. A feszültséghatárok $n=2000$, $3000$ és $4500\ \text{min}^{-1}$ fordulatszámhoz tartoznak, az áramkorlát $230\ \text{A}$.*

*5-2. táblázat: Elméleti feladat és a kiinduló referencia-generátorban alkalmazott közelítés.*

| Funkció | Elméleti cél | Alkalmazott művelet |
|:---|:---|:---|
| MTPA | Nemlineáris térképes optimum | Állandó $L_d,L_q$ és adott $\Psi_{PM}$ alapján végzett algebrai közelítés |
| Mezőgyengítés | Megengedett feszültségigény | Feszültségarányt szabályozó diszkrét PI, telítésgátlás és áramkorlátozás |
| MTPV | Feszültségkorlát menti nyomatékmaximum | Külön kereső ág nincs az ismertetett modellben |

Az 5-2. táblázat szerint a MIL-eredmények az adott modellváltozattal értelmezhetők.

### 5.2.3. Gyors áramszabályozás

Az $e_x=i_x^*-i_x$ áramhibából az inkrementális PI:

$$
u_{x,\mathrm{PI}}(k)=u_{x,\mathrm{PI}}(k-1)
+K_{p,x}[e_x(k)-e_x(k-1)]
+K_{i,x}T_se_x(k),\qquad x\in\{d,q\}.
\tag{5.99}
$$

A PI-erősítések hangolása belső modellen alapuló szabállyal történik [[37]](https://doi.org/10.1109/28.658735). Egy helyileg szétcsatolt, elsőrendű $L_{xx}\dot i_x+R_si_x=u_x$ csatornára a célzott $\omega_{\mathrm{bw}}$ körfrekvenciához $K_{p,x}=\omega_{\mathrm{bw}}L_{xx}$ és $K_{i,x}=\omega_{\mathrm{bw}}R_s$ tartozik. A szimulációs modell a hangolást $t_{cc}=0{,}45\ \text{ms}$ időállandóval adja meg, ezért $\omega_{\mathrm{bw}}=1/t_{cc}\approx2222\ \text{rad/s}$ ($\approx354\ \text{Hz}$), és $T_s=100\ \mu\text{s}$ mellett $\omega_{\mathrm{bw}}T_s\approx0{,}22$. A modell állandó $L_d=40{,}8\ \mu\text{H}$, $L_q=45{,}8\ \mu\text{H}$ és a szimulációs modell $R_s=8{,}0\ \text{m}\Omega$ ellenállásával (ez nem a 6-2. táblázat mért értéke) ez $K_{p,d}\approx0{,}091\ \text{V/A}$, $K_{p,q}\approx0{,}102\ \text{V/A}$ és $K_{i,d}=K_{i,q}\approx17{,}8\ \text{V/(A\,s)}$. Az ECU kalibrációja ezzel szemben négy, mindkét tengelyre és tekercsrendszerre azonos erősítésprofilt tartalmaz: $K_p=0{,}255;\ 0{,}175;\ 0{,}090;\ 0{,}075\ \text{V/A}$ és $K_i=315;\ 150;\ 50;\ 25\ \text{V/(A\,s)}$. Az ütemezés álló helyzetben az első, $250\ \text{min}^{-1}$-en a második, $500\ \text{min}^{-1}$ fölött a harmadik profilt választja, a negyedik nem szerepel benne. A $K_iT_s$ szorzatot a beágyazott szoftver $10^{-4}$ szorzóval képezi, így a $K_i$ dimenziója $\text{V/(A\,s)}$. A harmadik profil $K_p$ értéke a szabály szerinti $0{,}091\ \text{V/A}$-val gyakorlatilag megegyezik, $K_i$ értéke $2{,}8$-szor nagyobb, az álló helyzeti profil $K_p$ értéke pedig a harmadik profilénak $2{,}8$-szorosa.

A tartalékot a késleltetés korlátozza. Az ADC-trigger a PWM-periódus $51{,}8\ \mu\text{s}$-os pontján mintavételez, az átalakítás és az analóg út további $\approx5\ \mu\text{s}$-ot ad. A gyors ciklus első tekercsrendszeri hívása legfeljebb $39\ldots42\ \mu\text{s}$ (10-3. táblázat, 10.4. alfejezet), a két tekercsrendszeré együtt 99,9. percentilisben $57\ldots63\ \mu\text{s}$ (a mintavételi ponttól számítva $56{,}8+63\approx120\ \mu\text{s}$). Ha az eredmény a következő periódushatáron lép érvénybe, a mintavételtől az új kitöltés kezdetéig $\approx T_s$ telik el, a $T_s$ periódusú zérusrendű tartó pedig közelítőleg további $T_s/2$ tiszta késleltetésnek felel meg (időzítés: 10.1.2. alfejezet). Az összesített $T_d\approx1{,}5\,T_s=150\ \mu\text{s}$ késleltetés $\omega_{\mathrm{bw}}$ frekvencián $\omega_{\mathrm{bw}}T_d\approx0{,}33\ \text{rad}\approx19^\circ$ fáziskésés. A gyors ciklust a megszakításkezelő futtatja az első processzormagon (CPU1), 253-as prioritással, az ADC-eredményeket átmásoló közvetlen memória-hozzáférés (DMA) készjelzése után. A hívási sorrend: szenzorolvasás, referenciafrissítés, gyors motorvezérlő függvény (rögzítetten az első, majd a második tekercsrendszer), végül a PWM-árnyékregiszterek írása. A periódushatár előtti befejezés az első tekercsrendszerre teljesül ($56{,}8+42<100\ \mu\text{s}$), a két tekercsrendszer együttes csúcsfutásidejére ($\approx120\ \mu\text{s}$ a periódus kezdetétől) azonban túlnyúlhat a periódushatáron, ezért a $19^\circ$ közelítő becslés.

A teljes fluxusmodell a referencia-munkapontban értékelt előrecsatolást adja:

$$
\begin{aligned}
u_d^*&=u_{d,\mathrm{PI}}+R_si_d^*
+L_{dd}\dot i_d^*+L_{dq}\dot i_q^*
+\omega_e(\partial_{\theta_e}\lambda_d-\lambda_q),\\
u_q^*&=u_{q,\mathrm{PI}}+R_si_q^*
+L_{qd}\dot i_d^*+L_{qq}\dot i_q^*
+\omega_e(\partial_{\theta_e}\lambda_q+\lambda_d).
\end{aligned}
\tag{5.101}
$$

A fluxusok és deriváltjaik ugyanazon $(\mathbf i_{dq}^*,\theta_e)$ pontban értendők. A csatlakozásokkal és inverterrel együtt értelmezett ohmos előrecsatolásban a motor $R_s$ értékét a 6. fejezet hőmérséklet-kompenzált $R_\Sigma(T)$ eredője helyettesíti (6.2. alfejezet). A megvalósítás a referenciaáram különbségi hányadosát komponensenként korlátozza, ami nem azonos az áramreferencia meredekségkorlátozásával. A modellhibát és a referencia–mért árameltérést a PI-visszacsatolás korrigálja.

A feszültségvektor korlátozása iránytartó:

$$
\mathbf u_{dq,\mathrm{sat}}^*=
\begin{cases}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|\le U_{\mathrm{lim}},\\
\dfrac{U_{\mathrm{lim}}}{\|\mathbf u_{dq}^*\|}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|>U_{\mathrm{lim}}.
\end{cases}
\tag{5.103}
$$

A telítésgátlás a megvalósítható és az igényelt vektor különbségét veszi figyelembe, különben a PI integrátora felhalmozódhat.

### 5.2.4. Moduláció és időzítés

Az ADC-mintavétel, számítás és kitöltésérvényesítés késleltetését a feszültséghez használt szög előretartása közelítheti:

$$
\theta_{e,u}(k)=\operatorname{wrap}_{2\pi}
[\theta_e(k)+\omega_e(k)\tau_u].
\tag{5.108}
$$

A $\tau_u$ az adott időzítésből származó késleltetés, nem tetszőleges hangolási állandó. A holtidő a fázisáram előjelétől függő feszültséghibát okoz, kompenzációja különösen kis feszültségigénynél fontos [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469). Az (5.76) hibamodell ellentétes előjelű korrekciója a kitöltési tényezőkben valósítható meg, a vizsgált beágyazott szoftver kitöltéskorrekciós beállítása $D_{\mathrm{dead}}=0{,}02425$ (9.6.1. alfejezet). A megfigyelőhöz rendelt feszültségnek és árammintának ugyanarra a fizikai intervallumra kell vonatkoznia.

### 5.2.5. Felügyelet, aktív terhelés és hőterhelés

A járműszintű rásegítési nyomaték képzése az áramreferencia-generálásnál magasabb szintű funkció, a próbapadi aktív terhelés sebességhurka a terhelőgép nyomatékával tartja a fordulatszámot. A termikus leértékelés a megengedett nyomatékot és áramot csökkenti. A felügyelt leállítás korlátozott meredekséggel építi le az áramreferenciát, ettől eltér az azonnali hibavédelmi letiltás, amelynél a nyomatékleépülést a motor és az inverter fizikai állapota határozza meg. A termikus leértékelés és a felügyelt leállítás a dolgozat további részében nem szerepel.

### Hivatkozott szakirodalom

* **[[3]](https://www.iso.org/standard/68383.html)** ISO: *Road vehicles — Functional safety — Part 1: Vocabulary*. ISO 26262-1:2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011.
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa és K. Taniguchi: „Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity”. *IEEE Transactions on Industry Applications*, 26(5), 866–871, 1990.
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002.
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996.
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors és H.-P. Nee: „Model-based current control of AC machines using the internal model control method”. *IEEE Transactions on Industry Applications*, 34(1), 133–141, 1998.
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando és P. Guglielmi: „Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range”. *2010 IEEE International Symposium on Industrial Electronics (ISIE)*, 1271–1277, 2010.
* **[[54]](https://doi.org/10.1109/tte.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo és E. A. Grunditz: „Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications”. *IEEE Transactions on Transportation Electrification*, 2(2), 150–159, 2016.
* **[[55]](https://doi.org/10.1109/TEC.2006.875469)** N. Urasaki, T. Senjyu, K. Uezato és T. Funabashi: „Adaptive Dead-Time Compensation Strategy for Permanent Magnet Synchronous Motor Drive”. *IEEE Transactions on Energy Conversion*, 22(2), 271–280, 2007.
