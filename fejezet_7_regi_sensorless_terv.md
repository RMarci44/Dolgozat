# 7. fejezet részletes terve: Meglévő (régi) sensorless eljárás és korlátai

Ez a dokumentum a fejezet kidolgozás előtti terve. A fejezetszöveg még nem készül el, a terv jóváhagyása után következik a Markdown-kidolgozás, majd külön jóváhagyással a Word-beillesztés.

## 0. Rögzített döntések

| # | Döntés |
|:---:|:---|
| 1 | A „régi eljárás” a saját első generációs hibrid becslő az `EPS_CurrentRefGen` projekt `7805103f` commitjának állapotában. Előtte csak a saját fejlődési lépések szerepelnek röviden. A külső fejlesztésű megoldás nem szerepel. |
| 2 | A korlátok elméleti és kódalapú levezetéssel szerepelnek. A fejezetben nincs szimulációs vagy mérési eredményábra, a számszerű régi–új összevetés a 9. és 10. fejezet feladata. |
| 3 | A teljes szakirodalmi áttekintés és a módszerválasztás (feladatkiírás 2. és 3. pont) a fejezet elején áll. A 8. fejezet csak a saját fejlesztéshez szükséges célzott forrásokat hozza. |
| 4 | A módszerszintű korlátok részletesen, a megvalósítási hibák egyetlen rövid összefoglaló bekezdésben, ellenőrizetlen számértékek nélkül szerepelnek. |
| 5 | A régi eljárás teljes levezetéssel szerepel, hogy a 8. fejezetben pontosan látszódjon az eltérés. Az 5. és 6. fejezetben már levezetett összefüggések nem ismétlődnek, csak hivatkozás történik rájuk. |
| 6 | Ábrák: elvi ábrák és egy, a 6. fejezet azonosított adataiból számított modellfeltétel-sérülési ábra. |
| 7 | A fejezet korlát → ok → követelmény táblázattal zárul, minden sor a 8. fejezet egy megoldására mutat. |

## 1. A fejezet helye és határai

**Feladatkiírási megfeleltetés:** 2. pont (irodalomkutatás), 3. pont (algoritmusválasztás és indoklás), valamint a 4–5. pont kiinduló megvalósítása (szaliencia-alapú és indukált feszültség alapú becslés, váltási algoritmus) a régi formában. A szimulációs vizsgálat a 9., a tesztpadi a 10. fejezetben szerepel.

**Amit a fejezet felhasznál, de nem vezet le újra:**

| Forrás | Felhasznált tartalom | Hivatkozás módja |
|:---|:---|:---|
| 5. fejezet, kisjelű HF-modell | (5.78)–(5.84): HF feszültség–áram kapcsolat, $\Delta\mathbf i\approx T_h\mathbf L^{-1}\mathbf u_h$, érvényességi feltételek | A 7.4.2 pont ebből indul, a skaláris esetre specializál |
| 5. fejezet, becsült tengelyek | 5-8. ábra, $\tilde\theta_e=\theta_e-\hat\theta_e$, $\mathbf i_{\hat d\hat q}=\mathbf P(\tilde\theta_e)\mathbf i_{dq}$ | Jelölés átvétele |
| 5. fejezet, megfigyelői alakok | (5.52)–(5.54) kiterjesztett indukált feszültség, (5.55)–(5.58) aktív fluxus | A 7.5 pont hivatkozza, nem vezeti le újra |
| 5. fejezet, inverter-nemidealitás | Holtidő-feszültséghiba | A 7.7.3 pont hivatkozza |
| 6. fejezet | $\Psi_{PM}\approx12{,}5\ \text{mWb}$, $R_\Sigma(T)$ modell, (6.36)–(6.38) differenciális mátrix, 6-6. ábra | A 7.7.1 pont számított ábrája és a 7.7.3 pont számpéldái |

**Amit a fejezet nem tárgyal:** az új Full Flux-LUT eljárás részleteit (8. fejezet), szimulációs és mérési eredményeket (9–10. fejezet), a külső fejlesztésű megoldást.

**Tervezett terjedelem:** kb. 16–20 oldal, 35–40 számozott képlet, 6 ábra, 3 táblázat.

## 2. Alfejezetenkénti terv

### Bevezető (2 bekezdés)

- A fejezet szerepe: a szakirodalmi háttér, a módszerválasztás és az első saját hibrid becslő bemutatása, valamint korlátainak levezetése.
- Átvezetés az 5. fejezet kisjelű modelljéből és a 6. fejezet azonosított mátrixából.
- Kerülendő: első személyű „saját méréseim” megfogalmazás, ASIL- és mikrokontroller-állítások forrás nélkül.

### 7.1. Szenzor nélküli helyzetbecslés szakirodalmi áttekintése

#### 7.1.1. A helyzetinformáció forrásai és a sebességtartományok

- Két fizikai információforrás: a sebességgel arányos indukált feszültség és a mágneses anizotrópia.
- Rövid levezetés a 6. fejezet $\Psi_{PM}$ értékével: az alapharmonikus indukált feszültség csúcsértéke $\hat e=\omega_e\Psi_{PM}$, $p=4$ mellett $100\ \text{min}^{-1}$-en kb. $0{,}52\ \text{V}$, $350\ \text{min}^{-1}$-en kb. $1{,}83\ \text{V}$, $450\ \text{min}^{-1}$-en kb. $2{,}36\ \text{V}$. Ez megmutatja, miért nem használható az indukált feszültség álló helyzet közelében, és miért kell az átváltási tartományt az inverter feszültséghibájához viszonyítani.
- Képlet: (7.1) $\hat e=p\,\omega_m\Psi_{PM}$.
- Források: Acarnley–Watson áttekintés, Holtz áttekintés, Corley–Lorenz [20].

#### 7.1.2. Szaliencia-alapú eljárások

- Forgó feszültségvektoros injektálás (Corley–Lorenz [20]), pulzáló injektálás a becsült $d$ tengelyen (Jang és mtsai), négyszöghullámú injektálás (Yoon és mtsai), INFORM (Schrödl), pszeudovéletlen injektálás az akusztikai zaj csökkentésére (meglévő [TPEL.2016.2569418] forrás).
- Közös korlátok: telítődés és kereszttelítődés okozta szögeltolás (Bianchi–Bolognani [23], Štumberger [39]), inverter-nemlinearitás (Guerrero és mtsai [33]), polaritás-kétértelműség és kezdeti pozíció (Jeong és mtsai), feszültségtartalék és akusztikai zaj.
- Nincs képlet, a matematikai részletek a 7.4 pontban, a választott módszerre szűkítve.

#### 7.1.3. Indukált feszültség alapú megfigyelők

- Modellalakok: kiterjesztett indukált feszültség (Chen [22]) és aktív fluxus (Boldea [21]), csak hivatkozással az 5. fejezetre.
- Megfigyelőtípusok: Luenberger, kiterjesztett Kálmán-szűrő (Bolognani és mtsai), MRAS, csúszómódú megfigyelő (Utkin, Kim és mtsai, Qiao és mtsai), Super-Twisting algoritmus (Levant, Moreno–Osorio, meglévő [13] és [14] forrás).
- Szögkinyerés: arkusztangens kontra PLL (Harnefors–Nee).
- Összevetési szempontok: modellfüggés, zajérzékenység, számítási igény, hangolhatóság.

#### 7.1.4. Hibrid, teljes sebességtartományú stratégiák

- Kemény kapcsolás, hiszterézises kapcsolás, súlyozott keverés és megfigyelőfúzió (Silva–Asher–Sumner és további ellenőrizendő hibrid áttekintés).
- Az állapotátadás (seeding) szerepe a szögugrás elkerülésében.

**7-1. táblázat:** A szenzor nélküli módszercsaládok összevetése. Oszlopok: módszer, hasznos sebességtartomány, modellfüggés, számítási igény, mellékhatás (zaj, feszültségtartalék), polaritáskezelés.

### 7.2. A módszerválasztás szempontjai és indoklása

- Szempontok: zérus fordulatszámú nyomatékképzés EPS-ben, a $100\ \mu\text{s}$-os gyors ciklus, a rendelkezésre álló jelek (mért fázisáramok, parancsolt feszültség, külön feszültségmérés nélkül), hangolhatóság, a két háromfázisú rendszer közös rotorhelyzete.
- Választás és indoklás:
  - kis sebességen négyszöghullámú, becsült $d$ tengelyű injektálás, mert a demodulációhoz nem kell aluláteresztő szűrő, és a PWM-frekvenciához közeli hordozó nagy sávszélességet ad,
  - nagy sebességen kiterjesztett indukált feszültség alapú csúszómódú megfigyelő Super-Twisting korrekcióval és PLL-lel, mert kis számítási igényű és modellhibával szemben robusztusabb, mint a lineáris megfigyelő,
  - a Kálmán-szűrő elvetése a számítási igény és a zajkovarianciák hangolása miatt, az MRAS elvetése a paraméterérzékenység miatt,
  - sebességküszöbös hibrid átváltás állapotátadással.
- Kerülendő: a régi vázlat „EKF mátrixinverzió miatt kockázatos” és mikrokontroller-típusra vonatkozó állításai forrás nélkül.

### 7.3. A kiinduló megvalósítás fejlődése (rövid, 2–3 bekezdés)

- 2025 ősze: pulzáló szinuszos injektálás az állórészi $\alpha$ tengelyen, kb. $800\ \text{Hz}$ hordozóval, szorzásos demodulációval és aluláteresztő szűréssel, $I_p$ ofszetkompenzációval. A belső összefoglaló szerint a szűrők lassították a dinamikát, és a működés kb. $100\ \text{min}^{-1}$-ig volt használható.
- 2025 decembere: áttérés a becsült $d$ tengelyű négyszöghullámú injektálásra, a nagy sebességű megfigyelő és az első átváltási logika megvalósítása.
- 2026 január–július: polaritásteszt, kereszttelítés-korrekció induktivitás-táblából, STO-SMO, súlyozott átváltás és állapotátadás, majd a modulok szétválasztása (`7805103f`).
- Csak dátumolt fejlesztési tényként szerepel, mérési eredmény nélkül. A forrás belső prezentáció és commit-történet, ezért a szövegben nem idézhető irodalomként.

### 7.4. A kis sebességű ág: négyszöghullámú injektálás

#### 7.4.1. Injektálás és mintavételi időzítés

- A feszültségimpulzus a becsült HFI-tengely irányában: (7.2) $\Delta\mathbf u_{dq}=V_{inj}s_k[\cos\delta,\ \sin\delta]^T$, $\delta=\hat\theta_H-\theta_{\mathrm{FOC}}$, $s_k=(+1,+1,-1,-1)$.
- Hordozófrekvencia: négy $100\ \mu\text{s}$-os ütem, $2{,}5\ \text{kHz}$.
- Amplitúdó: a MIL-konfigurációban ténylegesen $2\ \text{V}$. Feszültségtartalék: injektálás közben a szabályozó feszültséghatárát $1{,}5V_{inj}$-vel csökkenti.
- **7-2. ábra:** injektálási sorozat, a három áramminta ($i_0$, $i_1$, $i_2$) helye és a PWM-frissítés késleltetése.

#### 7.4.2. Háromminta-demoduláció és áramválasz

- (7.3) $\Delta\mathbf i_{\alpha\beta}=1{,}5\,\mathbf i_1-\mathbf i_0-0{,}5\,\mathbf i_2$.
- Levezetés két lépésben: a lineárisan változó alapharmonikus áram kioltása ($i=mt$ esetén zérus), majd a HF-növekmény kifejezése az (5.84) összefüggésből.
- (7.4) a becsült rendszerbe forgatott válasz: $\Delta\mathbf i_{\hat d\hat q}=\mathbf P^T(\hat\theta_H)\Delta\mathbf i_{\alpha\beta}$.
- Érvényességi feltétel: négy ütem alatt közel lineáris alapharmonikus áram, állandó munkapont és ismert késleltetés.

#### 7.4.3. A hibajel skaláris szaliencia-modellel

- A régi eljárás implicit modellje: $\mathbf L=\operatorname{diag}(L_d,L_q)$, $L_{dq}=0$.
- (7.5)–(7.7): admittancia-középérték és -különbség, $\Sigma_Y=\tfrac12(1/L_d+1/L_q)$, $\Delta_Y=\tfrac12(1/L_d-1/L_q)$, a becsült rendszerbeli válasz.
- (7.8) normált hibajel: $\varepsilon_H=-\Delta i_{\hat q}/\lVert\Delta\mathbf i\rVert$, zárt alak $\sin2\tilde\theta$ függéssel.
- (7.9) kis szöghibára: $\varepsilon_H\approx k_H\tilde\theta$, $k_H$ a szalienciától függő meredekség.
- Következmények (még korlátként nem értékelve): $\pi$-periodicitás, a meredekség előjelének függése az $L_d<L_q$ feltételtől.

#### 7.4.4. Kereszttelítés-korrekció induktivitás-táblából

- (7.10) a szimmetrikus mátrix főtengely-elfordulása: $\varphi_\Delta=\tfrac12\operatorname{atan2}\!\big(L_{dq},\,(L_{qq}-L_{dd})/2\big)$.
- (7.11) a kimeneti szög: $\hat\theta_{H,\mathrm{out}}=\hat\theta_H+\varphi_\Delta$.
- Levezetés: a teljes mátrixszal a hibajel zérushelye a legkisebb induktivitású főtengelyre esik, ezért a skaláris modell zérushelye $\varphi_\Delta$-val eltolódik.
- Megvalósítási tény: átlagos, szögfüggetlen tábla, $30\ \text{A}$-es rács, a szögfüggő tagok kikapcsolva, a korrekció nyílt hurkú.

#### 7.4.5. A HFI-PLL

- (7.12)–(7.14) Tustin-integrálós PI, sebességváltozás-korlát és szögintegrálás, $K_P=350$, $K_I=2\cdot10^5$.
- (7.15) linearizált sajátfrekvencia és csillapítás: $\omega_n=\sqrt{K_Ik_H}$, $\zeta=\tfrac{K_P}{2}\sqrt{k_H/K_I}$. Ez mutatja, hogy a dinamika a szalienciától függ.
- Megjegyzés: a hibajel négy ütemenként frissül, a PLL $10\ \text{kHz}$-en fut.

#### 7.4.6. Kezdeti polaritásteszt

- Fizikai alap: a $d$ tengely mentén pozitív és negatív irányú gerjesztés eltérő telítődése.
- (7.16) $\Delta i^{\pm}$ definíciója, (7.17) döntési szabály és megbízhatósági mérték $c=\dfrac{\big||\Delta i^+|-|\Delta i^-|\big|}{|\Delta i^+|+|\Delta i^-|}$, $c<0{,}05$ esetén ismétlés.
- Állapotok: stabilizálás ($20\ \text{ms}$), pozitív impulzus, várakozás, negatív impulzus, kiértékelés, erősítés-visszarámpázás.
- **7-4. ábra:** a polaritásteszt állapotgépe.
- A teszt csak induláskor és a HFI újraengedélyezésekor fut.

### 7.5. A nagy sebességű ág: Super-Twisting csúszómódú megfigyelő

#### 7.5.1. Megfigyelőmodell

- (7.18) áramfigyelő az (5.53) alak alapján: $L_d\dot{\hat{\mathbf i}}=\mathbf u^*-R_s\hat{\mathbf i}+\hat\omega_e(L_d-L_q)\mathbf J\hat{\mathbf i}-\hat{\mathbf e}$.
- Bemenetek: parancsolt feszültség az SVM előtt, mért áram.
- Paraméterforrás: $L_d$, $L_q$ munkapontfüggő táblából ($L_{dd}$, $L_{qq}$), $L_{dq}$ nélkül, állandó $R_s$.
- (7.19) csúszófelület: $\mathbf s=\hat{\mathbf i}-\mathbf i$.

#### 7.5.2. Super-Twisting korrekció és adaptív erősítés

- (7.20) $\hat{\mathbf e}_{raw}=K_1\sqrt{|\mathbf s|}\,\phi(\mathbf s)+\mathbf z$, $\dot{\mathbf z}=K_2\phi(\mathbf s)$, komponensenként.
- (7.21) szigmoid kapcsolófüggvény: $\phi(x)=kx/(1+|kx|)$.
- (7.22) fordulatszámfüggő $K_2(n)$ lineáris ütemezés $400$ és $4000\ \text{min}^{-1}$ között.
- (7.23) az $\hat{\mathbf e}$ elsőrendű szűrése a megfigyelő hurkán belül.
- Levezetés: kis $k|s|$ mellett a szigmoid lineáris, ekkor a korrekció határréteg-viselkedésű. Ez a 7.7.3 pont alapja.
- Források: Levant, Moreno–Osorio, Utkin.

#### 7.5.3. 2θ-PLL

- (7.24) normált indukált feszültségből képzett hibajel: $\varepsilon_S=\tfrac12\sin2(\theta-\hat\theta)$, levezetéssel.
- (7.25) PI-PLL és szögintegrálás.
- Következmény: az indukált feszültség előjele elvész, a polaritást az átváltáskori állapotátadás hordozza.

#### 7.5.4. Fluxusszög-kompenzáció

- (7.26) $\delta=\operatorname{atan2}(\lambda_q-L_q^c i_q,\ \lambda_d-L_q^c i_d)$, az (5.55) aktív fluxus $dq$ rendszerbeli szöge, állandó $L_q^c$-vel és szögfüggetlen fluxustáblával.
- (7.27) $\hat\theta_S=\hat\theta_{PLL}-\delta_f$, $\delta_f$ aluláteresztő szűrt érték.

**7-2. táblázat:** A régi becslő fő paraméterei. Sorok: injektálási amplitúdó és frekvencia, feszültségtartalék, HFI-PLL erősítések és korlátok, polaritásteszt időzítései és küszöbe, STO-erősítések, szigmoid meredekség, szűrők, SMO-PLL erősítések, átváltási küszöbök és áttűnési idő.

### 7.6. A régi átváltási logika

- Állapotok: aktív HFI és aktív SMO.
- Indítás: HFI → SMO, ha $|n_H|>450\ \text{min}^{-1}$, SMO → HFI, ha $|n_S|<350\ \text{min}^{-1}$. A két küszöb eltérő megfigyelő sebességbecslésére vonatkozik.
- (7.28) időalapú súly az $N_w=50$ ütemes ($5\ \text{ms}$) áttűnés alatt.
- (7.29) szögkeverés a tekert különbséggel: $\hat\theta_M=\operatorname{wrap}\!\big(\hat\theta_S+w[\hat\theta_H-\hat\theta_S]_{\pm\pi}\big)$.
- (7.30) sebességkeverés és (7.31) injektálási amplitúdó: $V_{inj}=wV_{inj}^*$.
- (7.32)–(7.34) állapotátadás mindkét irányban: szög, sebesség, integrátorállapot, indukált feszültség és becsült áram.
- Követő mód: az inaktív becslő szögének lassú közelítése az eredő szöghöz.
- **7-1. ábra:** a régi becslő teljes blokkvázlata a gyorsciklus végrehajtási sorrendjével.
- **7-5. ábra:** az átváltási logika, a két küszöb, valamint a súly és az injektálási amplitúdó időbeli lefutása.

### 7.7. A régi eljárás korlátai

#### 7.7.1. A modellfeltevések sérülése az azonosított motoron

- **7-6. ábra** (számított, nem mérési eredmény): a 6. fejezet II. sorozat ötödik bejárásának szögátlagolt differenciális mátrixából, a négy elem közös $196$ pontos tartományán.
  - (a) relatív anizotrópia: $(L_{\max}-L_{\min})/(L_{\max}+L_{\min})$,
  - (b) a legkisebb induktivitású főtengely elfordulása a $d$ tengelyhez képest,
  - (c) $i_d=0$ metszet: $L_{dd}$, $L_{qq}$ és a szimmetrizált kereszttag $i_q$ függvényében.
- Előzetes eredmények a tervhez:
  - a skaláris meredekség $1-L_{dd}/L_{qq}$ a $196$ pontból $70$-ben negatív, vagyis a skaláris modell szerinti egyensúlyi pont $90^\circ$-kal eltolódik,
  - $136$ pontban a főtengely-elfordulás $20^\circ$-nál nagyobb,
  - $i_d=0$, $i_q=140\ \text{A}$ mellett $L_{dd}\approx L_{qq}\approx50\ \mu\text{H}$, a skaláris szaliencia eltűnik, a teljes mátrix anizotrópiája viszont kb. $0{,}37$, és a főtengely kb. $45^\circ$-kal elfordul.
- Korlátozó megjegyzés: a mátrix kvázistatikus, szögátlagolt fluxusfelület deriváltja, nem közvetlen HF-mérés. A tényleges HF-válasz az 5. fejezet érvényességi feltételei szerint eltérhet tőle.

#### 7.7.2. A HFI-ág korlátai

1. A skaláris modell mellett a PLL meredeksége munkapontfüggő, előjelet válthat, és ilyenkor a stabil egyensúly $90^\circ$-kal eltolódik.
2. A kereszttelítés-korrekció nyílt hurkú, átlagos és durva rácsú, a szögfüggő tagok nélkül. A tábla és a valós motor eltérése közvetlenül szöghibát okoz.
3. Nincs érzékenységi vagy megbízhatósági kapuzás. A táblából számított erősítés-normalizáló és megbízhatósági jel nincs felhasználva.
4. A polaritás csak induláskor dől el, futás közben nincs ellenőrzése. A $\pi$-periodikus PLL a polaritáshibát nem érzékeli.
5. Az injektálás feszültségtartalékot köt le, és egyetlen tonális hordozót használ. Az akusztikai zaj csak belső dokumentált megfigyelésként szerepel, mérés nélkül.
6. A demoduláció a négy ütem alatti lineáris alapharmonikus áramot és ismert késleltetést feltételez.
7. A PLL kis csillapítású, sávszélessége a szalienciától függ.

#### 7.7.3. Az SMO-ág korlátai

1. A megfigyelhetőség a fordulatszámmal arányos (7.1 számpéldái), az átváltási sávban az indukált feszültség néhány volt.
2. A parancsolt feszültség az inverter holtidő-hibáját is tartalmazza (5. fejezet), ennek relatív súlya kis sebességen nagy.
3. Állandó $R_s$, miközben a 6. fejezet szerint az ellenállás a hőmérséklet-tartományban jelentősen változik.
4. Inkonzisztens induktivitás-értelmezés: differenciális induktivitások egy látszólagos induktivitásra épülő modellben, $L_{dq}$ és a szögfüggő tagok nélkül.
5. A szigmoid kis meredeksége miatt a korrekció a határrétegben lineáris, így a Super-Twisting algoritmus véges idejű konvergenciája nem érvényesül. A hurkon belüli szűrő további fáziskésést okoz.
6. A 2θ-PLL polaritásvak, a helyes polaritás a HFI-ből átadott állapottól függ.

#### 7.7.4. Az átváltás korlátai

1. A váltás csak sebességküszöbön alapul, két különböző megfigyelő sebességbecslését hasonlítja össze.
2. Az áttűnés időalapú, nem a becslések egyezésétől vagy megbízhatóságától függ, és nem szakítható meg.
3. HFI → SMO irányban az injektálás csökken, miközben a HFI-becslés még súlyt kap.
4. Nincs plauzibilitás-ellenőrzés, hibadetektálás és tartalékmód.

#### 7.7.5. Megvalósítási tanulságok (egy bekezdés)

- A két motorpéldány közös becslőállapota és a példányonként hívott megfigyelő miatti léptékezési kompenzáció, kiszámított, de fel nem használt megbízhatósági jelek, el nem érhető kódágak és modulok közötti eltérő állandók.
- Számértékek és ellenőrizetlen hatásbecslések nélkül, csak mint a 8. fejezet egyértelmű végrehajtási sorrendjének indoka.

### 7.8. Követelmények az új architektúrával szemben

**7-3. táblázat:** Korlát → ok → követelmény → 8. fejezeti megoldás.

| Korlát | Ok | Követelmény | 8. fejezeti megoldás (egyeztetendő) |
|:---|:---|:---|:---|
| Munkapontfüggő vagy előjelet váltó HFI-meredekség | Skaláris szaliencia-modell | A HF-válasz előrejelzése a teljes mátrixszal | Irány-normalizált, mátrixalapú jelölt-összehasonlítás |
| Hibás zárás gyenge anizotrópiánál | Nincs megfigyelhetőségi mérték | Érzékenységi kapuzás | $S_H$ érzékenységi kapu |
| Polaritáshiba futás közben | Csak induláskori teszt, $\pi$-periodikus PLL | Folyamatos polaritásellenőrzés | Polaritáskövetés $D_P$ kapuval |
| Maradó szöghiba terhelés alatt | Nyílt hurkú, átlagos korrekció | Szögfüggő fluxusmodell a predikcióban | Harmonikus fluxus-LUT |
| SMO modellhiba | Állandó vagy inkonzisztens induktivitás, $L_{dq}$ nélkül | Teljes sebességfeszültség-modell | $\mathbf b_{dq}$ a Full Flux-LUT-ból |
| Határréteg és fáziskésés | Szigmoid és hurkon belüli szűrő | Szűrő nélküli Super-Twisting korrekció | STO-SMO, $\mathbf e_{eq}$ illesztése |
| Ugrás vagy hibás átadás | Csak sebességküszöb, időalapú áttűnés | Megbízhatóság- és állapotalapú átváltás | Állapot-előkészítés és hiszterézises keverés |
| Feszültséghiba kis sebességen | Parancsolt feszültség | Alkalmazott feszültség modellje | Holtidő-kompenzált feszültség |
| Időzítési kétértelműség | Közös állapot, példányonkénti hívás | Egyértelmű végrehajtási sorrend | GetData → FOC → Inject → Calculate |

## 3. Ábraterv

| Ábra | Tartalom | Típus és forrás | Generátor |
|:---|:---|:---|:---|
| 7-1 | A régi becslő blokkvázlata végrehajtási sorrenddel | Elvi, a `7805103f` kódjából | `tools/generate_chapter_7_diagrams.py` |
| 7-2 | Négyszöghullámú injektálás és áramminták | Elvi, kódbeli időzítés | ugyanaz |
| 7-3 | A skaláris HFI-hibajel a szöghiba függvényében három szaliencia-esetre | Analitikus, a 7.4.3 képleteiből, a 6. fejezet három munkapontjának $L_{dd}$, $L_{qq}$ értékével | `tools/generate_chapter_7_figures.py` |
| 7-4 | A polaritásteszt állapotgépe | Elvi, kódbeli állapotok és időzítések | `generate_chapter_7_diagrams.py` |
| 7-5 | Átváltási logika és áttűnési lefutás | Elvi, kódbeli küszöbök és súly | ugyanaz |
| 7-6 | Modellfeltétel-sérülés az áramsíkon | Számított, a 6. fejezet mátrixadataiból | `generate_chapter_7_figures.py` |

Formai követelmények a korábbi fejezetekkel azonosan: 14 cm szélesség, 400 dpi PNG, vektoros SVG és PDF, legalább 9 pt betű, magyar tizedesvessző, a feliratok és nyilak vizuális ellenőrzése.

## 4. Képletterv összesítve

| Tartomány | Tartalom |
|:---|:---|
| (7.1) | Indukált feszültség amplitúdója |
| (7.2)–(7.4) | Injektálás, háromminta-demoduláció, becsült rendszer |
| (7.5)–(7.9) | Skaláris szaliencia-modell, hibajel, kis szöghibás meredekség |
| (7.10)–(7.11) | Főtengely-elfordulás és korrekció |
| (7.12)–(7.15) | HFI-PLL és linearizált dinamika |
| (7.16)–(7.17) | Polaritásteszt |
| (7.18)–(7.23) | Megfigyelő, csúszófelület, Super-Twisting, szigmoid, adaptív erősítés, szűrés |
| (7.24)–(7.27) | 2θ-PLL és fluxusszög-kompenzáció |
| (7.28)–(7.34) | Átváltási súly, keverés, állapotátadás |
| (7.35)–(7.38) | A korlátok levezetéséhez szükséges kiegészítő képletek (meredekség-előjelváltás, határréteg-linearizálás, megfigyelhetőségi feszültség) |

## 5. Irodalomterv

**Már ellenőrzött, a dolgozatban hivatkozott források (újrahasználat):**

- Corley–Lorenz 1998, forgó injektálás [20]
- Boldea és mtsai 2008, aktív fluxus [21]
- Chen és mtsai 2003, kiterjesztett indukált feszültség [22]
- Bianchi–Bolognani, kereszttelítés és szenzor nélküli szabályozás [23]
- Štumberger és mtsai 2003, telítődés és kereszttelítődés [39]
- Guerrero és mtsai 2005, inverter-nemlinearitás HF-injektálásnál [33]
- Pszeudovéletlen HF-injektálás összehasonlítása (TPEL 2016)
- Adaptív másodrendű csúszómódú megfigyelő (TPEL 2017) [13], késleltetés-elnyomott SMO (TIE 2019) [14]

**Új jelöltek, DOI-ellenőrzés a kidolgozás elején:**

- Acarnley–Watson 2006 és Holtz 2006 áttekintések
- Jang és mtsai, pulzáló injektálás IPMSM-hez
- Yoon és mtsai 2011, négyszöghullámú injektálás
- Schrödl 1996, INFORM
- Jeong és mtsai 2005, kezdeti pozíció és polaritás
- Bolognani és mtsai 1999, EKF
- Utkin, Levant 1993, Moreno–Osorio 2012, csúszómód és Super-Twisting
- Kim és mtsai, Qiao és mtsai 2013, SMO IPMSM-hez
- Harnefors–Nee 2000, PLL-alapú szög- és sebességbecslés
- Silva–Asher–Sumner 2006, hibrid megfigyelő

Minden új forrás Zotero-tételként, a dolgozat folytatólagos számozásával, a korábbi fejezetekkel azonos módon kerül be.

## 6. Bizonyíték-térkép

| Állítás | Forrás |
|:---|:---|
| Injektálási sorozat, demoduláció, hibajel, PLL | `EPS_CurrentRefGen` @ `7805103f`: `2_components/fsw_c_code/emotor_hfi.c` |
| Kereszttelítés-korrekció és nem használt megbízhatósági jelek | ugyanott, `emotor_lut_func.c` és `emotor_hfi.c` |
| Polaritásteszt | `emotor_hfi.c` NS-állapotgép |
| STO-SMO, adaptív $K_2$, 2θ-PLL, fluxusszög-kompenzáció | `emotor_smo.c` |
| Átváltás, áttűnés, állapotátadás | `emotor_merge.c` |
| Végrehajtási sorrend és feszültségtartalék | `emotor_control.c` |
| Fejlődési lépések | commit-történet, valamint a 2025. 10. 14-i és 2026. 01. 28-i belső prezentáció |
| Modellfeltétel-sérülés | 6. fejezet mérési összefoglalója, II. sorozat, 5. bejárás |
| $\Psi_{PM}$, $R_\Sigma(T)$ | 6. fejezet |

## 7. Nem használható állítások a korábbi vázlatokból

- „25–35°, illetve 28° villamos szöghiba nagy nyomatékon”: nincs forrás.
- „Merev, 300 rpm-es bináris küszöbváltás és nyomatéktüske”: a `7805103f` hiszterézises, súlyozott áttűnést használ.
- „Elsőrendű, előjelfüggvényes SMO aluláteresztő szűrővel és arkusztangenssel”: a régi aktív ág STO-SMO 2θ-PLL-lel.
- „Szinuszos $d$ tengelyű injektálás kvadratúra-demodulációval” a `7805103f` állapotra: a szinuszos változat csak az előzmény.
- Mikrokontroller-típus, futásidő- és ASIL-állítások forrás nélkül.
- A „próbapadi mérések alapján” típusú megfogalmazások, mivel a fejezetben nincs mérési eredmény.

## 8. Kidolgozás előtti nyitott ellenőrzési pontok

1. A háromminta-demoduláció pontos időzítése: az áramminták és a PWM-frissítés közötti késleltetés a MIL-modellben. Ez határozza meg a 7.4.2 levezetés mintavételi feltevését és a hibajel előjelét.
2. A kereszttelítés-korrekcióhoz használt régi induktivitás-tábla eredete, vagyis melyik mérésből vagy modellből készült.
3. Az EPS tápfeszültség-tartománya a feszültségtartalék-állítás számszerűsítéséhez.
4. A 7-3. táblázat jobb oszlopának egyeztetése a 8. fejezet tervével.
5. Annak eldöntése, hogy a `7805103f` algoritmus próbapadon is futott-e, mert ez a „megvalósítás” szó pontos értelmét és a 10. fejezet régi–új összevetését is meghatározza.

## 9. Munkafolyamat a jóváhagyás után

1. Irodalom DOI-ellenőrzése és BibTeX-készítés.
2. A nyitott ellenőrzési pontok lezárása a kódból és a MIL-modellből.
3. Ábragenerátorok és ábrák elkészítése és ellenőrzése.
4. A Markdown-fejezet megírása a fenti szerkezetben.
5. Fejezetvalidátor: képletszámozás, hivatkozások, KaTeX és natív előnézet, stílus, pontosvesszőmentesség.
6. Word-beillesztés csak külön jóváhagyás után.
