# 7. A kiinduló szenzor nélküli helyzetbecslő és korlátai

A kiinduló algoritmus kis sebességen nagyfrekvenciás injektálást (HFI), nagyobb sebességen indukált feszültségre épülő csúszómód megfigyelőt (SMO) használ. A két ág közös rotorhelyzetet szolgáltat a mezőorientált szabályozás (FOC) számára. A fejezet célja e szerkezet feltevéseinek és korlátainak meghatározása, nem a módszercsaládok általános rangsorolása. Az új architektúrát a 8. fejezet, a szimulációs és kísérleti értékelést a 9–10. fejezet tárgyalja.

## 7.1. Szenzor nélküli helyzetbecslési stratégiák szakirodalmi áttekintése

Álló helyzetben a forgási indukált feszültség eltűnik, ezért az arra támaszkodó megfigyelő önmagában nem biztosít helyzetinformációt. A HFI a differenciális induktivitás irányfüggését használja, és mozgás nélkül is gerjeszthető választ hoz létre [[20]](https://doi.org/10.1109/28.703973), [[81]](https://doi.org/10.1109/TIA.2003.813734). Ennek ára a járulékos áramhullámosság, zaj és feszültségigény [[80]](https://doi.org/10.1109/TPEL.2016.2569418). Az újabb áttekintések a szenzor nélküli eljárásokat a kis sebességű, szaliencián alapuló és a nagy sebességű, modellalapú ágra osztják, a kettős háromfázisú állandómágneses gépekre összpontosítva [[91]](https://doi.org/10.3390/en16031326), az alapharmonikus gerjesztésen alapuló fluxusmegfigyelős sémák stabilitási tartományait pedig közös, a mágneses nemlinearitást is tartalmazó vetítővektoros keretben elemzik [[90]](https://doi.org/10.1109/TPEL.2020.3048922). A keresztcsatolás és a telítődés okozta szöghibára előzetesen mért keresztcsatolási hibákon alapuló szögkompenzációt [[92]](https://doi.org/10.1109/TEC.2021.3093361), nagy terhelésnél áramhullámosság-mintavételezésen alapuló becslést és kompenzációt [[93]](https://doi.org/10.1109/TPEL.2024.3380261) javasoltak. Az indukált feszültség becslése érzékeny a feszültségmodellre és az időzítésre.

A szaliens, beágyazott mágneses szinkronmotor (IPMSM) kiterjesztett indukált feszültségmodellje az induktivitások különbségét is figyelembe veszi [[22]](https://doi.org/10.1109/TIE.2003.809391). Az áramhiba visszacsatolása megvalósítható lineáris megfigyelővel [[82]](https://doi.org/10.1109/TME.1964.4323124), adaptív rendszerrel [[83]](https://doi.org/10.1109/ISCID.2017.17), Kálmán-szűrővel [[74]](https://doi.org/10.1109/41.744410) vagy csúszómód-korrekcióval [[75]](https://doi.org/10.1109/41.184818). A Super-Twisting szerkezet a kapcsoló jellegű korrekció rezgését mérsékelheti [[76]](https://doi.org/10.1080/00207179308923053), de ideális konvergenciatulajdonságai nem vihetők át automatikusan szűrt, diszkrét megvalósításra. A rezgés és a pontosság között korlátozott szabályozási frekvencián kompromisszum áll fenn, amelyet egy újabb megoldás komplex vektoros általánosított integrátorral kezel, a repülőindítást is lehetővé téve [[95]](https://doi.org/10.1109/TTE.2021.3131860).

A 7-1. táblázat a módszercsaládokat, alkalmazási tartományukat és korlátaikat foglalja össze, a dolgozat eljárását is beleértve.

**7-1. táblázat: A szenzor nélküli módszercsaládok összevetése.**

| Módszercsalád | Lényeg | Tipikus alkalmazási tartomány | Korlát | Legfontosabb hivatkozások |
|:---|:---|:---|:---|:---|
| Skaláris HFI (pulzáló, forgó, négyszöghullámú) | A differenciális induktivitás irányfüggése az injektált jel áramválaszából | Álló helyzet, kis sebesség | Zaj, áramhullámosság, telítődési és keresztcsatolási szöghiba, polaritás-kétértelműség | [[20]](https://doi.org/10.1109/28.703973), [[81]](https://doi.org/10.1109/TIA.2003.813734), [[72]](https://doi.org/10.1109/IAS.1996.557028), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[80]](https://doi.org/10.1109/TPEL.2016.2569418), [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361), [[93]](https://doi.org/10.1109/TPEL.2024.3380261), [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917) |
| Irány-normalizált, teljes fluxustérképes HFI (a dolgozat eljárása) | Mért induktivitásmátrixból számított jelöltválaszok összevetése a mért áramválasszal | Álló helyzet, kis sebesség, terhelt IPMSM | Pontos, mért mágneses modellt igényel | [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361), [[93]](https://doi.org/10.1109/TPEL.2024.3380261), [[63]](https://doi.org/10.1109/TIA.2013.2258876), [[65]](https://doi.org/10.1109/TII.2017.2722470), [[98]](https://doi.org/10.1109/TPEL.2021.3084558) |
| Indukált feszültség / csúszómód megfigyelő (Super-Twisting) | Kiterjesztett indukált feszültségmodell, áramhiba-visszacsatolás csúszómódú korrekcióval | Közepes és nagy sebesség | Kis indukált feszültség kis fordulaton, rezgés és pontosság kompromisszuma, inverter- és ellenállás-érzékenység | [[22]](https://doi.org/10.1109/TIE.2003.809391), [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179), [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[89]](https://doi.org/10.1109/ICEMS59686.2023.10345366), [[95]](https://doi.org/10.1109/TTE.2021.3131860), [[100]](https://doi.org/10.1109/TIE.2019.2921289) |
| Hibrid átváltás | A két ág összehangolása hiszterézissel vagy sima átmenettel, polaritás és előszinkronizálás | Teljes sebességtartomány | Állapotátadás, a két szög összhangja, átváltási tranziens | [[79]](https://doi.org/10.1109/TIE.2006.870867), [[86]](https://doi.org/10.3390/electronics11223747), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769), [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917) |
| Fluxustérkép-alapú (áramfüggő) modell | A fluxus és a differenciális induktivitás táblázatos, áramfüggő leírása a becslőkben és a szabályozásban | Mindkét becslőág, nagy terhelés | A táblák mérése és érvényessége, hőmérséklet- és inverterhiba-érzékenység | [[39]](https://doi.org/10.1109/TIA.2003.816538), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[53]](https://doi.org/10.1109/ISIE.2010.5637031), [[98]](https://doi.org/10.1109/TPEL.2021.3084558) |
| Önazonosítás (önhangolás) | Fluxustérkép, ellenállás és inverterhiba azonosítása a hajtáson, külön mérőpad nélkül | Üzembe helyezés, üzem közbeni adaptáció | Gerjesztési és mozgásfeltétel (szabad vagy rögzített tengely), hőmérséklet | [[60]](https://doi.org/10.1109/TPEL.2018.2856589), [[63]](https://doi.org/10.1109/TIA.2013.2258876), [[64]](https://doi.org/10.1109/TEC.2017.2704114), [[65]](https://doi.org/10.1109/TII.2017.2722470), [[97]](https://doi.org/10.1109/TIA.2022.3151039), [[99]](https://doi.org/10.1109/TEC.2023.3263353) |
| Inverter-nemlinearitás kompenzálása | A holtidő és a kapcsolóeszköz-feszültségesés számítása vagy azonosítása | Minden ág, különösen kis fordulaton | Áram-előjel érzékenység, azonosítási igény | [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469), [[33]](https://doi.org/10.1109/TIA.2005.844411), [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[100]](https://doi.org/10.1109/TIE.2019.2921289), [[99]](https://doi.org/10.1109/TEC.2023.3263353) |

Áttekintő művek: [[70]](https://doi.org/10.1109/TIE.2006.870868), [[90]](https://doi.org/10.1109/TPEL.2020.3048922), [[91]](https://doi.org/10.3390/en16031326).

## 7.2. Módszerválasztás

Az elektromos szervokormány (EPS) állóhelyzeti nyomatékképzése, nagyobb sebességű gerjesztésmentes üzeme és $100\ \mu\text{s}$-os ciklusideje hibrid felépítést indokol. A bemeneteket a fázisáramok, a közbenső köri feszültség és a feszültségparancs adják, külön fázisfeszültség-mérés nélkül. A polaritás megállapítása külön követelmény: a szaliencia önmagában csak tengelyirányt határoz meg [[73]](https://doi.org/10.1109/TIA.2004.840978). Szalay és munkatársai másodrendű fluxus–áram függvényt tartalmazó motormodellt és nem modulált négyszöghullámú jelekre épülő kezdeti helyzet- és polaritásdetektálást javasoltak [[94]](https://doi.org/10.1109/ACCESS.2021.3136917).

**7-2. táblázat: A tárgyalt változatok alkalmazási feltételei.**

| Változat | Előny | Meghatározó korlát |
|:---|:---|:---|
| Pulzáló szinuszos HFI | Állóhelyzeti szalienciajel | Demodulációs szűrés és terhelésfüggő korrekció |
| Négyszöghullámú HFI | Közvetlen mintakülönbségből képzett jel | Pontos időzítés, polaritás-kétértelműség |
| Super-Twisting SMO | Nagyobb sebességen külön gerjesztés nélkül működik | Kis indukált feszültség, modell- és hangolásfüggés |
| HFI–SMO hibrid | Egymást kiegészítő sebességtartományok | Állapotátadás és a két szög összhangja |

A 7-2. táblázat az áttekintett megoldások jellemzőit foglalja össze. Más polaritásdetektor, adaptáció vagy zajmodell módosíthatja azokat. A kiterjesztett és szigmapontos Kálmán-szűrők (EKF/UKF) teljesítménye a zajkovariancia hangolásától és az üzemi ponttól függ, ezeket a dolgozat nem hasonlítja össze mérési alapon. A pulzáló HFI-t és az akusztikus zajt a dolgozat nem vizsgálta. A négyszöghullámú injektálást csak a kiinduló megoldás alkalmazza. A választott, forgó HFI-t és implicit Super-Twisting SMO-t egyesítő becslő részleteit a 8. fejezet mutatja be. A választás nem futásidő- vagy zajmérésen alapul. A négyszöghullámú injektálás szűrőkésleltetés nélküli hibajelképzésére Yoon és munkatársai mutattak példát [[71]](https://doi.org/10.1109/TIA.2011.2126552). A teljes sebességtartományú hibrid eljárások egyik példája a szaliencián alapuló minimális feszültségvektoros injektálást és az indukált feszültségre épülő becslést sima átmenettel vegyíti, az inverter feszültséghibáját is ellensúlyozza, és a kezdeti polaritást is meghatározza [[96]](https://doi.org/10.1109/TPEL.2022.3151769).

## 7.3. A vizsgált kiinduló változat

A kiinduló megoldás a szerző korábbi, vállalati környezetben készült munkája, nem új eredmény. Becsült tengelyű négyszöghullámú gerjesztést, külön szögkorrekciókat és hiszterézises átváltást alkalmaz (blokkvázlatát és hívási sorrendjét a 12.7. függelék 12-27. ábrája mutatja). A dolgozat hozzájárulása az azonosított motoron végzett korláttanalízis (7.7. alfejezet) és a 8. fejezet új eljárása.

**7-3. táblázat: A kiinduló konfiguráció fő beállításai.**

| Rész | Beállítás |
|:---|:---|
| Gyors ciklus, HFI-hordozó | $100\ \mu\text{s}$, $(+,+,-,-)$ sorozat, $2{,}5\ \text{kHz}$ |
| HFI-amplitúdó | Vizsgált szimulációban $2\ \text{V}$, inicializáláskor $1{,}8\ \text{V}$ |
| HFI fáziszárt hurok (PLL) | $K_{P,H}=350\ \text{rad/s}$, $K_{I,H}=2\cdot10^5\ \text{rad/s}^2$ |
| SMO-modell | Munkapontfüggő $L_d^r,L_q^r$, $R_s^r=3{,}75\ \text{m}\Omega$ |
| SMO-korrekció | $K_1=10\ \text{V}/\sqrt{\text{A}}$, $K_2=10^4\ldots2\cdot10^5\ \text{V/s}$, $400\ldots4000\ \text{min}^{-1}$ között ütemezve |
| SMO-PLL | $K_{P,S}=502\ \text{rad/s}$, diszkrét $K_{I,S}^{d}=\omega_n^2T_s=6{,}3$ hívásonként ($K_{I,S}\approx6{,}3\cdot10^4\ \text{rad/s}^2$, $\omega_n\approx251\ \text{rad/s}$, $\zeta\approx1{,}0$) |
| Átváltás | $350/450\ \text{min}^{-1}$ hiszterézis, $50$ ütemes, $5\ \text{ms}$ áttűnés |

A $K_1$ és $K_2$ paramétereket a diszkrét megvalósítás közvetlenül a (7.29) SI-mértékegységeiben ($T_s=100\ \mu\text{s}$ lépésközzel) alkalmazza. A 7-3. táblázat $R_s^r=3{,}75\ \text{m}\Omega$ megfigyelői ellenállása a 6. fejezet klímakamrás mérése előtti, párhuzamos ági névleges modellparaméter: a $6{,}43\ \text{m}\Omega$-os tekercsellenállás közel $58\%$-a, a $7{,}82\ \text{m}\Omega$-os teljes ohmos modellnek pedig mintegy a fele, ami terhelés alatt szisztematikus feszültségmodell-hibát okoz.

## 7.4. A kis sebességű HFI-ág

A becsült belső $\hat d$-tengelyre irányított feszültség két pozitív és két negatív ciklusból áll. A FOC számára használt szög a korrekció és a keverés miatt eltérhet a belső HFI-szögtől, ezért a gerjesztés irányát a két rendszer között transzformálni kell. Az injektálás idején az áramszabályozó feszültségkerete $1{,}5U_{\mathrm{inj}}$ értékkel csökken, mert az injektált és a szabályozói feszültséget ugyanaz a közbenső köri feszültség fedezi. A $2\ \text{V}$-os amplitúdó így $3\ \text{V}$ feszültségtartalékot (a $28\ \text{V}$ kb. $11\%$-át) foglal le az egyidejű $d$- és $q$-irányú moduláció telítésmentes kiszolgálására.

A rövid impulzusok áramlépése az (5.48) kisjelű közelítéséből, az (5.84) összefüggés szerint adódik. A mintákból a gerjesztésre jellemző növekményt a következő differencia emeli ki:

$$
\Delta\mathbf i_{\alpha\beta}
=\frac32\mathbf i_1-\mathbf i_0-\frac12\mathbf i_3.
\tag{7.14}
$$

A súlyok a konstans és lineárisan változó alapáramot kioltják, általános tranziensből azonban maradék maradhat. A válasz előjelét a ténylegesen ható feszültség és a mintavétel együtt határozza meg:

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx\kappa_HT_sU_{\mathrm{inj}}
\mathbf L_{\alpha\beta}^{-1}
\begin{bmatrix}\cos\hat\theta_H\\\sin\hat\theta_H\end{bmatrix},
\qquad
\kappa_H=\bar s_0-\frac12(\bar s_1+\bar s_2).
\tag{7.15}
$$

Az $\bar s_j$ az egyes mintaközök amplitúdóra normált átlagfeszültsége. Ideális $(+1,+1,-1)$ alkalmazásnál $\kappa_H=1$, egy teljes ütemmel késleltetett periodikus $(-1,+1,+1)$ esetben $-2$. Ez feltételes példa.

A diagonális, helyileg állandó induktivitásmátrix-modellben a $\tilde\theta_H=\theta_e-\hat\theta_H$ szöghiba kétszerese jelenik meg a becsült rendszerbe forgatott válaszban:

$$
\begin{aligned}
\Delta\mathbf i_{\hat d\hat q}
&\approx\kappa_HT_sU_{\mathrm{inj}}
\begin{bmatrix}
\Sigma_Y+\Delta_Y\cos(2\tilde\theta_H)\\
\Delta_Y\sin(2\tilde\theta_H)
\end{bmatrix},\\
\Sigma_Y&=\tfrac12(L_d^{-1}+L_q^{-1}),
\qquad
\Delta_Y=\tfrac12(L_d^{-1}-L_q^{-1}).
\end{aligned}
\tag{7.16}
$$

A keresztirányú válasz normált, negatív előjellel vett hibajele nemcsak a motor anizotrópiájától, hanem az alkalmazott feszültség időzítésétől is függ:

$$
\varepsilon_H=-\frac{\Delta i_{\hat q}}{\|\Delta\mathbf i_{\hat d\hat q}\|}
=\eta_H\frac{\Delta_Y\sin(2\tilde\theta_H)}
{\sqrt{\Sigma_Y^2+2\Sigma_Y\Delta_Y\cos(2\tilde\theta_H)+\Delta_Y^2}},
\qquad \eta_H=-\operatorname{sgn}(\kappa_H).
\tag{7.17}
$$

Az összefüggés $\kappa_H\ne0$ esetén értelmezett. A kétszeres szögfüggés a mágneses pólusirányt önmagában nem különbözteti meg. Kis szöghibára:

$$
\varepsilon_H\approx k_H\tilde\theta_H,
\qquad
k_H=\eta_H\left(1-\frac{L_d}{L_q}\right),
\qquad \eta_H=-\operatorname{sgn}(\kappa_H).
\tag{7.18}
$$

A normálás nem szünteti meg az időzítésből származó előjelhibát, és a hurokerősítés a munkaponttal változik. Zérus áramválasznál a normált detektor nem értelmezhető.

Szimmetrikus induktivitásmátrixnál a mágneses főtengely és a geometriai tengely eltérésének korrekciója:

$$
\varphi_\Delta=\frac12\operatorname{atan2}
(2L_{dq},L_{qq}-L_{dd}),
\qquad \psi_{\min}=-\varphi_\Delta\pmod\pi.
\tag{7.19}
$$

A kimenet $\hat\theta_{H,\mathrm{out}}=W(\hat\theta_H+\varphi_\Delta)$. A táblázatos korrekció nyílt hurkú, ezért pontatlansága maradó szöghibát okoz. A kezdeti polaritásteszt pozitív és negatív $d$-irányú impulzus csúcsáramát hasonlítja össze. A $20\ \text{ms}$ beállás, $4\ \text{ms}$ impulzus és $12\ \text{ms}$ várakozás mellett a konfigurált küszöb $c_P=0{,}05$, legfeljebb három ismétléssel. A teszt szükség esetén $\pi$ nagyságú korrekciót ad, folyamatos polaritásellenőrzést azonban nem biztosít.

## 7.5. A nagy sebességű SMO-ág

Az (5.48) állórészi feszültségegyenlet lineáris határesetében $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$ és a fluxus explicit szögderiváltja nulla. Ha az induktív tagból kiemeljük az $L_d\dot{\mathbf i}_{\alpha\beta}$ részt, a feszültségegyenlegben $-\omega_e(L_d-L_q)\mathbf J\mathbf i_{\alpha\beta}$ keresztcsatolás és a $q$ irányba eső $\omega_e[\Psi_{\mathrm{PM}}+(L_d-L_q)i_d]-(L_d-L_q)\dot i_q$ marad. A megfigyelő az utóbbi tag állórészi vektorát becsüli. Az áramderiváltra rendezve a keresztcsatolás előjele pozitív lesz. A kiinduló megfigyelő ennek redukált változatát alkalmazza:

$$
L_d^r\dot{\hat{\mathbf i}}_{\alpha\beta}
=\mathbf u_{\alpha\beta}^{*}
-R_s^r\hat{\mathbf i}_{\alpha\beta}
+\hat\omega_{e,\mathrm{in}}(L_d^r-L_q^r)\mathbf J\hat{\mathbf i}_{\alpha\beta}
-\hat{\mathbf e}_{\alpha\beta}.
\tag{7.27}
$$

A felső $r$ a megfigyelő modellparamétereit jelöli, $\hat\omega_{e,\mathrm{in}}$ a bemeneti sebesség, $\hat{\mathbf e}$ a $v_s$ szűrt értéke, vagyis a motor indukált feszültségének becslése, ezért negatív előjellel szerepel. Ez nem a teljes differenciális induktivitásmátrixszal felírt állórészi dinamika. Az $\mathbf s=\hat{\mathbf i}-\mathbf i$ hibából képzett ideális Super-Twisting korrekció komponensenként:

$$
v_s=K_1\sqrt{|s|}\operatorname{sgn}(s)+z,
\qquad \dot z=K_2\operatorname{sgn}(s).
\tag{7.29}
$$

A megvalósítás simított $\phi(s)=k_ss/(1+|k_ss|)$ kapcsolófüggvényt és feszültségszűrést alkalmaz. A simítás és a diszkretizálás módosítja az ideális algoritmus feltételeit.

A normált becsült feszültségvektorból a PLL kétszeres szögű detektora:

$$
\begin{aligned}
\varepsilon_S
&=-e_\alpha^ne_\beta^n\cos(2\hat\theta_{\mathrm{PLL}})
+\frac{(e_\alpha^n)^2-(e_\beta^n)^2}{2}
\sin(2\hat\theta_{\mathrm{PLL}})\\
&=\frac12\sin[2(\theta_e-\hat\theta_{\mathrm{PLL}})].
\end{aligned}
\tag{7.33}
$$

A második sor ideális, rotorhelyzethez igazodó indukált feszültség mellett érvényes. A detektor a vektor előjelváltására invariáns, ezért a helyes polaritást nem ellenőrzi függetlenül. A munkapontfüggő aktívfluxus-irányból számított, szűrt szögkorrekció a terhelésfüggő tengelyeltérést mérsékli, de nem javítja magát a redukált árammodellt.

## 7.6. Hiszterézises átváltás

A felső küszöb fölött az SMO, az alsó alatt a HFI kerül előtérbe. A két küszöb között az állapot megmarad. A súly időalapúan változik, $w=1$ a HFI-, $w=0$ az SMO-kimenetet jelenti:

$$
\Delta\theta_{HS}=W_\pi
(\hat\theta_{H,\mathrm{out}}-\hat\theta_S),
\qquad
\hat\theta_M=W
(\hat\theta_S+w\Delta\theta_{HS}).
\tag{7.38}
$$

A gerjesztési amplitúdó is a HFI-súllyal csökken. HFI-ről SMO-ra váltáskor a szög, a sebességállapot és az árammegfigyelő inicializálása:

$$
\begin{aligned}
\hat\theta_{\mathrm{PLL},0}&=\hat\theta_{S,0}
=\hat\theta_{H,\mathrm{out}},
\qquad \xi_{\omega,S,0}=\xi_{\omega,H},\qquad
\hat{\mathbf i}_{S,0}=\mathbf i_{\alpha\beta},\\
\hat{\mathbf e}_{S,0}=\mathbf z_{S,0}
&=\hat\omega_H(\lambda_d-L_q^ci_d)
\begin{bmatrix}-\sin\hat\theta_{H,\mathrm{out}}\\
\cos\hat\theta_{H,\mathrm{out}}\end{bmatrix}.
\end{aligned}
\tag{7.41}
$$

Itt $\xi_{\omega,H}$ a HFI-PLL, $\xi_{\omega,S}$ az SMO-PLL integrátorállapota, $L_q^c$ pedig a korrekcióban használt táblázatos induktivitás. Az ellenkező irányú váltáskor a HFI belső szögéből a kimeneti korrekciót vissza kell vonni:

$$
\hat\theta_{H,0}
=W(\hat\theta_S-\varphi_\Delta),
\qquad
\hat\theta_{H,\mathrm{out},0}=\hat\theta_S,
\qquad
\xi_{\omega,H,0}=\hat\omega_{H,0}=\xi_{\omega,S}.
\tag{7.42}
$$

A visszatérő ág így az SMO-tól örökölt polaritással indul, nem új, független polaritásvizsgálattal. Az inaktív ág szöge a közös szöghöz közelít:

$$
\hat\theta_{\text{inaktív}}^{+}
=W
\left[\hat\theta_{\text{inaktív}}
+0{,}1W_\pi
(\hat\theta_M-\hat\theta_{\text{inaktív}})\right].
\tag{7.43}
$$

A $0{,}1$ együttható hívásonkénti, dimenziótlan simító tényező. A folytonos, helyileg kicsomagolt szög deriváltjában a súlyváltozás további tagot okoz:

$$
\dot{\hat\theta}_M
=w\dot{\hat\theta}_{H,\mathrm{out}}
+(1-w)\dot{\hat\theta}_S
+\dot w\,\Delta\theta_{HS}.
\tag{7.44}
$$

A szögek keverése ezért nem egyenértékű a két sebesség egyszerű súlyozásával. A maradó ágkülönbség gyors áttűnéskor sebességtranzienst kelthet.

## 7.7. Az azonosított motoron kimutatható korlátok

A 6. fejezet referencia-bejárásának négy differenciális induktivitásmátrix-eleme $196$ közös ponton értelmezhető. A diagonális modell $k_{\mathrm{diag}}=1-L_{dd}/L_{qq}$ meredeksége közülük $70$ ponton negatív. A kereszttag nélküli detektor stabil tengelye így nem marad azonos a teljes munkaponttartományban.

![7-1. ábra: A diagonális szaliencia-modell feltételei](<../abrak/figures/chapter7/fig_7_6_tensor_assumptions.png>)

*7-1. ábra: A referencia-bejárás szimmetrizált induktivitásmátrixának anizotrópiája, legkisebb induktivitású főtengelye és zérus $d$ áramú metszete. A szögpanelen a közel izotróp pontok kimaradnak. Az ábra numerikus modellvizsgálat, nem a korrigált HFI mért szöghibája.*

A 7-1. ábra az $\mathbf L_{dq,\mathrm{sym}}=(\mathbf L_{dq}+\mathbf L_{dq}^T)/2$ szimmetrikus részt használja. A relatív anizotrópia $\rho_L=(L_{\max}-L_{\min})/(L_{\max}+L_{\min})$. A $\rho_L\ge0{,}02$ feltételt teljesítő $192$ pont közül $134$ esetben a főtengely elfordulása meghaladja a $20^\circ$-ot.

Az $i_d=0$, $i_q=140\ \text{A}$ pontban a II. sorozat referencia-bejárása alapján $L_{dd}=50{,}22\ \mu\text{H}$ és $L_{qq}=50{,}34\ \mu\text{H}$, a szimmetrizált kereszttag pedig $-18{,}37\ \mu\text{H}$. A teljes induktivitásmátrix anizotrópiája így közel $0{,}365$, a legkisebb induktivitású főtengely elfordulása pedig $+44{,}9^\circ$. A közel azonos diagonális elemek tehát nem bizonyítanak izotróp választ. A 8.1.2. alfejezet beágyazott táblái az I. mérési sorozat $-1000\ \text{min}^{-1}$-es bejárásából készültek $i_q$-szimmetrizálással és természetes szomszédos interpolációval: ebben hét perempontpár a pozitív $+i_q$ oldali értéket vette át, az $(i_d=0,i_q=\pm160\ \text{A})$ kiugró pontpárt pedig a négy közvetlen szomszéd számtani közepe ($\lambda_d=10{,}1293\ \text{mWb}$, $\lambda_q=\pm11{,}3580\ \text{mWb}$) pótolta, ami az $i_q=140\ \text{A}$ pont középponti differenciájában $94{,}05\ \mu\text{H}$ nyomot és kb. $1772\ \mu\text{H}^2$ determinánst ad (a 18 bejárás nyoma ebben a pontban $93{,}1\ldots105{,}5\ \mu\text{H}$).

Ezek kvázistatikus fluxusderiváltból kapott modelljellemzők. A megvalósításban a HFI és az összegzés ciklusonként egyszer, az SMO kétszer frissült, ezért egyértelmű mintatulajdonlás, dokumentált feszültség–áram időbélyegzés és ciklusonként pontos állapotfrissítés szükséges. Az SMO redukált áramszerkezete és polaritásvak detektora más munkapontban hasonlóan korlátozó lehet. A hiszterézis a kapcsolgatást csökkenti, de önmagában nem jelzi egyik ág helyzetinformációjának megbízhatóságát.

## 7.8. Követelmények a továbbfejlesztett becslővel szemben

A feltárt fizikai és végrehajtási korlátokból (12-4. táblázat) négy tervezési követelmény adódik:

- A motorleírás kövesse az induktivitás és a forgási fluxus munkapontfüggését. A kis sebességű ágban a kereszttelítődés és a szögfüggő felharmonikusok is befolyásolják a mért áramválaszt.
- A becslő akkor korrigálja a szöget, amikor a mérhető válasz kellően érzékeny a rotor helyzetére. Állóhelyzeti induláskor a tengely meghatározása mellett a mágneses polaritást is azonosítani kell a nyomaték engedélyezése előtt.
- A nagy sebességű ág a megfigyelt feszültséget az induktív és a forgási tagot egyaránt tartalmazó modellhez viszonyítsa. Az időzítés és az integrálás a teljes vizsgált fordulatszám-tartományban őrizze meg a becslés pontosságát.
- Átváltáskor a szög és a sebesség maradjon folytonos, a két tekercsrendszer pedig azonos ciklushoz tartozó becslést használjon.

A 8. fejezet e követelményekhez rendeli a tervezési megoldásokat. A 9. és a 10. fejezet rendre szimulációban és próbapadon vizsgálja a működést.

## Irodalomjegyzék

* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998.
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki és S. Okuma: „An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”. *IEEE Transactions on Industrial Electronics*, 50(2), 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns és S.-K. Sul: „Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”. *IEEE Transactions on Industry Applications*, 41(1), 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant: „Sliding order and sliding accuracy in sliding mode control”. *International Journal of Control*, 58(6), 1247–1263, 1993.
* **[[90]](https://doi.org/10.1109/TPEL.2020.3048922)** A. Varatharajan, G. Pellegrino, E. Armando és M. Hinkkanen: „Sensorless Synchronous Motor Drives: A Review of Flux Observer-Based Position Estimation Schemes Using the Projection Vector Framework”. *IEEE Transactions on Power Electronics*, 36(7), 8171–8180, 2021.
* **[[91]](https://doi.org/10.3390/en16031326)** V. Teymoori, M. Kamper, R.-J. Wang és R. Kennel: „Sensorless Control of Dual Three-Phase Permanent Magnet Synchronous Machines—A Review”. *Energies*, 16(3), 1326, 2023.
* **[[92]](https://doi.org/10.1109/TEC.2021.3093361)** B. Shuang, Z. Q. Zhu és X. Wu: „Improved Cross-coupling Effect Compensation Method for Sensorless Control of IPMSM With High Frequency Voltage Injection”. *IEEE Transactions on Energy Conversion*, 37(1), 347–358, 2022.
* **[[93]](https://doi.org/10.1109/TPEL.2024.3380261)** Y. Hu, W. Hua, M. Hu és Y. Wang: „Current Ripple Sampling Based Angle Error Compensation for High-Speed Permanent Magnet Synchronous Motor Sensorless Control Considering Inductance Saturation”. *IEEE Transactions on Power Electronics*, 39(7), 8497–8505, 2024.
* **[[94]](https://doi.org/10.1109/ACCESS.2021.3136917)** I. Szalay, D. Fodor, K. Enisz és H. Medve: „Saliency Model Extension for Sensorless Initial Position and Polarity Detection of Permanent Magnet Synchronous Motors”. *IEEE Access*, 9, 168292–168314, 2021.
* **[[95]](https://doi.org/10.1109/TTE.2021.3131860)** C. Wang, L. Gou, S. Dong, M. Zhou és X. You: „Sensorless Control of IPMSM Based on Super-Twisting Sliding Mode Observer With CVGI Considering Flying Start”. *IEEE Transactions on Transportation Electrification*, 8(2), 2106–2117, 2022.
* **[[96]](https://doi.org/10.1109/TPEL.2022.3151769)** X. Wu, T. Wu, S. Huang, W. Pan, M. Lyu, Y. He és H. Cui: „Hybrid Position Estimation Strategy With a Smooth Transition for IPMSM Sensorless Drives in the Wide Speed Range”. *IEEE Transactions on Power Electronics*, 37(7), 7916–7927, 2022.
