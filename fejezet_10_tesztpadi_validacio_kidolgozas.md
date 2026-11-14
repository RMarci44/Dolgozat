# 10. Kísérleti tesztpadi validáció, eredmények és konklúziók

A 8. fejezet levezette a teljes fluxustérképre épülő hibrid szenzor nélküli helyzetbecslő elméleti és algoritmikus felépítését, a 9. fejezet (9.6. alfejezet) pedig zárt hurkú Model-in-the-Loop (MIL) szimulációban vizsgálta a működését és paraméterérzékenységét; a $-10\%$-os fluxusperturbáció sikertelen esetet is okozott. A valós járműipari elektronikus vezérlőegység (ECU) és a kéttekercselésű villamos szervokormány-próbapad (EPS tesztpad) vizsgálatainak értékelését négy fizikai és beágyazott rendszertechnikai szempont szervezi, elkülönítve a méréssel értékelt jellemzőket a további vizsgálatot igénylő hatásoktól:

1. **Kemény valós idejű és memóriavédelmi korlátok:** a célhardver $100\ \mu\text{s}$-os gyors megszakítási rutinja közvetlenül a félbeszakított operációsrendszer-taszk $1024\ \text{B}$ méretű, hardveres memóriavédelmi egységgel (MPU) őrzött vermén (stackjén) fut, miközben ugyanazon a processzormagon mindkét háromfázisú tekercsrendszer mezőorientált szabályozását és a szenzor nélküli megfigyelőt is végre kell hajtania.
2. **Periféria-időzítés és mintavételi fázishelyesség:** a valós mikrovezérlő időzítő- és A/D-átalakító perifériái (GTM–ADC–DMA lánc), valamint a referencia-szögszenzor szinkron soros (SPI/FSYNC) kommunikációja véges, mikroszekundumos nagyságrendű fizikai késleltetésekkel rendelkeznek, amelyek közvetlenül befolyásolják a feszültség–áram összerendelést [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[33]](https://doi.org/10.1109/TIA.2005.844411).
3. **Nagyfrekvenciás vasveszteségi és horony-felharmonikus hatások:** a $2{,}5\ \text{kHz}$-es HFI-vivőfrekvencián [[71]](https://doi.org/10.1109/TIA.2011.2126552) a feltételezett örvényáramú árnyékolás, valamint a 12 állórészhorony (24 tekercsoldal) és 8 pólus geometriai kölcsönhatása ($6\theta_e$ térbeli felharmonikus) módosíthatja a 6. fejezetben kvázistatikus forgó méréssel azonosított differenciális induktivitás-felületeket [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876).
4. **Zárt hurkú működés a vizsgált tartományban:** a hajtásnak valós inverter-nemlinearitások [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169), termikus hatások és mechanikai fogazási nyomaték mellett is szinkronvesztés nélkül kell működnie [[77]](https://doi.org/10.1109/TAC.2012.2186179), [[87]](https://doi.org/10.3390/electronics15163526) $0\ \text{min}^{-1}$ álló helyzettől és $25\ \text{N}\,\text{m}$ ($182{,}5\ \text{A}$) csúcsnyomatéktól egészen a $\pm 4000\ \text{min}^{-1}$-es mezőgyengítési fordulatszám-tartományig.

A fejezet a próbapadi méréseket három fő sorozatban értékeli: az M1 mérési sorozat az átfogó hibrid működést, az M2 mérési sorozat a széles áram- és sebességtartományt, az M3 mérési sorozat a nagy sebességű működést és a visszacsatolásváltást vizsgálja. Az M4–M7 kiegészítő sorozatok eltérő beállításokkal készült összehasonlító felvételek. A 10.1. alfejezet a mérőláncot és a referencia-szögmérést, a 10.2. a statikus veremigényt és a naplózott számítási terhelést, a 10.3. a szöghiba statisztikáját tárgyalja. A 10.4. az üzemi profilokat, a 10.5. a szimuláció és a mérés összevetését, a feladatkiírás nyolc pontjához tartozó bizonyítékokat és a továbbfejlesztési irányokat foglalja össze. A szimulációs és mérési trajektóriák nem párosítottak, ezért az összevetés nem számszerű egyezést állít.

---

## 10.1. A kísérleti próbapad, a mérőlánc és a referencia-szögképzés

### 10.1.1. A kéttekercselésű EPS-próbapad és az XCP-adatgyűjtés felépítése

A kísérleti mérések a 10-1. ábra (a) paneljén vázolt laboratóriumi EPS-motortesztpadon történtek. A vizsgált gép a 6. fejezetben is szereplő, $p=4$ póluspárú, 12 állórészhornyú (24 tekercsoldalas), két független háromfázisú tekercsrendszerrel kivitelezett forgórész-belső állandómágneses szinkronmotor (IPMSM), amelynek tengelyéhez közvetlen mechanikai kuplungon keresztül egy sebesség- vagy nyomatékszabályozott aktív terhelő dinamométer kapcsolódik. A két tekercsrendszert egy közös hűtőbordára integrált, két háromfázisú MOSFET-hídból, hidanként három félhídból álló járműipari teljesítményfokozat táplálja.

A szabályozó és megfigyelő algoritmusokat egy Infineon AURIX **TriCore TC36x** típusú, $f_{\mathrm{CPU}}=300\ \text{MHz}$ órajelű, lebegőpontos társprocesszorral (FPU) ellátott többmagos járműipari mikrovezérlő futtatja. A szoftver az AUTOSAR architektúra komplex eszközmeghajtó (Complex Device Driver) rétegében helyezkedik el. A belső állapotváltozók, fázisáramok, becsült és mért szögek valós idejű rögzítése Vector CANape környezetben, XCP-protokollon keresztül történt, egyidejűleg használva a $100\ \mu\text{s}$-os ($10\ \text{kHz}$-es) gyors megszakítási rasztert és a $2\ \text{ms}$-os ($500\ \text{Hz}$-es) telemetriai rasztert.

![10-1. ábra: A kísérleti próbapad felépítése és a felhasznált mérések](<abrak/figures/chapter10/fig_10_1_bench_setup_and_timing.png>)

*10-1. ábra: A kísérleti EPS-mérőlánc és a felhasznált mérések. (a) A kéttekercselésű IPMSM, az aktív dinamométer, az AURIX TriCore TC36x ECU, a TLE5014 referencia-szögszenzor és a CANape XCP adatgyűjtés kapcsolata. (b) HFI és SMO állapotminták száma szorozva a névleges $2\ \text{ms}$ raszterrel. A mintaszámalapú időmutató a mért állapotidőtől és a fájl hosszától külön értelmezendő; a két visszacsatolási mód itt összevont.*

### 10.1.2. A GTM–ADC mintavételi fázis és a referencia-szögszenzor késleltetése

Az első próbapadi mérés (M6, $25{,}4\ \text{s}$) rávilágított arra, hogy amikor a megfigyelő a $100\ \mu\text{s}$-os áramintervallumhoz tisztán az egyetlen korábbi PWM-ciklus feszültségét ($w_u=1{,}0$) rendelte hozzá, a HFI normált illesztési költsége $\bar J\approx 0{,}18\ldots 0{,}20$ értéken állt be (szemben a szimulációs $\bar J<0{,}01$ értékkel), a becsült szög pedig körülbelül $17^\circ$-os állandósult eltolódást mutatott. A GTM–ADC időzítés korábbi vizsgálata $t_{\mathrm{ADC}}=51{,}8\ \mu\text{s}$ indítási időt és hozzávetőleg $\tau_{\mathrm{conv}}=5{,}0\ \mu\text{s}$ analóg szűrési és konverziós késleltetést vett alapul. Ezekkel a feszültségablakhoz használt effektív időpont:

$$
t_{\mathrm{sample}}=t_{\mathrm{ADC}}+\tau_{\mathrm{conv}}
\approx 51{,}8\ \mu\text{s}+5{,}0\ \mu\text{s}=56{,}8\ \mu\text{s}
\quad\Longrightarrow\quad
w_u=\frac{t_{\mathrm{sample}}}{T_s}=0{,}568.
\tag{10.1}
$$

A (8.12) szerinti $\bar{\mathbf u}_m=0{,}432\,\mathbf u_{m+1}+0{,}568\,\mathbf u_m$ súlyozás az árammintavételhez tartozó feszültség-időablakot közelíti. Előzetes megfigyelések szerint a korrekció után $\bar J=0{,}004\ldots 0{,}006$ költség adódott és a $\sim 17^\circ$-os statikus eltolódás megszűnt. E közlések előzetes megfigyelésként értelmezhetők: számszerű reprodukciójuk és önálló összehasonlító igazolásuk diagnosztikai szöghibát is rögzítő felvételt igényelne, míg az M6 ilyen csatorna nélkül készült. A 10-1. ábra a mérőláncot és a mintaszámalapú időmutatókat szemlélteti.

Az ADC-indítás, a fizikai mintavételi apertúra, a szűrő késleltetése és a konverzió befejezése különböző időfogalmak. A $56{,}8\ \mu\text{s}$ így alkalmazott effektív modellérték, nem a fizikai mintavételi időpont független méréssel igazolt meghatározása.

A szenzor nélküli becslő pontosságának kiértékeléséhez a tengelyre szerelt **TLE5014** óriás mágneses ellenállású (GMR) szögszenzor szolgáltatja a fizikai referenciát. Egy korábbi M5-kiértékelés a diagnosztikai szöghibára közel $+0{,}25^\circ / (100\ \text{min}^{-1})$ sebességfüggő meredekséget közölt; az akkori diagnosztikai jel pontos kompenzációs állapota külön ellenőrzést igényel. A történeti magyarázat a $\theta^+$ kimenet $0{,}5\,T_s=50\ \mu\text{s}$ előrebecslése mellett a referenciaútra körülbelül $\tau_{\mathrm{SPI}}=101{,}8\ \mu\text{s}$ késleltetést feltételezett. Ezek összege a diagnosztikában alkalmazott közelítés:

$$
\tau_{\mathrm{diag}}=0{,}5\,T_s+\tau_{\mathrm{SPI}}\approx 1{,}5\,T_s=150\ \mu\text{s},
\qquad
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\theta^+-1{,}5\,\omega^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{10.2}
$$

Négy póluspár és mechanikai fordulatszám mellett $0{,}25^\circ / (100\ \text{min}^{-1})$ villamos szögmeredekség körülbelül $104\ \mu\text{s}$ ekvivalens időkülönbségnek felel meg; $150\ \mu\text{s}$ pedig $0{,}36^\circ / (100\ \text{min}^{-1})$ meredekségnek. A két szám ezért nem azonos nyers jelre vonatkozó, egymással közvetlenül összhangban álló mérésként kezelendő. A diagnosztikai definíció és az időbélyegek visszakövetése nélkül a meredekségből a szenzorút késése önállóan nem határozható meg. A kompenzáció utáni $<0{,}015^\circ / (100\ \text{min}^{-1})$ meredekségre vonatkozó korábbi közlés is további, azonosított konfigurációval végzett reprodukciót igényel.

Az M5 archivált felvételén a fenti meredekség nagyságrendje külön regresszióval ellenőrizhető. A közös, névlegesen $2\ \text{ms}$-os időalapon a szenzor nélküli SMO-állapotot, a $\pm2000\ \text{min}^{-1}$ tartományt és a $90^\circ$-nál kisebb abszolút diagnosztikai szöghibát választva az eltérés és a mechanikai fordulatszám lineáris illesztése kis áramnál ($|i_q|<5\ \text{A}$) $0{,}257^\circ / (100\ \text{min}^{-1})$ meredekséget adott ($21\,717$ minta, $R^2=0{,}943$). A $35\le|i_q|<180\ \text{A}$ csoportban $0{,}224^\circ / (100\ \text{min}^{-1})$ adódott ($9693$ minta, $R^2=0{,}890$). A szögfeltétel az utóbbi csoportból egy mintát zárt ki. Az illesztés tranzienseket is tartalmaz, az egymást követő minták nem független kísérletek, és az áramtartományok nem azonosak a korábbi közlés nyomaték szerinti kiválasztásával. A számítás a rögzített diagnosztikai jel sebességfüggését mutatja, nem a referencia-szenzor független késleltetésmérését.

---

A beépített, két mérőlapkás Infineon TLE5014SP16D szögadó SSC/SPI-kimenetű, 15 bites abszolút szögértéket szolgáltat (Rev. 1.0, 2019. május 9., 1. oldal) [[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212). A regiszterfelbontás $360^\circ/32\,768=0{,}011^\circ$ mechanikai ($0{,}044^\circ$ villamos), ami nem azonos a szögpontossággal. A villamos nullpontot a végsori mechanikai eltolás és a tekercsrendszeri fáziseltolás kalibrációja állítja be. A kettős kivitel adatlapja a nem módosított paraméterekre az SP-alapadatlapot rendeli érvényesnek. A TLE5014SP16 E0002 Rev. 1.1 adatlapjának 3-11. táblázata (2019. április 4., 15. oldal) gyári állapotban, külön linearizáló keresőtábla nélkül legfeljebb $0{,}8^\circ$ mechanikai hibát ad meg statikus mágneses térre ($-40\ldots85\,{}^\circ\text{C}$, $33\ldots50\ \text{mT}$) [[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf). Forgó térben késleltetési hiba is fellép. Négy póluspárnál a mechanikai hiba négyszeres villamos hibaként jelenik meg, ezért a diagnosztikai szöghiba a referencia saját maradó hibáját is tartalmazza.

A nyomatékmérő Kistler 4503B sorozatú, $50\ \text{N}\,\text{m}$ méréshatárú, $12\,000\ \text{min}^{-1}$ névleges fordulatszámú, $2\times8192$ imp./ford. szög- és fordulatszám-jeladóval. A 4503B\_000-767e-12.22 adatlap 3. oldali, méréshatár-specifikus táblázata szerint az 1:1 tartományban $0{,}05$ pontossági osztályú: a linearitási hiba és az ismételhetőség a teljes méréshatár $\pm0{,}05\%$-án belül van. A 2. oldali általános specifikáció $10\ \text{kHz}$-en $220\ \mu\text{s}$ alatti csoportkésleltetést ad meg [[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf). Ezek a mérőperem adatai, a CAN-os konverziót és az $5{,}93\ \text{ms}$-os mintaközt tartalmazó teljes lánc bizonytalanságát nem jellemzik.

## 10.2. Beágyazott mikrokontrolleres megvalósítás, futási idő és veremigény

### 10.2.1. A gyors motorvezérlő megszakítás statikus veremkerete

A $100\ \mu\text{s}$-os motorvezérlő megszakítás 1-es kategóriájú (CAT1) gyors megszakítás, amely a félbeszakított operációsrendszer-taszk vermén fut. A veremfoglalás ezért a megszakított taszk és az RTOS kontextusmentés helyfoglalásán **felül** jelentkezik. Az abszolút szabad tartalék meghatározásához a megszakított taszk pillanatnyi veremmélységének külön rögzítése is szükséges, ami a CANape-felvételek adatköre mellett további mérést igényel.

A statikus keretméreteket a lefordított objektumfájlok gépi kódjának visszafejtésével, az explicit veremmutató-csökkentő utasításokból határoztuk meg. A HighTec 4.9.4.1 eszközzel kiolvasott kilenc függvénykeret mérete egyezik a rendelkezésre álló szerelői listák értékeivel. Az objektumok, az eszközváltozat és az eredmények összerendelése a reprodukciós háttéranyag része.

Az archivált mérési felvételek és a statikus elemzéshez használt objektumfájlok külön azonosított adatforrások. A méréskor használt programváltozat és a visszafejtett objektumokból felépíthető változat azonossága további igazolást igényel. A két vizsgálat eredményeit e korláttal együtt kell értelmezni.

A vizsgált hívási útvonalakon az alábbi függvénykeretek összege:
$$
S_{\mathrm{HFI}}=96+128+24=248\ \text{B},
\qquad
S_{\mathrm{SMO}}=96+88+40=224\ \text{B},
\tag{10.3}
$$
ahol a gyors motorvezérlő kerete $96\ \text{B}$, a HFI-becslésé $128\ \text{B}$, azon belül a jelöltpálya integrálásáé $24\ \text{B}$. Az SMO számítása $88\ \text{B}$-ot, középponti modellkiértékelése további $40\ \text{B}$-ot foglal. A koordinátorfrissítés és a két előtöltő eljárás külön kerete $0\ \text{B}$; az áramszabályozó egy másik hívási ágon $32\ \text{B}$-ot használ. Az összegek csak a felsorolt útvonalakra vonatkoznak: a megszakítás összes lehetséges ágának és a megszakított taszk veremmélységének felső korlátját ez a vizsgálat nem igazolja.

**10-1. táblázat: A gyors motorvezérlés statikus veremkeretei a lefordított objektumok elemzése alapján.**

| Számítási egység / hívási lánc | Keret [B] |
|:---|:---:|
| Gyors motorvezérlés | 96 |
| Áramszabályozás | 32 |
| Koordinátorfrissítés | 0 |
| HFI-becslés | 128 |
| jelöltpálya-integrálás | 24 |
| HFI-előtöltés | 0 |
| SMO-becslés | 88 |
| középponti modellkiértékelés | 40 |
| SMO-előtöltés | 0 |
| **Gyors motorvezérlés HFI hívási lánc** | **248** |
| **Gyors motorvezérlés SMO hívási lánc** | **224** |

Az $1024\ \text{B}$-os, memóriavédelemmel őrzött taszkverem megadott konfigurációs méret. A szabad tartalék, a teljes veremhasználat és az optimalizálás előtti változatokkal való összevetés külön, reprodukálható mérést igényel.

![10-2. ábra: A gyors motorvezérlés statikus veremkeretei és a mért CPU-terhelés](<abrak/figures/chapter10/fig_10_2_ecu_stack_and_cpuload.png>)

*10-2. ábra: Beágyazott erőforrás-felhasználás az AURIX TriCore TC36x célhardveren. (a) A gyors motorvezérlés megszakításában futó saját hívási láncok statikus keretmérete (HFI: $248\ \text{B}$, SMO: $224\ \text{B}$, Áramszabályozás: $32\ \text{B}$ külön ágon); a megszakított taszk és az RTOS kontextusmentés helyfoglalása ezen felül jelentkezik. (b) A számítási terhelés jel átlaga HFI és SMO állapotban, valamint csúcsértéke a három fő mérésen (M1, M2, M3).*

### 10.2.2. CPU-terhelés a mért állapotokban

A naplózott terhelési mutató az első tekercsrendszer gyorsfeldolgozási idejének és egy 30 000 számlálólépéses referencia-időnek a hányadosából képződik. A rendszeridőzítő névleges konfigurációjában a $24\ \text{MHz}$-es referencia, a $300\ \text{MHz}$-es PLL és a hárommal osztott időzítő-órajel $100\ \text{MHz}$-es számlálást ad; ebből $3{,}0\ \mu\text{s}/\%$ skála következik. A futás közbeni órajel nincs külön regiszterkiolvasással vagy időméréssel igazolva. A mutató ezért még a névleges konfiguráció mellett sem a $100\ \mu\text{s}$-os ciklus százalékát jelenti. A (10.4) összefüggésben a terhelési mutató jelölése $c_{\mathrm{CPU}}$:

$$
t_{\mathrm{H1}}\ [\mu\text{s}]=3{,}0\cdot c_{\mathrm{CPU}}\ [\%].
\tag{10.4}
$$

A jel az első tekercsrendszer időigényét jellemzi. A teljes ciklus tartalékának meghatározásához az ISR teljes futási idejét, benne a szögbeolvasást és mindkét tekercsrendszer feldolgozását is mérni kell. A három fő mérésen az átlagos terhelés $10{,}0\ldots 10{,}3\%$ ($30{,}0\ldots 31{,}0\ \mu\text{s}$), a csúcs mindhárom mérésen $13\%$ ($39\ \mu\text{s}$). Állapotonként a HFI üzem átlaga $10{,}9\ldots 11{,}1\%$ (csúcs $13\%$), az SMO üzemé $9{,}2\%$ (csúcs $12\%$) volt (10-2. ábra (b) panel).

**10-2. táblázat: A naplózott számítási terhelés statisztikája a fő mérési sorozatokban.**

| Mérés | Utolsó időbélyeg [s] | Gyors minta ($100\ \mu\text{s}$) | Átlag [%] | Csúcs [%] |
|:---|:---:|:---:|:---:|:---:|
| M1 | 114,70 | 1 143 950 | 10,15 | 13 |
| M2 | 152,64 | 1 522 155 | 10,33 | 13 |
| M3 | 60,27 | 599 953 | 10,02 | 13 |

---

## 10.3. Szöghiba-statisztika és a mérések korlátai

A szöghiba-statisztikák a rögzített, véges értékű minták azonos súlyú átlagát, populációs szórását, RMS-értékét és abszolút maximumát használják. A visszacsatolás módját a megfigyelő állapotától külön kell azonosítani. Szenzor nélküli mintának csak a becsült szöggel visszacsatolt szabályozás mintái számítanak; a referencia-szenzor szögével működő szabályozás mintái külön csoportot alkotnak. Az összesített diagnosztikai statisztika mindkettőt tartalmazza; az ábrákon a szenzor nélküli kiválasztást külön jelöljük.

A gyors CPU-csatornához a lassú állapot csak a közös időablakban, oksági, legfeljebb $3\ \text{ms}$ korú tartással rendelhető hozzá. Az így nem hozzárendelhető minták az állapotonkénti CPU-statisztikából kimaradnak, az összesített CPU-átlagból nem. A CPU-ábra állapotonkénti diagnosztika, a visszacsatolási módtól független csoportosítással.

Az állapotonkénti mintaszám és a névleges $2\ \text{ms}$ raszter szorzata **megfigyelt névleges mintázási idő**, nem eltelt állapotidő. A feldolgozás nem tölti ki a hézagokat; a legnagyobb rögzített lassú mintaköz $10{,}30\ \text{ms}$. A gyors és lassú csatornák időablakai sem azonosak, ezért minden csatorna saját időbélyegeivel értékelendő. A pontos ablakokat, kizárásokat és hézagokat a 12.2. függelék rögzíti.

### 10.3.1. A szöghiba eloszlása nagy áramon (M2)

A referencia-szögszenzorhoz mért $\Delta\theta_{\mathrm{diag}}$ diagnosztikai szöghibát a legszélesebb áramtartományú mérésen (M2, $\pm4007{,}7\ \text{min}^{-1}$, $i_q=-113{,}6\ldots+214{,}3\ \text{A}$, aktív közös középszögű hatodik harmonikus korrekció) a visszacsatolás szerint külön kell értelmezni. A $45\,139$ HFI mintából $874$ ($1{,}94\%$) szenzoros visszacsatolás mellett keletkezett; ezeket a szenzor nélküli statisztika nem tartalmazza. A kiválasztott $44\,265$ HFI mintán az átlag $+1{,}67^\circ$, a szórás $3{,}30^\circ$, az RMS $3{,}70^\circ$, az abszolút maximum $21{,}24^\circ$. A $30\,933$ SMO minta mind szenzor nélküli: átlaguk $+2{,}27^\circ$, szórásuk $3{,}19^\circ$, RMS-értékük $3{,}91^\circ$, abszolút maximumuk $27{,}39^\circ$. A 10-3. ábra csak ezeket a szenzor nélküli mintákat mutatja. Az áramfüggő sávátlagok **terhelésfüggő eltolódást** jeleznek; a sávonkénti átlag nem pillanatnyi hibakorlát.

A megfelelő gyors csatornák rögzített mintáiban a normál üzemi állapot és a nulla hibakód aránya $100\%$ volt; a megállapítás érvényessége a naplózott mintákra korlátozódik.

A szenzoros HFI csoport külön diagnosztikai adatait és a teljes pontosságú statisztikákat a reprodukciós háttéranyag tartalmazza; ezek nem a szenzor nélküli szabályozás eredményei.

![10-3. ábra: A szöghiba eloszlása és áramfüggése az M2 mérésen](<abrak/figures/chapter10/fig_10_3_startup_polarity_and_high_torque_hfi.png>)

*10-3. ábra: Szöghiba az M2 mérésen, kizárólag szenzor nélküli visszacsatolás mellett. (a) HFI és SMO hisztogram, a teljes kiválasztott hibaterjedelemmel. (b) Sávonkénti átlag és szórás $25\ \text{A}$ széles áramintervallumokban; csak legalább $50$ mintás sávok láthatók.*

Az állóhelyzeti indulási pólusfelismerés sikerarányának meghatározása külön, az indulási eseményekre irányuló kiértékelést igényel.

### 10.3.2. Az átlagos szöghiba áram- és sebességfüggése

A 10-4. ábra (a) panelje a három fő mérés szenzor nélküli HFI és SMO mintáinak áramintervallumonkénti átlagát, a (b) panel az M2 mérés szenzor nélküli mintáinak fordulatszám-intervallumonkénti szórását mutatja. Az intervallumok a teljes rögzített koordinátatartományt lefedik: az M3 mérés áramtengelyén $-225\ldots225\ \text{A}$, a két nagy sebességű mérés fordulatszám-tengelyén $-4500\ldots4500\ \text{min}^{-1}$ a szélső sávhatár. A (c) panel ezzel szemben szándékosan **összesített diagnosztika**, visszacsatolási mód szerinti szűrés nélkül.

A reprodukciós háttéranyag minden sáv határát, mintaszámát, átlagát, szórását, RMS-értékét és abszolút maximumát tartalmazza. Az $50$ mintánál ritkább sávok nem kerülnek az ábrára: az M2 SMO-áramfüggő paneljén $4$, az M3 összevont áramfüggő paneljén $35$ minta marad így ki. A többi sávdiagramnál nincs ritkaság miatti kihagyás; sávhatáron kívüli kiválasztott vagy hisztogramból kimaradó minta nincs. A szenzoros és a más állapotú mintákat külön, meghatározott kiválasztási feltétel zárja ki; számukat a háttéranyag ugyancsak rögzíti.

**10-3. táblázat: Összesített diagnosztikai szöghiba állapotonként, visszacsatolási mód szerinti szűrés nélkül.**

| Mérés | HFI mintaszám × 2 ms [s] | HFI átlag / szórás [°] | SMO mintaszám × 2 ms [s] | SMO átlag / szórás [°] |
|:---|:---:|:---:|:---:|:---:|
| M1 | 65,588 | +1,58 / 4,93 | 47,594 | +1,67 / 2,07 |
| M2 | 90,278 | +1,66 / 3,27 | 61,866 | +2,27 / 3,19 |
| M3 | 25,742 | +0,26 / 6,18 | 33,884 | −0,12 / 5,71 |
| M4 | 12,658 | −0,35 / 2,43 | – | – |
| M5 | 64,500 | −0,46 / 4,15 | 94,742 | +2,11 / 4,32 |
| M7 | 179,018 | −0,85 / 6,72 | – | – |
| M6 | 25,394 | nincs szöghibacsatorna | – | – |

A $H_6$ térbeli felharmonikus elnyomásának és a közös középszögű korrekció próbapadi hatásának számszerűsítése célzott összehasonlítást igényel; a 9. fejezetben e hatást eltérő MIL-vizsgálatok eredményei jellemzik.

![10-4. ábra: A szöghiba áram-, sebesség- és mérésfüggése](<abrak/figures/chapter10/fig_10_4_lut_calibration_and_center_h6_bench.png>)

*10-4. ábra: (a) A három fő sorozat szenzor nélküli HFI/SMO mintáinak áramfüggő átlaga. (b) Az M2 szenzor nélküli HFI- és SMO-mintáinak sebességfüggő szórása. Egy sáv megjelenítéséhez legalább $50$ minta szükséges. (c) Összesített diagnosztikai szórás a visszacsatolás módjától függetlenül, az M1–M7 sorozatokon.*

---

## 10.4. Kísérleti validáció a vizsgált üzemi tartományban

### 10.4.1. A teljes validációs profil (M1)

A hibrid HFI + SMO működés átfogó próbapadi mérése az M1 ($114{,}70\ \text{s}$, $1\,143\,950$ gyors minta $100\ \mu\text{s}$-on és $56\,612$ lassú minta $2\ \text{ms}$-on, $-2011\ldots+2008\ \text{min}^{-1}$, $i_q=-115{,}9\ldots+164{,}1\ \text{A}$). A 10-5. ábra a mérés időfüggvényeit mutatja.

A mérés főbb eredményei:
1. **Naplózott állapot:** a normál üzemi állapot és a nulla hibakód a gyors minták $100\%$-ában fennállt. A lassú megfigyelőállapot-mintákban nem szerepelt újrazárás; az esetleges rövidebb állapotváltozások e mintavétellel nem zárhatók ki.
2. **HFI $\leftrightarrow$ SMO átváltások:** a megfigyelő állapota többször váltott a $3$ (HFI) és az $5$ (SMO) között. A teljes profilt a 10-5., két mintavételi részletét a 10-7. ábra mutatja; a lassú naplózás nem méri közvetlenül a szubmilliszekundumos belső átmenetet.
3. **Szöghiba:** a $32\,794$ HFI és $23\,797$ SMO minta mind szenzor nélküli visszacsatolás mellett keletkezett. HFI: átlag $+1{,}58^\circ$, szórás $4{,}93^\circ$, RMS $5{,}17^\circ$, abszolút maximum $18{,}34^\circ$; SMO: átlag $+1{,}67^\circ$, szórás $2{,}07^\circ$, RMS $2{,}66^\circ$, abszolút maximum $10{,}18^\circ$. A mintaszámokból nem következik $65{,}59$, illetve $47{,}60\ \text{s}$ valós állapotidő.
4. **CPU-terhelés:** a számítási terhelés átlaga $10{,}15\%$, csúcsa $13\%$.

![10-5. ábra: Az M1 mérési sorozat időfüggvényei](<abrak/figures/chapter10/fig_10_5_full_validation_test2_and_handover.png>)

*10-5. ábra: Az M1 lassú csatornáinak időfüggvényei $0{,}302549\ldots114{,}696942\ \text{s}$ között. Fent a fordulatszám, középen az $i_q$ és a megfigyelő állapota, lent a szöghiba visszacsatolási mód szerint színezve. Nincs ritkítás vagy szöghiba-levágás; a mintákat összekötő vonal a naplózási hézagokban nem jelent mérést.*

**10-4. táblázat: A feldolgozott próbapadi CANape mérések összefoglalása.**

| Mérési sorozat | Utolsó időbélyeg [s] | Fordulatszám / áram | Számítási terhelés: átlag / csúcs [%] | Megjegyzés |
|:---|:---:|:---|:---:|:---|
| **M1** | 114,70 | $-2011\ldots+2008\ \text{min}^{-1}$; $-115{,}9\ldots+164{,}1\ \text{A}$ | 10,15 / 13 | normál üzemi állapot és nulla hibakód: $100\%$ |
| **M2** | 152,64 | $\pm 4007{,}7\ \text{min}^{-1}$; $-113{,}6\ldots+214{,}3\ \text{A}$ | 10,33 / 13 | normál üzemi állapot és nulla hibakód: $100\%$; közös középszögű hatodik harmonikus korrekció aktív |
| **M3** | 60,27 | $-4009{,}6\ldots+4007{,}8\ \text{min}^{-1}$; $-207{,}1\ldots+210{,}8\ \text{A}$ | 10,02 / 13 | $99{,}98\%$ normál üzemi állapot; rövid 16-os és 32-es hibakód tranziens |
| M4 | 15,23 | HFI üzem | – | kiegészítő felvétel |
| M5 | 170,0 | HFI és SMO üzem | – | több hibakód ($0$: $93{,}8\%$) |
| M6 | 25,43 | HFI üzem | – | nincs szöghibacsatorna |
| M7 | 236,94 | HFI üzem | – | 64-es hibakód: $2{,}27\%$ |

### 10.4.2. Nagy sebességű üzem ±4000 min⁻¹-ig

A két nagy sebességű mérés megközelíti a $\pm 4000\ \text{min}^{-1}$ mechanikai fordulatszámot ($f_e\approx266{,}7\ \text{Hz}$). Az M3 HFI mintáiból $322/12\,871$ ($2{,}50\%$), SMO mintáiból $555/16\,942$ ($3{,}28\%$) szenzoros visszacsatolás mellett keletkezett. A szenzor nélküli $12\,549$ HFI mintán az átlag $+0{,}2976^\circ$, a szórás $6{,}2161^\circ$, az RMS $6{,}2232^\circ$, az abszolút maximum $19{,}5197^\circ$. A szenzor nélküli $16\,387$ SMO mintán ezek rendre $-0{,}2162^\circ$, $5{,}7863^\circ$, $5{,}7904^\circ$ és $24{,}5777^\circ$.

A szenzoros SMO minták eltérő mutatói: átlag $+2{,}6278^\circ$, szórás $0{,}6578^\circ$, RMS $2{,}7089^\circ$, abszolút maximum $4{,}9456^\circ$. Ez a szenzoros visszacsatolás melletti megfigyelőkövetést jellemzi, a szenzor nélküli szabályozás eredményeitől elkülönítve. A 10-6. ábra (a) panelje kizárólag szenzor nélküli visszacsatolás mellett rögzített mintákból számolt, $500\ \text{min}^{-1}$ széles sávok átlagát és szórását ábrázolja. A sávstatisztikák a pillanatnyi abszolút hibakorláttól külön értelmezendők; a szenzoros visszakapcsolás utáni minták külön kiértékelésben szerepelnek.

A $322$ szenzoros HFI minta átlaga $-1{,}0808^\circ$, szórása $4{,}1160^\circ$, RMS-értéke $4{,}2556^\circ$, abszolút maximuma $12{,}0862^\circ$; ezek ugyancsak elkülönített diagnosztikai értékek.

Az M3 mérésben $t=56{,}129\ldots 56{,}138\ \text{s}$ között, $n\approx-2523\ \text{min}^{-1}$ fordulatszámon, a szenzoros visszacsatolásra váltáskor jelent meg a 16-os és 32-es hibakód rövid tranziense (10-6. ábra (b) panel). A váltás környezetében ezért a sebességszűrő állapotának megfelelő előtöltése szükséges. Az ezt alkalmazó M1 és M2 felvételek rögzített mintái nem tartalmaznak hibakódot; az eltérő mérési profilok miatt ez nem párosított javítási összehasonlítás.

![10-6. ábra: Nagy sebességű üzem és a hibakód-tranziens](<abrak/figures/chapter10/fig_10_6_high_speed_4000rpm_and_summary.png>)

*10-6. ábra: Nagy sebességű próbapadi mérés (M3). (a) Szenzor nélküli HFI és SMO minták sebességsávonkénti átlaga és szórása, legalább $50$ mintás sávokban. (b) A visszacsatolás szenzor nélküliről szenzorosra váltása körüli hibakód-tranziens, mindkét üzemmód mintáival.*

### 10.4.3. A rögzített átváltások mintavételi részletei

Az M1 felvételben $13$ olyan szomszédos HFI–SMO vagy SMO–HFI állapotváltáspár található, amelynek mindkét mintája szenzor nélküli, a szöghibája véges, és a mintaköz legfeljebb $3\ \text{ms}$. A 10-7. ábra irányonként a legnagyobb abszolút, körszöghelyesen számított szomszédos diagnosztikai szöghiba-változást mutató pár környezetét választja ki, tehát nem a legkedvezőbb eseményt emeli ki.

A kiválasztott HFI $\to$ SMO pár $93{,}349663\ldots93{,}351154\ \text{s}$ közé esik: a diagnosztikai hibakülönbség $-1{,}19^\circ$, a mintaköz $1{,}49\ \text{ms}$. A visszaváltási pár $107{,}754054\ldots107{,}756457\ \text{s}$ között $-3{,}15^\circ$ különbséget és $2{,}40\ \text{ms}$ mintaközt ad. Ezek nem azonnali becslőszög-ugrások és nem beállásiidő-mérések: a referenciaút változása, a mintaközben lezajló dinamika és a köztes, nem naplózott állapotok is hatnak rájuk. Az összes kiválasztott pár adata a reprodukciós háttéranyagban szerepel.

![10-7. ábra: A rögzített szenzor nélküli átváltások két részlete](<abrak/figures/chapter10/fig_10_7_sampled_handover_windows.png>)

*10-7. ábra: Az M1 mérés irányonként legnagyobb szomszédos diagnosztikai hibaváltozású, szenzor nélküli átváltáspárja, a hozzájuk tartozó fordulatszámmal és állapotkóddal. A pontok az összes kiválasztott naplózott mintát mutatják; a szürke sáv az utolsó régi és az első új állapotú minta közti, belső részleteiben nem feloldott időköz. Az időtengely nullája az első újállapot-minta, nem a fizikai váltás pontos időpontja.*

---

## 10.5. Szimuláció vs. mérés, régi vs. új összevetés, a feladatkiírás értékelése és kitekintés

### 10.5.1. Szimuláció és próbapadi mérés, valamint a régi és új eljárás összevetése

A 10-5. táblázat a 7. fejezet szerinti kiinduló eljárás, a 9. fejezet teljes fluxustérképes MIL-szimulációja és a próbapadi mérés mutatóit állítja egymás mellé. A három oszlop **nem párosított, azonos trajektóriájú kísérletből** származik: a szimuláció és a mérés más munkaponti mátrixon, más terhelési profilokkal készült. Az összevetés ezért a tendenciák értékelésére korlátozódik; közvetlen számszerű összehasonlításhoz és a MIL–próbapad egyezés igazolásához párosított vizsgálat szükséges. A mért szöghiba terhelésfüggő eltolódást és több fokos szórást tartalmaz; a MIL-ben pedig a rámpaprofil kis beállt hibái mellett a $-10\%$-os fluxusperturbáció jelentős hibát okozott.

A MIL és a próbapad közös alapja a négy póluspárú, két háromfázisú tekercsrendszerű motor és a $100\ \mu\text{s}$-os szabályozási ütem. A referencia és a zavarok azonban eltérnek: a MIL-ben a fizikai modell szöge ismert, az inverter holtidejét és feszültségesését ideálisan kompenzáltnak tekintik, a zaj pedig beállított modellbemenet; a próbapadon a késleltetett TLE5014-jel a referencia, és a tényleges inverter-, mintavételi és termikus hatások együtt jelennek meg. A táblázat ezért nem alakítható át azonos tesztfeltételek melletti javulási százalékká; ehhez a program- és táblaváltozatot, a profilt és a kiértékelési ablakot is párosítani kell.

**10-5. táblázat: A kiinduló eljárás, a teljes fluxustérképes MIL-szimuláció és a próbapadi mérés összehasonlítása.**

| Műszaki jellemző | Kiinduló eljárás (9.4–9.5. alfejezet) | Teljes fluxustérképes MIL (9.6. alfejezet) | Teljes fluxustérképes ECU próbapad (10. fejezet) |
|:---|:---:|:---:|:---:|
| **Mágneses motormodell** | Diagonális HFI + skalár EEMF SMO | Teljes $2\times 2$ $\mathbf L(\mathbf i_{dq})$ + harmonikusok | Kalibrált LUT + közös középszögű hatodik harmonikus korrekció |
| **Terhelt zárt hurkú ellentétes nyomatékirány** | $29/84$ ($34{,}5\%$) | lásd 9.6. alfejezet (nem azonos mátrix) | nem vizsgált |
| **Szöghiba (HFI állapot)** | lásd 9.4. alfejezet | HFI rámpa: medián $0{,}68^\circ$, maximum $1{,}66^\circ$  | szenzor nélkül: átlag $+0{,}30\ldots+1{,}67^\circ$, szórás $3{,}30\ldots6{,}22^\circ$ |
| **Szöghiba (SMO állapot)** | lásd 9.5. alfejezet | lásd 9.6. alfejezet | szenzor nélkül: átlag $-0{,}22\ldots+2{,}27^\circ$, szórás $2{,}07\ldots5{,}79^\circ$ |
| **Mért fordulatszám- és áramtartomány** | – | a 9. fejezet munkapontjai | $\pm 4010\ \text{min}^{-1}$, $-207\ldots+214\ \text{A}$ |
| **Hibamentes állapot** | – | dinamikus HFI-profil: $9/9$ PASS | M1 és M2: nulla hibakód $100\%$ |
| **Gyors motorvezérlés veremkeret (statikus)** | – | – | **$248\ \text{B}$ (HFI) / $224\ \text{B}$ (SMO)** |
| **Számítási terhelés (csak az első tekercsrendszer)** | – | – | átlag $10{,}0\ldots 10{,}3\%$, csúcs $13\%$ |

### 10.5.2. A feladatpontok szerzői megfeleltetése

A 10-6. táblázat a hivatalos diplomatervezési feladatkiírás nyolc pontjához rendeli hozzá a dolgozatban bemutatott bizonyítékokat. A feladatok rövidített megfogalmazásban szerepelnek. Az értékelés az elvégzett munka szerzői összegzése; a független hivatalos elfogadás és a biztonsági minősítés külön eljárás.

**10-6. táblázat: A hivatalos feladatkiírás nyolc pontja és a dolgozatban bemutatott bizonyítékok.**

| # | A hivatalos feladat röviden | Bemutatott bizonyíték | Az értékelés határa |
|:---:|:---|:---:|:---|
| **1.** | Az IPMSM motorok elméleti hátterének bemutatása | **5. fejezet:** koordináta-transzformációk, fluxuskapcsolódási és nyomatékmodell, mágneses telítődés, mezőorientált szabályozás | Az alkalmazott modellek feltevései és érvényességi tartományai az elméleti levezetés részei. |
| **2.** | A szenzor nélküli stratégiák szakirodalmi áttekintése | **7.1. alfejezet:** fundamentális modellalapú és mágneses anizotrópiát használó eljárások összevetése | Az áttekintés a tárgyalt eljárásokra és a hivatkozott szakirodalomra terjed ki. |
| **3.** | Algoritmusok választása és a választás indoklása | **7.2. és 7.8., valamint 8. fejezet:** a HFI és a Super-Twisting SMO választása, a kiinduló korlátok és a továbbfejlesztés indokai | A teljes fluxustérképes megoldás az alkalmazás feltételeihez választott mérnöki megközelítés; alternatívák feletti optimalitása külön bizonyítást igényelne. |
| **4.** | Szaliencia- és indukáltfeszültség-alapú becslő implementálása MATLAB/Simulink környezetben, részletes szimuláció | **8.3–8.4. és 9. fejezet:** a két becslő megvalósítása, munkaponti, dinamikus és paraméter-érzékenységi vizsgálatai | Az azonos motor- és becslőtáblák belső konzisztenciatesztet adnak; a negatív fluxusperturbációs eredmény megmarad. |
| **5.** | Váltóalgoritmus fejlesztése és szimulációs validációja | **8.5. és 9.6.3. alfejezet:** nyolcállapotú koordinátor, $300 / 400\ \text{min}^{-1}$ hiszterézis, inaktív ági előtöltés, rámpa- és zavarelhárítási próbák | Az igazolás érvényességi köre a bemutatott profilokra és zavarokra korlátozódik. |
| **6.** | A rendelkezésre álló tesztpad megismerése | **10.1. alfejezet:** kéttekercselésű hajtás, aktív terhelőgép, referencia-szögszenzor, adatgyűjtés és mintavételi időzítés | A mérőlánc és a referencia késleltetése befolyásolja a pontosság értelmezését. |
| **7.** | Implementáció a rendelkezésre álló eszközökön és tesztelés | **10.2–10.4. alfejezet:** célhardveres működés, $248/224\ \text{B}$ kiválasztott statikus veremláncok, M1–M3 mérési sorozatok, közel $\pm4000\ \text{min}^{-1}$-ig terjedő mérés | A történeti programváltozat-azonosság, a teljes megszakítás legrosszabb futásideje és teljes veremhatára további igazolást igényel. |
| **8.** | Szimuláció és mérés összevetése, teljesítményértékelés és következtetések | **10.5.1. és 10.5.3. alfejezet:** a kiinduló becslő, az új MIL-vizsgálatok és a próbapadi eredmények összevetése, negatív eredmények és továbbfejlesztési irányok | Eltérő munkapontmátrixok és trajektóriák párosítás nélküli, tendenciákra korlátozott összevetése; a számszerű egyezés igazolása további feladat. |

### 10.5.3. Tudományos és mérnöki konklúziók, továbbfejlesztési irányok

Az elvégzett kutató- és fejlesztőmunka legfontosabb tudományos és gyakorlati eredményei az alábbiakban foglalhatók össze:
1. **Közös keresőtáblás alapú megfigyelőmegvalósítás:** a 6. fejezetben azonosított táblákra mindkét becslőág felépíthető. A HFI kalibrált, szimmetrizált és elforgatott mátrixot, valamint közös középszögű harmonikus korrekciót használ, az SMO pedig az átlagos táblákra épül. A $L_{dq}=L_{qd}$ szimmetrizálás mellett a teljes fluxus–induktivitásmodell integrálhatósága külön igazolást igényel. A szimulációval és méréssel alátámasztott működés érvényességi köre a vizsgált tartományra és paraméterekre korlátozódik; az általános hibamentesség és a korlátlan paraméterrobusztusság ezen túlmutató állítás lenne.
2. **Hatodik térbeli felharmonikus kezelése:** az ECU HFI-je a két szögjelölt közös középszögében értékeli ki a harmonikus korrekciót. Ettől elkülönített, rögzített motorú MIL-kontrollban a szimulációs SMO H6-tagja $800$ és $1400\ \text{min}^{-1}$ mellett $79{,}26\%$ és $83{,}03\%$ szögharmonikus-amplitúdócsökkenést adott (9.6.6. alfejezet). Ez az ott futtatott modellváltozat eredménye, nem a HFI-korrekció önálló hatásának vagy az átlagos LUT-ot használó ECU-SMO-nak a próbapadi igazolása.
3. **Célhardveres megvalósítás és erőforrásigény:** az első tekercsrendszerből számolt, a második által követett közös becslés, a kétpontos FIR vivőkioltás, a $w_u=0{,}568$ feszültség-súlyozás és a Cayley-forgatás együtt alkalmazható a kéttekercselésű vezérlésben. A kiválasztott statikus hívási láncok $248\ \text{B}$ (HFI), illetve $224\ \text{B}$ (SMO) keretet foglalnak. Az első tekercsrendszer naplózott számítási terhelése átlagosan $10{,}0\ldots10{,}3\%$ volt; az M1 és M2 rögzített mintáiban végig nulla hibakód szerepelt. A teljes megszakítás legrosszabb futásidejének és teljes veremhatárának meghatározása külön vizsgálatot igényel.

**Továbbfejlesztési irányok:**

A következtetések kísérleti megerősítésének legfontosabb feltétele a párosított mérési elrendezés: az indulások független ismétlése, az átváltás gyors diagnosztikai rögzítése, a harmonikus korrekció önálló értékelése, valamint a referencia és a teljes beágyazott végrehajtás ellenőrzése. E célokhoz a 12.3. függelék határoz meg vizsgálati tervet.

* **Forgó motorra történő rákapcsolódás:** a kezdeti forgásirány és sebesség becslése nulla feszültségvektor ($d_A=d_B=d_C=0{,}5$) mellett kialakuló áramválaszból lehetővé teheti a közvetlen SMO-rákapcsolódást, a HFI-indulás kihagyásával. Ennek megvalósítása és validációja további feladat.
* **Online termikus ellenállás- és mágnesfluxus-adaptáció:** a 6.6.5. alfejezetben vizsgált állóhelyzeti egyenáramú ellenállásmérés és a nagy sebességű SMO feszültségreziduumának összekapcsolása az $R_\Sigma(T)$ és $\Psi_{\mathrm{PM}}(T)$ paraméterek menet közbeni adaptív finomhangolására [[60]](https://doi.org/10.1109/TPEL.2018.2856589).
* **Akusztikai spektrumformálás és biztonsági diagnosztika:** a $2{,}5\ \text{kHz}$-es vivő terhelésfüggő amplitúdó-szabályozása csökkentheti a hallható zajt. A két tekercsrendszer áramreziduumain alapuló plauzibilitás-ellenőrzés szintén további vizsgálatot igényel. A dolgozat mérnöki vizsgálatain túl az ISO 26262 szerinti, esetleg ASIL-D szintű célokhoz külön veszélyelemzés és biztonsági minősítés szükséges.

---

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019, doi: [10.1109/TPEL.2018.2856589](https://doi.org/10.1109/TPEL.2018.2856589).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[77]](https://doi.org/10.1109/TAC.2012.2186179)** J. A. Moreno és M. Osorio: „Strict Lyapunov Functions for the Super-Twisting Algorithm”. *IEEE Transactions on Automatic Control*, 57(4), 1035–1040, 2012, doi: [10.1109/TAC.2012.2186179](https://doi.org/10.1109/TAC.2012.2186179).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).

* **[[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf)** Infineon Technologies AG: *TLE5014SP16 E0002 GMR-based Angle Sensor*. Rev. 1.1, 2019. április 4.. Elérés: 2026. november 8.
* **[[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212)** Infineon Technologies AG: *TLE5014SP16D E0002 GMR-based Angle Sensor*. Rev. 1.0, 2019. május 9.. Elérés: 2026. november 8.
* **[[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf)** Kistler Group: *Torque sensor with dual-range-option Type 4503B*. 4503B_000-767e-12.22, 2022. december. Elérés: 2026. november 8.
