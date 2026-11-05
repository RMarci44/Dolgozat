# 4. Bevezetés és feladatkitűzés

## 4.1. Járműipari kontextus és az EPS hajtások követelményei

### 4.1.1. A villamos szervokormány (EPS) szerepe és a steer-by-wire rendszerek fejlődési irányai
A járművek villamosítása és az automatizált vezetési funkciók fejlődése a kormányrendszerek kialakítását is befolyásolja. A villamos szervokormány (Electric Power Steering, EPS) a rásegítő nyomatékot villamos hajtással állítja elő. Energetikai előnye, hogy a rásegítés teljesítményigénye a kormányzási feladathoz igazítható. Ezzel csökkenthető a hagyományos, folyamatosan hajtott hidraulikus szivattyú vesztesége; a vezérlő és az érzékelők ugyanakkor kormányzási beavatkozás nélkül is fogyasztanak energiát. A szakirodalom egyes járműalkalmazásokban 0,2–0,4 l/100 km üzemanyag-megtakarítást közöl; az érték érvényessége az adott alkalmazásra korlátozódik [[1]](https://doi.org/10.1109/MCS.2003.1251179).

A fejlett vezetéstámogató rendszerek a kormányművet aktív beavatkozóként is használják. A sávtartás, az automatizált parkolás és a vészhelyzeti kikerülés ezért a vezető rásegítésén túl önálló szög- és nyomatékbeavatkozást is igényelhet. A szükséges pontosságot, dinamikát és rendelkezésre állást az adott járműfunkció követelményei határozzák meg.

A tisztán elektronikus kormányzásban (Steer-by-Wire, SbW) nincs közvetlen mechanikai kapcsolat a kormánykerék és a kormányzott kerekek között. A kormánykerékoldali egység érzékeli a vezető szándékát és biztosítja a nyomatékvisszajelzést, a kerekeket pedig külön beavatkozó mozgatja. Ez nagyobb szabadságot ad a mechanikai elrendezésben, ugyanakkor különösen fontossá teszi a villamos hajtás hibatűrését [[2]](https://doi.org/10.1109/TTE.2020.3004694).

Az ISO 26262 szerinti biztonsági integritási szintet a rendszer veszélyelemzése és kockázatértékelése (HARA), illetve az egyes biztonsági célok határozzák meg; kormányzási alkalmazásban **ASIL-D** besorolás is előfordulhat [[3]](https://www.iso.org/standard/68383.html). Mechanikus kapcsolat esetén a rásegítés lekapcsolása után megmaradhat a kézi kormányzás lehetősége, bár az ehhez szükséges erő jelentősen megnőhet. Mechanikus kapcsolat nélküli rendszernél viszont a kormányzási képességet villamos hiba esetén is fenn kell tartani a meghatározott biztonsági cél szerint. Ennek egyik megközelítése az üzemfolytonos hibatűrés: a rendszer egyes hibák mellett is biztosítja a szükséges, esetleg korlátozott működést [[4]](https://doi.org/10.1016/j.arcontrol.2019.04.001). A dolgozat a helyzetbecslés műszaki vizsgálatára terjed ki, nem funkcionális biztonsági megfelelőség igazolására.

A zaj és a rezgés mérséklése szintén fontos tervezési szempont. A hajtás nyomatéklüktetése és fogazási nyomatéka a kormánymechanikán keresztül érzékelhető rezgést okozhat; az érzékelhetőség a mechanikai átviteltől és a gerjesztés frekvenciájától is függ [[5]](https://doi.org/10.1109/TIA.2010.2070473), [[6]](https://doi.org/10.1016/j.apergo.2008.06.001). A helyzetbecslés hibája az áramvektor irányán keresztül befolyásolja a nyomatékot, ezért a becslő értékelésekor a szögkövetés mellett a hullámosságot és az átváltási tranzienseket is vizsgálni kell. Az akusztikai megfelelőség megállapításához ugyanakkor külön zaj- és rezgésmérés szükséges.

---

### 4.1.2. A belső állandómágneses szinkronmotor (IPMSM) alkalmazása EPS-hajtásokban
A dolgozatban vizsgált villamos szervokormány hajtógépe belső állandómágneses szinkronmotor (Interior Permanent Magnet Synchronous Motor, IPMSM). E géptípus alkalmazását az alábbi elektromechanikai szempontok indokolják:

1. **Kiemelkedő nyomatéksűrűség és hatásfok szűk beépítési környezetben:**  
   Az EPS-motor elhelyezésétől függően a kormánymű vagy a kormányoszlop szűk beépítési térfogatában kell biztosítani a szükséges folyamatos és csúcsnyomatékot. A nagy energiasűrűségű állandómágnesek kedvező nyomatéksűrűséget tesznek lehetővé, a tényleges tömeg-, térfogat- és hatásfokelőny azonban az adott gépkonstrukciótól és munkaponttól függ.
2. **Mágneses anizotrópia (szaliencia) és a reluktancia-nyomaték szerepe:**  
   A felületi mágneses szinkronmotorok (SPMSM) egyszerű, telítetlen modelljében gyakran $L_d\approx L_q$. A mágnesek relatív permeabilitása a levegőéhez közeli ($\mu_r\approx1{,}05$), de a valós gép ettől még nem tökéletesen izotróp. A belső mágneselrendezés eltérő mágneses ellenállást hoz létre a hossz- és keresztirányú tengely mentén. A szokásos IPMSM-modellben emiatt $L_q>L_d$, azaz a geometriai szaliencia aránya $\xi=L_q/L_d>1$ [[7]](https://doi.org/10.1109/28.703973). Ez a viszony konstrukció- és munkapontfüggő; a telített gépet a későbbiekben teljes differenciális induktivitás tenzor írja le.  
   A motor mechanikai nyomatéka ennek következtében két fizikailag elkülönülő összetevőből áll:
   $$M_{mi} = \frac{3}{2}p \left[ \Psi_{PM} i_q + (L_d - L_q) i_d i_q \right]$$
   ahol az első tag a permanens mágneses mező és a keresztirányú áram kölcsönhatásából származó szinkron nyomaték, míg a második tag a forgórész anizotrópiájából fakadó reluktancia-nyomaték. Negatív $d$-tengelyi áram ($i_d < 0$) injektálásával a reluktancia-tag előjele pozitívvá válik, ami azonos állórészáram mellett jelentős többletnyomatékot szolgáltat a maximális nyomaték/áram (Maximum Torque Per Ampere, MTPA) munkapontokban.
3. **Kis feszültségű fedélzeti hálózat és nagy nyomatékigény:**  
   Haszongépjárművek villamos kormányrásegítése és elektrohidraulikus hajtása nagy teljesítményű motorvezérlést igényelhet [[8]](https://doi.org/10.1007/s12239-016-0042-9), [[9]](https://doi.org/10.1049/iet-est.2013.0050). A vizsgált, névlegesen $24\ \text{V}$-os, jellemzően $28\ \text{V}$ körüli hálózatról táplált hajtás $20\ \text{N}\,\text{m}$ körüli munkapontjai nagy fázisáramot igényelnek. A jármű tengelyterheléséből és fogaslécerő-igényéből a szükséges motornyomaték csak a mechanikai áttétel és hatásfok ismeretében számítható. A reluktancia-nyomaték MTPA szerinti kihasználása adott nyomaték mellett csökkentheti az áramot és az ohmos veszteséget, de az előny mértéke munkapont- és konstrukciófüggő.
4. **Alacsony forgórész-tehetetlenségi nyomaték és dinamika:**  
   A forgórész tehetetlenségi nyomatéka befolyásolja a hajtás dinamikáját. Azonos hosszúságú és sűrűségű homogén tömör hengerek összevetésekor $J=\tfrac12\rho\pi\ell r^4$, a valódi mágneses forgórész méretezése azonban ennél összetettebb. A felületi mágneses gép CFRP-hüvelyének vizsgálata [[10]](https://doi.org/10.1007/s12206-020-1221-1) önmagában nem igazolja minden IPMSM kisebb átmérőjét vagy tehetetlenségét. A gyors kormánymozgások és az elkerülő manőverek fontos dinamikai feladatok [[11]](https://www.iso.org/standard/54509.html), [[12]](https://doi.org/10.1109/TITS.2011.2158424), de a kormánykerék szögsebességéből a motortengely fordulatszáma csak az adott mechanikai áttétellel határozható meg.

---

### 4.1.3. A mechanikai pozícióérzékelő elhagyásának motivációi és a szenzor nélküli szoftveres redundancia
A mezőorientált szabályozásban (Field-Oriented Control, FOC) az állórészáramokat a forgórész mágneses mezőjével szinkronban forgó $dq$ koordinátarendszerbe kell transzformálni. Ehhez a forgórész pillanatnyi villamos szöghelyzetének ($\theta_e$) mért vagy becsült értéke szükséges. A közvetlen mérésre többek között rezolverek és mágneses szögjeladók használhatók.

A szögjeladó alkalmazásának mérnöki és gazdasági következményei is vannak:

* **Költség és beépítés:** Az érzékelő, a jelátalakító áramkör és a mechanikai rögzítés növeli az alkatrész- és szerelési igényt.
* **Kábelezés és csatlakozások:** A további vezetékek és érintkezők újabb lehetséges hibaforrásokat jelentenek. Elhagyásuk megbízhatóságra gyakorolt hatásának igazolása a becslő és a hibakezelés tulajdonságainak együttes értékelését igényli.
* **Környezeti igénybevétel:** A hőmérséklet, a rezgés és a szennyeződés az érzékelőt és rögzítését is terheli. A szükséges tűréshatárokat az adott beépítés követelményei határozzák meg.

A **szenzor nélküli (sensorless)** helyzetbecslés a motor villamos mennyiségeiből következtet a rotorhelyzetre. A „szenzor nélküli” kifejezés itt a mechanikai helyzetérzékelő kiváltására utal, az áram- és feszültségmérés megtartásával. Két lehetséges alkalmazási célja:

1. **A helyzetérzékelő kiváltása:** A jeladó és kapcsolódó alkatrészei elhagyhatók, ha a becslő az előírt működési tartományban megfelelő információt szolgáltat.
2. **Analitikai redundancia:** A megfigyelő a fizikai szögmérővel párhuzamosan is működhet. Jeladóhiba esetén a becslés egy megfelelően kialakított vészüzem egyik bemenete lehet. Az átadás dinamikája és a járműszintű biztonság külön tervezést és validációt igényel [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[14]](https://doi.org/10.1109/TIE.2019.2952824).

---

## 4.2. A diplomatervezés célkitűzései és a mérnöki feladatok

A diplomamunka a Budapesti Műszaki és Gazdaságtudományi Egyetem Automatizálási és Alkalmazott Informatikai Tanszékének feladatkiírása alapján, a Knorr-Bremse Fékrendszerek Kft.-vel együttműködésben készült. A feladatkiírás nyolc feladatot határoz meg:

1. Az IPMSM motorok elméleti hátterének bemutatása.
2. A szenzor nélküli szabályozási stratégiák szakirodalmának áttekintése.
3. A megvalósítandó algoritmusok kiválasztása és a választás indoklása.
4. Egy szaliencia-alapú és egy indukált feszültség alapú helyzetbecslő megvalósítása MATLAB/Simulink környezetben, részletes szimulációs vizsgálatokkal.
5. A két becslési stratégia közötti váltás kidolgozása és szimulációs validálása.
6. A rendelkezésre álló tesztpad megismerése.
7. A szenzor nélküli stratégia beágyazott megvalósítása és kísérleti vizsgálata.
8. A szimulációs és mérési eredmények összevetése, teljesítményértékelés és következtetések megfogalmazása.

A fejlesztés kiindulópontja egy korábbi, redukált motormodellre épülő hibrid becslő volt. Kis fordulatszámon négyszöghullámú nagyfrekvenciás feszültséginjektálást (High-Frequency Injection, HFI), nagyobb fordulatszámon Super-Twisting csúszómód megfigyelőt (Sliding-Mode Observer, SMO) alkalmazott. Vizsgálata négy, egymással összefüggő problémára mutatott rá:

* **A telítődés és a keresztcsatolás részleges kezelése:** A kiinduló HFI-modell elhanyagolja az induktivitásmátrix kereszttagjait ($L_{dq}=L_{qd}=0$). A vizsgált motoron a telítődés és a kereszttelítődés miatt a főtengelyek elfordulnak; az azonosított $L_{dq}$ értéke elérheti a $\pm26{,}7\ \mu\text{H}$-t. Emiatt a diagonális modell detektorának meredeksége előjelet válthat. Az utólagos szögkorrekció mellett is maradhat $20^\circ$–$35^\circ$ villamos szöghiba, illetve zárt hurkú nyomatékirány-fordulás.
* **Térbeli fluxus felharmonikusok torzítása:** A 24 állórész-horony és a 8 forgórészpólus kölcsönhatásából adódóan a fluxuskapcsolódás és a differenciális induktivitás kifejezett hatodik rendű ($6\theta_e$) térbeli felharmonikust tartalmaz, amely kompenzáció nélkül pozíciófüggő szöghullámzást kelt.
* **Részleges feszültségmodell és szűrési fáziskésés az SMO-ban:** A nagy fordulatszámú tartományban a konstans induktivitású kiterjesztett indukált feszültségre (EEMF) épülő, térvektor-moduláció (SVPWM) előtti feszültségparancsot és belső aluláteresztő szűrőt ($\alpha_E=0{,}5$) használó megfigyelő fáziskésést és terhelésfüggő irányhibát szenved el.
* **Átváltási és mintavételi tranziensek:** Az időzített átmenet mellett a becslők pillanatnyi megbízhatóságát külön kell ellenőrizni. A feszültségalkalmazás és az árammintavétel időzítési eltérése pedig a motorválasz számítását is torzíthatja.

A dolgozat központi célja ezért egy teljes fluxustérképre épülő hibrid helyzetbecslő kidolgozása és vizsgálata. A kis sebességű ág a kalibrált, kereszttagokat is tartalmazó differenciális induktivitás tenzort és a hatodik térbeli felharmonikust használja. A nagyobb sebességű ág átlagolt fluxustérképre épülő implicit Super-Twisting megfigyelő. A két ág közötti átmenetet minőségi feltételek és az inaktív becslő állapotainak előkészítése támogatja.

A tervezési célok közé tartozik a nagy terhelésű, akár $25\ \text{N}\,\text{m}$ és $182{,}5\ \text{A}$ nagyságrendű munkapontok, valamint a $\pm4000\ \text{min}^{-1}$-ig terjedő fordulatszámok vizsgálata. A beágyazott megvalósításnak $100\ \mu\text{s}$ ciklusidőhöz és $1024\ \text{B}$ megszakítási veremkerethez kell igazodnia. A bemutatott mérések és statikus veremadatok e tervezési követelmények célzott értékelését szolgálják; a teljes tartománybeli robusztusság, a legrosszabb eseti futásidő és a teljes megszakítás veremigényének felső korlátja további igazolást igényel.

---

## 4.3. Az elvégzett mérnöki munka és saját hozzájárulások

A saját mérnöki munka a motorazonosítástól a becslő tervezésén át a szimulációs és próbapadi értékelésig terjedt. Fő eredményei:

1. **Beágyazott környezet feltárása:** a kéttekercselésű EPS-hajtás hardveres, szoftveres és időzítési feltételeinek elemzése a helyzetbecslő beillesztéséhez.
2. **Motorparaméter- és fluxusazonosítás:** ellenállás- és üresjárási mérések, valamint automatikus fluxusazonosítás alapján átlagos és felharmonikus fluxus-, illetve differenciális induktivitástáblák előállítása.
3. **A kiinduló becslő értékelése:** a diagonális HFI és a skalár indukáltfeszültség-modell matematikai és modellkörnyezetben végzett (Model-in-the-Loop, MIL) vizsgálata, majd a feltárt korlátok alapján az új architektúra követelményeinek megfogalmazása.
4. **Teljes fluxustérképes HFI fejlesztése:** két szögjelöltes áramválasz-predikció, skálafüggetlen illesztés, érzékenységi kapuzás, közös középszögű harmonikuskorrekció és indulási pólusteszt kialakítása.
5. **Teljes fluxustérképes SMO fejlesztése:** implicit középponti Super-Twisting megfigyelő és táblázatos feszültségmodellen alapuló fázisdetektor megvalósítása.
6. **Hibrid koordinátor és beágyazás:** a két becslőág közötti hiszterézises váltás, az inaktív ág előkészítése, a feszültségrekonstrukció és a két tekercsrendszer cikluskonzisztens együttműködése.
7. **Szimulációs és próbapadi értékelés:** munkaponti, dinamikus, zavarelhárítási és paramétereltérítési MIL-vizsgálatok, valamint rögzített próbapadi lefutások elemzése. A kiinduló és az új MIL-kampány nem párosított. A negatív fluxusperturbáció nagy hibát okozott, ezért az eredmények nem igazolják a teljes üzemi tartomány robusztusságát.

---

## 4.4. A dolgozat felépítésének áttekintése

A dolgozat felépítése a mérnöki munka menetét követi: a modellezést és az azonosítást a módszerválasztás, a becslő fejlesztése, majd a szimulációs és próbapadi értékelés követi. Az egyes fejezetek tartalma:

* **5. fejezet: IPMSM motor modellezése és mezőorientált szabályozása (FOC)**  
  Tárgyalja a vizsgált gép fizikai felépítését, a mágneses elrendezéseket és a szaliencia geometriai okait. Levezeti az álló és forgó koordináta-rendszerbeli dinamikai egyenleteket, a telítéses állapotleírást, valamint a mezőorientált áramszabályozás, az MTPA és a mezőgyengítés összefüggéseit az inverter-nemidealitásokkal (holtidő, feszültségesés) együtt.
* **6. fejezet: Motorparaméter- és fluxusazonosítás**
  Bemutatja az ellenállás és az alapfluxus független méréseit, majd az automatikus fluxusazonosítás menetét. Ismerteti a csillapított Gauss–Newton- és Fourier-alapú korrekciókat, az eredmények kiértékelését és a modell kölcsönösségi ellenőrzésének korlátait.
* **7. fejezet: A kiinduló szenzor nélküli helyzetbecslő és korlátai**
  Áttekinti a szakirodalmat, indokolja a módszerválasztást, és levezeti a kiinduló HFI és Super-Twisting SMO működését. A modellkorlátok és a vizsgálati tapasztalatok alapján megfogalmazza az új architektúra követelményeit.
* **8. fejezet: A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő**
  Bemutatja a kalibrált, teljes differenciális induktivitás tenzorra épülő HFI-t, a hatodik felharmonikus kompenzációját és az indulási pólustesztet. Levezeti az implicit középponti Super-Twisting SMO-t, majd ismerteti a nyolcállapotú koordinátort és a megvalósítás közelítéseit.
* **9. fejezet: Szimulációs modellezés és MIL vizsgálatok**
  Ismerteti a kéttekercselésű MATLAB/Simulink hajtásmodellt, a motorreprezentációkat és a beágyazott algoritmus szimulációs beillesztését. Kiértékeli a kiinduló becslőt, majd az új eljárás sebességrámpás, átváltási, zavart követő helyreállási és paramétereltérítési próbáit. Elkülöníti a sikeres vizsgálatokat a fennmaradó korlátoktól.
* **10. fejezet: Kísérleti tesztpadi validáció, eredmények és konklúziók**
  Bemutatja a tesztpadot, a referenciahelyzet mérését és az időzítési korrekciókat. Értékeli a próbapadi szöghibát, a naplózott futásidő-mérőszámot és a kiválasztott hívási láncok statikus veremigényét. Összeveti a szimulációs és mérési tapasztalatokat, majd a nyolc feladatponthoz rendeli az eredményeket és a fennmaradó korlátokat.
* **Irodalomjegyzék és Függelék**  
  Tartalmazza a felhasznált nemzetközi folyóiratcikkek, konferencia-kiadványok és szabványok hivatkozásait, valamint a generatív mesterséges intelligencia eszközök alkalmazásáról szóló egyetemi nyilatkozatot.

---

## 4.5. Hivatkozott szakirodalom a bevezetéshez

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** A. W. Burton, [*"Innovation drivers for electric power-assisted steering,"*](https://doi.org/10.1109/MCS.2003.1251179) IEEE Control Systems Magazine, vol. 23, no. 6, pp. 30–39, Dec. 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[2]](https://doi.org/10.1109/TTE.2020.3004694)** S. A. Mortazavizadeh, A. Ghaderi, M. Ebrahimi, and M. Hajian, [*"Recent Developments in the Vehicle Steer-by-Wire System,"*](https://doi.org/10.1109/TTE.2020.3004694) IEEE Transactions on Transportation Electrification, vol. 6, no. 3, pp. 1226–1235, Sep. 2020, doi: [10.1109/TTE.2020.3004694](https://doi.org/10.1109/TTE.2020.3004694).
* **[[3]](https://www.iso.org/standard/68383.html)** International Organization for Standardization, [*"ISO 26262:2018 Road vehicles — Functional safety (Parts 1–12),"*](https://www.iso.org/standard/68383.html) Geneva, Switzerland, 2018.
* **[[4]](https://doi.org/10.1016/j.arcontrol.2019.04.001)** C. Huang, F. Naghdy, H. Du, and H. Huang, [*"Fault tolerant steer-by-wire systems: An overview,"*](https://doi.org/10.1016/j.arcontrol.2019.04.001) Annual Reviews in Control, vol. 47, pp. 98–111, 2019, doi: [10.1016/j.arcontrol.2019.04.001](https://doi.org/10.1016/j.arcontrol.2019.04.001).
* **[[5]](https://doi.org/10.1109/TIA.2010.2070473)** R. Islam and I. Husain, [*"Analytical Model for Predicting Noise and Vibration in Permanent-Magnet Synchronous Motors,"*](https://doi.org/10.1109/TIA.2010.2070473) IEEE Transactions on Industry Applications, vol. 46, no. 6, pp. 2346–2354, Nov.-Dec. 2010, doi: [10.1109/TIA.2010.2070473](https://doi.org/10.1109/TIA.2010.2070473).
* **[[6]](https://doi.org/10.1016/j.apergo.2008.06.001)** M. Morioka and M. J. Griffin, [*"Equivalent comfort contours for vertical vibration of steering wheels: Effect of vibration magnitude, grip force, and hand position,"*](https://doi.org/10.1016/j.apergo.2008.06.001) Applied Ergonomics, vol. 40, no. 5, pp. 817–825, Sep. 2009, doi: [10.1016/j.apergo.2008.06.001](https://doi.org/10.1016/j.apergo.2008.06.001).
* **[[7]](https://doi.org/10.1109/28.703973)** M. J. Corley and R. D. Lorenz, [*"Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds,"*](https://doi.org/10.1109/28.703973) IEEE Transactions on Industry Applications, vol. 34, no. 4, pp. 784–789, Jul./Aug. 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[8]](https://doi.org/10.1007/s12239-016-0042-9)** B.-C. Jang, J. H. Kim, and S. M. Yang, [*"Application of rack type motor driven power steering control system for heavy vehicles,"*](https://doi.org/10.1007/s12239-016-0042-9) International Journal of Automotive Technology, vol. 17, no. 3, pp. 409–414, Jun. 2016, doi: [10.1007/s12239-016-0042-9](https://doi.org/10.1007/s12239-016-0042-9).
* **[[9]](https://doi.org/10.1049/iet-est.2013.0050)** C. Morton, C. M. Spargo, and V. Pickert, [*"Electrified hydraulic power steering system in hybrid electric heavy trucks,"*](https://doi.org/10.1049/iet-est.2013.0050) IET Electrical Systems in Transportation, vol. 4, no. 3, pp. 70–77, Sep. 2014, doi: [10.1049/iet-est.2013.0050](https://doi.org/10.1049/iet-est.2013.0050).
* **[[10]](https://doi.org/10.1007/s12206-020-1221-1)** Y. Zhou, L. Tian, S. Gao et al., [*"Design and testing of CFRP sleeve for a high-speed permanent magnet synchronous motor with surface-mounted rotor,"*](https://doi.org/10.1007/s12206-020-1221-1) Journal of Mechanical Science and Technology, vol. 35, no. 1, pp. 221–230, Jan. 2021, doi: [10.1007/s12206-020-1221-1](https://doi.org/10.1007/s12206-020-1221-1).
* **[[11]](https://www.iso.org/standard/54509.html)** International Organization for Standardization, [*"ISO 7401:2011 Road vehicles — Lateral transient response test methods — Open-loop test methods,"*](https://www.iso.org/standard/54509.html) Geneva, Switzerland, 2011.
* **[[12]](https://doi.org/10.1109/TITS.2011.2158424)** C. G. Keller, T. Dang, H. Fritz, A. Joos, C. Rabe, and D. M. Gavrila, [*"Active Pedestrian Safety by Automatic Braking and Evasive Steering,"*](https://doi.org/10.1109/TITS.2011.2158424) IEEE Transactions on Intelligent Transportation Systems, vol. 12, no. 4, pp. 1292–1304, Dec. 2011, doi: [10.1109/TITS.2011.2158424](https://doi.org/10.1109/TITS.2011.2158424).
* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu, and W. Kong, [*"Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity,"*](https://doi.org/10.1109/TPEL.2017.2783920) IEEE Transactions on Power Electronics, vol. 33, no. 10, pp. 8994–9004, Oct. 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang, and L. Yan, [*"An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM,"*](https://doi.org/10.1109/TIE.2019.2952824) IEEE Transactions on Industrial Electronics, vol. 67, no. 7, pp. 5913–5923, Jul. 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
