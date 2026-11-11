# 6. Automatikus motorparaméter- és fluxusazonosítás

A kezdeti szenzor nélküli helyzetbecslési kísérletek (7. fejezet) egyik legfőbb korlátja a pontos motorparaméterek hiánya volt: az adatlapi, kisáramú állandók nem írták le a szervokormány-motor nagyáramú mágneses telítődését és kereszttelítődését. Az automatikus azonosítás kidolgozásának elsődleges célja ezért egy olyan kísérleti adatbázis létrehozása volt, amelyre a pontos feszültség-előrecsatolású mezőorientált szabályozás (5.2.3. alfejezet) és a továbbfejlesztett szenzor nélküli helyzetbecslő (8. fejezet) közös paramétertáblaként épülhet.

## 6.1. Mérési elv és feltételek

Az 5.1.3. alfejezetben bevezetett motorleírásban a forgórészhez kötött fluxuskapcsolódás a szögátlagolt alapfelületből és a $\mathcal H=\{2,4,6\}$ rendű térbeli felharmonikusokból épül fel:

$$
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[
\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)
\right],
\qquad \mathcal H=\{2,4,6\},
\tag{6.1}
$$

amelyből a kisjelű áramválaszt meghatározó differenciális induktivitásmátrix a fluxustérkép áram szerinti Jacobi-mátrixaként adódik:

$$
\mathbf L_{dq}
=\left.\frac{\partial\boldsymbol\lambda_{dq}}
{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{6.2}
$$

Egy adott $(i_d,i_q)$ munkapontban tehát két átlagfluxus-komponenst ($\bar\lambda_d,\bar\lambda_q$) és rendenként négy (összesen tizenkét) felharmonikus Fourier-együtthatót kell kísérletileg meghatározni. Mivel a (6.1) fluxus a kapocsfeszültségből az (5.26) állórészi feszültségegyenlet szerint az ohmos feszültségesés levonásával és a maradék feszültség integrálásával állítható elő, az azonosítás három egymásra épülő lépésből áll: először klímakamrás mérés határozza meg a fázisellenállást és annak hőmérsékletfüggését, majd külső hajtással forgatott motor üresjárási feszültségéből ellenőrizhető a zérus áramú $\Psi_{\mathrm{PM}}$ alapfluxus (6.2. alfejezet), végül fordulatszámot tartó próbapadon történik a terhelésfüggő átlagos és harmonikus fluxustáblák azonosítása (6.3–6.4. alfejezet).

A fluxustérképes kísérleti módszerekben a munkapont-előállítás és a kiértékelés feszültségmodellje egyaránt meghatározó [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Az állórész-ellenállás bizonytalansága és az inverter nemlinearitása közvetlenül torzítja a visszaszámított fluxust [[65]](https://doi.org/10.1109/TII.2017.2722470), ezért az IPMSM-azonosítási eljárások a telítődés és a térbeli felharmonikusok mellett az inverter feszültséghibáját is kompenzálják [[98]](https://doi.org/10.1109/TPEL.2021.3084558), vagy a géppel együtt azonosítják [[99]](https://doi.org/10.1109/TEC.2023.3263353). Szabadon forgó tengelynél a térkép gyorsítási–fékezési sorozattal is felvehető [[64]](https://doi.org/10.1109/TEC.2017.2704114), [[97]](https://doi.org/10.1109/TIA.2022.3151039), próbapadon azonban a külső terhelőgéppel állandó fordulatszámon tartott mérés [[63]](https://doi.org/10.1109/TIA.2013.2258876) lehetővé teszi az egyes $(i_d^*,i_q^*)$ rácspontok stacionárius kiértékelését.

A dolgozatban alkalmazott automatikus eljárás mérési elrendezése az állandó fordulatszámú módszerhez [[63]](https://doi.org/10.1109/TIA.2013.2258876) áll közel, a munkapont beállítása azonban fordított (inverz) elven működik. Zárt hurkú PI-áramszabályozó helyett közvetlenül a keresett fluxustábla aktuális becsléséből ($\hat{\boldsymbol\lambda}_{dq}$) áll elő az előrecsatolt feszültségparancs: ha a becsült fluxus még pontatlan, a motorban kialakuló $\mathbf i_{dq}$ áram eltér az előírt $\mathbf i_{dq}^*$ céláramtól. Az algoritmus ebből az $\mathbf e_I=\mathbf i_{dq}^*-\mathbf i_{dq}$ áramhibából módosítja iteratívan az átlagos fluxusbecslést (majd a periodikus áramhibából a felharmonikus együtthatókat) mindaddig, amíg a tisztán előrecsatolt feszültségparancs létre nem hozza a kívánt árammunkapontot.

A tárolórács az egyik háromfázisú tekercsrendszer amplitúdóinvariáns $dq$ koordinátáiban $18\times27$ ($486$) rácspontból áll ($i_d=-260\ldots80\ \text{A}$ és $i_q=-260\ldots260\ \text{A}$, $20\ \text{A}$ lépésközzel), amelyből az áramkorláton belülre eső üzemi tartomány $246$ mért munkapontot tartalmaz. Minden kijelölt rácspontban áramrámpa, állandósult beállás, átlagfluxus-korrekció, majd a $(0\ \text{A},0\ \text{A})$ zérus áramú pont kivételével a térbeli felharmonikusok azonosítása fut le, nagy áramoknál közbeiktatott hűtési szakaszokkal. A $T_s=100\ \mu\text{s}$-os mintavételi periódus és $1000\ \text{min}^{-1}$ fordulatszám ($p=4$) mellett a három villamos periódust átfogó harmonikus kiértékelési ablak hossza $45\ \text{ms}$ ($450$ minta).

## 6.2. Ellenállás és permanensmágneses alapfluxus

**Klímakamrás ellenállásmérés és hőmérsékletfüggés.**

Mivel a vizsgált motor fázisellenállása mindössze néhány milliohm, a mérővezetékek és a csatlakozások átmeneti ellenállásának kiküszöbölése négyvezetékes (Kelvin) elrendezést igényel, amelyhez Gossen Metrawatt METRAHIT IM XTRA milliohmos műszer szolgált ($200\ \text{mA}$ mérőáram, $30\ \text{m}\Omega$-os méréshatár, 6-1. ábra) [[60]](https://doi.org/10.1109/TPEL.2018.2856589). A klímakamrás vizsgálat két motor mindkét háromfázisú tekercsrendszerén, azaz hőmérsékletenként összesen $12$ fázison, teljes termikus beállás után rögzítette a kivezetések közötti vonali ellenállásokat $-40\,{}^\circ\text{C}$, $22\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ hőmérsékleten. Mivel a tekercsrendszerek csillagpontja kívülről nem hozzáférhető, a mért $R_{AB}=R_A+R_B$, $R_{BC}=R_B+R_C$ és $R_{CA}=R_C+R_A$ vonali értékekből az egyes fázisellenállások $R_A=(R_{AB}+R_{CA}-R_{BC})/2$ alakban, a három fázis átlaga pedig $\bar R_s=(R_{AB}+R_{BC}+R_{CA})/6$ szerint számítható [[15]](https://doi.org/10.1002/9781118524336).

![6-1. ábra: A vonali ellenállás négyvezetékes mérésének sematikus elrendezése](<../abrak/figures/chapter6/fig_6_1_kelvin_measurement_schematic.png>)

*6-1. ábra: A vonali ellenállás négyvezetékes (Kelvin) mérésének sematikus elrendezése.*

**6-1. táblázat: A klímakamrás mérés összevont fázisellenállásai és szórása.**

| Hőmérséklet | Fázisértékek száma | Átlag | Szórás (12 fázisérték) |
|:---:|:---:|:---:|:---:|
| $-40\,{}^\circ\text{C}$ | 12 | $4{,}966\ \text{m}\Omega$ | $0{,}072\ \text{m}\Omega$ |
| $22\,{}^\circ\text{C}$ | 12 | $6{,}467\ \text{m}\Omega$ | $0{,}045\ \text{m}\Omega$ |
| $85\,{}^\circ\text{C}$ | 12 | $7{,}799\ \text{m}\Omega$ | $0{,}075\ \text{m}\Omega$ |

A 6-1. táblázat három hőmérsékleti pontjára illesztett lineáris modell alapján a motor fázisellenállása a szoftverben ($R^2=0{,}9985$, 6-2. ábra):

$$
R_s(T)=R_{s,22}+\beta_s(T-22\,{}^\circ\text{C}),
\qquad
R_{s,22}=6{,}43\ \text{m}\Omega,
\qquad
\beta_s=22{,}4\ \mu\Omega/\text{K}.
\tag{6.5}
$$

A fázisellenállás $-40\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ között mintegy $57\%$-kal nő, ezért az állandó szobahőmérsékleti ellenállással számoló feszültségmodell a teljes üzemi hőmérséklet-tartományban nem elegendő.

![6-2. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből](<../abrak/figures/chapter6/fig_6_resistance_temperature.png>)

*6-2. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből. A pontok hőmérsékletenként 12 fázisérték átlagát, a hibasávok ezek mintaszórását jelölik. Az egyenes a három hőmérsékleti átlagra illesztett modell.*

A próbapadi azonosítás és a szabályozás során az inverter kapocsfeszültsége és a motor belső indukált feszültsége között a tekercsellenálláson ($R_s$) túl a kábelcsatlakozások ($R_{\mathrm{csatl}}=0{,}60\ \text{m}\Omega$, $0{,}78\ \mu\Omega/\text{K}$) és a félvezető-híd ($R_{\mathrm{FET}}=0{,}80\ \text{m}\Omega$, $3{,}0\ \mu\Omega/\text{K}$) vezetési ellenállása is feszültségesést okoz. A feszültségmodell ezért a három tag hőmérsékletfüggő összegét, az $R_\Sigma(T)=R_s(T)+R_{\mathrm{csatl}}(T)+R_{\mathrm{FET}}(T)$ eredő ellenállást használja (a két végfok-hőmérsékletjel szűrt maximumával számítva), amelynek $22\,{}^\circ\text{C}$-os értéke $7{,}82\ \text{m}\Omega$.

**Üresjárási feszültségmérés és permanensmágneses alapfluxus.**

Nyitott kapcsú ($i_d=i_q=0$), külső hajtással forgatott motor esetén a (5.36) feszültségegyenlet alapharmonikus összetevője $u_{q,1}=\omega_e\Psi_{\mathrm{PM}}$ alakra egyszerűsödik. Az $E$-vel jelölt indukált feszültség ekkor megegyezik a kapocsfeszültséggel. Az alapfluxus a vonali feszültség alapharmonikus csúcsértékéből ($E_{1,\mathrm{LL,pk}}$) vagy effektív értékéből ($E_{1,\mathrm{LL,rms}}$) közvetlenül számítható [[15]](https://doi.org/10.1002/9781118524336), [[60]](https://doi.org/10.1109/TPEL.2018.2856589):

$$
\Psi_{\mathrm{PM}}
=\frac{E_{1,\mathrm{LL,pk}}}{\sqrt3|\omega_e|}
=\frac{\sqrt2E_{1,\mathrm{LL,rms}}}{\sqrt3|\omega_e|},
\qquad \omega_e=\frac{2\pi pn}{60}.
\tag{6.7}
$$

A jelölések vonali feszültségre vonatkoznak, fázisfeszültségnél a $\sqrt3$ osztó elmarad. Mindkét mérési sorozat PicoScope oszcilloszkóppal készült. Az első sorozatban differenciálszondák rögzítették a három kapocspár ($a-b$, $b-c$, $c-a$) vonali feszültségét, a második sorozat három csatornájából pedig a fázisfeszültségek alapharmonikusa adódott. A vonali sorozat 18 kiértékelt felvétele $250\ldots4500\ \text{min}^{-1}$ között $12{,}521\ldots12{,}646\ \text{mWb}$, a fázisfeszültség-sorozat 15 kiértékelt felvétele $8\ldots4400\ \text{min}^{-1}$ között $12{,}457\ldots12{,}682\ \text{mWb}$ alapfluxust ad (6-3. ábra).

A $\Psi_{\mathrm{PM}}$ alapfluxusnak a modellben a zérus áramú, szögátlagolt $d$ tengelyű fluxuskapcsolódás felel meg. Az automatikus azonosítás referencia-bejárásának zérus áramú pontjában $\bar\lambda_d=12{,}482\ \text{mWb}$ és $\bar\lambda_q=0{,}065\ \text{mWb}$. A két üresjárási sorozat $1000\ \text{min}^{-1}$-ig számított átlagához ($12{,}535$, illetve $12{,}673\ \text{mWb}$) képest az eltérés $0{,}43\%$, illetve $1{,}53\%$, a gyártói adatlap termikus munkaponti alapfluxusához ($12{,}62\ \text{mWb}$) képest pedig $1{,}1\%$. A két független oszcilloszkópos mérés, a gyártói adatlap és az automatikus azonosítás zérus áramú pontja hőmérsékletkorrekció nélkül is $1{,}6\%$-on belül megegyezik, ami igazolja a fluxustérkép kiinduló munkapontját.

![6-3. ábra: Az üresjárási mérésekből számított alapfluxus](<../abrak/figures/chapter6/fig_6_pm_flux_speed.png>)

*6-3. ábra: A két üresjárási sorozatból számított alapfluxus, az automatikus azonosítás zérus áramú referenciaértékével.*

## 6.3. Az átlagfluxus korrekciója

Állandó fordulatszámon és periodikusan beállt áramnál a forgó koordináta-rendszerbeli fluxusderivált egész villamos periódusra vett átlaga nulla. Az (5.36) átlaga ezért $\overline{\mathbf u}_{dq}-R_\Sigma\overline{\mathbf i}_{dq}=\omega_e\mathbf J\bar{\boldsymbol\lambda}$, ha a feszültség az inverterparancsból származik, és az eredő ellenállás foglalja magába a vezetési feszültségesést. Ez adja az átlagfluxus-korrekció fizikai alapját.

A zérus áramú alapfluxus ellenőrzése után az azonosítás a terhelt árammunkapontokra terjed ki. Minden munkapontban az átlagfluxus $\hat{\bar{\boldsymbol\lambda}}$ becslését kell úgy módosítani, hogy az abból számított előrecsatolt feszültségparancs a kívánt átlagáramot hozza létre. Mivel a próbapadi hajtás közben közel állandó fordulatszámot tart, rögzített $\mathbf i_{dq}^{*}$ céláramnál az állandósult feszültségparancs:

$$
\bar{\mathbf u}_{dq}^{*}
=R_\Sigma\mathbf i_{dq}^{*}
+\omega_e\mathbf J\hat{\bar{\boldsymbol\lambda}}.
\tag{6.10}
$$

A céláram és a mért áramátlag különbsége az $\mathbf e_I=\mathbf i_{dq}^{*}-\bar{\mathbf i}_{dq}$ $[\text{A}]$ áramhiba. A korrekció irányának meghatározásához az eljárás külön-külön kissé megváltoztatja a két fluxusbecslést és megméri az átlagáram változását. Az így kapott $\mathbf S=\partial\bar{\mathbf i}_{dq}/\partial\bar{\boldsymbol\lambda}$ $[\text{A}/\text{Wb}]$ érzékenységi mátrix a két tengely közötti csatolást is leírja. Segítségével a $\Delta\boldsymbol\lambda$ $[\text{Wb}]$ korrekció utáni áramhiba $\mathbf e_I-\mathbf S\Delta\boldsymbol\lambda$ alakban közelíthető. A következő lépés ennek a hibának a csökkentése. A túl nagy korrekciókat a $\gamma$ $[(\text{A}/\text{Wb})^2]$ regularizációs paraméter bünteti, így a kis érzékenységű irányokban is mérsékelhető a lépés. A regularizált legkisebb négyzetes feladat [[68]](https://doi.org/10.1007/978-0-387-40065-5_10) megoldása:

$$
(\mathbf S^T\mathbf S+\gamma\mathbf I)
\Delta\boldsymbol\lambda_{\mathrm{GN}}
=\mathbf S^T\mathbf e_I,\qquad \gamma>0.
\tag{6.17}
$$

Itt $\Delta\boldsymbol\lambda_{\mathrm{GN}}$ $[\text{Wb}]$ a csillapítás és korlátozás előtti Gauss–Newton-féle fluxuskorrekció, $\mathbf I$ a $2\times2$-es egységmátrix, a felső $T$ pedig a transzponálást jelöli.

A kapott korrekciónak egy iterációban csak az $\eta$ $[-]$ hányada érvényesül. Ez a csillapítás mérsékli a munkapont körüli túllépést. A $\Delta\lambda_{\max}$ $[\text{Wb}]$ korlát emellett a korrekcióvektor hosszát határolja, irányának megtartásával. A csillapított korrekció $d_d$ és $d_q$ $[\text{Wb}]$ komponenseivel az új fluxusbecslés:

$$
\begin{aligned}
\mathbf d&=\eta\Delta\boldsymbol\lambda_{\mathrm{GN}},
\qquad 0<\eta\le1,\\
\Delta\boldsymbol\lambda&=
\begin{cases}
\mathbf0,&d_d^2+d_q^2=0,\\
\mathbf d\min(1,\Delta\lambda_{\max}/\sqrt{d_d^2+d_q^2}),
&d_d^2+d_q^2>0,
\end{cases}\\
\hat{\bar{\boldsymbol\lambda}}^{+}
&=\hat{\bar{\boldsymbol\lambda}}+\Delta\boldsymbol\lambda.
\end{aligned}
\tag{6.18}
$$

A zérus korrekció külön ága elkerüli a nullával osztást. A megvalósításban $\gamma=0{,}05$, $\eta=0{,}5$ és $\Delta\lambda_{\max}=\Psi_{\mathrm{PM}}/10\approx 1{,}26\ \text{mWb}$.

Az átlagfluxus korrekciója munkapontonként legfeljebb $200$ iterációt végez, $0{,}25\ \text{A}$ elfogadási küszöbbel. Egy módosítás után $50$ gyors megszakítási ciklus ($5{,}0\ \text{ms}$) áll rendelkezésre az áram beállására. A részletes leállási feltételeket a 12.7.6. alfejezet ismerteti.

A korrekció eredményét a 6.2. alfejezetben meghatározott ellenállás pontossága is befolyásolja. Az ellenállás hibája megváltoztatja a számított ohmos feszültségesést, ezt az azonosítás részben a fluxusbecslés módosításával egyenlíti ki. A $\delta R=R_{\text{valós}}-R_{\mathrm{modell}}$ ellenálláshiba és a $\delta\boldsymbol\lambda=\boldsymbol\lambda_{\text{valós}}-\hat{\boldsymbol\lambda}$ fluxuseltérés között az állandósult feszültségegyensúly alapján:

$$
\delta\boldsymbol\lambda
\approx\frac{\delta R}{\omega_e}\mathbf J\mathbf i_{dq}^{*}.
\tag{6.19}
$$

Például $1000\ \text{min}^{-1}$ és $i_q^*=100\ \text{A}$ mellett $\delta R=0{,}10\ \text{m}\Omega$ mintegy $\delta\lambda_d=-24\ \mu\text{Wb}$ eltérést okoz.

**Mérési bizonytalanság.** Az ismételt mérések szórása az eredmények kísérleti reprodukálhatóságát jellemzi, míg a műszerek pontosságából és felbontásából származó elvi korlát B típusú becsléssel határozható meg [[110]](https://doi.org/10.6028/NIST.tn.1297). A $\pm a$ hibahatáron belül egyenletes eloszlást feltételezve a standard bizonytalanság $u=a/\sqrt3$, a közölt kiterjesztett bizonytalanság pedig ennek kétszerese, $U=2u$ ($k=2$ kiterjesztési tényezővel).

Az azonosító a mért áramhoz igazítja a fluxusbecslést, ezért az árammérés és az ellenállásmérés műszerhibája a visszaszámított fluxusban is megjelenik. A (6.10) feszültségegyensúly alapján $1000\ \text{min}^{-1}$-en a kiértékelés $0{,}11\ \text{mH}$, azaz $110\ \mu\text{Wb/A}$ közelítő érzékenységgel számol, így a 6-2. táblázat $0{,}036\ \text{A}$ standard árambizonytalansága közel $4\ \mu\text{Wb}$ fluxusbizonytalanságot ad. Az ellenállásmérés hozzájárulása a (6.19) összefüggésből következik.

**6-2. táblázat: Az ellenállás- és árammérés számszerűsített bizonytalansági hozzájárulásai ($1000\ \text{min}^{-1}$, $i=260\ \text{A}$).**

| Hibaforrás | Bemeneti hibahatár $\pm a$ | Bemeneti standard bizonytalanság $u$ | Fluxusra átszámított standard bizonytalanság |
|:---|:---:|:---:|:---:|
| METRAHIT IM XTRA 4L ellenállásmérő pontossága | $\pm113\ \mu\Omega$ | $65{,}3\ \mu\Omega$ | $40{,}5\ \mu\text{Wb}$ |
| Árammérés kvantálása | $\pm0{,}062\ \text{A}$ | $0{,}036\ \text{A}$ | $4{,}0\ \mu\text{Wb}$ |

Az ellenállásmérő pontossági előírása a $30\ \text{m}\Omega$ sávban $0{,}2\%+20$ kijelzett lépés, $0{,}01\ \text{m}\Omega$ felbontással. A három fázis átlagolásánál a műszer pontossági hibája közös hatásként szerepel, így az átlagban is megmarad. Az árammérés becslése $12$ bites átalakítóra, $0{,}5\ \text{m}\Omega$ söntre, $19{,}56$-szoros erősítésre és $5\ \text{V}$ mérési tartományra épül.

A két hozzájárulást korrelálatlannak tekintve, négyzetes összegzésükkel $u(\Psi)=40{,}7\ \mu\text{Wb}$ adódik [[110]](https://doi.org/10.6028/NIST.tn.1297). Ennek kétszerese $U(\Psi)=81{,}4\ \mu\text{Wb}$, ami a $12{,}482\ \text{mWb}$ alapfluxus mindössze $0{,}65\%$-a, míg az ellenállásmérés saját kiterjesztett bizonytalansága $U(R_s)=0{,}131\ \text{m}\Omega$ (a $6{,}467\ \text{m}\Omega$ mért fázisellenállás $2{,}0\%$-a). A $\pm20\ \text{A}$-es központi differencia $40\ \text{A}$ áramlépcsőjén az egymástól független fluxusbizonytalanságokból $\sqrt2\,U(\Psi)/(40\ \text{A})\approx3\ \mu\text{H}$ kiterjesztett induktivitás-bizonytalanság adódik. Ezek az analitikus értékek a mérőműszerek elvi felbontási határát jelölik ki, a teljes próbapadi mérőlánc (a hőmérsékleti állapotot és az inverter hatását is magába foglaló) tényleges reprodukálhatóságát a 6.6. alfejezet ismételt bejárásai számszerűsítik.

## 6.4. Szögfüggő fluxuskomponensek

Az előző alfejezetben az átlagfluxus úgy módosult, hogy a mért áram átlaga megközelítse az előírt munkapontot. Mivel azonban a térbeli fluxusfelharmonikusok az (5.36) feszültségegyenletben a $\partial\boldsymbol\lambda_{dq}/\partial\theta_e+\mathbf J\boldsymbol\lambda_{dq}$ tagon keresztül szögfüggő indukált feszültséget keltenek [[57]](https://doi.org/10.1109/CDC.2014.7040330), a kompenzálatlan harmonikusok miatt a pillanatnyi áram még periodikusan ingadozik a célérték körül [[98]](https://doi.org/10.1109/TPEL.2021.3084558). A 6.4. alfejezet célja, hogy ebből a periodikus hibából munkapontonként meghatározza a (6.1) fluxusmodell $\mathbf a_h$ és $\mathbf b_h$ koszinuszos és szinuszos együtthatóit.

Az állandó fordulatszámú munkaponti mérés [[63]](https://doi.org/10.1109/TIA.2013.2258876) kiterjesztéseként a szögátlagolt és a térbeli harmonikus fluxuskomponensek együttes kísérleti meghatározását egyaránt bemutatták beágyazott mágnesű szinkronmotoron [[98]](https://doi.org/10.1109/TPEL.2021.3084558), szinkronreluktancia-motoron [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674) és állandómágneses szinkronmotoron [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160).

**Az áramhiba felbontása.** Minden árammintához hozzátartozik a forgórész $\theta_e$ villamos szöge, így a szögfüggő áramhiba kiértékelhető. A forgó $dq$ rendszerben a fázisaszimmetriák, a lokális telítés és a horonyharmonikusok páros, dimenziótlan $h\in\{2,4,6\}$ rendű összetevőkként jelennek meg, ahol $h$ az egy villamos körülfordulásra jutó periódusok száma [[98]](https://doi.org/10.1109/TPEL.2021.3084558). Egy adott rend szöghelyzetét és amplitúdóját két referenciajel, a $\cos(h\theta_e)$ és a $\sin(h\theta_e)$ együttes illesztése írja le. Az adott rendhez tartozó $\mathbf e_{I,h}$ $[\text{A}]$ áramhiba közelítése:

$$
\mathbf e_{I,h}(\theta_e)
\approx\mathbf e_{c,h}\cos(h\theta_e)
+\mathbf e_{s,h}\sin(h\theta_e).
\tag{6.30}
$$

Itt $\mathbf e_{c,h}$ és $\mathbf e_{s,h}$ $[\text{A}]$ a koszinuszos és szinuszos együtthatóvektor.

Az ismert $h\theta_e$ argumentumú harmonikus összetevők diszkrét idejű becslése a lineáris legkisebb négyzetes normálegyenlet-felírást [[68]](https://doi.org/10.1007/978-0-387-40065-5_10) követi. A számítás először leválasztja a mintaátlagot az áramhibából és a bázissorozatokból, majd a két együtthatót egy $2\times2$-es központosított Gram-mátrixszal együttesen számítja ki. Ez megakadályozza az egyenáramú maradó hiba átszivárgását, és figyelembe veszi, hogy a véges mérési ablakban a mintavételi szögek eloszlása miatt a szinuszos és a koszinuszos referenciajel nem feltétlenül pontosan ortogonális.

**A szükséges fluxuskorrekció számítása.** Az illesztés eredménye még áramhiba, miközben a módosítandó táblázat fluxusértékeket tartalmaz. Először azt kell meghatározni, milyen feszültségváltoztatás hozná létre a hiányzó áramot, majd ebből számítható ki a fluxusmodell korrekciója [[98]](https://doi.org/10.1109/TPEL.2021.3084558), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160).

A 6.3. alfejezetben mért $\mathbf S=\partial\bar{\mathbf i}_{dq}/\partial\hat{\bar{\boldsymbol\lambda}}$ érzékenység a beállt (átlagos) áramválaszt jellemzi. A harmonikus hiba viszont $h\omega_e$ körfrekvenciával változik, ezért az induktív feszültségesés is szerepet kap. Az (5.36) feszültségegyenletet a munkapont körül linearizálva az áram eltérése $\delta\mathbf i=\mathbf e_{I,h}$, a fluxus eltérése pedig a differenciális induktivitás definíciója szerint $\delta\boldsymbol\lambda=\mathbf L_{dq}\mathbf e_{I,h}$. A szögfüggő induktivitásváltozásból adódó másodrendű tagokat elhanyagolva az $\mathbf e_{I,h}$ áramhiba kialakításához szükséges feszültségkorrekció [[15]](https://doi.org/10.1002/9781118524336):

$$
\delta\mathbf u_h=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\mathbf e_{I,h}+\mathbf L_{dq}\dot{\mathbf e}_{I,h}.
\tag{6.31}
$$

Itt $\delta\mathbf u_h$ $[\text{V}]$ a feszültségkorrekció. Az első tag az ohmos feszültségesés és az áram változásából származó fluxusváltozás ($\mathbf L_{dq}\mathbf e_{I,h}$) forgási feszültsége, a második az induktív tag. Állandó $\omega_e$ mellett a (6.30) deriváltja:

$$
\dot{\mathbf e}_{I,h}
=h\omega_e\big[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\big].
\tag{6.32}
$$

Az induktív tag tehát felcseréli a koszinuszos és szinuszos együtthatót, és összekapcsolja a két illesztett összetevőt.

A további számítás egyszerűsítésére az $\mathbf U_{c,h}$ és $\mathbf U_{s,h}$ $[\text{Wb}]$ köztes fluxusamplitúdó szolgál. Ezek a $\delta\mathbf u_h$ koszinuszos és szinuszos részét fejezik ki, a villamos sebességgel osztva és a $\mathbf J$ forgatómátrixot kiemelve:

$$
\frac{\delta\mathbf u_h}{\omega_e}
=\mathbf J\big[\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)\big].
\tag{6.33}
$$

A fluxusdimenziójú alak megkönnyíti az átszámítást a táblázat együtthatóira.

A (6.10) stacionárius feszültségegyensúlyból az $\mathbf S$ érzékenység inverze is felírható. A fluxusbecslés $\Delta\bar{\boldsymbol\lambda}$ módosítása az előrecsatolt feszültségparancsot $\delta\bar{\mathbf u}_{dq}=\omega_e\mathbf J\Delta\bar{\boldsymbol\lambda}$-val változtatja. A motor állandósult állapotban ugyanezt a parancsváltozást a $\delta\bar{\mathbf i}_{dq}$ áramváltozással követi, amely a (6.31) variációjához hasonlóan, $\dot{\mathbf i}=0$ mellett induktív tag nélkül adódik. A két oldal egyenlő:

$$
\delta\bar{\mathbf u}_{dq}=\omega_e\mathbf J\Delta\bar{\boldsymbol\lambda}
=(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})\,\delta\bar{\mathbf i}_{dq}.
\tag{6.34}
$$

Mivel $\delta\bar{\mathbf i}_{dq}=\mathbf S\Delta\bar{\boldsymbol\lambda}$, az érzékenység inverze [[63]](https://doi.org/10.1109/TIA.2013.2258876):

$$
\mathbf S^{-1}
=(\omega_e\mathbf J)^{-1}(R_\Sigma\mathbf I+\omega_e\mathbf J\mathbf L_{dq})
=\mathbf L_{dq}-\frac{R_\Sigma}{\omega_e}\mathbf J.
\tag{6.35}
$$

Ez adja a feszültségigény kvázistacionárius részét, vagyis az $\mathbf S^{-1}\mathbf e_{c,h}$ és $\mathbf S^{-1}\mathbf e_{s,h}$ tagokat.

A (6.31) egyenletet $(\omega_e\mathbf J)^{-1}$-gyel balról szorozva a bal oldalon a (6.33) szerinti $\delta\mathbf u_h/\omega_e$ marad, a jobb oldalon pedig $\mathbf S^{-1}\mathbf e_{I,h}$ és az induktív tag. A (6.32) deriváltját behelyettesítve:

$$
\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)
=\mathbf S^{-1}\bigl[\mathbf e_{c,h}\cos(h\theta_e)+\mathbf e_{s,h}\sin(h\theta_e)\bigr]
+h\mathbf J^{-1}\mathbf L_{dq}\bigl[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)\bigr].
\tag{6.36}
$$

A koszinuszos és szinuszos együtthatókat külön összevetve, és a $\mathbf J^{-1}=-\mathbf J$ összefüggést használva:

$$
\mathbf U_{c,h}=\mathbf S^{-1}\mathbf e_{c,h}-h\mathbf J\mathbf L_{dq}\mathbf e_{s,h},
\qquad
\mathbf U_{s,h}=\mathbf S^{-1}\mathbf e_{s,h}+h\mathbf J\mathbf L_{dq}\mathbf e_{c,h}.
\tag{6.37}
$$

Az $\mathbf L_{dq}$ külön ismerete nem szükséges, mert a $\mathbf M=-\mathbf J\mathbf L_{dq}$ $[\text{H}]$ mátrix a mért érzékenységből számítható. A $\mathbf J\mathbf S^{-1}=\mathbf J\mathbf L_{dq}+(R_\Sigma/\omega_e)\mathbf I$ összefüggés miatt:

$$
\mathbf M=-\mathbf J\mathbf L_{dq}=\frac{R_\Sigma}{\omega_e}\mathbf I-\mathbf J\mathbf S^{-1}.
\tag{6.38}
$$

A köztes amplitúdók a (6.38) szerinti $\mathbf M$ mátrixszal:

$$
\begin{aligned}
\mathbf U_{c,h}&=\mathbf S^{-1}\mathbf e_{c,h}
+h\mathbf M\mathbf e_{s,h},\\
\mathbf U_{s,h}&=\mathbf S^{-1}\mathbf e_{s,h}
-h\mathbf M\mathbf e_{c,h}.
\end{aligned}
\tag{6.39}
$$

A számítás közel állandó, nemzérus villamos sebességet és invertálható $\mathbf S$ mátrixot feltételez. A kapott köztes amplitúdókat ezután át kell alakítani a (6.1) fluxusmodell $\Delta\mathbf a_h$ és $\Delta\mathbf b_h$ $[\text{Wb}]$ együttható-korrekcióivá. A $\Delta\boldsymbol\lambda_{dq,h}=\Delta\mathbf a_h\cos(h\theta_e)+\Delta\mathbf b_h\sin(h\theta_e)$ fluxusmódosítás szögderiváltja:

$$
\frac{\partial\Delta\boldsymbol\lambda_{dq,h}}{\partial\theta_e}
=-h\Delta\mathbf a_h\sin(h\theta_e)+h\Delta\mathbf b_h\cos(h\theta_e).
\tag{6.40}
$$

Ezt az (5.36) egyenlet $\partial\Delta\boldsymbol\lambda_{dq,h}/\partial\theta_e+\mathbf J\Delta\boldsymbol\lambda_{dq,h}$ tagjába helyettesítve, a $\delta\mathbf u_h/\omega_e$ feszültségkorrekcióra:

$$
\frac{\delta\mathbf u_h}{\omega_e}
=(\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h)\cos(h\theta_e)
+(\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h)\sin(h\theta_e).
\tag{6.41}
$$

Ezt a (6.33) köztes amplitúdók definíciójával egyenlővé téve:

$$
\mathbf J\mathbf U_{c,h}=\mathbf J\Delta\mathbf a_h+h\Delta\mathbf b_h,
\qquad
\mathbf J\mathbf U_{s,h}=\mathbf J\Delta\mathbf b_h-h\Delta\mathbf a_h.
\tag{6.42}
$$

A $\mathbf J^{-1}=-\mathbf J$ összefüggéssel balról szorozva a köztes amplitúdók és a keresett korrekciók közötti kapcsolat [[98]](https://doi.org/10.1109/TPEL.2021.3084558):

$$
\begin{aligned}
\mathbf U_{c,h}&=\Delta\mathbf a_h-h\mathbf J\Delta\mathbf b_h,\\
\mathbf U_{s,h}&=\Delta\mathbf b_h+h\mathbf J\Delta\mathbf a_h.
\end{aligned}
\tag{6.43}
$$

A második összefüggést az elsőbe helyettesítve, a $\mathbf J^2=-\mathbf I$ azonosság miatt az $1-h^2=(1-h)(1+h)$ tényező jelenik meg. Ez abból ered, hogy a fluxusharmonikus a szögderiváltján és a forgási tagon keresztül is hozzájárul a feszültséghez, és $h=1$ esetén a leképezés szinguláris [[98]](https://doi.org/10.1109/TPEL.2021.3084558). A két korrekció így külön is kifejezhető:

$$
\Delta\mathbf a_h=
\frac{\mathbf U_{c,h}+h\mathbf J\mathbf U_{s,h}}{1-h^2},
\qquad
\Delta\mathbf b_h=
\frac{\mathbf U_{s,h}-h\mathbf J\mathbf U_{c,h}}{1-h^2}.
\tag{6.44}
$$

A választott második, negyedik és hatodik rendnél az $1-h^2$ nevező nemzérus, ezért a korrekció közvetlenül kiszámítható. Az első rendhez ($h=1$, ahol $1-h^2=0$) külön eljárás tartozna [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160).

**A módosítás ellenőrzése.** Az együtthatók módosítása után új mérési ablak következik ugyanabban az árammunkapontban, és az újra illesztett áramhiba mutatja meg, hogy a változtatás javított-e az eredményen. Az eljárás rendenként megőrzi az addig legkisebb hibát adó együtthatókat. Az egyszerre végrehajtott módosítást lépéskorlát mérsékli, amely a korrekció irányát megtartva csak a nagyságát korlátozza (megbízhatósági tartomány), hogy a mérési zaj vagy a helyi közelítés pontatlansága ne okozzon túllépést [[68]](https://doi.org/10.1007/978-0-387-40065-5_10).

A harmonikus ág lépéskorlátja $0{,}20\ \text{mWb}$, az iterációszám legfeljebb $8$. Egy rend akkor fogadható el, ha a hozzá tartozó négy áramegyüttható ($\mathbf e_{c,h}$ és $\mathbf e_{s,h}$ két-két komponense) négyzetes középértéke a $0{,}075\ \text{A}$-es küszöb alá kerül.

A folyamat végén munkapontonként az átlagfluxus mellett rendenként az $\mathbf a_h$ és $\mathbf b_h$ együttható áll rendelkezésre. Az eljárás mért működését a 6.6. alfejezet mutatja be egy munkapontban, a kapott együtthatók tárolását és érvényességét a 6.5. alfejezet tárgyalja.

## 6.5. Adatérvényesség és táblaképzés

A 6.3. és 6.4. alfejezet eljárása minden kijelölt munkapontra megadja az átlagfluxust, valamint a második, negyedik és hatodik rend $\mathbf a_h$ és $\mathbf b_h$ együtthatóit. Ezekből áll össze a $20\ \text{A}$ lépésközű áramrácson tárolt fluxustábla. A rácspontok között a fluxus bilineáris interpolációval adódik, az induktivitás pedig a szomszédos pontok fluxuskülönbségéből.

A mérés egy bejárása a kijelölt rácspontok egyszeri végigmérése. Minden újabb bejárás az előző bejárás tábláiból indul, ezért a becslés bejárásról bejárásra pontosodik. Két mérési sorozat készült ugyanazzal az eljárással. Az I. sorozat több pozitív fordulatszámon ($750\ldots2000\ \text{min}^{-1}$) és két ellenkező forgásirányban ($-1000$ és $-1750\ \text{min}^{-1}$) mér. A II. sorozatban $1000\ \text{min}^{-1}$-en öt, $1500\ \text{min}^{-1}$-en négy egymásra épülő bejárás szerepel.

A $246$ mért rácspont az áramkorláton belüli üzemi tartományt fedi le. A bilineáris fluxusinterpoláció a négy mért sarokponttal rendelkező cellákban, a központi differenciával számított differenciális induktivitás pedig a mindkét tengelyirányban mért szomszéddal rendelkező $196$ belső rácspontban értelmezett. A két kereszttagot ($L_{dq}$ és $L_{qd}$) a táblaképzés külön, mesterséges átlagolás nélkül tárolja, így a konzervatív modellbeli egyenlőségtől ($L_{dq}=L_{qd}$) való eltérésük diagnosztikai mutatóként is hasznosítható (6.6. alfejezet).

A $(0\ \text{A},0\ \text{A})$ zérus áramú rácspontban a felharmonikus-azonosító ág a küszöbfeltétel szerint inaktív marad, így a tábla itt nulla harmonikus együtthatókat tárol. Mivel a harmonikus táblákra épülő előrecsatolás és megfigyelő a terhelt áramtartományban dolgozik, ez az egyszerűsítés az üzemi munkapontok kompenzációját közvetlenül kiszolgálja.

## 6.6. Eredmények és a modell használhatósága

Az alfejezet két lépésben mutatja be az azonosítás eredményeit. Először egy rögzített munkapont mért idősora szemlélteti a kétlépcsős algoritmus konvergenciáját, majd a teljes áramsíkon felvett alap- és harmonikus fluxustérképek, a mérések megismételhetősége és a származtatott differenciális induktivitások értékelése következik.

![6-4. ábra: Egy munkapont átlagfluxus- és harmonikus fluxusazonosításának mért konvergenciája](<../abrak/figures/chapter6/fig_6_autotune_point_convergence.png>)

*6-4. ábra: A kétlépcsős fluxusazonosítás mért lefolyása az $(i_d^*, i_q^*)=(0\ \text{A}, +20\ \text{A})$ munkapontban ($n=1000\ \text{min}^{-1}$, $T=31{,}6\,{}^\circ\text{C}$): (a–b) átlagfluxus-ablakok, (c–d) harmonikus iterációk, (e–f) szinkronátlagolt áramhiba. A szürke sáv az elvetett próbákat, az üres jelölők a nem elfogadott állapotokat jelzik.*

**Egy munkapont kétlépcsős azonosításának mérési igazolása.** A 6-4. ábra a 6.3. és 6.4. alfejezet eljárását egy nemzérus munkapontban mutatja ($\omega_e=418{,}9\ \text{rad/s}$). Az átlagfluxus-fázis (a–b panel) tíz, egyenként egy villamos periódusnyi ($15{,}0\ \text{ms}$) ablakból áll: kezdő állapot, hat elfogadott Gauss–Newton-lépés, a hetedik iteráció teljes és felezett lépésközű próbája, végül a legjobb becslés visszaállítása. Az átlagos áramhiba normája a kezdeti $15{,}91\ \text{A}$-ről a hatodik iteráció legjobb ablakában $3{,}80\ \text{A}$-re csökken, miközben a $d$ irányú fluxus $13{,}24\to 12{,}67\ \text{mWb}$-re ($-4{,}3\ \%$), a $q$ irányú $2{,}05\to 2{,}16\ \text{mWb}$-re módosul. A hetedik iteráció próbái ($5{,}10$ és $4{,}73\ \text{A}$) már nem csökkentik tovább a hibát, ezért a lépésfelezéses megállási szabály a hatodik becslést rögzíti ($\hat{\bar{\boldsymbol\lambda}}=(12{,}669,\ 2{,}156)\ \text{mWb}$). A fekete görbe utolsó pontja a visszaállított becslés új kiértékelése a harmonikus fázis első, három periódusos ablakában ($4{,}77\ \text{A}$).

A 6.3. alfejezetben szereplő $0{,}25\ \text{A}$-es határérték korai kilépési feltétel arra az esetre, ha a kiinduló áramhiba már eleve elhanyagolható. Terhelt munkapontokban az iterációt a lépésfelezéses megállási feltétel zárja le az elérhető legkisebb hibánál (a 12.7.6. alfejezet szerint a rácspontok $97\ \%$-ában, $5{,}87\ \text{A}$ medián végső hibával).

A harmonikus fázis nyolc iterációja alatt (c–d panel, $45{,}0\ \text{ms}$) a második, negyedik és hatodik rendű fluxusegyüttható normája rendre $0{,}216$, $0{,}043$ és $0{,}230\ \text{mWb}$-re épül fel. Az illesztett áramhiba RMS-értéke közben $1{,}17\to 0{,}07\ \text{A}$-re, $0{,}23\to 0{,}02\ \text{A}$-re, illetve $1{,}73\to 0{,}04\ \text{A}$-re csökken, így mindhárom rendben teljesül a $0{,}075\ \text{A}$-es elfogadási küszöb. Az (e–f) panelen a szinkronátlagolt periodikus áramhiba már az átlagfluxus-beállítás hatására mérséklődik ($\tilde e_{I,d}$: $4{,}00\to 2{,}65\ \text{A}$, $\tilde e_{I,q}$: $1{,}98\to 1{,}39\ \text{A}$), a harmonikus előrecsatolás pedig $0{,}33$, illetve $0{,}22\ \text{A}$-re szorítja vissza a hullámzást.

**A teljes fluxustáblák eredményei.** A referencia a II. sorozat $1000\ \text{min}^{-1}$ fordulatszámú ötödik bejárása. A szögátlagolt fluxus $d$ komponense $-6{,}103\ldots15{,}513\ \text{mWb}$, $q$ komponense $-14{,}154\ldots14{,}579\ \text{mWb}$ tartományt fog át (6-5. ábra). A térbeli felharmonikusok közül a $d$ tengelyen a második rend amplitúdója a legnagyobb ($0{,}746\ \text{mWb}$), míg a $q$ tengelyen a hatodik rend dominál ($0{,}902\ \text{mWb}$, 6-6. ábra), amely a nyomatékképző árammal együtt erősödik.

![6-5. ábra: Az azonosított szögátlagolt fluxusfelületek](<../abrak/figures/chapter6/fig_6_mean_flux.png>)

*6-5. ábra: A referencia-bejárás szögátlagolt hossz- ($\bar\lambda_d$) és keresztirányú ($\bar\lambda_q$) fluxuskapcsolódási felületei az $(i_d,i_q)$ áramsíkon.*

![6-6. ábra: A keresztirányú fluxuskapcsolódás térbeli felharmonikus amplitúdói](<../abrak/figures/chapter6/fig_6_harmonic_amplitudes_q.png>)

*6-6. ábra: A keresztirányú fluxuskapcsolódás ($\lambda_q$) azonosított 2., 4. és 6. villamos szögrendű térbeli felharmonikus amplitúdói az $(i_d,i_q)$ áramsíkon.*

Az egymást követő bejárások stabilitását a két utolsó $1000\ \text{min}^{-1}$-es bejárás összevetése igazolja. Az átlagfluxus átlagos változása mindössze $51\ \mu\text{Wb}$, a tizenkét harmonikus együtthatóé $18\ \mu\text{Wb}$, és a legnagyobb helyi eltérés sem haladja meg a $284\ \mu\text{Wb}$-ot. Eltérő üzemállapotok között is jó a reprodukálhatóság: a referencia közös pontokon számított effektív értékéhez ($8{,}7\ \text{mWb}$ a $d$, $8{,}1\ \text{mWb}$ a $q$ komponensnél) viszonyítva az I. sorozat $\pm1000\ \text{min}^{-1}$ forgásirány-párjában $1{,}63\%$ ($d$) és $1{,}79\%$ ($q$), a II. sorozat negyedik bejárásának $1500$ és $1000\ \text{min}^{-1}$ fordulatszám-párjában pedig $1{,}73\%$ és $2{,}37\%$ az eltérés. A fennmaradó különbséget a tekercshőmérséklet, az ohmos ellenállás és az inverteres feszültségesés munkaponti változása okozza.

![6-7. ábra: Az azonosított differenciális induktivitások](<../abrak/figures/chapter6/fig_6_differential_inductance.png>)

*6-7. ábra: A referencia-bejárás szögátlagolt fluxusfelületeinek négy áramderiváltja. A központi differencia csak a két szükséges, $\pm20\ \text{A}$-es szomszéddal rendelkező pontokban értelmezett.*

A szögátlagolt fluxusfelületekből számított differenciális induktivitások a 6-7. ábrán $L_{dd}=28\ldots97\ \mu\text{H}$ és $L_{qq}=35\ldots108\ \mu\text{H}$ között változnak. A négy mátrixelem közös, $196$ pontos belső tartományában a determináns mindenütt pozitív, így az $\mathbf L_{dq}$ tenzor a teljes mért áramsíkon invertálható.

A kereszttagok ($L_{dq}$ és $L_{qd}$) a veszteségmentes, konzervatív modellben megegyeznének, a referencia-bejárásban azonban átlagosan $5{,}6\ \mu\text{H}$-val eltérnek. A (6.19) összefüggés alapján az ohmos ellenállás $\delta R=R_{\text{valós}}-R_{\mathrm{modell}}$ eltérése az azonosított fluxust $\hat{\boldsymbol\lambda}=\boldsymbol\lambda-(\delta R/\omega_e)\mathbf J\mathbf i$, a számított induktivitásmátrixot pedig $\hat{\mathbf L}=\mathbf L-(\delta R/\omega_e)\mathbf J$ alakban módosítja, így $\hat L_{dq}-\hat L_{qd}=(L_{dq}-L_{qd})+2\delta R/\omega_e$. Reciprok mágneses modellt ($L_{dq}=L_{qd}$) feltételezve a kereszttagok különbségéből egyenértékű ellenállás-eltérés becsülhető az $\mathcal M$ közös pontkészleten:

$$
\delta R_{\mathrm{eq}}
=\frac{\omega_e}{2}
\frac1{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
[\bar L_{dq}(\mathbf i)-\bar L_{qd}(\mathbf i)].
\tag{6.45}
$$

A referencia-bejárásban ($\omega_e=419\ \text{rad/s}$) kapott $\delta R_{\mathrm{eq}}=+1{,}18\ \text{m}\Omega$ azt jelzi, hogy a modellbeli feszültségesés kissé alulbecsüli a tényleges ohmos és inverteres esést. A II. sorozat másik fordulatszámán ez a diagnosztikai mutató közel $30\%$-kal eltér, mivel az ellenálláshiba mellett a numerikus deriválás és az inverter nemlinearitása is megjelenik benne. Összességében a kétlépcsős azonosítás a mágneses telítődést, a keresztcsatolást és a domináns térbeli felharmonikusokat egyaránt jól reprodukálhatóan méri fel. Az így nyert alap- és harmonikus fluxustáblák, valamint az invertálható differenciális induktivitásmező közvetlenül beépíthető modellalapot adnak a 7–10. fejezet pozícióbecslő és felharmonikus-kompenzációs algoritmusaihoz.

## Irodalomjegyzék

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control (CDC)*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019, doi: [10.1109/TPEL.2018.2856589](https://doi.org/10.1109/TPEL.2018.2856589).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[64]](https://doi.org/10.1109/TEC.2017.2704114)** S. Hall, F. J. Márquez-Fernández és M. Alaküla: „Dynamic Magnetic Model Identification of Permanent Magnet Synchronous Machines”. *IEEE Transactions on Energy Conversion*, 32(4), 1367–1375, 2017.
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018.
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006.
* **[[97]](https://doi.org/10.1109/TIA.2022.3151039)** A. Varatharajan, G. Pellegrino és E. Armando: „Kinetic-Rotor Self-Commissioning of Synchronous Machines for Magnetic Model Identification With Online Adaptation”. *IEEE Transactions on Industry Applications*, 58(3), 3578–3588, 2022.
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021.
* **[[99]](https://doi.org/10.1109/TEC.2023.3263353)** S. Wiedemann és C. M. Hackl: „Simultaneous Identification of Inverter and Machine Nonlinearities for Self-Commissioning of Electrical Synchronous Machine Drives”. *IEEE Transactions on Energy Conversion*, 38(3), 1767–1780, 2023.
* **[[110]](https://doi.org/10.6028/NIST.tn.1297)** B. N. Taylor és C. E. Kuyatt: *Guidelines for Evaluating and Expressing the Uncertainty of NIST Measurement Results*. NIST Technical Note 1297, 1994. évi kiadás, National Institute of Standards and Technology, 4–6. szakasz és A. függelék, doi: [10.6028/NIST.tn.1297](https://doi.org/10.6028/NIST.tn.1297).
* **[[111]](https://doi.org/10.1109/ECCE53617.2023.10362674)** A. Varatharajan, P. Pescetto, S. Ferrari és G. Pellegrino: „Flux Maps Spatial Harmonic Modeling and Measurement in Synchronous Reluctance Motors”. *2023 IEEE Energy Conversion Congress and Exposition (ECCE)*, 2023, doi: [10.1109/ECCE53617.2023.10362674](https://doi.org/10.1109/ECCE53617.2023.10362674).
* **[[112]](https://doi.org/10.1109/ICEM60801.2024.10700160)** A. Bojoi, P. Pescetto, S. Ferrari és G. Pellegrino: „Experimental Identification of the dqθ Flux Maps of Synchronous Machines”. *2024 International Conference on Electrical Machines (ICEM)*, 1–7. o., 2024, doi: [10.1109/ICEM60801.2024.10700160](https://doi.org/10.1109/ICEM60801.2024.10700160).
