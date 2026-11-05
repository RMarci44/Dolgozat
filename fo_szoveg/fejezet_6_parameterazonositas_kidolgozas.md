# 6. Automatikus motorparaméter- és fluxusazonosítás

A fluxusalapú motorleírás kísérleti meghatározásának célja az ohmos feszültségesés, a permanensmágneses alapfluxus és a terhelésfüggő fluxuskapcsolódás elkülönítése. A kisáramú paraméterek önmagukban nem írják le a telítődő motor nagyáramú viselkedését, ezért az azonosítás a szögátlagolt fluxusfelületekre és a 2., 4. és 6. villamos szögrend együtthatóira is kiterjed.

## 6.1. Mérési elv és feltételek

A vizsgálat az egyik háromfázisú tekercsrendszer amplitúdóinvariáns $dq$ mennyiségeit használja. Az ellenállásmérést klímakamrában, az alapfluxus meghatározását külső hajtással forgatott motor üresjárási feszültségéből, a terhelt fluxusazonosítást pedig fordulatszámot tartó próbapadon végezték.

A mágneses leírásban a szögátlagolt fluxus és a térbeli felharmonikusok egyaránt az árammunkaponttól függenek:

$$
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[
\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)
\right],
\qquad \mathcal H=\{2,4,6\}.
\tag{6.1}
$$

A kisjelű áramválaszt a fluxuskapcsolódás áram szerinti Jacobi-mátrixa határozza meg:

$$
\mathbf L_{dq}
=\left.\frac{\partial\boldsymbol\lambda_{dq}}
{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{6.2}
$$

A fluxustérképes kísérleti módszerekben a munkapont-előállítás és a kiértékelés feszültségmodellje egyaránt meghatározó [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Az inverter nemlinearitása és az ellenállás bizonytalansága közvetlenül torzítja az azonosított fluxustérképet [[65]](https://doi.org/10.1109/TII.2017.2722470), a dinamikus modellazonosítás pedig a térképet az állandósult munkapontos méréstől eltérő gerjesztéssel is előállíthatja [[64]](https://doi.org/10.1109/TEC.2017.2704114). Beágyazott mágneses szinkronmotorhoz (IPMSM) a feszültségegyenletből kiinduló eljárás is ismert, amely a telítődést és a térbeli felharmonikusokat figyelembe veszi, az inverter nemlinearitását pedig felvett keresőtáblával kompenzálja [[98]](https://doi.org/10.1109/TPEL.2021.3084558).

Szabadon forgatható tengelynél a táblák külön mérőpad nélkül, váltakozó gyorsítási és lassítási sorozattal is azonosíthatók, az állórészfluxus és az ellenállás futás közbeni adaptálásával [[97]](https://doi.org/10.1109/TIA.2022.3151039). Az inverter feszültséghibája és a gép nemlineáris modellje rögzített forgórésznél, helyzetérzékelő nélkül, a mért fázisáramokból és a feszültségparancsokból együtt azonosítható [[99]](https://doi.org/10.1109/TEC.2023.3263353).

Az elrendezés Armando és munkatársai állandó fordulatszámú méréséhez áll közel [[63]](https://doi.org/10.1109/TIA.2013.2258876), de az áramot nem szabályozó állítja be: a becsült fluxusból képzett feszültségparancs hozza létre a munkapontot, az előírt és mért áram különbsége pedig módosítja a fluxusbecslést.

A tárolórács $18\times27$ pontos, tartományai $i_d=-260\ldots80\ \text{A}$ és $i_q=-260\ldots260\ \text{A}$, lépésköze $20\ \text{A}$. A fő mérési tartomány $246$ kijelölt pontból áll. Minden pontnál áramrámpa, beállás, átlagfluxus-, majd harmonikus azonosítás következik, szükség esetén hűtési szakasszal. A harmonikus szakasz $15\ \text{A}$-nél nagyobb céláramvektornál fut, ezen a rácson csak a zérus áramú pontot zárja ki.

A mintavételi ciklus $100\ \mu\text{s}$, négy póluspár és $1000\ \text{min}^{-1}$ mellett a három villamos periódust átfogó harmonikus ablak közel $45\ \text{ms}$.

## 6.2. Ellenállás és permanensmágneses alapfluxus

Két motor mindkét tekercsrendszerén, termikus beállás után három vonali ellenállást mértek négyvezetékes (Kelvin) elrendezésben, Gossen Metrawatt METRAHIT IM XTRA milliohmos műszerrel, $200\ \text{mA}$ mérőárammal ($30\ \text{m}\Omega$-os méréshatár, 6-1. ábra). Csillagkapcsolásnál például $R_A=(R_{AB}+R_{CA}-R_{BC})/2$, a három fázis átlaga pedig $(R_{AB}+R_{BC}+R_{CA})/6$.

![6-1. ábra: A vonali ellenállás mérése](<../abrak/figures/chapter6/fig_6_2a_resistance_measurement_photograph.png>)

*6-1. ábra: A vonali ellenállás négyvezetékes (Kelvin) mérése: a két szervokormány-motor és a műszer, kijelzőjén $13{,}03\ \text{m}\Omega$ vonali ellenállással.*

**6-1. táblázat: A klímakamrás mérés összevont fázisellenállásai és szórása.**

| Hőmérséklet | Fázisértékek száma | Átlag | Szórás (12 fázisérték) |
|:---:|:---:|:---:|:---:|
| $-40\,{}^\circ\text{C}$ | 12 | $4{,}966\ \text{m}\Omega$ | $0{,}067\ \text{m}\Omega$ |
| $22\,{}^\circ\text{C}$ | 12 | $6{,}467\ \text{m}\Omega$ | $0{,}038\ \text{m}\Omega$ |
| $85\,{}^\circ\text{C}$ | 12 | $7{,}799\ \text{m}\Omega$ | $0{,}060\ \text{m}\Omega$ |

A 6-1. táblázat három átlagára illesztett egyenes $22\,{}^\circ\text{C}$-on $6{,}403\ \text{m}\Omega$ értéket és $22{,}66\ \mu\Omega/\text{K}$ meredekséget ad ($R^2=0{,}9985$). Az azonosítóban alkalmazott $6{,}43\ \text{m}\Omega$ referencia és $22{,}4\ \mu\Omega/\text{K}$ meredekség a korábbi, kerekített regresszióból ($R_s(T)=0{,}0224\,T+5{,}94\ \text{m}\Omega$) származik ($0{,}4\%$ és $1{,}1\%$ eltérés). A gyártói adatlap $20\,{}^\circ\text{C}$-ra $6{,}19\ \text{m}\Omega$ fázisellenállást és $0{,}393\ \%/\text{K}$ hőfoktényezőt ad meg ($22\,{}^\circ\text{C}$-on $6{,}239\ \text{m}\Omega$, a mért átlagtól $3{,}7\%$, az illesztéstől $2{,}6\%$ eltéréssel). A szakaszonkénti meredekség $-40\ldots22\,{}^\circ\text{C}$ között $24{,}2$, $22\ldots85\,{}^\circ\text{C}$ között $21{,}1\ \mu\Omega/\text{K}$ ($-13\%$), szemben az adatlapi $24{,}3\ \mu\Omega/\text{K}$-nel (B típusú bizonytalanság: 6.3. alfejezet).

![6-2. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből](<../abrak/figures/chapter6/fig_6_resistance_temperature.png>)

*6-2. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből. A színes pontok az egyes motorok és tekercsrendszerek fázisátlagait jelölik (a jelmagyarázat sorszámmal azonosítja őket). A hibasáv a fázisértékek szórása, az egyenes a három összevont hőmérsékleti átlagra illesztett modell, a rombusz az azonosító $22\,{}^\circ\text{C}$-os referenciája.*

Az azonosító teljes ohmos modellje $R_\Sigma=R_s+R_{\mathrm{csatl}}+R_{\mathrm{FET}}$: a csatlakozási tag $0{,}60\ \text{m}\Omega$ ($22\,{}^\circ\text{C}$), a félvezető-tag $0{,}80\ \text{m}\Omega$ ($25\,{}^\circ\text{C}$, adatlapi maximum), az eredő $22\,{}^\circ\text{C}$-on $7{,}821\ \text{m}\Omega$. A két tag meredeksége ($0{,}78$ és $3{,}0\ \mu\Omega/\text{K}$) a kezdeti $0{,}20\ \text{m}\Omega$ csatlakozási ellenállásból ($0{,}39\ \%/\text{K}$-nel) és a tipikus $0{,}60\ \text{m}\Omega$ félvezető-ellenállásból ($0{,}50\ \%/\text{K}$-nel) származik (az emelt alapértékekhez tartozó $2{,}34$ és $4{,}0\ \mu\Omega/\text{K}$-hez képest $85\,{}^\circ\text{C}$-on $0{,}16\ \text{m}\Omega$ az eltérés). Az üzemi kompenzáció a két kártyahőmérséklet-jel maximumát $0{,}125$ szűrőegyütthatóval használja. A négy fázisellenállás-értéket a 6-2. táblázat különíti el.

**6-2. táblázat: A dolgozatban használt fázisellenállás-értékek ($22\,{}^\circ\text{C}$-on).**

| Érték | Jelentés | Hol szerepel |
|:---:|:---|:---|
| $6{,}467\ \text{m}\Omega$ | A klímakamrás mért átlag (12 fázisérték) | 6-1. táblázat |
| $6{,}43\ \text{m}\Omega$ | Az azonosító állórészmodelljének referenciája | 6.2. alfejezet, 5.1.1. alfejezet |
| $7{,}64\ \text{m}\Omega$ | A szabályozóváltozat kalibrált fázisellenállása (csatlakozásokkal és félvezető-híddal) | 5.1.1. alfejezet, szimulációs modell |
| $7{,}821\ \text{m}\Omega$ | Az azonosító teljes ohmos modellje, $R_\Sigma=R_s+R_{\mathrm{csatl}}+R_{\mathrm{FET}}$ | 6.2. alfejezet |

Üresjárásban az alapfluxus a feszültség alapkomponenséből számítható:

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

**Mérési bizonytalanság.** A B típusú becslés a mérőlánc ismert korlátaiból készül, egyenletes eloszlást feltételezve ($u=a/\sqrt3$, kiterjesztve $U=2u$), és nem azonos az ismételhetőségi szórással (6.2. alfejezet). A 6-3. táblázat csak ismert bemenetekkel számol, ezért az eredmény alsó becslés. Az áramhiba a (6.17) szerint $\Delta\boldsymbol\lambda\approx\mathbf S^{-1}\delta\mathbf i$ módon, az ellenállás hibája a (6.19) szerint épül be a fluxusba. A (6.10) feszültségegyensúlyból $\mathbf S^{-1}\approx\mathbf L_{dq}-(R_\Sigma/\omega_e)\mathbf J$, így $1000\ \text{min}^{-1}$-en ($L_{qq,\max}=108\ \mu\text{H}$, $R_\Sigma/\omega_e\approx19\ \mu\text{H}$) az $\|\mathbf S^{-1}\|\approx0{,}11\ \text{mH}$ közelítés adódik.

**6-3. táblázat: Az $R_s$ és a fluxuslépés B típusú bemenetei ($1000\ \text{min}^{-1}$, $i=260\ \text{A}$).**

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

A kereszttagok referencia-bejárásbeli átlagos különbsége $5{,}6\ \mu\text{H}$. Az egyenértékű ellenállás-eltérés a (6.19)-ből vezethető le. Az azonosított fluxus $\hat{\boldsymbol\lambda}=\boldsymbol\lambda-(\delta R/\omega_e)\mathbf J\mathbf i$, a számított tenzor ezért $\hat{\mathbf L}=\mathbf L-(\delta R/\omega_e)\mathbf J$, és $\hat L_{dq}-\hat L_{qd}=(L_{dq}-L_{qd})+2\delta R/\omega_e$. Reciprok tenzornál az első tag zérus, így domináns áramarányos feszültséghibát feltételezve:

$$
\delta R_{\mathrm{eq}}
=\frac{\omega_e}{2}
\frac1{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
[\bar L_{dq}(\mathbf i)-\bar L_{qd}(\mathbf i)].
\tag{6.43}
$$

Az $\mathcal M$ a négy tenzorelem közös pontkészlete. A (6.19) szerinti $\delta R=R_{\mathrm{valós}}-R_{\mathrm{modell}}$ értelmezésben a kapott $+1{,}18\ \text{m}\Omega$ ($\omega_e=419\ \text{rad/s}$) azt jelenti, hogy a modell ellenállása kisebb a valósnál, vagyis a feszültségesés alulbecsült. Ez diagnosztikai jel, nem független ellenállásmérés. A II. sorozat másik sebességéhez képest közel $30\%$-os eltérés egyetlen állandó korrekció elégtelenségére utalhat, deriválási és mérési hiba is hozzájárulhat. Az azonosított térképek a munkapontfüggő viselkedés bemutatására alkalmasak, abszolút pontosságuk és harmonikus hiányaik külön kísérleti ellenőrzést igényelnek.

## Irodalomjegyzék

* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019, doi: [10.1109/TPEL.2018.2856589](https://doi.org/10.1109/TPEL.2018.2856589).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[64]](https://doi.org/10.1109/TEC.2017.2704114)** S. Hall, F. J. Márquez-Fernández és M. Alaküla: „Dynamic Magnetic Model Identification of Permanent Magnet Synchronous Machines”. *IEEE Transactions on Energy Conversion*, 32(4), 1367–1375, 2017.
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018.
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006.
* **[[97]](https://doi.org/10.1109/TIA.2022.3151039)** A. Varatharajan, G. Pellegrino és E. Armando: „Kinetic-Rotor Self-Commissioning of Synchronous Machines for Magnetic Model Identification With Online Adaptation”. *IEEE Transactions on Industry Applications*, 58(3), 3578–3588, 2022.
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021.
* **[[99]](https://doi.org/10.1109/TEC.2023.3263353)** S. Wiedemann és C. M. Hackl: „Simultaneous Identification of Inverter and Machine Nonlinearities for Self-Commissioning of Electrical Synchronous Machine Drives”. *IEEE Transactions on Energy Conversion*, 38(3), 1767–1780, 2023.
