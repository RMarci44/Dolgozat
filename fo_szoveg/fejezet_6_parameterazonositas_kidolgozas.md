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

Egy adott $(i_d,i_q)$ munkapontban tehát két átlagfluxus-komponenst ($\bar\lambda_d,\bar\lambda_q$) és rendenként négy (összesen tizenkét) felharmonikus Fourier-együtthatót kell kísérletileg meghatározni. Mivel a (6.1) fluxus a kapocsfeszültségből csak az ohmos feszültségesés levonása után számítható ki, az azonosítás három egymásra épülő lépésből áll: először klímakamrás mérés határozza meg a fázisellenállást és annak hőmérsékletfüggését, majd külső hajtással forgatott motor üresjárási feszültségéből ellenőrizhető a zérus áramú $\Psi_{PM}$ alapfluxus (6.2. alfejezet), végül fordulatszámot tartó próbapadon történik a terhelésfüggő átlagos és harmonikus fluxustáblák azonosítása (6.3–6.4. alfejezet).

A fluxustérképes kísérleti módszerekben a munkapont-előállítás és a kiértékelés feszültségmodellje egyaránt meghatározó [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Az állórész-ellenállás bizonytalansága és az inverter nemlinearitása közvetlenül torzítja a visszaszámított fluxust [[65]](https://doi.org/10.1109/TII.2017.2722470), ezért az IPMSM-azonosítási eljárások a telítődés és a térbeli felharmonikusok mellett az inverter feszültséghibáját is kompenzálják [[98]](https://doi.org/10.1109/TPEL.2021.3084558), vagy a géppel együtt azonosítják [[99]](https://doi.org/10.1109/TEC.2023.3263353). Szabadon forgó tengelynél a térkép gyorsítási–fékezési sorozattal is felvehető [[64]](https://doi.org/10.1109/TEC.2017.2704114), [[97]](https://doi.org/10.1109/TIA.2022.3151039), próbapadon azonban a külső terhelőgéppel állandó fordulatszámon tartott mérés [[63]](https://doi.org/10.1109/TIA.2013.2258876) lehetővé teszi az egyes $(i_d^*,i_q^*)$ rácspontok stacionárius kiértékelését.

A dolgozatban alkalmazott automatikus eljárás mérési elrendezése Armando és munkatársai állandó fordulatszámú módszeréhez [[63]](https://doi.org/10.1109/TIA.2013.2258876) áll közel, a munkapont beállítása azonban fordított (inverz) elven működik. Zárt hurkú PI-áramszabályozó helyett közvetlenül a keresett fluxustábla aktuális becsléséből ($\hat{\boldsymbol\lambda}_{dq}$) áll elő az előrecsatolt feszültségparancs: ha a becsült fluxus még pontatlan, a motorban kialakuló $\mathbf i_{dq}$ áram eltér az előírt $\mathbf i_{dq}^*$ céláramtól. Az algoritmus ebből az $\mathbf e_I=\mathbf i_{dq}^*-\mathbf i_{dq}$ áramhibából módosítja iteratívan az átlagos fluxusbecslést (majd a periodikus áramhibából a felharmonikus együtthatókat) mindaddig, amíg a tisztán előrecsatolt feszültségparancs létre nem hozza a kívánt árammunkapontot.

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

Nyitott kapcsú ($i_d=i_q=0$), külső hajtással forgatott motor esetén a (5.36) feszültségegyenlet alapharmonikus összetevője $u_{q,1}=\omega_e\Psi_{\mathrm{PM}}$ alakra egyszerűsödik, így az állandómágneses alapfluxus az üresjárási vonali feszültség alapharmonikus csúcsértékéből ($E_{1,\mathrm{LL,pk}}$) vagy effektív értékéből ($E_{1,\mathrm{LL,rms}}$) közvetlenül számítható [[15]](https://doi.org/10.1002/9781118524336), [[60]](https://doi.org/10.1109/TPEL.2018.2856589):

$$
\Psi_{\mathrm{PM}}
=\frac{E_{1,\mathrm{LL,pk}}}{\sqrt3|\omega_e|}
=\frac{\sqrt2E_{1,\mathrm{LL,rms}}}{\sqrt3|\omega_e|},
\qquad \omega_e=\frac{2\pi pn}{60}.
\tag{6.7}
$$

A jelölések vonali feszültségre vonatkoznak, fázisfeszültségnél a $\sqrt3$ osztó elmarad. Az üresjárási feszültséget két oszcilloszkópos sorozat rögzítette: a differenciálszondás sorozatban a három vonali, a kisfordulatszámú sorozatban a három fázisfeszültséget, voltban exportálva. A differenciálszondás sorozat 18 felvétele $250\ldots4500\ \text{min}^{-1}$ között $12{,}521\ldots12{,}646\ \text{mWb}$, a kisfordulatszámú sorozat 15 felvétele $8\ldots4400\ \text{min}^{-1}$ között $12{,}457\ldots12{,}682\ \text{mWb}$ alapfluxust ad.

Az automatikus azonosítás referencia-bejárásának zérus áramú pontjában $\bar\lambda_d=12{,}482\ \text{mWb}$ és $\bar\lambda_q=0{,}065\ \text{mWb}$. A két üresjárási sorozat $1000\ \text{min}^{-1}$-ig számított átlagához ($12{,}535$, illetve $12{,}673\ \text{mWb}$) képest az eltérés $0{,}43\%$, illetve $1{,}53\%$, a gyártói adatlap termikus munkaponti alapfluxusához ($12{,}62\ \text{mWb}$) képest pedig $1{,}1\%$. A mágneshőmérséklet a mérésekben nincs rögzítve, a mágnesfluxus pedig hőmérsékletfüggő, ezért az összevetés bizonytalan. A független mérőláncok és az adatlap $1{,}6\%$-on belüli alapfluxust adnak, ez azonban nem igazolja a teljes terhelt fluxustérképet.

## 6.3. Az átlagfluxus korrekciója

Rögzített céláram és közel állandó sebesség mellett a feszültségparancs:

$$
\bar{\mathbf u}_{dq}^{*}
=R_\Sigma\mathbf i_{dq}^{*}
+\omega_e\mathbf J\hat{\bar{\boldsymbol\lambda}}.
\tag{6.10}
$$

A fluxusbecsléstől függő mért áram átlaga $\bar{\mathbf i}_{dq}$, az áramhiba $\mathbf e_I=\mathbf i_{dq}^{*}-\bar{\mathbf i}_{dq}$. A lokális $\mathbf S=\partial\bar{\mathbf i}_{dq}/\partial\bar{\boldsymbol\lambda}$ érzékenységet a két fluxuskomponens kis perturbációjával méri az eljárás. A korrekció utáni hiba közelítőleg $\mathbf e_I-\mathbf S\Delta\boldsymbol\lambda$. A nagy lépéseket büntető, regularizált legkisebb négyzetes feladat [[68]](https://doi.org/10.1007/978-0-387-40065-5_10) megoldása:

$$
(\mathbf S^T\mathbf S+\gamma\mathbf I)
\Delta\boldsymbol\lambda_{\mathrm{GN}}
=\mathbf S^T\mathbf e_I,\qquad \gamma>0.
\tag{6.17}
$$

A tényleges lépés csillapított és normakorlátos:

$$
\begin{aligned}
\mathbf d&=\eta\Delta\boldsymbol\lambda_{\mathrm{GN}},
\qquad 0<\eta\le1,\\
\Delta\boldsymbol\lambda&=
\begin{cases}
\mathbf0,&\|\mathbf d\|_2=0,\\
\mathbf d\min(1,\Delta\lambda_{\max}/\|\mathbf d\|_2),
&\|\mathbf d\|_2>0,
\end{cases}\\
\hat{\bar{\boldsymbol\lambda}}^{+}
&=\hat{\bar{\boldsymbol\lambda}}+\Delta\boldsymbol\lambda.
\end{aligned}
\tag{6.18}
$$

A $\Delta\lambda_{\max}>0$ korlát a lépés irányát megtartja, zérus lépésnél osztás nem történik ($\gamma$ egysége $(\text{A}/\text{Wb})^2$, $\eta$ dimenziótlan, $\Delta\lambda_{\max}$ weberben értendő). A megvalósításban $\gamma=0{,}05$, $\eta=0{,}5$ és $\Delta\lambda_{\max}=\Psi_{\mathrm{PM}}/10\approx 1{,}26\ \text{mWb}$ (a harmonikus ágon $0{,}20\ \text{mWb}$), $0{,}1\ \text{V\,s/A}$ iterációnkénti integráló taggal. Az átlagfluxus-lépés legfeljebb $200$, a harmonikus lépés legfeljebb $8$ iterációt végez ($0{,}25$ és $0{,}075\ \text{A}$ elfogadási küszöbbel, 12.7.6. alfejezet), a beállási idő $50$ gyors megszakítási ciklus ($5{,}0\ \text{ms}$).

Az ellenálláshiba az állandósult feszültségegyensúlyon át épül be a fluxusba. A $\delta R=R_{\mathrm{valós}}-R_{\mathrm{modell}}$ az ellenállás, a $\delta\boldsymbol\lambda=\boldsymbol\lambda_{\mathrm{valós}}-\hat{\boldsymbol\lambda}$ pedig a valós és a modellellenállással számított fluxus különbsége:

$$
\delta\boldsymbol\lambda
\approx\frac{\delta R}{\omega_e}\mathbf J\mathbf i_{dq}^{*}.
\tag{6.19}
$$

Az áramhiba csökkenése ezért a választott feszültségmodellhez illeszkedő fluxust jelent, nem feltétlenül torzítatlan mágneses karakterisztikát.

**Mérési bizonytalanság.** A B típusú becslés a mérőlánc ismert korlátaiból készül, egyenletes eloszlást feltételezve ($u=a/\sqrt3$, kiterjesztve $U=2u$), és nem azonos az ismételhetőségi szórással (6.2. alfejezet). A 6-2. táblázat csak ismert bemenetekkel számol, ezért az eredmény alsó becslés. Az áramhiba a (6.17) szerint $\Delta\boldsymbol\lambda\approx\mathbf S^{-1}\delta\mathbf i$ módon, az ellenállás hibája a (6.19) szerint épül be a fluxusba. A (6.10) feszültségegyensúlyból $\mathbf S^{-1}\approx\mathbf L_{dq}-(R_\Sigma/\omega_e)\mathbf J$, így $1000\ \text{min}^{-1}$-en ($L_{qq,\max}=108\ \mu\text{H}$, $R_\Sigma/\omega_e\approx19\ \mu\text{H}$) az $\|\mathbf S^{-1}\|\approx0{,}11\ \text{mH}$ közelítés adódik.

**6-2. táblázat: Az $R_s$ és a fluxuslépés B típusú bemenetei ($1000\ \text{min}^{-1}$, $i=260\ \text{A}$).**

| Bemenet | Korlát $a$ | $u$ | Hatás, érzékenység |
|:---|:---:|:---:|:---:|
| METRAHIT IM XTRA 4L pontosság ($0{,}2\% + 20\text{ d}$ a $30\ \text{m}\Omega$ sávban, $0{,}01\ \text{m}\Omega$ felbontással) | $\pm 113\ \mu\Omega$ (háromfázisú átlag, teljesen korrelált feltevés) | $65{,}3\ \mu\Omega$ | $40{,}5\ \mu\text{Wb}$ |
| Az áram analóg–digitális átalakítójának kvantálása (12 bit, $0{,}5\ \text{m}\Omega$, $19{,}56\times$, $5\ \text{V}$) | $\pm0{,}062\ \text{A}$ | $0{,}036\ \text{A}$ | $4{,}0\ \mu\text{Wb}$ |
| Nem ismert: klímakamra hőmérsékleti egyenletessége, sönt- és erősítőtűrés, nullponteltolódás, holtidő-maradék, egyenfeszültség- és üresjárásifeszültség-mérés | – | – | $22{,}7\ \mu\Omega/\text{K}$, $2{,}4\ \mu\text{Wb/mV}$ |

A négyzetes összegzés $u(\Psi)\ge 40{,}7\ \mu\text{Wb}$, azaz $U(\Psi)\ge 81{,}4\ \mu\text{Wb}$, a $12{,}482\ \text{mWb}$ alapfluxus legalább $0{,}65\%$-a. Az ellenállásra $U(R_s)\ge 0{,}131\ \text{m}\Omega$, a $6{,}467\ \text{m}\Omega$ legalább $2{,}0\%$-a. A központi differenciában ($\pm20\ \text{A}$) a fluxusbizonytalanság felerősödik: $\sqrt2\,U(\Psi)/40\ \text{A}\approx3\ \mu\text{H}$, durván $2\ldots3\ \mu\text{H}$. A 6.6. alfejezeti $284\ \mu\text{Wb}$ bejáráskülönbség közel $7\ \mu\text{H}$, a legkisebb $L_{dd}=28\ \mu\text{H}$ értékhez képest.

## 6.4. Szögfüggő fluxuskomponensek

A harmonikus azonosítás az átlagfluxus beállítása után a periodikus áramhiba koszinuszos és szinuszos összetevőit értékeli, központosított korrelációval és kétdimenziós Gram-mátrixszal, mert a véges ablakban a bázisok átlaga nem feltétlenül zérus. Ranghiányos illesztésből korrekció nem képezhető.

A fluxuskorrekció $\Delta\mathbf a_h\cos(h\theta_e)+\Delta\mathbf b_h\sin(h\theta_e)$ alakú, a dinamikus áramválasz és a szögderivált azonban a koszinuszos és szinuszos együtthatókat összekapcsolja. A forgó keretben a feszültségeltérés $\delta\mathbf u/\omega_e=\partial_\theta\delta\boldsymbol\lambda+\mathbf J\delta\boldsymbol\lambda$, ezért az $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ egyenértékű fluxusamplitúdókat a $\delta\mathbf u_h/\omega_e=\mathbf J\left[\mathbf U_{c,h}\cos(h\theta_e)+\mathbf U_{s,h}\sin(h\theta_e)\right]$ összefüggés definiálja. Ekkor:

$$
\begin{aligned}
\mathbf U_{c,h}&=\mathbf S^{-1}\mathbf e_{c,h}
+h\mathbf M\mathbf e_{s,h},\\
\mathbf U_{s,h}&=\mathbf S^{-1}\mathbf e_{s,h}
-h\mathbf M\mathbf e_{c,h},
\qquad
\mathbf M=\frac{R_\Sigma}{\omega_e}\mathbf I-\mathbf J\mathbf S^{-1}.
\end{aligned}
\tag{6.31}
$$

Az $\mathbf e_{c,h}$ és $\mathbf e_{s,h}$ az áramhiba illesztett kétkomponensű együtthatói. A felírás nemzérus sebességet és invertálható érzékenységet feltételez. Az együtthatókból a fluxuskorrekció:

$$
\Delta\mathbf a_h=
\frac{\mathbf U_{c,h}+h\mathbf J\mathbf U_{s,h}}{1-h^2},
\qquad
\Delta\mathbf b_h=
\frac{\mathbf U_{s,h}-h\mathbf J\mathbf U_{c,h}}{1-h^2}.
\tag{6.33}
$$

A nevező miatt az első rend külön eljárást igényelne, a választott $\{2,4,6\}$ halmazban ez nem jelent szingularitást. A lépéskorlátozás és a kedvezőbb korábbi eredmény megtartása a mérési zajból származó túlkorrekciót mérsékli.

## 6.5. Adatérvényesség és táblaképzés

A mérések két sorozatban, ugyanazzal az eljárással készültek, a bejárás pedig a kijelölt pontok teljes feldolgozása az előző bejárás tábláival kezdve. Az I. sorozat több pozitív ($750\ldots2000\ \text{min}^{-1}$) és két ellenkező forgásirányú ($-1000$, $-1750\ \text{min}^{-1}$) mérést tartalmaz. A II. sorozatban $1000\ \text{min}^{-1}$ mellett öt, $1500\ \text{min}^{-1}$ mellett négy egymásra épülő bejárás készült. A mérési maszk a $246$ kijelölt rácspont halmaza, nem a hullámformák minőségét vagy az optimalizáló konvergenciáját jelöli. Rácspontonkénti minőségi jelző nincs tárolva, ezért a sorozatok összevetése közös kijelölt, véges értékű pontokra korlátozódik.

A bilineáris interpoláció négy érvényes cellasarkot, a numerikus derivált mindkét szomszédot igényli, így a fluxus és deriváltja eltérő tartományon értékelhető. A reciprocitás modellfeltétel, nem a kereszttagok kiegyenlítésének indoka.

A zérus áramú harmonikus együtthatók a mérési küszöb miatt kezdeti nullák, nem a felharmonikusok hiányának bizonyítékai. Külön harmonikus érvényességi maszk nincs, ezért a változatlanul átvitt nullák a szomszédos cellák interpolációját torzíthatják.

## 6.6. Eredmények és a modell használhatósága

A referencia a II. sorozat $1000\ \text{min}^{-1}$ fordulatszámú ötödik bejárása, nem több mérésből kiválasztott legjobb felület. A szögátlagolt fluxus $d$ komponense $-6{,}103\ldots15{,}513\ \text{mWb}$, $q$ komponense $-14{,}154\ldots14{,}579\ \text{mWb}$ (12-27. ábra a 12.7. függelékben).

![6-3. ábra: Az azonosított differenciális induktivitások](<../abrak/figures/chapter6/fig_6_differential_inductance.png>)

*6-3. ábra: A referencia-bejárás szögátlagolt fluxusfelületeinek négy áramderiváltja. A központi differencia csak a két szükséges, $\pm20\ \text{A}$-es szomszéddal rendelkező pontokban értelmezett.*

A 6-3. ábrán $L_{dd}=28\ldots97\ \mu\text{H}$, $L_{qq}=35\ldots108\ \mu\text{H}$. A négy elem közös, $196$ pontos tartományában a determináns pozitív. Ez pontonkénti invertálhatóságot jelent, nem a teljes interpolált modell kondíciójának igazolását.

A legnagyobb $d$ tengelyű harmonikus amplitúdót a második rend adja ($0{,}746\ \text{mWb}$), a $q$ tengelyen a hatodik rend maximuma $0{,}902\ \text{mWb}$ (12-28. ábra).

Az utolsó két $1000\ \text{min}^{-1}$ bejárás között az átlagfluxus változása $51\ \mu\text{Wb}$, a tizenkét harmonikus együtthatóé $18\ \mu\text{Wb}$, de a helyi átlagfluxus-változás maximuma $284\ \mu\text{Wb}$. A változás nem minden lépésben monoton csökken.

E táblaváltozás nem az optimalizáló áramhibája, az ablakolt árammaradék a tárolt táblázatokból nem állítható elő, a konvergencia így nem igazolható. A fluxustérkép közvetett, nem független funkcionális próbáját a 9. és 10. fejezet becslői adják, mert ugyanazokat a táblákat használják.

A $d$ és $q$ komponens effektív eltérése a referencia-komponens közös pontokon számított effektív értékéhez ($8{,}7$, illetve $8{,}1\ \text{mWb}$) viszonyítva az I. sorozat $\pm1000\ \text{min}^{-1}$ iránypárjában $1{,}63\%$ és $1{,}79\%$, a II. sorozat negyedik bejárásának $1500$ és $1000\ \text{min}^{-1}$ párjában $1{,}73\%$ és $2{,}37\%$. Az eltérések a teljes mérési elrendezés érzékenységét jellemzik, az ellenállás, az inverter, a hőállapot és a kezdőérték hatását nem választják szét.

A kereszttagok referencia-bejárásbeli átlagos különbsége $5{,}6\ \mu\text{H}$. Az egyenértékű ellenállás-eltérés a (6.19)-ből vezethető le. Az azonosított fluxus $\hat{\boldsymbol\lambda}=\boldsymbol\lambda-(\delta R/\omega_e)\mathbf J\mathbf i$, a számított induktivitásmátrix ezért $\hat{\mathbf L}=\mathbf L-(\delta R/\omega_e)\mathbf J$, és $\hat L_{dq}-\hat L_{qd}=(L_{dq}-L_{qd})+2\delta R/\omega_e$. Reciprok mátrixnál az első tag zérus, így domináns áramarányos feszültséghibát feltételezve:

$$
\delta R_{\mathrm{eq}}
=\frac{\omega_e}{2}
\frac1{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
[\bar L_{dq}(\mathbf i)-\bar L_{qd}(\mathbf i)].
\tag{6.43}
$$

Az $\mathcal M$ a négy mátrixelem közös pontkészlete. A (6.19) szerinti $\delta R=R_{\mathrm{valós}}-R_{\mathrm{modell}}$ értelmezésben a kapott $+1{,}18\ \text{m}\Omega$ ($\omega_e=419\ \text{rad/s}$) azt jelenti, hogy a modell ellenállása kisebb a valósnál, vagyis a feszültségesés alulbecsült. Ez diagnosztikai jel, nem független ellenállásmérés. A II. sorozat másik sebességéhez képest közel $30\%$-os eltérés egyetlen állandó korrekció elégtelenségére utalhat, deriválási és mérési hiba is hozzájárulhat. Az azonosított térképek a munkapontfüggő viselkedés bemutatására alkalmasak, abszolút pontosságuk és harmonikus hiányaik külön kísérleti ellenőrzést igényelnek.

## Irodalomjegyzék

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019, doi: [10.1109/TPEL.2018.2856589](https://doi.org/10.1109/TPEL.2018.2856589).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[64]](https://doi.org/10.1109/TEC.2017.2704114)** S. Hall, F. J. Márquez-Fernández és M. Alaküla: „Dynamic Magnetic Model Identification of Permanent Magnet Synchronous Machines”. *IEEE Transactions on Energy Conversion*, 32(4), 1367–1375, 2017.
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018.
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006.
* **[[97]](https://doi.org/10.1109/TIA.2022.3151039)** A. Varatharajan, G. Pellegrino és E. Armando: „Kinetic-Rotor Self-Commissioning of Synchronous Machines for Magnetic Model Identification With Online Adaptation”. *IEEE Transactions on Industry Applications*, 58(3), 3578–3588, 2022.
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021.
* **[[99]](https://doi.org/10.1109/TEC.2023.3263353)** S. Wiedemann és C. M. Hackl: „Simultaneous Identification of Inverter and Machine Nonlinearities for Self-Commissioning of Electrical Synchronous Machine Drives”. *IEEE Transactions on Energy Conversion*, 38(3), 1767–1780, 2023.
