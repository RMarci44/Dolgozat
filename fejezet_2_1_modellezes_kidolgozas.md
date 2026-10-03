# 2. IPMSM motor modellezése és mezőorientált szabályozása (FOC)

> **Szerkesztői megjegyzés a fejezetszámozáshoz:**  
> A diplomamunka moduláris kidolgozási folyamatában a jelen önálló fejezet a 2. fejezeti számozást viseli (*IPMSM motor modellezése és mezőorientált szabályozása*). A végleges diplomamunka Word dokumentumában (`Dolgozat/C9BUSV_diplomamunka.docx`) a teljes szakdolgozati struktúra hierarchiájának megfelelően – a részletes bevezető és járműipari követelményrendszeri fejezetek után – ez a tartalom az **5. fejezetben** (*5. IPMSM motor modellezése és mezőorientált szabályozása*), illetve annak **5.1. alfejezetében** (*5.1. IPMSM motorok modellezése*) kap helyet. A belső alfejezetek, az állapotegyenletek és az ábrák hierarchiája 1:1 arányban megfeleltethető a két számozás között.

A korszerű járműipari elektromechanikus beavatkozók, különösen a nagyteljesítményű villamos szervokormányok (Electric Power Steering, EPS) szabályozástechnikájának alapját a belső állandómágneses szinkronmotorok (Interior Permanent Magnet Synchronous Motor, IPMSM) nagy pontosságú matematikai leírása és mezőorientált szabályozása (Field-Oriented Control, FOC) alkotja. A kormányművi alkalmazás sajátos, szigorú kompromisszumot kényszerít a hajtásra: a szűk motortéri beépítési térfogatban extrém fázisáramok mellett kell nagy fajlagos nyomatékot és dinamikát garantálni, miközben a kormánykeréken érezhető nyomatékhullámosságot és az akusztikus zajt a legkisebb szintre kell szorítani.

A jelen 2. fejezet célja az IPMSM hajtás teljes körű elméleti modelljének és szabályozási struktúrájának részletes kidolgozása. A tárgyalás első fele (2.1. alfejezet) a villamos gép fizikai felépítésétől kiindulva levezeti a háromfázisú és a transzformált koordinátarendszerbeli állapotegyenleteket, az elektromágneses nyomatékképzés összefüggéseit, valamint a valós motorban fellépő nemlinearitásokat – kiemelten kezelve a differenciális induktivitás tenzort és a kis sebességű helyzetbecslés alapját képező nagyfrekvenciás (HF) kisjelű modellt. A fejezet második fele (2.2. alfejezet) erre az elméleti fundamentumra építve mutatja be a mezőorientált áram- és sebességszabályozási hurkok felépítését, az optimális nyomatékképzést (MTPA) és a mezőgyengítési stratégiát.

---

## 2.1. IPMSM motorok modellezése

Ebben az alfejezetben az állandómágneses szinkronmotorok közül a belső állandómágneses szinkronmotor matematikai modelljét vezetjük le hierarchikus felépítésben. A tárgyalás a rotor fizikai anizotrópiájából és a mágneses reluktancia elvéből indul ki, majd a természetes háromfázisú $abc$ leíráson, valamint a Clarke- és Park-transzformációkon keresztül jut el a szinkron forgó $dq$ koordinátarendszerbeli feszültségegyenletekhez és a rotor mechanikai mozgásegyenletéhez.

A levezetés során különös hangsúlyt kap a modell érvényességi határainak vizsgálata. A szabályozástervezésben hagyományosan alkalmazott konstans paraméteres, lineáris $dq$ modell mellett bemutatjuk a vasmag mágneses telítődését, a tengelyek közötti kereszttelítődést (cross-saturation) leíró teljes $2 \times 2$-es differenciális induktivitás tenzort, a vasveszteségeket, valamint az inverter kapcsolási holtidejének feszültségtorzító hatását. Végezetül kidolgozzuk azt a kisjelű nagyfrekvenciás motor modellt, amely a rotorpozíció-érzékelő nélküli (sensorless) állapotbecslés matematikai alapját képezi álló helyzetben és alacsony fordulatszámokon.

### Modellfeltevések és jelölésrendszer

A villamos gépek analitikai modellezése során elkerülhetetlen bizonyos idealizációk alkalmazása. A tárgyalás áttekinthetősége és a későbbi fejezetekkel való szerves összhang érdekében a modellfeltevéseket két szintre bontjuk:

1. **Fundamentális alapmodell feltevései és matematikai redukciója (2.1.2–2.1.4. szakaszok):**
   - Az állórész tekercselése szimmetrikus, háromfázisú, csillagkapcsolású, szigetelt csillagponttal, így zérussorrendű áram nem alakulhat ki: $i_a + i_b + i_c = 0 \implies i_0 = 0$.
   - A légrésbeli mágneses indukció eloszlása a kerület mentén szinuszos fundamentális hullámmal közelíthető; a térbeli felharmonikusok és horonyhatások az alapmodellben elhanyagolhatók:
     $$\boldsymbol\lambda_{PM,abc}(\theta_e) = \Psi_{PM} \begin{bmatrix} \cos(\theta_e) \\ \cos\left(\theta_e - \frac{2\pi}{3}\right) \\ \cos\left(\theta_e + \frac{2\pi}{3}\right) \end{bmatrix} + \sum_{n \in \{5, 7, 11, \dots\}} \boldsymbol\lambda_{PM,n}(\theta_e) \approx \boldsymbol\lambda_{PM,abc}^{(1)}(\theta_e)$$
     amely a forgó $dq$ koordinátarendszerben azt eredményezi, hogy a mágneses fluxus időbeli változása kizárólag a forgásból származik, azaz $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} = \mathbf 0$.  
     *Fontos megjegyzés:* A térbeli fluxus felharmonikusok elhanyagolása az analitikus alapmodell felírásához szükséges feltétel, azonban a valós motorban a forgórész-geometria és az állórész hornyolása 6. rendű nyomatéklüktetést és pozícióbecslési szöghibát gerjeszt. Emiatt a dolgozat 3. fejezetében (Autotune) és 5. fejezetében (Full Flux-LUT) a $h \in \{1, 2, 4, 6\}$ harmonikus rendeket explicit azonosítjuk és kompenzáljuk.
   - A mágneses kör telítetlen és hiszterézismentes, azaz a fázisinduktivitások függetlenek a pillanatnyi áramok amplitúdójától:
     $$\frac{\partial \mathbf L_{abc}}{\partial \mathbf i_{abc}} = \mathbf 0 \implies \mathbf L_{abc}(\mathbf i_{abc}, \theta_e) \equiv \mathbf L_{abc}(\theta_e)$$
   - A tengelyek közötti kölcsönös telítődés (kereszttelítődés) az alapmodellben elhanyagolható: $L_{dq} = L_{qd} = 0$. Ezen feltevések mellett a rotorhoz rögzített fluxuskapcsolódások az általános $\boldsymbol\lambda_{dq}(\mathbf i_{dq}, \theta_e)$ állapotfüggvényből az ismert lineáris szuperpozícióra egyszerűsödnek:
     $$\lambda_d = L_d i_d + \Psi_{PM}, \qquad \lambda_q = L_q i_q$$
   - A vasmag örvényáram- és hiszterézis-veszteségei, valamint a félvezetők feszültségesései és kapcsolási holtideje első közelítésben elhanyagolhatók.

2. **Kiterjesztett és nagyfrekvenciás modell feltevései (2.1.5–2.1.6. szakaszok):**
   - Figyelembe vesszük a vasmag nemlineáris mágnesezési karakterisztikáját és a tengelyek közötti kölcsönös telítődést, amelyet a munkapontfüggő differenciális induktivitás tenzor $\mathbf L_{dq}(\mathbf i_{dq}, \theta_e)$ ír le.
   - A nagyfrekvenciás kisjelű viselkedés vizsgálatakor a fundamentális összetevőkre kis amplitúdójú hordozófeszültséget szuperponálunk, ahol a nagyfrekvenciás reaktancia dominál az ohmos feszültségeséssel szemben ($\omega_h L_{diff} \gg R_s$).
   - A valós inverter feszültségképzési hibáját a kapcsolási holtidő átlagolt ellenfeszültség-modelljével vesszük figyelembe.

A dolgozatban alkalmazott egységes matematikai jelölésrendszert a 2-1. táblázat foglalja össze. A tenzoriális és vektoriális mennyiségeket félkövér álló betűtípussal ($\mathbf u, \mathbf i, \mathbf L$), míg a skaláris paramétereket és változókat dőlt betűvel ($R_s, \theta_e, \omega_e$) jelöljük.

*2-1. táblázat: A fejezetben alkalmazott jelölésrendszer és fizikai mennyiségek.*

| Jelölés | Megnevezés | Mértékegység |
| :--- | :--- | :---: |
| $\mathbf u_{abc}, \mathbf i_{abc}$ | Háromfázisú feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\mathbf u_{\alpha\beta}, \mathbf i_{\alpha\beta}$ | Állórészhez rögzített ortogonális feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\mathbf u_{dq}, \mathbf i_{dq}$ | Rotorhoz rögzített forgó koordinátarendszerbeli feszültség- és áramvektor | $\text{V}, \text{A}$ |
| $\boldsymbol\lambda_{\alpha\beta}, \boldsymbol\lambda_{dq}$ | Állórészi, illetve forgórészi fluxuskapcsolódás-vektor | $\text{Wb}$ (vagy $\text{V}\cdot\text{s}$) |
| $\Psi_{PM}$ (vagy $\Psi_f$) | Permanens mágnesek által létesített fluxuskapcsolódás | $\text{Wb}$ |
| $\theta_m, \theta_e$ | Mechanikai, illetve villamos rotorpozíció ($\theta_e = p\theta_m$) | $\text{rad}$ |
| $\omega_m, \omega_e$ | Mechanikai, illetve villamos szögsebesség ($\omega_e = p\omega_m$) | $\text{rad/s}$ |
| $p$ | Póluspárok száma ($p = 4$) | $-$ |
| $R_s$ | Állórész-ellenállás | $\Omega$ |
| $L_d, L_q$ | Hossz- és keresztirányú szinkron látszólagos induktivitások | $\text{H}$ |
| $\mathbf L_{dq}, \mathbf L_{\alpha\beta}$ | Differenciális induktivitás tenzor $dq$, illetve $\alpha\beta$ koordinátákban | $\text{H}$ |
| $L_{dd}, L_{qq}$ | Főtengelyirányú differenciális öninduktivitások | $\text{H}$ |
| $L_{dq}, L_{qd}$ | Tengelyek közötti differenciális kölcsönös induktivitások (kereszttelítődés) | $\text{H}$ |
| $T_e, T_L$ | Elektromágneses belső nyomaték, illetve külső terhelőnyomaték | $\text{N}\cdot\text{m}$ |
| $J, B$ | Redukált forgórész-tehetetlenségi nyomaték, illetve viszkózus csillapítás | $\text{kg}\cdot\text{m}^2, \text{N}\cdot\text{m}\cdot\text{s/rad}$ |
| $\mathbf P(\theta_e), \mathbf J$ | Park-féle forgató mátrix, illetve ortogonális $90^\circ$-os forgató operátor | $-$ |

---

### 2.1.1. Fizikai felépítés, szaliencia és reluktancia-elv

A szinkrongépek elektromechanikai viselkedését, mezőorientált szabályozhatóságát és reluktancia-tulajdonságait alapvetően a forgórész geometriai és mágneses kialakítása határozza meg [[15]](https://doi.org/10.1002/9781118524336), [[16]](https://doi.org/10.1002/9780470876541). A permanens mágnesek elrendezése alapján a szinkron motorok két fundamentális csoportra oszthatók:
1. **Felületi mágneses szinkronmotorok (Surface Permanent Magnet Synchronous Motor, SPMSM):** A permanens mágneseket a hengeres forgórész külső palástjára rögzítik ragasztással vagy nemmágneses kötőréteggel (pl. szénszálas bandázzsal). Mivel a ritkaföldfém mágnesek (NdFeB) relatív mágneses permeabilitása közel megegyezik a levegőével ($\mu_{r,mag} \approx 1{,}05$), a mágnesek a mágneses kör szempontjából járulékos légrésként viselkednek. Ennek következtében a tényleges mágneses légrés vastagsága a forgórész kerülete mentén geometriailag állandó, így a motor mágneses szempontból izotróp: a hosszirányú ($d$) és keresztirányú ($q$) tengely mentén mérhető reluktancia azonos, az induktivitások megegyeznek ($L_d \approx L_q$).
2. **Belső állandómágneses szinkronmotorok (Interior Permanent Magnet Synchronous Motor, IPMSM):** A mágnesek a forgórész ferromágneses lemezcsomagjának belsejében, előre kialakított hornyokban helyezkednek el. Ez a topológia mechanikai és elektromágneses szempontból is gyökeresen megváltoztatja a gép karakterisztikáját [[17]](https://doi.org/10.1109/TIA.1986.4504786).

A két kialakítás fizikai struktúráját és mágneses fluxusvonalait a 2-1. ábra szemlélteti.

![2-1. ábra: Háromfázisú IPMSM rendszer fizikai felépítése és mágneses elrendezése](../outputs/figures/chapter2/fig_2_1_ipmsm_structure.png)

*2-1. ábra: Háromfázisú IPMSM rendszer fizikai felépítése és mágneses elrendezése: (a) felületi mágneses (SPMSM) izotróp forgórész geometriailag egyenletes légréssel; (b) belső állandómágneses (IPMSM) anizotróp forgórész V-alakú mágneselrendezéssel és a kialakuló d- és q-tengelyű fluxusutakkal [[17]](https://doi.org/10.1109/TIA.1986.4504786).*

Mechanikai szempontból az IPMSM elrendezés kimagasló szerkezeti integritást nyújt: a mágneseket a forgórész vasmagja mechanikailag körülfogja és megtámasztja, megvédve azokat a nagy fordulatszámú üzem során fellépő centrifugális erők károsító hatásaitól. Emellett a mágnesek nem érintkeznek közvetlenül a légréssel, ami javítja a korrózióvédelmet és a termikus stabilitást.

Elektromágneses szempontból a belső elrendezés közvetlen következménye a **mágneses anizotrópia**, azaz a **szaliencia (saliency)** megjelenése. A szinkrongépek leírásában alkalmazott $dq$ koordinátarendszer konvenciója szerint:
- A **hosszirányú tengely ($d$-tengely)** a forgórész permanens mágnesei által keltett mágneses mező észak-déli polaritásának irányával esik egybe. Ebben az irányban a mágneses fluxusnak át kell haladnia a beágyazott mágnesek vastagságán, amely a vákuumhoz közeli permeabilitása miatt nagy mágneses ellenállást ($\mathcal R_d$) képvisel.
- A **keresztirányú tengely ($q$-tengely)** a $d$-tengelyre villamosan merőleges ($90^\circ$-kal elforgatott) irány. Ebben az irányban a fluxus döntően a pólusok közötti, kiváló vezetőképességű ferromágneses vasutakon (vaslemezeken) keresztül záródik, így a mágneses ellenállás lényegesen kisebb ($\mathcal R_q \ll \mathcal R_d$).

Mivel az induktivitás fordítottan arányos a mágneses kör reluktanciájával ($L \propto 1 / \mathcal R$), az IPMSM gépeknél a keresztirányú induktivitás szignifikánsan meghaladja a hosszirányút:
$$L_q > L_d$$

A mágneses aszimmetria számszerű jellemzésére a **szalienciaarányt** vezetjük be:
$$\xi = \frac{L_q}{L_d} > 1$$

Korszerű járműipari kormányművi IPMSM motoroknál a szalienciaarány geometriai kialakítástól függően tipikusan az $\xi \approx 1{,}3 - 2{,}5$ tartományba esik [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/28.739016). A mágneselrendezés lehet egyszerű tangenciális (lapos), egyrétegű V-alakú, többrétegű V-alakú, vagy küllős (spoke) elrendezésű. A fluxusgátak (flux barriers) számának és geometriájának finomhangolásával a motortervezők célzottan képesek befolyásolni a szalienciaarányt és a telítődési határokat.

A szaliencia létezésének két fundamentális műszaki következménye van a hajtás működésére:
1. **Reluktancia-nyomaték képződése:** Az elektromágneses nyomaték nem pusztán a permanens mágneses mező és a fázisáramok Lorentz-kölcsönhatásából (szinkron nyomaték) származik, hanem a forgórész mágneses anizotrópiája miatt minimális energiájú helyzetbe igyekvő reluktancia-hatásból is. Megfelelően megválasztott, negatív $d$-tengelyű áramkomponens ($i_d < 0$) injektálásával a reluktancia-nyomaték pozitív előjellel adódik hozzá a permanens mágneses nyomatékhoz, ami jelentős nyomatéktöbbletet biztosít azonos áramfelvétel mellett (MTPA üzem).
2. **Szenzor nélküli állapotbecsülhetőség kis sebességeken:** Mivel az állórész felől mérhető nagyfrekvenciás impedancia a rotor szöghelyzetével szorosan összefüggve periodikusan változik ($L_q \neq L_d$), a gép mágneses szalienciája lehetővé teszi a forgórész szöghelyzetének nagyfrekvenciás feszültséginjektálással (HFI) történő rekonstruálását nulla fordulatszámon és álló helyzetben is [[20]](https://doi.org/10.1109/28.703973).

#### A kutatásban vizsgált járműipari EPS IPMSM motor fizikai felépítése és konstrukciós sajátosságai

A jelen fejezetben bemutatott elméleti modell és a dolgozat későbbi részeiben alkalmazott szabályozási, illetve állapotbecslési eljárások kísérleti bázisát egy kifejezetten elektromechanikus szervokormányzási (EPS) követelményekre tervezett, nagy teljesítménysűrűségű belső állandómágneses szinkronmotor (IPMSM) képezi. A villamos gép valós 2D keresztmetszetét, lemezelt mágneses körét és mechanikai szerkezetét a 2-1b. ábra szemlélteti.

![2-1b. ábra: A kutatásban vizsgált járműipari EPS IPMSM motor valós 2D keresztmetszete és szerkezeti felépítése](../outputs/figures/chapter2/fig_2_1b_eps_motor_cross_section.png)

*2-1b. ábra: A kutatásban vizsgált járműipari EPS IPMSM motor valós 2D keresztmetszete és szerkezeti felépítése: 12-hornyos állórész fogankénti koncentrált tekercseléssel (FSCW, q = 1/2), 8-pólusú (p = 4) forgórész pólusonként egy-egy beágyazott tangenciális síkmágnessel (NdFeB) és a végeken kialakított fluxusgátakkal, a forgórész-tehetetlenséget csökkentő belső könnyítő furatokkal és küllőkkel, valamint a külső és belső geometriai határok milliméteres skálázásával.*

A 2-1b. ábrán bemutatott motor elektromechanikai kialakítása több kulcsfontosságú konstrukciós sajátosságot egyesít:

1. **Horony- és pólusszám megválasztása ($Q_s = 12, 2p = 8$):** A gép 12 állórész-foggal/horonnyal ($Q_s = 12$) és 8 forgórész-pólussal ($2p = 8$, vagyis $p = 4$ póluspárral) rendelkezik. Az egy horonyra, pólusra és fázisra jutó horonyszám:
   $$q = \frac{Q_s}{2p \cdot m} = \frac{12}{8 \times 3} = \frac{1}{2}$$
   amely tört-horony koncentrált tekercselést (Fractional-Slot Concentrated Winding, FSCW) határoz meg.

2. **Fogankénti koncentrált tekercselés fizikai működése és előnyei:** A hagyományos elosztott tekercseléssel ellentétben – ahol a rézvezetők több hornyon átnyúlva keresztezik egymást a gép két végén, terjedelmes és melegedő tekercsfejeket képezve – a **fogankénti koncentrált tekercselésnél** minden tekercs önállóan, közvetlenül egyetlen lemezelt állórész-fog köré van felcsévélve (mint a cérna a csévélőorsóra). Ennek kiemelkedő gyakorlati jelentősége van az EPS hajtásban:
   - A tekercsek a homlokoldalon nem keresztezik és nem fedik át egymást térben, így a tekercsfejek hossza minimális. Ezáltal a motor tengelyirányú hossza rendkívül rövid marad, ami elengedhetetlen a szűk kormányművi beépítéshez. Emellett a holt rézvezetők elhagyása drasztikusan lecsökkenti az állórész-ellenállást ($R_s$) és a rézveszteséget.
   - A tekercsek tűs csévélőgéppel automatizáltan, kiváló rézkitöltési tényezővel (akár 50–55%) gyárthatók, és közvetlen, szoros termikus csatolásban állnak a lemezcsomaggal.
   - **Fizikai hibaelkülönítés (fault isolation):** Mivel a különböző fázisok tekercsei fizikailag különálló fogakon helyezkednek el és térben el vannak szeparálva, egy fázison belüli esetleges menetzárlat vagy túlmelegedés nem tud közvetlenül átterjedni a többi fázisra. Ez kulcsfontosságú az ISO 26262 ASIL D szintű hibatűréshez.

3. **Duális háromfázisú redundáns architektúra és a fékpadi vizsgálati rendszer kapcsolata:** Az állórész 12 tekercse két függetlenített, szimmetrikus 3-fázisú csillagrendszerre tagolódik (Híd 1: $a_1, b_1, c_1$ és Híd 2: $a_2, b_2, c_2$), amelyek izolált csillagponttal ($N_1, N_2$) kapcsolódnak a vezérlőelektronika két független 3-fázisú inverteréhez. A hajtás villamos táplálását, a kapcsok bekötését és a próbapadi mechanikai terhelés felépítését a 2-1c. ábra mutatja be.

![2-1c. ábra: A duális 3-fázisú EPS hajtásrendszer és a fékpadi aktív terhelés villamos-mechanikai kapcsolása](../outputs/figures/chapter2/fig_2_1c_dual_inverter_motor_dyno_system.png)

*2-1c. ábra: A duális 3-fázisú EPS hajtásrendszer és a fékpadi aktív terhelés villamos-mechanikai kapcsolási vázlata: a közös DC tápellátás ($U_{DC} = 12\ \text{V}$ pufferkondenzátorral és akkumulátorral), a két független 3-fázisú MOSFET feszültséginverter (H1 és H2 alsó oldali fázisáram-söntökkel), az $a_1, b_1, c_1$ és $a_2, b_2, c_2$ motorkapcsok, az izolált csillagpontú ($N_1, N_2$) 12-hornyos állórész-tekercselés, a közös merev tengelyen mért eredő belső nyomaték ($T_e = T_{e,1} + T_{e,2}$), a torziós nyomatékmérő és enkóder cella ($T_{shaft}, \theta_m, \omega_m$), valamint a mechanikai bemenetet (terhelést) szolgáltató aktív szervomotor (dinamométer).*

Hibamentes üzemben a két hídegység szimmetrikusan, 50-50%-ban osztja meg a terhelést ($T_{e,1} = T_{e,2} \le 14\ \text{Nm}$), előállítva a közös tengelyen a maximális $T_{e,total} \approx 25{,}7\ \text{Nm}$-es tengelynyomatékot. Bármely inverterág vagy tekercsfázis hibája esetén a sérült hídfél lekapcsol, és a hibátlan csatorna önállóan fenntartja a csökkentett segédnyomatékot (limp-home üzem).

4. **Beágyazott síkmágneses forgórész (IPM) és fluxusgátak:** A forgórész lemezcsomagjában pólusonként egy-egy darab nagyteljesítményű, téglalap keresztmetszetű neodímium-vas-bór (NdFeB) lapos permanens mágnes helyezkedik el a forgórész kerülete mentén tangenciálisan beágyazva (összesen 8 db mágnes a 8 pólushoz, amint az a 2-1b. ábrán látható). A mágnesek két végénél kialakított nemmágneses levegőrések (fluxusgátak) és a forgórész külső peremén hagyott vékony (sub-milliméteres) szilárdsági vashidak minimalizálják a mágnesek saját belső szórt fluxusát, és a hasznos fluxust a légrés felé irányítják. A szilárdsági vashidak biztosítják a lemezcsomag mechanikai integritását a centrifugális erőkkel szemben a maximális $4000\ \text{min}^{-1}$-es határfordulatszámig. Mivel a $q$-tengely mentén a mágneses fluxus akadálytalanul záródik a ferromágneses vasutakon, míg a $d$-tengely mentén a mágnes alacsony permeabilitású rést képez ($\mu_r \approx 1{,}05$), jelentős mágneses aszimmetria jön létre, amely telítetlen állapotban $\xi_0 = L_{qq,0}/L_{dd,0} \approx 1{,}71$ szalienciaarányt biztosít.

5. **Forgórészi tehetetlenség- és tömegcsökkentés:** A forgórész belső ferromágneses magjában – a mágneses fluxusutakon kívül – 16 darab belső körkörös könnyítő furat és 8 darab radiális küllős geometria került kialakításra. Mivel a mágneses mező zöme a forgórész aktív külső zónájában záródik, a belső vas eltávolítása nem rontja az elektromágneses teljesítményt, viszont radikálisan csökkenti a forgórész poláris tehetetlenségi nyomatékát ($J = 2{,}0 \times 10^{-3}\ \text{kg}\cdot\text{m}^2$). Ez elengedhetetlen a szervokormányzási dinamikában a gyors kormányzási reakciók biztosításához.

A motor fő geometriai és névleges elektromechanikai paramétereit a 2-2. táblázat foglalja össze.

*2-2. táblázat: A dolgozatban vizsgált kormányművi IPMSM motor névleges elektromechanikai és geometriai paraméterei.*

| Paraméter megnevezése | Szimbólum | Érték | Mértékegység |
| :--- | :---: | :---: | :---: |
| Névleges közbensőköri feszültség | $U_{DC,nom}$ | $12{,}0$ / $28{,}0$ | $\text{V}$ |
| Megengedett működési feszültségtartomány | $U_{DC}$ | $10{,}0 - 30{,}0$ | $\text{V}$ |
| Névleges mechanikai fordulatszám | $n_n$ | $2100$ | $\text{min}^{-1}$ |
| Maximális mezőgyengítési fordulatszám | $n_{max}$ | $4000$ | $\text{min}^{-1}$ |
| Névleges fázisáram (tartós RMS) | $I_n$ | $60 - 80$ | $\text{A}_{RMS}$ |
| Maximális csúcsáram-korlát | $I_{max}$ | $200 - 230$ | $\text{A}$ |
| Póluspárok száma | $p$ | $4$ ($2p = 8$ pólus) | $-$ |
| Állórész horonyszám | $Q_s$ | $12$ ($q = 1/2$ FSCW) | $-$ |
| Fázisrendszer architektúra | $-$ | Duális 3-fázisú csillag (szigetelt csillagpontok) | $-$ |
| Állórész-ellenállás ($20^\circ\text{C}$-on) | $R_{s0}$ | $8{,}0$ | $\text{m}\Omega$ |
| Rézvezetők hőfoktényezője | $\alpha_{Cu}$ | $0{,}00393$ | $\text{K}^{-1}$ |
| Permanens mágneses fluxuskapcsolódás | $\Psi_{PM}$ | $12{,}51$ (modell) / $12{,}55$ (mért) | $\text{mWb}$ |
| Nyomatékállandó | $K_t$ | $0{,}0875$ | $\text{Nm/A}_{RMS}$ |
| Telítetlen differenciális öninduktivitás ($d$-tengely, nullpont) | $L_{dd,0}$ | $80{,}6$ | $\mu\text{H}$ |
| Telítetlen differenciális öninduktivitás ($q$-tengely, nullpont) | $L_{qq,0}$ | $137{,}7$ | $\mu\text{H}$ |
| Telítetlen nullponti szalienciaarány | $\xi_0 = L_{qq,0}/L_{dd,0}$ | $1{,}71$ | $-$ |
| Mért differenciális hosszirányú induktivitási sáv | $L_{dd}$ | $46{,}8 - 138{,}4$ (átlag: $101{,}5$) | $\mu\text{H}$ |
| Mért differenciális keresztirányú induktivitási sáv | $L_{qq}$ | $39{,}4 - 157{,}2$ (átlag: $101{,}3$) | $\mu\text{H}$ |
| Mért differenciális kereszttelítődési sáv | $L_{dq}, L_{qd}$ | $[-12{,}5, +14{,}5]$ | $\mu\text{H}$ |
| 6. térbeli felharmonikus fluxusamplitúdó | $\Psi_6$ | $\approx 0{,}66$ | $\text{mWb}$ |
| Redukált forgórész-tehetetlenségi nyomaték | $J$ | $2{,}0 \times 10^{-3}$ | $\text{kg}\cdot\text{m}^2$ |
| Belső viszkózus csillapítási tényező | $B$ | $1{,}5 \times 10^{-4}$ | $\text{N}\cdot\text{m}\cdot\text{s/rad}$ |
| Állórész külső átmérő | $D_{so}$ | $154{,}0$ | $\text{mm}$ |
| Állórész belső furatátmérő | $D_{si}$ | $92{,}0$ | $\text{mm}$ |
| Fizikai légrésvastagság | $\delta$ | $0{,}8$ | $\text{mm}$ |
| Forgórész külső átmérő | $D_{ro}$ | $90{,}4$ | $\text{mm}$ |
| Belső tengelyátmérő | $D_{shaft}$ | $26{,}0$ | $\text{mm}$ |
| Inverter kapcsolási holtidő | $t_d$ | $1249$ ($\approx 1{,}25$) | $\text{ns}$ ($\mu\text{s}$) |
| PWM kapcsolási frekvencia | $f_{sw}$ | $10$ ($T_s = 100\ \mu\text{s}$) | $\text{kHz}$ |

---

### 2.1.2. Háromfázisú modell és koordináta-transzformációk (Clarke/Park)

Az IPMSM villamos dinamikájának természetes kiindulópontja az állórész három fázistekercsére ($a, b, c$) felírt feszültségegyenlet. A tekercsek egymáshoz képest térben $120^\circ$-os villamos szöggel elforgatva helyezkednek el az állórész hornyaiban. A Faraday-féle indukciós törvény és az Ohm-törvény alapján a fázisfeszültségek és fázisáramok közötti összefüggés mátrixos formában:
$$\mathbf u_{abc} = \mathbf R_{abc} \mathbf i_{abc} + \frac{d\boldsymbol\lambda_{abc}}{dt}$$

ahol:
$$\mathbf u_{abc} = \begin{bmatrix} u_a \\ u_b \\ u_c \end{bmatrix}, \qquad \mathbf i_{abc} = \begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}, \qquad \boldsymbol\lambda_{abc} = \begin{bmatrix} \lambda_a \\ \lambda_b \\ \lambda_c \end{bmatrix}$$
$$\mathbf R_{abc} = \begin{bmatrix} R_s & 0 & 0 \\ 0 & R_s & 0 \\ 0 & 0 & R_s \end{bmatrix} = R_s \mathbf I_3$$

A fázisok eredő fluxuskapcsolódása ($\boldsymbol\lambda_{abc}$) két fizikai forrásból tevődik össze: az állórészáramok által gerjesztett saját és kölcsönös fluxusokból, valamint a forgórész permanens mágnesei által keltett fluxusból:
$$\boldsymbol\lambda_{abc} = \mathbf L_{abc}(\theta_e) \mathbf i_{abc} + \boldsymbol\lambda_{PM,abc}(\theta_e)$$

A szinuszos légrésmezőt feltételezve a permanens mágnesek fázisfluxus-kapcsolódásai a villamos szög függvényében:
$$\boldsymbol\lambda_{PM,abc}(\theta_e) = \Psi_{PM} \begin{bmatrix} \cos(\theta_e) \\ \cos\left(\theta_e - \frac{2\pi}{3}\right) \\ \cos\left(\theta_e + \frac{2\pi}{3}\right) \end{bmatrix}$$

A forgórész mágneses anizotrópiája (szalienciája) miatt az állórész ön- és kölcsönös induktivitásai a forgórész pillanatnyi villamos szöghelyzetével ($\theta_e$) kétszeres frekvenciával periodikusan ingadoznak:
$$\mathbf L_{abc}(\theta_e) = \begin{bmatrix} L_{aa}(\theta_e) & M_{ab}(\theta_e) & M_{ac}(\theta_e) \\ M_{ba}(\theta_e) & L_{bb}(\theta_e) & M_{bc}(\theta_e) \\ M_{ca}(\theta_e) & M_{cb}(\theta_e) & L_{cc}(\theta_e) \end{bmatrix}$$

ahol az egyes elemek részletes analitikai alakja [[15]](https://doi.org/10.1002/9781118524336):
$$L_{aa}(\theta_e) = L_{ls} + L_{m0} + L_{m2}\cos(2\theta_e)$$
$$M_{ab}(\theta_e) = -\frac{1}{2}L_{m0} + L_{m2}\cos\left(2\theta_e - \frac{2\pi}{3}\right)$$

Itt $L_{ls}$ a fázistekercs szórt induktivitása, $L_{m0}$ a főmező átlagos mágnesező induktivitása, $L_{m2}$ pedig a szaliencia miatti modulációs amplitúdó.

A fenti összefüggéseket behelyettesítve látható, hogy a természetes $abc$ fázisrendszerben a motor állapotegyenletei **időben változó együtthatós, nemlineáris differenciálegyenlet-rendszert** alkotnak. Az állandósult állapotban szinuszosan váltakozó feszültségek és áramok, valamint a pozíciófüggő induktivitásmátrix miatt a klasszikus lineáris szabályozástechnikai eljárások (pl. PI áramszabályozók) közvetlenül ebben a rendszerben nem alkalmazhatók hatékonyan.

A matematikai bonyolultság feloldására két egymást követő koordináta-transzformációt hajtunk végre:
1. **Clarke-transzformáció:** Az állórész háromfázisú, egymástól térben $120^\circ$-ra elhelyezkedő tengelyeit egy állórészhez rögzített, kéttengelyű ortogonális koordinátarendszerbe ($\alpha\beta0$) képezi le.
2. **Park-transzformáció:** Az álló $\alpha\beta$ rendszert elforgatja a rotor mágneses mezőjével együtt forgó $dq$ koordinátarendszerbe.

#### A Clarke-transzformáció

A járműipari beágyazott mezőorientált hajtásokban az **amplitúdóhelyes (amplitude-invariant)** Clarke-transzformáció használata a legelterjedtebb konvenció, mivel ez biztosítja, hogy a szimmetrikus háromfázisú mennyiségek csúcsértéke pontosan megegyezzen a transzformált $\alpha\beta$ vektor hosszával. A transzformációs mátrix definíciója:
$$\begin{bmatrix} x_\alpha \\ x_\beta \\ x_0 \end{bmatrix} = \mathbf T_{\alpha\beta0} \begin{bmatrix} x_a \\ x_b \\ x_c \end{bmatrix} = \frac{2}{3} \begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \\ \frac{1}{2} & \frac{1}{2} & \frac{1}{2} \end{bmatrix} \begin{bmatrix} x_a \\ x_b \\ x_c \end{bmatrix}$$

ahol $x$ tetszőleges feszültség-, áram- vagy fluxusmennyiséget jelöl. A 2-2. ábra a Clarke-transzformáció geometriai vetítési elvét mutatja be.

![2-2. ábra: Clarke-transzformáció geometriai vetítése](../outputs/figures/chapter2/fig_2_2_clarke_transform.png)

*2-2. ábra: A Clarke-transzformáció geometriai vetítése: a 120°-ban elhelyezkedő háromfázisú abc tengelyek leképezése az álló ortogonális αβ koordinátasíkra (az ábrán a szakirodalomban elterjedt $\alpha^s, \beta^s$ jelöléssel az állórészi rendszerre utalva).*

Mivel az EPS motorok csillagkapcsolásúak és csillagpontjuk nincs bekötve, a Kirchhoff-féle csomóponti törvény értelmében a zérussorrendű áramkomponens azonosan zérus:
$$i_a + i_b + i_c = 0 \implies i_0 = 0$$

Ennek köszönhetően a harmadik egyenlet elhagyható, és a három fázis helyett két független koordináta ($x_\alpha, x_\beta$) teljes körűen leírja a rendszert:
$$x_\alpha = x_a$$
$$x_\beta = \frac{1}{\sqrt{3}}(x_b - x_c) = \frac{1}{\sqrt{3}}(x_a + 2x_b)$$

Az inverz Clarke-transzformáció összefüggése:
$$\begin{bmatrix} x_a \\ x_b \\ x_c \end{bmatrix} = \mathbf T_{\alpha\beta0}^{-1} \begin{bmatrix} x_\alpha \\ x_\beta \\ x_0 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 1 \\ -\frac{1}{2} & \frac{\sqrt{3}}{2} & 1 \\ -\frac{1}{2} & -\frac{\sqrt{3}}{2} & 1 \end{bmatrix} \begin{bmatrix} x_\alpha \\ x_\beta \\ 0 \end{bmatrix}$$

#### A Park-transzformáció

A Park-transzformáció az álló $\alpha\beta$ koordinátarendszert elforgatja a forgórész pillanatnyi villamos szögével ($\theta_e$) megegyező szögsebességgel forgó, rotorhoz rögzített $dq$ koordinátarendszerbe. A forgató mátrix:
$$\mathbf P(\theta_e) = \begin{bmatrix} \cos\theta_e & -\sin\theta_e \\ \sin\theta_e & \cos\theta_e \end{bmatrix}$$

A transzformációs kapcsolat tetszőleges $\mathbf x_{\alpha\beta} = [x_\alpha, x_\beta]^T$ és $\mathbf x_{dq} = [x_d, x_q]^T$ vektor között:
$$\mathbf x_{\alpha\beta} = \mathbf P(\theta_e) \mathbf x_{dq}$$
$$\mathbf x_{dq} = \mathbf P^{-1}(\theta_e) \mathbf x_{\alpha\beta} = \mathbf P^T(\theta_e) \mathbf x_{\alpha\beta}$$

ahol felhasználtuk, hogy a forgató mátrix ortogonális, így transzponáltja megegyezik inverzével:
$$\mathbf P^T(\theta_e) = \begin{bmatrix} \cos\theta_e & \sin\theta_e \\ -\sin\theta_e & \cos\theta_e \end{bmatrix}$$

A Park-transzformáció geometriai értelmezését és a tengelyek egymáshoz viszonyított helyzetét a 2-3. ábra szemlélteti.

![2-3. ábra: Park-transzformáció és a forgó dq koordinátarendszer](../outputs/figures/chapter2/fig_2_3_park_transform.png)

*2-3. ábra: A Park-transzformáció geometriai összefüggése: az álló αβ tengelyek és a szinkronban forgó dq tengelyrendszer kapcsolata (az ábrán $\theta_r \equiv \theta_e$ a rotor villamos szögpozícióját, $\omega_r \equiv \omega_e$ a szögsebességet jelöli).*

A transzformációk matematikai kezeléséhez bevezetjük a kétdimenziós $90^\circ$-os ortogonális forgató operátort:
$$\mathbf J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad \mathbf J^2 = -\mathbf I_2, \qquad \mathbf J^T = -\mathbf J$$

A Park-mátrix idő szerinti deriváltja a láncszabály alkalmazásával rendkívül tömör alakban kifejezhető:
$$\frac{d\mathbf P(\theta_e)}{dt} = \dot\theta_e \begin{bmatrix} -\sin\theta_e & -\cos\theta_e \\ \cos\theta_e & -\sin\theta_e \end{bmatrix} = \omega_e \mathbf P(\theta_e) \mathbf J = \omega_e \mathbf J \mathbf P(\theta_e)$$

ahol $\omega_e = \frac{d\theta_e}{dt}$ a forgórész villamos szögsebessége.

A Park-transzformáció fizikai jelentősége alapvető: a fundamentális frekvenciájú, szinuszosan váltakozó háromfázisú mennyiségek a rotorral együtt forgó koordinátarendszerben **állandósult állapotban egyenáramú (DC) mennyiségekké válnak**. Ez lehetővé teszi, hogy a hajtásszabályozásban hagyományos, zérus állandósult hibát garantáló arányos-integráló (PI) szabályozókat alkalmazzunk, és a nyomaték-, illetve fluxusképzést két független csatornára válasszuk szét.

---

### 2.1.3. dq-feszültségegyenletek és áramdinamika

A szinkron forgó $dq$ koordinátarendszerbeli állapotegyenletek egzakt levezetéséhez írjuk fel az állórész feszültségegyenletét az álló $\alpha\beta$ koordinátarendszerben Faraday indukciós törvénye alapján:
$$\mathbf u_{\alpha\beta} = R_s \mathbf i_{\alpha\beta} + \frac{d\boldsymbol\lambda_{\alpha\beta}}{dt}$$

ahol $\mathbf u_{\alpha\beta}$ az állórészi kapocsfeszültség-vektor, $\mathbf i_{\alpha\beta}$ az állórészáram-vektor, $\boldsymbol\lambda_{\alpha\beta}$ a teljes állórészi fluxuskapcsolódás-vektor, $R_s$ pedig az állórész-ellenállás fázisonkénti értéke.

Helyettesítsük be a Park-transzformáció definícióit ($\mathbf u_{\alpha\beta} = \mathbf P(\theta_e)\mathbf u_{dq}$, $\mathbf i_{\alpha\beta} = \mathbf P(\theta_e)\mathbf i_{dq}$, $\boldsymbol\lambda_{\alpha\beta} = \mathbf P(\theta_e)\boldsymbol\lambda_{dq}$):
$$\mathbf P(\theta_e)\mathbf u_{dq} = R_s \mathbf P(\theta_e)\mathbf i_{dq} + \frac{d}{dt}\left[\mathbf P(\theta_e)\boldsymbol\lambda_{dq}\right]$$

A fluxuskapcsolódás idő szerinti deriváltját a szorzatderiválási szabállyal fejtjük ki:
$$\frac{d}{dt}\left[\mathbf P(\theta_e)\boldsymbol\lambda_{dq}\right] = \dot{\mathbf P}(\theta_e)\boldsymbol\lambda_{dq} + \mathbf P(\theta_e)\frac{d\boldsymbol\lambda_{dq}}{dt} = \omega_e \mathbf P(\theta_e)\mathbf J \boldsymbol\lambda_{dq} + \mathbf P(\theta_e)\frac{d\boldsymbol\lambda_{dq}}{dt}$$

Szorozzuk be az egyenlet mindkét oldalát balról az ortogonális inverz mátrixszal ($\mathbf P^{-1}(\theta_e) = \mathbf P^T(\theta_e)$):
$$\mathbf u_{dq} = R_s \mathbf i_{dq} + \frac{d\boldsymbol\lambda_{dq}}{dt} + \omega_e \mathbf J \boldsymbol\lambda_{dq}$$

A fenti összefüggés az IPMSM **általános, egyszerűsítetlen feszültség-alapegyenlete** a forgó $dq$ koordinátarendszerben. Részletesen kifejtve a $d$- és $q$-tengelyű skaláris komponenseket:
$$u_d = R_s i_d + \frac{d\lambda_d}{dt} - \omega_e \lambda_q$$
$$u_q = R_s i_q + \frac{d\lambda_q}{dt} + \omega_e \lambda_d$$

Az egyenletek fizikai tagjainak szemléletes értelmezése:
- $R_s i_d, R_s i_q$: az állórész-tekercselés rézvezetőin fellépő ohmos feszültségesések.
- $\frac{d\lambda_d}{dt}, \frac{d\lambda_q}{dt}$: transzformátoros indukált feszültségek, amelyek a tengelyirányú mágneses mezők időbeli tranzienseiből származnak.
- $-\omega_e \lambda_q, +\omega_e \lambda_d$: mozgási (sebességi) indukált feszültségek, amelyek a koordinátarendszer szinkron forgásából és a mechanikai forgásból fakadnak.

A feszültség- és áramviszonyok szabatos leírására a 2-4. ábra bemutatja az IPMSM $d$- és $q$-tengelyű ekvivalens helyettesítő áramkörét az általános fluxuskapcsolódási tagokkal.

![2-4. ábra: IPMSM d- és q-tengelyű ekvivalens helyettesítő kapcsolása az általános fluxuskapcsolódásokkal](../outputs/figures/chapter2/fig_2_4_dq_flux_linkage_circuit.png)

*2-4. ábra: Az IPMSM d- és q-tengelyű villamos helyettesítő áramköre a szinkron forgó dq rendszerben az általános fluxusmodell alapján: (a) d-tengely; (b) q-tengely, feltüntetve az $R_s$ állórész-ellenállást, az általános fluxusváltozási tagokat ($\frac{d\lambda_d}{dt}, \frac{d\lambda_q}{dt}$), valamint a sebességi feszültséggenerátorokat ($-\omega_e \lambda_q, +\omega_e \lambda_d$).*

A valós járműipari IPMSM hajtásokban – különösen az EPS beavatkozók mély mágneses telítésében – a $\lambda_d(i_d, i_q)$ és $\lambda_q(i_d, i_q)$ fluxuskapcsolódások, valamint az ezekből származó $T_e(i_d, i_q)$ belső elektromágneses nyomaték erősen nemlineáris, csatolt függvényei mindkét tengelyáramnak. A telítődés és a tengelyek közötti kereszttelítődés miatt a valós állapotfüggvények analitikus zárt formulákkal nem írhatók le kielégítő pontossággal. A vizsgált kormányművi motor fékpadi rasztermérési eljárását, a mérőrendszer felépítését, valamint a teljes kísérletileg azonosított 2D fluxuskapcsolódási és nyomatéktáblázatokat a dolgozat 3. fejezete (*A motorparaméterek azonosítása és kísérleti validációja*) részletezi.



#### Az általános, egyszerűsítetlen modell kifejtése a differenciális induktivitás tenzorral

A valós járműipari IPMSM hajtásokban – különösen az EPS beavatkozók mély mágneses telítésében – a fluxuskapcsolódások nemlineáris függvényei mindkét tengelyáramnak és a rotor pillanatnyi villamos pozíciójának:
$$\lambda_d = \lambda_d(i_d, i_q, \theta_e), \qquad \lambda_q = \lambda_q(i_d, i_q, \theta_e)$$
$$\boldsymbol\lambda_{dq} = \boldsymbol\lambda_{dq}(\mathbf i_{dq}, \theta_e)$$

Alkalmazzuk a többváltozós láncszabályt a fluxuskapcsolódás-vektor teljes időderiváltjának kifejtésére:
$$\frac{d\boldsymbol\lambda_{dq}}{dt} = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} \frac{d\mathbf i_{dq}}{dt} + \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} \frac{d\theta_e}{dt} = \mathbf L_{dq}(\mathbf i_{dq}, \theta_e) \frac{d\mathbf i_{dq}}{dt} + \omega_e \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}$$

ahol a Jacobi-mátrix a valós mágneses viszonyokat leíró $2 \times 2$-es **differenciális induktivitás tenzor**:
$$\mathbf L_{dq}(\mathbf i_{dq}, \theta_e) = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} = \begin{bmatrix} \dfrac{\partial\lambda_d}{\partial i_d} & \dfrac{\partial\lambda_d}{\partial i_q} \\[8pt] \dfrac{\partial\lambda_q}{\partial i_d} & \dfrac{\partial\lambda_q}{\partial i_q} \end{bmatrix} = \begin{bmatrix} L_{dd} & L_{dq} \\ L_{qd} & L_{qq} \end{bmatrix}$$

A tenzor diagonális elemei ($L_{dd}, L_{qq}$) a főtengelyirányú differenciális öninduktivitásokat adják a telítési görbe lokális érintőjeként, míg a vegyes elemek ($L_{dq}, L_{qd}$) a tengelyek közötti kereszttelítődést képviselik. A $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}$ vektor a forgórész anizotrópiájából és a hornyolásból származó térbeli fluxus felharmonikusok szög szerinti deriváltját reprezentálja.

Behelyettesítve a láncszabállyal kifejtett deriváltat az általános feszültségegyenletbe:
$$\mathbf u_{dq} = R_s \mathbf i_{dq} + \mathbf L_{dq}(\mathbf i_{dq}, \theta_e)\frac{d\mathbf i_{dq}}{dt} + \omega_e \left[ \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} + \mathbf J \boldsymbol\lambda_{dq} \right]$$

Skaláris komponensekben kiírva:
$$u_d = R_s i_d + L_{dd}\frac{di_d}{dt} + L_{dq}\frac{di_q}{dt} + \omega_e \frac{\partial\lambda_d}{\partial\theta_e} - \omega_e \lambda_q$$
$$u_q = R_s i_q + L_{qd}\frac{di_d}{dt} + L_{qq}\frac{di_q}{dt} + \omega_e \frac{\partial\lambda_q}{\partial\theta_e} + \omega_e \lambda_d$$

Az áramok időbeli tranzienseire rendezve megkapjuk az általános, nemlineáris állapotegyenletet a differenciális induktivitás tenzor inverzével:
$$\frac{d\mathbf i_{dq}}{dt} = \mathbf L_{dq}^{-1}(\mathbf i_{dq}, \theta_e) \left[ \mathbf u_{dq} - R_s \mathbf i_{dq} - \omega_e \mathbf J \boldsymbol\lambda_{dq} - \omega_e \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} \right]$$

#### Lineáris, telítetlen alapmodell (mint egyszerűsített aleset)

A klasszikus szabályozástervezésben elterjedt konstans induktivitásos modell a fenti általános összefüggésrendszer szigorúan idealizált, speciális részhalmazaként fogható fel. Ha feltesszük, hogy:
1. a térbeli fluxus felharmonikusok elhanyagolhatók: $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} = \mathbf 0$,
2. a kereszttelítődés elhanyagolható: $L_{dq} = L_{qd} = 0$,
3. a mágneses kör telítetlen, így a differenciális és látszólagos induktivitások egybeesnek és állandók: $L_{dd} = L_d = \text{const}$, $L_{qq} = L_q = \text{const}$,
4. a permanens mágnes mezeje szigorúan a $d$-tengely mentén záródik:

akkor a fluxuskapcsolódások lineáris szuperpozícióvá egyszerűsödnek:
$$\lambda_d = L_d i_d + \Psi_{PM}, \qquad \lambda_q = L_q i_q$$

Ekkor a feszültségegyenletek a jól ismert lineáris alakra redukálódnak:
$$u_d = R_s i_d + L_d \frac{di_d}{dt} - \omega_e L_q i_q$$
$$u_q = R_s i_q + L_q \frac{di_q}{dt} + \omega_e L_d i_d + \omega_e \Psi_{PM}$$

Az állapotegyenlet az áramderiváltakra:
$$\frac{di_d}{dt} = -\frac{R_s}{L_d} i_d + \omega_e \frac{L_q}{L_d} i_q + \frac{1}{L_d} u_d$$
$$\frac{di_q}{dt} = -\frac{R_s}{L_q} i_q - \omega_e \frac{L_d}{L_q} i_d - \omega_e \frac{\Psi_{PM}}{L_q} + \frac{1}{L_q} u_q$$

Az áramdinamikai összefüggésekből két alapvető szabályozástechnikai sajátosság olvasható le:
1. **Erős nemlineáris keresztcsatolás:** A $d$-tengely árama függ a $q$-tengely áramától a $+\omega_e \frac{L_q}{L_d} i_q$ sebességi feszültségesésen keresztül, míg a $q$-tengely árama visszahat a $d$-tengelyre a $-\omega_e \frac{L_d}{L_q} i_d$ tag révén. Nagy fordulatszámon a keresztcsatolás nagyságrendekkel felülmúlja az ohmos tagokat, így a független tengelyirányú áramszabályozáshoz előrecsatolt szétcsatolást (decoupling feedforward) kell alkalmazni.
2. **Belső indukált feszültség (Back-EMF):** A $q$-tengelyen ébredő $e_q = \omega_e \Psi_{PM}$ komponens a permanens mágnes mezőjének forgásából származó belső indukált feszültség. A fordulatszám növekedésével ez a feszültség lineárisan emelkedik, és elérve az inverter feszültségkorlátját szükségessé teszi a negatív $d$-tengelyű mezőgyengítő áram beavatkozását.

#### Állórészi αβ koordinátarendszerbeli modell és sebességi feszültségvektor

A szenzor nélküli állapotmegfigyelők (Sliding Mode Observer, Kalman-szűrő) tervezéséhez az egyenletrendszert gyakran az állórészhez rögzített $\alpha\beta$ koordinátarendszerben fogalmazzuk meg. Differenciáljuk az áramok transzformációs kapcsolatát ($\mathbf i_{dq} = \mathbf P^T(\theta_e)\mathbf i_{\alpha\beta}$):
$$\frac{d\mathbf i_{dq}}{dt} = \mathbf P^T(\theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} + \dot{\mathbf P}^T(\theta_e)\mathbf i_{\alpha\beta} = \mathbf P^T(\theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} - \omega_e \mathbf J \mathbf i_{dq}$$

Behelyettesítve a fluxusderivált láncszabályos alakjába, majd megszorozva balról $\mathbf P(\theta_e)$-vel, az állórészi feszültségegyenlet egzakt tenzoros alakját kapjuk:
$$\mathbf u_{\alpha\beta} = R_s \mathbf i_{\alpha\beta} + \mathbf L_{\alpha\beta}(\mathbf i_{dq}, \theta_e)\frac{d\mathbf i_{\alpha\beta}}{dt} + \mathbf e_{\alpha\beta}$$

ahol az állórész felől érzékelt differenciális induktivitás tenzor:
$$\mathbf L_{\alpha\beta}(\mathbf i_{dq}, \theta_e) = \mathbf P(\theta_e) \mathbf L_{dq}(\mathbf i_{dq}, \theta_e) \mathbf P^T(\theta_e)$$

a teljes belső sebességi feszültségvektor pedig:
$$\mathbf b_{dq} = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} + \mathbf J \boldsymbol\lambda_{dq} - \mathbf L_{dq}(\mathbf i_{dq}, \theta_e)\mathbf J\mathbf i_{dq}$$
$$\mathbf e_{\alpha\beta} = \omega_e \mathbf P(\theta_e)\mathbf b_{dq}$$

A lineáris, telítetlen esetben ($L_{dq} = 0$, $\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} = \mathbf 0$) az állórészi induktivitásmátrix a pozíciótól periodikusan függő alakra egyszerűsödik:
$$\mathbf L_{\alpha\beta}(\theta_e) = \mathbf P(\theta_e) \begin{bmatrix} L_d & 0 \\ 0 & L_q \end{bmatrix} \mathbf P^T(\theta_e) = \begin{bmatrix} L_0 + \Delta L\cos(2\theta_e) & \Delta L\sin(2\theta_e) \\ \Delta L\sin(2\theta_e) & L_0 - \Delta L\cos(2\theta_e) \end{bmatrix}$$

ahol $L_0 = \frac{L_d + L_q}{2}$ az átlagos induktivitás, $\Delta L = \frac{L_d - L_q}{2} < 0$ pedig a szaliencia miatti fél-amplitúdó (mivel IPMSM gépeknél $L_d < L_q$, így $\Delta L$ negatív). A lineáris sebességi feszültségvektor pedig:
$$\mathbf b_{dq} = \mathbf J \boldsymbol\lambda_{dq} - \mathbf L_{dq} \mathbf J \mathbf i_{dq} = \begin{bmatrix} -L_q i_q \\ L_d i_d + \Psi_{PM} \end{bmatrix} - \begin{bmatrix} -L_d i_q \\ L_q i_d \end{bmatrix} = \begin{bmatrix} (L_d - L_q)i_q \\ \Psi_{PM} + (L_d - L_q)i_d \end{bmatrix}$$

#### Megfigyelői alapmodellek: Extended Back-EMF és Aktív Fluxus koncepció

A pozíciófüggő $\mathbf L_{\alpha\beta}(\theta_e)$ mátrix közvetlen invertálása az állapotmegfigyelőkben számításigényes és paraméterérzékeny művelet. Ennek feloldására a modern szabályozástechnika két ekvivalens elméleti konstrukciót alkalmaz, amelyek az anizotróp IPMSM gépet egyetlen skaláris $L_q$ induktivitású, virtuálisan izotróp motorként kezelik, a mágneses aszimmetriát pedig egyetlen becsülhető vektorba vonják össze.

##### 1. Kiterjesztett indukált feszültség (Extended Back-EMF, EEMF) modell (Chen et al. [[22]])

A Chen és szerzőtársai által kidolgozott módszer feszültség-tartományban szünteti meg az anizotrópiát. A fiktív szimmetrikus induktivitásnak a keresztirányú értéket választva ($L_{sym} = L_q$), a $d$-tengely feszültségesését az $L_d \frac{di_d}{dt} = L_q \frac{di_d}{dt} + (L_d - L_q)\frac{di_d}{dt}$ azonossággal bontjuk fel. Ezzel az állórészi $\alpha\beta$ feszültségegyenlet izotróp alakra hozható:
$$\mathbf u_{\alpha\beta} = R_s \mathbf i_{\alpha\beta} + L_q \frac{d\mathbf i_{\alpha\beta}}{dt} + \mathbf e_{ex,\alpha\beta}$$

ahol $\mathbf e_{ex,\alpha\beta}$ az állórészhez rögzített **kiterjesztett belső indukált feszültségvektor (Extended Back-EMF)**:
$$\mathbf e_{ex,\alpha\beta} = \mathbf P(\theta_e) \begin{bmatrix} (L_d - L_q)\dfrac{di_d}{dt} \\[6pt] \omega_e \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \end{bmatrix}$$

Állandósult vagy lassan változó áramdinamika mellett ($\frac{di_d}{dt} \approx 0$) a kiterjesztett feszültségvektor alakja:
$$\mathbf e_{ex,\alpha\beta} = \omega_e \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \begin{bmatrix} -\sin\theta_e \\ \cos\theta_e \end{bmatrix}$$

**Fizikai és megfigyelői jelentőség:**
- A $[-\sin\theta_e, \cos\theta_e]^T = \mathbf J [\cos\theta_e, \sin\theta_e]^T$ vektor szigorúan a forgórész $d$-tengelyére merőlegesen mutat, fázisa megegyezik a klasszikus felületi mágneses motor (SPMSM) belső feszültségével. (Ha a szimmetrikus induktivitásnak $L_d$-t választanánk, a feszültségvektor fázisa a terhelőáram függvényében elfordulna a rotorpozícióhoz képest).
- A motor teljes mágneses aszimmetriája és permanens mágneses fluxusa egyetlen skaláris amplitúdóban ($E_{ex} = \omega_e [\Psi_{PM} + (L_d - L_q)i_d]$) összegződik, így a bevált SPMSM csúszómód megfigyelők (SMO) közvetlenül, módosítás nélkül alkalmazhatók IPMSM hajtásokra is.

##### 2. Aktív fluxus (Active Flux) koncepció (Boldea et al. [[21]])

Boldea és szerzőtársai a feszültség helyett közvetlenül a mágneses fluxus szintjén vonják össze a gép anizotrópiáját. Az **aktív fluxusvektort** ($\boldsymbol\psi_{active}$) úgy definiáljuk, mint a teljes állórészi fluxus és az $L_q$ szerinti induktív tag különbségét:
$$\boldsymbol\psi_{active} \equiv \boldsymbol\lambda_{\alpha\beta} - L_q \mathbf i_{\alpha\beta}$$

A rotor $dq$ koordinátarendszerében felírva a $q$-tengelyi tag kiesik ($\lambda_q - L_q i_q = 0$), így az aktív fluxus szigorúan a forgórész $d$-tengelyének irányába mutat:
$$\boldsymbol\psi_{active,\alpha\beta} = \mathbf P(\theta_e) \begin{bmatrix} \Psi_{PM} + (L_d - L_q)i_d \\ 0 \end{bmatrix} = \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \begin{bmatrix} \cos\theta_e \\ \sin\theta_e \end{bmatrix}$$

**Fizikai és megfigyelői jelentőség:**
1. **Nyomatékkifejezés egyszerűsítése:** A motor belső nyomatéka az állórészáram és az aktív fluxus vektoriális szorzataként közvetlenül kifejezhető:
   $$T_e = \frac{3}{2} p (\boldsymbol\psi_{active} \times \mathbf i_{\alpha\beta}) = \frac{3}{2} p \left[ \Psi_{PM} i_q + (L_d - L_q)i_d i_q \right]$$
   amely egyetlen kompakt összefüggésben egyesíti a permanens mágneses és a reluktancia-nyomatékot.
2. **Kapcsolat az indukált feszültséggel:** Az aktív fluxus időderiváltja állandósult állapotban a sebességi feszültséget adja:
   $$\mathbf e_{\alpha\beta,active} = \frac{d\boldsymbol\psi_{active}}{dt} \approx \omega_e \mathbf J \boldsymbol\psi_{active} = \omega_e \left[ \Psi_{PM} + (L_d - L_q)i_d \right] \begin{bmatrix} -\sin\theta_e \\ \cos\theta_e \end{bmatrix}$$
   amely pontosan megegyezik a Chen-féle Extended Back-EMF vektorral ($\mathbf e_{\alpha\beta,active} \equiv \mathbf e_{ex,\alpha\beta}$).

**Elméleti szintézis:** A Chen-féle EEMF modell feszültség-tartománybeli, a Boldea-féle aktív fluxus pedig fluxus-tartománybeli megközelítés. A két leírás egymás egzakt matematikai duálisa: mindkettő lehetővé teszi a szaliens IPMSM motor virtuális izotróp gépként ($L_q$) történő kezelését a közép- és nagyciklusú szenzor nélküli állapotmegfigyelőkben.

---

### 2.1.4. Elektromágneses nyomaték és mechanikai modell

A hajtás teljes körű elektromechanikai leírásához meg kell határozni a villamos állapotváltozók és a mechanikai forgórész közötti kapcsolóelemet, az elektromágneses nyomatékot. A motor kapcsain belépő pillanatnyi villamos teljesítmény:
$$P_{elec} = \frac{3}{2}(u_d i_d + u_q i_q) = \frac{3}{2}\mathbf u_{dq}^T \mathbf i_{dq}$$

ahol a $\frac{3}{2}$ szorzótényező az amplitúdóhelyes Clarke-Park transzformáció alkalmazásából fakad. Behelyettesítve a feszültségegyenleteket:
$$P_{elec} = \frac{3}{2} R_s (i_d^2 + i_q^2) + \frac{3}{2}\left(i_d \frac{d\lambda_d}{dt} + i_q \frac{d\lambda_q}{dt}\right) + \frac{3}{2}\omega_e (\lambda_d i_q - \lambda_q i_d)$$

A teljesítmény három jól elkülöníthető fizikai mérlegre bomlik:
- $P_{cu} = \frac{3}{2} R_s (i_d^2 + i_q^2)$: a tekercselés Joule-féle rézvesztesége.
- $\frac{dW_{mag}}{dt} = \frac{3}{2}\left(i_d \frac{d\lambda_d}{dt} + i_q \frac{d\lambda_q}{dt}\right)$: a légrés mágneses energiatárolójának időbeli változása.
- $P_{mech} = \frac{3}{2}\omega_e (\lambda_d i_q - \lambda_q i_d)$: a mechanikai tengelyteljesítménnyé alakuló elektromechanikai teljesítmény.

Mivel a mechanikai teljesítmény a belső elektromágneses nyomaték ($T_e$) és a mechanikai szögsebesség ($\omega_m$) szorzata, valamint $\omega_e = p\omega_m$:
$$P_{mech} = T_e \omega_m = T_e \frac{\omega_e}{p} = \frac{3}{2}\omega_e (\lambda_d i_q - \lambda_q i_d)$$

Ebből az IPMSM **általános elektromágneses nyomatékkifejezése**:
$$T_e = \frac{3}{2} p (\lambda_d i_q - \lambda_q i_d)$$

A fenti kifejezés teljesen általános érvényű: tetszőlegesen telített, nemlineáris mágneses állapotban is érvényes, amennyiben $\lambda_d$ és $\lambda_q$ a valós pillanatnyi fluxuskapcsolódásokat jelöli.

#### Lineáris nyomatékfelbontás

Behelyettesítve a lineáris fundamentális fluxusmodellt ($\lambda_d = L_d i_d + \Psi_{PM}$, $\lambda_q = L_q i_q$), a nyomaték a klasszikus kétkomponensű alakra egyszerűsödik [[17]](https://doi.org/10.1109/TIA.1986.4504786), [[19]](https://doi.org/10.1109/28.739016):
$$T_e = \frac{3}{2} p \left[ \Psi_{PM} i_q + (L_d - L_q) i_d i_q \right]$$

A kifejezés fizikai tartalma alapvető mérnöki tanulsággal bír:
1. **Szinkron állandómágneses nyomaték ($T_{PM} = \frac{3}{2} p \Psi_{PM} i_q$):** A forgórész permanens mágneses fluxusa és a keresztirányú állórészáram kölcsönhatásából származik. Kizárólag az $i_q$ áramkomponenstől függ, és független a forgórész anizotrópiájától.
2. **Reluktancia-nyomaték ($T_{rel} = \frac{3}{2} p (L_d - L_q) i_d i_q$):** A forgórész mágneses anizotrópiájának és a kétirányú áramkomponens szorzatának következménye. SPMSM gép esetén ($L_d \approx L_q$) ez a tag eltűnik. IPMSM gépnél viszont $L_d < L_q$, azaz $(L_d - L_q) < 0$. Ez azt jelenti, hogy ha az áramvektor negatív $d$-tengelyű komponenst tartalmaz ($i_d < 0$), a reluktancia-tag előjele **pozitívvá válik**, és konstruktív módon növeli a motor össznyomatékát!

Ez a reluktancia-elv teszi lehetővé a kormányművi IPMSM hajtásokban az MTPA munkapontok használatát, ahol a nyomaték előállításához szükséges eredő áramamplitúdó ($I_s = \sqrt{i_d^2 + i_q^2}$) minimalizálható.

#### Mechanikai forgórész-dinamika

A motor elektromechanikai hajtásláncának lezárásaként a forgórész mozgásegyenletét a Newton-féle mechanikai alaptörvény alapján írjuk fel. A jelen alfejezetben szigorúan a motoroldali forgórész-dinamikára koncentrálunk (eltekintve a kormánymű külső áttételeitől és torziós rúdjától, amelyek a rendszer szintű fejezetek tárgyát képezik):
$$J \frac{d\omega_m}{dt} = T_e - T_L - B \omega_m$$
$$\frac{d\theta_m}{dt} = \omega_m$$

ahol:
- $J$ a motor forgórészének és a motortengelyre redukált hajtáselemeknek az eredő tehetetlenségi nyomatéka [$\text{kg}\cdot\text{m}^2$].
- $B$ a csapágyazás és a motor belső viszkózus csillapítási tényezője [$\text{N}\cdot\text{m}\cdot\text{s/rad}$].
- $T_L$ a motortengelyen ébredő külső terhelőnyomaték [$\text{N}\cdot\text{m}$] (kormányműnél a fogaslécről és a kormánymechanizmusról visszaható nyomaték).
- $\theta_m$ és $\omega_m$ a motor mechanikai szögpozíciója [$\text{rad}$], illetve mechanikai szögsebessége [$\text{rad/s}$].

A villamos és mechanikai állapotváltozók közötti szigorú kapcsolat a póluspárok számán ($p$) keresztül valósul meg:
$$\theta_e = p \theta_m, \qquad \omega_e = p \omega_m$$

---

### 2.1.5. Modell-egyszerűsítések, telítődés és a differenciális induktivitás tenzor

A 2.1.2–2.1.4. szakaszokban levezetett klasszikus modell kiváló analitikai keretet ad a mezőorientált alapstruktúra megértéséhez, azonban nagy teljesítménysűrűségű, kormányművi IPMSM hajtásoknál az alapfeltevések jelentős része érvényét veszti. A járműipari kormányműben a motort gyakran a vasmag mágneses telítésének mély zónájában üzemeltetjük (akár $230\ \text{A}$ csúcsáram mellett), a kapocsfeszültséget kisfeszültségű fedélzeti hálózat ($24\ \text{V} - 28\ \text{V}$) táplálja, a félvezetők holtideje pedig összemérhetővé válik az effektív PWM kitöltéssel [[23]](https://doi.org/10.1109/TIA.2006.882649), [[24]](https://doi.org/10.1109/IAS.1998.732258).

Az alábbiakban sorra vesszük a legfontosabb valós fizikai nemlinearitásokat, és levezetjük azok szabatos matematikai reprezentációját.

#### Mágneses telítődés és a differenciális induktivitás tenzor

Erős gerjesztés hatására a forgórész és az állórész ferromágneses lemezei telítésbe futnak. A fluxuskapcsolódások már nem függnek lineárisan a tengelyáramoktól, és a két tengely közötti függetlenség megszűnik. A valós motorban a $d$- és $q$-tengelyű fluxuskapcsolódás mindkét áramkomponens, valamint a rotor szöghelyzetének nemlineáris többváltozós függvénye:
$$\lambda_d = \lambda_d(i_d, i_q, \theta_e), \qquad \lambda_q = \lambda_q(i_d, i_q, \theta_e)$$

A fluxuskapcsolódás időbeli deriváltját a többváltozós láncszabállyal fejtjük ki:
$$\frac{d\boldsymbol\lambda_{dq}}{dt} = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} \frac{d\mathbf i_{dq}}{dt} + \frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e} \omega_e$$

ahol a feszültségegyenlet áramdinamikáját meghatározó Jacobi-mátrix a **differenciális (vagy inkrementális) induktivitás tenzor**:
$$\mathbf L_{dq}(\mathbf i_{dq}, \theta_e) = \frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}} = \begin{bmatrix} L_{dd} & L_{dq} \\ L_{qd} & L_{qq} \end{bmatrix} = \begin{bmatrix} \frac{\partial\lambda_d}{\partial i_d} & \frac{\partial\lambda_d}{\partial i_q} \\ \frac{\partial\lambda_q}{\partial i_d} & \frac{\partial\lambda_q}{\partial i_q} \end{bmatrix}$$

A tenzor elemeinek fizikai értelmezése:
- $L_{dd} = \frac{\partial\lambda_d}{\partial i_d}$: a $d$-tengely differenciális öninduktivitása, amely az $i_d$ áram munkapontbeli növekményére adott $\lambda_d$ fluxusváltozást méri.
- $L_{qq} = \frac{\partial\lambda_q}{\partial i_q}$: a $q$-tengely differenciális öninduktivitása, amely a keresztirányú telítődés mértékét tükrözi.
- $L_{dq} = \frac{\partial\lambda_d}{\partial i_q}$ és $L_{qd} = \frac{\partial\lambda_q}{\partial i_d}$: a tengelyek közötti **kereszttelítődési (cross-saturation)** induktivitások. Míg a lineáris modellben ezek értéke zérus, valós gépben nagy terhelőáramoknál abszolút értékük összemérhetővé válhat a főtengely-induktivitásokkal (mért értéke a vizsgált motorban elérheti a $\pm 26{,}7\ \mu\text{H}$-t).

A mágneses koenergia konzervatív tulajdonsága miatt a térbeli felharmonikusok átlagolása után a tenzor szimmetrikus ($L_{dq} \approx L_{qd}$).

Az álló $\alpha\beta$ koordinátarendszerbe visszatranszformált differenciális induktivitás tenzor:
$$\mathbf L_{\alpha\beta}(\mathbf i_{dq}, \theta_e) = \mathbf P(\theta_e) \mathbf L_{dq}(\mathbf i_{dq}, \theta_e) \mathbf P^T(\theta_e)$$

Alapvető szabályozástechnikai hiba a látszólagos és a differenciális induktivitás fogalmának összekeverése. A két mennyiség definíciója és viszonya:
$$L_{d,app} = \frac{\lambda_d - \Psi_{PM}}{i_d}, \qquad L_{q,app} = \frac{\lambda_q}{i_q}$$
$$L_{dd} = \frac{\partial\lambda_d}{\partial i_d}, \qquad L_{qq} = \frac{\partial\lambda_q}{\partial i_q}$$

A látszólagos induktivitás a szekáns meredekségét (a teljes áram és fluxus arányát), míg a differenciális induktivitás a görbe érintőjének lokális meredekségét jelenti. Kis áramoknál a kettő közel azonos, de mély telítésben a differenciális induktivitás drasztikusan lecsökken a látszólagos érték töredékére, amint azt a 2-5. ábra szemlélteti.

![2-5. ábra: Látszólagos és differenciális induktivitás](../outputs/figures/chapter2/fig_2_5_apparent_vs_differential_inductance.png)

*2-5. ábra: A látszólagos (szekáns, $L$) és a differenciális / inkrementális (tangens, $L^{inc}$) induktivitás geometriai értelmezése a nemlineáris mágneses telítési görbén [[15]](https://doi.org/10.1002/9781118524336).*

A differenciális induktivitás tenzor ismerete elengedhetetlen mind a pontos áramszabályozó-hangoláshoz, mind a nagyfrekvenciás szenzor nélküli pozícióbecsléshez.

A differenciális induktivitás tenzor $\mathbf L_{dq}(\mathbf i_{dq})$ elemeinek ismerete kiemelkedő gyakorlati jelentőséggel bír a nagy dinamikájú FOC szabályozókörben: egyrészt a belső áramszabályozó PI paramétereinek munkapontfüggő adaptálásához (gain scheduling) és az előrecsatolt dinamikus feszültségi szétcsatoláshoz, másrészt a kis fordulatszámú szenzor nélküli pozícióbecslés (HFI) anizotrópiamodelljéhez. Mivel a mágneses telítődés hatására a keresztirányú induktivitás ($L_{qq}$) mélyen lecsökken, a tengelyek közötti kereszttelítődés révén pedig jelentős vegyes tagok ($L_{dq}, L_{qd}$) lépnek fel, a tenzorelemek pontos leírása elengedhetetlen a stabilitás megőrzéséhez. A differenciális induktivitási felületek fékpadi azonosítási metodikáját és a mért 2D karakterisztikákat a dolgozat 3. fejezete mutatja be részletesens.



#### Vasveszteségek modellezése

A forgórész forgása során az állórész vasmagjában időben váltakozó mágneses mező alakul ki, amely hiszterézis- és örvényáram-veszteségeket hoz létre. A klasszikus $dq$ modell kizárólag a tekercselés rézveszteségét tartalmazza. Részletesebb energetikai és fluxusbecslési vizsgálatokhoz a vasveszteséget egy ekvivalens párhuzamos vasveszteségi ellenállással ($R_i$, egyes szakirodalmakban $R_c$ vagy $R_{fe}$) vesszük figyelembe a mágnesező induktivitásokkal párhuzamosan kapcsolva [[25]](https://doi.org/10.1109/PESC.2000.880554). A 2-6. ábra mutatja be a kiegészített kapcsolási vázlatot.

![2-6. ábra: Vasveszteség-ellenállással kiegészített helyettesítő kapcsolás](../outputs/figures/chapter2/fig_2_6_iron_loss_equivalent_circuit.png)

*2-6. ábra: Vasveszteség-ellenállással ($R_i$) kiegészített IPMSM d- és q-tengelyű helyettesítő kapcsolási vázlata: (a) d-tengely; (b) q-tengely, feltüntetve a kapocsáramokat ($i_{d1}, i_{q1}$), a vasveszteségi áramokat ($i_{di}, i_{qi}$) és a belső mágnesező áramokat ($i_d, i_q$) [[25]](https://doi.org/10.1109/PESC.2000.880554).*

A vasveszteségi ág bevezetése az állórészáram felbontásához vezet: a kapocsáram ($\mathbf i_{dq1}$) és a nyomatékképzésben ténylegesen részt vevő mágnesező áram ($\mathbf i_{dq}$) eltér egymástól:
$$\mathbf i_{dq1} = \mathbf i_{dq} + \mathbf i_{dq,i}$$

ahol $\mathbf i_{dq,i}$ a vasveszteségi áramvektor. Bár alacsony frekvencián a vasveszteség elhanyagolható a rézveszteség mellett, a nagy fordulatszámú mezőgyengítési tartományban és a nagyfrekvenciás feszültséginjektálás során jelentős fázistolást és amplitúdócsökkenést okozhat a kapocsfeszültség és az áramválasz között.

#### Inverter-nemidealitások és az inverter holtidő feszültségtorzítása

A villamos motort tápláló két-szintű háromfázisú feszültséginverter (Voltage Source Inverter, VSI) teljesítmény félvezetőkből (EPS hajtásokban döntően MOSFET-ekből) épül fel. Az egyes fázishidak felső és alsó kapcsolójának egyidejű vezetése a DC-közbensőkör közvetlen rövidzárlatát (shoot-through) okozná, amely azonnali hardveres meghibásodáshoz vezetne. Ennek megelőzésére a komplementer kapcsolási jelek közé egy biztonsági **inverter holtidőt ($t_d$, az ábrán $T_d$)** kell beiktatni [[26]](https://doi.org/10.1109/63.486169), [[27]](https://doi.org/10.1109/TPEL.2004.842953).

A holtidő alatt mindkét félvezető kikapcsolt állapotban van, és a fázisáram a parazita testdiódákon (vagy külső védődiódákon) keresztül kényszerül záródni. Ennek következtében a ténylegesen kimenő kapocsfeszültség polaritása kizárólag a fázisáram pillanatnyi irányától (előjelétől) függ, függetlenül az előírt PWM modulációs parancstól. A jelenséget a 2-7. ábra szemlélteti.

![2-7. ábra: Kétszintű háromfázisú inverter kapcsolási állapota és az inverter holtidő feszültségtorzítása](../outputs/figures/chapter2/fig_2_7_inverter_deadtime.png)

*2-7. ábra: Kétszintű feszültséginverter kapcsolási állapota és az inverter holtidő feszültségtorzítása: balra az egyfázisú hídág felépítése ($V_{dc}$ tápfeszültséggel); jobbra a vezérlőjelek és a tényleges kimenő feszültség torzulása a fázisáram polaritásától függő elvesztett és megszerzett feszültségterületekkel [[26]](https://doi.org/10.1109/63.486169).*

A kapcsolási periódusra ($T_s$) átlagolt kimeneti feszültséghiba fázisonként jó közelítéssel felírható:
$$\Delta u_x = u_{x,cmd} - u_{x,out} \approx \operatorname{sgn}(i_x) \cdot \left[ \frac{t_d}{T_s} U_{DC} + \Delta U_{th} \right], \qquad x \in \{a, b, c\}$$

ahol $U_{DC}$ a közbensőköri egyenfeszültség (az ábrán $V_{dc}$), $\Delta U_{th}$ a félvezetők és diódák vezetési feszültségesése, $\operatorname{sgn}(i_x)$ pedig a fázisáram előjele.

A holtidő torzító hatása az állórész koordinátarendszerben **6. rendű feszültségharmonikusokat** gerjeszt, amelyek az áramban felharmonikus hullámosságot, nyomatéklüktetést, valamint akusztikus zajt keltenek. Kis sebességű és kis feszültségű üzemben (ahol a parancsolt feszültség amplitúdója kicsi) a holtidő miatti hibafeszültség elérheti a parancsolt feszültség 10–20%-át is, ami súlyosan torzítja a paraméterazonosítást és a szenzor nélküli állapotmegfigyelést, amennyiben nem alkalmazunk holtidő-kompenzációt.

---

### 2.1.6. Nagyfrekvenciás (HF) kisjelű IPMSM motor modell

A szinkron gépek mezőorientált szabályozásához minden pillanatban ismerni kell a forgórész villamos szöghelyzetét ($\theta_e$). Közepes és nagy fordulatszámon a motor belső indukált feszültsége (Back-EMF, $\mathbf e_{\alpha\beta} \propto \omega_e \Psi_{PM}$) elegendő amplitúdóval rendelkezik ahhoz, hogy állapotmegfigyelővel a szög pontosan rekonstruálható legyen.

Amikor azonban a motor sebessége zérushoz tart ($\omega_e \to 0$), a fundamentális indukált feszültség amplitúdója nullára csökken. Álló helyzetben és kis fordulatszámon a fundamentális állapotegyenletek **elveszítik megfigyelhetőségüket (loss of observability)**: a feszültségegyenletből a forgórész szöghelyzetét tartalmazó sebességi tagok eltűnnek, és az állórész-ellenállás mérési hibája, valamint az inverter feszültségtorzítása teljesen elnyomja a hasznos jelet [[20]](https://doi.org/10.1109/28.703973), [[28]](https://doi.org/10.1109/28.887290).

Ez a felismerés motiválja a **nagyfrekvenciás feszültséginjektálás (High-Frequency Injection, HFI)** alkalmazását: a fundamentális feszültségre szándékosan egy ismert frekvenciájú és amplitúdójú nagyfrekvenciás feszültséget szuperponálunk, és a motor anizotrópiája által modulált nagyfrekvenciás áramválaszból vonjuk ki a rotor szöghelyzetét.

#### Kisjelű linearizáció a munkapont körül

A nagyfrekvenciás modell megalapozásához válasszuk szét a gép állapotváltozóit fundamentális munkaponti alapösszetevőre ($0$ index) és kis amplitúdójú nagyfrekvenciás fluktuációra ($h$ index):
$$\mathbf u_{\alpha\beta} = \mathbf u_{\alpha\beta,0} + \mathbf u_{\alpha\beta,h}, \qquad \mathbf i_{\alpha\beta} = \mathbf i_{\alpha\beta,0} + \mathbf i_{\alpha\beta,h}$$

Helyettesítsük ezt az általános $\alpha\beta$ feszültségegyenletbe, felhasználva a 2.1.5. szakaszban bevezetett differenciális induktivitás tenzort:
$$\mathbf u_{\alpha\beta,0} + \mathbf u_{\alpha\beta,h} = R_s (\mathbf i_{\alpha\beta,0} + \mathbf i_{\alpha\beta,h}) + \mathbf L_{\alpha\beta}(\mathbf i_{dq,0}, \theta_e) \frac{d(\mathbf i_{\alpha\beta,0} + \mathbf i_{\alpha\beta,h})}{dt} + \mathbf e_{\alpha\beta,0}$$

Kivonva a fundamentális munkaponti egyenletet, a tisztán nagyfrekvenciás dinamikát írhatjuk le:
$$\mathbf u_{\alpha\beta,h} = R_s \mathbf i_{\alpha\beta,h} + \mathbf L_{\alpha\beta}(\mathbf i_{dq,0}, \theta_e) \frac{d\mathbf i_{\alpha\beta,h}}{dt}$$

Ha a nagyfrekvenciás gerjesztés frekvenciája ($\omega_h = 2\pi f_h$) megfelelően magas (tipikusan $500\ \text{Hz} - 2{,}5\ \text{kHz}$, vagy a fél-PWM frekvenciának megfelelő $5\ \text{kHz}$), akkor a gerjesztési frekvencia nagyságrendekkel meghaladja a motor villamos fordulatszámát és az állórész villamos törésponti frekvenciáját:
$$\omega_h \gg \omega_e, \qquad \omega_h L_{diff} \gg R_s$$

Ebben a tartományban az állórész-ellenálláson eső feszültség elhanyagolható az induktív reaktanciához képest ($R_s \mathbf i_{\alpha\beta,h} \approx \mathbf 0$), így a nagyfrekvenciás viselkedést tisztán a differenciális induktivitás határozza meg:
$$\mathbf u_{\alpha\beta,h} \approx \mathbf L_{\alpha\beta}(\mathbf i_{dq,0}, \theta_e) \frac{d\mathbf i_{\alpha\beta,h}}{dt}$$

Diszkrét idejű mintavételezés mellett ($T_h$ hordozó-periódus alatt) a fenti differenciálegyenlet véges növekményekkel közelíthető:
$$\Delta\mathbf i_{\alpha\beta,h} \approx T_h \mathbf L_{\alpha\beta}^{-1}(\mathbf i_{dq,0}, \theta_e) \mathbf u_{\alpha\beta,h}$$

A fenti alapegyenlet teremti meg a közvetlen matematikai kapcsolatot a 2.1.5. szakaszban levezetett tenzor és a nagyfrekvenciás áramválasz között: **a motorra adott nagyfrekvenciás feszültség hatására ébredő áramnövekmény az inverz differenciális induktivitás tenzor közvetlen lenyomata.**

#### Nagyfrekvenciás anizotrópia és koordináta-rendszerek geometriai viszonya

A nagyfrekvenciás kapocsválasz és az állórész felől érzékelt differenciális impedancia fizikai vizsgálatához elengedhetetlen a motor térbeli koordináta-rendszereinek geometriai áttekintése. A 2-8. ábra szemlélteti az állórészhez rögzített ortogonális $\alpha\beta$ tengelyek, a rotorhoz kötött valós $dq$ tengelyek, valamint egy tetszőlegesen felvett vagy becsült referenciarendszer egymáshoz viszonyított térbeli szöghelyzetét.

![2-8. ábra: Becsült és valós dq tengelyek viszonya](../outputs/figures/chapter2/fig_2_8_estimated_axes.png)

*2-8. ábra: A rotorhoz kötött valós dq tengelyek, a becsült koordinátatengelyek és az állórészi αβ referenciarendszer geometriai viszonya a nagyfrekvenciás mágneses anizotrópia és impedancia leírásához [[28]](https://doi.org/10.1109/28.887290).*

Míg a jelen alfejezet célja szigorúan a villamos gép nagyfrekvenciás impedanciájának és feszültség-áram kapcsolatának egzakt modellezése, a gyakorlati megvalósítás során erre az anizotrópiára zárt hurkú helyzetbecslő algoritmusok épülnek. A rotorpozíció valós idejű követése a becsült tengelyek mentén végzett hordozófeszültség-injektálással, a válaszjelek demodulációjával és szűrésével, valamint fáziszárt hurok (PLL) alkalmazásával történik. Nehéz kormányművi manőverek és mély vasmagtelítődés esetén a kereszttelítődés ($L_{dq} \neq 0$) miatt az anizotrópia mágneses főtengelyei elfordulnak a geometriai tengelyekhez képest, ami hagyományos skalár eljárásoknál terhelésfüggő statikus szögoffszetet gerjeszt [[23]](https://doi.org/10.1109/TIA.2006.882649), [[29]](https://doi.org/10.1109/TIA.2004.834049).

Ezen zárt hurkú jelfeldolgozási eljárások, a demodulációs struktúrák, valamint a kereszttelítődésből és felharmonikusokból eredő szöghibák kompenzációja azonban már a szenzor nélküli megfigyelőtervezés tárgykörébe tartozik. A klasszikus skalár HFI demodulációt és korlátait a dolgozat 4. fejezete mutatja be, míg a teljes mért fluxustérképre épülő, kereszttelítődés-mentes irány-normalizált injektálási eljárást és a folyamatos polaritáskövetést az 5. fejezet (fejlesztett Full Flux-LUT szabályozási architektúra) fejti ki részletesen.

#### Nagyfrekvenciás parazita jelenségek és alkalmazási korlátok

A nagyfrekvenciás kisjelű motormodell érvényességét a valós hajtásban parazita fizikai effektusok határolják be, amelyeket a szabályozástervezés során figyelembe kell venni:

1. **Skin-hatás és proximity-veszteség tekercsekben:** A hordozófrekvencia növekedésével az állórész-tekercselés rézvezetőiben fellépő skin- és proximity-hatás, valamint a forgórész ritkaföldfém mágneseiben és vasmagjában gerjesztett örvényáramok miatt a nagyfrekvenciás ekvivalens ellenállás szignifikánsan meghaladja az egyenáramú ellenállást ($R_{s,hf} \gg R_s$), az effektív differenciális induktivitás pedig a frekvencia növekedésével enyhén lecsökken [[30]](https://doi.org/10.1109/TEC.2005.847953), [[31]](https://doi.org/10.1109/TIA.2008.921397).
2. **Inverter kapcsolási ringing és parazita kapacitások:** A korszerű járműipari inverterek feszültségmeredeksége ($dv/dt > 5\ \text{V/ns}$) kölcsönhatásba lép a fázisvezetők, motorhornyok és MOSFET kapcsolók szórt kapacitásaival és induktivitásaival. Ez a megahertz-es sávban csillapodó nagyfrekvenciás lengéseket (ringing) hoz létre, amely torzíthatja az analóg-digitális árammintavételezést és látszólagos szaliencia-aszimmetriát okozhat, amennyiben az injektálás és a mintavétel nincs szigorúan a PWM kapcsolási periódushoz szinkronizálva [[32]](https://doi.org/10.1109/TIA.2002.802925), [[33]](https://doi.org/10.1109/TIA.2005.844389).
3. **Akusztikus zaj és radiális rezgések:** A bejuttatott nagyfrekvenciás hordozófeszültség az állórész fogaiban periodikusan pulzáló radiális mágneses erőket gerjeszt a hordozófrekvencia és a kapcsolási frekvencia környezetében (jellemzően az $1\ \text{kHz} - 5\ \text{kHz}$-es hallható tartományban). Járműipari szervokormány alkalmazásban ez az utastérben zavaró, jól hallható sípoló akusztikus zajt okoz, amelynek mérséklésére pszeudovéletlen frekvenciamoduláció (pseudo-random HFI) vagy optimalizált amplitúdóválasztás szükséges [[34]](https://doi.org/10.1109/TPEL.2016.2569418).

Emiatt a nagyfrekvenciás kisjelű modellt és az arra épülő injektálási eljárást kizárólag a kis sebességű és álló helyzeti tartományra célszerű korlátozni, és a fordulatszám növekedésével mielőbb át kell adni az állapotbecslést a sima, csendes fundamentális belső indukált feszültség alapú állapotmegfigyelőnek.

---

## 2.2. Hivatkozott szakirodalom a 2. fejezethez

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff, and S. Pekarek, [*"Analysis of Electric Machinery and Drive Systems,"*](https://doi.org/10.1002/9781118524336) 3rd ed., Piscataway, NJ: IEEE Press / Wiley, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul, [*"Control of Electric Machine Drive Systems,"*](https://doi.org/10.1002/9780470876541) Piscataway, NJ: IEEE Press / Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman, and T. W. Neumann, [*"Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives,"*](https://doi.org/10.1109/TIA.1986.4504786) IEEE Transactions on Industry Applications, vol. IA-22, no. 4, pp. 738–747, Jul./Aug. 1986, doi: [10.1109/TIA.1986.4504786](https://doi.org/10.1109/TIA.1986.4504786).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa, and K. Taniguchi, [*"Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity,"*](https://doi.org/10.1109/28.60058) IEEE Transactions on Industry Applications, vol. 26, no. 5, pp. 866–871, Sep./Oct. 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/28.739016)** W. L. Soong and T. J. E. Miller, [*"Field-weakening performance of interior permanent-magnet motors,"*](https://doi.org/10.1109/28.739016) IEEE Transactions on Industry Applications, vol. 34, no. 6, pp. 1303–1309, Nov./Dec. 1998, doi: [10.1109/28.739016](https://doi.org/10.1109/28.739016).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley and R. D. Lorenz, [*"Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds,"*](https://doi.org/10.1109/28.703973) IEEE Transactions on Industry Applications, vol. 34, no. 4, pp. 784–789, Jul./Aug. 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[21]](https://doi.org/10.1109/TPEL.2008.2002394)** I. Boldea, M. C. Paicu, and G.-D. Andreescu, [*"Active Flux Concept for Motion-Sensorless Unified AC Drives,"*](https://doi.org/10.1109/TPEL.2008.2002394) IEEE Transactions on Power Electronics, vol. 23, no. 5, pp. 2612–2618, Sep. 2008, doi: [10.1109/TPEL.2008.2002394](https://doi.org/10.1109/TPEL.2008.2002394).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki, and S. Okuma, [*"An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors,"*](https://doi.org/10.1109/TIE.2003.809391) IEEE Transactions on Industrial Electronics, vol. 50, no. 2, pp. 288–295, Apr. 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[23]](https://doi.org/10.1109/TIA.2006.882649)** P. Guglielmi, M. Pastorelli, and A. Vagati, [*"Cross-saturation effects in IPM motors and related impact on sensorless control,"*](https://doi.org/10.1109/TIA.2006.882649) IEEE Transactions on Industry Applications, vol. 42, no. 6, pp. 1516–1522, Nov./Dec. 2006, doi: [10.1109/TIA.2006.882649](https://doi.org/10.1109/TIA.2006.882649).
* **[[24]](https://doi.org/10.1109/IAS.1998.732258)** N. Bianchi and S. Bolognani, [*"Magnetic models of saturated interior permanent magnet motors based on finite element analysis,"*](https://doi.org/10.1109/IAS.1998.732258) in Conference Record of the 1998 IEEE Industry Applications Conference (IAS), St. Louis, MO, USA, vol. 1, pp. 38–45, 1998, doi: [10.1109/IAS.1998.732258](https://doi.org/10.1109/IAS.1998.732258).
* **[[25]](https://doi.org/10.1109/PESC.2000.880554)** N. Urasaki, T. Senjyu, and K. Uezato, [*"A novel calculation method for iron loss resistance of permanent magnet synchronous motors,"*](https://doi.org/10.1109/PESC.2000.880554) in IEEE 31st Annual Power Electronics Specialists Conference (PESC), Galway, Ireland, vol. 3, pp. 1653–1658, 2000, doi: [10.1109/PESC.2000.880554](https://doi.org/10.1109/PESC.2000.880554).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi and S.-K. Sul, [*"Inverter output voltage synthesis using novel dead time compensation,"*](https://doi.org/10.1109/63.486169) IEEE Transactions on Power Electronics, vol. 11, no. 2, pp. 221–227, Mar. 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[27]](https://doi.org/10.1109/TPEL.2004.842953)** N. Urasaki, T. Senjyu, K. Uezato, and T. Funabashi, [*"Dead-time compensation for permanent magnet synchronous motor with carrier-frequency component of inverter output voltage,"*](https://doi.org/10.1109/TPEL.2004.842953) IEEE Transactions on Power Electronics, vol. 20, no. 2, pp. 445–453, Mar. 2005, doi: [10.1109/TPEL.2004.842953](https://doi.org/10.1109/TPEL.2004.842953).
* **[[28]](https://doi.org/10.1109/28.887290)** F. Briz, M. W. Degner, and R. D. Lorenz, [*"Analysis and synthesis of saliency-based sensorless control of permanent magnet machines,"*](https://doi.org/10.1109/28.887290) IEEE Transactions on Industry Applications, vol. 36, no. 6, pp. 1724–1735, Nov./Dec. 2000, doi: [10.1109/28.887290](https://doi.org/10.1109/28.887290).
* **[[29]](https://doi.org/10.1109/TIA.2004.834049)** H. Kim and S.-K. Sul, [*"A new approach for position sensorless control of interior permanent-magnet synchronous motor using high-frequency voltage injection,"*](https://doi.org/10.1109/TIA.2004.834049) IEEE Transactions on Industry Applications, vol. 40, no. 5, pp. 1378–1387, Sep./Oct. 2004, doi: [10.1109/TIA.2004.834049](https://doi.org/10.1109/TIA.2004.834049).
* **[[30]](https://doi.org/10.1109/TEC.2005.847953)** N. Bianchi, S. Bolognani, and F. Luise, [*"Analysis and Design of a PM Brushless Motor for High-Speed Operations,"*](https://doi.org/10.1109/TEC.2005.847953) IEEE Transactions on Energy Conversion, vol. 20, no. 3, pp. 629–637, Sep. 2005, doi: [10.1109/TEC.2005.847953](https://doi.org/10.1109/TEC.2005.847953).
* **[[31]](https://doi.org/10.1109/TIA.2008.921397)** F. Briz, M. W. Degner, J. M. Guerrero, and A. B. Diez, [*"Temperature Estimation in Inverter-Fed Machines Using High-Frequency Carrier Signal Injection,"*](https://doi.org/10.1109/TIA.2008.921397) IEEE Transactions on Industry Applications, vol. 44, no. 3, pp. 799–808, May/Jun. 2008, doi: [10.1109/TIA.2008.921397](https://doi.org/10.1109/TIA.2008.921397).
* **[[32]](https://doi.org/10.1109/TIA.2002.802925)** A. F. Moreira, T. A. Lipo, G. Venkataramanan, and S. Bernet, [*"High-frequency modeling for cable and induction motor overvoltage studies in long cable drives,"*](https://doi.org/10.1109/TIA.2002.802925) IEEE Transactions on Industry Applications, vol. 38, no. 5, pp. 1297–1306, Sep./Oct. 2002, doi: [10.1109/TIA.2002.802925](https://doi.org/10.1109/TIA.2002.802925).
* **[[33]](https://doi.org/10.1109/TIA.2005.844389)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón, and R. D. Lorenz, [*"Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods,"*](https://doi.org/10.1109/TIA.2005.844389) IEEE Transactions on Industry Applications, vol. 41, no. 2, pp. 618–626, Mar./Apr. 2005, doi: [10.1109/TIA.2005.844389](https://doi.org/10.1109/TIA.2005.844389).
* **[[34]](https://doi.org/10.1109/TPEL.2016.2569418)** G. Wang, L. Yang, G. Zhang, X. Zhang, and D. Xu, [*"Comparative Investigation of Pseudorandom High-Frequency Signal Injection Schemes for Sensorless IPMSM Drives,"*](https://doi.org/10.1109/TPEL.2016.2569418) IEEE Transactions on Power Electronics, vol. 32, no. 3, pp. 2123–2132, Mar. 2017, doi: [10.1109/TPEL.2016.2569418](https://doi.org/10.1109/TPEL.2016.2569418).
