# 5. IPMSM motor modellezése és mezőorientált szabályozása (FOC)

A korszerű járműipari elektromechanikus beavatkozók, köztük a villamos szervokormányok (Electric Power Steering, EPS) szabályozástechnikájában fontos szerepet kap a belső állandómágneses szinkronmotorok (Interior Permanent Magnet Synchronous Motor, IPMSM) matematikai leírása és mezőorientált szabályozása (Field-Oriented Control, FOC). A kormányművi alkalmazásban a korlátozott beépítési térfogat, a nagy áramterhelés és a gyors nyomatékváltoztatás igénye mellett a nyomatékhullámosságot és az akusztikus zajt is mérsékelni kell.

Az 5. fejezet az IPMSM-hajtás szabályozási célú elektromechanikai modelljét és szabályozási struktúráját tárgyalja. Az 5.1. alfejezet a fizikai felépítésből kiindulva vezeti le a háromfázisú és a transzformált koordinátarendszerbeli állapotegyenleteket, valamint az elektromágneses nyomatékot. A telítődést, a kereszttelítődést és a szögfüggést a teljes fluxustérkép-alapú modell kezeli. Ehhez veszteségi és invertermodellek, majd a kis sebességű helyzetbecsléshez szükséges nagyfrekvenciás (HF) kisjelű modell kapcsolódik.

Az 5.2. alfejezet a levezetett modellből képezi az áramreferenciákat és az inverter feszültségparancsát. A tárgyalás a maximális nyomaték/áram munkaponttól (Maximum Torque Per Ampere, MTPA) és a mezőgyengítéstől az áramszabályozáson át a modulációig vezet. A járműszintű nyomatékigény és a próbapadi aktív terhelés e szabályozási lánc külső kapcsolatait adja.

---

## 5.1. IPMSM motorok modellezése

Az IPMSM matematikai leírása a forgórész mágneses anizotrópiájára és a reluktancia elvére épül. A természetes háromfázisú $abc$ modellből a Clarke- és Park-transzformáció vezet a szinkron forgó $dq$ feszültségegyenletekhez. A villamos és a mechanikai állapotokat az elektromágneses nyomaték kapcsolja össze.

A levezetés kiindulópontja az általános fluxusmodell, amelynek a konstans paraméteres, lineáris $dq$ modell külön határesete. A differenciális induktivitás tenzor a telített gép áramdinamikáját, valamint a nagyfrekvenciás kisjelű válaszát írja le. A vasveszteség, az inverter holtidő és a parazita jelenségek tárgyalása a modell alkalmazási határait egészíti ki.

### Modellfeltevések és jelölésrendszer

A lineáris alapmodell és a kiterjesztett modell feltevéseit külön kell kezelni:

1. **A fundamentális, lineáris határeset feltevései (az 5.1.3. és 5.1.4. szakasz egyszerűsített modelljei):**
   - Az állórész tekercselése szimmetrikus, háromfázisú, csillagkapcsolású, szigetelt csillagponttal, így a zérussorrendű áram értéke zérus: $i_a + i_b + i_c = 0 \implies i_0 = 0$.
   - A légrésbeli mágneses indukció eloszlása a kerület mentén szinuszos fundamentális hullámmal közelíthető. A térbeli felharmonikusok és horonyhatások az alapmodellben elhanyagolhatók:

     $$
     \boldsymbol\lambda_{PM,abc}(\theta_e) = \Psi_{PM} \begin{bmatrix} \cos(\theta_e) \\ \cos\left(\theta_e - \frac{2\pi}{3}\right) \\ \cos\left(\theta_e + \frac{2\pi}{3}\right) \end{bmatrix} + \sum_{n \in \{5, 7, 11, \dots\}} \boldsymbol\lambda_{PM,n}(\theta_e) \approx \boldsymbol\lambda_{PM,abc}^{(1)}(\theta_e)
     \tag{5.1}
     $$

     A szinuszos permanensmágnes-mező a rotorhoz kötött rendszerben állandó fluxuskomponenst eredményez. Ha az induktív rész is csak az áramoktól függ, akkor $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} = \mathbf 0$. Az áramváltozás ekkor is okozhat időbeli fluxusváltozást. A fázismező lehetséges nem zérussorrendű harmonikus rendjei például $n=5,7,11,13,\ldots$. Ezeket meg kell különböztetni a $dq$ térkép harmonikus rendjeitől.
   - A mágneses kör telítetlen és hiszterézismentes, azaz a fázisinduktivitások függetlenek a pillanatnyi áramok amplitúdójától:

     $$
     \frac{\partial \mathbf L_{abc}}{\partial \mathbf i_{abc}} = \mathbf 0 \implies \mathbf L_{abc}(\mathbf i_{abc}, \theta_e) \equiv \mathbf L_{abc}(\theta_e)
     \tag{5.2}
     $$

   - A tengelyek közötti kölcsönös telítődés (kereszttelítődés) az alapmodellben elhanyagolható: $L_{dq} = L_{qd} = 0$. Ezen feltevések mellett a rotorhoz rögzített fluxuskapcsolódások az általános $\boldsymbol\lambda_{dq}(\mathbf i_{dq}, \theta_e)$ állapotfüggvényből az ismert lineáris szuperpozícióra egyszerűsödnek:

     $$
     \lambda_d = L_d i_d + \Psi_{PM}, \qquad \lambda_q = L_q i_q
     \tag{5.3}
     $$

   - A vasmag örvényáram- és hiszterézis-veszteségei, valamint a félvezetők feszültségesései és kapcsolási holtideje első közelítésben elhanyagolhatók.

2. **A teljes fluxusmodell és a nagyfrekvenciás kisjelű modell feltevései (5.1.3., 5.1.5. és 5.1.6. szakasz):**
   - Figyelembe vesszük a vasmag nemlineáris mágnesezési karakterisztikáját és a tengelyek közötti kölcsönös telítődést, amelyet a munkapontfüggő differenciális induktivitás tenzor $\mathbf L_{dq}(\mathbf i_{dq}, \theta_e)$ ír le.
   - A nagyfrekvenciás kisjelű viselkedés vizsgálatakor kis amplitúdójú hordozófeszültséget szuperponálunk az alapösszetevőkre. A tisztán induktív közelítéshez az ohmos tag és a munkapontváltozás elhanyagolhatóságát a teljes differenciális tenzor és a gerjesztési frekvencia alapján kell ellenőrizni. A feltételeket az 5.1.6. szakasz adja meg.
   - A valós inverter feszültségképzési hibáját a kapcsolási holtidő átlagolt ellenfeszültség-modelljével vesszük figyelembe.

A dolgozatban alkalmazott egységes matematikai jelölésrendszert az 5-1. táblázat foglalja össze. A tenzoriális és vektoriális mennyiségeket félkövér álló betűtípussal ($\mathbf u, \mathbf i, \mathbf L$), míg a skaláris paramétereket és változókat dőlt betűvel ($R_s, \theta_e, \omega_e$) jelöljük.

*5-1. táblázat: A fejezetben alkalmazott jelölésrendszer és fizikai mennyiségek.*

| Jelölés | Megnevezés | Mértékegység |
| :--- | :--- | :---: |
| $\mathbf u_{abc}, \mathbf i_{abc}$ | Háromfázisú feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\mathbf u_{\alpha\beta}, \mathbf i_{\alpha\beta}$ | Állórészhez rögzített ortogonális feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\mathbf u_{dq}, \mathbf i_{dq}$ | Rotorhoz rögzített forgó koordinátarendszerbeli feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\boldsymbol\lambda_{\alpha\beta}, \boldsymbol\lambda_{dq}$ | Az állórész fluxuskapcsolódás-vektora állórészhez, illetve rotorhoz rögzített koordinátákban | $\text{Wb}$ (vagy $\text{V}\cdot\text{s}$) |
| $\Psi_{PM}$ | A lineáris alapmodell fundamentális permanensmágnes-fluxuskapcsolódása | $\text{Wb}$ |
| $\theta_m, \theta_e$ | Mechanikai, illetve villamos rotorpozíció ($\theta_e = p\theta_m$) | $\text{rad}$ |
| $\omega_m, \omega_e$ | Mechanikai, illetve villamos szögsebesség ($\omega_e = p\omega_m$) | $\text{rad/s}$ |
| $p$ | Póluspárok száma ($p = 4$) | $-$ |
| $R_s$ | Állórész-ellenállás | $\Omega$ |
| $L_d, L_q$ | Az idealizált lineáris alapmodell állandó tengelyinduktivitásai | $\text{H}$ |
| $L_{d,app}, L_{q,app}$ | Megadott árammetszeten értelmezett látszólagos (szekáns) induktivitások | $\text{H}$ |
| $\mathbf L_{dq}, \mathbf L_{\alpha\beta}$ | Differenciális induktivitás tenzor $dq$, illetve $\alpha\beta$ koordinátákban | $\text{H}$ |
| $L_{dd}, L_{qq}$ | Főtengelyirányú differenciális öninduktivitások | $\text{H}$ |
| $L_{dq}, L_{qd}$ | Tengelyek közötti differenciális kölcsönös induktivitások (kereszttelítődés) | $\text{H}$ |
| $T_e, T_L$ | Elektromágneses belső nyomaték, illetve külső terhelőnyomaték | $\text{N}\cdot\text{m}$ |
| $J, B$ | Redukált forgórész-tehetetlenségi nyomaték, illetve viszkózus csillapítás | $\text{kg}\cdot\text{m}^2, \text{N}\cdot\text{m}\cdot\text{s/rad}$ |
| $\mathbf P(\theta_e), \mathbf J$ | Rotorból az állórészi rendszerbe forgató mátrix, illetve $+90^\circ$-os forgató operátor | $-$ |
| $W_{mag}, W'_{dq}$ | Mágneses energia, illetve a háromfázisú rendszer mágneses koenergiája | $\text{J}$ |

A fluxusvektorokat $\boldsymbol\lambda$, a többi vektort és mátrixot $\mathbf x$, illetve $\mathbf L$ alakban jelöljük, míg a skaláris $\lambda_d,\lambda_q$ komponenseket dőlt betűvel írjuk. A $\mathbf J$ forgató operátort megkülönböztetjük a skaláris $J$ tehetetlenségi nyomatéktól. Az áramok amplitúdóinvariáns transzformációval képzett komponensek, tehát szinuszos, szimmetrikus üzemben $\sqrt{i_d^2+i_q^2}$ a fázisáram csúcsértékét jelenti. A további háromfázisú egyenletek egy tekercsrendszerre vonatkoznak.

---

### 5.1.1. Fizikai felépítés, szaliencia és reluktancia-elv

A szinkrongépek elektromechanikai viselkedését, mezőorientált szabályozhatóságát és reluktancia-tulajdonságait alapvetően a forgórész geometriai és mágneses kialakítása határozza meg [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541). A permanens mágnesek elrendezése alapján az állandómágneses szinkronmotorok két alapvető csoportba sorolhatók:
1. **Felületi mágneses szinkronmotorok (Surface Permanent Magnet Synchronous Motor, SPMSM):** A permanens mágneseket a forgórész külső palástjára rögzítik, szükség esetén nemmágneses bandázzsal megtámasztva. Az NdFeB mágnesek reverzibilis (*recoil*) permeabilitása, vagyis a munkapont körüli visszamágnesezési szakasz meredeksége közel van a vákuum permeabilitásához, ezért a mágnesréteg növeli a mágneses kör effektív légrését. Az egyszerű fundamentális modellben a geometriai anizotrópia kicsi, így $L_d\approx L_q$. Ez nem jelenti a valós gép tökéletes izotrópiáját: a hornyolás és a telítődés SPMSM esetén is létrehozhat kisjelű anizotrópiát.
2. **Belső állandómágneses szinkronmotorok (Interior Permanent Magnet Synchronous Motor, IPMSM):** A mágnesek a forgórész ferromágneses lemezcsomagjának belsejében, előre kialakított hornyokban helyezkednek el. Ez a topológia mechanikai és elektromágneses szempontból is gyökeresen megváltoztatja a gép karakterisztikáját [[17]](https://doi.org/10.1109/TIA.1986.4504786).

A két kialakítás elvi struktúráját és jellemző mágneses fluxusutait az 5-1. ábra szemlélteti.

![5-1. ábra: Háromfázisú IPMSM rendszer fizikai felépítése és mágneses elrendezése](<abrak/figures/chapter2/fig_2_1_ipmsm_structure.png>)

*5-1. ábra: A felületi és a belső állandómágneses szinkronmotor: (a) SPMSM, (b) tangenciálisan beágyazott síkmágneses IPMSM. A szürke az állórészvasat, a világoskék a forgórészt, a bézs a hornyokat, a kék és narancssárga a váltakozó mágnespolaritásokat jelöli. A szaggatott nyilak a pozitív $d$- és $q$-irányt jelölik: a $d$-tengely a mágnespólus középvonalában, a $q$-tengely az interpoláris irányban helyezkedik el. Az SPMSM fundamentális modelljében $L_d\approx L_q$, míg az IPMSM-rész az $L_q>L_d$ szaliencia szemléltető kisjelű esetét ábrázolja. A szaliencia elméleti háttere [[17]](https://doi.org/10.1109/TIA.1986.4504786).*

Mechanikai szempontból a beágyazás lehetővé teszi a mágnesek vasmaggal történő megtámasztását. A megengedett fordulatszámot a vashidak feszültségállapota, az anyagjellemzők, a rögzítés és a hőmérséklet együtt határozzák meg.

Elektromágneses szempontból a belső elrendezés közvetlen következménye a **mágneses anizotrópia**, azaz a **szaliencia (saliency)** megjelenése. A szinkrongépek leírásában alkalmazott $dq$ koordinátarendszer konvenciója szerint:
- A **hosszirányú tengely ($d$-tengely)** pozitív irányát a fundamentális permanensmágnes-fluxushoz igazítjuk. A szokásos belső mágneses topológiában a hosszirányú áramgerjesztés fluxusútját a kis permeabilitású mágnesréteg és a fluxusgátak növekvő reluktanciája befolyásolja.
- A **keresztirányú tengely ($q$-tengely)** a pozitív $d$-tengelyhez képest pozitív irányban $90^\circ$ villamos szöggel elforgatott irány. A szokásos IPM-elrendezésben a keresztirányú fluxus nagyobb permeabilitású vasutakon záródhat, így telítetlen állapotban jellemzően $\mathcal R_q<\mathcal R_d$.

Az egyszerű mágneses körben $L=N^2/\mathcal R$, ahol $N$ a menetszám. A szokásos, telítetlen IPMSM-alapmodellben ezért:
$$
L_q > L_d
\tag{5.4}
$$

A mágneses aszimmetria számszerű jellemzésére a **szalienciaarányt** vezetjük be:
$$
\xi = \frac{L_q}{L_d} > 1
\tag{5.5}
$$

A szalienciaarány a konstrukció és a mágneses munkapont függvénye. Az $L_q>L_d$ viszony érvényességét az adott IPMSM-topológián és telített munkaponton külön kell ellenőrizni. A mágneselrendezés lehet tangenciális, egyrétegű vagy többrétegű V-alakú, illetve küllős. A fluxusgátak geometriájával befolyásolható az induktivitások aránya és a telítődés. A mezőgyengítési tulajdonságokat a szalienciaarány mellett az áram-, fluxus- és feszültségkorlátok együtt határozzák meg [[18]](https://doi.org/10.1109/28.60058). A nagyfrekvenciás állapotbecslésben már a teljes differenciális tenzor sajátértékei és sajátvektorai jellemzik az anizotrópiát.

A szaliencia létezésének két fundamentális műszaki következménye van a hajtás működésére:
1. **Reluktancia-nyomaték képződése:** A permanensmágnes-gerjesztéshez kapcsolódó nyomaték mellett a geometriai anizotrópia is hozzájárulhat a nyomatékképzéshez. A lineáris $L_q>L_d$ modellben negatív $i_d$ mellett a reluktancia-nyomaték az $i_q$ előjelével azonos előjelű, tehát mindkét nyomatékirányban növelheti a nyomaték abszolút értékét. Ez indokolja az MTPA munkapont keresését.
2. **Szenzor nélküli állapotbecsülhetőség kis sebességeken:** A rotorhelyzettől függő nagyfrekvenciás impedancia megfelelő gerjesztés és mérési érzékenység mellett álló helyzetben is hordozhat szöginformációt [[20]](https://doi.org/10.1109/28.703973). A geometriai szaliencia önmagában rendszerint csak egy tengelyirányt azonosít $\pi$ villamos szög szerinti kétértelműséggel. Az északi–déli polaritás meghatározásához további aszimmetria és külön kiértékelés szükséges.

#### Az EPS-motor geometriai és szabályozási jellemzői

A motor végeselemes geometriai modelljét az 5-1b. ábra szemlélteti. Az állórész 12 hornya két háromfázisú tekercsrendszert fogad be. A forgórész nyolc beágyazott állandómágnese négy póluspárt alkot. A két tekercsrendszer külön inverterről táplálható, miközben közös forgórészre fejt ki elektromágneses nyomatékot.

![5-1b. ábra: Az EPS-motor végeselemes geometriai modelljének keresztmetszete](<abrak/figures/chapter2/fig_2_1b_eps_motor_cross_section.png>)

*5-1b. ábra: Az EPS-motor végeselemes geometriai modelljének keresztmetszete milliméteres tengelyekkel: 12 állórészhorony, nyolc mágnes és hat fázis. Az ABC és UVW jelölések a két háromfázisú tekercsrendszerhez tartozó 24 tekercsoldalt azonosítják. A ± előjel az adott fázis pozitív áramához tartozó tekercsoldali irányt, a fehér nyilak a mágnesek mágnesezési irányát jelölik.*

A tekercselés térbeli felosztásának jellemzésére az egy pólusra és fázisra jutó horonyszám használható. Jelölje $Q_s$ az állórész összes hornyának számát, $p$ a póluspárszámot, $m$ pedig a teljes gép fázisainak számát:
$$
q_s=\frac{Q_s}{2pm}.
\tag{5.6}
$$
A két háromfázisú rendszer összesen $m=6$ fázist tartalmaz, így $Q_s=12$ és $p=4$ mellett $q_s=1/4$. A tört érték tört horonyszámú tekercselést jellemez. Ez a mennyiség a horony–pólus–fázis kombinációk összehasonlítását szolgálja. A tekercselés térharmonikusainak meghatározásához ezenfelül a tekercsoldalak konkrét elrendezését is figyelembe kell venni.

A két inverterrel táplált, közös tengelyű hajtás és az aktív terheléses vizsgálat elvi kapcsolatát az 5-1c. ábra mutatja be. A következő háromfázisú villamos és nyomatékegyenletek egy csatornára vonatkoznak. A csatornánkénti modell a tekercsrendszerek közötti mágneses kölcsönhatást elhanyagolja. Ha ez számottevő, a teljes gép fluxusmodelljének mindkét rendszer áramaitól függenie kell. A közös forgórész mechanikai egyenletében a két csatorna eredő nyomatéka szerepel.

![5-1c. ábra: A duális 3-fázisú EPS hajtásrendszer és a fékpadi aktív terhelés villamos-mechanikai kapcsolása](<abrak/figures/chapter2/fig_2_1c_dual_inverter_motor_dyno_system.png>)

*5-1c. ábra: Két háromfázisú inverterrel táplált, közös forgórészű EPS-hajtás és aktív terhelőgép elvi kapcsolata. A vázlat különálló $N_1$ és $N_2$ csillagpontú tekercsrendszereket ábrázol, melyek mágnesesen csatoltak. A vékony folytonos vonal villamos kapcsolatot, a vastag vonal mechanikai tengelykapcsolatot, a szaggatott vonal mérési jelet jelöl. A közbensőköri feszültség $U_{DC}$, a motor mechanikai szöge $\theta_m$, szögsebessége $\omega_m$. A két tekercsrendszer elektromágneses nyomatékának összege a közös forgórészt hajtja. A pozitív $T_{load}$ terhelőnyomaték fékező irányú.*

A csatornák közötti nyomatékmegosztás és a továbbműködés szabályozási feltételeit az 5.2.1. szakasz tárgyalja.

Az 5-2. táblázat a geometriai modell póluspárszámát, valamint a modellezéshez használt, archivált szabályozóváltozat villamos paramétereit és üzemi korlátait foglalja össze. A villamos paraméterek az adott szabályozóváltozatra vonatkoznak, ezért más mérési sorozatok értékeivel csak a modellfeltételek egyeztetése után vethetők össze.

*5-2. táblázat: Az EPS-hajtás modellezési és szabályozási paraméterei.*

| Mennyiség | Érték |
| :--- | :--- |
| Póluspárok száma, $p$ | $4$ |
| Áramvektor-amplitúdókorlát csatornánként, $I_{\max}$ | $230\ \text{A}$ |
| Gyors szabályozási ciklus, $T_s$ | $100\ \mu\text{s}$ |
| Fázisellenállás-referencia, $R_{\mathrm{ph},0}$ | $7{,}64\ \text{m}\Omega$ |
| Ellenállásmodell referencia-hőmérséklete, $T_0$ | $22\,{}^\circ\text{C}$ |
| Relatív hőfoktényező, $\alpha_{\mathrm{ph},0}$ | $0{,}00293\ \text{K}^{-1}$ |
| Permanensmágnes-fluxuskapcsolódás (zérus áramú átlag), $\Psi_{PM}=\bar\lambda_d(0,0)$ | $12{,}496\ \text{mWb}$ |

A szabályozó fázisellenállás-modellje lineáris hőmérsékletfüggést alkalmaz:
$$
R_{\mathrm{ph}}(T)=R_{\mathrm{ph},0}\bigl[1+\alpha_{\mathrm{ph},0}(T-T_0)\bigr]
\tag{5.7}
$$
A motormodell $R_s$ paramétere a tekercselés fázisonkénti ellenállása. A hajtás teljes ohmos feszültségesésének számításához az érintkezők és a vezető MOSFET-ek ellenállása is hozzájárul, így $R_\Sigma=R_{\mathrm{ph}}+R_{\mathrm{contact}}+R_{\mathrm{MOSFET}}$. E komponensek külön referenciaértékekkel szerepelnek a hőmérsékletfüggő modellben. A táblázat áramkorlátja a később bevezetett amplitúdóinvariáns áramvektor csúcsértékére vonatkozik, a gyors szabályozási ciklus szerepét pedig az 5.2. alfejezet ismerteti.

A modellezéshez használt szabályozó fázisellenállás-referenciája $7{,}64\ \text{m}\Omega$ (amely a tekercsellenállás mellett a csatlakozások és a félvezető-híd ellenállását is magában foglalja, lásd 6.2. alfejezet, 6-2. táblázat), míg a 6.2.1. pont mérésalapú automatikus azonosítójának tiszta állórész-referenciája $6{,}43\ \text{m}\Omega$, mindkét esetben $22\,{}^\circ\text{C}$-on. Abszolút hőmérsékleti meredekségük egyaránt $22{,}4\ \mu\Omega/\text{K}$, a táblázat relatív együtthatója ennek és a $7{,}64\ \text{m}\Omega$ referenciaértéknek a hányadosa. Az összehasonlításhoz rendelkezésre álló ECU-változat szabályozója ettől eltérő, $20\,{}^\circ\text{C}$-ra megadott $8\ \text{m}\Omega$ állandó értéket használ, az azonosítója pedig a $6{,}43\ \text{m}\Omega$ állórész-referenciából és a csatlakozási, illetve félvezető-tagból felépülő $7{,}821\ \text{m}\Omega$ ($22\,{}^\circ\text{C}$) teljes ohmos modellt. A szimulációs és mérési eredmények értelmezésében ezért az egyes vizsgálatokhoz tartozó ellenállásmodell az irányadó.

---

### 5.1.2. Háromfázisú modell és koordináta-transzformációk (Clarke/Park)

Az IPMSM villamos dinamikájának természetes kiindulópontja az állórész három fázistekercsére ($a, b, c$) felírt feszültségegyenlet. A tekercsek egymáshoz képest térben $120^\circ$-os villamos szöggel elforgatva helyezkednek el az állórész hornyaiban. A Faraday-féle indukciós törvény és az Ohm-törvény alapján a fázisfeszültségek és fázisáramok közötti összefüggés mátrixos formában:
$$
\mathbf u_{abc} = \mathbf R_{abc} \mathbf i_{abc} + \frac{d\boldsymbol\lambda_{abc}}{dt}
\tag{5.8}
$$

ahol:
$$
\mathbf u_{abc} = \begin{bmatrix} u_a \\ u_b \\ u_c \end{bmatrix}, \qquad \mathbf i_{abc} = \begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}, \qquad \boldsymbol\lambda_{abc} = \begin{bmatrix} \lambda_a \\ \lambda_b \\ \lambda_c \end{bmatrix}
\tag{5.9}
$$
$$
\mathbf R_{abc} = \begin{bmatrix} R_s & 0 & 0 \\ 0 & R_s & 0 \\ 0 & 0 & R_s \end{bmatrix} = R_s \mathbf I_3
\tag{5.10}
$$

A (5.8) feszültségegyenlethez meg kell adni a fluxuskapcsolódás áram- és rotorhelyzet-függését. A koordináta-transzformációk indoklásához először telítetlen alapmodell használható, amelyben az állórészáramok és a permanens mágnesek által létrehozott fluxuskapcsolódások összegezhetők:
$$
\boldsymbol\lambda_{abc} = \mathbf L_{abc}(\theta_e) \mathbf i_{abc} + \boldsymbol\lambda_{PM,abc}(\theta_e)
\tag{5.11}
$$

A (5.11) első tagjában $\mathbf L_{abc}(\theta_e)$ a fázisok saját és kölcsönös induktivitásait tartalmazza, és a szaliencia miatt ez a mátrix rotorhelyzetfüggő [[15]](https://doi.org/10.1002/9781118524336). A második tag a permanens mágnesek fluxuskapcsolódása. Szinuszos légrésmező esetén ennek fáziskomponensei a villamos rotorhelyzettől függően:
$$
\boldsymbol\lambda_{PM,abc}(\theta_e) = \Psi_{PM} \begin{bmatrix} \cos(\theta_e) \\ \cos\left(\theta_e - \frac{2\pi}{3}\right) \\ \cos\left(\theta_e + \frac{2\pi}{3}\right) \end{bmatrix}
\tag{5.12}
$$

A rotor forgása tehát a fáziskoordinátákban az induktivitások változásában és a permanensmágneses fluxuskapcsolódás szinuszos változásában is megjelenik. Előírt rotorhelyzet-időfüggvény mellett ez a telítetlen villamos modell lineáris, időben változó együtthatós rendszer, míg a mechanikai mozgással összekapcsolt modell már nemlineáris.

Szimmetrikus, állandósult üzemben a fázisáramok referenciajelei is szinuszosak, amelyek közvetlen követésére egy hagyományos PI szabályozó nem biztosít általánosan zérus hibát. Ez a feladat rezonáns szabályozással is kezelhető, a mezőorientált szabályozás azonban más megközelítést alkalmaz: olyan forgó koordinátarendszerre tér át, amelyben a szimmetrikus fundamentális mennyiségek állandósult állapotban állandóak.

Az áttérés két egymást követő koordináta-transzformációval történik:
1. **Clarke-transzformáció:** Az állórész háromfázisú, egymástól térben $120^\circ$-ra elhelyezkedő tengelyeit egy állórészhez rögzített, kéttengelyű ortogonális koordinátarendszerbe ($\alpha\beta0$) képezi le.
2. **Park-transzformáció:** Az álló $\alpha\beta$ rendszert elforgatja a rotor mágneses mezőjével együtt forgó $dq$ koordinátarendszerbe.

A telítődés, a kereszttelítődés és a térbeli fluxusfelharmonikusok a koordinátaváltás után is jelen vannak. A fenti telítetlen modell ezért csak az áttérés szemléltetését szolgálja. A további részletes leírás az áram- és szögfüggő $dq$ fluxuskapcsolódásra, valamint az ebből származtatott differenciális induktivitás tenzorra épül.

#### A Clarke-transzformáció

A fejezetben az **amplitúdóinvariáns (amplitude-invariant)** Clarke-konvenciót alkalmazzuk. Szinuszos, szimmetrikus háromfázisú mennyiségeknél a fáziscsúcsérték megegyezik az $\alpha\beta$ vektor hosszával. A transzformációs mátrix:
$$
\begin{bmatrix} x_\alpha \\ x_\beta \\ x_0 \end{bmatrix} = \mathbf T_{\alpha\beta0} \begin{bmatrix} x_a \\ x_b \\ x_c \end{bmatrix} = \frac{2}{3} \begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \\ \frac{1}{2} & \frac{1}{2} & \frac{1}{2} \end{bmatrix} \begin{bmatrix} x_a \\ x_b \\ x_c \end{bmatrix}
\tag{5.13}
$$

ahol $x$ tetszőleges feszültség-, áram- vagy fluxusmennyiséget jelöl. Az 5-2. ábra a Clarke-transzformáció geometriai vetítési elvét mutatja be.

![5-2. ábra: Clarke-transzformáció geometriai vetítése](<abrak/figures/chapter2/fig_2_2_clarke_transform.png>)

*5-2. ábra: Az amplitúdóinvariáns Clarke-transzformáció geometriai értelmezése: a $120^\circ$ villamos szögben elhelyezkedő fázistengelyek leképezése az állórészhez rögzített $\alpha\beta$ síkra. Zérus összegű fázisáramoknál $i_\alpha=\frac23(i_a-\frac12i_b-\frac12i_c)$ és $i_\beta=(i_b-i_c)/\sqrt3$. A $2/3$ normalizálás biztosítja a szimmetrikus fáziscsúcsérték és a transzformált vektorhossz egyezését. A zöld áramvektor szemléltető példa. A pozitív szögirány az óramutató járásával ellentétes.*

A feltételezett, szigetelt csillagpontú tekercsrendszerben, a kapacitív közös módusú áramokat elhanyagolva, a Kirchhoff-féle csomóponti törvény szerint:
$$
i_a + i_b + i_c = 0 \implies i_0 = 0
\tag{5.14}
$$

Zérussorrend-mentes mennyiségnél ($x_a+x_b+x_c=0$) két koordináta elegendő:
$$
x_\alpha = x_a
\tag{5.15}
$$
$$
x_\beta = \frac{1}{\sqrt{3}}(x_b - x_c) = \frac{1}{\sqrt{3}}(x_a + 2x_b)
\tag{5.16}
$$

Az amplitúdóinvariáns Clarke-transzformáció szimmetrikus, szinuszos üzemben megőrzi a fázisáram csúcsértékét, így $I_{\mathrm{phase,RMS}}=\|\mathbf i_{\alpha\beta}\|/\sqrt{2}$. E normalizálás miatt a háromfázisú teljesítmény transzformált alakjában $3/2$ szorzó szerepel.

#### A Park-transzformáció

A Park-transzformáció az álló $\alpha\beta$ koordinátarendszerbeli mennyiségeket a rotorhoz rögzített, a forgórész pillanatnyi villamos szögével ($\theta_e$) elfordított $dq$ koordinátarendszerbe képezi le. A forgató mátrix:
$$
\mathbf P(\theta_e) = \begin{bmatrix} \cos\theta_e & -\sin\theta_e \\ \sin\theta_e & \cos\theta_e \end{bmatrix}
\tag{5.17}
$$

A transzformációs kapcsolat tetszőleges $\mathbf x_{\alpha\beta} = [x_\alpha, x_\beta]^T$ és $\mathbf x_{dq} = [x_d, x_q]^T$ vektor között:
$$
\mathbf x_{\alpha\beta} = \mathbf P(\theta_e) \mathbf x_{dq}
\tag{5.18}
$$
$$
\mathbf x_{dq} = \mathbf P^{-1}(\theta_e) \mathbf x_{\alpha\beta} = \mathbf P^T(\theta_e) \mathbf x_{\alpha\beta}
\tag{5.19}
$$

ahol felhasználtuk, hogy a forgató mátrix ortogonális, így transzponáltja megegyezik inverzével:
$$
\mathbf P^T(\theta_e) = \begin{bmatrix} \cos\theta_e & \sin\theta_e \\ -\sin\theta_e & \cos\theta_e \end{bmatrix}
\tag{5.20}
$$

A Park-transzformáció geometriai értelmezését és a tengelyek egymáshoz viszonyított helyzetét az 5-3. ábra szemlélteti.

![5-3. ábra: Park-transzformáció és a forgó dq koordinátarendszer](<abrak/figures/chapter2/fig_2_3_park_transform.png>)

*5-3. ábra: Az álló $\alpha\beta$ és a rotorhoz orientált $dq$ tengelyek kapcsolata. A rotor villamos szöge $\theta_e$, és a q-tengely a d-tengelyhez képest pozitív irányban $90^\circ$ villamos szöggel elforgatott. A $\mathbf P$ mátrix a rotorhoz kötött komponensekből képez állórészi komponenseket, a $\mathbf P^T$ az ellenkező irányú transzformáció. A pontozott vonalak a szemléltető áramvektor tengelyirányú vetületeit jelölik.*

A transzformációk matematikai kezeléséhez bevezetjük a kétdimenziós $90^\circ$-os ortogonális forgató operátort:
$$
\mathbf J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad \mathbf J^2 = -\mathbf I_2, \qquad \mathbf J^T = -\mathbf J
\tag{5.21}
$$

A Park-mátrix idő szerinti deriváltja a láncszabály alkalmazásával rendkívül tömör alakban kifejezhető:
$$
\frac{d\mathbf P(\theta_e)}{dt} = \dot\theta_e \begin{bmatrix} -\sin\theta_e & -\cos\theta_e \\ \cos\theta_e & -\sin\theta_e \end{bmatrix} = \omega_e \mathbf P(\theta_e) \mathbf J = \omega_e \mathbf J \mathbf P(\theta_e)
\tag{5.22}
$$

ahol $\omega_e = \frac{d\theta_e}{dt}$ a forgórész villamos szögsebessége.

A rotorral szinkronban forgó fundamentális mennyiségek állandósult állapotban állandó $dq$ komponenseket adnak. A Park-mátrix ortogonalitása miatt az $\alpha\beta$ és $dq$ skalárszorzatok megegyeznek, így a teljesítményben a $3/2$ tényező változatlanul megmarad.

---

### 5.1.3. dq-feszültségegyenletek és áramdinamika

A forgó $dq$ rendszer feszültségegyenletének kiindulópontja az állórészi $\alpha\beta$ egyenlet:
$$
\mathbf u_{\alpha\beta} = R_s \mathbf i_{\alpha\beta} + \frac{d\boldsymbol\lambda_{\alpha\beta}}{dt}
\tag{5.23}
$$

ahol $\mathbf u_{\alpha\beta}$ az állórészi kapocsfeszültség-vektor, $\mathbf i_{\alpha\beta}$ az állórészáram-vektor, $\boldsymbol\lambda_{\alpha\beta}$ a teljes állórészi fluxuskapcsolódás-vektor, $R_s$ pedig az állórész-ellenállás fázisonkénti értéke.

A Park-transzformáció kapcsolatait behelyettesítve:
$$
\mathbf P(\theta_e)\mathbf u_{dq} = R_s \mathbf P(\theta_e)\mathbf i_{dq} + \frac{d}{dt}\left[\mathbf P(\theta_e)\boldsymbol\lambda_{dq}\right]
\tag{5.24}
$$

A fluxuskapcsolódás idő szerinti deriváltját a szorzatderiválási szabállyal fejtjük ki:
$$
\frac{d}{dt}\left[\mathbf P(\theta_e)\boldsymbol\lambda_{dq}\right] = \dot{\mathbf P}(\theta_e)\boldsymbol\lambda_{dq} + \mathbf P(\theta_e)\frac{d\boldsymbol\lambda_{dq}}{dt} = \omega_e \mathbf P(\theta_e)\mathbf J \boldsymbol\lambda_{dq} + \mathbf P(\theta_e)\frac{d\boldsymbol\lambda_{dq}}{dt}
\tag{5.25}
$$

Balról $\mathbf P^{-1}(\theta_e)=\mathbf P^T(\theta_e)$-vel szorozva:
$$
\mathbf u_{dq} = R_s \mathbf i_{dq} + \frac{d\boldsymbol\lambda_{dq}}{dt} + \omega_e \mathbf J \boldsymbol\lambda_{dq}
\tag{5.26}
$$

A (5.26) összefüggés az IPMSM általános $dq$ feszültségegyenlete. Tengelyenként:
$$
u_d = R_s i_d + \frac{d\lambda_d}{dt} - \omega_e \lambda_q
\tag{5.27}
$$
$$
u_q = R_s i_q + \frac{d\lambda_q}{dt} + \omega_e \lambda_d
\tag{5.28}
$$

Az egyenletek fizikai tagjainak szemléletes értelmezése:
- $R_s i_d, R_s i_q$: az állórész-tekercselés rézvezetőin fellépő ohmos feszültségesések.
- $\frac{d\lambda_d}{dt}, \frac{d\lambda_q}{dt}$: transzformátoros indukált feszültségek, amelyek a tengelyirányú mágneses mezők időbeli tranzienseiből származnak.
- $-\omega_e \lambda_q, +\omega_e \lambda_d$: mozgási (sebességi) indukált feszültségek, amelyek a koordinátarendszer szinkron forgásából és a mechanikai forgásból fakadnak.

A feszültségegyenletek helyettesítő kapcsolását az 5-4. ábra szemlélteti.

![5-4. ábra: Az IPMSM összevont dq-vektoros helyettesítő kapcsolása](<abrak/figures/chapter2/fig_2_4_dq_flux_linkage_circuit.png>)

*5-4. ábra: Az IPMSM összevont, vektoros villamos helyettesítő kapcsolása a szinkron forgó rendszerben. Minden áram- és feszültségjelölés a $d$ és $q$ komponensből álló vektort jelenti, nem két fizikai áramkör összekötését. A sebességi feszültségesés $\omega_e\mathbf J\boldsymbol\lambda_{dq}$, amelynek komponensei $-\omega_e\lambda_q$ és $+\omega_e\lambda_d$. Rögzített hőmérsékleten $d\boldsymbol\lambda_{dq}/dt=\mathbf L_{dq}\dot{\mathbf i}_{dq}+\omega_e\partial_{\theta_e}\boldsymbol\lambda_{dq}$, ahol $\mathbf L_{dq}=\partial_{\mathbf i_{dq}}\boldsymbol\lambda_{dq}$ a teljes, kereszttagokat is tartalmazó differenciális induktivitás tenzor. A rombuszok előjeles feszültségeséseket jelölnek, nem állandó induktivitásokat.*

A (5.26) feszültségegyenlet a fluxuskapcsolódás időderiváltját tartalmazza. Az áramdinamika meghatározásához ezt a deriváltat az áramok és a rotorhelyzet változásával kell kifejezni. Ehhez a fluxuskapcsolódás olyan áram- és szögfüggő modelljére van szükség, amely a telítődést, a kereszttelítődést és a térbeli fluxusfelharmonikusokat is figyelembe veszi.

#### A teljes fluxusmodell és az áramdinamika

A valós járműipari IPMSM hajtásokban (különösen az EPS beavatkozók mély mágneses telítésében) a fluxuskapcsolódások nemlineáris függvényei mindkét tengelyáramnak és a rotor pillanatnyi villamos pozíciójának:
$$
\lambda_d = \lambda_d(i_d, i_q, \theta_e), \qquad \lambda_q = \lambda_q(i_d, i_q, \theta_e)
\tag{5.29}
$$
$$
\boldsymbol\lambda_{dq} = \boldsymbol\lambda_{dq}(\mathbf i_{dq}, \theta_e)
\tag{5.30}
$$

A projektben az átlagos fluxuskapcsolódásokat kétdimenziós áramtérképek írják le, amelyeket a szögfüggő összetevők harmonikus együtthatótérképei egészítenek ki. A harmonikus együtthatók szintén a két tengelyáramtól függnek. A térképek azonosítását a 6. fejezet tárgyalja. Az átlagos és harmonikus részekből felépülő fluxusmodell:
$$
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}\left[\mathbf A_h(\mathbf i_{dq})\cos(h\theta_e)+\mathbf B_h(\mathbf i_{dq})\sin(h\theta_e)\right].
\tag{5.31}
$$
A vizsgált hajtásban az alkalmazott harmonikus rendek $\mathcal H=\{2,4,6\}$. Az áramdinamika felírásához e fluxusmodell szög és áram szerinti parciális deriváltjai szükségesek:
$$
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
=\sum_{h\in\mathcal H}h\left[-\mathbf A_h\sin(h\theta_e)+\mathbf B_h\cos(h\theta_e)\right],
\tag{5.32}
$$
$$
\mathbf L_{dq}=\frac{\partial\bar{\boldsymbol\lambda}}{\partial\mathbf i_{dq}}
+\sum_{h\in\mathcal H}\left[\frac{\partial\mathbf A_h}{\partial\mathbf i_{dq}}\cos(h\theta_e)
+\frac{\partial\mathbf B_h}{\partial\mathbf i_{dq}}\sin(h\theta_e)\right].
\tag{5.33}
$$
E két parciális deriváltból a többváltozós láncszabály adja meg a fluxuskapcsolódás-vektor teljes időderiváltját:
$$
\frac{d\boldsymbol\lambda_{dq}}{dt} = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} \frac{d\mathbf i_{dq}}{dt} + \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} \frac{d\theta_e}{dt} = \mathbf L_{dq}(\mathbf i_{dq}, \theta_e) \frac{d\mathbf i_{dq}}{dt} + \omega_e \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
\tag{5.34}
$$

ahol a Jacobi-mátrix a valós mágneses viszonyokat leíró $2 \times 2$-es **differenciális induktivitás tenzor**:
$$
\mathbf L_{dq}(\mathbf i_{dq}, \theta_e) = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} = \begin{bmatrix} \dfrac{\partial\lambda_d}{\partial i_d} & \dfrac{\partial\lambda_d}{\partial i_q} \\[8pt] \dfrac{\partial\lambda_q}{\partial i_d} & \dfrac{\partial\lambda_q}{\partial i_q} \end{bmatrix} = \begin{bmatrix} L_{dd} & L_{dq} \\ L_{qd} & L_{qq} \end{bmatrix}
\tag{5.35}
$$

A tenzor diagonális elemei ($L_{dd}, L_{qq}$) a főtengelyirányú differenciális öninduktivitásokat adják a telítési görbe lokális érintőjeként, míg a vegyes elemek ($L_{dq}, L_{qd}$) a tengelyek közötti kereszttelítődést képviselik. A $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}$ vektor a rotorhoz kötött térkép explicit szögfüggésének deriváltja, rögzített $dq$ áramok mellett. A geometriai szaliencia már a szögfüggetlen $\operatorname{diag}(L_d,L_q)$ modellben is jelen van. A levezetés alatt a hőmérséklet és a mágnesek állapota rögzített paraméter. Gyors változásuk esetén további láncszabálytagok szükségesek.

Behelyettesítve a láncszabállyal kifejtett deriváltat az általános feszültségegyenletbe:
$$
\mathbf u_{dq} = R_s \mathbf i_{dq} + \mathbf L_{dq}(\mathbf i_{dq}, \theta_e)\frac{d\mathbf i_{dq}}{dt} + \omega_e \left[ \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} + \mathbf J \boldsymbol\lambda_{dq} \right]
\tag{5.36}
$$

Skaláris komponensekben kiírva:
$$
u_d = R_s i_d + L_{dd}\frac{di_d}{dt} + L_{dq}\frac{di_q}{dt} + \omega_e \frac{\partial\lambda_d}{\partial\theta_e} - \omega_e \lambda_q
\tag{5.37}
$$
$$
u_q = R_s i_q + L_{qd}\frac{di_d}{dt} + L_{qq}\frac{di_q}{dt} + \omega_e \frac{\partial\lambda_q}{\partial\theta_e} + \omega_e \lambda_d
\tag{5.38}
$$

Ha a helyi differenciális tenzor invertálható, az áramdinamika:
$$
\frac{d\mathbf i_{dq}}{dt} = \mathbf L_{dq}^{-1}(\mathbf i_{dq}, \theta_e) \left[ \mathbf u_{dq} - R_s \mathbf i_{dq} - \omega_e \mathbf J \boldsymbol\lambda_{dq} - \omega_e \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} \right]
\tag{5.39}
$$

A numerikus kiértékelésben a fluxusértékek és az áram szerinti deriváltak bilineáris interpolációval határozhatók meg. Az interpolált térkép rácscellánként differenciálható, de a cellahatárokon a derivált ugrása lehetséges. A differenciális induktivitás tenzort ugyanannak a fluxusfüggvénynek a Jacobi-mátrixaként kell képezni. Külön interpolált induktivitástáblák csak a fluxustérképpel való konzisztenciájuk ellenőrzése után helyettesíthetik ezt a deriváltat.

#### A lineáris, telítetlen határeset

A fejezet elején rögzített lineáris határesetben a fluxustérkép szögfüggetlen, a kereszttagok zérusak, és az induktivitások állandók. A (5.3) fluxuskapcsolatot felidézve:
$$
\lambda_d = L_d i_d + \Psi_{PM}, \qquad \lambda_q = L_q i_q
\tag{5.40}
$$

Ekkor a feszültségegyenletek a jól ismert lineáris alakra redukálódnak:
$$
u_d = R_s i_d + L_d \frac{di_d}{dt} - \omega_e L_q i_q
\tag{5.41}
$$
$$
u_q = R_s i_q + L_q \frac{di_q}{dt} + \omega_e L_d i_d + \omega_e \Psi_{PM}
\tag{5.42}
$$

Az állapotegyenlet az áramderiváltakra:
$$
\frac{di_d}{dt} = -\frac{R_s}{L_d} i_d + \omega_e \frac{L_q}{L_d} i_q + \frac{1}{L_d} u_d
\tag{5.43}
$$
$$
\frac{di_q}{dt} = -\frac{R_s}{L_q} i_q - \omega_e \frac{L_d}{L_q} i_d - \omega_e \frac{\Psi_{PM}}{L_q} + \frac{1}{L_q} u_q
\tag{5.44}
$$

Az áramdinamikai összefüggésekből két alapvető szabályozástechnikai sajátosság olvasható le:
1. **Sebességfüggő keresztcsatolás:** A $d$-tengely dinamikájában a $+\omega_e(L_q/L_d)i_q$, a $q$-tengelyében pedig a $-\omega_e(L_d/L_q)i_d$ tag jelenik meg. Előírt fordulatszám mellett a konstans induktivitású villamos modell lineáris, a fordulatszám dinamikájával együtt nemlineáris. Nagy sebességen a csatolási tagok meghaladhatják az ohmos feszültségesést, ezért előrecsatolt kompenzációjuk javíthatja a tengelyirányú áramszabályozást.
2. **Belső indukált feszültség (Back-EMF):** A $q$-tengelyen ébredő $e_q = \omega_e \Psi_{PM}$ komponens a permanens mágnes mezőjének forgásából származó belső indukált feszültség. A fordulatszám növekedésével ez a feszültség lineárisan emelkedik, és elérve az inverter feszültségkorlátját szükségessé teszi a negatív $d$-tengelyű mezőgyengítő áram beavatkozását.

#### Állórészi αβ koordinátarendszerbeli modell és sebességi feszültségvektor

A szenzor nélküli állapotmegfigyelők tervezésében az állórészhez rögzített $\alpha\beta$ leírás is szükséges. A (5.34) láncszabályhoz visszatérve az általános, nemlineáris modellt transzformáljuk. Az áramtranszformáció időderiváltja:
$$
\frac{d\mathbf i_{dq}}{dt} = \mathbf P^T(\theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} + \dot{\mathbf P}^T(\theta_e)\mathbf i_{\alpha\beta} = \mathbf P^T(\theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} - \omega_e \mathbf J \mathbf i_{dq}
\tag{5.45}
$$

Behelyettesítve a fluxusderivált láncszabályos alakjába, majd megszorozva balról $\mathbf P(\theta_e)$-vel, az állórészi feszültségegyenlet egzakt tenzoros alakja adódik:
$$
\mathbf u_{\alpha\beta} = R_s \mathbf i_{\alpha\beta} + \mathbf L_{\alpha\beta}(\mathbf i_{dq}, \theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} + \mathbf e_{\alpha\beta}
\tag{5.46}
$$

ahol az állórész felől érzékelt differenciális induktivitás tenzor:
$$
\mathbf L_{\alpha\beta}(\mathbf i_{dq}, \theta_e) = \mathbf P(\theta_e) \mathbf L_{dq}(\mathbf i_{dq}, \theta_e) \mathbf P^T(\theta_e)
\tag{5.47}
$$

a teljes belső sebességi feszültségvektor pedig:
$$
\mathbf b_{dq} = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} + \mathbf J \boldsymbol\lambda_{dq} - \mathbf L_{dq}(\mathbf i_{dq}, \theta_e)\mathbf J\mathbf i_{dq}
\tag{5.48}
$$
$$
\mathbf e_{\alpha\beta} = \omega_e \mathbf P(\theta_e)\mathbf b_{dq}
\tag{5.49}
$$

A lineáris, telítetlen esetben ($L_{dq}=L_{qd}=0$, $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}=\mathbf 0$, $L_d,L_q$ állandó) az állórészi induktivitásmátrix:
$$
\mathbf L_{\alpha\beta}(\theta_e) = \mathbf P(\theta_e) \begin{bmatrix} L_d & 0 \\ 0 & L_q \end{bmatrix} \mathbf P^T(\theta_e) = \begin{bmatrix} L_0 + \Delta L\cos(2\theta_e) & \Delta L\sin(2\theta_e) \\ \Delta L\sin(2\theta_e) & L_0 - \Delta L\cos(2\theta_e) \end{bmatrix}
\tag{5.50}
$$

ahol $L_0=(L_d+L_q)/2$ az átlagos induktivitás, $\Delta L=(L_d-L_q)/2$ pedig az induktivitáskülönbség fele. A tárgyalt $L_q>L_d$ határesetben $\Delta L$ negatív. A hozzá tartozó sebességi feszültségvektor:
$$
\mathbf b_{dq} = \mathbf J \boldsymbol\lambda_{dq} - \mathbf L_{dq} \mathbf J \mathbf i_{dq} = \begin{bmatrix} -L_q i_q \\ L_d i_d + \Psi_{PM} \end{bmatrix} - \begin{bmatrix} -L_d i_q \\ L_q i_d \end{bmatrix} = \begin{bmatrix} (L_d - L_q)i_q \\ \Psi_{PM} + (L_d - L_q)i_d \end{bmatrix}
\tag{5.51}
$$

#### A lineáris modell megfigyelői értelmezései

A konstans $L_d,L_q$ alapmodell két megfigyelői értelmezése a kiterjesztett indukált feszültség és az aktív fluxus. Eltérő tagfelbontásuk miatt tranziens üzemben különböző feszültségvektorokat adnak. Az alábbi alakok a lineáris határeset összehasonlítását szolgálják. A teljes, szögfüggő fluxusmodell sebességi tagját továbbra is a (5.48)–(5.49) összefüggés írja le.

**Kiterjesztett indukált feszültség (Extended Back-EMF, EEMF)**

A Chen-féle tagfelbontásban a $dq$ feszültségegyenlet:
$$
\mathbf u_{dq}=R_s\mathbf i_{dq}+L_d\dot{\mathbf i}_{dq}
+\omega_eL_q\mathbf J\mathbf i_{dq}
+\begin{bmatrix}0\\E_{ex}\end{bmatrix},
\qquad E_{ex}=\omega_e\left[\Psi_{PM}+(L_d-L_q) i_d\right]-(L_d-L_q)\dot i_q.
\tag{5.52}
$$
Az állórészi rendszerbe transzformálva:
$$
\mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}
+L_d\dot{\mathbf i}_{\alpha\beta}
-\omega_e(L_d-L_q)\mathbf J\mathbf i_{\alpha\beta}
+\mathbf e_{ex,\alpha\beta},\qquad
\mathbf e_{ex,\alpha\beta}=E_{ex}\begin{bmatrix}-\sin\theta_e\\\cos\theta_e\end{bmatrix}.
\tag{5.53}
$$
A kiterjesztett indukált feszültség tehát a $q$-irányba mutat, de az állórészi egyenletben a sebességfüggő keresztcsatolási tag is megmarad. Az $E_{ex}$ amplitúdó áramtranzienseket is tartalmaz [[22]](https://doi.org/10.1109/TIE.2003.809391). Állandó $dq$ áramok mellett:
$$
\mathbf e_{ex,\alpha\beta} = \omega_e \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \begin{bmatrix} -\sin\theta_e \\ \cos\theta_e \end{bmatrix}
\tag{5.54}
$$

**Fizikai és megfigyelői jelentőség:**
- A $[-\sin\theta_e,\cos\theta_e]^T$ egységvektor a $d$-tengelyre merőleges. A kiterjesztett indukált feszültség iránya az $E_{ex}$ amplitúdó előjelétől is függ. Zérus amplitúdónál ebből a jelből nem nyerhető szöginformáció.
- A modell megfigyelő tervezésére használható, de a megmaradó keresztcsatolás, az amplitúdó előjele és a paraméterbizonytalanság miatt egy SPMSM-re hangolt megfigyelő változtatás nélküli alkalmazása nem általánosan indokolt.

**Aktív fluxus (Active Flux)**

Boldea és szerzőtársai az aktív fluxusvektort a teljes állórészi fluxuskapcsolódás és az $L_q$ szerinti induktív tag különbségeként definiálják [[21]](https://doi.org/10.1109/TPEL.2008.2002394):
$$
\boldsymbol\psi_{active} \equiv \boldsymbol\lambda_{\alpha\beta} - L_q \mathbf i_{\alpha\beta}
\tag{5.55}
$$

A konstans induktivitású alapmodellben a $q$-komponens kiesik ($\lambda_q-L_qi_q=0$), és az aktív fluxus a $d$-tengellyel párhuzamos:
$$
\boldsymbol\psi_{active,\alpha\beta} = \mathbf P(\theta_e) \begin{bmatrix} \Psi_{PM} + (L_d - L_q)i_d \\ 0 \end{bmatrix} = \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \begin{bmatrix} \cos\theta_e \\ \sin\theta_e \end{bmatrix}
\tag{5.56}
$$

**Fizikai és megfigyelői jelentőség:**
1. **Nyomatékkifejezés egyszerűsítése:** A motor belső nyomatéka az állórészáram és az aktív fluxus vektoriális szorzataként közvetlenül kifejezhető:

   $$
   T_e = \frac{3}{2} p (\boldsymbol\psi_{active} \times \mathbf i_{\alpha\beta}) = \frac{3}{2} p \left[ \Psi_{PM} i_q + (L_d - L_q)i_d i_q \right]
   \tag{5.57}
   $$

   amely egyetlen kompakt összefüggésben egyesíti a permanens mágneses és a reluktancia-nyomatékot.
2. **Kapcsolat az indukált feszültséggel:** A konstans $L_q$ alapmodellben egzaktul:

   $$
   \mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}+L_q\dot{\mathbf i}_{\alpha\beta}
      +\frac{d\boldsymbol\psi_{active}}{dt},\qquad
      \frac{d\boldsymbol\psi_{active}}{dt}
      =\mathbf P(\theta_e)\begin{bmatrix}(L_d-L_q)\dot i_d\\
      \omega_e(\Psi_{PM}+(L_d-L_q) i_d)\end{bmatrix}.
   \tag{5.58}
   $$

   A derivált általában $d$-irányú tranzienstagot is tartalmaz. Csak állandó $dq$ áramok mellett egyezik meg a fenti Chen-féle $\mathbf e_{ex,\alpha\beta}$ vektorral.

Az aktív fluxus definíciója egy választott állandó $L_q$ mellett algebrailag továbbra is felírható, de telített, kereszttelítődő térképben nem szükségszerűen párhuzamos a rotor $d$-tengelyével. A szögfüggő modellben a teljes sebességi feszültséghez a korábban levezetett $\partial_{\theta_e}\boldsymbol\lambda_{dq}+\mathbf J\boldsymbol\lambda_{dq}-\mathbf L_{dq}\mathbf J\mathbf i_{dq}$ vektort kell használni.

---

### 5.1.4. Elektromágneses nyomaték és mechanikai modell

A villamos és a mechanikai állapotokat az elektromágneses nyomaték kapcsolja össze. A nyomaték meghatározásához azt kell elkülöníteni, hogy a felvett villamos teljesítményből mennyi alakul veszteséggé, mennyi változtatja a tárolt mágneses energiát, és mennyi jut a mechanikai oldalra.

**1. A kapocsteljesítmény felbontása**

Egy háromfázisú tekercsrendszer kapocsteljesítménye az amplitúdóinvariáns $dq$ koordinátákban:
$$
P_{elec} = \frac{3}{2}(u_d i_d + u_q i_q) = \frac{3}{2}\mathbf u_{dq}^T \mathbf i_{dq}
\tag{5.59}
$$

A $3/2$ tényező a transzformáció normalizálásából következik. A (5.36) feszültségegyenlet behelyettesítésével:
$$
P_{elec} = \frac{3}{2} R_s (i_d^2 + i_q^2) + \frac{3}{2}\left(i_d \frac{d\lambda_d}{dt} + i_q \frac{d\lambda_q}{dt}\right) + \frac{3}{2}\omega_e (\lambda_d i_q - \lambda_q i_d)
\tag{5.60}
$$

Az első tag az ohmos veszteség. Tekercsellenállással számolva ez a rézveszteség, $P_{cu}=(3/2)R_s(i_d^2+i_q^2)$. Ha $R_s$ az inverter vezetési ellenállását is tartalmazza, az így kapott veszteség az inverter vezetési veszteségét is magában foglalja.

A második tag a fluxuskapcsolódás időbeli változásához, a harmadik a koordinátarendszer forgásához kapcsolódik. Szögfüggő fluxusmodellnél a második tag is tartalmaz forgáshoz kapcsolódó teljesítményrészt. A teljes mechanikai teljesítmény meghatározásához ezt a részt is figyelembe kell venni.

**2. A tárolt mágneses energia meghatározása**

A továbbiakban hiszterézismentes, konzervatív mágneses modellt feltételezünk, és a tárolt mágneses energiát $W_{mag}$ jelöli. Az áramfüggő fluxusmodellhez a koenergia, $W'_{dq}(\mathbf i_{dq},\theta_e)$ rendelhető: ez rögzített rotorhelyzet mellett a fluxus–áram kapcsolat áram szerinti integrálásával képezhető [[56]](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013/resources/mit6_685f13_chapter1/). A koenergiát és a tárolt energiát külön mennyiségként kezeljük. Kapcsolatukat az alábbi összefüggések adják meg, az adott háromfázisú tekercsrendszer $3/2$ normalizálási tényezőjével:
$$
\left.\frac{\partial W'_{dq}}{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\frac{3}{2}\boldsymbol\lambda_{dq},\qquad
W_{mag}=\frac{3}{2}\mathbf i_{dq}^{T}\boldsymbol\lambda_{dq}-W'_{dq}.
\tag{5.61}
$$
Az első összefüggés a koenergia áram szerinti deriváltját adja meg rögzített villamos szög mellett. A második ebből a koenergiából és az áram–fluxus skalárszorzatból határozza meg a ténylegesen tárolt energiát.

**3. Az energiatárolási és a forgási rész szétválasztása**

A tárolt energia változási sebességéhez a (5.61) második összefüggését idő szerint kell deriválni. Mivel a koenergia az áramoktól és a rotorhelyzettől is függ, a láncszabály mindkét változását figyelembe veszi. A szorzatderiválásból és a koenergia deriválásából származó, $\dot{\mathbf i}_{dq}^{T}\boldsymbol\lambda_{dq}$-val arányos tagok a (5.61) első összefüggése miatt kiesnek:
$$
\dot W_{mag}=\frac{3}{2}\mathbf i_{dq}^{T}\dot{\boldsymbol\lambda}_{dq}
-\omega_e\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}.
\tag{5.62}
$$
A szög szerinti parciális deriválásnál a $dq$ áramokat rögzítjük, és csak a rotorhelyzetet változtatjuk. A (5.62) átrendezésével a (5.60) második tagja két részre bontható: a tárolt energia $\dot W_{mag}$ változási sebességére és a koenergia explicit szögfüggéséhez tartozó forgási teljesítményre.

**4. A mechanikai teljesítményből a nyomaték**

Ezt a felbontást a (5.60) kapocsteljesítménybe visszahelyettesítve, a mágneses veszteségeket elhanyagolva:
$$
\begin{aligned}
P_{elec}
&=P_{cu}+\dot W_{mag}
+\omega_e\left[\frac{3}{2}(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}\right]\\
&=P_{cu}+\dot W_{mag}+T_e\omega_m .
\end{aligned}
\tag{5.63}
$$
A szögsebességgel arányos rész a mechanikai teljesítmény. Mivel $\omega_e=p\omega_m$, a szögletes zárójelben álló kifejezés $p$-szerese az elektromágneses nyomaték:
$$
T_e=p\left[\frac{3}{2}(\lambda_di_q-\lambda_qi_d)
+\left.\frac{\partial W'_{dq}}{\partial\theta_e}\right|_{\mathbf i_{dq}}\right].
\tag{5.64}
$$
A koenergia szögderiváltjának pozitív előjele a (5.62) átrendezéséből következik. A $p$ tényező a villamos és a mechanikai szög közötti átváltást fejezi ki.

A (5.64) az energia-alapú motormodell rotorhoz kötött nyomatékösszefüggésének koenergiával felírt alakja [[57]](https://doi.org/10.1109/CDC.2014.7040330). A hivatkozott tanulmány teljesítményinvariáns transzformációt alkalmaz, ezért ott nem jelenik meg az itt használt amplitúdóinvariáns normalizáláshoz tartozó $3/2$ tényező.

Ha a rotorhoz kötött koenergia explicit szögfüggéstől mentes, a nyomaték:
$$
T_e=\frac{3}{2}p(\lambda_di_q-\lambda_qi_d).
\tag{5.65}
$$
Ez telített, kereszttelítődő, de szögfüggetlen és energetikailag konzisztens modellben is érvényes. Szögfüggő fluxustérképnél viszont általában a második koenergiatagot is meg kell tartani.

A fluxus áram szerinti integrálása a koenergiát csak egy áramfüggetlen $C(\theta_e)$ függvény erejéig határozza meg. Ennek deriváltja az áram nélküli fogazási nyomatékot is tartalmazhatja, ezért a teljes nyomatékhoz konzisztens koenergia- vagy külön nyomatéktérkép szükséges. Az energetikai konzisztencia a fluxustérkép és az interpolált deriváltak közös tulajdonsága, amelynek helyi feltételeit az 5.1.5. szakasz tárgyalja. Az 5.2.2. szakasz munkapontkeresése a (5.65) szögfüggetlen nyomatékmodelljére épül.

A mechanikai tengelyteljesítményt a csapágyveszteség, a csillapítás és a gyorsításhoz szükséges teljesítmény levonása után lehet a kapocsteljesítménnyel összevetni. A $T_e$ nyomaték általában nem azonos a tengelyen mért $T_{shaft}$ nyomatékkal.

#### Lineáris nyomatékfelbontás

Behelyettesítve a lineáris fundamentális fluxusmodellt ($\lambda_d = L_d i_d + \Psi_{PM}$, $\lambda_q = L_q i_q$), a nyomaték a klasszikus kétkomponensű alakra egyszerűsödik [[17]](https://doi.org/10.1109/TIA.1986.4504786), [[19]](https://doi.org/10.1109/TIA.2002.803013):
$$
T_e = \frac{3}{2} p \left[ \Psi_{PM} i_q + (L_d - L_q) i_d i_q \right]
\tag{5.66}
$$

A két nyomatékösszetevő:
1. **Szinkron állandómágneses nyomaték ($T_{PM} = \frac{3}{2} p \Psi_{PM} i_q$):** A forgórész permanens mágneses fluxusa és a keresztirányú állórészáram kölcsönhatásából származik. Kizárólag az $i_q$ áramkomponenstől függ, és független a forgórész anizotrópiájától.
2. **Reluktancia-nyomaték ($T_{rel} = \frac{3}{2}p(L_d-L_q)i_di_q$):** A geometriai anizotrópiához kapcsolódó tag. Az idealizált $L_d=L_q$ esetben zérus. A szokásos $L_d<L_q$, $i_d<0$ esetben az előjele az $i_q$ előjelével egyezik, tehát pozitív $i_q$ mellett pozitív, negatív $i_q$ mellett negatív nyomatékot ad. A kedvező negatív $i_d$ nagyságát az MTPA-optimum, a feszültségkorlát és a lemágnesezési korlát határozza meg.

Ez a reluktancia-elv teszi lehetővé a kormányművi IPMSM hajtásokban az MTPA munkapontok használatát, ahol a nyomaték előállításához szükséges eredő áramamplitúdó ($I_s = \sqrt{i_d^2 + i_q^2}$) minimalizálható.

#### Mechanikai forgórész-dinamika

A motortengelyre redukált mechanikai modellben az eredő nyomaték határozza meg a szöggyorsulást. A duális hajtásban az alábbi $T_e$ a két csatorna eredő elektromágneses nyomatékát jelöli. A kormánymű áttételeinek és torziós rúdjának külön dinamikáját a hajtásrendszer modellje kezeli:
$$
J \frac{d\omega_m}{dt} = T_e - T_L - B \omega_m
\tag{5.67}
$$
$$
\frac{d\theta_m}{dt} = \omega_m
\tag{5.68}
$$

ahol:
- $J$ a motor forgórészének és a motortengelyre redukált hajtáselemeknek az eredő tehetetlenségi nyomatéka [$\text{kg}\cdot\text{m}^2$].
- $B$ a csapágyazás és a motor belső viszkózus csillapítási tényezője [$\text{N}\cdot\text{m}\cdot\text{s/rad}$].
- $T_L$ a motortengelyen ébredő külső terhelőnyomaték [$\text{N}\cdot\text{m}$] (kormányműnél a fogaslécről és a kormánymechanizmusról visszaható nyomaték).
- $\theta_m$ és $\omega_m$ a motor mechanikai szögpozíciója [$\text{rad}$], illetve mechanikai szögsebessége [$\text{rad/s}$].

A mechanikai és a villamos szög közötti kapcsolat:
$$
\theta_e=p\theta_m+\theta_{e0},\qquad \omega_e=p\omega_m.
\tag{5.69}
$$
A korábbi $\theta_e=p\theta_m$ alak az egyeztetett szögorigóval, $\theta_{e0}=0$ esetén érvényes. A mechanikai egyenletben $T_L$ előjeles, a pozitív motorirányt terhelő nyomatékot jelöl. Visszafelé forgáskor a terhelés előjelét ennek megfelelően kell megadni.

---

### 5.1.5. Telítődés, veszteségek és inverter-nemidealitások

Az 5.1.3. szakasz teljes fluxusmodelljéhez itt a telítődés fizikai értelmezése, a veszteségi ág és az inverter feszültséghibája kapcsolódik. A mágneses nemlinearitások nagy áramnál különösen fontosak [[23]](https://doi.org/10.1109/TIA.2006.882646), [[24]](https://doi.org/10.1109/IAS.1998.732255). A kisfeszültségű hajtásban az inverterhiba a parancsolt feszültség jelentős hányadát is kiteheti.

#### Mágneses telítődés és a differenciális induktivitás tenzor

A telítődés az áram–fluxus kapcsolat munkapontfüggő meredekségében jelenik meg. A modell és a láncszabály levezetését az 5.1.3. szakasz (5.29), (5.34) és (5.35) összefüggései adják meg. A további fizikai értelmezéshez szükséges tömör jelölések:
$$
\boldsymbol\lambda_{dq}=\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
\tag{5.70}
$$

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf L_{dq}\dot{\mathbf i}_{dq}
+\omega_e\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
\tag{5.71}
$$

$$
\mathbf L_{dq}
=\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{5.72}
$$

A differenciális, más néven növekményi induktivitás tenzor diagonális elemei az adott tengely helyi áram–fluxus meredekségét, kereszttagjai a másik tengely áramának hatását adják meg. A telítődést ezért a munkapont körüli növekményekből, a teljes tenzorral jellemezzük.

Ha a két fluxuskapcsolódás ugyanabból a sima, konzervatív koenergiafüggvényből származik, akkor a két kereszttag egyenlő: $L_{dq}=L_{qd}$. Ez a kölcsönösség azt fejezi ki, hogy az $i_q$ áramváltozás $\lambda_d$ fluxusra gyakorolt helyi hatása megegyezik az $i_d$ áramváltozás $\lambda_q$ fluxusra gyakorolt helyi hatásával. Az egyenlőség minden rögzített rotorhelyzetnél érvényes. Mért vagy illesztett térképeknél a két becsült érték mérési zaj, eltérő interpoláció vagy illesztési hiba miatt különbözhet. Veszteséges, frekvenciafüggő mérési eredményekre a konzervatív modell kölcsönösségi feltétele nem alkalmazható automatikusan.

A munkapont körüli pozitív kisjelű energiatárolást a differenciális induktivitás tenzor pozitív definit tulajdonsága fejezi ki. Szimmetrikus $2\times2$ tenzornál ennek feltétele $L_{dd}>0$ és $L_{dd}L_{qq}-L_{dq}^2>0$. Az első a $d$-irányú helyi induktivitás pozitivitását, a második a két tengely együttes energiatárolását jellemzi. E feltételek a mágneses modell helyi tulajdonságai, míg a szabályozókör dinamikáját az 5.2.3. szakasz tárgyalja.

A tenzor álló $\alpha\beta$ koordinátarendszerbeli alakját a (5.47) összefüggés adja meg.

A dinamikus modellben szereplő differenciális induktivitást meg kell különböztetni a látszólagos, szekáns induktivitástól:
$$
L_{d,app}=\frac{\lambda_d(i_d,i_q,\theta_e)-\lambda_d(0,i_q,\theta_e)}{i_d},\qquad
L_{q,app}=\frac{\lambda_q(i_d,i_q,\theta_e)-\lambda_q(i_d,0,\theta_e)}{i_q}.
\tag{5.73}
$$
$$
L_{dd} = \frac{\partial\lambda_d}{\partial i_d}, \qquad L_{qq} = \frac{\partial\lambda_q}{\partial i_q}
\tag{5.74}
$$

A szekáns az adott tengely árammetszetén, a másik áram és a szög rögzítése mellett értelmezett átlagos meredekség. A gyakran használt $(\lambda_d-\Psi_{PM})/i_d$ és $\lambda_q/i_q$ alakokhoz további feltevés, hogy a metszetek kiinduló fluxusai rendre $\Psi_{PM}$ és zérus legyenek. Kereszttelítődésnél ez általában nem teljesül. Zérus nevezőnél a hányados nem definiált. Sima metszetnél a határérték a megfelelő lokális differenciális induktivitás. Az 5-5. ábra egy normált, hiperbolikus tangenssel leírt telítődő metszeten szemlélteti a szekáns és az érintő különbségét.

![5-5. ábra: Látszólagos és differenciális induktivitás](<abrak/figures/chapter2/fig_2_5_apparent_vs_differential_inductance.png>)

*5-5. ábra: A szekáns és az érintő geometriai értelmezése a $\Delta\lambda/\lambda_0=\tanh(i/I_0)$ elvi telítési görbén. A narancssárga szekáns meredeksége a látszólagos, a zöld érintőé a differenciális induktivitást szemlélteti. A szekáns referenciaértéke a metszet $\lambda(0)$ fluxusa, a másik tengelyáram és a villamos szög rögzítése mellett. Az induktivitás-fogalmak elméleti háttere [[15]](https://doi.org/10.1002/9781118524336).*

A differenciális induktivitás a lokális dinamikát írja le, míg a szekáns egy véges áramváltozáshoz tartozó átlagos meredekség. Az 5.2.3. szakasz előrecsatolása és erősítésütemezése ezért a differenciális tenzort használja. Ugyanez a tenzor adja az 5.1.6. szakasz nagyfrekvenciás áramválaszának modelljét.


#### Vasveszteségek modellezése

A forgás, az áramváltozás és a kapcsolási gerjesztés időben változó mágneses mezőt hozhat létre a vasmagban, hiszterézis- és örvényáram-veszteséggel. A veszteségmentes fluxusmodell ezekkel koncentrált paraméteres vasveszteségi ággal egészíthető ki. A belső mágnesező ág mellé rendelt $R_i$ ellenállás frekvencia- és munkapontfüggő [[25]](https://doi.org/10.1109/TEC.2002.808329). Az 5-6. ábra ezt a kiegészítést szemlélteti.

![5-6. ábra: Vasveszteség-ellenállással kiegészített összevont dq-vektoros helyettesítő kapcsolás](<abrak/figures/chapter2/fig_2_6_iron_loss_equivalent_circuit.png>)

*5-6. ábra: Fenomenológiai vasveszteségi ággal kiegészített, összevont $dq$-vektoros helyettesítő kapcsolás. A vektoros ágak mindkét tengely mennyiségeit képviselik. Az $R_i$ ellenállás a belső $\mathbf u_{\mu,dq}$ feszültségből veszteségi áramot képez. A kapocsáram $\mathbf i_{dq}=\mathbf i_{\mu,dq}+\mathbf i_{fe,dq}$, ahol $\mathbf i_{\mu,dq}$ a mágnesező, $\mathbf i_{fe,dq}$ a vasveszteségi áram. Az állórész-ellenálláson a kapocsáram folyik. A fluxusfüggvény áramargumentuma a mágnesező áram. A rombuszok a fluxusvektor teljes időderiváltját és az $\omega_e\mathbf J\boldsymbol\lambda_{dq}$ sebességi feszültségesést jelölik. Amplitúdóinvariáns koordinátákban a vasveszteségi teljesítmény $P_{fe}=\frac32R_i(i_{fe,d}^2+i_{fe,q}^2)\geq0$. A modell elméleti háttere [[25]](https://doi.org/10.1109/TEC.2002.808329).*

Az eddig kapocsáramot jelentő $\mathbf i_{dq}$ jelölést megtartva, a belső mágnesező áram legyen $\mathbf i_{\mu,dq}$, a vasveszteségi áram pedig $\mathbf i_{fe,dq}$:
$$
\mathbf i_{dq}=\mathbf i_{\mu,dq}+\mathbf i_{fe,dq},\qquad
\mathbf i_{fe,dq}=\frac{\mathbf u_{\mu,dq}}{R_i},\qquad
P_{fe}=\frac{3}{2}R_i\|\mathbf i_{fe,dq}\|^2.
\tag{5.75}
$$
Itt $\mathbf u_{\mu,dq}$ a vasveszteségi ág feszültsége. A kiterjesztett kapcsolásban a fluxus- és nyomatékképzéshez a mágnesező áramot kell használni. A veszteségi ág paraméterezéséhez frekvencia- és munkapontfüggő azonosítás szükséges, és a vasveszteség elhanyagolhatóságát ugyanezen üzemi feltételek alapján kell eldönteni.

#### Inverter-nemidealitások és az inverter holtidő feszültségtorzítása

A villamos motort tápláló kétszintű háromfázisú feszültséginverter (Voltage Source Inverter, VSI) teljesítményfélvezetőkből, a kisfeszültségű EPS-hajtásban MOSFET-ekből épül fel. Az egyes fázishidak felső és alsó kapcsolójának egyidejű vezetése a DC-közbensőkör rövidzárlatát (shoot-through) okozná, ami túláramhoz és hardverkárosodáshoz vezethet. Ennek megelőzésére a komplementer kapcsolási jelek közé **inverter holtidőt ($t_d$)** kell beiktatni [[26]](https://doi.org/10.1109/63.486169), [[27]](https://doi.org/10.1109/TPEL.2005.854046).

A holtidő alatt mindkét vezérelt félvezető kikapcsolt állapotban van. Folytonos, nem zérus fázisáramnál az áram szabadonfutó diódán keresztül záródik, és az áram előjele határozza meg, melyik sínhez rögzül a hídág kimenete. Az áram zérusátmenetében és a kapcsolási tranziensek alatt a parazita kapacitások is számottevők lehetnek, ezért a tisztán előjelalapú közelítés nem minden időpillanatban érvényes. A jelenséget az 5-7. ábra szemlélteti.

![5-7. ábra: Kétszintű háromfázisú inverter kapcsolási állapota és az inverter holtidő feszültségtorzítása](<abrak/figures/chapter2/fig_2_7_inverter_deadtime.png>)

*5-7. ábra: Az inverter holtidő feszültségtorzításának kialakulása. (a) A háromfázisú híd kapcsolói és szabadonfutó diódái. (b) Egy hídág kapcsolási jelei. A szürke időszakaszokban mindkét kapcsoló kikapcsolt, mert a következő kapcsoló bekapcsolása $t_d$ idővel késik. (c) A parancsolt és a tényleges hídágfeszültség a negatív DC-sínhez viszonyítva. Pozitív, az invertertől a motor felé folyó áramnál a magas feszültségszintű impulzus rövidül, negatív áramnál meghosszabbodik. A színezett terület a feszültség időintegráljának eltérését mutatja. Ennek a $T_{\mathrm{PWM}}$ periódusidővel osztott értéke az átlagolt feszültséghiba, $\Delta\bar u=-U_{DC}(t_d/T_{\mathrm{PWM}})\operatorname{sgn}(i)$. A példa folytonos fázisáramot feltételez, a dióda feszültségesését elhanyagolja. A kitöltés $D=0{,}5$, a szemléltető relatív holtidő $t_d/T_{\mathrm{PWM}}=1/16$. Az elméleti háttér [[26]](https://doi.org/10.1109/63.486169).*

A holtidő miatt a parancsolt és a tényleges feszültség nemcsak a kapcsolási pillanatokban, hanem egy teljes PWM-periódusra átlagolva is eltér. Jelölje $v_{x,cmd}$ az $x$ fázishíd parancsolt, $v_{x,out}$ pedig a tényleges átlagolt kimeneti feszültségét. Mindkettő a negatív DC-sínhez viszonyított érték. A különbségük az alábbi modellel közelíthető:
$$
\Delta v_x=v_{x,out}-v_{x,cmd}\approx
-\operatorname{sgn}(i_x)\left[d_{dt}U_{DC}+\Delta U_{\mathrm{cond}}\right],
\qquad x\in\{a,b,c\}.
\tag{5.76}
$$
A képlet tagjainak jelentése:
- $i_x$ a fázisáram, pozitív iránya az invertertől a motor felé mutat. Az $\operatorname{sgn}(i_x)$ az áram előjelét adja meg. Pozitív áramnál a tényleges feszültség kisebb a parancsoltnál, ezért $\Delta v_x<0$. Negatív áramnál a hiba előjele megfordul.
- $d_{dt}U_{DC}$ a holtidőhöz rendelt feszültséghiba nagysága. A $d_{dt}$ dimenziótlan tényező, $U_{DC}$ a közbensőköri feszültség.
- $\Delta U_{\mathrm{cond}}$ a külön modellezett vezetési feszültségesés nagysága. Ide csak az a rész kerülhet, amelyet az effektív $R_s$ még nem tartalmaz. Ellenkező esetben ugyanazt a MOSFET- vagy kontaktusveszteséget kétszer venné figyelembe a modell.

Az ábra egyszerűsített esetében $d_{dt}=t_d/T_{\mathrm{PWM}}$, vagyis a holtidő és a PWM-periódusidő aránya. Egy tényleges modulációban a kapcsolási élek száma és időzítése is befolyásolja az átlagolt hibát, ezért a modellben effektív tényező szerepel. A feszültséghiba szabályozási kompenzációját és a vizsgált hajtás kitöltéskorrekciós beállítását az 5.2.4. szakasz tárgyalja.

A (5.76) hídágfeszültség-hibája még nem azonos a motor tekercsére jutó feszültség hibájával. A tekercsfeszültség ugyanis a hídág kimenete és a motor csillagpontja között értelmezett. Szigetelt csillagpontnál a mindhárom hídágban azonos hibakomponens a csillagpont potenciálját tolja el, de a fázisok közötti feszültségeket nem változtatja meg. Ez a közös módusú rész a három hídághiba átlaga. A fázis–csillagpont feszültség hibájához ezt le kell vonni:
$$
\Delta u_x=\Delta v_x-\frac{\Delta v_a+\Delta v_b+\Delta v_c}{3}.
\tag{5.77}
$$
A szinuszos fázisáram előjele ugrásszerűen változik. Az erre épülő feszültséghiba ezért felharmonikusokat is tartalmaz. Szimmetrikus háromfázisú áramoknál többek között 5. és 7. rendű összetevő jelenik meg. Az 5. rendű az alapmezővel ellentétes, a 7. rendű azzal azonos irányban forgó összetevő. Az alapmezővel együtt forgó $dq$ rendszerből nézve mindkettő az alapfrekvencia hatszorosával változó hullámosságot okoz.

Ugyanakkora inverterhiba a kis parancsolt feszültség nagyobb hányadát teszi ki. Ebben a tartományban különösen pontatlan lehet a parancsolt feszültséget a tényleges motorfeszültséggel azonosítani. A paraméterazonosításhoz és a szenzor nélküli becsléshez ezért az inverterhibával korrigált, ténylegesen alkalmazott feszültség modellje szükséges.

---

### 5.1.6. Nagyfrekvenciás kisjelű motormodell

A nagyfrekvenciás kisjelű motormodell a munkapont körüli kis amplitúdójú, gyors feszültség- és áramváltozások kapcsolatát írja le. Ez adja a **nagyfrekvenciás feszültséginjektáláson (High-Frequency Injection, HFI)** alapuló helyzetbecslés motoroldali modellalapját, amely különösen kis sebességen fontos, amikor a sebességi indukált feszültségből nyerhető információ elégtelen [[20]](https://doi.org/10.1109/28.703973). A továbbiakban a kisjelű áramválasz levezetése és a közelítés érvényességi feltételei következnek.

#### A nagyfrekvenciás áramválasz levezetése

A feszültség és az áram fundamentális munkaponti összetevőre ($0$ index) és kis amplitúdójú nagyfrekvenciás (HF) összetevőre ($h$ index) bontható:
$$
\mathbf u_{\alpha\beta} = \mathbf u_{\alpha\beta,0} + \mathbf u_{\alpha\beta,h}, \qquad \mathbf i_{\alpha\beta} = \mathbf i_{\alpha\beta,0} + \mathbf i_{\alpha\beta,h}
\tag{5.78}
$$

A munkapont körüli elsőrendű fluxusváltozás, a rotor nagyfrekvenciás szögváltozását elhanyagolva:
$$
\boldsymbol\lambda_{\alpha\beta,h}\approx
\mathbf L_{\alpha\beta,0}\mathbf i_{\alpha\beta,h},\qquad
\mathbf L_{\alpha\beta,0}=\mathbf L_{\alpha\beta}(\mathbf i_{dq,0},\theta_e).
\tag{5.79}
$$
A fluxusváltozás időderiváltját a feszültségegyenletbe helyettesítve és az alaptrajektóriát kivonva, a veszteséget skaláris effektív $R_{s,hf}$ ellenállással közelítve:
$$
\mathbf u_{\alpha\beta,h}\approx
R_{s,hf}\mathbf i_{\alpha\beta,h}+
\mathbf L_{\alpha\beta,0}\dot{\mathbf i}_{\alpha\beta,h}
+\dot{\mathbf L}_{\alpha\beta,0}\mathbf i_{\alpha\beta,h}.
\tag{5.80}
$$
A $\dot{\mathbf L}_{\alpha\beta,0}$ tag a munkapont változásával módosuló tenzor hatását írja le. Ha egy gerjesztési szegmens alatt a munkapont közel állandó, ez a tag elhanyagolható:
$$
\mathbf u_{\alpha\beta,h}\approx R_{s,hf}\mathbf i_{\alpha\beta,h}
+\mathbf L_{\alpha\beta,0}\dot{\mathbf i}_{\alpha\beta,h}.
\tag{5.81}
$$
Ez kis amplitúdójú, a munkapont- és szögváltozásnál gyorsabb gerjesztésre érvényes linearizált közelítés.

A hordozó szögfrekvenciája $\omega_h=2\pi f_h$. Szimmetrikus, pozitív definit tenzornál az ohmos tag elhanyagolásához a legkisebb sajátinduktivitást kell figyelembe venni:
$$
\omega_h\gg|\omega_e|,\qquad
\omega_h\lambda_{\min}(\mathbf L_{\alpha\beta,0})\gg R_{s,hf}.
\tag{5.82}
$$
Itt $\lambda_{\min}(\mathbf L)$ a legkisebb sajátérték jelölése, a fluxuskapcsolódástól megkülönböztetve. Az $\omega_h\lambda_{\min}(\mathbf L)$ szorzat a legkisebb induktív reaktancia, amelynek az adott frekvencián értelmezett $R_{s,hf}$ effektív ellenállásnál jóval nagyobbnak kell lennie. A munkapont és a tenzor csak kis mértékben változhat egy gerjesztési szegmens alatt. A hordozófrekvenciát a mintavétel, a PWM időzítése és a mérőlánc sávszélessége is korlátozza.

Ha ezek a feltételek teljesülnek, az effektív ohmos feszültség és a munkapontváltozás hatása elhanyagolható ($R_{s,hf}\mathbf i_{\alpha\beta,h}\approx\mathbf 0$), és az induktív közelítés:
$$
\mathbf u_{\alpha\beta,h} \approx \mathbf L_{\alpha\beta}(\mathbf i_{dq,0}, \theta_e) \frac{d\mathbf i_{\alpha\beta,h}}{dt}
\tag{5.83}
$$

Egy rövid, közel állandó feszültségű $T_h$ gerjesztési szegmens alatt:
$$
\Delta\mathbf i_{\alpha\beta,h}\approx
\mathbf L_{\alpha\beta,0}^{-1}\int_t^{t+T_h}\mathbf u_{\alpha\beta,h}(\tau)\,d\tau
\approx T_h\mathbf L_{\alpha\beta,0}^{-1}\mathbf u_{\alpha\beta,h}.
\tag{5.84}
$$
A $T_h$ az egyes gerjesztési szegmensek időtartamát jelöli. Ezt a teljes hordozóperiódustól meg kell különböztetni: zérus középértékű feszültség teljes periódusra vett integrálja ugyanis zérus. A mintavétellel meghatározott áramnövekményt az ugyanazon szegmens alatt ténylegesen kialakuló, PWM utáni feszültséghez kell rendelni.

A (5.84) alapján a teljes inverz differenciális induktivitás tenzorral előre jelezhető a nagyfrekvenciás áramválasz.

#### A kisjelű modell koordinátarendszerei

Anizotrópia esetén a (5.84) tenzora az áramválasz irányát és nagyságát a rotorhelyzettől függően módosítja. A modell koordinátáinak megadásakor az állórészi $\alpha\beta$, a valós $dq$ és egy becsült rotorhelyzethez rendelt referenciarendszert kell megkülönböztetni. Geometriai viszonyukat az 5-8. ábra mutatja.

![5-8. ábra: Becsült és valós dq tengelyek viszonya](<abrak/figures/chapter2/fig_2_8_estimated_axes.png>)

*5-8. ábra: Az állórészi $\alpha\beta$ tengelyek (szürke), a valós $dq$ tengelyek (kék) és a becsült tengelyek (narancssárga) elvi geometriai viszonya. A szöghiba konvenciója $\tilde\theta_e=\theta_e-\hat\theta_e$. A pozitív q-tengely a d-tengelyhez képest $+90^\circ$ villamos szögben helyezkedik el. A becsült rendszerben ugyanazon áramvektor koordinátái $\mathbf i_{\hat d\hat q}=\mathbf P(\tilde\theta_e)\mathbf i_{dq}$, azaz $i_{\hat d}=i_d\cos\tilde\theta_e-i_q\sin\tilde\theta_e$ és $i_{\hat q}=i_d\sin\tilde\theta_e+i_q\cos\tilde\theta_e$. A megrajzolt $\theta_e=36^\circ,\ \hat\theta_e=18^\circ,\ \tilde\theta_e=+18^\circ$ villamos szögek szemléltető példát jelentenek.*

Ugyanazon áramvektor becsült koordinátái $\mathbf i_{\hat d\hat q}=\mathbf P^T(\hat\theta_e)\mathbf P(\theta_e)\mathbf i_{dq}=\mathbf P(\tilde\theta_e)\mathbf i_{dq}$. Ez a megadott szöghiba-konvencióhoz tartozó forgatás.

A szimmetrikus differenciális tenzor nem zérus $L_{dq}=L_{qd}$ kereszttagjai a mágneses főtengelyeket elfordíthatják a geometriai tengelyektől [[23]](https://doi.org/10.1109/TIA.2006.882646). A kisjelű áramválasz modelljében ezért a két diagonális induktivitás mellett a kereszttagokat is tartalmazó teljes munkapontfüggő tenzort kell megtartani.

#### A közelítés fizikai korlátai

A modellben szereplő effektív ellenállás és induktivitás frekvenciafüggő lehet. Az áramkiszorítás, a közelségi hatás és az örvényáramok miatt eltérhetnek az egyenáramú ellenállástól, illetve a kvázistatikus fluxustérkép deriváltjától [[30]](https://doi.org/10.1109/TEC.2005.847991), [[31]](https://doi.org/10.1109/TIA.2008.921380). A vezetékek és a motor parazita elemei kapcsolási lengéseket is okozhatnak, amelyeket a tisztán induktív modell nem ír le [[32]](https://doi.org/10.1109/TIA.2002.802920).

Az inverter-nemlinearitás és a mintavételi időzítés a modell bemeneti feszültségének és a hozzá tartozó áramnövekménynek a meghatározását befolyásolja [[33]](https://doi.org/10.1109/TIA.2005.844411). A kisjelű modell alkalmazási tartományát így a gerjesztési frekvencia, az árammunkapont és a mérőlánc dinamikája együtt határozza meg.

A motormodell helyzetbecslési felhasználása a szenzor nélküli eljárásokat tárgyaló fejezetekhez tartozik. A következő, 5.2. alfejezet a (5.65) nyomatékmodellből árammunkapontot választ, a (5.36) feszültségegyenletből pedig az áramreferencia követéséhez szükséges feszültséget képezi. A differenciális tenzor, az inverterhiba és a (5.67) mechanikai egyenlet rendre az áramhurok hangolásához, a feszültségkompenzációhoz és az aktív terhelés szabályozásához kapcsolódik.

---

### Hivatkozott szakirodalom az 5.1. alfejezethez

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff, and S. Pekarek, [*"Analysis of Electric Machinery and Drive Systems,"*](https://doi.org/10.1002/9781118524336) 3rd ed., Hoboken, NJ: IEEE Press / Wiley, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul, [*"Control of Electric Machine Drive Systems,"*](https://doi.org/10.1002/9780470876541) Hoboken, NJ: IEEE Press / Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman, and T. W. Neumann, [*"Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives,"*](https://doi.org/10.1109/TIA.1986.4504786) IEEE Transactions on Industry Applications, vol. IA-22, no. 4, pp. 738–747, Jul./Aug. 1986, doi: [10.1109/TIA.1986.4504786](https://doi.org/10.1109/TIA.1986.4504786).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa, and K. Taniguchi, [*"Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity,"*](https://doi.org/10.1109/28.60058) IEEE Transactions on Industry Applications, vol. 26, no. 5, pp. 866–871, Sep./Oct. 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong and N. Ertugrul, [*"Field-weakening performance of interior permanent-magnet motors,"*](https://doi.org/10.1109/TIA.2002.803013) IEEE Transactions on Industry Applications, vol. 38, no. 5, pp. 1251–1258, Sep./Oct. 2002, doi: [10.1109/TIA.2002.803013](https://doi.org/10.1109/TIA.2002.803013).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley and R. D. Lorenz, [*"Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds,"*](https://doi.org/10.1109/28.703973) IEEE Transactions on Industry Applications, vol. 34, no. 4, pp. 784–789, Jul./Aug. 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[21]](https://doi.org/10.1109/TPEL.2008.2002394)** I. Boldea, M. C. Paicu, and G.-D. Andreescu, [*"Active Flux Concept for Motion-Sensorless Unified AC Drives,"*](https://doi.org/10.1109/TPEL.2008.2002394) IEEE Transactions on Power Electronics, vol. 23, no. 5, pp. 2612–2618, Sep. 2008, doi: [10.1109/TPEL.2008.2002394](https://doi.org/10.1109/TPEL.2008.2002394).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki, and S. Okuma, [*"An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors,"*](https://doi.org/10.1109/TIE.2003.809391) IEEE Transactions on Industrial Electronics, vol. 50, no. 2, pp. 288–295, Apr. 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli, and A. Vagati, [*"Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control,"*](https://doi.org/10.1109/TIA.2006.882646) IEEE Transactions on Industry Applications, vol. 42, no. 6, pp. 1516–1522, Nov./Dec. 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[24]](https://doi.org/10.1109/IAS.1998.732255)** N. Bianchi and S. Bolognani, [*"Magnetic models of saturated interior permanent magnet motors based on finite element analysis,"*](https://doi.org/10.1109/IAS.1998.732255) in Conference Record of the 1998 IEEE Industry Applications Conference (IAS), St. Louis, MO, USA, vol. 1, pp. 27–34, 1998, doi: [10.1109/IAS.1998.732255](https://doi.org/10.1109/IAS.1998.732255).
* **[[25]](https://doi.org/10.1109/TEC.2002.808329)** N. Urasaki, T. Senjyu, and K. Uezato, [*"A novel calculation method for iron loss resistance suitable in modeling permanent-magnet synchronous motors,"*](https://doi.org/10.1109/TEC.2002.808329) IEEE Transactions on Energy Conversion, vol. 18, no. 1, pp. 41–47, Mar. 2003, doi: [10.1109/TEC.2002.808329](https://doi.org/10.1109/TEC.2002.808329).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi and S.-K. Sul, [*"Inverter output voltage synthesis using novel dead time compensation,"*](https://doi.org/10.1109/63.486169) IEEE Transactions on Power Electronics, vol. 11, no. 2, pp. 221–227, Mar. 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[27]](https://doi.org/10.1109/TPEL.2005.854046)** N. Urasaki, T. Senjyu, K. Uezato, and T. Funabashi, [*"An Adaptive Dead-Time Compensation Strategy for Voltage Source Inverter Fed Motor Drives,"*](https://doi.org/10.1109/TPEL.2005.854046) IEEE Transactions on Power Electronics, vol. 20, no. 5, pp. 1150–1160, Sep. 2005, doi: [10.1109/TPEL.2005.854046](https://doi.org/10.1109/TPEL.2005.854046).
* **[[30]](https://doi.org/10.1109/TEC.2005.847991)** N. Bianchi, S. Bolognani, and F. Luise, [*"Analysis and Design of a PM Brushless Motor for High-Speed Operations,"*](https://doi.org/10.1109/TEC.2005.847991) IEEE Transactions on Energy Conversion, vol. 20, no. 3, pp. 629–637, Sep. 2005, doi: [10.1109/TEC.2005.847991](https://doi.org/10.1109/TEC.2005.847991).
* **[[31]](https://doi.org/10.1109/TIA.2008.921380)** F. Briz, M. W. Degner, J. M. Guerrero, and A. B. Diez, [*"Temperature Estimation in Inverter-Fed Machines Using High-Frequency Carrier Signal Injection,"*](https://doi.org/10.1109/TIA.2008.921380) IEEE Transactions on Industry Applications, vol. 44, no. 3, pp. 799–808, May/Jun. 2008, doi: [10.1109/TIA.2008.921380](https://doi.org/10.1109/TIA.2008.921380).
* **[[32]](https://doi.org/10.1109/TIA.2002.802920)** A. F. Moreira, T. A. Lipo, G. Venkataramanan, and S. Bernet, [*"High-frequency modeling for cable and induction motor overvoltage studies in long cable drives,"*](https://doi.org/10.1109/TIA.2002.802920) IEEE Transactions on Industry Applications, vol. 38, no. 5, pp. 1297–1306, Sep./Oct. 2002, doi: [10.1109/TIA.2002.802920](https://doi.org/10.1109/TIA.2002.802920).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón, and R. D. Lorenz, [*"Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods,"*](https://doi.org/10.1109/TIA.2005.844411) IEEE Transactions on Industry Applications, vol. 41, no. 2, pp. 618–626, Mar./Apr. 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[56]](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013/resources/mit6_685f13_chapter1/)** J. L. Kirtley, Jr., [*"6.685 Electric Machines: Class Notes 1 — Electromagnetic Forces,"*](https://ocw.mit.edu/courses/6-685-electric-machines-fall-2013/resources/mit6_685f13_chapter1/) Massachusetts Institute of Technology, 2003. A koenergia és a szinkrongép energetikai levezetése: 3.1.3–3.2. szakasz, pp. 8–9. A jegyzet az MIT OpenCourseWare 2013-as kurzusanyagában érhető el.
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin, and P. Rouchon, [*"Energy-based modeling of electric motors,"*](https://doi.org/10.1109/CDC.2014.7040330) in 53rd IEEE Conference on Decision and Control, 2014, pp. 6009–6016, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330). A rotorhoz kötött nyomatékmodell: II.E. szakasz, (23) egyenlet. A [nyílt kézirat](https://arxiv.org/abs/1403.6641) 3. oldalán található.
