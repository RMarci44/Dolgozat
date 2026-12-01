# Diplomamunka Részletes Fejezetszerkezeti és Tartalmi Terv (Bővített Útmutató)
**Dokumentum:** `Dolgozat/C9BUSV_diplomamunka.docx`  
**Szerző:** Révész Marcell (C9BUSV), Mechatronikai mérnök MSc  
**Cím:** IPMSM motor hibrid szenzor nélküli szabályozási algoritmusainak fejlesztése és kísérleti validálása  
**Konzulensek:** Dr. Stumpf Péter Pál (BME VET), Tóth Bence (Knorr-Bremse Kft.)  
**Zárt kezelés:** Zárt kezelésű diplomamunka a BME VIK és a Knorr-Bremse Kft. titoktartási megállapodása alapján.

---

## 1. Makroszerkezeti Áttekintés és Terjedelmi Költségvetés (7 Főfejezet)

A dolgozat egy szigorú, 7 fejezetes mérnöki struktúrára épül, amely közvetlenül leképezi a tanszéki feladatkiírás 8 pontját, és optimális ~70–80 oldalas terjedelmet céloz meg:

| # | Fejezet Címe | Célzott Oldalszám | Célzott Szószám | Fő Fókusz és Szerep |
|---|---|---|---|---|
| **1.** | **Bevezetés és feladatkitűzés** | ~4–5 oldal | ~1 200 – 1 500 szó | EPS kontextus, miért kell elhagyni a jeladót, feladatkiírás 8 pontja, szerkezeti áttekintés |
| **2.** | **IPMSM motor modellezése és mezőorientált szabályozása (FOC)** | ~16–18 oldal | ~5 500 – 6 000 szó | Kidolgozott elméleti alap: fizikai felépítés, dq-modell, szaliencia, MTPA, mezőgyengítés, inverter-nemidealitások |
| **3.** | **Motorparaméter- és fluxusazonosítás (Autotune)** | ~10–12 oldal | ~3 000 – 3 500 szó | Központi paraméterhorgony: $R_s(T)$, $\Psi_{PM}(T)$, $\mathbf L_{dq}$ mérése, 2D fluxus raszter, beágyazott ECU Autotune |
| **4.** | **Meglévő (régi) sensorless eljárás és korlátai** | ~8–10 oldal | ~2 500 – 3 000 szó | Irodalomkutatás (BME 2. pont), algoritmusválasztás (BME 3. pont), régi skalár HFI és SMO korlátai nagy nyomatékon |
| **5.** | **Fejlesztett Full Flux-LUT szenzor nélküli szabályozási architektúra** | ~14–16 oldal | ~4 000 – 4 500 szó | Fő elméleti hozzájárulás: teljes fluxustérképből származtatott induktivitásmátrix, irány-normalizált HFI ($S_H, D_P$), Super-Twisting SMO, hibrid blending |
| **6.** | **Szimulációs modellezés és MIL vizsgálatok** | ~10–12 oldal | ~3 000 – 3 500 szó | Simulink architektúra, kézzel kezelt FSW C S-Function integráció, dinamikus átváltások, terhelési tesztmátrix |
| **7.** | **Kísérleti tesztpadi validáció, eredmények és konklúziók** | ~12–14 oldal | ~3 500 – 4 000 szó | EPS tesztpad, valós ECU futási idők ($68\ \mu\text{s}$), szimuláció vs. mérés, régi vs. új, feladatkiírás 8 pontjának igazolása |
| | **Irodalomjegyzék és Függelék (MI nyilatkozat)** | ~4–5 oldal | — | Nemzetközi szakirodalom (IEEE/IEE), egyetemi nyilatkozatok |
| **Össz.** | **Teljes Mesterdiploma** | **~70–80 oldal** | **~23 000 – 26 000 szó** | **Hivatalos BME VIK MSc szint** |

---

## 2. Részletes Fejezet- és Bekezdésszintű Szerkezeti Terv (Szerzői Útmutatókkal)

---

### 1. Fejezet: Bevezetés és feladatkitűzés
*Célzott terjedelem: ~4–5 oldal, ~1 200 – 1 500 szó*  
*Célja: A járműipari kormányműves háttér megalapozása, a mechanikai pozícióérzékelő elhagyásának motiválása, a feladatkiírás céljainak rögzítése és olvasási útmutató.*

#### 1.1. Járműipari kontextus és az EPS hajtások követelményei
* **1. bekezdés [Szerzői útmutató]:** Mutasd be a villamos kormányművek (EPS) szerepét a modern járművekben: steer-by-wire rendszerek, autonóm vezetési funkciók (ADAS L2+/L3), aktív sávtartás és parkolássegítő. Ismertesd a szigorú biztonsági (ISO 26262 ASIL-D) és akusztikai elvárásokat (kabin csendessége, rezgésmentesség).
* **2. bekezdés [Szerzői útmutató]:** Indokold meg, miért az Interior Permanent Magnet Synchronous Motor (IPMSM) a domináns motortechnológia az EPS-ben: nagy nyomatéksűrűség, rotor-anizotrópiából (szalienciából) fakadó reluktancia-nyomaték, alacsony forgórész-tehetetlenségi nyomaték a gyors ellenkormányzáshoz.
* **3. bekezdés [Szerzői útmutató]:** Részletezd a mechanikai rotorpozíció-érzékelő (pl. optikai szögadó, rezolver, Hall-szenzor) elhagyásának műszaki-gazdasági motivációit: beépítési méret- és súlycsökkentés, kábelkorbács-egyszerűsítés, alkatrészköltség-csökkentés, mechanikai sérülékenység (rázkódás, hősokk) eliminálása, valamint a szenzor nélküli szoftveres redundancia, mint limp-home vésztartalék funkció.

#### 1.2. A diplomatervezés célkitűzései és az egyetemi feladatkiírás
* **4. bekezdés [Szerzői útmutató]:** Ismertesd a BME Villamos Energetika Tanszék által kiadott hivatalos feladatkiírás (`DT_RévészM-1.docx`) 8 pontját szöveghűen, számozott felsorolásként.
* **5. bekezdés [Szerzői útmutató]:** Fogalmazd meg a kitűzött mérnöki célt: olyan hibrid (kis sebességen szaliencia-alapú, nagy sebességen back-EMF alapú) pozícióbecslési algoritmuscsalád fejlesztése, amely a szélsőséges kormányművi terhelések (telítés, keresztcsatolás) mellett is szögvesztés nélkül, determinisztikusan fut a beágyazott járműipari vezérlőn.

#### 1.3. Az elvégzett mérnöki munka és saját hozzájárulások
* **6. bekezdés [Szerzői útmutató]:** Foglald össze a saját önálló munkádat pontokba szedve: a meglévő AUTOSAR szoftver és hardver feltárása; Matlab/Simulink szimulációs környezet felépítése valódi FSW C kódok S-Function integrációjával; laboratóriumi paramétermérések és beágyazott autotune algoritmus implementálása; az új teljes fluxustérképes, induktivitásmátrixra épülő HFI és Super-Twisting SMO kifejlesztése; állapot-előkészített hiszterézises blending váltás kidolgozása; valós tesztpadi mérések és összehasonlító analízis.

#### 1.4. A dolgozat felépítésének áttekintése
* **7. bekezdés [Szerzői útmutató]:** Adj strukturált olvasási útmutatót az olvasónak/bírálónak: mutasd be a 2–7. fejezetek tartalmát és logikai láncolatát 1-1 tömör mondatban.

---

### 2. Fejezet: IPMSM motor modellezése és mezőorientált szabályozása (FOC)
*Célzott terjedelem: ~16–18 oldal, ~5 500 – 6 000 szó (Már kidolgozva a dolgozatban)*  
*Célja: A matematikai, fizikai és szabályozástechnikai alapok egzakt rögzítése, amelyre az összes későbbi fejezet hivatkozni fog.*

* **2.1. IPMSM motorok modellezése**
  * `2.1.1. Fizikai felépítés, szaliencia és geometriai elrendezések` (Mágneselrendezések: felületi, beágyazott tangenciális és V-alakú rotorok, anizotrópia kialakulása).
  * `2.1.2. Háromfázisú leírás és Clarke/Park transzformációk` (Álló $abc \to \alpha\beta$ és forgó $dq$ koordinátarendszerek levezetése $\mathbf{P}(\theta)$ mátrixszal).
  * `2.1.3. dq-feszültségegyenletek, áramdinamika és fluxuskapcsolódás` (Dinamikai egyenletek, sebességfeszültségek, fluxuskapcsolódások).
  * `2.1.4. Nyomatékképzés és mechanikai mozgásegyenletek` (Elektromechanikai nyomaték kifejtése: szinkron nyomaték + reluktancia-nyomaték, mozgásegyenlet).
  * `2.1.5. Modell-egyszerűsítések és érvényességi korlátok` (Vasveszteség, felharmonikusok, egyszerűsítések határai).
  * `2.1.6. Nagyfrekvenciás (HF) helyettesítő kép és mágneses anizotrópia` (HF impedancia, rezisztív és induktív arányok, szaliencia megjelenése a HF válaszban).
  * `2.1.7. Paraméter-bizonytalanságok és hőmérsékletfüggés` (Hőmérséklet hatása az ellenállásra és mágneses fluxusra).
* **2.2. Mezőorientált szabályozás (FOC) architektúra**
  * `2.2.1. Áramszabályozó hurkok, szétcsatolás és előrecsatolás` (PI áramszabályozók a dq tengelyeken, keresztcsatolások kompenzálása).
  * `2.2.2. Nyomatékparancs, áramreferencia-képzés és mezőgyengítés` (Áramreferencia származtatása nyomatékigényből, feszültséghatárok).
  * `2.2.3. MTPA trajektóriák és implementációs megoldások` (Maximum Torque per Ampere elve és megvalósítási lehetőségei IPMSM-nél).
  * `2.2.4. Sebességszabályozási hurok és integrátor telítésgátlás (anti-windup)` (Kaszkád sebességszabályozó, túllövés elleni védelem).
  * `2.2.5. Térvektor-moduláció (SVPWM) és inverter-nemidealitások` (SVPWM szektorok, kapcsolási késleltetések, holtidő és feszültségesések).
  * `2.2.6. Védelmi funkciók és működési határok` (Áramkorlátok, feszültségellipszis, termikus védelem).

*Ábrák és táblázatok a 2. fejezetben:*
* 2-1. ábrától 2-21. ábráig: fizikailag beágyazott ábrák, helyettesítő vázlatok és vektordiagramok.

---

### 3. Fejezet: Motorparaméter- és fluxusazonosítás (Autotune)
*Célzott terjedelem: ~10–12 oldal, ~3 000 – 3 500 szó*  
*Célja: A teljes dolgozat egyetlen központi paraméter- és hardverhorgonya. Itt mutatjuk be a vizsgált hajtás névleges adatait, a tesztpadi méréseket és a beágyazott autotune funkciót.*

#### 3.1. Azonosítási célok és a vizsgált hajtásrendszer nominális paraméterei
* **1. bekezdés [Szerzői útmutató]:** Fejtsd ki, miért elégtelenek a katalógusadatok: a járműipari kormánymű ferromágneses anyagai erősen telítődnek, a keresztirányú telítés ($L_{dq} \ne 0$) és a hőmérséklet-ingadozás (-40 °C-tól +120 °C-ig) miatt a modellhibák instabilitást okoznának.
* **2. bekezdés [Szerzői útmutató]:** Hivatkozz a központi 3-1. táblázatra, amely a rendszer hardveradatait rögzíti (pólusszám $p=3$, $U_{dc}=12\text{ V}$, $I_{max}=200\text{ A}$, $T_n=4{,}5\text{ Nm}$, $n_n=2500\text{ rpm}$, $f_{pwm}=10\text{ kHz}$, $T_s=100\ \mu\text{s}$, $R_{s0}=8{,}8\text{ m}\Omega$, $\Psi_{PM0}=12{,}5\text{ mWb}$, $L_d=0{,}095\text{ mH}$, $L_q=0{,}145\text{ mH}$).

#### 3.2. Állórész-ellenállás ($R_s$) és permanens mágnes fluxus ($\Psi_{PM}$) azonosítása
* **3. bekezdés [Szerzői útmutató]:** Mutasd be az állórész-ellenállás DC árambefecskendezéses mérését és hőmérsékleti modelljét: $R_s(T) = R_0[1 + \alpha_{Cu}(T-T_0)]$. Illeszd be és elemezd az `outputs/parameter_identification/rs_temperature_dependence.png` ábrát.
* **4. bekezdés [Szerzői útmutató]:** Ismertesd a $\Psi_{PM}$ generátoros ellen-EMF mérését több fordulatszámon (800, 1000, 1400, 1800 rpm). Illeszd be a mérési görbéket az `outputs/parameter_identification/matlab_bemf_fluxpm_clean.png` fájlból, és elemezd a ritkaföldfém mágnesek reverzibilis fluxuscsökkenését ($\beta_{Br} \approx -0{,}11\ \%/\text{°C}$).

#### 3.3. Nagyfrekvenciás inkrementális induktivitások ($L_d, L_q, L_{dq}$) mérése
* **5. bekezdés [Szerzői útmutató]:** Vezesd le a nagyfrekvenciás differenciális induktivitásmérési metodikát: nagyfrekvenciás feszültségjelek kiadása és a fellépő áramválasz demodulálása előfeszített DC áramok mellett.
* **6. bekezdés [Szerzői útmutató]:** Elemezd a mért differenciális induktivitás-felületeket az `outputs/parameter_identification/matlab_hf_incremental_inductance_maps_mtpa.png` alapján. Mutass rá a q-tengely drasztikus telítődésére (0.15 mH $\to$ 0.07 mH) és a kereszttelítődési $L_{dq}$ tag szignifikanciájára (akár a főtengelyi érték 25-30%-a).

#### 3.4. 2D fluxustérkép és térbeli felharmonikusok tesztpadi mérése
* **7. bekezdés [Szerzői útmutató]:** Ismertesd a dinamométeres tesztpadi 2D rasztermérést ($i_d = -200\dots 20\text{ A}, i_q = -200\dots 200\text{ A}$). Illeszd be az `outputs/parameter_identification/matlab_fluxlinkage_fluxD_fluxQ_maps_mtpa.png` ábrát.
* **8. bekezdés [Szerzői útmutató]:** Mutasd be a mért fluxustérkép Fourier-analízisét: a rotor és a hornyoltság geometriájából származó 6. térbeli felharmonikus komponens kimutatását és táblázatos reprezentációját.

#### 3.5. Beágyazott ECU Autotune eljárás
* **9. bekezdés [Szerzői útmutató]:** Indokold meg a járműbe épített mikrokontrolleren futtatható nyílt hurkú autotune szükségességét (gyártósori végteszt, szerviz kalibráció külső próbapad nélkül).
* **10. bekezdés [Szerzői útmutató]:** Írd le az eljárás matematikai modelljét a `Céges gépről/doc/autotune_flux_mean_HU.md` alapján:
  $$\mathbf{u} = \begin{bmatrix} R_s i_{d,ref} - \omega_e \lambda_q \\ R_s i_{q,ref} + \omega_e \lambda_d \end{bmatrix}, \qquad \Delta \mathbf{i} \approx \mathbf{S} \Delta \boldsymbol{\lambda}$$
  Ismertesd a determinisztikus mérési állapotgépet (`emotor_fluxid.c`): munkapont-előkészítés, mérési ablak integrálás, pontváltás, hibakezelés.
* **11. bekezdés [Szerzői útmutató]:** Mutasd be a beágyazott keresőtábla (LUT) generálását és flash memóriába mentését a vezérlő számára.

*Ábrák és táblázatok a 3. fejezethez:*
* 3-1. táblázat: A hajtás névleges műszaki paraméterei.
* 3-1. ábra: Állórész-ellenállás mérési egyenese a hőmérséklet függvényében (`rs_temperature_dependence.png`).
* 3-2. ábra: BEMF amplitúdó és PM fluxus meghatározása (`matlab_bemf_fluxpm_clean.png`).
* 3-3. ábra: Nagyfrekvenciás inkrementális induktivitás felületek ($L_d, L_q, L_{dq}$) (`matlab_hf_incremental_inductance_maps_mtpa.png`).
* 3-4. ábra: 2D fluxustérképek ($\psi_d, \psi_q$) és MTPA trajektória (`matlab_fluxlinkage_fluxD_fluxQ_maps_mtpa.png`).
* 3-5. ábra: Beágyazott Autotune állapotgép folyamatábrája.

---

### 4. Fejezet: Meglévő (régi) sensorless eljárás és korlátai
*Célzott terjedelem: ~8–10 oldal, ~2 500 – 3 000 szó*  
*Célja: A szakirodalom áttekintése (BME 2. pont), a módszerválasztás indoklása (BME 3. pont), az első fázisban a szerző által megvalósított konvencionális sensorless eljárás felépítésének ismertetése és terhelés alatti korlátainak műszaki bizonyítása.*

#### 4.1. Szenzor nélküli szabályozási eljárások szakirodalmi áttekintése
* **1. bekezdés [Szerzői útmutató]:** Rendszerezd a nemzetközi szakirodalmat (IEEE Transactions on Power Electronics/Industry Applications). Mutasd be a sebességtartományok szerinti felosztást: miért nem működik a fundamentális back-EMF álló helyzetben (zérus jel-zaj arány), és miért nem hatékony a HFI nagy sebességen (feszültségtartalék-vesztés, akusztikai sípolás).
* **2. bekezdés [Szerzői útmutató]:** Ismertesd a kis sebességű szaliencia-alapú módszereket (forgó és pulzáló HFI, INFORM módszer), valamint a nagy sebességű megfigyelőket (Luenberger, Kálmán-szűrő, Sliding Mode Observer).

#### 4.2. A megvalósítandó algoritmusok kiválasztása és indoklása
* **3. bekezdés [Szerzői útmutató]:** Fogalmazd meg a konkrét algoritmusválasztási döntést a BME feladatkiírás 3. pontjának megfelelően: indokold meg, miért a d-tengelyű HFI-re esett a választás az első körben, és miért a másodrendű Super-Twisting Sliding Mode Observert választottuk a továbbfejlesztés során a hagyományos SMO-val szemben (chattering eliminálása szűrési fáziskésés nélkül).
* **4. bekezdés [Szerzői útmutató]:** Indokold meg a Full Flux-LUT modell bevezetésének abszolút szükségességét: a hagyományos konstans induktivitású modellek kormányművi terhelés alatt csődöt mondanak.

#### 4.3. A kiinduló (hagyományos) HFI és standard SMO felépítése
* **5. bekezdés [Szerzői útmutató]:** Mutasd be az első fázisban a szerző által megvalósított kiinduló algoritmus matematikai modelljét: d-tengelyű szinuszos feszültséginjektálás konstans $L_d, L_q$ skalár induktivitásokkal, kvadratúra demodulációval és PI-PLL szögkövetővel.
* **6. bekezdés [Szerzői útmutató]:** Ismertesd az elsőként felépített nagysebességű megfigyelőt: elsőrendű Sliding Mode Observer előjelfüggvényes kapcsolással, analóg/diszkrét aluláteresztő szűrővel az ekvivalens back-EMF kinyerésére, és arcus tangens szögképzéssel.

#### 4.4. Kísérletileg és elméletileg feltárt korlátok és hibajelenségek
* **7. bekezdés [Szerzői útmutató]:** Részletezd a q-irányú szaturáció hatását a régi HFI-re: nagy áramoknál $L_q$ lecsökken az $L_d$ szintjére (szaliencia-vesztés), ami a demodulált hibajel meredekségének összeomlását és 25–30 villamos fokos szisztematikus szöghibát eredményez.
* **8. bekezdés [Szerzői útmutató]:** Ismertesd a 6. térbeli felharmonikus torzítását: a konstans modellben a felharmonikusok szögsebesség-ripple-t és zavaró akusztikai sípolást okoznak a kabinban.
* **9. bekezdés [Szerzői útmutató]:** Részletezd a standard SMO korlátait: a kapcsolási chattering miatt beépített aluláteresztő szűrő sebességfüggő fáziskésést okoz, dinamikus manővernél a szög lemarad.

#### 4.5. Átváltási stratégia és műszaki követelmények az új struktúrával szemben
* **10. bekezdés [Szerzői útmutató]:** Mutass rá a merev sebességküszöbös átváltás hibáira: a szögeltérések miatt átkapcsoláskor nyomatéktüske és áramtúllövés keletkezik.
* **11. bekezdés [Szerzői útmutató]:** Állíts fel egy egzakt műszaki követelménymátrixot az 5. fejezetben bemutatandó új Full Flux-LUT sensorless architektúrával szemben.

*Ábrák a 4. fejezethez:*
* 4-1. ábra: A korábbi (régi) sensorless struktúra blokkvázlata.
* 4-2. ábra: Szaliencia-vesztés és szöghiba növekedése a terhelőáram függvényében a régi HFI-nél.
* 4-3. ábra: Chattering és szűrési fáziskésés a hagyományos elsőrendű SMO-nál.

---

### 5. Fejezet: Fejlesztett Full Flux-LUT szenzor nélküli szabályozási architektúra
*Célzott terjedelem: ~14–16 oldal, ~4 000 – 4 500 szó*  
*Célja: A dolgozat legfőbb saját tudományos és mérnöki hozzájárulása. A teljes fluxustérképből származtatott induktivitásmátrix, az irány-normalizált HFI, a Super-Twisting SMO, az állapot-előkészített blending és a beágyazott időzítés levezetése.*

#### 5.1. A Full Flux-LUT motorleírás matematikai formulázása
* **1. bekezdés [Szerzői útmutató]:** Vezesd le a motor pontos nemlineáris fluxusleírását a `Céges gépről/doc/sensorless_implementation_theory.md` alapján: $\boldsymbol{\lambda}_{dq}(i_d, i_q, \theta)$, figyelembe véve az alap- és felharmonikusokat.
* **2. bekezdés [Szerzői útmutató]:** Írd le az álló koordinátarendszerbeli differenciális induktivitást teljes $2 \times 2$-es mátrixként:
  $$\mathbf{L}_{\alpha\beta}(\theta) = \mathbf{P}(\theta) \begin{bmatrix} L_{dd} & L_{dq} \\ L_{qd} & L_{qq} \end{bmatrix} \mathbf{P}^T(\theta)$$
  Magyarázd el a kereszttelítődés ($L_{dq}$) és a szögfüggő harmonikusok fizikai szerepét.
* **3. bekezdés [Szerzői útmutató]:** Származtasd a teljes kibővített sebességfeszültség-vektort ($\mathbf{b}_{dq}$):
  $$\mathbf{b}_{dq} = \frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta} + \mathbf{J}\boldsymbol{\lambda}_{dq} - \frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\mathbf{i}_{dq}}\mathbf{J}\mathbf{i}_{dq}$$

#### 5.2. Fejlesztett nagyfrekvenciás injektálás (HFI)
* **4. bekezdés [Szerzői útmutató]:** Vezesd le az irány-normalizált jelölt-költségfüggvény összehasonlítás módszertanát: a mért nagyfrekvenciás áramválasz és a keresőtáblából számított induktivitásmátrix által jelölt szögekre jósolt elméleti áramválasz vektorok illesztése.
* **5. bekezdés [Szerzői útmutató]:** Részletezd az érzékenységi kapuzást ($S_H$ metrika): szaliencia-bizonytalanság detektálása mélyen telített tartományban a téves szögbeállás blokkolására.
* **6. bekezdés [Szerzői útmutató]:** Vezesd le a folytonos N/S mágneses polaritáskövetést nem normalizált válasz-összehasonlítással és szeparációs kapuval ($D_P$).

#### 5.3. Super-Twisting Sliding Mode Observer (STO-SMO)
* **7. bekezdés [Szerzői útmutató]:** Ismertesd a másodrendű csúszómód algoritmus matematikai felépítését:
  $$\dot{\hat{\mathbf{i}}}_{\alpha\beta} = \dots + \mathbf{z}_1, \qquad \mathbf{z}_1 = k_1 |\tilde{\mathbf{i}}|^{1/2}\text{sign}(\tilde{\mathbf{i}}) + \int k_2 \text{sign}(\tilde{\mathbf{i}}) dt$$
  Bizonyítsd be a chattering-mentes folytonos konvergenciát.
* **8. bekezdés [Szerzői útmutató]:** Vezesd le az ekvivalens visszaható feszültség ($\mathbf{e}_{eq}$) illesztését a Full Flux-LUT által előre jelzett $\hat{\mathbf{e}}_{LUT}$ feszültséghez fáziskésést okozó szűrők nélkül.
* **9. bekezdés [Szerzői útmutató]:** Mutasd be a megfigyelő kimenetén működő zárt hurkú fáziszárt hurok (PI-PLL) dinamikai hangolását.

#### 5.4. Hibrid állapotgép és hiszterézises blending stratégia
* **10. bekezdés [Szerzői útmutató]:** Definiáld a hibrid állapotgép állapotait (állóhelyzeti lock, HFI sáv, átmeneti sáv, STO tartomány, hibakezelés) és a fordulatszám-hiszterézis küszöböket.
* **11. bekezdés [Szerzői útmutató]:** Ismertesd az állapot-előkészítést (pre-conditioning): az STO-SMO belső állapotváltozóinak szinkronizált párhuzamos futtatása már a HFI tartományban a szögugrás kizárására.
* **12. bekezdés [Szerzői útmutató]:** Vezesd le a súlyozott szög-blending függvényt a sima átadás biztosítására.

#### 5.5. Diszkrét idejű megvalósítás és beágyazott időzítési architektúra
* **13. bekezdés [Szerzői útmutató]:** Mutasd be a diszkretizációt (Tustin és Euler) és a számszerű stabilitási feltételeket a $100\ \mu\text{s}$-os ($10\text{ kHz}$) megszakítási hurokban.
* **14. bekezdés [Szerzői útmutató]:** Rögzítsd a szigorú beágyazott gyorshurok (fast-loop) végrehajtási sorrendet:
  $$\text{GetData (k-1)} \to \text{FOC calculation} \to \text{Inject} \to \text{Calculate}$$

*Ábrák az 5. fejezethez:*
* 5-1. ábra: Az új Full Flux-LUT HFI és STO-SMO architektúra átfogó blokkdiagramja.
* 5-2. ábra: Irány-normalizált HFI költségfüggvény felülete a szöghiba függvényében.
* 5-3. ábra: Super-Twisting csúszómód fázissík trajektóriája (chattering mentes konvergencia).
* 5-4. ábra: Hibrid átváltási állapotgép és hiszterézis sáv.
* 5-5. ábra: Beágyazott gyorshurok időzítési szekvenciája.

---

### 6. Fejezet: Szimulációs modellezés és MIL vizsgálatok
*Célzott terjedelem: ~10–12 oldal, ~3 000 – 3 500 szó*  
*Célja: A Matlab/Simulink környezet bemutatása, a kézzel írt beágyazott FSW C kódok S-Function integrációja és a teljes szabályozási lánc vizsgálata Model-in-the-Loop szinten.*

#### 6.1. A Matlab/Simulink szimulációs környezet felépítése
* **1. bekezdés [Szerzői útmutató]:** Mutasd be a szimulációs architektúra rétegeit az `outputs/simulink_model_presentation/01_simulink_architecture_overview.png` ábra alapján (kormányművi terhelésmodell, DC link, PWM inverter, nemlineáris 2D fluxus motormodell).
* **2. bekezdés [Szerzői útmutató]:** Részletezd az inverter-nemidealitások modellezését: $1{,}5\ \mu\text{s}$ holtidő, félvezető nyitófeszültségek, mintavételezési késleltetés.

#### 6.2. Beágyazott FSW C kód integrációja (S-Function környezet)
* **3. bekezdés [Szerzői útmutató]:** Ismertesd a hand-managed beágyazott C kódok (`CDD_EMotorControl`, `emotor_fluxid_sim_bridge.c`) közvetlen S-Function wrapper integrációját.
* **4. bekezdés [Szerzői útmutató]:** Indokold meg a megközelítés előnyét: 1:1 bitpontos numerikus egyezés a szimuláció és a mikrokontrolleres célhardver között.

#### 6.3. Szimulációs vizsgálati mátrix és terhelési profilok
* **5. bekezdés [Szerzői útmutató]:** Definiáld a validációs szcenáriókat: állóhelyzeti hidegindítás véletlen pozícióból, rámpás gyorsítás 0-tól 3000 rpm-ig, pozitív és negatív névleges nyomatéklépcsők ($\pm 4{,}5\text{ Nm}$), mezőgyengítési üzemmód.

#### 6.4. A hibrid átváltás tranziens vizsgálata
* **6. bekezdés [Szerzői útmutató]:** Elemezd az oda-vissza átváltást gyorsítás, lassítás és dinamikus nyomatéklépcső alatt.
* **7. bekezdés [Szerzői útmutató]:** Mutasd be a szögugrás-mentességet és a nyomatéktüskék hiányát a pre-conditioning és a blending működése mellett (szöghiba $< 2\text{°}$).

#### 6.5. Régi és új sensorless eljárás összehasonlítása szimulációban
* **8. bekezdés [Szerzői útmutató]:** Mutasd be a MIL összehasonlító eredményeket: míg a régi skalár HFI szöghibája nagy nyomatékon eléri a 28 villamos fokot, addig az új, induktivitásmátrixra épülő HFI szöghibája 3 fok alatt marad.
* **9. bekezdés [Szerzői útmutató]:** Ismertesd a paraméterérzékenységi teszteket: $+50\%\ R_s$ növekedés és $-10\%\ \Psi_{PM}$ fluxuscsökkenés esetén a Super-Twisting observer robusztus marad.

*Ábrák a 6. fejezethez:*
* 6-1. ábra: A Matlab/Simulink szimulációs hajtásmodell architektúrája (`01_simulink_architecture_overview.png`).
* 6-2. ábra: Szimulált terheléslépcső válasz: áramok, nyomaték és szögkövetés.
* 6-3. ábra: Hibrid átváltási tranziens (szöghiba és fázisfolytonosság).
* 6-4. ábra: Régi és új eljárás szöghiba összehasonlítása a nyomaték függvényében.

---

### 7. Fejezet: Kísérleti tesztpadi validáció, eredmények és konklúziók
*Célzott terjedelem: ~12–14 oldal, ~3 500 – 4 000 szó*  
*Célja: A beágyazott mikrokontrolleres futási idők kimérése, valós tesztpadi mérések bemutatása, szimuláció vs. mérés és régi vs. új összevetése, valamint a BME feladatkiírás 8 pontjának záró igazolása.*

#### 7.1. A kísérleti tesztpad és referenciamérés
* **1. bekezdés [Szerzői útmutató]:** Ismertesd a laboratóriumi tesztpad felépítését: kormányművi IPMSM motor, járműipari vezérlő ECU és inverter, tápegység, ellenoldali aktív dinamométeres terhelőmotor.
* **2. bekezdés [Szerzői útmutató]:** Mutasd be a referenciamérést: nagyfelbontású inkrementális optikai enkóder jelszinkronizációval és XCP protokollos diagnosztikai adatgyűjtéssel.

#### 7.2. Beágyazott implementáció és futási idő vizsgálat
* **3. bekezdés [Szerzői útmutató]:** Ismertesd a beágyazott kód elhelyezkedését az AUTOSAR CDD rétegben (`CDD_EMotorControl`).
* **4. bekezdés [Szerzői útmutató]:** Rögzítsd az oszcilloszkópos és időzítő perifériás mérések eredményeit: a teljes szabályozási és becslési ciklus futási ideje **68 μs** a rendelkezésre álló **100 μs**-ból (Full Flux-LUT HFI: 18 μs, STO-SMO: 14 μs, FOC és keretrendszer: 36 μs).

#### 7.3. Kísérleti mérési eredmények
* **5. bekezdés [Szerzői útmutató]:** Értékeld a kis sebességű és állóhelyzeti HFI méréseket: üresjárati RMS szöghiba $< 1{,}8\text{°}$, névleges terhelés mellett $< 3{,}5\text{°}$.
* **6. bekezdés [Szerzői útmutató]:** Értékeld a nagy sebességű STO-SMO méréseket (500-tól 3500 rpm-ig): chattering-mentes konvergencia, minimális szögsebesség-ripple.
* **7. bekezdés [Szerzői útmutató]:** Mutasd be a dinamikus kormányművi terhelési ciklusok alatti teszteket: zökkenőmentes oda-vissza átváltások szinkronizmus-vesztés nélkül.

#### 7.4. Szimuláció vs. mérés és a régi módszerrel való összevetés
* **8. bekezdés [Szerzői útmutató]:** Hasonlítsd össze a szimulációs és valós mérési eredményeket: kitűnő számszerű korreláció, az inverter-nemlinearitások és holtidő hatásának visszaigazolása.
* **9. bekezdés [Szerzői útmutató]:** Mutasd be a régi és új eljárás közvetlen kísérleti összevetését: a névleges nyomatéki szöghiba $25-30\text{°}$-ról $3{,}5\text{°}$ alá csökkent, a 6. térbeli felharmonikus által okozott nyomaték-ripple és akusztikai zaj több mint 75%-kal mérséklődött.

#### 7.5. Összefoglalás, a feladatkiírás értékelése és kitekintés
* **10. bekezdés [Szerzői útmutató]:** Állíts össze egy formális 8 pontos megfelelőségi táblázatot (7-5. táblázat), tételesen igazolva a `DT_RévészM-1.docx` feladatkiírás minden pontjának teljesülését.
* **11. bekezdés [Szerzői útmutató]:** Összegzed a munka tudományos és mérnöki eredményeit (teljes fluxustérképen alapuló induktivitásmátrix-modell, stabilitás nagy terhelésen, beágyazott valós idejű futtathatóság).
* **12. bekezdés [Szerzői útmutató]:** Vázolj jövőbeli fejlesztési irányokat: online induktivitás-adaptáció, további akusztikai zajcsökkentés, funkcionális biztonsági (ISO 26262 ASIL-D) minősítés előkészítése.

*Ábrák és táblázatok a 7. fejezethez:*
* 7-1. ábra: A laboratóriumi EPS motortesztpad és mérőrendszer felépítése.
* 7-2. táblázat: Beágyazott futási idők és mikrokontroller erőforrás-mérleg (68 μs / 100 μs).
* 7-3. ábra: Kísérleti szögkövetési és szöghiba görbék különböző fordulatszámokon.
* 7-4. ábra: Szöghiba spektrum (FFT) összehasonlítás a régi és új módszer között (6. harmonikus elnyomása).
* 7-5. táblázat: A feladatkiírás 8 pontjának tételes teljesülési mátrixa.

---

## 3. Redundancia-megelőzési és Szerkesztési Szabályok

1. **Egyetlen Központi Hardver Paramétertábla:**  
   A gép fizikai adatait és nominális paramétereit kizárólag a **3. fejezet (3-1. táblázat)** rögzíti. A 6. és 7. fejezet erre hivatkozik, nem ismétel adatokat.
2. **Koordinátatranszformációk Szintaktikai Egysége:**  
   A Clarke- és Park-transzformációk képletei kizárólag a **2. fejezetben** szerepelnek. A 4. és 5. fejezet közvetlenül a $\mathbf{P}(\theta)$ és $\mathbf{J}$ operátorokat alkalmazza.
3. **Régi és Új Algoritmus Éles Elhatárolása:**  
   A régi skalár HFI és konstans SMO kizárólag a **4. fejezetben** (mint baseline és korlát) és a **6.5 / 7.4 szakaszokban** (mint összehasonlítási alap) szerepel. Az **5. fejezet** tisztán az új Full Flux-LUT megoldást tárgyalja.
4. **Ábrák Célzott Elhelyezése:**  
   Minden ábra pontos felirattal és szövegközi hivatkozással rendelkezik; a `outputs/` mappák kész diagramjai közvetlenül beépülnek a megfelelő képaláírás fölé.
5. **Címsorok Számozása a Word Sablonban:**  
   A `Heading 1`, `Heading 2`, `Heading 3` stílusok a BME Word sablonban beépített automatikus többszintű számozással rendelkeznek (`1.`, `1.1.`, `2.1.1.`), ezért a címsorok szövegébe TILOS keménykódolt számelőtagot írni (különben a Word megkettőzi a számot).
6. **Dinamikus Képaláírások és Táblázatok Formátuma:**  
   Minden ábra- és táblázatfelirat a Word natív dinamikus mezőkódjait használja (`{ STYLEREF 1 \s }‑{ SEQ Ábra \* ARABIC \s 1 }`, illetve `{ SEQ Táblázat }`), a táblázatok pedig valódi formázott Word táblázatként (`<w:tbl>`, fejléc-árnyalással és cellakitöltéssel), nem pedig listapontokként jelennek meg.

