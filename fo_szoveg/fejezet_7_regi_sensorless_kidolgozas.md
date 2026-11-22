# 7. A kiinduló szenzor nélküli helyzetbecslő és korlátai

Az 5. fejezet a kéttekercselésű belső állandómágneses szinkronmotor (IPMSM) nemlineáris feszültség- és kisjelű modelljét, a 6. fejezet pedig az eredő ellenállás, a fluxustérkép és a differenciális induktivitásmátrix ($\mathbf L_{dq}$) mérési azonosítását vezette le. Ezekre építve a fejezet a feladatkiírás 2. és 3. pontjának megfelelően áttekinti a szenzor nélküli helyzetbecslési stratégiákat (7.1. alfejezet), majd a villamos szervokormány (EPS) követelményei és az előzetes összehasonlító vizsgálatok alapján megindokolja a hibrid alaparchitektúra és az egyes részmegoldások kiválasztását (7.2. alfejezet). Ezt követően levezeti a szerző első megvalósításaként kialakított kiinduló hibrid becslő kis sebességű nagyfrekvenciás feszültséginjektálásos (HFI) ágát, nagyobb sebességű csúszómód-megfigyelőjét (SMO) és hiszterézises átváltását (7.3–7.6. alfejezet). E kezdeti változatok teremtették meg a 8. fejezethez szükséges elméleti és gyakorlati alapot: a 6. fejezetben azonosított motoradatokon kimutatott modellkorlátok (7.7. alfejezet) kijelölik a továbbfejlesztés követelményeit (7.8. alfejezet).

## 7.1. Szenzor nélküli helyzetbecslési stratégiák szakirodalmi áttekintése

A szenzor nélküli helyzetbecslés két, egymást kiegészítő fizikai jelenségre támaszkodik: a forgórész mozgásával arányos indukált feszültségre és a mágneses kör irányfüggő vezetőképességére (anizotrópiájára) [[70]](https://doi.org/10.1109/TIE.2006.870868), [[90]](https://doi.org/10.1109/TPEL.2020.3048922). Az (5.40) lineáris határesetben a forgó $q$ tengelyen megjelenő üresjárási mozgási feszültség csúcsértéke:

$$
E_{\mathrm{PM}}=|\omega_e|\Psi_{\mathrm{PM}}
=p\,\frac{2\pi|n|}{60}\Psi_{\mathrm{PM}}.
\tag{7.1}
$$

Az 5-1. táblázatban és a 6.2. alfejezetben azonosított $\Psi_{\mathrm{PM}}\approx 12{,}5\ \text{mWb}$ alapfluxussal és $p=4$ póluspárszámmal a (7.1) szerinti amplitúdó $100\ \text{min}^{-1}$ fordulatszámon mindössze $0{,}52\ \text{V}$. Ez az érték összemérhető a terhelés alatti $R_\Sigma\mathbf i_{\alpha\beta}$ ohmos feszültségesés hőmérsékleti bizonytalanságával és az (5.76) szerinti inverteres holtidő-feszültséghibával, álló helyzetben ($n=0$) pedig zérus. A kiinduló hibrid becslő $350\ldots450\ \text{min}^{-1}$-es átváltási sávjában (7.3. alfejezet) a számított üresjárási indukált feszültség $1{,}83\ldots2{,}36\ \text{V}$. A hibrid eljárások az átváltási tartományban hangolják össze az anizotrópiára és az indukált feszültségre épülő becslést [[79]](https://doi.org/10.1109/TIE.2006.870867), [[91]](https://doi.org/10.3390/en16031326).

Álló helyzetben és kis fordulatszámon a HFI ismert nagyfrekvenciás feszültséget szuperponál az alapharmonikus parancsra, és az (5.80)–(5.84) szerinti, irányfüggő kisjelű áramválaszból határozza meg a mágneses tengely helyzetét [[20]](https://doi.org/10.1109/28.703973), [[81]](https://doi.org/10.1109/TIA.2003.813734). A gerjesztés lehet az állórészi rendszerben forgó feszültségvektoros [[20]](https://doi.org/10.1109/28.703973), kijelölt tengely mentén pulzáló szinuszos [[73]](https://doi.org/10.1109/TIA.2004.840978), [[115]](https://doi.org/10.1109/TIA.2013.2293000), szabályozási ciklushoz kötött négyszöghullámú [[71]](https://doi.org/10.1109/TIA.2011.2126552) vagy külön mérési kapcsolási állapotokat alkalmazó indirekt fluxusdetektálásos (Indirect Flux Detection by On-line Reactance Measurement, INFORM) [[72]](https://doi.org/10.1109/IAS.1996.557028). Mivel az (5.80) differenciális induktivitásmátrix $2\theta_e$ szerint periodikus, a mágneses polaritás ($0^\circ$ vagy $180^\circ$) feloldásához a vasmag telítődési aszimmetriáját kihasználó külön pólusazonosítás szükséges [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917). Nagy nyomatékon a kereszttelítődés ($L_{dq}\ne 0$) elforgathatja a differenciális induktivitásmátrix mágneses főtengelyét [[23]](https://doi.org/10.1109/TIA.2006.882646), [[39]](https://doi.org/10.1109/TIA.2003.816538). Az inverter nemlinearitása a gerjesztőfeszültséget, ezen keresztül pedig a mért áramválaszt torzíthatja [[33]](https://doi.org/10.1109/TIA.2005.844411). A terhelésfüggő szöghiba korrekciójához a keresztcsatolás mért hatása [[92]](https://doi.org/10.1109/TEC.2021.3093361) vagy az áramhullámosság [[93]](https://doi.org/10.1109/TPEL.2024.3380261) használható fel.

Közepes és nagy fordulatszámon az (5.48) állórészi feszültségegyenlet sebességfüggő tagja külön gerjesztés nélkül is megfigyelhető. Szaliens IPMSM-ben a kiterjesztett indukált feszültségmodell (EEMF) [[22]](https://doi.org/10.1109/TIE.2003.809391) vagy az aktívfluxus-modell [[21]](https://doi.org/10.1109/TPEL.2008.2002394) a reluktanciatagot is a helyzetinformációt hordozó vektorba vonja össze. A becsült és a mért áram eltéréséből a visszacsatolás lineáris Luenberger-megfigyelővel [[82]](https://doi.org/10.1109/TME.1964.4323124), modellreferenciás adaptív rendszerrel (MRAS) [[114]](https://doi.org/10.1109/TIE.2007.895136), [[83]](https://doi.org/10.1109/ISCID.2017.17), kiterjesztett Kálmán-szűrővel (EKF) [[74]](https://doi.org/10.1109/41.744410) vagy csúszómód-megfigyelővel (SMO) [[75]](https://doi.org/10.1109/41.184818) képezhető. A másodrendű Super-Twisting algoritmus belső integrátorával mérsékli az előjelkapcsolás rezgését (chattering) [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179), miközben a pontosságot a késleltetés és az inverterhiba kompenzálása [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[14]](https://doi.org/10.1109/TIE.2019.2952824) vagy komplex vektoros általánosított integrátor [[95]](https://doi.org/10.1109/TTE.2021.3131860) javíthatja. A feszültségvektor irányából a szöget és a sebességet rendszerint fáziszárt hurok (PLL) nyeri ki [[78]](https://doi.org/10.1109/41.824128). A fő módszercsaládokat a 7-1. táblázat veti össze.

**7-1. táblázat: A szenzor nélküli helyzetbecslési módszerek összevetése.**

| Módszer | Becslési elv | Tipikus alkalmazási tartomány | Fő korlát | Hivatkozások |
|:---|:---|:---|:---|:---|
| HFI | A mágneses anizotrópia meghatározása az injektált jel áramválaszából | Álló helyzet, kis fordulatszám | Polaritás-kétértelműség, telítődésből eredő szöghiba és áramhullámosság | [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[72]](https://doi.org/10.1109/IAS.1996.557028), [[80]](https://doi.org/10.1109/TPEL.2016.2569418) |
| Luenberger-megfigyelő | A modellállapotok korrekciója a mért és becsült áram eltéréséből | Közepes és nagy fordulatszám | A modellpontosság és a mérési zaj korlátozza a becslést | [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) |
| MRAS | A sebességbecslés adaptálása a referencia- és az állítható modell eltérése alapján | Közepes és nagy fordulatszám | Érzékeny a motorparaméterek eltérésére | [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136) |
| EKF | A becsült állapot és a kovariancia frissítése a mért áram alapján | Közepes és nagy fordulatszám | A kovarianciafrissítés számítási igénye és a zajmodell hangolása | [[74]](https://doi.org/10.1109/41.744410) |
| SMO | Csúszómódú áramkorrekció és szögbecslés az indukált feszültségből | Közepes és nagy fordulatszám | Kis fordulatszámon gyenge feszültségjel, kapcsoló jellegű korrekciónál rezgés | [[22]](https://doi.org/10.1109/TIE.2003.809391), [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053), [[13]](https://doi.org/10.1109/TPEL.2017.2783920) |
| Hibrid becslés | HFI és indukált feszültségre épülő becslés összehangolása | Álló helyzettől nagy fordulatszámig | Állapotátadás és a becsült szögek összehangolása átváltáskor | [[79]](https://doi.org/10.1109/TIE.2006.870867), [[86]](https://doi.org/10.3390/electronics11223747), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769) |

A terhelésfüggő áramválasz leírását pontosítja a fluxustérkép, amelynek azonosítását a 6. fejezet tárgyalja [[39]](https://doi.org/10.1109/TIA.2003.816538), [[63]](https://doi.org/10.1109/TIA.2013.2258876), [[98]](https://doi.org/10.1109/TPEL.2021.3084558). Az inverter holtidejének és a kapcsolóeszközök feszültségesésének kompenzálása az alkalmazott feszültség becslését javítja [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469), [[100]](https://doi.org/10.1109/TIE.2019.2921289). A 8. fejezet a mért fluxustérképre építve tárgyalja a HFI terhelésfüggő szöghibájának mérséklését.

## 7.2. Módszerválasztás és fejlesztési döntések

Az EPS-hajtásban a helyzetbecslőnek öt gyakorlati feltételt kell egyszerre teljesítenie. Álló helyzetben és kis fordulatszámon is ki kell tudnia szolgálni a teljes nyomatékigényt, nagyobb fordulatszámon viszont külön gerjesztés nélkül kell működnie, hogy ne csökkentse a feszültségtartalékot és ne keltsen hallható zajt. Induláskor egyértelműen meg kell határoznia a mágneses polaritást a helyes nyomatékirányhoz [[73]](https://doi.org/10.1109/TIA.2004.840978), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917). A teljes algoritmusnak le kell futnia a $T_s=100\ \mu\text{s}$-os ($10\ \text{kHz}$-es) szabályozási ciklusban külön fázisfeszültség-mérés nélkül, pusztán a mért fázisáramokból, a közbenső köri feszültségből és a feszültségparancsból, végül pedig közös rotorhelyzetet kell adnia a két háromfázisú tekercsrendszer számára [[91]](https://doi.org/10.3390/en16031326), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). A 7-2. táblázat a vizsgált eljárásokat, a szerző kiinduló megvalósítását és a 8. fejezetben bemutatott továbbfejlesztést foglalja össze.

**7-2. táblázat: A vizsgált megoldások és a szerző fejlesztései az EPS-hajtásban.**

| Megoldás | Szerep a fejlesztésben | Választási szempont vagy megvalósítás | Kapcsolódó szakirodalom |
|:---|:---|:---|:---|
| Pulzáló szinuszos HFI ($\alpha$-tengely, $800\ \text{Hz}$) | A szerző első kis sebességű próbálkozása | A demodulációs és egyenösszetevő-szűrők lassították a követést, és $\approx 100\ \text{min}^{-1}$ felett romlott a frekvenciaszétválasztás. | [[115]](https://doi.org/10.1109/TIA.2013.2293000), [[81]](https://doi.org/10.1109/TIA.2003.813734) |
| Luenberger-megfigyelő | Vizsgált nagy sebességű változat | Az állandó $K$ erősítés a zajérzékenységet és a követési sávszélességet ellentétesen befolyásolta. | [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) |
| MRAS | Vizsgált nagy sebességű változat | A rögzített referenciamodell motorparaméter-eltérésekre való érzékenysége korlátozta az alkalmazhatóságot. | [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136), [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590) |
| EKF | Vizsgált nagy sebességű változat | A négyállapotú változatban a kovarianciamátrix és a Kálmán-erősítés ciklusonkénti frissítése többletszámítást igényel. | [[74]](https://doi.org/10.1109/41.744410), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927) |
| Hagyományos és teljesrendű SMO | Vizsgált SMO-változatok | A hagyományos változatnál kapcsolási rezgés és szűrési késés, a teljesrendűnél nagyobb számítási igény és szöghiba jelentkezett. | [[75]](https://doi.org/10.1109/41.184818), [[119]](https://doi.org/10.3390/en13246511), [[14]](https://doi.org/10.1109/TIE.2019.2952824) |
| Super-Twisting SMO és $2\theta$-PLL | A szerző kiinduló SMO-ága | A simított másodrendű korrekció mérsékelte a rezgést, a kétszeres szögű detektor pedig irányváltáskor is stabil maradt. | [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), [[78]](https://doi.org/10.1109/41.824128) |
| Négyszöghullámú HFI ($\hat d$-tengely, $2{,}5\ \text{kHz}$) | A szerző kiinduló HFI-ága | A négy-/hatütemes vivő és a hárommintás demoduláció külön aluláteresztő szűrő nélkül adta a hibajelet. | [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[80]](https://doi.org/10.1109/TPEL.2016.2569418), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) |
| Fluxustáblás HFI | A dolgozat saját HFI-ága | Utólagos szögtábla helyett közvetlen áramválasz-előrejelzés a teljes $\mathbf L_{dq}$ mátrixból és a 6. felharmonikusból (8.3. alfejezet). | [[92]](https://doi.org/10.1109/TEC.2021.3093361), [[98]](https://doi.org/10.1109/TPEL.2021.3084558) |
| Fluxustáblás SMO | A dolgozat saját SMO-ága | Redukált EEMF-modell helyett teljes fluxustérképes, holtidő- és $R_\Sigma(T)$-kompenzált megfigyelő (8.4. alfejezet). | [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[103]](https://doi.org/10.1109/VSS.2018.8460395) |
| Hibrid koordinátor | A dolgozat saját állapotgépe | Időalapú áttűnés helyett minőségkapuzott állapotátadás és előtöltés (8.5. alfejezet). | [[86]](https://doi.org/10.3390/electronics11223747), [[96]](https://doi.org/10.1109/TPEL.2022.3151769) |

A kiinduló hibrid architektúra az ugyanazon a kísérleti EPS-hajtáson végzett előzetes szimulációs és próbapadi vizsgálatok során öt, időrendben egymásra épülő lépésben alakult ki:

1. **Első kis sebességű próbálkozás (állórészi $\alpha$ tengelyen pulzáló szinuszos HFI):** A fejlesztés első lépéseként az állórészi $\alpha$ tengely mentén injektált, $800\ \text{Hz}$-es szinuszos feszültség ($v_{\alpha h}=U_h\cos\omega_h t$, $v_{\beta h}=0$) vizsgálatára került sor [[115]](https://doi.org/10.1109/TIA.2013.2293000). A nagyfrekvenciás áramválasz amplitúdója a rotorhelyzet kétszeresével ($2\theta_e$) változott, az $\alpha$-komponensben azonban a hasznos szalienciajelre egy nagy, pozíciótól független átlagos összetevő is rárakódott. A $2\cos\omega_h t$ vivővel végzett szinkron demoduláció után ezt az eltolást külön, nagy időállandójú aluláteresztő szűrővel (LPF) kellett leválasztani a PLL előtt, a mágneses polaritást pedig kis $\hat d$-irányú egyenáram-impulzus hatására fellépő amplitúdóváltozás jelölte ki [[115]](https://doi.org/10.1109/TIA.2013.2293000). A két egymás utáni szűrés $\approx 57\ \text{Hz}$-re szűkítette a PLL sávszélességét, a $800\ \text{Hz}$-es vivő pedig csak $\approx 100\ \text{min}^{-1}$-ig (a $2040\ \text{min}^{-1}$-es csúcsteljesítmény-fordulatszám $\approx 5\%$-áig, illetve a $1245\ \text{min}^{-1}$-es névleges fordulatszám $\approx 8\%$-áig) biztosított tiszta frekvenciaszétválasztást. Próbapadon ($0\ \text{N}\,\text{m}$ és $\pm 6\ \text{N}\,\text{m}$, $\pm 100\ \text{min}^{-1}$) a becslés $\pm 0{,}5\ \text{rad}$ ($\approx\pm 28{,}6^\circ$) szöghibát és terhelésfüggő eltolódást, $1\ \text{N}\,\text{m}$-es és $3\ \text{N}\,\text{m}$-es nyomatéklépcsőknél pedig $-0{,}4\ldots+0{,}2\ \text{rad}$, illetve $-0{,}5\ldots+0{,}25\ \text{rad}$ tranziens kilengést mutatott, így a módszer dinamikája nem bizonyult elegendőnek.
2. **A nagy sebességű megfigyelőcsalád kiválasztása:** A közepes és nagy fordulatszámú tartományhoz a négy fő állapotmegfigyelő (MRAS, Luenberger-megfigyelő, EKF és SMO) felépítését és szakirodalmi összehasonlító eredményeit kellett mérlegelni [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927) (7-2. táblázat). Az MRAS két párhuzamos modellje és PI-adaptációja kevés számítást igényel, de a rögzített referenciamodell miatt érzékeny a motorparaméterek változására [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136). A Luenberger-megfigyelő állandó $K$ erősítésénél a gyors követéshez szükséges nagy erősítés a mérési zajt is felerősíti [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441). Az EKF a folyamat- és a mérési zaj kovarianciáját is figyelembe veszi [[116]](https://doi.org/10.1109/ICECET58911.2023.10389590), [[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927), ám a vizsgált négyállapotú felépítésben minden ciklusban frissíteni kell a kovarianciamátrixot és a Kálmán-erősítést [[74]](https://doi.org/10.1109/41.744410). A $100\ \mu\text{s}$-os ciklusidő mellett ezért az egyszerűbb felépítésű SMO-ra esett a választás, amely a becsült és a mért áram eltéréséből állítja elő az indukált feszültség becslését [[75]](https://doi.org/10.1109/41.184818).
3. **Az SMO-topológia és az irányváltás-tűrő PLL kiválasztása:** A következő lépésben három SMO-változat, vagyis a hagyományos (CSMO) [[75]](https://doi.org/10.1109/41.184818), a teljesrendű (FOSMO) [[119]](https://doi.org/10.3390/en13246511) és a másodrendű Super-Twisting (STA-SMO) [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), továbbá két kapcsolófüggvény ($\operatorname{sgn}$ és szigmoid) és három PLL (normálatlan alap PLL, $\mathbf e/\|\mathbf e\|$ normált PLL és kétszeres szögű $2\theta$-PLL [[118]](https://doi.org/10.3390/en12071225)) zárt hurkú összevetése következett $200\ldots 2000\ \text{min}^{-1}$ között, szimulációban és próbapadon. Üresjáratban ($0\ \text{N}\,\text{m}$) a CSMO normálatlan PLL-lel mindkét környezetben $\pm 0{,}5\ \text{rad}$ hibát adott, mert a hurokerősítés a fordulatszámmal arányos indukált feszültséggel változott. Normált PLL-lel a CSMO hibája szimulációban $\pm 0{,}05\ \text{rad}$-ra, próbapadon $+0{,}25\ \text{rad}$-ra csökkent, forgásirány-váltáskor azonban az indukált feszültség előjelváltása $180^\circ$-os fázisugrást okozott [[118]](https://doi.org/10.3390/en12071225). A FOSMO nagyobb számítási igény mellett is $+0{,}07\ \text{rad}$ (szimuláció), illetve $+0{,}27\ \text{rad}$ (próbapad) hibát mutatott. A legjobb eredményt a szigmoiddal simított STA-SMO és a kétszeres szögű ($2\theta$) PLL párosítása [[118]](https://doi.org/10.3390/en12071225) adta: szimulációban $+0{,}03\ \text{rad}$, próbapadon $+0{,}09\ \text{rad}$ állandósult hibával, kapcsolási rezgés nélkül és negatív fordulatszámon is stabil irányváltással működött. Amikor viszont $1000\ \text{min}^{-1}$-en, $0\to 20\ \text{N}\,\text{m}$ terhelésrámpát kapott a hajtás, állandó induktivitású szimulált motornál $+0{,}28\ \text{rad}$ ($\approx 16^\circ$), telítődő (keresőtáblás) motornál pedig szimulációban $+0{,}86\ldots+0{,}88\ \text{rad}$ ($\approx 50^\circ$), próbapadon $+0{,}80\ \text{rad}$ (CSMO-nál $+1{,}1\ \text{rad}$, FOSMO-nál $+0{,}83\ \text{rad}$) szöghiba jelent meg. Ez az átlagos eltolódás munkapontfüggő erősítésoptimalizálással sem tűnt el, és utólagos induktivitás-kompenzációval is $+0{,}60\ \text{rad}$ (szimuláció), illetve $+0{,}50\ \text{rad}$ (próbapad) maradt, ami már ekkor rávilágított a redukált EEMF-modell terhelés alatti korlátaira.
4. **Áttérés a $\hat d$-tengelyű négyszöghullámú HFI-re, PI-PLL sebességképzés és hibrid átváltás:** Az $\alpha$ tengelyű szinuszos HFI szűrőkésleltetésének és sebességkorlátjának feloldására a fejlesztés a $10\ \text{kHz}$-es szabályozási ciklussal szinkron, becsült $\hat d$-tengelyű négyszöghullámú injektálásra tért át, kezdetben kétütemes ($+U_{\mathrm{inj}}/-U_{\mathrm{inj}}$) impulzusokkal [[71]](https://doi.org/10.1109/TIA.2011.2126552). Ebben az elrendezésben a pozitív és negatív félperiódus áramkülönbsége LPF nélkül adja a $\sin(2\tilde\theta_H)$-val arányos hibajelet, az (5.66) szerint pedig a $\hat d$-irányú $\Delta i_d$ hullámosság pontos szögkövetésnél nem modulálja az elsődleges $\Psi_{\mathrm{PM}}i_q$ mágneses nyomatékot. A $180^\circ$-os polaritás-kétértelműséget a vasmag telítődési aszimmetriájára épülő $\pm U_d$ csúcsáram-összevetés oldotta fel [[73]](https://doi.org/10.1109/TIA.2004.840978). A sebességképzésben a becsült szög közvetlen differenciálása ($\Delta\theta/T_s$) a $10\ \text{kHz}$-es mintavételnél $10^4$-szeresére erősítette a szögzajt, a mozgóátlag-szűrő pedig fáziskésést okozott, ezért mindkét ágban zárt hurkú, Luenberger-jellegű PI-PLL sebességmegfigyelő valósult meg [[78]](https://doi.org/10.1109/41.824128). Ebben a lépésben készült el a két becslőág súlyozott, inaktív ágat folyamatosan előtöltő (*seeding*), sebességhiszterézises átváltása is [[86]](https://doi.org/10.3390/electronics11223747).
5. **Négy-/hatütemes vivő, hárommintás alapáram-kioltás és az induktivitásmérés tanulságai:** A kétütemes ($5\ \text{kHz}$-es) négyszöghullámú HFI a próbák során két gyakorlati gondot vetett fel: az akusztikai energiát egyetlen éles hangfrekvenciás csúcsba sűrítette, nyomatékráadás alatt pedig a gyorsan változó alapharmonikus áram két minta közötti növekménye elnyomta a kis HFI-választ. A kiinduló eljárás ezért négyütemes ($(+,+,-,-)$, $2{,}5\ \text{kHz}$-es) alapperiódusra és a lineáris alapáram-változást kioltó hárommintás demodulációra [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) tért át, a hangfrekvenciás spektrum fehérzaj-szerű szétszórására pedig $50\%\text{–}50\%$ arányban váltogatható négy- és hatütemes szekvencia készült [[80]](https://doi.org/10.1109/TPEL.2016.2569418). Végül a motor differenciális induktivitásmérése ($5\ \text{min}^{-1}$, $0\ldots 7{,}5\ \text{N}\,\text{m}$) megmutatta a demodulált áramok 2., 4. és 6. rendű térbeli felharmonikusait, továbbá a kereszttelítődés ($L_{dq}\ne 0$) okozta főtengely-elfordulást. Utóbbit a kiinduló rendszer utólagos $\varphi_\Delta$ szögtáblával korrigálta, a 7.3–7.6. alfejezet pedig a négyütemes `(+,+,-,-)` vivővel rögzített kiinduló alapváltozatot elemzi (7-3. táblázat).

## 7.3. A vizsgált kiinduló változat

A 7.3–7.6. alfejezet a fenti döntések nyomán, a szerző első fejlesztési lépéseként megvalósított kiinduló hibrid becslőt vezeti le, amely nélkülözhetetlen alapot adott a jelfeldolgozás, a PLL-hangolás és az átváltás megértéséhez, valamint a 8. fejezetbeli továbbfejlesztéshez. A HFI a becsült $\hat d$ tengely mentén injektál, mindkét becslőág utólagos táblázatos szögkorrekciót alkalmaz, az átváltás pedig sebességhiszterézises és időalapú. A teljes jelutat a 7-1. ábra, a fő beállításokat a 7-3. táblázat mutatja.

![7-1. ábra: A kiinduló hibrid helyzetbecslő jelútja](<../abrak/figures/chapter7/fig_7_1_old_sensorless_structure.png>)

*7-1. ábra: A kiinduló HFI–SMO hibrid helyzetbecslő párhuzamos becslőágai és közös visszacsatolása.*

**7-3. táblázat: A kiinduló konfiguráció fő beállításai.**

| Rész | Beállítás |
|:---|:---|
| Gyors ciklus, HFI-hordozó | $T_s=100\ \mu\text{s}$, $(+,+,-,-)$ sorozat, $2{,}5\ \text{kHz}$ |
| HFI-amplitúdó | $U_{\mathrm{inj}}^{*}=2\ \text{V}$ |
| HFI fáziszárt hurok (PLL) | Arányos erősítés: $K_{P,H}=350\ \text{rad/s}$, integráló erősítés: $K_{I,H}=2\cdot10^5\ \text{rad/s}^2$ (üresjáratban $\omega_{n,H}\approx298\ \text{rad/s}$, $\zeta_H\approx0{,}26$) |
| SMO-modell | Munkapontfüggő $L_d^r,L_q^r$ ($L_{dd},L_{qq}$ táblából, $L_{dq}=0$), állandó ellenállás: $R_s^r=3{,}75\ \text{m}\Omega$ |
| SMO-korrekció | Gyökös erősítés: $K_1=10\ \text{V}/\sqrt{\text{A}}$, integráló erősítés: $K_2=10^4\ldots2\cdot10^5\ \text{V/s}$ ($400\ldots4000\ \text{min}^{-1}$ között), szigmoid-meredekség: $k_s=0{,}001\ \text{A}^{-1}$ |
| SMO fáziszárt hurok (PLL) | Arányos erősítés: $K_{P,S}=502\ \text{rad/s}$, integráló erősítés: $K_{I,S}\approx6{,}3\cdot10^4\ \text{rad/s}^2$ ($\omega_{n,S}\approx251\ \text{rad/s}$, $\zeta_S\approx1{,}0$) |
| Átváltás | $350/450\ \text{min}^{-1}$ hiszterézis, $50$ ütemes ($5\ \text{ms}$-os) áttűnés |

A $K_1$ és $K_2$ paramétereket a diszkrét megvalósítás közvetlenül a (7.29) SI-mértékegységeiben ($T_s=100\ \mu\text{s}$ lépésközzel) alkalmazza. A 7-3. táblázat $R_s^r=3{,}75\ \text{m}\Omega$ megfigyelői ellenállása a 6. fejezet klímakamrás mérése előtti, párhuzamos ági névleges modellparaméter: a $6{,}43\ \text{m}\Omega$-os tekercsellenállás közel $58\%$-a, a $7{,}82\ \text{m}\Omega$-os teljes ohmos modellnek pedig mintegy a fele, ami terhelés alatt szisztematikus feszültségmodell-hibát okoz. Ezt az eltérést és a fejezetben bemutatott többi paraméterezési és megvalósítási hiányosságot a szerző az utólagos elemzés során tárta fel, ezért a kiinduló változatban változatlanul szerepelnek, javításuk pedig a 8. fejezet továbbfejlesztett architektúrájában valósult meg.

## 7.4. A kis sebességű HFI-ág

A kis sebességű becslőág négy egymásra épülő lépésben határozza meg a rotorhelyzetet: (1) nagyfrekvenciás négyszöghullámú feszültséget injektál a becsült $\hat d$-tengelyen és hárommintás súlyozással leválasztja az áramválaszt, (2) a normált keresztirányú válaszból hibajelet képez, (3) PI-PLL-lel követi a mágneses tengely szögét, végül (4) utólagos szögtáblával és indulási impulzusteszttel korrigálja a kereszttelítődést és a mágneses polaritást.

**1. Négyszöghullámú gerjesztés és hárommintás demoduláció.** A becsült belső $\hat\theta_H$ szögű $\hat d$ tengelyre irányított feszültség két pozitív és két negatív ciklusból ($s_k\in\{+1,+1,-1,-1\}$, $2{,}5\ \text{kHz}$) áll [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $\hat d$-irányú gerjesztés fizikai alapja, hogy pontos szögbecslésnél ($\tilde\theta_H=\theta_e-\hat\theta_H=0$) a feszültségimpulzus a valódi $d$ tengelyre esik, így a diagonális kisjelű modellben csak $\hat d$-irányú áramválaszt kelt, míg szögeltérés ($\tilde\theta_H\ne 0$) esetén a mágneses anizotrópia ($L_d\ne L_q$) miatt a merőleges $\hat q$ tengelyen is megjelenik egy szöghibával arányos keresztirányú áramválasz, amelyet a PLL nullára szabályozhat [[71]](https://doi.org/10.1109/TIA.2011.2126552). Mivel az áramszabályozó a már korrigált és kevert $\hat\theta_M$ szöget használja, a korrekció előtti belső $\hat\theta_H$ szög irányába mutató HFI-feszültségvektort a két szög különbségével, az (5.17) forgatással kell az áramszabályozó rendszerébe átforgatni. Az injektálás idején az áramszabályozó feszültségkerete $1{,}5U_{\mathrm{inj}}$ értékkel csökken, mert az injektált és a szabályozói feszültséget ugyanaz a közbenső köri feszültség fedezi.

![7-2. ábra: Négyszöghullámú injektálási parancs és hárommintás demoduláció](<../abrak/figures/chapter7/fig_7_2_hfi_timing.png>)

*7-2. ábra: A négyszöghullámú feszültségparancs, az áramválasz három mintavételi helye és a hozzájuk tartozó demodulációs súlyok.*

Legyen $\mathbf i_j$ a gerjesztési periódus elejétől számított $j$-edik áramminta (7-2. ábra). A demoduláció a $0$, $1$ és $3$ időindexű mintát súlyozza [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246):

$$
\Delta\mathbf i_{\alpha\beta}
=\frac32\mathbf i_1-\mathbf i_0-\frac12\mathbf i_3,
\qquad
H_{\mathrm{dem}}(z)=-\frac12+\frac32 z^{-2}-z^{-3}=-\frac12(1-z^{-1})^2(1+2z^{-1}).
\tag{7.14}
$$

A $z$-tartományban a $z^{-1}$ operátor egyetlen $T_s=100\ \mu\text{s}$-os ciklusnyi késleltetést, az $(1-z^{-1})$ tényező pedig két szomszédos minta különbségét jelenti. A (7.14) szűrő átírható $(\mathbf i_1-\mathbf i_0)-\tfrac12(\mathbf i_3-\mathbf i_1)$ alakba, amely a $(1-z^{-1})^2$ tényezőnek megfelelően kétszeres különbségképzést valósít meg a $300\ \mu\text{s}$-os ablakon (7-2. ábra) [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246):
1. az első különbségképzés ($\mathbf i_1-\mathbf i_0$, illetve $\mathbf i_3-\mathbf i_1$) kiejti az állandó egyenáramú munkapontot ($\sum w_j=-1+1{,}5-0{,}5=0$),
2. a két szomszédos szakasz átlagos meredekségének kivonása ($(1-z^{-1})^2$, vagyis az egyciklusos $\mathbf i_1-\mathbf i_0$ növekményből a kétciklusos $\mathbf i_3-\mathbf i_1$ növekmény felének levonása) pedig kiejti a ciklusonként azonos $\Delta\mathbf i_f$ lépéssel változó lineáris áramrámpát is ($\Delta\mathbf i_f-\tfrac12(2\Delta\mathbf i_f)=0$, $z=1$-nél kétszeres zérus).

A másodfokú (ívelt) alapáram-változást ez a másodrendű szűrő még nem oltja ki (azt a 8.3.1. alfejezet (8.16) szerinti $(1-z^{-1})^3$ szűrője küszöböli ki). A visszamaradó nagyfrekvenciás áramváltozást az (5.84) tisztán induktív összefüggés határozza meg ($T_h=T_s$ lépésközzel és a munkaponti $\mathbf L_{\alpha\beta}$ mátrixszal). Egyetlen $T_s$ ciklus alatt a $j$-edik mintaköz nagyfrekvenciás áramnövekménye $\delta\mathbf i_{j,h}=\mathbf i_{j+1,h}-\mathbf i_{j,h}\approx T_s\mathbf L_{\alpha\beta}^{-1}\mathbf u_{\alpha\beta,h}$. Mivel a gerjesztés a $\hat\theta_H$ szögű becsült $\hat d$ tengely irányába (az $[\cos\hat\theta_H,\sin\hat\theta_H]^T$ egységvektor mentén) mutat, $\bar s_j\in\{+1,-1\}$ előjellel és $U_{\mathrm{inj}}$ amplitúdóval, a $j$-edik ciklus feszültségvektora $\mathbf u_{\alpha\beta,h}=\bar s_j U_{\mathrm{inj}}[\cos\hat\theta_H,\sin\hat\theta_H]^T$. Ezt az egyciklusos $\delta\mathbf i_{j,h}$ növekményt a (7.14) három mintaközére behelyettesítve adódik a demodulált nagyfrekvenciás válasz:

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\kappa_HT_sU_{\mathrm{inj}}
\mathbf L_{\alpha\beta}^{-1}
\begin{bmatrix}\cos\hat\theta_H\\\sin\hat\theta_H\end{bmatrix},
\qquad
\kappa_H=\bar s_0-\frac12(\bar s_1+\bar s_2).
\tag{7.15}
$$

Mivel a teljes gerjesztési periódus négy ütemből $(+1,+1,-1,-1)$ áll, késleltetés nélkül az első három mintaközre ($\mathbf i_0\to\mathbf i_3$) az $(\bar s_0,\bar s_1,\bar s_2)=(+1,+1,-1)$ előjelek esnek, amiből $\kappa_H=1-\tfrac12(1-1)=+1$. Egy ciklusnyi ($1\,T_s$) digitális és PWM-késleltetésnél azonban a négyütemes periódus jobbra tolódik: az első mintaközbe az előző periódus negyedik, $-1$ előjelű üteme csúszik át, így a négy ütem előjele $(-1,+1,+1,-1)$, az első három mintaközé pedig $(\bar s_0,\bar s_1,\bar s_2)=(-1,+1,+1)$ lesz, ami $\kappa_H=-1-\tfrac12(1+1)=-2$ szorzót és előjelváltást eredményez [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246).

**2. Áramválasz a becsült rendszerben és normált hibajel.** Az (5.17) és (5.80) alapján $\mathbf L_{\alpha\beta}^{-1}=\mathbf P(\theta_e)\mathbf L_{dq}^{-1}\mathbf P^T(\theta_e)$. A (7.15) választ $\mathbf P^T(\hat\theta_H)$-val a becsült $\hat d\hat q$ rendszerbe forgatva és a $\mathbf P^T(\hat\theta_H)\mathbf P(\theta_e)=\mathbf P(\tilde\theta_H)$ azonosságot felhasználva ($\tilde\theta_H=\theta_e-\hat\theta_H$), a kereszttelítődést elhanyagoló diagonális $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$ modellben (ahol $L_d$ és $L_q$ az adott munkapontban állandónak tekinthető) a $\mathbf P(\tilde\theta_H)\mathbf L_{dq}^{-1}\mathbf P^T(\tilde\theta_H)$ mátrix első oszlopa, az (5.80) szerinti $L_\Sigma=(L_d+L_q)/2$ átlagos és $L_\Delta=(L_d-L_q)/2$ különbségi induktivitással felírva [[71]](https://doi.org/10.1109/TIA.2011.2126552):

$$
\Delta\mathbf i_{\hat d\hat q}
\approx\frac{\kappa_HT_sU_{\mathrm{inj}}}{L_dL_q}
\begin{bmatrix}
L_\Sigma-L_\Delta\cos(2\tilde\theta_H)\\
-L_\Delta\sin(2\tilde\theta_H)
\end{bmatrix}.
\tag{7.16}
$$

Ahhoz, hogy a szögdetektor érzékenysége függetlenné váljon az $U_{\mathrm{inj}}$ gerjesztési amplitúdótól és a $T_s$ ciklusidőtől, a PLL a keresztirányú $\Delta i_{\hat q}$ választ a teljes válaszvektor $\|\Delta\mathbf i_{\hat d\hat q}\|$ hossza szerint normált, negatív előjelű alakban használja hibajelként (amelyben az $1/(L_dL_q)$ közös szorzó is kiesik) [[80]](https://doi.org/10.1109/TPEL.2016.2569418):

$$
\varepsilon_H=-\frac{\Delta i_{\hat q}}{\|\Delta\mathbf i_{\hat d\hat q}\|}
=\eta_H\frac{-L_\Delta\sin(2\tilde\theta_H)}
{\sqrt{L_\Sigma^2-2L_\Sigma L_\Delta\cos(2\tilde\theta_H)+L_\Delta^2}}.
\tag{7.17}
$$

**3. Detektormeredekség és PI-PLL dinamika.** Itt $\eta_H=-\operatorname{sgn}(\kappa_H)$ a mintavételi időzítéstől függő előjel (egy ütem késleltetésnél $\kappa_H=-2$, így $\eta_H=+1$). A kétszeres szögfüggés $\pi$ szerint periodikus, ezért a detektor csak a mágneses tengelyt azonosítja. Kis $\tilde\theta_H$ szöghibánál ($\sin 2\tilde\theta_H\approx 2\tilde\theta_H$, $\cos 2\tilde\theta_H\approx 1$) a (7.17) nevezőjében a gyök alatt teljes négyzet alakul ki ($\sqrt{L_\Sigma^2-2L_\Sigma L_\Delta+L_\Delta^2}=\sqrt{(L_\Sigma-L_\Delta)^2}=L_\Sigma-L_\Delta=L_q$), a számláló pedig $-2L_\Delta\tilde\theta_H=(L_q-L_d)\tilde\theta_H$, így a detektor meredeksége:

$$
\varepsilon_H\approx\eta_H\frac{(L_q-L_d)\tilde\theta_H}{L_q}=k_H\tilde\theta_H,
\qquad
k_H=\eta_H\left(1-\frac{L_d}{L_q}\right).
\tag{7.18}
$$

Az (5.5) szerinti telítetlen $L_q>L_d$ esetben $1-L_d/L_q>0$, a meredekség azonban a munkaponti induktivitásaránytól függ: a HFI PI-PLL [[78]](https://doi.org/10.1109/41.824128) ($\hat\omega_H$ becsült villamos szögsebességgel és $n_H$ szűrt fordulatszámmal) linearizált sajátkörfrekvenciája $\omega_{n,H}=\sqrt{K_{I,H}k_H}$, csillapítása pedig $\zeta_H=\tfrac12 K_{P,H}\sqrt{k_H/K_{I,H}}$ (az 5-1. táblázat üresjárati $L_{dd}=46{,}7\ \mu\text{H}$ és $L_{qq}=84{,}1\ \mu\text{H}$ értékeiből adódó $k_H\approx 0{,}445$ mellett $\omega_{n,H}\approx 298\ \text{rad/s}$ és $\zeta_H\approx 0{,}26$), így a szaliencia csökkenésével ($k_H\to 0$) a sávszélesség és a csillapítás egyszerre esik vissza. Bár az adatstruktúrában előkészítve szerepelt a hurokerősítést munkapontfüggetlenné tevő inverz szaliencia-erősítéskorrekciós és az anizotrópia erősségét mérő megbízhatósági keresőtábla, a kiinduló visszacsatolás ezeket még nem kötötte be, csupán $10^{-3}\ \text{A}$ jelnagyság alatt nullázta a hibajelet.

**4. Kereszttelítődési szögkorrekció és indulási polaritásteszt.** Terhelés alatt az (5.80) szerinti szimmetrikus differenciális induktivitásmátrixban megjelenő kereszttelítődés ($L_{dq}\ne 0$) elforgatja a legkisebb induktivitású mágneses főtengelyt a geometriai $d$ tengelyhez képest [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361). Ekkor a $\mathbf P(\tilde\theta_H)\mathbf L_{dq}^{-1}\mathbf P^T(\tilde\theta_H)$ mátrix első oszlopának $\hat q$-irányú elemében a $\sin(2\tilde\theta_H)$ mellé belép egy $-L_{dq}\cos(2\tilde\theta_H)$ kereszttag is, így $\Delta i_{\hat q}\propto\tfrac12(L_{qq}-L_{dd})\sin(2\tilde\theta_H)-L_{dq}\cos(2\tilde\theta_H)\propto\sin[2(\tilde\theta_H-\varphi_\Delta)]$. Mivel a PLL a $\Delta i_{\hat q}=0$ egyensúlyra szabályoz ($\tilde\theta_H=\theta_e-\hat\theta_H=\varphi_\Delta$, vagyis $\hat\theta_H=\theta_e-\varphi_\Delta$), az eltérés korrekciója [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361):

$$
\varphi_\Delta=\frac12\operatorname{atan2}
(2L_{dq},L_{qq}-L_{dd}),
\qquad \psi_{\min}=-\varphi_\Delta\pmod\pi.
\tag{7.19}
$$

A kimeneti szög $\hat\theta_{H,\mathrm{out}}=W(\hat\theta_H+\varphi_\Delta)$, ahol $W(\cdot)$ a szöget a $[0;2\pi)$ tartományba visszahajtó operátor (5.1.2. alfejezet és 12.2. függelék, 12-2. táblázat), $\varphi_\Delta$ pedig egy $30\ \text{A}$-es rácsú, szögátlagolt keresőtáblából származik. A mágneses pólusirányt az indulási teszt a pozitív és negatív $\hat d$-irányú feszültségimpulzus ($\pm 2\ \text{V}$) csúcsáramából választja ki: az állandómágnes irányába mutató impulzus tovább telíti a vasmagot (kisebb $L_d$, nagyobb áramcsúcs), míg az ellentétes irányú lemágnesezi azt [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418). A $20\ \text{ms}$ stabilizálás, $4\ \text{ms}$ pozitív impulzus, $12\ \text{ms}$ várakozás, $4\ \text{ms}$ negatív impulzus és $12\ \text{ms}$ kiértékelési várakozás összesen $52\ \text{ms}$-ig tart kísérletenként ($c_P=0{,}05$ relatív csúcsáram-különbségi küszöbbel, legfeljebb három ismétléssel), és szükség esetén $\pi$ nagyságú szögkorrekciót ad.

## 7.5. A nagy sebességű SMO-ág

A nagy sebességű becslőág a motorral párhuzamosan futó virtuális árammodellből nyeri ki a rotorhelyzetet négy egymásra épülő lépésben: (1) a kiterjesztett indukált feszültségmodellre (EEMF) épülő árammegfigyelővel előrejelzi az állórészáramot, (2) a becsült és a mért áram hibájából Super-Twisting csúszómód-korrekcióval rekonstruálja az indukált feszültségvektort, (3) annak irányából normált fáziszárt hurokkal (PLL) határozza meg a szöget és a sebességet, végül (4) táblázatos aktívfluxus-korrekcióval kompenzálja a terhelésfüggő tengelyelfordulást.

**1. Kiterjesztett indukált feszültségmodell és árammegfigyelő.** A kiinduló SMO az (5.36) forgó $dq$ feszültségegyenletnek az (5.40) lineáris, kereszttelítődést és térbeli felharmonikusokat elhanyagoló alakjából ($\partial\boldsymbol\lambda_{dq}/\partial\theta_e=\mathbf 0$, $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$) indul ki:

$$
\begin{bmatrix}u_d\\u_q\end{bmatrix}
=R_s\begin{bmatrix}i_d\\i_q\end{bmatrix}
+\begin{bmatrix}L_d&0\\0&L_q\end{bmatrix}
\begin{bmatrix}\dot i_d\\\dot i_q\end{bmatrix}
+\omega_e\begin{bmatrix}-L_q i_q\\L_d i_d+\Psi_{\mathrm{PM}}\end{bmatrix}.
\tag{7.24}
$$

A (7.24) egyenlet közvetlen állórészi alakjában az áramderiváltat a szögfüggő $\mathbf L_{\alpha\beta}(\theta_e)$ szorozza (5.48). A kiterjesztett indukált feszültségmodell (EEMF) [[22]](https://doi.org/10.1109/TIE.2003.809391) mindkét áramderivált együtthatójaként $L_d$-t használ. A $q$-tengelyű mozgási tag felbontása $\omega_e L_d i_d=\omega_e L_q i_d+\omega_e(L_d-L_q)i_d$, a deriválttagé $L_q\dot i_q=L_d\dot i_q-(L_d-L_q)\dot i_q$. A két maradék és a mágnes indukált feszültsége együtt adja az $E_{\mathrm{ext}}$ tagot:

$$
\begin{bmatrix}u_d\\u_q\end{bmatrix}
=\begin{bmatrix}R_s&-\omega_e L_q\\\omega_e L_q&R_s\end{bmatrix}
\begin{bmatrix}i_d\\i_q\end{bmatrix}
+L_d\begin{bmatrix}\dot i_d\\\dot i_q\end{bmatrix}
+\begin{bmatrix}0\\E_{\mathrm{ext}}\end{bmatrix},
\qquad
E_{\mathrm{ext}}=\omega_e\bigl[\Psi_{\mathrm{PM}}+(L_d-L_q)i_d\bigr]-(L_d-L_q)\dot i_q.
\tag{7.25}
$$

A (7.25) keresztcsatolási tagja $\omega_eL_q\mathbf J\mathbf i_{dq}$. Az állórészi rendszerre áttérve $\mathbf P(\theta_e)\dot{\mathbf i}_{dq}=\dot{\mathbf i}_{\alpha\beta}-\omega_e\mathbf J\mathbf i_{\alpha\beta}$ és $\mathbf P\mathbf J\mathbf P^T=\mathbf J$. Ezért a forgó koordinátarendszer deriváltjából származó $-\omega_eL_d\mathbf J\mathbf i_{\alpha\beta}$ és a $+\omega_eL_q\mathbf J\mathbf i_{\alpha\beta}$ tag együtt adja a (7.26) keresztcsatolását. A $q$-irányú $E_{\mathrm{ext}}$ az álló rendszerben a helyzetinformációt hordozó $\mathbf e_{\alpha\beta}$ vektorrá alakul [[22]](https://doi.org/10.1109/TIE.2003.809391):

$$
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}
+L_d\dot{\mathbf i}_{\alpha\beta}
-\omega_e(L_d-L_q)\mathbf J\mathbf i_{\alpha\beta}
+\mathbf e_{\alpha\beta},
\qquad
\mathbf e_{\alpha\beta}=\mathbf P(\theta_e)
\begin{bmatrix}0\\E_{\mathrm{ext}}\end{bmatrix}
=E_{\mathrm{ext}}
\begin{bmatrix}-\sin\theta_e\\\cos\theta_e\end{bmatrix}.
\tag{7.26}
$$

A (7.26) egyenletet az áramderiváltra rendezve adódik a megfigyelő állapotegyenlete:

$$
L_d^r\dot{\hat{\mathbf i}}_{\alpha\beta}
=\mathbf u_{\alpha\beta}^{*}
-R_s^r\hat{\mathbf i}_{\alpha\beta}
+\hat\omega_S(L_d^r-L_q^r)\mathbf J\hat{\mathbf i}_{\alpha\beta}
-\hat{\mathbf e}_{\alpha\beta}.
\tag{7.27}
$$

A felső $(\cdot)^r$ index a redukált megfigyelőmodell paramétereit ($L_d^r,L_q^r$ az átlagos $L_{dd},L_{qq}$ keresőtáblából frissítve, $L_{dq}=0$ és állandó $R_s^r=3{,}75\ \text{m}\Omega$ mellett) különbözteti meg a fizikai mátrixtól, $\mathbf u_{\alpha\beta}^{*}$ pedig az SVPWM előtti feszültségparancs. Mivel a (7.26) egyenletben szereplő valódi $\omega_e$ szögsebesség szenzor nélkül nem ismert, a (7.27) modell a 3. lépésben bemutatott SMO-PLL által becsült villamos szögsebességet ($\hat\omega_S$) csatolja vissza.

**2. Super-Twisting korrekció és diszkrét megvalósítás.** Az ideális korrekció elvének szemléltetéséhez a motor és a megfigyelő feszültségbemenete, paraméterei és sebessége egyezőnek vehető. A (7.27) egyenletből a (7.26) kivonása ekkor az indukált feszültségek eltérése mellett a $\omega_e(L_d-L_q)\mathbf J\mathbf s$ csatolási tagot is adja. Utóbbit a komponensenkénti korrekció egyszerűsített levezetése elhanyagolja:

$$
\mathbf s=\hat{\mathbf i}_{\alpha\beta}-\mathbf i_{\alpha\beta},
\qquad
L_d^r\dot{\mathbf s}\approx -R_s^r\mathbf s+\mathbf e_{\alpha\beta}-\hat{\mathbf e}_{\alpha\beta}.
\tag{7.28}
$$

Ha tehát a visszacsatolás az áramhibát nullára ($\mathbf s=\mathbf 0$, $\dot{\mathbf s}=\mathbf 0$) kényszeríti, a visszacsatolt $\hat{\mathbf e}_{\alpha\beta}=[\hat e_\alpha,\hat e_\beta]^T$ feszültségnek ki kell egyenlítenie a valódi indukált feszültséget ($\hat{\mathbf e}_{\alpha\beta}\approx\mathbf e_{\alpha\beta}$). Az ideális Super-Twisting algoritmus ezt a $\hat e$ becsült indukált feszültséget az $\mathbf s=[s_\alpha,s_\beta]^T$ áramhibából komponensenként állítja elő [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179):

$$
\hat e=K_1\sqrt{|s|}\operatorname{sgn}(s)+z,
\qquad \dot z=K_2\operatorname{sgn}(s).
\tag{7.29}
$$

A (7.29) korrekció két tagja úgy működik együtt, mint egy nemlineáris PI-szabályozó [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179), [[13]](https://doi.org/10.1109/TPEL.2017.2783920): az arányos gyökös tag ($K_1\sqrt{|s|}\operatorname{sgn}(s)$) gyorsan nullára ($\mathbf s=\mathbf 0$) húzza az áramhibát, ám $\mathbf s=\mathbf 0$ elérésekor ez a tag eltűnik ($K_1\sqrt{0}=0$). Ezért van szükség a $z$ integrátorra, amely az áramhiba fennállása alatt feltöltődik a valódi $\mathbf e_{\alpha\beta}$ indukált feszültség értékére, és $\mathbf s=\mathbf 0$ mellett is megtartja azt ($\hat e=z\approx e$), miközben az integrálás elsimítja a $\operatorname{sgn}(s)=\pm 1$ előjelváltások ugrásait. A kiinduló diszkrét megvalósításban a $k$-adik lépés a mintavételi rezgés további mérséklésére az előjelfüggvény helyett simított $\phi(s_k)$ kapcsolófüggvényt ($k_s=0{,}001\ \text{A}^{-1}$) [[75]](https://doi.org/10.1109/41.184818) és a $400\ldots 4000\ \text{min}^{-1}$ tartományban lineárisan ütemezett $K_{2,k}$ erősítést használ [[14]](https://doi.org/10.1109/TIE.2019.2952824):

$$
\phi(s_k)=\frac{k_s s_k}{1+|k_s s_k|},\qquad
z_{k+1}=z_k+T_s K_{2,k}\phi(s_k),\qquad
\hat e_{k+1}=K_1\sqrt{|s_k|}\phi(s_k)+z_{k+1}.
\tag{7.31}
$$

Az utólagos elemzés során derült ki, hogy a $k_s=0{,}001\ \text{A}^{-1}$ választás paraméterezési hiba volt: mivel $1/k_s=1000\ \text{A}$, a motor teljes üzemi áramtartományában $|k_s s_k|\ll 1$, így $\phi(s_k)\approx k_s s_k$, vagyis $1\ \text{A}$ áramhibánál az effektív $K_{2,k}$ integráló erősítés az ezredrészére csökken az ideális $\operatorname{sgn}(s_k)=\pm 1$ kapcsoláshoz képest.

**3. Normált fáziszárt hurok (PLL).** A fordulatszámfüggő amplitúdó kiejtésére a megfigyelt feszültségvektort a hossza szerint normálva ($\mathbf e^n=\hat{\mathbf e}_{\alpha\beta}/\|\hat{\mathbf e}_{\alpha\beta}\|\approx[-\sin\theta_e,\cos\theta_e]^T$), a fáziszárt hurok [[78]](https://doi.org/10.1109/41.824128) ($\hat\omega_S$ becsült villamos szögsebességgel és $n_S$ szűrt fordulatszámmal) az $e_\alpha^n,e_\beta^n$ komponensekből képez hibajelet:

$$
\varepsilon_S
=-e_\alpha^n\cos\hat\theta_{\mathrm{PLL}}
-e_\beta^n\sin\hat\theta_{\mathrm{PLL}}
=\sin(\theta_e-\hat\theta_{\mathrm{PLL}})
\approx\theta_e-\hat\theta_{\mathrm{PLL}}.
\tag{7.33}
$$

A PI-szabályozó az $\varepsilon_S$ hibajelet nullára szabályozza ($\omega_{n,S}\approx 251\ \text{rad/s}$, $\zeta_S\approx 1{,}0$, 7-3. táblázat), így $\hat\theta_{\mathrm{PLL}}$ követi a $\theta_e$ szöget. Negatív fordulatszámon ($\omega_e<0$) az indukált feszültségvektor iránya megfordul, ezért a (7.33) hibajel előjele is megfordulna és $180^\circ$-kal eltolná a becslést: a kiinduló kód ezt a kétszeres szögű, $\varepsilon_S=\tfrac12\sin[2(\theta_e-\hat\theta_{\mathrm{PLL}})]$ detektorral előzi meg, amelyben a feszültségkomponensek szorzataiból kiesik a forgásirány előjele [[118]](https://doi.org/10.3390/en12071225).

**4. Utólagos aktívfluxus-szögkorrekció.** A (7.25) EEMF-levezetés $\lambda_q=L_q i_q$-t és $L_{dq}=0$-t feltételez, így az indukált feszültség a $q$-tengelyre esik. Telítődés és keresztmágnesezés alatt azonban $\lambda_q(i_d,i_q)\ne L_q^c i_q$, ezért az $\boldsymbol\lambda_{\mathrm{act},dq}=\boldsymbol\lambda_{dq}-L_q^c\mathbf i_{dq}=[\lambda_d-L_q^c i_d,\ \lambda_q-L_q^c i_q]^T$ aktívfluxus-vektor [[21]](https://doi.org/10.1109/TPEL.2008.2002394) (és az indukált feszültség) $\vartheta_{\mathrm{flux}}$ szöggel elfordul. Mivel a teljes $\mathbf L_{dq}$ mátrix beírása a (7.27) egyenletbe visszaállítaná a $\theta_e$-függő $\mathbf L_{\alpha\beta}(\theta_e)$ mátrixot, a kiinduló algoritmus megtartotta a skalár (7.27) megfigyelőt, és az elfordulást a PLL kimenetén vonta le a keresőtáblákból ($\lambda_d,\lambda_q,L_q^c$) számított, szűrt $\vartheta_{\mathrm{flux,f}}$ szöggel:

$$
\vartheta_{\mathrm{flux}}=\operatorname{atan2}(\lambda_q-L_q^c i_q,\ \lambda_d-L_q^c i_d),
\qquad
\hat\theta_S=W(\hat\theta_{\mathrm{PLL}}-\vartheta_{\mathrm{flux,f}}).
\tag{7.35}
$$

Ez azonban csak félmegoldás: a (7.35) korrekció a fluxustáblákból számol, míg a (7.27) árammegfigyelő $L_{dq}=0$-val állítja elő az $\hat{\mathbf e}_{\alpha\beta}$ feszültséget, így a két modell ellentmondása terhelésen $+0{,}60\ \text{rad}$ maradó szöghibát okoz (7.2. alfejezet), amit a 8.4. alfejezet a fluxustérkép motormodellbe építésével küszöböl ki.

## 7.6. Hiszterézises átváltás

A két becslőág közötti átmenetet három funkcionális elem valósítja meg: (1) sebességhiszterézis és rövidebb köríves szögkeverés, (2) átváltáskori állapotátadás (előtöltés), valamint (3) súlyozott sebességkeverés.

**1. Sebességhiszterézis és rövidebb köríves szögkeverés.** A hiszterézis felső küszöbe ($|n_H|>450\ \text{min}^{-1}$) fölött az SMO, az alsó ($|n_S|<350\ \text{min}^{-1}$) alatt a HFI kerül előtérbe, így a felváltást a HFI, a visszaváltást az SMO sebességbecslése indítja, a két küszöb között pedig az aktív ág megmarad [[96]](https://doi.org/10.1109/TPEL.2022.3151769). Átváltáskor a $w\in[0;1]$ súly (ahol $w=1$ a HFI-, $w=0$ az SMO-kimenetet jelenti) $50$ ütem ($5\ \text{ms}$) alatt lineárisan fut át a két végérték között, miközben a gerjesztési amplitúdó is a HFI-súllyal csökken ($U_{\mathrm{inj}}=w U_{\mathrm{inj}}^*$). Mivel a szögek a $0$ és $2\pi$ határnál átugranak, a két szög közvetlen lineáris átlaga a határ közelében (például $359^\circ$ és $1^\circ$ között) hibásan $\pi$ körüli köztes szöget adna. Ezért az algoritmus először a $[-\pi;\pi)$ tartományba visszahajtó $W_\pi(\cdot)$ operátorral (5.1.2. alfejezet, 12.2. függelék) képezi az előjeles legrövidebb $\Delta\theta_{HS}$ szögkülönbséget, és a rövidebb körív mentén interpolál:

$$
\Delta\theta_{HS}=W_\pi
(\hat\theta_{H,\mathrm{out}}-\hat\theta_S),
\qquad
\hat\theta_M=W
(\hat\theta_S+w\Delta\theta_{HS}).
\tag{7.38}
$$

Így $w=0$-nál $\hat\theta_M=\hat\theta_S$, $w=1$-nél pedig $\hat\theta_M=\hat\theta_{H,\mathrm{out}}$.

**2. Állapotátadás (előtöltés) átváltáskor.** Ha a sebesség átlépi a $450\ \text{min}^{-1}$ küszöböt és elindul a HFI $\to$ SMO átváltás, az SMO-nak tranziens nélkül kell átvennie a követést. Ezért az átváltás indulásakor az SMO átveszi a HFI szögét és szögsebességét ($\hat\theta_S=\hat\theta_{H,\mathrm{out}}$, $\hat\omega_S=\hat\omega_H$), az árammegfigyelő pedig a mért áramról ($\hat{\mathbf i}_{\alpha\beta}=\mathbf i_{\alpha\beta}$) indul. Ha az SMO $\mathbf z=[z_\alpha,z_\beta]^T$ integrátora nulláról indulna, időbe telne, mire a (7.31) integrálás felépíti a $450\ \text{min}^{-1}$-nél már jelentős indukált feszültséget, ami nagy szög- és áramlökést okozna (7.2. alfejezet, 4. lépés), ezért a kód a (7.25)–(7.26) szerinti állandósult ($\dot i_q=0$, $\Psi_{\mathrm{PM}}+(L_d-L_q)i_d=\lambda_d-L_q^c i_d$) indukált feszültséggel tölti elő az integrátort:

$$
\hat{\mathbf e}_{\alpha\beta}=\mathbf z
=\hat\omega_H(\lambda_d-L_q^ci_d)
\begin{bmatrix}-\sin\hat\theta_{H,\mathrm{out}}\\
\cos\hat\theta_{H,\mathrm{out}}\end{bmatrix}.
\tag{7.41}
$$

Az ellenkező irányú (SMO $\to$ HFI, $|n_S|<350\ \text{min}^{-1}$) váltáskor a visszatérő HFI-ág átveszi az SMO szögsebességét ($\hat\omega_H=\hat\omega_S$) és a mágneses pólusirányt (nem futtat újra impulzustesztet), a belső $\hat\theta_H$ szögét pedig $\hat\theta_H=W(\hat\theta_S-\varphi_\Delta)$ értékre állítja be, hogy a (7.19) utáni $+\varphi_\Delta$ kimeneti korrekcióval $\hat\theta_{H,\mathrm{out}}=\hat\theta_S$ legyen.

**3. Sebességkeverés és áttűnési tranziens.** A kiinduló algoritmus a kevert villamos szögsebességet a két ág súlyozott átlagából ($\hat\omega_M=w\hat\omega_H+(1-w)\hat\omega_S$) számítja. Ha azonban az átváltás alatt a két ág szöge között $\Delta\theta_{HS}=\hat\theta_{H,\mathrm{out}}-\hat\theta_S$ eltérés van (például terhelés okozta modellhiba miatt), akkor a (7.38) szerinti $\hat\theta_M=\hat\theta_S+w\Delta\theta_{HS}$ kimeneti szögnek a normál forgáson felül $5\ \text{ms}$ alatt ezt a $\Delta\theta_{HS}$ szögkülönbséget is át kell hidalnia. A $\hat\theta_M$ szög időderiváltjában ezért a két ág súlyozott sebessége mellett megjelenik a változó $w(t)$ súly deriváltjával ($\dot w$) szorzott többlettag is:

$$
\dot{\hat\theta}_M
=w\dot{\hat\theta}_{H,\mathrm{out}}
+(1-w)\dot{\hat\theta}_S
+\dot w\,\Delta\theta_{HS}.
\tag{7.44}
$$

Mivel az $5\ \text{ms}$-os áttűnés alatt a súly meredeksége nagy ($|\dot w|=1/(5\ \text{ms})=200\ \text{s}^{-1}$), nagyobb $\Delta\theta_{HS}$ szögeltérésnél a $\dot w\,\Delta\theta_{HS}$ tag hirtelen fázistolást, és ezzel áram- és nyomatéklökést okoz a mezőorientált szabályozásban.

## 7.7. Az azonosított motoron kimutatható korlátok

A 6.6. alfejezet referencia-bejárása $196$ munkapontban adja meg a differenciális induktivitásmátrix mind a négy elemét (6-7. ábra). A diagonális közelítés (7.18) szerinti $k_H=1-L_{dd}/L_{qq}$ detektormeredeksége ($\eta_H=+1$ mellett) a $196$ pontból $70$ esetben negatív: amikor nagy terhelésen $L_{qq}<L_{dd}$ alakul ki, az előjelváltás $90^\circ$-kal felcseréli a stabil és az instabil egyensúlyi tengelyt a (7.18) detektorban.

![7-3. ábra: A diagonális szaliencia-modell feltételei](<../abrak/figures/chapter7/fig_7_6_tensor_assumptions_marked.png>)

*7-3. ábra: A szimmetrizált differenciális induktivitásmátrix relatív anizotrópiája (a), a kisebb főértékhez tartozó főtengely elfordulása $\rho_L\ge0{,}02$ esetén (b), valamint a mátrix elemei az $i_d=0\ \text{A}$ metszeten (c).*

A 7-3. ábra c) paneljén ($i_d=0\ \text{A}$ metszet) közvetlenül látható a diagonális közelítés összeomlása: a nyomatékképző $i_q$ áram növelésével a keresztirányú $L_{qq}$ induktivitás telítődik, és $i_q=140\ \text{A}$-nél (függőleges pontozott vonal) eléri a hosszirányú $L_{dd}$ értékét ($L_{dd}=50{,}22\ \mu\text{H}$, $L_{qq}=50{,}34\ \mu\text{H}$). Ebben a munkapontban a csak főátlót látó (7.18) detektor meredeksége gyakorlatilag nullára esik ($k_H\approx 0{,}0024$), így a diagonális HFI elveszíti a szögérzékenységét.

Ugyanakkor a c) panel zöld görbéje megmutatja, hogy a szimmetrizált keresztinduktivitás $i_q=140\ \text{A}$-nél is jelentős marad ($-18{,}37\ \mu\text{H}$). Emiatt az $\mathbf L_{dq,\mathrm{sym}}=(\mathbf L_{dq}+\mathbf L_{dq}^T)/2$ mátrix két főértékéből ($L_{\max},L_{\min}$) számított $\rho_L=(L_{\max}-L_{\min})/(L_{\max}+L_{\min})$ relatív anizotrópia (7-3. ábra a) panel) ebben a pontban is erős ($\rho_L=0{,}365$), csupán a legkisebb induktivitású főtengely fordul el $+44{,}9^\circ$-kal a geometriai $d$ tengelyhez képest (b) panel, összhangban a (7.19) képlettel, amely $L_{dd}=L_{qq}$ és $L_{dq}\ne 0$ esetén $\pm 45^\circ$-os elfordulást ad). A $\rho_L\ge0{,}02$ feltételt teljesítő $192$ munkapont közül $134$ esetben a főtengely elfordulása meghaladja a $20^\circ$-ot. A fizikai megfigyelhetőség tehát mind a 18 azonosítási bejárásban megmarad nagy terhelésen is, és kizárólag az $L_{dq}$ kereszttagot elhanyagoló diagonális modell válik érzéketlenné. A kiinduló eljárás korlátai három csoporton belül összegezhetők (12-6. táblázat):

- **A HFI-ág korlátai:** A csak főátlót látó (7.18) detektor $k_H=1-L_{dd}/L_{qq}$ meredeksége munkapontfüggő, nagy terhelésen nullára csökken vagy előjelet vált, miközben az előkészített szaliencia-erősítéskorrekciós és megbízhatósági keresőtáblát a kiinduló kód még nem kötötte be a (7.17) hibajelbe (így a PLL $\rho_L\to 0$ közelében is korrigál). A (7.19) szerinti utólagos $\varphi_\Delta$ szögtábla durva, $30\ \text{A}$-es rácsú, és elhagyja a 6.4. alfejezetben azonosított, nagy terhelésen jelentős 6. rendű ($6\theta_e$) térbeli felharmonikust (6-6. ábra), így terhelés alatt maradó szöghibát hagy. A $\pi$-periodikus detektor futás közben nem érzékeli a $180^\circ$-os póluscserét, az indulási impulzusteszt pedig lassú ($52\ \text{ms}$) és nyomatékzár hiányában zavarérzékeny.
- **Az SMO-ág korlátai:** A (7.27) állórészi EEMF-árammegfigyelő $L_{dq}=0$-val számol, a külön (7.35) $\vartheta_{\mathrm{flux}}$ aktívfluxus-szögkorrekció pedig nem hozza összhangba az árammegfigyelő és a szögdetektor motormodelljét, így a korai terhelésrámpán szimulációban $+0{,}60\ \text{rad}$ maradó szöghiba adódott. Az állandó, alulbecsült $R_s^r=3{,}75\ \text{m}\Omega$ ellenállás és a holtidő-kompenzálatlan $\mathbf u_{\alpha\beta}^{*}$ feszültségparancs terhelés- és hőmérsékletfüggő feszültséghibát okoz, amely kis fordulatszámon ($\|\hat{\mathbf e}_{\alpha\beta}\|\to 0$) nagy szögeltérést kelt. Az utólag feltárt $k_s=0{,}001\ \text{A}^{-1}$ paraméterezési hiba $1\ \text{A}$ áramhibánál az ideális kapcsolás ezredére csökkenti a (7.31) szerinti integrátornövekményt, a forgó vektorok explicit Euler-integrálása nagy fordulatszámon fázis- és amplitúdóhibát visz a hurokba, az irányváltás-tűrő $2\theta$-PLL pedig polaritásvak.
- **Az átváltás korlátai:** A váltás kizárólag a $350/450\ \text{min}^{-1}$ sebességküszöbökön és rögzített $5\ \text{ms}$-os időzítőn alapul, a két becslés összhangját vagy megfigyelhetőségét ellenőrző minőségi kapu nélkül. HFI-ről SMO-ra váltáskor a gerjesztési amplitúdó már a keverés alatt csökken ($U_{\mathrm{inj}}=w U_{\mathrm{inj}}^*$), lerontva a még súllyal szereplő HFI jel–zaj viszonyát, a két ág közötti $\Delta\theta_{HS}$ szögeltérés pedig a (7.44) szerinti $\dot w\,\Delta\theta_{HS}$ tag révén gyors fázistolást, sebesség- és áramlökést okozhat.

## 7.8. A továbbfejlesztett becslő tervezési követelményei

A 7.7. alfejezetben feltárt korlátokból (12-6. táblázat) négy tervezési követelmény adódik a 8. fejezetben kidolgozott architektúrára:

- **Teljes mátrixú HFI-előrejelzés (8.3. alfejezet):** A kis sebességű ágnak utólagos szögtábla helyett közvetlenül a kereszttelítődést és a 6. térbeli felharmonikust is tartalmazó differenciális induktivitásmátrixból kell előrejeleznie a jelöltszögek áramválaszát, a szögkorrekciót pedig explicit irány-érzékenységi kapuhoz kell kötnie.
- **Nyomatékzár melletti polaritásazonosítás (8.3.5. alfejezet):** Állóhelyzeti induláskor a tengelyirány meghatározása mellett a nyomaték engedélyezése előtt, zárolt nulla áramreferencia és rövid bipoláris gerjesztés mellett kell egyértelműsíteni a mágneses polaritást.
- **Fluxustérképes SMO és normatartó integrálás (8.4. alfejezet):** A nagy sebességű ágnak a 6.2. alfejezetben azonosított eredő ellenálláshoz igazított modell-ellenállást ($R_s=8{,}0\ \text{m}\Omega$) és a holtidő-korrigált feszültséget kell használnia, a megfigyelt feszültséget pedig implicit diszkretizálással és normatartó integrálással kell az induktív és forgási tagot egyaránt tartalmazó fluxustérképes modellhez illesztenie.
- **Minőségkapuzott átváltás és előtöltés (8.5. alfejezet):** Az átváltást pusztán időzítő helyett minőségkapuzott állapotgépnek, konvergált inaktív ági előtöltésnek és átadási vivőkioltásnak kell vezérelnie, hogy az ágváltás tranziens szögugrás nélkül menjen végbe.

A kiinduló változatok tehát nem bizonyultak feleslegesnek: a rajtuk szerzett tapasztalatok alapozták meg a 8. fejezet teljes fluxustérképes megoldásait (12.3. függelék, 12-4–12-6. táblázat). A kiinduló becslő MIL-hibaelemzését a 9.5., a továbbfejlesztett becslő szimulációs vizsgálatát és részleges összevetését a 9.6., a próbapadi validációt pedig a 10. fejezet mutatja be.

## Irodalomjegyzék

* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998.
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki és S. Okuma: „An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”. *IEEE Transactions on Industrial Electronics*, 50(2), 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns és S.-K. Sul: „Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”. *IEEE Transactions on Industry Applications*, 41(1), 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant: „Sliding order and sliding accuracy in sliding mode control”. *International Journal of Control*, 58(6), 1247–1263, 1993.
* **[[78]](https://doi.org/10.1109/41.824128)** L. Harnefors és H.-P. Nee: „A general algorithm for speed and position estimation of AC motors”. *IEEE Transactions on Industrial Electronics*, 47(1), 77–83, 2000, doi: [10.1109/41.824128](https://doi.org/10.1109/41.824128).
* **[[90]](https://doi.org/10.1109/TPEL.2020.3048922)** A. Varatharajan, G. Pellegrino, E. Armando és M. Hinkkanen: „Sensorless Synchronous Motor Drives: A Review of Flux Observer-Based Position Estimation Schemes Using the Projection Vector Framework”. *IEEE Transactions on Power Electronics*, 36(7), 8171–8180, 2021.
* **[[91]](https://doi.org/10.3390/en16031326)** V. Teymoori, M. Kamper, R.-J. Wang és R. Kennel: „Sensorless Control of Dual Three-Phase Permanent Magnet Synchronous Machines—A Review”. *Energies*, 16(3), 1326, 2023.
* **[[92]](https://doi.org/10.1109/TEC.2021.3093361)** B. Shuang, Z. Q. Zhu és X. Wu: „Improved Cross-coupling Effect Compensation Method for Sensorless Control of IPMSM With High Frequency Voltage Injection”. *IEEE Transactions on Energy Conversion*, 37(1), 347–358, 2022.
* **[[93]](https://doi.org/10.1109/TPEL.2024.3380261)** Y. Hu, W. Hua, M. Hu és Y. Wang: „Current Ripple Sampling Based Angle Error Compensation for High-Speed Permanent Magnet Synchronous Motor Sensorless Control Considering Inductance Saturation”. *IEEE Transactions on Power Electronics*, 39(7), 8497–8505, 2024.
* **[[94]](https://doi.org/10.1109/ACCESS.2021.3136917)** I. Szalay, D. Fodor, K. Enisz és H. Medve: „Saliency Model Extension for Sensorless Initial Position and Polarity Detection of Permanent Magnet Synchronous Motors”. *IEEE Access*, 9, 168292–168314, 2021.
* **[[95]](https://doi.org/10.1109/TTE.2021.3131860)** C. Wang, L. Gou, S. Dong, M. Zhou és X. You: „Sensorless Control of IPMSM Based on Super-Twisting Sliding Mode Observer With CVGI Considering Flying Start”. *IEEE Transactions on Transportation Electrification*, 8(2), 2106–2117, 2022.
* **[[96]](https://doi.org/10.1109/TPEL.2022.3151769)** X. Wu, T. Wu, S. Huang, W. Pan, M. Lyu, Y. He és H. Cui: „Hybrid Position Estimation Strategy With a Smooth Transition for IPMSM Sensorless Drives in the Wide Speed Range”. *IEEE Transactions on Power Electronics*, 37(7), 7916–7927, 2022.
* **[[100]](https://doi.org/10.1109/TIE.2019.2921289)** Y. Wang, Y. Xu és J. Zou: „ILC-Based Voltage Compensation Method for PMSM Sensorless Control Considering Inverter Nonlinearity and Sampling Current DC Bias”. *IEEE Transactions on Industrial Electronics*, 67(7), 5980–5989, 2020, doi: [10.1109/TIE.2019.2921289](https://doi.org/10.1109/TIE.2019.2921289).
* **[[113]](https://doi.org/10.1109/TIE.2024.3423441)** C. Wu, C. Wu, L. Zheng és Z. Dai: „A General Phase-Locked Loop to Enhance Sensorless Control of PMSM Based on Back Electromotive Force”. *IEEE Transactions on Industrial Electronics*, 72(3), 2285–2296, 2025.
* **[[114]](https://doi.org/10.1109/TIE.2007.895136)** M. Rashed, P. F. A. MacConnell, A. F. Stronach és P. Acarnley: „Sensorless Indirect-Rotor-Field-Orientation Speed Control of a Permanent-Magnet Synchronous Motor With Stator-Resistance Estimation”. *IEEE Transactions on Industrial Electronics*, 54(3), 1664–1675, 2007.
* **[[115]](https://doi.org/10.1109/TIA.2013.2293000)** J. M. Liu és Z. Q. Zhu: „Novel Sensorless Control Strategy With Injection of High-Frequency Pulsating Carrier Signal Into Stationary Reference Frame”. *IEEE Transactions on Industry Applications*, 50(4), 2574–2583, 2014, doi: [10.1109/TIA.2013.2293000](https://doi.org/10.1109/TIA.2013.2293000).
* **[[116]](https://doi.org/10.1109/ICECET58911.2023.10389590)** V. Tymoori, M. J. Kamper, R.-J. Wang és G. Garner: „Comparison of Sensorless Control Methods of PMSM Ship Propulsion Drives”. *2023 International Conference on Electrical, Computer and Energy Technologies (ICECET)*, 1–6, 2023, doi: [10.1109/ICECET58911.2023.10389590](https://doi.org/10.1109/ICECET58911.2023.10389590).
* **[[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927)** B. Bendjedia és S. Chouireb: „Comparative Study Between Sensorless Vector Control of PMSM Drives based on MRAS, SMO and EKF Observers”. *2023 International Conference on Advances in Electronics, Control and Communication Systems (ICAECCS)*, 1–6, 2023, doi: [10.1109/ICAECCS56710.2023.10104927](https://doi.org/10.1109/ICAECCS56710.2023.10104927).
* **[[118]](https://doi.org/10.3390/en12071225)** S. Chen, X. Zhang, X. Wu, G. Tan és X. Chen: „Sensorless Control for IPMSM Based on Adaptive Super-Twisting Sliding-Mode Observer and Improved Phase-Locked Loop”. *Energies*, 12(7), 1225, 2019, doi: [10.3390/en12071225](https://doi.org/10.3390/en12071225).
* **[[119]](https://doi.org/10.3390/en13246511)** D. Bao, H. Wu, R. Wang, F. Zhao és X. Pan: „Full-Order Sliding Mode Observer Based on Synchronous Frequency Tracking Filter for High-Speed Interior PMSM Sensorless Drives”. *Energies*, 13(24), 6511, 2020, doi: [10.3390/en13246511](https://doi.org/10.3390/en13246511).
* **[[120]](https://doi.org/10.1109/ISIE45552.2021.9576246)** W. Li, M. Wu, X. Huang és Z. Li: „Improved High Frequency Signal Injection Method Based on Fundamental Current Extraction for Permanent Magnetic Synchronous Motors”. *2021 IEEE 30th International Symposium on Industrial Electronics (ISIE)*, 1–6, 2021, doi: [10.1109/ISIE45552.2021.9576246](https://doi.org/10.1109/ISIE45552.2021.9576246).
