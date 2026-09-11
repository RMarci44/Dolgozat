# Diplomamunka Fejezet- és Bekezdésszintű Szerkezeti Terv
**Dokumentum:** `Dolgozat/C9BUSV_diplomamunka.docx`  
**Szerző:** Révész Marcell (C9BUSV), Mechatronikai mérnök MSc  
**Cím:** IPMSM motor hibrid szenzor nélküli szabályozási algoritmusainak fejlesztése és kísérleti validálása  
**Konzulensek:** Dr. Stumpf Péter Pál (BME VET), Tóth Bence (Knorr-Bremse Kft.)

---

## 1. Makroszerkezeti Áttekintés (7 Főfejezet)

A korábbi 11 széttagolt, részben redundáns és üres fejezet helyett a dolgozat egy szigorú, koherens 7 fejezetes mérnöki struktúrára épül:

| # | Fejezet Címe | Célzott Oldalszám | Fő Fókusz és Szerep |
|---|---|---|---|
| **1.** | **Bevezetés és feladatkitűzés** | ~4-5 oldal | Járműipari EPS háttér, motiváció, egyetemi feladatkiírás (8 pont), dolgozat felépítése |
| **2.** | **IPMSM motor modellezése és mezőorientált szabályozása** | ~18-20 oldal | Meglévő kidolgozott elméleti háttér (dq-egyenletek, szaliencia, nemlinearitás, FOC lánc, MTPA, FW) |
| **3.** | **Motorparaméter- és fluxusazonosítás (Autotune)** | ~10-12 oldal | Hardver/motor paraméterhorgony, Rs(T), Psi_PM, Ldq tenzormérés, 2D fluxus raszter, beágyazott ECU Autotune |
| **4.** | **Meglévő (régi) sensorless eljárás és korlátai** | ~8-10 oldal | Szakirodalmi alapok, régi skalár HFI és konstans SMO, terhelés alatti korlátok (szaturáció, 6-os harmonikus, chattering) |
| **5.** | **Fejlesztett Full Flux-LUT szenzor nélküli szabályozási architektúra** | ~14-16 oldal | Új elméleti mag: Full Flux-LUT tenzor, irány-normalizált HFI (SH, DP), Super-Twisting SMO, hibrid állapotgép |
| **6.** | **Szimulációs modellezés és MIL vizsgálatok** | ~10-12 oldal | Simulink architektúra, FSW C S-Function wrapper, terhelési tesztmátrix, átváltás dinamikája, régi vs. új összevetés |
| **7.** | **Kísérleti tesztpadi validáció, eredmények és konklúziók** | ~12-14 oldal | EPS tesztpad, beágyazott CDD_EMotorControl futási idők, mérési eredmények, mérés vs. szimuláció, feladatkiírás értékelése |

---

## 2. Részletes Fejezet- és Bekezdésszintű Bontás

---

### 1. Fejezet: Bevezetés és feladatkitűzés
*Célja: A sablonszövegek (formázási útmutatók) eltávolítása, a járműipari kormányműves háttér megalapozása és a feladatkiírás céljainak kitűzése.*

#### 1.1. Járműipari kontextus és az EPS hajtások követelményei
- **1. bekezdés:** Elektromos kormányművek (EPS) szerepe a modern gépjárművekben: menetbiztonság, vezetéstámogató rendszerek (ADAS), autonóm funkciók, energiahatékonyság.
- **2. bekezdés:** Az IPMSM motorok alkalmazási előnyei kormányművekben: kiemelkedő nyomatéksűrűség, alacsony forgórész-tehetetlenség, kedvező dinamika, széles fluxusgyengítési tartomány.
- **3. bekezdés:** A mechanikai rotorpozíció-érzékelő (pl. optikai/mágneses enkóder, rezolver) elhagyásának motivációja: beépítési térfogat- és költségcsökkentés, mechanikai sérülékenység kiküszöbölése, megbízhatóság növelése, redundáns hibatűrő üzem (limp-home funkció).

#### 1.2. A diplomatervezés célkitűzései és az egyetemi feladatkiírás
- **4. bekezdés:** A tanszéki feladatkiírás (`DT_RévészM-1.docx`) 8 követelményének formális bemutatása és áttekintése.
- **5. bekezdés:** A kitűzött mérnöki cél: olyan hibrid pozícióbecslési struktúra fejlesztése, amely a teljes sebesség- és nyomatéktartományban stabil, kis dinamikus hibával működik és valós beágyazott ECU környezetben is megvalósítható.

#### 1.3. Az elvégzett mérnöki munka és saját hozzájárulások
- **6. bekezdés:** Az elvégzett munka áttekintése: hardver- és szoftverkörnyezet feltárása, Matlab/Simulink szimulációs környezet felépítése, motorparaméter- és fluxusazonosítás (tesztpadi és beágyazott ECU autotune), Full Flux-LUT alapú új algoritmusok fejlesztése és kísérleti tesztpadi validálása.

#### 1.4. A dolgozat felépítésének áttekintése
- **7. bekezdés:** A 7 főfejezet strukturális kapcsolódásának és logikai ívének tömör összefoglalása (olvasási útmutató).

*Ábrák:*
- 1-1. ábra: Jellemző villamos kormánymű (EPS) mechanikai és elektronikai felépítése.

---

### 2. Fejezet: IPMSM motor modellezése és mezőorientált szabályozása (FOC)
*Célja: A meglévő, alaposan kidolgozott ~5500 szavas elméleti levezetés megőrzése a matematikai és fizikai alapok bemutatására.*

#### 2.1. IPMSM motorok fizikai felépítése és koordinátarendszerei
- Fizikai struktúra, beágyazott mágnesek geometrikus elrendezése, mágneses anizotrópia (szaliencia).
- Háromfázisú állórész-koordinátarendszer ($abc$) $\to$ álló $\alpha\beta$ koordinátarendszer (Clarke-transzformáció).
- Forgó $dq$ koordinátarendszer és szinkron Park-transzformáció, feszültség- és áramvektorok.

#### 2.2. Nemlineáris feszültség- és áramdinamikai egyenletek
- Általános $dq$ feszültségegyenletek ohmos eséssel és fluxuskapcsolódásokkal.
- Állandó és munkapontfüggő fluxusmodell: telítés, keresztszaturáció ($L_{dq}, L_{qd}$) jelenléte.
- Látszólagos és differenciális (inkrementális) induktivitások megkülönböztetése.
- Aktív fluxus és kibővített Back-EMF alapfogalmai.

#### 2.3. Nyomatékképzés és mechanikai egyenletek
- Elektromechanikai nyomaték kifejtése: szinkron nyomaték és reluktancia-nyomaték szétválasztása.
- Mechanikai mozgásegyenlet, csillapítás, forgórész-tehetetlenség.

#### 2.4. Nagyfrekvenciás (HF) motor viselkedés
- Nagyfrekvenciás helyettesítő kép: rezisztív és induktív tagok aránya HF gerjesztésnél.
- A szaliencia megjelenése a HF impedanciában.

#### 2.5. Mezőorientált szabályozás (FOC) architektúra
- Zárt hurkú áramszabályozás: PI szabályozók, keresztcsatolások kiejtése (decoupling), előrecsatolások.
- Nyomatékparancsból áramreferencia-generálás: MTPA (Maximum Torque Per Ampere) elv és megvalósítás, fluxusgyengítés (Field Weakening).
- Általános sebességszabályozó hurok, anti-windup integrátorkezelés.
- Diszkrét térvektor-moduláció (SVPWM), inverter holtidő és mintavételezési késleltetések hatása.
- Áram-, feszültség- és termikus védelmi korlátok.

*Redundancia-szabály:* A Clarke/Park transzformációkat, a $dq$ definíciókat és az MTPA elméletét a későbbi fejezetekben TILOS újra levezetni; mindenhol a 2. fejezet egyenletszámaira kell hivatkozni.

---

### 3. Fejezet: Motorparaméter- és fluxusazonosítás (Autotune)
*Célja: A teljes dolgozat egyetlen központi paraméter- és hardverhorgonya. Itt szerepel a konkrét vizsgált EPS motor és inverter minden adata, valamint az offline labormérések és az online beágyazott autotune eljárás.*

#### 3.1. Azonosítási célok és paraméter-érzékenység az EPS hajtásban
- **1. bekezdés:** Miért elégtelen az egyszerű névleges katalógusadat a nagyteljesítményű szabályozáshoz és a pozícióbecsléshez: a telítés, a kereszt-szaturáció és a hőmérséklet hatása.
- **2. bekezdés:** **A vizsgált EPS rendszer paramétertáblázata (Egyetlen központi táblázat):** Névleges feszültség, póluspárszám ($p=3$), névleges áram, névleges nyomaték, névleges fordulatszám, inverter kapcsolási frekvencia ($f_{pwm}=10\text{ kHz}$), mintavételi idő ($T_s=100\ \mu\text{s}$).

#### 3.2. Állórész-ellenállás ($R_s$) és permanens mágnes fluxus ($\Psi_{PM}$) azonosítása
- **3. bekezdés:** $R_s$ meghatározása DC árambefecskendezéssel és feszültségesés-méréssel; hőmérsékleti együttható vizsgálata ($R_s(T) = R_0[1 + \alpha(T-T_0)]$).
- **4. bekezdés:** $\Psi_{PM}$ azonosítása terheletlen generátoros ellen-EMF méréssel több fordulatszámon; mágneses fluxusleépülés vizsgálata magas hőmérsékleten ($\beta_{Br}$).

#### 3.3. Nagyfrekvenciás inkrementális induktivitások ($L_d, L_q, L_{dq}$) mérése
- **5. bekezdés:** HF feszültséginjektálásos mérési módszertan álló helyzetben: az áramválasz amplitúdójából és fázisából kinyert differenciális induktivitások.
- **6. bekezdés:** $L_d(i_d, i_q)$ és $L_q(i_d, i_q)$ szaturációs felületek bemutatása; a keresztszaturációs $L_{dq}$ tag szignifikanciája nagy nyomatéknál.

#### 3.4. 2D fluxustérkép és térbeli felharmonikusok tesztpadi mérése
- **7. bekezdés:** Zárt hurkú $dq\theta$ rasztermérés koncepciója a dinamométeres tesztpadon ($i_d = -200\dots 20\text{ A}$, $i_q = -200\dots 200\text{ A}$, több fordulatszámon).
- **8. bekezdés:** A mért fluxustérképek utófeldolgozása: a rotorpozíciótól függő térbeli felharmonikusok (kiemelten a 6. felharmonikus) szétválasztása és reprezentációja.

#### 3.5. Beágyazott ECU Autotune eljárás
- **9. bekezdés:** Az ECU-n futtatható nyílt hurkú fluxusazonosítás motivációja: gyári végteszti és szerviz kalibráció segédberendezések nélkül.
- **10. bekezdés:** A beágyazott mérési állapotgép felépítése: előkészítés, munkapont-stabilizálás, mérési ablak, pontváltás, hibakezelés (`emotor_fluxid.c`).
- **11. bekezdés:** Az autotune eredményekből előállított beágyazott Lookup Table (LUT) struktúra generálása a vezérlő számára.

*Ábrák és táblázatok:*
- 3-1. táblázat: Az EPS motor és hajtásrendszer nominális paraméterei.
- 3-2. ábra: Állórész-ellenállás mérési görbéje a hőmérséklet függvényében.
- 3-3. ábra: Mért inkrementális induktivitás felületek ($L_d, L_q$) az árammunkapont függvényében.
- 3-4. ábra: 2D fluxustérképek ($\psi_d, \psi_q$) és a 6-os térbeli harmonikus eloszlás.
- 3-5. ábra: Beágyazott Autotune állapotgép folyamatábrája.

---

### 4. Fejezet: Meglévő (régi) sensorless eljárás és korlátai
*Célja: A szakirodalmi kontextus bemutatása és a korábbi/hagyományos baseline algoritmus elemzése. Ez adja meg a műszaki indoklást arra, hogy miért volt szükség a Full Flux-LUT modellre.*

#### 4.1. Szakirodalmi áttekintés és az alacsony/magas fordulatszámú becslés kettőssége
- **1. bekezdés:** A szenzor nélküli IPMSM szabályozás elméleti felosztása: alacsony fordulatszámon az ellen-EMF jel-zaj aránya elégtelen, ezért a szaliencia alapú módszerek dominálnak; magas fordulatszámon a szaliencia gerjesztési veszteséget és zajt okoz, míg a back-EMF jól mérhető.
- **2. bekezdés:** Irodalmi megoldások a két módszer kombinálására (hibrid sensorless): átváltási stratégiák, hiszterézis és blending megközelítések.

#### 4.2. A meglévő (régi) HFI és standard SMO felépítése
- **3. bekezdés:** A meglévő d-tengelyű nagyfrekvenciás injektálás (HFI) felépítése: skalár konstans induktivitású motorfeltételezés, kvadratúra demoduláció és PI-PLL szögkövető hurok.
- **4. bekezdés:** A meglévő nagysebességű megfigyelő felépítése: hagyományos elsőrendű Sliding Mode Observer konstans $L_d, L_q$ paraméterekkel és szűrő integrátorral.

#### 4.3. Kísérletileg és elméletileg feltárt korlátok és hibajelenségek
- **5. bekezdés:** A telítés és keresztszennyezés ($L_{dq} \ne 0$) hatása a régi HFI-re: magas $i_q$ áramnál a d és q induktivitások összeolvadnak (szaliencia-vesztés), ami drasztikus szöghibát vagy a pozíciókövetés teljes elvesztését okozza.
- **6. bekezdés:** A térbeli mágneses harmonikusok (különösen a 6. felharmonikus) torzító hatása: szögsebesség- és nyomaték-ripple, akusztikai zaj.
- **7. bekezdés:** A hagyományos SMO korlátai nagy nyomatékon: erős chattering, fáziskésés az aluláteresztő szűrő miatt, modellhiba a konstans paraméterek miatt a mezőgyengítési zónában.

#### 4.4. Átváltási stratégia és hibakezelési hiányosságok
- **8. bekezdés:** A naiv sebességküszöbös átkapcsolás vizsgálata: terhelésváltozás és gyorsítás közben fellépő szögugrások és nyomatéktüskék.
- **9. bekezdés:** Összefoglaló követelményrendszer felállítása az új, robusztus Full Flux-LUT sensorless architektúrával szemben.

*Ábrák:*
- 4-1. ábra: A régi sensorless szabályozási lánc blokkvázlata (skalár HFI + standard SMO).
- 4-2. ábra: Régi HFI szögkövetési hibája növekvő terhelőnyomaték mellett (szaturáció és szaliencia-vesztés).
- 4-3. ábra: Hagyományos SMO chattering és fázishiba összehasonlító görbéje.

---

### 5. Fejezet: Fejlesztett Full Flux-LUT szenzor nélküli szabályozási architektúra
*Célja: A dolgozat legfőbb saját elméleti és algoritmus-fejlesztési hozzájárulása. A Full Flux-LUT tenzor, az új HFI költségfüggvény, a Super-Twisting SMO és az állapot-előkészített hibrid váltás levezetése.*

#### 5.1. A Full Flux-LUT motorleírás matematikai formulázása
- **1. bekezdés:** A fluxustérkép teljes reprezentációja $\boldsymbol{\lambda}_{dq}(i_d, i_q, \theta)$ alakban az alap- és térbeli harmonikusok figyelembevételével.
- **2. bekezdés:** A differenciális induktivitás teljes $2 \times 2$-es tenzorként való felírása álló koordinátarendszerben:
  $$\mathbf{L}_{\alpha\beta}(\theta) = \mathbf{P}(\theta) \begin{bmatrix} L_{dd} & L_{dq} \\ L_{qd} & L_{qq} \end{bmatrix} \mathbf{P}^T(\theta)$$
- **3. bekezdés:** A teljes kibővített sebességfeszültség-vektor ($\mathbf{b}_{dq}$) pontos származtatása:
  $$\mathbf{b}_{dq} = \frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta} + \mathbf{J}\boldsymbol{\lambda}_{dq} - \frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\mathbf{i}_{dq}}\mathbf{J}\mathbf{i}_{dq}$$

#### 5.2. Fejlesztett nagyfrekvenciás injektálás (HFI)
- **4. bekezdés:** Irány-normalizált jelölt-költségfüggvény összehasonlítás elve: a mért nagyfrekvenciás áramválasz és a LUT által jósolt tenzoros válasz illesztése.
- **5. bekezdés:** Érzékenységi kapuzás ($S_H$ metrika): szaliencia-bizonytalanság detektálása és téves szögbeállás megakadályozása.
- **6. bekezdés:** Folytonos N/S póluspolaritás-követés normálatlan teljes-LUT válaszösszehasonlítással és szeparációs kapuval ($D_P$).

#### 5.3. Super-Twisting Sliding Mode Observer (STO-SMO)
- **7. bekezdés:** A másodrendű csúszómód elve: a hagyományos kapcsolófüggvény helyettesítése szupértwisting algoritmussal a chattering megszüntetése érdekében.
- **8. bekezdés:** Az aluláteresztő szűrt ekvivalens ellen-EMF ($\mathbf{e}_{eq}$) előállítása és illesztése a LUT által előre jelzett $\hat{\mathbf{e}}_{LUT}$ feszültséghez.
- **9. bekezdés:** Zárt hurkú PLL szög- és fordulatszám-követő struktúra a megfigyelő kimenetén.

#### 5.4. Hibrid állapotgép és hiszterézises blending stratégia
- **10. bekezdés:** Váltási állapotgép definiálása: állóhelyzet, HFI tartomány, átmeneti sáv, SMO tartomány és hibaállapotok.
- **11. bekezdés:** Állapot-előkészítés (pre-conditioning): az SMO belső integrátorainak párhuzamos futtatása már a HFI üzem alatt, szögugrás-mentes átadás biztosítására.
- **12. bekezdés:** Hiszterézis és súlyozott szögösszeolvasztás (blending) dinamikus kormánymanőverek során.

#### 5.5. Diszkrét idejű megvalósítás és beágyazott időzítési architektúra
- **13. bekezdés:** Diszkretizálás, mintavételezési idők és számszerű stabilitási feltételek $10\text{ kHz}$-es végrehajtásnál.
- **14. bekezdés:** A szigorú beágyazott gyorshurok (fast-loop) sorrend bemutatása:
  $$\text{GetData} \to \text{FOC calculation} \to \text{Inject} \to \text{Calculate}$$

*Ábrák és egyenletek:*
- 5-1. ábra: Az új Full Flux-LUT HFI és STO-SMO architektúra átfogó blokkdiagramja.
- 5-2. ábra: Irány-normalizált HFI költségfüggvény felülete a szöghiba függvényében.
- 5-3. ábra: Super-Twisting csúszómód fázissík trajektóriája (chattering-mentes konvergencia).
- 5-4. ábra: Hibrid átváltási állapotgép és fordulatszám-hiszterézis sáv.
- 5-5. ábra: Beágyazott fast-loop végrehajtási idődiagram.

---

### 6. Fejezet: Szimulációs modellezés és MIL vizsgálatok
*Célja: A Matlab/Simulink szimulációs környezet bemutatása, a valós C kód S-Function integrációja és a szabályozási algoritmusok vizsgálata Model-in-the-Loop (MIL) szinten.*

#### 6.1. A Matlab/Simulink szimulációs környezet felépítése
- **1. bekezdés:** A szimulációs modell rétegei: járműoldali terhelésmodell, teljesítményelektronika, motor elektromos és mechanikai részmodellje, szabályozási alrendszer.
- **2. bekezdés:** Inverter-nemidealitások modellezése: kapcsolási késleltetések, holtidő ($t_{dead}$), DC köri feszültséghullámosság és diszkrét PWM mintavételezés.

#### 6.2. Beágyazott FSW C kód integrációja (S-Function környezet)
- **3. bekezdés:** Hand-managed beágyazott C kód (`CDD_EMotorControl`, `emotor_fluxid.c`) behúzása Simulink S-Function wrapper rétegen keresztül.
- **4. bekezdés:** Numerikus azonosság igazolása: a szimulációban futó algoritmus és az ECU mikrokontrolleren futó C kód 1:1 bitpontos megfelelősége.

#### 6.3. Szimulációs vizsgálati mátrix és terhelési profilok
- **5. bekezdés:** Validációs szcenáriók definiálása: 
  1. Hidegindítás és állóhelyzeti pozíciófogás HFI-vel;
  2. Gyorsítás kis fordulatszámtól a névleges sebességig;
  3. Pozitív és negatív névleges nyomatéklépcsők;
  4. Mezőgyengítési üzemmód vizsgálata.

#### 6.4. A hibrid átváltás tranziens vizsgálata
- **6. bekezdés:** A HFI $\to$ SMO és SMO $\to$ HFI átmenet viselkedése állandó és dinamikusan változó nyomaték mellett.
- **7. bekezdés:** Szöghiba-lefolyás, fázisfolytonosság és nyomatéktüske-mentesség kiértékelése állapot-előkészített blending mellett.

#### 6.5. Régi és új sensorless eljárás összehasonlítása szimulációban
- **8. bekezdés:** Szimulációs összehasonlító eredmények nagy nyomatékú telített tartományban: a régi skalár módszer szögvesztése vs. az új Full Flux-LUT módszer stabil hibakorlátja.
- **9. bekezdés:** Paraméterérzékenységi vizsgálatok: állórész-ellenállás növekedése (+50% hőmérséklet miatt), fluxuscsökkenés (-10%), induktivitás-eltérés hatása.

*Ábrák:*
- 6-1. ábra: A Matlab/Simulink hajtásrendszer áttekintő modellstruktúrája.
- 6-2. ábra: Szimulált terheléslépcső válasz: referenciasebesség, becsült és valós szög, fázisáramok.
- 6-3. ábra: Hibrid átváltási tranziens szimulációs diagramja (szöghiba és nyomaték-hullámosság).
- 6-4. ábra: Régi és új módszer szimulációs összevetése: szöghiba a forgatónyomaték függvényében.

---

### 7. Fejezet: Kísérleti tesztpadi validáció, eredmények és konklúziók
*Célja: A valós beágyazott tesztpadi mérések bemutatása, a szimuláció és a mérés összevetése, a régi és új eljárás kísérleti értékelése, valamint a diplomamunka záró szintézise a tanszéki feladatkiírás tükrében.*

#### 7.1. A kísérleti tesztpad és referenciamérés
- **1. bekezdés:** A tesztpad mechanikai és villamos felépítése: vizsgált EPS motor, hajtó inverter és vezérlő ECU, ellenoldali aktív terhelőmotor (dinamométer), precíziós tápegység.
- **2. bekezdés:** Referenciamérés ("ground truth"): nagyfelbontású abszolút optikai szögadó, mérőjelek szinkronizálása és adatgyűjtés (XCP protokoll, oszcilloszkóp).

#### 7.2. Beágyazott implementáció és futási idő vizsgálat
- **3. bekezdés:** A beágyazott szoftver felépítése az AUTOSAR CDD rétegben: ISR prioritások, fast-loop időzítés ($100\ \mu\text{s}$).
- **4. bekezdés:** Erőforrás-elemzés és futási idők kimérése: HFI és STO-SMO számítási időigénye, Flash/RAM memóriaterhelés a mikrokontrolleren.

#### 7.3. Kísérleti mérési eredmények
- **5. bekezdés:** Állóhelyzeti és kis sebességű HFI mérések: szögkövetési hiba üresjáratban és névleges terhelés mellett.
- **6. bekezdés:** Nagy sebességű Super-Twisting SMO mérések: szögpontosság állandósult állapotban és dinamikus fordulatszám-váltásoknál.
- **7. bekezdés:** Teljes hibrid ciklus mérése: oda-vissza átváltás valós EPS kormányzási terhelési ciklus közben.

#### 7.4. Szimuláció vs. mérés és a régi módszerrel való összevetés
- **8. bekezdés:** Modell és valóság eltéréseinek elemzése: inverter nemlinearitások, mérési zaj és termikus melegedés kísérleti hatásai.
- **9. bekezdés:** Régi és új sensorless eljárás kísérleti összehasonlítása: a Full Flux-LUT tenzoros HFI és STO-SMO által elért szöghiba-csökkenés és stabilitásjavulás számszerű összefoglalása.

#### 7.5. Összefoglalás, az egyetemi feladatkiírás értékelése és kitekintés
- **10. bekezdés:** Tételes önértékelés: A tanszéki feladatkiírás (`DT_RévészM-1.docx`) mind a 8 pontjának megvalósulási igazolása.
- **11. bekezdés:** A munka legfőbb tudományos és mérnöki eredményeinek összegzése.
- **12. bekezdés:** Jövőbeli fejlesztési lehetőségek: online differenciális induktivitás-adaptáció, kiterjesztett akusztikai zajcsökkentés, funkcionális biztonsági (ISO 26262 ASIL-D) minősítés előkészítése.

*Ábrák és táblázatok:*
- 7-1. ábra: A laboratóriumi EPS motortesztpad fényképe és kapcsolási vázlata.
- 7-2. táblázat: Beágyazott végrehajtási idők és mikrokontroller erőforrás-kihasználtság.
- 7-3. ábra: Kísérleti szögkövetési és szöghiba időfüggvények HFI, SMO és átváltási üzemben.
- 7-4. ábra: Szöghiba spektrum (FFT) összehasonlítás a régi és új eljárás között.
- 7-5. táblázat: A feladatkiírás 8 pontjának tételes teljesülési mátrixa.

---

## 3. Redundancia-megelőzési és Szerkesztési Szabályok

1. **Egyetlen Központi Hardver Paramétertábla:**
   A gép fizikai adatait (feszültség, pólusszám, névleges áram, $f_{pwm}$) és a mért LUT táblákat kizárólag a **3. fejezet (3-1. táblázat)** definiálja. A 6. és 7. fejezet erre hivatkozik, nem ismétel adatokat.
2. **Koordinátatranszformációk Szintaktikai Egysége:**
   A Clarke- és Park-transzformációk képletei kizárólag a **2. fejezetben** szerepelnek. A 4. és 5. fejezet közvetlenül a $\mathbf{P}(\theta)$ és $\mathbf{J}$ operátorokat alkalmazza.
3. **Régi és Új Algoritmus Éles Elhatárolása:**
   A régi skalár HFI és konstans SMO kizárólag a **4. fejezetben** (mint baseline és korlát) és a **6.5 / 7.4 szakaszokban** (mint összehasonlítási alap) szerepel. Az **5. fejezet** tisztán az új Full Flux-LUT megoldást tárgyalja.
4. **Ábrák Célzott Elhelyezése:**
   Nincs ismétlődő grafikon; a `Diplomamunka_Feleves_Beszamolo.pptx` és a `tools/` scriptek diagramjai fejezetenként 2-5 kulcsábrára koncentrálódnak.
