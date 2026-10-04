## 2.2. IPMSM mezőorientált szabályozása (FOC)

A 2.1. alfejezetben bemutatott nemlineáris gépmodell adja a belső állandómágneses szinkronmotor (IPMSM) szabályozásának alapját. A villamos szervokormány (EPS) hajtásában a gyors nyomatékválasz, a kis nyomatékhullámosság, a veszteségek korlátozása és az inverter rendelkezésre álló feszültségének kihasználása együttes követelmény [[1]](https://doi.org/10.1109/MCS.2003.1251179), [[47]](https://doi.org/10.1016/S0389-4304(01)00126-6).

A szabályozási célok mellett a funkcionális biztonsági követelményeket is figyelembe kell venni. Meghatározásuk a teljes rendszer ISO 26262 szerinti veszélyelemzéséhez és kockázatértékeléséhez kapcsolódik [[3]](https://www.iso.org/standard/68383.html).

A **mezőorientált szabályozás (Field-Oriented Control, FOC)** a villamos mennyiségeket a forgórészhez kötött koordinátarendszerben kezeli. A $d$ tengely a permanens mágnesek alapvető fluxusirányához igazodik, a $q$ tengely arra merőleges. Közel stacionárius üzemben az alapfrekvenciás áramok ebben a rendszerben közel állandó mennyiségekké válnak, ezért PI szabályozókkal követhetők [[16]](https://doi.org/10.1002/9780470876541). Ez önmagában nem jelent független tengelydinamikát: a szaliencia, a kereszttelítődés és a sebességfeszültségek továbbra is csatolják a két áramkomponenst.

A jelölések a 2.1. alfejezettel közösek. A rotorhoz kötött bázisból az álló bázisba forgató mátrix, illetve a derékszögű forgatást leíró mátrix:

$$
\mathbf P(\theta_e)=
\begin{bmatrix}\cos\theta_e&-\sin\theta_e\\ \sin\theta_e&\cos\theta_e\end{bmatrix},
\qquad
\mathbf J=\begin{bmatrix}0&-1\\1&0\end{bmatrix},
\qquad
\mathbf x_{dq}=\mathbf P^T(\theta_e)\mathbf x_{\alpha\beta},
\qquad \omega_e=p\omega_m .
\tag{2.86}
$$

Az amplitúdóinvariáns Clarke–Park-transzformáció mellett a $dq$ áramvektor normája szimmetrikus szinuszos üzemben a fázisáram csúcsértéke, nem az effektív értéke. Egy háromfázisú csatorna villamos teljesítménye $P_e=\tfrac32\mathbf u_{dq}^T\mathbf i_{dq}$. A további áram-, feszültség-, nyomaték- és veszteségképletek ezt a konvenciót követik.

A vizsgált hajtásban a referencia-generálás periódusa $T_{\mathrm{slow}}=1\ \text{ms}$, a belső áramszabályozó mintavételi ideje $T_s=100\ \mu\text{s}$. A szabályozási periódus, az inverter kapcsolási periódusa és a kitöltési tényezők frissítési periódusa külön időzítési mennyiség. A $10\ \text{kHz}$-es szabályozási frekvenciából ezért nem határozható meg a PWM kapcsolási frekvenciája.

---

### 2.2.1. Két-időléptékű FOC architektúra és EPS hajtáslánci beágyazás

A két-időléptékű struktúrában a lassabb szint nyomatékigényből és üzemi korlátokból állítja elő az áramreferenciákat, a gyorsabb szint pedig a mért áramokat szabályozza és az inverter feszültségparancsát képzi. A 2-9. ábra e funkcionális kapcsolatot szemlélteti.

![2-9. ábra: A két-időléptékű EPS mezőorientált szabályozási architektúra](../outputs/figures/chapter2/fig_5_9_foc_cascade_architecture.png)

*2-9. ábra: Az EPS mezőorientált szabályozásának funkcionális felépítése két háromfázisú csatornával. A referencia-generálás periódusa $T_{\mathrm{slow}}=1\ \text{ms}$, a csatornánkénti belső áramszabályozás mintavételi ideje $T_s=100\ \mu\text{s}$. Az áramreferenciák az amplitúdóinvariáns dq-konvenció szerinti fázisáram-csúcsértékek. A mechanikai és villamos szög, illetve szögsebesség kapcsolata $\theta_e=p\theta_m$ és $\omega_e=p\omega_m$. A mezőgyengítés a referencia-generáló szint feladata.*

A duális háromfázisú hajtás két inverterrel táplált tekercsrendszert használ. A nyomaték megosztható a két csatorna között. A hibás állapotra méretezett szabályozás a hibafelismeréssel és a hibás csatorna leválasztásával együtt teszi lehetővé a csökkentett képességű működést [[46]](https://doi.org/10.1109/TPEL.2019.2900599). Ennek feltételeit a közös tengely, a mágneses csatolás, a tápellátás és a felügyeleti funkciók figyelembevételével kell meghatározni.

Egyszerű nyomatékmegosztási leírásban az egyes csatornák referenciaértékei:

$$
T_{\mathrm{ref},1}=\alpha_1T_{\mathrm{req}},\qquad
T_{\mathrm{ref},2}=\alpha_2T_{\mathrm{req}},\qquad
\alpha_1+\alpha_2=1,\qquad 0\le\alpha_1,\alpha_2\le1 .
\tag{2.87}
$$

Szimmetrikus névleges üzemben $\alpha_1=\alpha_2=0{,}5$ választható. A tényleges megosztásnak figyelembe kell vennie az engedélyezett csatornákat és azok pillanatnyi nyomatékképességét. Egyetlen megmaradó csatornára a teljes nyomatékigény csak akkor rendelhető át, ha annak áram-, feszültség- és termikus korlátai ezt megengedik.

Az eredő elektromágneses nyomaték első közelítésben $T_{e,1}+T_{e,2}$. A kormánymű kimenő nyomatékát ebből a veszteségek és a mechanikai áttétel figyelembevételével kell meghatározni.

A két szint feladatmegosztása a következő:

- **Lassú referencia-generálás:** a nyomatékigény és az üzemi korlátok alapján megengedett árammunkapont meghatározása, MTPA és mezőgyengítés, valamint a referenciák változási sebességének korlátozása.
- **Gyors áramszabályozás:** áramtranszformáció, diszkrét PI szabályozás, teljes fluxustérkép-alapú feszültség-előrecsatolás és szétcsatolás, feszültségkorlátozás és integrátor-telítésgátlás, szögelőretartás, moduláció és inverterkompenzáció.
- **Adatátadás:** az áramreferenciák, szabályozóerősítések és állapotjelek időben összehangolt átadása. Egy szabályozási lépéshez összetartozó referencia- és paraméterértékek szükségesek.

A járműszintű rásegítési nyomaték képzése az áramreferencia-generálás fölötti felügyeleti funkció. A belső hurok feladata a megengedett árammunkapont követése, nem a járműoldali nyomatékigény meghatározása.

---

### 2.2.2. Felső szintű áramreferencia-generálás

A referencia-generálás célja, hogy a kért nyomatékhoz olyan $\mathbf i_{dq}^*=[i_d^*,i_q^*]^T$ munkapont tartozzon, amely a rendelkezésre álló áram- és feszültségtartományban megvalósítható. Alapfordulatszám alatt a rézveszteség szempontjából kedvező MTPA-pálya követhető. A feszültségkorlát aktiválódásakor mezőgyengítés szükséges, nagy sebességnél pedig a maximálisan elérhető nyomatékot a feszültségkorlát menti optimum határozza meg [[18]](https://doi.org/10.1109/28.60058), [[35]](https://doi.org/10.1109/IECON.2016.7793556).

A 2-10. ábra e tartományok kapcsolatát a következőkben levezetett, állandó induktivitású elméleti határesetben szemlélteti. A nemlineáris fluxustérkép mellett a korlátokat és az optimális pályákat a teljes térképből kell meghatározni.

![2-10. ábra: Elméleti működési tartományok állandó paraméterű IPMSM-modellben](../outputs/figures/chapter2/fig_5_10_operating_regions_dq_plane.png)

*2-10. ábra: Normalizált elméleti munkapontgörbék a dq áramsíkon, állandó $L_d,L_q$ induktivitásokkal és $R_s=0$ feltételezéssel. Ezek nem a vizsgált motor mért vagy teljes fluxustérképéből számított görbék. A választott arányok $L_q/L_d=1{,}7$ és $\Psi_{\mathrm{PM}}/(L_dI_{\max})=0{,}6$. Az áramok a fázisáram megengedett csúcsértékével, $I_{\max}$ értékével normáltak. A sebességparaméter $\kappa=\omega_eL_dI_{\max}/U_{\max}$, ahol $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. A szürke szintvonalak az egy háromfázisú csatornára vonatkozó $T_e/(\tfrac32pL_dI_{\max}^2)$ normalizált nyomatékot jelölik. A kör az áramkorlát, az ellipszisek a feszültségkorlát görbéi, nem teljesítménykorlátok. A B pont az áramkorláton végződő MTPA-pálya és az alapsebességhez tartozó ellipszis metszéspontja, a D pont az áramkorlátról az MTPV-pályára való áttérés. A választott $\Psi_{\mathrm{PM}}/L_d<I_{\max}$ arány lehetővé teszi az MTPV-szakasz elérését ebben az elméleti példában.*

Az áramsík geometriai értelmezésénél az alábbi különbségek lényegesek:

- Az **áramkorlát** amplitúdóinvariáns koordinátákban $i_d^2+i_q^2\le I_{\max}^2$. Az $I_{\max}$ megengedett áramamplitúdó a tekercselés, az inverter, a mérési tartomány és az üzemi hőállapot függvénye, ezért nem egyetlen, minden konfigurációban érvényes szám.
- Az **állandó nyomaték görbéi** a választott nyomatékmodell szintvonalai. Állandó $L_d,L_q$ paraméterekkel hiperbolikus jellegűek lehetnek, a telítődő fluxustérkép mellett azonban a teljes térkép alapján kell számítani őket.
- A **feszültségkorlát** az inverter által előállítható feszültségből és a motor adott munkapontbeli feszültségigényéből adódik. Az áramsíkra leképezett határ nem azonos a feszültségsík kör alakú vektorlimiterével.
- Az **üzemi zónák** az aktív korlátokkal jellemezhetők: MTPA-tartomány, feszültségkorlátozott mezőgyengítés, majd – ha a gép és a korlátok lehetővé teszik – MTPV-tartomány. A zónák határsebessége a nyomatékigénytől, az egyenfeszültségtől, a hőállapottól és a fluxustérképtől függ, ezért nem rendelhető hozzájuk konfigurációfüggetlen fordulatszám.

#### MTPA: minimális áram adott nyomatékhoz

A **maximális nyomaték/áram munkapont (Maximum Torque Per Ampere, MTPA)** a rögzített nyomaték előállításához szükséges áramnormát minimalizálja. Ez szimmetrikus tekercselés és adott $R_s$ mellett a rézveszteséget is minimalizálja. A teljes hajtásveszteség optimuma ettől eltérhet, mert a vasveszteség és az inverterveszteség is munkapontfüggő [[49]](https://doi.org/10.26190/unsworks/31194).

Az analitikus pálya **kizárólag a szögharmonikusok és kereszttelítődés nélküli, állandó paraméterű elméleti határesetben** vezethető le zárt alakban. Legyen $\Delta L=L_q-L_d>0$, $\Psi_{\mathrm{PM}}>0$, továbbá $\lambda_d=\Psi_{\mathrm{PM}}+L_di_d$ és $\lambda_q=L_qi_q$. Az $I_a$ áramamplitúdóhoz tartozó pozitív nyomatékot az

$$
T_e=\frac32p\big[\Psi_{\mathrm{PM}}-\Delta L\,i_d\big]i_q,
\qquad i_q=+\sqrt{I_a^2-i_d^2}
\tag{2.88}
$$

összefüggés írja le. Rögzített $I_a$ mellett a nyomaték maximumának feltétele

$$
2\Delta L\,i_d^2-\Psi_{\mathrm{PM}}i_d-\Delta L\,I_a^2=0.
\tag{2.89}
$$

A fizikailag megfelelő, negatív $d$ áramú gyök:

$$
i_{d,\mathrm{MTPA}}=
\frac{\Psi_{\mathrm{PM}}}{4(L_q-L_d)}
-\sqrt{\frac{\Psi_{\mathrm{PM}}^2}{16(L_q-L_d)^2}+\frac{I_a^2}{2}} .
\tag{2.90}
$$

A negatív $i_d$ ebben a konvencióban pozitív reluktancianyomaték-többletet ad pozitív $i_q$ mellett. Negatív nyomatékigénynél a szimmetrikus modell $q$ komponense előjelet vált, míg a megfelelő $d$ komponens változatlan.

Az $L_q=L_d$ határesetben a (2.90) az osztás miatt nem értékelhető közvetlenül. A megfelelő határérték $i_d=0$. Szaliencia és telítődés mellett az $i_d=0$ választás általában nem MTPA.

Ugyanezen lineáris határesetben a nyomatékból számítható $q$ referencia:

$$
i_{q,\mathrm{ref}}=
\frac{2T_{\mathrm{ref}}}
{3p\big[\Psi_{\mathrm{PM}}+(L_d-L_q)i_{d,\mathrm{ref}}\big]} .
\tag{2.91}
$$

A (2.90) és (2.91) nem két független kiértékelési lépés tetszőlegesen előírt $I_a$ és $T_{\mathrm{ref}}$ mellett. Az áramnormának és a nyomatéki egyenletnek egyszerre kell teljesülnie. A referencia-generátor vagy közös egyenletrendszert old meg, vagy az előzetesen kiszámított, nyomaték szerint paraméterezett pályát használja.

A lineáris levezetés után az MTPA-feladat az átlagos nemlineáris fluxustérképre is felírható. Ezt $\bar{\boldsymbol{\lambda}}_{dq}(\mathbf i_{dq})$ jelöli, és a hozzá tartozó átlagos dq-nyomatékmodell $\bar T_e(\mathbf i_{dq})=\tfrac32p(\bar\lambda_di_q-\bar\lambda_qi_d)$. Az optimalizálási feladat:

$$
\begin{aligned}
\mathbf i_{dq,\mathrm{MTPA}}^*
&=\arg\min_{\mathbf i_{dq}\in\mathcal D_{\mathrm{LUT}}}
             (i_d^2+i_q^2),\\
\text{feltételek:}\qquad
\bar T_e(\mathbf i_{dq})&=T_{\mathrm{ref}},
\qquad i_d^2+i_q^2\le I_{\max}^2 .
\end{aligned}
\tag{2.92}
$$

A $\mathcal D_{\mathrm{LUT}}$ az azonosítás és a keresőtábla érvényes tartománya. Ha a nyomatéki feltétel ezen belül nem teljesíthető, a kérés korlátozandó. A nyomatéktérkép használata és a kereszttelítődés figyelembevétele összhangban áll a telített gépekre vonatkozó MTPA-irodalommal [[39]](https://doi.org/10.1109/TIA.2003.816538), [[54]](https://doi.org/10.1109/tte.2016.2528505).

A kereszt-szorzatos $\bar T_e$ képlet **átlagos dq-modell**. Konzervatív mágneses modellben a kereszttermék akkor írja le a teljes nyomatékot, ha a dq-koenergia explicit szögfüggetlen. Szögfüggő koenergia esetén a pillanatnyi nyomatékhoz a rögzített dq áram mellett vett explicit szögderivált is hozzájárul.

A fogazási nyomaték meghatározásához az áramtól független $C(\theta_e)$ koenergiatag is szükséges, amelyet az áram szerinti fluxusderiváltak nem határoznak meg. Az átlagos nyomatékra optimalizált referencia ezért nem írja le a pillanatnyi nyomatékhullámosságot.

Az optimalizálás eredménye nyomaték szerint paraméterezett keresőtáblában tárolható, így a referencia előállításához elegendő az interpoláció. A választott $d$ áramhoz tartozó $q$ referencia a nyomatéktérkép inverz kiértékelésével határozható meg. Ehhez a felhasznált nyomatékszelet monotonitása szükséges [[35]](https://doi.org/10.1109/IECON.2016.7793556). Az előzetesen meghatározott pálya mellett az adaptív jelinjektálás a paraméterváltozásokhoz igazodó MTPA-keresés szakirodalmi alternatívája [[52]](https://doi.org/10.1109/TPEL.2012.2195203).

#### Feszültségkorlát és zárt hurkú mezőgyengítés

Ideális, két szintű inverter lineáris SVPWM tartományában az amplitúdóinvariáns feszültségvektor minden irányban megengedett legnagyobb normája $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. Például $U_{\mathrm{DC}}=12\ \text{V}$ esetén ez $6{,}93\ \text{V}$ fázisfeszültség-csúcsérték. A tényleges vezérlés tartalékot hagyhat a minimális impulzusszélességre, a holtidőre, a tranziensekre és további feszültségkomponensekre.

A teljes fluxusmodell legyen $\boldsymbol{\lambda}_{dq}(\mathbf i_{dq},\theta_e)$. Rögzített $dq$ áramú, állandó sebességű működésben, tehát $\dot{\mathbf i}_{dq}=0$ mellett:

$$
\begin{aligned}
\mathbf u_{dq}(\theta_e)
&=R_s\mathbf i_{dq}
+\omega_e\left(
\frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol{\lambda}_{dq}\right),\\
\max_{\theta_e\in\Theta}
\left\|\mathbf u_{dq}(\theta_e)\right\|^2
&\le U_{\max}^2 .
\end{aligned}
\tag{2.93}
$$

A $\Theta$ szögtartománynak a választott harmonikus reprezentáció teljes vizsgált periódusát kell lefednie. Harmonikusok nélküli átlagmodellben a feltétel

$$
\big(R_si_d-\omega_e\bar\lambda_q\big)^2+
\big(R_si_q+\omega_e\bar\lambda_d\big)^2\le U_{\max}^2
\tag{2.94}
$$

alakra egyszerűsödik. A harmonikus modellben a $\partial\boldsymbol{\lambda}_{dq}/\partial\theta_e$ tag általában nem hagyható el.

Tranziens áramváltozáskor a differenciális induktivitás és az áramderivált szorzata is feszültséget igényel. A stacionárius korlát ezért önmagában nem biztosítja a tranziens megvalósíthatóságát.

Csak az állandó $L_d,L_q$ paraméterű és $R_s=0$ elméleti határesetben adódik a közismert ellipszis:

$$
\big(\Psi_{\mathrm{PM}}+L_di_d\big)^2+(L_qi_q)^2
\le\left(\frac{U_{\max}}{|\omega_e|}\right)^2,\qquad \omega_e\ne0 .
\tag{2.95}
$$

Ennek középpontja $(-\Psi_{\mathrm{PM}}/L_d,0)$, féltengelyei $U_{\max}/(|\omega_e|L_d)$ és $U_{\max}/(|\omega_e|L_q)$.

A telítődő fluxustérkép mellett a feszültséghatár általában **nemlineáris görbe**, ezért az állandó induktivitásokkal rajzolt ellipszis ezért nem jellemzi a teljes üzemi tartományt. Kis egyenfeszültségű, nagyáramú EPS hajtásban az $R_si$ feszültségesés sem tekinthető általánosan elhanyagolhatónak.

A **feszültségszabályozott mezőgyengítés (Voltage Control Loop Field Weakening, VCL FW)** a feszültségkihasználtság növekedésekor negatívabb $d$ referenciával csökkenti a feszültségigényt [[36]](https://doi.org/10.1109/IPEC.2010.5543323). Egy lehetséges, pozitív erősítésekkel megadott elméleti PI struktúra:

$$
\begin{aligned}
e_U&=U_{\max,\mathrm{ref}}-U_{\mathrm{mag}},\\
\Delta i_{d,\mathrm{FW}}
&=\operatorname{sat}_{[\Delta i_{d,\min},\,0]}
\left(K_{p,\mathrm{fw}}e_U+K_{i,\mathrm{fw}}\int e_U\,dt\right),\\
i_d^*&=\operatorname{sat}_{[i_{d,\min},\,i_{d,\max}]}
\left(i_{d,\mathrm{MTPA}}^*+\Delta i_{d,\mathrm{FW}}\right),
\qquad U_{\max,\mathrm{ref}}=k_vU_{\max},\quad 0<k_v<1 .
\end{aligned}
\tag{2.96}
$$

Túltelítéskor $e_U<0$, ezért a korrekció negatív irányú. A képlet korrekciós áramot ad hozzá az MTPA-referenciához. Ettől eltér az a struktúra, amelyben a PI kimenete önálló, abszolút $d$ referencia, és ennek, valamint az MTPA-referenciának a minimumát választják. A korrekció korlátozásához integrátor-telítésgátlás is szükséges.

Az új $d$ referencia mellett a $q$ komponenst a nyomatéktérkép és az áramkorlát alapján ismét meg kell határozni. Az eredeti $i_q$ változatlan megtartása általában nem őrzi meg sem a nyomatékot, sem az áramkorlát teljesülését.

A két-időléptékű felépítésben a mezőgyengítés a referencia-generáló szinthez tartozik. A vizsgált hajtás belső áramhurokjában külön mezőgyengítő szabályozó nem aktív. A gyors hurok a felső szinttől kapott áramreferenciákat követi.

Az $U_{\mathrm{mag}}$ visszacsatolást a nyers feszültségigényből vagy a kihasználtsági hibából kell képezni. A már korlátozott feszültség normája nem őrzi meg a határ fölötti igény nagyságát. Kis sebességnél és induláskor a táblázati határok és a minimumfeszültség kezelése is lényeges.

#### MTPV és a mezőgyengítés elméleti határa

A **maximális nyomaték/feszültség munkapont (Maximum Torque Per Volt, MTPV)** a feszültségkorlátozott tartományban a megengedett feszültség mellett elérhető legnagyobb, kívánt előjelű nyomatékhoz tartozik. A nemlineáris modellben a $\operatorname{sgn}(T_{\mathrm{ref}})\bar T_e$ célfüggvényt kell maximalizálni a (2.93), az áramkorlát és a LUT-tartomány mellett. Ha az optimumon az áramkorlát is aktív, a pályát a két korlát együtt határozza meg. A tiszta MTPV-pálya csak az áramkorlátot kielégítő szakaszon követhető [[19]](https://doi.org/10.1109/TIA.2002.803013), [[53]](https://doi.org/10.1109/ISIE.2010.5637031).

A zárt alakú összefüggés ismét csak a lineáris, $R_s=0$, $\Psi_{\mathrm{PM}}>0$, $L_q>L_d$ határesetben érvényes. Legyen $C=U_{\max}/|\omega_e|$, $x=\lambda_d$ és $y=\lambda_q$. A pozitív nyomatéki ágban $y>0$, az aktív feszültségkorlát pedig $x^2+y^2=C^2$. Mivel

$$
T_e=\frac{3p}{2L_dL_q}\,y\big[L_q\Psi_{\mathrm{PM}}-(L_q-L_d)x\big],
\tag{2.97}
$$

az optimum feltétele $2(L_q-L_d)x^2-L_q\Psi_{\mathrm{PM}}x-(L_q-L_d)C^2=0$. A megfelelő negatív fluxusú gyökből:

$$
i_{d,\mathrm{MTPV}}=
-\frac{\Psi_{\mathrm{PM}}}{L_d}
+\frac{L_q\Psi_{\mathrm{PM}}-
\sqrt{(L_q\Psi_{\mathrm{PM}})^2+
8(L_q-L_d)^2\left(\dfrac{U_{\max}}{|\omega_e|}\right)^2}}
{4L_d(L_q-L_d)} .
\tag{2.98}
$$

A hozzá tartozó $i_q$ a fluxuskörből számítandó, előjele a kívánt nyomatékág szerint választandó. A formula nem érvényes $\omega_e=0$ vagy $L_q=L_d$ esetén. Ezek külön határesetek.

A lineáris modell karakterisztikus árama $I_{\mathrm{ch}}=\Psi_{\mathrm{PM}}/L_d$. Ha $I_{\mathrm{ch}}<I_{\max}$, a feszültségellipszis középpontja az áramkorláton belül van. Az ideális, ellenállás- és veszteségmentes modellben ekkor a mezőgyengítésnek nincs véges villamos üresjárási sebességhatára.

A valódi motor megengedett fordulatszámát és nyomatékát azonban a mechanikai fordulatszámhatár, a veszteségek, a demagnetizációs határ, a harmonikusok és az inverterkorlátok továbbra is korlátozzák. Az ideális eredmény nem jelent tetszőleges fordulatszámon fenntartható, nem csökkenő nyomatékot. Nemlineáris térképnél a kis eredő fluxusú pont és annak megengedett áramtartománya közvetlenül vizsgálandó.

A nyomaték előjeléből önmagában nem következik motoros vagy generátoros üzem. A mechanikai teljesítmény $P_m=T_e\omega_m$: azonos előjelű nyomaték és sebesség motoros, ellentétes előjelű nyomaték és sebesség generátoros állapotot jelöl. Az $R_si$ tag miatt a feszültségkorlát a két teljesítményirányban különbözhet, ezért a pozitív fordulatszámhoz rajzolt motoros görbe nem tükrözhető minden körülmények között változatlanul a generátoros tartományra.

#### Külön engedélyezett fűtőáram

Az EPS referencia-generátor külső fűtőáram-kérést is kezelhet. A nyomatékképző referencia és a fűtési többlet összege csak az áram-, feszültség- és demagnetizációs korlátok mellett engedhető meg. Egy csatorna áramkorlátja és rézvesztesége:

$$
\begin{aligned}
i_{d,\mathrm{tot}}&=i_{d,\mathrm{base}}^*+\Delta i_{d,\mathrm{heat}},\\
i_{d,\mathrm{tot}}^2+i_q^{*2}&\le I_{\max}^2,\\
P_{\mathrm{Cu},1}&=\frac32R_s
\left(i_{d,\mathrm{tot}}^2+i_q^{*2}\right).
\end{aligned}
\tag{2.99}
$$

A negatív $d$ áramú ág geometriai széle $i_{d,\mathrm{tot}}=-\sqrt{I_{\max}^2-i_q^{*2}}$, de ez csak megengedett határ, nem automatikus fűtőáram-parancs. A határ minden körülmények közötti kihasználása túlzott hőterhelést vagy demagnetizációs igénybevételt okozhat. Két csatorna teljes rézvesztesége a csatornánként számított veszteségek összege.

Az átlagos, szimmetrikus dq-modellben $i_q=0$ és $\bar\lambda_q(i_d,0)=0$ mellett az átlagnyomaték zérus. Szögharmonikusok, szöghiba vagy aszimmetria mellett a pillanatnyi nyomaték ettől eltérhet.

Álló rotor esetén a rézveszteség hővé alakul. A villamos bemenő teljesítmény azonban inverterveszteséget és tranziens mágnesesenergia-változást is tartalmazhat, ezért nem azonosítható kizárólag a tekercselés Joule-hőjével.

A fűtési célú áramkomponenshez külön amplitúdó- és változásisebesség-korlát szükséges. A fűtés és a nyomatékképzés közötti prioritást a felügyelet határozza meg a rendelkezésre álló áram- és hőtartalék alapján.

---

### 2.2.3. Belső gyors áramszabályozó hurkok és nemlineáris szétcsatolás

A referencia-generáló szint által kijelölt munkapontot a gyors áramhurok követi. A referenciák és a mért $dq$ áramok összevetéséből képzi az inverter feszültségparancsát. A modellezési hibát visszacsatolással, az ellenállás-, induktív és sebességi feszültségkomponenseket előrecsatolással kezeli [[37]](https://doi.org/10.1109/28.658735), [[44]](https://doi.org/10.1109/28.845057).

A 2-11. ábra a visszacsatolt áramszabályozás, a teljes fluxusmodellből képzett előrecsatolás és a közös feszültségkorlátozás funkcionális kapcsolatát foglalja össze.

![2-11. ábra: Nemlineáris előrecsatolás, dq áramszabályozás és feszültségkorlátozás](../outputs/figures/chapter2/fig_5_11_decoupled_current_control_loop.png)

*2-11. ábra: A dq áramszabályozás elvi sémája teljes fluxustérkép-alapú előrecsatolással és vektoros feszültségkorlátozással. A $\mathbf L=\partial\boldsymbol\lambda/\partial\mathbf i$ differenciális induktivitás tenzor a kereszttelítődés nem diagonális tagjait is tartalmazza. A sebességi előrecsatolásban az explicit szögderivált és a $\mathbf J\boldsymbol\lambda$ forgatási tag együtt szerepel. A visszafejtéses integrátor-telítésgátlás a $\Delta\mathbf u=\mathbf u_{\mathrm{sat}}-\mathbf u^*$ különbséget vezeti vissza, ahol $\mathbf u^*$ a PI és az előrecsatolás teljes feszültségigénye. A rajz általános feszültségkimenetű PI modellt szemléltet.*

#### Diszkrét inkrementális PI szabályozó

Rögzített erősítések mellett a feszültségkimenetű, inkrementális PI egy szokásos alakja:

$$
u_{x,\mathrm{PI}}(k)=u_{x,\mathrm{PI}}(k-1)
+K_{p,x}\big[e_x(k)-e_x(k-1)\big]
+K_{i,x}T_s e_x(k),\qquad x\in\{d,q\}.
\tag{2.100}
$$

Itt $e_x=i_x^*-i_x$, $K_p$ mértékegysége $\text{V/A}$, $K_i$ mértékegysége $\text{V}/(\text{A}\,\text{s})$. A tárolt kimenet állapotot tartalmaz, ezért annak korlátozása és inicializálása a dinamika része. Az inkrementális alak önmagában nem garantál numerikus stabilitást vagy lökésmentes erősítésváltást.

A diszkrét integráló együttható $K_iT_s$. Ha ez közvetlenül hangolási paraméterként szerepel, a mintavételi idő már része az értékének. A szabályozóerősítések dimenzióját a kimeneti mennyiséggel együtt kell rögzíteni. Áramdimenziójú belső korrekció és azt követő feszültségérzékenységi transzformáció esetén a (2.100) feszültségkimenetű alakjának erősítései nem alkalmazhatók változatlanul.

Erősítésváltáskor a tárolt integráló állapot és az előző hibajel kezelése is a szabályozó dinamikájának része. A lökésmentes átmenethez az új erősítések mellett is folytonos kimenetet kell biztosítani.

#### A teljes fluxus-LUT előrecsatolása

Az előrecsatoláshoz a 2.1. alfejezet áram- és szögfüggő fluxusmodellje használható:

$$
\boldsymbol{\lambda}_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol{\lambda}}_{dq}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[\mathbf A_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf B_h(\mathbf i_{dq})\sin(h\theta_e)\right].
\tag{2.101}
$$

A vizsgált szabályozóban $\mathcal H=\{2,4,6\}$. A differenciális induktivitás tenzor $\mathbf L_{\mathrm{diff}}=\partial\boldsymbol{\lambda}_{dq}/\partial\mathbf i_{dq}$, elemei $L_{dd},L_{dq},L_{qd},L_{qq}$, mértékegysége $\text{H}$. A kereszttelítődés miatt a nem diagonális elemek általában nem hagyhatók el.

A gyors áramhurok a referencia munkapontjában kiértékelt modellből képez előrecsatolást:

$$
\begin{aligned}
u_d^*&=u_{d,\mathrm{PI}}+R_si_d^*
+L_{dd}\frac{di_d^*}{dt}+L_{dq}\frac{di_q^*}{dt}
+\omega_e\left(\frac{\partial\lambda_d}{\partial\theta_e}-\lambda_q\right),\\
u_q^*&=u_{q,\mathrm{PI}}+R_si_q^*
+L_{qd}\frac{di_d^*}{dt}+L_{qq}\frac{di_q^*}{dt}
+\omega_e\left(\frac{\partial\lambda_q}{\partial\theta_e}+\lambda_d\right).
\end{aligned}
\tag{2.102}
$$

A fluxusok és deriváltak itt ugyanazon $(\mathbf i_{dq}^*,\theta_e)$ munkapontban értendők. A referenciaalapú kiértékelés előrecsatolás, nem a tényleges motorállapot pontos linearizálása. A modell-, szög-, ellenállás- és időzítési hiba a PI visszacsatolásra marad. Harmonikusok nélküli modellben a sebességi tagok $-\omega_e\lambda_q$ és $+\omega_e\lambda_d$. A negatív, illetve pozitív előjel a rögzített $\mathbf P$ és $\mathbf J$ konvencióból következik.

Az ellenállásparaméter értelmezéséhez a feszültségmodell határfelületét is rögzíteni kell. A motor kapocsmodelljében $R_s$ a tekercselés fázisellenállása. A hajtásoldali ellenállás-előrecsatolás ezen felül a csatlakozások és a teljesítménytranzisztorok hőmérsékletfüggő ellenállását is figyelembe veszi. E járulékos tagok a hajtás feszültségeséséhez tartoznak, a (2.99) szerinti motor-rézveszteségben azonban csak a tekercselés ellenállása szerepel.

A fázisellenállás választott referenciaértéke $R_s(T_0)=7{,}64\ \text{m}\Omega$, ahol $T_0=22\,{}^\circ\text{C}$. A lineáris hőmérsékletmodell abszolút meredeksége $dR_s/dT=0{,}0224\ \text{m}\Omega/\text{K}$.

Ennek megfelelően $R_s(T)=R_s(T_0)[1+\alpha(T-T_0)]$, ahol a relatív együttható $\alpha=(dR_s/dT)/R_s(T_0)\approx0{,}00293\ \text{K}^{-1}$. Az abszolút meredekség és a relatív együttható eltérő dimenziójú mennyiség.

A fluxustérkép áram szerinti kiértékelése bilineáris interpolációval történik, amelyet a szögharmonikus együtthatók összegzése egészít ki. A fizikai $\lambda_d,\lambda_q$ fluxuskapcsolódásokat meg kell különböztetni a belőlük képzett $\partial\lambda_d/\partial\theta_e-\lambda_q$ és $\partial\lambda_q/\partial\theta_e+\lambda_d$ sebességi kombinációktól. A (2.102) összefüggésben az utóbbiak $\omega_e$ szorzóval adják a sebességfeszültséget.

A referencia deriváltja az egymást követő áramreferenciák különbségéből közelíthető. A vizsgált szabályozó az előrecsatoláshoz használt deriváltat komponensenként korlátozza, így a nagy referenciaváltozás nem okoz korlátlan induktív feszültségigényt. Ez a deriválttag korlátozása, nem a tényleges áramváltozás vagy az átadott referencia meredekségének fizikai korlátja.

A differenciális induktivitás az áram szerinti derivált, és nem azonos a fluxus és az áram hányadosával vagy egy konstans szekáns induktivitással. Az együtthatók és derivált-táblák belső konzisztenciája, a rácshatárok kezelése és az azonosított tartományon belüli pozitív differenciális viselkedés a nemlineáris előrecsatolás megbízhatóságának feltétele. Az interpoláció nem távolítja el automatikusan a mérési zajt vagy a modellhibát.

A vizsgált áramhurok a PI belső korrekcióját munkapontfüggő feszültségérzékenységi mátrixszal képezi le a két tengely feszültségére. Ez a szétcsatolási transzformáció nem azonos a $\mathbf L_{\mathrm{diff}}$ differenciális induktivitás tenzorral: az induktivitás az áramdinamikát, a feszültségérzékenység pedig az adott üzemi állapot feszültségigényének áramfüggését jellemzi.

Az álló koordinátarendszerben ugyanennek a fluxusmodellnek a sebességfeszültsége más alakú:

$$
\mathbf b_{dq}=
\frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol{\lambda}_{dq}
-\mathbf L_{\mathrm{diff}}\mathbf J\mathbf i_{dq},
\qquad
\mathbf e_{\alpha\beta}^{\mathrm{LUT}}=\omega_e\mathbf P\mathbf b_{dq}.
\tag{2.103}
$$

A $-\mathbf L_{\mathrm{diff}}\mathbf J\mathbf i_{dq}$ tag az álló áramderiváltra történő áttérésből ered, ezért nem kell még egyszer hozzáadni a (2.102) forgó rendszerbeli előrecsatolásához. Ez a kapcsolat teremti meg a későbbi szenzor nélküli szabályozás álló koordinátarendszerbeli modelljét.

#### Vektoros feszültségkorlátozás és anti-windup

A feszültségparancsot először az összes PI és előrecsatoló komponens összegéből kell képezni. Egy választott kör alakú határhoz tartozó radiális limiter:

$$
\mathbf u_{dq,\mathrm{sat}}^*=
\begin{cases}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|\le U_{\mathrm{lim}},\\
\dfrac{U_{\mathrm{lim}}}{\|\mathbf u_{dq}^*\|}\mathbf u_{dq}^*,
&\|\mathbf u_{dq}^*\|>U_{\mathrm{lim}} .
\end{cases}
\tag{2.104}
$$

Ez a művelet megőrzi a nem zérus parancs irányát a $dq$ feszültségsíkban. A kitöltési korlát, a holtidő-kompenzáció és a külön hozzáadott feszültségkomponensek miatt az inverter által előállított feszültség iránya ettől eltérhet.

A vizsgált hajtás körlimiterének $U_{\mathrm{lim}}$ értéke a megengedett kitöltési tartományt és a modulációs indexet is figyelembe veszi. Ezért nem azonosítható feltétlenül az ideális lineáris $U_{\mathrm{DC}}/\sqrt3$ határral.

A radiális limiter önmagában nem anti-windup: a PI állapota a meg nem valósult feszültség miatt tovább növekedhet. A klasszikus visszafejtéses, feszültségkimenetű PI telítésgátlás egyik diszkrét alakja:

$$
\begin{aligned}
\mathbf z_I(k+1)&=\mathbf z_I(k)
+T_s\mathbf K_i\mathbf e(k)
+T_sK_{\mathrm{aw}}
\left[\mathbf u_{dq,\mathrm{sat}}^*(k)-\mathbf u_{dq}^*(k)\right],\\
\mathbf u_{dq,\mathrm{PI}}(k)&=\mathbf K_p\mathbf e(k)+\mathbf z_I(k).
\end{aligned}
\tag{2.105}
$$

Itt $\mathbf z_I$ feszültségdimenziójú integráló állapot, $K_{\mathrm{aw}}$ mértékegysége $\text{s}^{-1}$, a visszavezetett különbség pedig a **telített mínusz nyers teljes feszültségvektor**. A PI-részt az összesített, előrecsatolást is tartalmazó vektor korlátozásából kell korrigálni. A (2.105) általános visszafejtéses tervezési összefüggés [[16]](https://doi.org/10.1002/9780470876541), [[38]](https://doi.org/10.1109/CPE.2009.5156047).

A vizsgált áramhurok a feszültségkihasználtság alapján feltételes állapotkorrekciót alkalmaz, amely a $d$ tengelyt részesíti előnyben. A korrekció a tárolt szabályozói állapotot módosítja, míg a motor tényleges áramválasza továbbra is a feszültségkorlátozott gépdinamikából következik. E megoldást meg kell különböztetni a (2.105) szerinti visszafejtéses telítésgátlástól.

A telítés és a mezőgyengítés együtt értelmezendő: a gyors anti-windup a szabályozóállapotot védi, a lassú referencia-generátor pedig megvalósítható árammunkapontot keres. Egyik funkció sem helyettesíti a másikat.

#### Munkapontfüggő erősítésütemezés

Egy ténylegesen szétcsatolt, elsőrendű $L\dot i+R_si=u$ csatornára az IMC-alapú névleges hangolás $K_p=\omega_{\mathrm{bw}}L$, $K_i=\omega_{\mathrm{bw}}R_s$. A differenciális induktivitás változását követő diagonális közelítés:

$$
K_{p,d}=\omega_{\mathrm{bw}}L_{dd},\qquad
K_{p,q}=\omega_{\mathrm{bw}}L_{qq},\qquad
K_{i,d}=K_{i,q}=\omega_{\mathrm{bw}}R_s .
\tag{2.106}
$$

A formula feszültségkimenetű, ideális PI csatornára vonatkozik. Erős keresztcsatolásnál a teljes mátrixos $\mathbf K_p=\omega_{\mathrm{bw}}\mathbf L_{\mathrm{diff}}$ összefüggés szemlélteti a csatolási elemek szerepét.

A megvalósíthatóságot és a stabilitást a diszkrét késleltetésekkel, a mérési szűréssel és a feszültségkorlátozással együtt kell vizsgálni. A diagonális ütemezés nem garantál pontosan állandó sávszélességet [[37]](https://doi.org/10.1109/28.658735), [[40]](https://doi.org/10.1109/ACCESS.2025.3571610).

A munkapontfüggő erősítésütemezéshez az erősítések a sebesség és a nyomaték függvényében is megadhatók. A profilok közötti átmenetnél hiszterézis és folytonos állapotkezelés mérsékelheti a kapcsolgatást és a kimeneti ugrást. Az erősítések skálázását az áramhurok kimeneti dimenziójával és a mintavételi idővel összhangban kell megválasztani.

---

### 2.2.4. Térvektor-moduláció, inverter-nemidealitások és diszkrét késleltetések

A korlátozott feszültségparancsot az inverter kapcsolási állapotainak időbeli átlagolásával kell előállítani. A térvektor-moduláció (Space Vector Pulse Width Modulation, SVPWM) a két szintű inverter hat aktív és két zérus kapcsolási állapotát használja [[41]](https://doi.org/10.1109/5.301684).

A 2-12. ábra a feszültséghexagon geometriai korlátait, egy szimmetrikus kapcsolási sorrendet és a szögelőretartás elvét mutatja.

![2-12. ábra: SVPWM feszültséghexagon és digitális végrehajtási időzítés](../outputs/figures/chapter2/fig_5_12_svpwm_hexagon_timing.png)

*2-12. ábra: Ideális SVPWM feszültséghexagon, szimmetrikus kapcsolási sorrend és szögelőretartás. Az aktív vektorok normája $2U_{\mathrm{DC}}/3$, a beírt kör sugara $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. A 000 és 111 kapcsolási állapot zérusvektort ad. A normalizált példa feszültségnormája $\|\mathbf u_{\alpha\beta}^*\|/U_{\mathrm{DC}}=0{,}5$, szektoron belüli szöge $28^\circ$. A kapcsolássor e referencia időátlagát állítja elő, holtidő és kitöltési korlát nélkül. Az időtengely $t/T_{\mathrm{PWM}}$. Az áramtranszformációhoz használt $\theta_I$ és a feszültségtranszformációhoz használt $\theta_U$ külön időponthoz tartozik. A $k_I$ és $k_U$ a késleltetések $T_s$ egységben megadott dimenziómentes paraméterei. A $T_s=100\ \mu\text{s}$ szabályozási periódus nem határozza meg $T_{\mathrm{PWM}}$ értékét.*

#### Feszültségszintézis és amplitúdókonvenció

A parancsolt $\mathbf u_{\alpha\beta}^*$ vektor egy szektorban a két szomszédos aktív vektor és a zérusállapotok súlyozott átlaga. A kapcsolási periódust $T_{\mathrm{PWM}}$ jelöli:

$$
\begin{aligned}
\mathbf u_{\alpha\beta}^*T_{\mathrm{PWM}}
&=\mathbf V_xT_x+\mathbf V_yT_y+\mathbf V_0T_0,\\
T_0&=T_{\mathrm{PWM}}-T_x-T_y,\\
T_x&=\frac{\sqrt3\,T_{\mathrm{PWM}}}{U_{\mathrm{DC}}}
\|\mathbf u_{\alpha\beta}^*\|
\sin\left(\frac{\pi}{3}-\theta_{\mathrm{sec}}\right),\\
T_y&=\frac{\sqrt3\,T_{\mathrm{PWM}}}{U_{\mathrm{DC}}}
\|\mathbf u_{\alpha\beta}^*\|\sin\theta_{\mathrm{sec}} .
\end{aligned}
\tag{2.107}
$$

A $\theta_{\mathrm{sec}}\in[0,\pi/3]$ szög a parancsolt álló feszültségvektor szektoron belüli iránya. Az aktív vektorok normája $2U_{\mathrm{DC}}/3$, a zérusvektor pedig $\mathbf V_0=\mathbf0$. A lineáris szintézis feltétele $T_x,T_y,T_0\ge0$. A hexagonba írt $U_{\mathrm{DC}}/\sqrt3$ sugarú kör minden szögben teljesíti ezt a feltételt.

Az $U_{\max}=U_{\mathrm{DC}}/\sqrt3$ határ **fázisfeszültség-csúcsértéknek megfelelő térvektornorma**. A hozzá tartozó fázisfeszültség effektív értéke $U_{\mathrm{DC}}/\sqrt6$, a vonali feszültség effektív értéke $U_{\mathrm{DC}}/\sqrt2$. A $dq$ normát tehát nem szabad közvetlenül vonali effektív feszültségként értelmezni. E konvenció mellett a (2.93), (2.102) és (2.107) ugyanazt a feszültségskálát használja.

A vizsgált hajtás a három fázisparancs maximuma és minimuma alapján közös módusú eltolást képez, majd korlátozza a kitöltési tényezőket. A közös módusú összetevő a vonali feszültségeket változatlanul hagyja, és a lineáris tartományban az SVPWM-mel azonos feszültségkihasználást ad. A kitöltési korlát elérésekor a fázisparancsok levágása torzítást okoz. A túlmoduláció külön feszültségszintézis-feladat [[42]](https://doi.org/10.1109/63.261026).

#### Mintavétel, számítás és szögelőretartás

A digitális szabályozás késleltetése az ADC mintavételi időpontjából, a számításból, a PWM regiszterfrissítésből és a feszültség átlagolásából adódik. Ezeket az adott hardveres időzítés alapján kell összegezni. Egy $T_u$ frissítési periódusú zérusrendű tartó és $\tau_c$ tiszta késleltetés folytonos közelítése:

$$
G_{\mathrm{delay}}(s)=
e^{-s\tau_c}\frac{1-e^{-sT_u}}{sT_u}
\approx e^{-s(\tau_c+T_u/2)} .
\tag{2.108}
$$

A közelítés a kisfrekvenciás fázisviselkedést írja le. A szabályozó hangolásához a tényleges mintavételi és frissítési időpontokból származó késleltetés szükséges. Ha a kapcsolási, frissítési és szabályozási periódus eltér, ezek hatását külön kell figyelembe venni.

A forgó feszültségparancsot a várható alkalmazási időponthoz tartozó szöggel kell visszatranszformálni. Állandó sebességű extrapolációval:

$$
\theta_{e,u}(k)=
\operatorname{wrap}_{2\pi}
\big[\theta_e(k)+\omega_e(k)\tau_u\big] .
\tag{2.109}
$$

A vizsgált hajtás külön áram- és feszültségoldali szögelőretartási paramétert használ. Az áramtranszformáció szögét a mérés időpontjához, a feszültségtranszformáció szögét pedig a parancs várható alkalmazási időpontjához kell igazítani.

Az extrapoláció a szögkésés hatását mérsékli, nem szünteti meg a teljes visszacsatolási késleltetést. Gyorsulás, sebességbecslési hiba és változó mintavételi idő mellett maradék szöghiba keletkezhet. Az áramszabályozó sávszélességét ezért a számítási és frissítési késleltetéssel együtt kell megválasztani [[43]](https://doi.org/10.1109/TIA.2003.810660).

#### Holtidő és inverterkompenzáció

Az inverter holtidője a félhíd két tranzisztorának egyidejű vezetését akadályozza meg, de áramirány-függő átlagfeszültség-hibát okoz. Ha a pozitív fázisáram az inverterből a motor felé folyik, egy egyszerű modellben a tényleges mínusz ideális pólusfeszültség-hiba közel $-U_{\mathrm{DC}}(t_{d,\mathrm{eff}}/T_{\mathrm{PWM}})\operatorname{sgn}(i_x)$. Az ezt kompenzáló, hozzáadandó forgó rendszerbeli feszültség:

$$
\Delta\mathbf u_{dq,\mathrm{dt}}=
\mathbf P^T(\theta_e)\frac23U_{\mathrm{DC}}
\frac{t_{d,\mathrm{eff}}}{T_{\mathrm{PWM}}}
\begin{bmatrix}
\operatorname{sgn}(i_a)-\tfrac12\operatorname{sgn}(i_b)-\tfrac12\operatorname{sgn}(i_c)\\
\tfrac{\sqrt3}{2}\operatorname{sgn}(i_b)-\tfrac{\sqrt3}{2}\operatorname{sgn}(i_c)
\end{bmatrix}.
\tag{2.110}
$$

A $t_{d,\mathrm{eff}}$ itt a választott átlagfeszültség-modell effektív időparamétere. Értéke a tényleges holtidőn túl a kapcsolási késedelmeket és a feszültségeséseket is közelítheti. Más áramirány- vagy hibajel-konvenció esetén a kompenzáció előjele megváltozik. A (2.110) elméleti, előjel-alapú közelítés, amely nullaátmenet közelében érzékeny a mérési zajra és a vezetési mód változására [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469).

A vizsgált hajtás a kitöltési tényezőkben alkalmaz amplitúdó- és szögfüggő kompenzációt. Kis áramnál és kis feszültségnél külön engedélyfeltételek korlátozzák a korrekciót, és a tizenkét szögszakasz között simított átmenet érvényesül.

A kompenzáció dimenziómentes kitöltéskorrekciós beállítása $0{,}02425$. Ez szabályozói paraméter, nem a fizikai holtidő független mérési eredménye, ezért nem azonosítható közvetlenül a (2.110) effektív időparaméterével. Az inverter-nemidealitásokhoz kapcsolódó harmonikus áramtorzulás mérséklése az áramszabályozás külön feladata [[45]](https://doi.org/10.1109/TPEL.2022.3155243).

---

### 2.2.5. Felügyeleti nyomatékigény és aktív terhelés

A járműszintű felügyelet és a próbapadi sebességszabályozó eltérő célt szolgál. A felügyelet a vezető rásegítési igényét és a kormányérzetet alakítja, az aktív terhelés pedig ellenőrizhető vizsgálati munkapontot hoz létre.

A 2-13. ábra e két funkcionális láncot különíti el: a járműoldali nyomatékképzés mellett a próbapadi aktív terhelés sebességszabályozását szemlélteti.

![2-13. ábra: Felügyeleti nyomatékképzés és aktív terhelés funkcionális sémája](../outputs/figures/chapter2/fig_5_13_supervisory_and_active_load_control.png)

*2-13. ábra: A járműszintű rásegítési nyomatékképzés és az aktív terhelés elvi felépítése. A terhelési ágban a pozitív $T_{\mathrm{load}}$ a pozitív forgásirány ellen hat, ezért $J_{\mathrm{eq}}\dot\omega_m=T_e-T_{\mathrm{load}}-B_{\mathrm{eq}}\omega_m$. Pozitív PI-erősítésekhez így $e_\omega=\omega_m-\omega_{\mathrm{ref}}$ hibajel tartozik: a túl nagy sebesség növeli a fékezőnyomatékot. A (2.112) pozitív forgásirányba gyorsító nyomatékkonvenciójához $T_{\mathrm{load}}=-T_{\mathrm{act}}$ tartozik. A sebességjelek mechanikai szögsebességek. Az $n$ percenkénti fordulatszámból $\omega_m=2\pi n/60$ adódik.*

#### Felügyeleti nyomatékképzés

A rásegítési nyomatékigény általános funkcionális felbontása:

$$
T_{\mathrm{req}}=
T_{\mathrm{assist}}(T_{\mathrm{bar}},v_{\mathrm{veh}})
+T_{\mathrm{return}}(\theta_{\mathrm{sw}},v_{\mathrm{veh}})
-D_{\mathrm{active}}(v_{\mathrm{veh}})\dot\theta_{\mathrm{sw}}
+T_{\mathrm{friction}}(\theta_{\mathrm{sw}},\dot\theta_{\mathrm{sw}},T).
\tag{2.111}
$$

A tagok rendre a rásegítést, a visszatérítést, a csillapítást és a súrlódáskompenzációt írják le. A csillapítási tényező nemnegatív, a visszatérítő és súrlódáskompenzáló tagok előjele a kívánt hatás szerint választandó. A súrlódáskompenzáció nem kezelhető pusztán a járműsebesség függvényében adott, állandó előjelű nyomatékként.

Ez szakirodalmi funkcionális felbontás [[47]](https://doi.org/10.1016/S0389-4304(01)00126-6), nem a vizsgált hajtás teljes járműszintű vezérlésének egyenlete.

#### Aktív terhelési sebességhurok

Az aktív terhelési sebességhurok nyomatékelőjelét a mechanikai egyenlettel együtt kell rögzíteni. Legyen $T_{\mathrm{act}}$ pozitív, ha a közös tengelyt a pozitív szögirányba gyorsítja, így $J_{\mathrm{eq}}\dot\omega_m=T_e+T_{\mathrm{act}}-B_{\mathrm{eq}}\omega_m$. Egy tehetetlenségi és súrlódási előrecsatolást is tartalmazó elméleti parancs:

$$
\begin{aligned}
T_{\mathrm{act}}^*&=
J_{\mathrm{eq}}\frac{d\omega_{\mathrm{ref}}}{dt}
+B_{\mathrm{eq}}\omega_{\mathrm{ref}}-\hat T_e
+K_{p,\mathrm{spd}}(\omega_{\mathrm{ref}}-\omega_m)
+K_{i,\mathrm{spd}}\int(\omega_{\mathrm{ref}}-\omega_m)\,dt .
\end{aligned}
\tag{2.112}
$$

A $\hat T_e$ előrecsatolás opcionális. Nélküle a PI integráló tagja állítja elő a vizsgált motor nyomatékával szembeni stacionárius ellennyomatékot.

Ha a terhelőnyomatékot előjeles $T_{\mathrm{load}}$ mennyiségként definiálják, amely pozitív érték esetén a pozitív szögirány ellen hat, akkor $T_{\mathrm{load}}=-T_{\mathrm{act}}$, és a parancs előjelei ennek megfelelően átalakulnak. A 2-13. ábra ezt a konvenciót követi: $J_{\mathrm{eq}}\dot\omega_m=T_e-T_{\mathrm{load}}-B_{\mathrm{eq}}\omega_m$, ezért pozitív PI-erősítésekhez $\omega_m-\omega_{\mathrm{ref}}$ hibajel tartozik. A (2.112) és az ábra ugyanazt a visszacsatolási irányt írja le két eltérő nyomatékelőjellel.

A pontos sebességkövetéshez a szabályozó telítését és integrátor-telítésgátlását, valamint a terhelőgép véges nyomaték- és teljesítményhatárait is figyelembe kell venni, mert a (2.112) önmagában nem biztosítja a követést.

A követés értékeléséhez a mechanikai rotorfordulatszám és a két motorcsatorna eredő elektromágneses nyomatéka szükséges. A követési hiba mellett a beállt állapot ingadozása, a csatornák üzemi állapota és a terhelőgép telítése is vizsgálandó. A terhelőgép nyomaték- és teljesítményhatára a létrehozható vizsgálati munkapontok tartományát is korlátozza.

---

### 2.2.6. Üzemi korlátok, hibakezelés és felügyelt nyomatékleépítés

A referencia-generálás és az áramhurok közös korlátait az elektromos, termikus és mechanikai határok jelölik ki. A referencia korlátozása, az integrátor-telítésgátlás, a hardveres védelem és a hibás állapot kezelése külön funkciók. Hierarchiájukat a biztonsági követelményekkel összhangban kell kialakítani.

A 2-14. ábra a termikus leértékelés és a felügyelt referencialeépítés elvét szemlélteti normalizált koordinátákkal.

![2-14. ábra: Termikus leértékelés és felügyelt nyomatékleépítés szemléltetése](../outputs/figures/chapter2/fig_5_14_thermal_derating_and_rampdown.png)

*2-14. ábra: Termikus leértékelés és felügyelt referencialeépítés normalizált elméleti szemléltetése. A hőmérsékleti koordináta $\xi=(T-T_1)/(T_2-T_1)$, ahol $T_2>T_1$. A bemutatott profil $I_{\max}/I_{\mathrm{nom}}=\max(0,\min(1,1-\xi))$. Az időkoordináta $t/\tau_{\mathrm{ramp}}$, ahol $\tau_{\mathrm{ramp}}>0$ a választott lefutási idő. A referencia a kezdeti $I_0$ értékkel normált. A hőmérsékleti határok és a lefutási idő szemléltető paraméterek, nem a hajtás védelmi kalibrációi. A felügyelt leépítéstől elkülönül az azonnali hardveres letiltás útvonala. A lineáris áramreferencia-leépítés nem jelent lineáris nyomatékleépítést.*

Az **áramkorlátozás** a megengedett áramvektort határolja, a túláramvédelem pedig a normál szabályozási tartományon kívüli állapotokat kezeli. A szabályozási korlátozó és a hardveres letiltás eltérő beavatkozási szint. Időzítésüket a kezelendő hibához kell rendelni.

A **feszültségfelügyelet** szűkíti a megengedett munkaponttartományt feszültségletöréskor vagy generátoros energia-visszatápláláskor. A generátoros üzemhez az egyenfeszültségű hálózatnak fogadnia kell a visszatáplált energiát. A feszültségnövekedés ezért a generátoros nyomaték korlátozását is szükségessé teheti.

A **termikus leértékelés** elvi leírása $I_{\max,\mathrm{derated}}=k_{\mathrm{therm}}I_{\max}$, $0\le k_{\mathrm{therm}}\le1$. Több hőállapot esetén a legszigorúbb megengedett áram adja az eredő korlátot. A teljesítményfélvezetők, a tekercselés és a permanens mágnesek eltérő hőmérsékleti időállandóval és megengedett határral rendelkeznek, ezért a karakterisztikák és a mérési vagy becslési módszerek külön kalibrálandók [[48]](https://doi.org/10.1109/OJPEL.2020.3014443). Az áramnorma-korlát mellett a negatív $d$ áram megengedett értékét a demagnetizációs határ is korlátozza.

Leállítási kérésnél alkalmazható **felügyelt nyomatékleépítés (ramp-down)**, amely a referenciák nullára vezetését és a befejezés visszaigazolását kapcsolja össze. Egy komponensenkénti meredekségkorlátozó elvi alakja:

$$
i_{x,\mathrm{ref}}(k+1)=i_{x,\mathrm{ref}}(k)
+\operatorname{sat}_{[-r_xT_{\mathrm{slow}},\,r_xT_{\mathrm{slow}}]}
\big[-i_{x,\mathrm{ref}}(k)\big],\qquad x\in\{d,q\}.
\tag{2.113}
$$

Az $r_x$ áramváltozási sebesség mértékegysége $\text{A/s}$. A komponens leépítési ideje az induló értéktől és a választott meredekségtől függ. A lineáris áramleépítés nem jelent lineáris nyomatékleépítést a nemlineáris fluxusmodellben, és önmagában nem igazolja a kormányérzet lökésmentességét.

A leépítés befejezését a referencia nullára csökkentése mellett a tényleges áram- és nyomatékállapot alapján kell megítélni. A visszaigazolás és az újraengedélyezés a felügyeleti hibakezelés része.

A felügyelt leépítés nem írhatja felül azt a súlyos hardverhibát, amely azonnali letiltást igényel. A megengedett beavatkozásokat a veszélyelemzés, a teljes hibakezelési lánc és a diagnosztikai lefedettség határozza meg. A mezőorientált szabályozás ebben a hierarchiában a megengedett áram- és feszültségtartományon belül biztosítja a nyomatékképzés villamos feltételeit.

---

### Hivatkozott szakirodalom a 2.2. alfejezethez

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** *“Innovation drivers for electric power-assisted steering,”* IEEE Control Systems Magazine, vol. 23, no. 6, pp. 30–39, Dec. 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[3]](https://www.iso.org/standard/68383.html)** International Organization for Standardization, *“Road vehicles — Functional safety — Part 1: Vocabulary,”* ISO 26262-1:2018, Geneva, Switzerland, 2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul, *Control of Electric Machine Drive Systems*, IEEE Press / Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa, and K. Taniguchi, *“Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity,”* IEEE Transactions on Industry Applications, vol. 26, no. 5, pp. 866–871, 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong and N. Ertugrul, *“Field-weakening performance of interior permanent-magnet motors,”* IEEE Transactions on Industry Applications, vol. 38, no. 5, pp. 1251–1258, Sep./Oct. 2002, doi: [10.1109/TIA.2002.803013](https://doi.org/10.1109/TIA.2002.803013).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi and S.-K. Sul, *“Inverter output voltage synthesis using novel dead time compensation,”* IEEE Transactions on Power Electronics, vol. 11, no. 2, pp. 221–227, Mar. 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[35]](https://doi.org/10.1109/IECON.2016.7793556)** E. Trancho, E. Ibarra, A. Arias, C. Salazar, I. Lopez, A. Diaz de Guerenu, and A. Peña, *“IPMSM Torque Control Strategies Based on LUTs and VCT Feedback for Robust Control under Machine Parameter Variations,”* in IECON 2016, Florence, Italy, pp. 2833–2838, 2016, doi: [10.1109/IECON.2016.7793556](https://doi.org/10.1109/IECON.2016.7793556).
* **[[36]](https://doi.org/10.1109/IPEC.2010.5543323)** J. H. Liaw, Y. H. Liao, C. W. Tung, S. M. Sue, and Y. S. Huang, *“A Robust Field-Weakening Control Strategy for IPMSM Drives,”* in IPEC 2010 – ECCE Asia, Sapporo, Japan, pp. 605–611, 2010, doi: [10.1109/IPEC.2010.5543323](https://doi.org/10.1109/IPEC.2010.5543323).
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors and H.-P. Nee, *“Model-based current control of AC machines using the internal model control method,”* IEEE Transactions on Industry Applications, vol. 34, no. 1, pp. 133–141, 1998, doi: [10.1109/28.658735](https://doi.org/10.1109/28.658735).
* **[[38]](https://doi.org/10.1109/CPE.2009.5156047)** J. Espina, A. Arias, J. Balcells, and C. Ortega, *“Speed Anti-Windup PI Strategies Review for Field Oriented Control of Permanent Magnet Synchronous Machines,”* in CPE 2009, Badajoz, Spain, pp. 279–285, 2009, doi: [10.1109/CPE.2009.5156047](https://doi.org/10.1109/CPE.2009.5156047).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler, and M. Trlep, *“Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor,”* IEEE Transactions on Industry Applications, vol. 39, no. 5, pp. 1264–1271, Sep./Oct. 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[40]](https://doi.org/10.1109/ACCESS.2025.3571610)** T. D. C. Busarello, A. Bubshait, O. V. S. R. Varaprasad, A. Alsaleem, and M. G. Simões, *“A Comprehensive Methodology of Field-Oriented Control Design With Parameter Variation Analysis for Interior Permanent Magnet Synchronous Machine Drives,”* IEEE Access, vol. 13, pp. 89524–89541, 2025, doi: [10.1109/ACCESS.2025.3571610](https://doi.org/10.1109/ACCESS.2025.3571610).
* **[[41]](https://doi.org/10.1109/5.301684)** J. Holtz, *“Pulsewidth modulation for electronic power conversion,”* Proceedings of the IEEE, vol. 82, no. 8, pp. 1194–1214, 1994, doi: [10.1109/5.301684](https://doi.org/10.1109/5.301684).
* **[[42]](https://doi.org/10.1109/63.261026)** J. Holtz, W. Lotzkat, and A. M. Khambadkone, *“On continuous control of PWM inverters in the overmodulation range including the six-step mode,”* IEEE Transactions on Power Electronics, vol. 8, no. 4, pp. 546–553, Oct. 1993, doi: [10.1109/63.261026](https://doi.org/10.1109/63.261026).
* **[[43]](https://doi.org/10.1109/TIA.2003.810660)** B.-H. Bae and S.-K. Sul, *“A compensation method for time delay of full-digital synchronous frame current regulator of PWM AC drives,”* IEEE Transactions on Industry Applications, vol. 39, no. 3, pp. 802–810, May/Jun. 2003, doi: [10.1109/TIA.2003.810660](https://doi.org/10.1109/TIA.2003.810660).
* **[[44]](https://doi.org/10.1109/28.845057)** F. Briz, M. W. Degner, and R. D. Lorenz, *“Analysis and design of current regulators using complex vectors,”* IEEE Transactions on Industry Applications, vol. 36, no. 3, pp. 817–825, 2000, doi: [10.1109/28.845057](https://doi.org/10.1109/28.845057).
* **[[45]](https://doi.org/10.1109/TPEL.2022.3155243)** Z. Chen, T. Shi, Z. Lin, Z. Wang, and X. Gu, *“Analysis and Control of Current Harmonic in IPMSM Field-Oriented Control System,”* IEEE Transactions on Power Electronics, vol. 37, no. 8, pp. 9571–9585, Aug. 2022, doi: [10.1109/TPEL.2022.3155243](https://doi.org/10.1109/TPEL.2022.3155243).
* **[[46]](https://doi.org/10.1109/TPEL.2019.2900599)** G. Feng, C. Lai, W. Li, J. Tjong, and N. C. Kar, *“Open-Phase Fault Modeling and Optimized Fault-Tolerant Control of Dual Three-Phase Permanent Magnet Synchronous Machines,”* IEEE Transactions on Power Electronics, vol. 34, no. 11, pp. 11116–11127, Nov. 2019, doi: [10.1109/TPEL.2019.2900599](https://doi.org/10.1109/TPEL.2019.2900599).
* **[[47]](https://doi.org/10.1016/S0389-4304(01)00126-6)** R. Chabaan, *“Control of electrical power assist systems: H∞ design, torque estimation and structural stability,”* JSAE Review, vol. 22, no. 4, pp. 435–444, Oct. 2001, doi: [10.1016/S0389-4304(01)00126-6](https://doi.org/10.1016/S0389-4304(01)00126-6).
* **[[48]](https://doi.org/10.1109/OJPEL.2020.3014443)** J. Wölfle, M. Nitzsche, J. Ruthardt, and J. Roth-Stielow, *“Junction Temperature Control System to Increase the Lifetime of IGBT-Power-Modules in Synchronous Motor Drives Without Affecting Torque and Speed,”* IEEE Open Journal of Power Electronics, vol. 1, pp. 273–283, 2020, doi: [10.1109/OJPEL.2020.3014443](https://doi.org/10.1109/OJPEL.2020.3014443).
* **[[49]](https://doi.org/10.26190/unsworks/31194)** M. Gao, *“Control of a High-speed (<50,000 rpm) Interior Permanent Magnet Synchronous Motor,”* Ph.D. dissertation, UNSW Sydney, 2025, doi: [10.26190/unsworks/31194](https://doi.org/10.26190/unsworks/31194).
* **[[52]](https://doi.org/10.1109/TPEL.2012.2195203)** S.-M. Kim, Y.-D. Yoon, S.-K. Sul, and K. Ide, *“Maximum Torque per Ampere (MTPA) Control of an IPM Machine Based on Signal Injection Considering Inductance Saturation,”* IEEE Transactions on Power Electronics, vol. 28, no. 1, pp. 488–497, Jan. 2013, doi: [10.1109/TPEL.2012.2195203](https://doi.org/10.1109/TPEL.2012.2195203).
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando, and P. Guglielmi, *“Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range,”* in ISIE 2010, Bari, Italy, pp. 1271–1277, 2010, doi: [10.1109/ISIE.2010.5637031](https://doi.org/10.1109/ISIE.2010.5637031).
* **[[54]](https://doi.org/10.1109/TTE.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo, and E. A. Grunditz, *“Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications,”* IEEE Transactions on Transportation Electrification, vol. 2, no. 2, pp. 150–159, Jun. 2016, doi: [10.1109/TTE.2016.2528505](https://doi.org/10.1109/TTE.2016.2528505).
* **[[55]](https://doi.org/10.1109/TEC.2006.875469)** N. Urasaki, T. Senjyu, K. Uezato, and T. Funabashi, *“Adaptive Dead-Time Compensation Strategy for Permanent Magnet Synchronous Motor Drive,”* IEEE Transactions on Energy Conversion, vol. 22, no. 2, pp. 271–280, Jun. 2007, doi: [10.1109/TEC.2006.875469](https://doi.org/10.1109/TEC.2006.875469).
