# 6. Automatikus motorparaméter- és fluxusazonosítás

Az 5. fejezetben felépített motorleírás és mezőorientált szabályozás a fluxuskapcsolódás áram- és szögfüggésére támaszkodik. Az azonosítás feladata e kapcsolat mérési meghatározása. A kisáramú alapparaméterek mellett olyan táblázatos motorleírás szükséges, amely a nagyobb terhelésnél kialakuló telítődést, a tengelyek közötti kereszttelítődést és a térbeli fluxus felharmonikusokat is tartalmazza.

A fejezet gondolatmenete az alapmérésektől a teljes fluxustérképig halad. A hőmérsékletfüggő állórész-ellenállás meghatározását a permanensmágneses alapfluxus üresjárási mérése és az automatikus fluxusazonosítás eredményével való összevetése követi. Az automatikus eljárás előírt fordulatszám mellett, az áramhiba alapján módosítja az átlagos és a szögfüggő fluxuskomponenseket. Az eredményeket az áramrácson tárolt fluxusfelületek, azok differenciális induktivitás tenzora és az egymásra épülő rácsbejárások összehasonlítása foglalja rendszerbe.

## 6.1. Azonosítási célok és mérési feltételek

### 6.1.1. Az azonosítandó motorleírás

A vizsgált EPS-motor két háromfázisú tekercsrendszerrel rendelkezik. Az alábbi villamos összefüggések egy tekercsrendszerre vonatkoznak, összhangban az 5.1. alfejezet modelljével. A $dq$ mennyiségek amplitúdóinvariáns transzformációból származnak. Szinuszos üzemben az áramvektor normája a fázisáram csúcsértékét adja. Az áramrács adatai ezt az amplitúdóinvariáns skálázást követik. A mechanikai és a villamos szögsebesség kapcsolata $\omega_e=p\omega_m$, a vizsgált motor póluspárszáma $p=4$.

A teljes fluxuskapcsolódás a szögátlag és a periodikus komponensek összege:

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

Itt $\bar{\boldsymbol\lambda}=[\bar\lambda_d,\bar\lambda_q]^T$ a szögfüggetlen rész, $\mathbf a_h$ és $\mathbf b_h$ pedig a $h$-adik villamos szögrend két kételemű Fourier-együtthatója. A felharmonikus rend a villamos szögre vonatkozik. A mechanikai fordulathoz viszonyított frekvencia a póluspárszámmal számítható át. Egy rácspontban két átlagos fluxusérték és rendenként négy skalár együttható írja le a modellt.

Az azonosítás háromféle információt kapcsol össze. Az ellenállásmérés az ohmos feszültségesést határozza meg. Az üresjárási mérés a zérus áramú munkapont permanensmágneses alapfluxusát az automatikus fluxusazonosítástól független mérőlánccal határozza meg. Az automatikus eljárás a terhelt munkapontokhoz tartozó fluxusértékeket keresi meg. A differenciális induktivitás tenzor az így kapott fluxuskapcsolódás áram szerinti deriváltja, ezért ugyanannak a motorleírásnak a része:

$$
\mathbf L_{\mathrm{diff}}(\mathbf i_{dq},\theta_e)
=\left.
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}}
\right|_{\theta_e}
=
\begin{bmatrix}
L_{dd}&L_{dq}\\
L_{qd}&L_{qq}
\end{bmatrix}.
\tag{6.2}
$$

Ez a kapcsolat közös paraméteralapot ad a munkaponti fluxus és a kisjelű áramválasz leírásához. A szabályozásban alkalmazott előrecsatolásnak a fluxusértékekre, a gyors áramválasz és a későbbi szenzor nélküli becslés egyes lépéseinek pedig a lokális deriváltakra van szüksége.

### 6.1.2. Szakirodalmi háttér és módszerválasztás

A fluxustérkép kísérleti meghatározásának két fő kérdése, hogyan állíthatók elő a vizsgálandó árammunkapontok, és hogyan számítható ki a hozzájuk tartozó fluxus a mért adatokból. Odhano és munkatársai a hajtások paraméterazonosítási és önbeállítási eljárásairól adnak átfogó képet [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Az alábbi összevetés ezen belül a teljes fluxuskapcsolódást meghatározó módszerekre összpontosít, összhangban Meessen és munkatársai fluxuskapcsolódás-alapú paraméterértelmezésével [[62]](https://doi.org/10.1109/TMAG.2008.2001419).

Armando és munkatársai külső hajtással állandó fordulatszámon forgatják a vizsgált motort, az árammunkapontokat pedig áramszabályozóval állítják be [[63]](https://doi.org/10.1109/TIA.2013.2258876). A mágneses karakterisztikát az így létrehozott munkapontokban felvett villamos mennyiségekből határozzák meg. Ebben az elrendezésben a fordulatszám és az áram külön szabályozható, ezért a terhelési pontok azonos fordulatszámon vizsgálhatók. A kiértékelés az állórész-ellenállás, az inverter feszültségesése és a hőmérséklet hatását is figyelembe veszi.

Hall és munkatársai ezzel szemben gyorsító és fékező áramgerjesztést alkalmaznak [[64]](https://doi.org/10.1109/TEC.2017.2704114). A mágneses modell azonosításához a forgó tömeg tehetetlenségét és a változó fordulatszám mellett felvett adatokat használják. A két megközelítés közötti lényeges különbség tehát a mérés üzemi állapota: Armando eljárása beállt munkapontokra, Hall eljárása a gyorsítás és fékezés közbeni motorválaszra épül.

A fluxus meghatározására optimalizálási módszer is alkalmazható. Liu és munkatársai olyan fluxustérképet keresnek, amely a választott becslési modellben a mért adatokhoz illeszkedik [[65]](https://doi.org/10.1109/TII.2017.2722470). A modell felírásában külön kezelik az áramköri ellenállás és az inverter nemlinearitásának hatását. Ez a munka arra mutat példát, hogy a térkép azonosításában nemcsak a mérési pontok létrehozása, hanem a feszültségmodell megválasztása is meghatározó. Az ellenállás és az inverter feszültséghibája ugyanis a becsült fluxusértékeket is módosíthatja.

A dolgozatban alkalmazott automatikus fluxusazonosítás mérési elrendezése Armando módszeréhez áll közel: a tesztpadi hajtás közel állandó fordulatszámot tart. A munkapont létrehozásában azonban eltér tőle. Az áramszabályozó helyett a becsült fluxusból képzett feszültségparancs határozza meg a motor áramát, és az előírt, illetve a mért áram különbsége alapján módosul a fluxusbecslés. Az áramhiba így a keresett motorparaméterek korrekcióját vezérli. Liu eljárásával az optimalizáláson alapuló becslés jelenti a közös vonást, nem az alkalmazott becslési modell vagy a korrekció számításának azonossága. A fő különbségeket a 6-1. táblázat foglalja össze.

**6-1. táblázat: A szakirodalmi azonosítási módszerek és az alkalmazott automatikus fluxusazonosítás összevetése.**

| Eljárás | Gerjesztés és mérési állapot | Az azonosítás alapja |
|:---|:---|:---|
| Armando és munkatársai [[63]](https://doi.org/10.1109/TIA.2013.2258876) | Állandó fordulatszám, áramszabályozott munkapontok | A beállt munkapontokban mért villamos mennyiségek |
| Hall és munkatársai [[64]](https://doi.org/10.1109/TEC.2017.2704114) | Gyorsító és fékező áramgerjesztés | Változó fordulatszám mellett felvett adatok |
| Liu és munkatársai [[65]](https://doi.org/10.1109/TII.2017.2722470) | Több terhelési munkapont adatai | A mérési adatokhoz illeszkedő fluxustérkép optimalizálása |
| A dolgozat automatikus fluxusazonosítási eljárása | Állandó fordulatszám, fluxusbecslésből képzett feszültségparancs | A fluxusbecslés módosítása az áramhiba alapján |

Az automatikus fluxusazonosítás választását a rendelkezésre álló, fordulatszámot tartó tesztpad és a közös áramrácson meghatározandó átlagos és szögfüggő fluxuskomponensek indokolják. Az átlagos áramhiba a szögátlagolt fluxus, a forgórészhelyzethez kötött periodikus áramhiba pedig a felharmonikus együtthatók korrekciójához szolgáltat információt. A következő pont a mérési feltételeket és a feszültségmodell hibáinak hatását tárgyalja.

### 6.1.3. Mérési munkapont és hibaforrások

Az azonosítás során a tesztpadi hajtás közel állandó mechanikai fordulatszámot tart. A forgórészhelyzet mérése adja a koordinátatranszformáció és a szög szerinti kiértékelés referenciáját. Az azonosítás ezért ebben a szakaszban helyzetérzékelővel történik. A későbbi szenzor nélküli működéshez szükséges modell előállítása és a szenzor nélküli becslés üzemi vizsgálata két külön feladat.

Egy kiválasztott rácspontban $\mathbf i_{dq}^{*}$ állandó céláram. A feszültségparancs nyitott hurkú alkalmazása mellett a mért áramot az aktuális fluxusbecslés, a motor, az inverter és a mérési lánc együttesen határozza meg. Az átlagos fluxus korrigálása előtt beállási szakasz következik, és a kiértékelés villamos fordulatokra kiterjedő mintákat használ. Ezzel az áramátlag kevésbé függ attól, hogy a mérési ablak melyik forgórészhelyzetnél indult.

A teljes hajtás ohmos modelljét és a motor saját állórész-ellenállását külön kell kezelni:

$$
R_\Sigma=R_s+R_{\mathrm{csatl}}+R_{\mathrm{FET}},
\tag{6.3}
$$

ahol $R_{\mathrm{csatl}}$ a csatlakozások, $R_{\mathrm{FET}}$ pedig a vezető félvezetők egyenértékű ellenállását jelöli. Ez az összevonás a vezetési veszteségek egyszerűsített leírása. A holtidőből, a kapcsolási időkből és a jelfolyam késleltetéséből származó feszültséghiba más jellegű, ezért nem minden inverterhatás helyettesíthető egy ellenállással. A holtidő feszültségképzésre gyakorolt hatásával és kompenzációjával Choi és Sul foglalkozik [[26]](https://doi.org/10.1109/63.486169).

A módszer használható tartományát az áramkorlát, a rendelkezésre álló feszültség, a fordulatszám-tartás és a hőmérséklet együtt szabja meg. A forgási feszültségre épülő fluxusazonosításhoz nemzérus sebesség szükséges. A mérési folyamat az üzemi feltételeket a rácspontok kiértékelése közben is felügyeli.

A kísérlet kijelölt árammunkapontok egymás utáni bejárására épül. A tárolórács $18\times27$ pontos, tartományai $i_d=-260\ldots80\ \text{A}$ és $i_q=-260\ldots260\ \text{A}$, mindkét irányban $20\ \text{A}$ lépésközzel. A $486$ tárolóhely közül a fő mérési tartomány $246$ kijelölt pontot tartalmaz. A tárolórács téglalap alakja nem jelenti valamennyi sarokpont üzemi megengedhetőségét.

A rácspont kiválasztásakor a korábban tárolt becslés adhat kezdőértéket. Ezt a referencia felfuttatása és a beállás követi. Az átlagos fluxus azonosítása után a harmonikus szakasz következik, ha az előírt áramvektor nagysága meghaladja a $15\ \text{A}$ küszöböt. Ennél kisebb áramnál az inverter nemlineáris feszültséghibája a harmonikus áramválasszal összemérhető, ezért ott csak az átlagos fluxus azonosítása történik meg. A $20\ \text{A}$ lépésközű rácson ez kizárólag a zérus áramú pontot érinti. Az eredménymentés és az áram leépítése után a folyamat a következő pontra lép, szükség esetén hűtési szakaszt közbeiktatva. A 6.3–6.4. pont e két azonosítási szakasz számításait vezeti le, a 6.5. pont pedig az adatkezelést és a folyamat időzítését részletezi.

## 6.2. Ellenállás és permanensmágneses fluxuskapcsolódás

### 6.2.1. Az állórész-ellenállás hőmérsékletfüggése

Az ellenállásmérés két EPS-motor mindkét háromfázisú tekercsrendszerére kiterjedt. A mérés klímakamrában, $-40\,{}^\circ\text{C}$, $22\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ hőmérsékleten, a motor termikus beállását követően történt. A mérési sorozatban tekercsrendszerenként az $AB$, $BC$ és $CA$ kapcsok közötti ellenállás szerepel.

Csillagkapcsolású, külön hozzá nem férhető csillagpont esetén a vonali ellenállások két fázis soros eredői. A fázisok ellenállása ezért a három vonali mérésből külön-külön is meghatározható:

$$
\begin{aligned}
R_A&=\frac{R_{AB}+R_{CA}-R_{BC}}{2},\\
R_B&=\frac{R_{AB}+R_{BC}-R_{CA}}{2},\\
R_C&=\frac{R_{BC}+R_{CA}-R_{AB}}{2}.
\end{aligned}
\tag{6.4}
$$

A három fázis átlagára ebből $\bar R_s=(R_{AB}+R_{BC}+R_{CA})/6$ adódik. Így egy hőmérsékleten négy tekercsrendszer tizenkét fázisértéke áll rendelkezésre. Az összevont átlag a mért példányok közös ellenállásmodelljét adja, a fázisok és a példányok közötti eltérést pedig a szórás jellemzi. A három hőmérsékleten kapott átlagokat a 6-2. táblázat foglalja össze.

**6-2. táblázat: A két motor négy tekercsrendszeréből meghatározott átlagos fázisellenállás.**

| Hőmérséklet | Az átlagban szereplő fázisértékek száma | Átlagos fázisellenállás |
|:---:|:---:|:---:|
| $-40\,{}^\circ\text{C}$ | 12 | $4{,}966\ \text{m}\Omega$ |
| $22\,{}^\circ\text{C}$ | 12 | $6{,}467\ \text{m}\Omega$ |
| $85\,{}^\circ\text{C}$ | 12 | $7{,}799\ \text{m}\Omega$ |

A három hőmérsékleti átlagra illesztett lineáris modell:

$$
R_s(T)=R_{s,22}+\beta_s(T-22\,{}^\circ\text{C}),
\qquad
R_{s,22}=6{,}4029\ \text{m}\Omega,
\qquad
\beta_s=22{,}659\ \mu\Omega/\text{K}.
\tag{6.5}
$$

A $R_{s,22}$ az illesztett egyenes $22\,{}^\circ\text{C}$-hoz tartozó értéke, ezért nem azonos a középső hőmérsékleten mért $6{,}467\ \text{m}\Omega$ átlaggal. A modell együttesen közelíti mindhárom hőmérsékleti pontot. A relatív hőmérsékleti együttható az illesztésből $\alpha_{s,22}=\beta_s/R_{s,22}=0{,}003539\ \text{K}^{-1}$. Ez a vizsgált tekercsrendszerekből kapott effektív érték, nem általános anyagállandó.

A 6-1. ábra a mért átlagokat és az illesztést közös tengelyrendszerben mutatja. Az ellenállás a hideg és a meleg mérési pont között megközelítőleg $57\%$-kal növekszik. Az azonosítás feszültségmodelljében ezért a szobahőmérsékleten megadott egyetlen ellenállás a teljes vizsgált hőmérséklet-tartományra nem elegendő.

![6-1. ábra: Az EPS-motor fázisellenállásának hőmérsékletfüggése](<abrak/figures/chapter6/fig_6_resistance_temperature.png>)

*6-1. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből. A színes pontok az egyes tekercsrendszerek három fázisának átlagai, M1 és M2 a motorokat, T1 és T2 a tekercsrendszereket jelöli. A hibasáv a tizenkét fázisérték mintaszórása, ezért a fázisok és a példányok közötti különbséget jellemzi. Az illesztés a három összevont hőmérsékleti átlagot használja, a referencia-beállítás külön jelölést kap.*

Az azonosító hajtás állórész-ellenállásmodellje erre a klímakamrás mérési sorozatra épül. A feszültségmodellben $6{,}43\ \text{m}\Omega$ referencia-fázisellenállás szerepel $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$ hőmérsékleti meredekséggel. A mért karakterisztika így a hőmérsékletfüggő ohmos feszültségesés számításának alapját adja. Az ellenállásmodell fluxusbecslésben betöltött szerepét a 6.3.4. pont számszerűsíti.

Az azonosító referenciaértéke különbözik az 5-2. táblázat szabályozói modelljének $7{,}64\ \text{m}\Omega$ értékétől. A két modell paraméterezését és az eltérés értelmezési korlátját az 5.1.1. szakasz ismerteti. A klímakamrás mérési átlag, az illesztett egyenes és a konfigurációs referenciaértékek így eltérő mennyiségeket jellemeznek.

A vezetési veszteségek modellje az állórész, a csatlakozások és a félvezetők hőmérsékletfüggését összeadja. A megvalósított azonosítás az adott teljesítményfokozat két hőmérsékleti jelének nagyobb, szűrt értékét használja ehhez. Ez a hajtás termikus állapotának rendelkezésre álló jelzője. A klímakamrás, beállt motorhőmérséklethez tartozó karakterisztika és a működés közben használt teljesítményfokozat-hőmérséklet szerepe így különválik, különösen gyors felmelegedéskor.

### 6.2.2. A permanensmágneses alapfluxus meghatározása

Az alapfluxus meghatározása az 5.1. alfejezetben bevezetett $dq$ feszültségegyenletekből vezethető le: $u_d=R_s i_d+\dot\lambda_d-\omega_e\lambda_q$ és $u_q=R_s i_q+\dot\lambda_q+\omega_e\lambda_d$.

Nyitott kapcsú, külső hajtással forgatott motor esetén $i_d=i_q=0$. A fluxus alapkomponense a forgórészhez kötött koordinátarendszerben $\lambda_{d,1}=\Psi_{\mathrm{PM}}$ és $\lambda_{q,1}=0$, időderiváltjuk zérus. Behelyettesítéssel $u_{d,1}=0$ és $u_{q,1}=\omega_e\Psi_{\mathrm{PM}}$ adódik. Az amplitúdóinvariáns transzformáció miatt a feszültség alapkomponensének $dq$ vektornormája a fázisfeszültség csúcsértékét adja. Közel állandó fordulatszámon ezért:

$$
E_{1,\mathrm{ph,pk}}=|\omega_e|\Psi_{\mathrm{PM}},
\qquad
\omega_e=\frac{2\pi p n}{60}.
\tag{6.6}
$$

Itt $\Psi_{\mathrm{PM}}$ a permanensmágneses fluxuskapcsolódás alapkomponensének amplitúdója, $E_{1,\mathrm{ph,pk}}$ az indukált fázisfeszültség alapkomponensének csúcsértéke, $p$ a póluspárszám, $n$ a mechanikai fordulatszám $\text{min}^{-1}$ egységben, $\omega_e$ pedig a villamos körfrekvencia $\text{rad/s}$ egységben. Az abszolútérték a forgásiránytól független amplitúdót fejezi ki.

A feszültségjelölésekben az $1$ index az alapfrekvenciás komponenst, a $\mathrm{ph}$ a fázisfeszültséget, a $\mathrm{LL}$ a két fáziskapocs között mért vonali feszültséget jelenti. A $\mathrm{pk}$ a csúcsértékre, a $\mathrm{rms}$ az effektív értékre utal.

Szimmetrikus háromfázisú alapkomponensnél a $120^\circ$-kal eltolt fázisfeszültségek különbségéből $E_{1,\mathrm{LL,pk}}=\sqrt{3}\,E_{1,\mathrm{ph,pk}}$ adódik. A szinuszos alapkomponens csúcsértéke az effektív érték $\sqrt{2}$-szerese. Vonali feszültség mérésénél ezért:

$$
\Psi_{\mathrm{PM}}
=\frac{E_{1,\mathrm{LL,pk}}}{\sqrt{3}\,|\omega_e|}
=\frac{\sqrt{2}\,E_{1,\mathrm{LL,rms}}}{\sqrt{3}\,|\omega_e|}.
\tag{6.7}
$$

A teljes jel effektív értéke a felharmonikusokat is tartalmazza, ezért a fluxusbecsléshez az alapkomponenst kell elkülöníteni. Ehhez a mintavételezett feszültségre állandó tag, valamint szinusz- és koszinuszkomponens illeszthető:

$$
v(t_k)\approx v_0+c_1\cos(\omega_e t_k)+s_1\sin(\omega_e t_k),
\qquad
E_{1,\mathrm{pk}}=\sqrt{c_1^2+s_1^2}.
\tag{6.8}
$$

Itt $t_k$ a $k$-adik minta időpontja, $v(t_k)$ a mért feszültség, $v_0$ az egyenkomponens, $c_1$ és $s_1$ pedig az alapkomponens illesztett koszinusz- és szinuszegyütthatója. Az $E_{1,\mathrm{pk}}$ az illesztett alapkomponens csúcsértéke, amely a mérési bekötés szerint fázis- vagy vonali feszültséghez tartozik.

Az EPS-motor üresjárási indukált feszültségét két oszcilloszkópos mérési sorozat rögzítette. A kiértékelés a differenciálszondás sorozat három jelét vonali, a kisfordulatszámú sorozat három jelét fázisfeszültségként, az exportált értékeket volt egységben értelmezi. A (6.8) illesztés maradékának effektív értéke az alapkomponensének legfeljebb $4\%$-a, $250\ \text{min}^{-1}$ felett $1{,}5\%$ alatti. A feldolgozás kihagyja azokat a legkisebb fordulatszámú felvételeket, amelyekben a maradék vagy a három csatorna összegének effektív értéke az alapkomponens $10\%$-át meghaladja.

A differenciálszondás sorozat $18$ felvétele $250\ldots4500\ \text{min}^{-1}$ között a (6.7) alapján $12{,}521\ldots12{,}646\ \text{mWb}$, a kisfordulatszámú sorozat $15$ felvétele $8\ldots4400\ \text{min}^{-1}$ között a (6.6) alapján $12{,}457\ldots12{,}682\ \text{mWb}$ alapfluxust ad. A szélső értékek eltérése $1{,}8\%$. A 6-2. ábra mindkét sorozat eredményét az automatikus fluxusazonosítás zérus áramú értékével együtt mutatja.

![6-2. ábra: A permanensmágneses alapfluxus az üresjárási mérésekből](<abrak/figures/chapter6/fig_6_pm_flux_speed.png>)

*6-2. ábra: Az üresjárási indukált feszültség alapharmonikusából számított permanensmágneses fluxus a mechanikai fordulatszám függvényében, logaritmikus fordulatszám-tengellyel. A körök a vonali feszültséget mérő differenciálszondás, a négyzetek a fázisfeszültséget mérő kisfordulatszámú sorozatot jelölik. A szaggatott vonal az automatikusan azonosított fluxustábla zérus áramú $\bar\lambda_d$ értéke. A függőleges tengely a különbségek láthatósága érdekében szűk, $\pm2\%$ körüli tartományt mutat.*

Az automatikusan azonosított fluxustábla zérus áramú pontjában a II. mérési sorozat $1000\ \text{min}^{-1}$ fordulatszámú, ötödik rácsbejárása után $\bar\lambda_d=12{,}482\ \text{mWb}$ és $\bar\lambda_q=0{,}065\ \text{mWb}$ szerepel. Az átlagfluxus normája, $|\bar{\boldsymbol\lambda}|$, az üresjárási alapfluxussal összevethető mennyiség. Az $1000\ \text{min}^{-1}$-ig terjedő tartomány átlaga a differenciálszondás sorozatban $12{,}535\ \text{mWb}$, a kisfordulatszámú sorozatban $12{,}673\ \text{mWb}$. Ezek az automatikusan azonosított értéknél $0{,}43\%$-kal, illetve $1{,}53\%$-kal nagyobbak.

Az alkalmazott feszültségértelmezés mellett az üresjárási kiértékelés $\Psi_{\mathrm{PM}}=12{,}5\ldots12{,}7\ \text{mWb}$ alapfluxust ad, amelytől az automatikus fluxusazonosítás zérus áramú értéke $1{,}6\%$-on belül tér el.

A terhelt munkapontok átlagos és szögfüggő fluxuskomponenseinek azonosítását a 6.3. és 6.4. alfejezet tárgyalja.

## 6.3. Az átlagos fluxus automatikus azonosítása

### 6.3.1. A mérési egyenlet és az áramhiba

Az 5.1. alfejezet feszültségegyenletét a hajtás egyenértékű ohmos tagjával felírva:

$$
\mathbf u_{dq}
=R_\Sigma\mathbf i_{dq}
+\mathbf L_{\mathrm{diff}}\frac{d\mathbf i_{dq}}{dt}
+\omega_e\left(
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol\lambda_{dq}
\right),
\qquad
\mathbf J=
\begin{bmatrix}0&-1\\1&0\end{bmatrix}.
\tag{6.9}
$$

A mérési pont célállapotában a $dq$ áram közel állandó. Az átlagos fluxus és a szögátlagolt feszültségparancs kapcsolata:

$$
\bar{\mathbf u}_{dq}^{*}
=R_\Sigma\mathbf i_{dq}^{*}
+\omega_e\mathbf J\hat{\bar{\boldsymbol\lambda}},
\qquad
\bar u_d^{*}=R_\Sigma i_d^{*}-\omega_e\hat{\bar\lambda}_q,
\qquad
\bar u_q^{*}=R_\Sigma i_q^{*}+\omega_e\hat{\bar\lambda}_d.
\tag{6.10}
$$

A kalap az azonosítás aktuális becslését jelöli. A korábban rendelkezésre álló szögfüggő becslés a mérés közben kiinduló harmonikus kompenzációként is szerepelhet. Ennek teljes feszültségkapcsolatát a 6.4. alfejezet tárgyalja, míg itt az átlagos komponens korrekciója a feladat. Az ohmos tag a mért áram helyett az előírt áramot tartalmazza, mivel az eljárás célja éppen ennek a munkapontnak a létrehozása. Ha a fluxusbecslés megfelelő, a kialakuló áramátlag az előírt értékhez közelít. Az optimalizálási hiba:

$$
\mathbf e_I
=\mathbf i_{dq}^{*}-\langle\mathbf i_{dq,\mathrm m}\rangle,
\qquad
\langle\mathbf i_{dq,\mathrm m}\rangle
=\frac{1}{N}\sum_{k=1}^{N}\mathbf i_{dq,\mathrm m,k}.
\tag{6.11}
$$

A minták a beállási szakaszt követő villamos szögablakból származnak. Közel állandó fordulatszámnál az időben egyenletes minták átlaga a szög szerinti átlagot is közelíti. A mintaszámot az ablak tényleges villamos szögelfordulása határozza meg, nem egy minden sebességre azonos számú mintából álló blokk.

A 6-3. ábra az átlagfluxus azonosítási hurkát mutatja. Az aktuális fluxusbecslésből a (6.10) szerint feszültségparancs készül, amelynek hatására a motorban áram alakul ki. A beállás után mért áramátlagot a (6.11) szerint az előírt áramhoz hasonlítja az eljárás. Az áramhibát csökkentő $\Delta\boldsymbol\lambda$ korrekció meghatározásához a $\mathbf S\Delta\boldsymbol\lambda\approx\mathbf e_I$ lokális kapcsolat szolgál alapul. Az érzékenység mérését és a korrekció számítását a következő két pont részletezi.

![6-3. ábra: Az áramhiba-alapú fluxusazonosítás elvi felépítése](<abrak/figures/chapter6/fig_6_autotune_principle.png>)

*6-3. ábra: Az automatikus átlagfluxus-azonosítás hurka. Az áramreferencia a feszültségparancs képzésében és az áramhiba számításában is szerepel. A $\mathbf S$ mátrix a fluxusbecslés megváltoztatására adott áramátlag-választ írja le, a felső $+$ jel a frissített becslést jelöli. A tesztpadi hajtás a fordulatszámot tartja, a mért forgórészhelyzet adja a koordinátatranszformáció szögreferenciáját. A felharmonikus komponensek korrekcióját a 6.4. alfejezet tárgyalja.*

### 6.3.2. A lokális áram–fluxus érzékenység mérése

A fluxuskorrekció irányát a becslési paraméterekre vett lokális áramérzékenység határozza meg:

$$
\mathbf S
=
\frac{\partial\langle\mathbf i_{dq,\mathrm m}\rangle}
{\partial\hat{\bar{\boldsymbol\lambda}}}
=
\begin{bmatrix}
\dfrac{\partial\langle i_d\rangle}{\partial\hat{\bar\lambda}_d}
&
\dfrac{\partial\langle i_d\rangle}{\partial\hat{\bar\lambda}_q}
\\[4pt]
\dfrac{\partial\langle i_q\rangle}{\partial\hat{\bar\lambda}_d}
&
\dfrac{\partial\langle i_q\rangle}{\partial\hat{\bar\lambda}_q}
\end{bmatrix}.
\tag{6.12}
$$

Az $\mathbf S$ az azonosítás Jacobi-mátrixa, mértékegysége $\text{A}/\text{Wb}$. Nem azonos a (6.2) szerinti differenciális induktivitás tenzorral, amelynek mértékegysége $\text{Wb}/\text{A}$. Az előbbi a feszültségparancson keresztül módosított modellparaméterre adott áramválasz, az utóbbi a motor tényleges fluxus–áram karakterisztikájának deriváltja.

A két oszlop külön perturbációval mérhető. Először az alapállapot áramátlaga készül el, majd csak a $d$ irányú fluxusbecslés módosul. Visszaállítás és új beállási szakasz után ugyanez következik a $q$ irányban:

$$
\mathbf S_{:,j}\approx
\frac{
\langle\mathbf i_{dq,\mathrm m}\rangle_{
\hat{\bar{\boldsymbol\lambda}}+\delta\lambda_j\mathbf e_j}
-
\langle\mathbf i_{dq,\mathrm m}\rangle_{
\hat{\bar{\boldsymbol\lambda}}}
}{\delta\lambda_j},
\qquad j\in\{d,q\}.
\tag{6.13}
$$

Itt $\mathbf e_j$ az adott tengely egységvektora. A perturbáció nagysága egy előírt tesztfeszültségből származik:

$$
|\delta\lambda_j|=\frac{\Delta u_{\mathrm{teszt}}}{|\omega_e|}.
\tag{6.14}
$$

Az előjel úgy választható, hogy az érintett feszültségkomponens abszolút értékét csökkentse. A $d$ irányú fluxusperturbáció a $q$ feszültségparancsot, a $q$ irányú pedig a $d$ feszültségparancsot módosítja. Ez a (6.10) tengelyek közötti forgatási kapcsolatának következménye.

A (6.14) szerint ugyanakkora feszültségperturbáció kisebb sebességnél nagyobb fluxusváltoztatást igényel. A perturbáció nem választható tetszőlegesen kicsire a mérési zajhoz képest, de túl nagy érték esetén a lokális lineáris közelítés romlik. A sebesség és a tesztfeszültség együtt határozza meg a mérés érzékenységét.

### 6.3.3. Regularizált Gauss–Newton-korrekció

Az előző pontban mért $\mathbf S$ mátrix alapján a fluxusbecslés kis $\Delta\boldsymbol\lambda$ változtatása közelítőleg $\mathbf S\Delta\boldsymbol\lambda$ áramváltozást okoz. A korrekció után fennmaradó áramhiba ezért:

$$
\mathbf e_I(\hat{\bar{\boldsymbol\lambda}}+\Delta\boldsymbol\lambda)
\approx\mathbf e_I-\mathbf S\Delta\boldsymbol\lambda.
\tag{6.15}
$$

A korrekció célja ennek a maradék hibának a csökkentése. Ha azonban a mért áram csak kevéssé változik valamely fluxusirányban, a hiba megszüntetéséhez számított lépés túl nagy lehet. Ezért az eljárás a várható áramhiba mellett a fluxusváltoztatás nagyságát is figyelembe veszi. A két szempontot a regularizált legkisebb négyzetes feladat kapcsolja össze, amelynek numerikus hátterét Nocedal és Wright tárgyalja [[68]](https://doi.org/10.1007/978-0-387-40065-5_10):

$$
\min_{\Delta\boldsymbol\lambda}
\frac{1}{2}\|\mathbf e_I-\mathbf S\Delta\boldsymbol\lambda\|_2^2
+\frac{\gamma}{2}\|\Delta\boldsymbol\lambda\|_2^2,
\qquad \gamma>0.
\tag{6.16}
$$

A $\|\cdot\|_2$ jelölésben az alsó $2$ az euklideszi normát, vagyis a vektor hosszát jelöli. Két tengelykomponens esetén $\|\mathbf x\|_2=\sqrt{x_d^2+x_q^2}$, így $\|\mathbf x\|_2^2=x_d^2+x_q^2$. A felső $2$ tehát négyzetre emelést jelent. A (6.16) első tagja a korrekció után várható két áramhibakomponens négyzetösszegét, a második a fluxuslépés két komponensének négyzetösszegét tartalmazza. A $\gamma$ paraméter a fluxuslépés súlyát adja. A célfüggvény $\Delta\boldsymbol\lambda$ szerinti deriváltját zérussal egyenlővé téve:

$$
(\mathbf S^T\mathbf S+\gamma\mathbf I)
\Delta\boldsymbol\lambda_{\mathrm{GN}}
=\mathbf S^T\mathbf e_I,
\qquad
\Delta\boldsymbol\lambda_{\mathrm{GN}}
=(\mathbf S^T\mathbf S+\gamma\mathbf I)^{-1}
\mathbf S^T\mathbf e_I.
\tag{6.17}
$$

A (6.16) dimenziós felírásában $\gamma$ mértékegysége $(\text{A}/\text{Wb})^2$. A (6.17) szerinti megoldásból a ténylegesen alkalmazott korrekció csillapítással és lépéskorlátozással készül:

$$
\mathbf d=\eta\Delta\boldsymbol\lambda_{\mathrm{GN}},
\qquad
\Delta\boldsymbol\lambda=
\begin{cases}
\mathbf 0,&\|\mathbf d\|_2=0,\\
\mathbf d\min\left(1,\dfrac{\Delta\lambda_{\max}}{\|\mathbf d\|_2}\right),
&\|\mathbf d\|_2>0,
\end{cases}
\qquad
\hat{\bar{\boldsymbol\lambda}}^{+}
=\hat{\bar{\boldsymbol\lambda}}+\Delta\boldsymbol\lambda.
\tag{6.18}
$$

A $0<\eta\leq1$ tényező csökkenti a számított lépést, a $\Delta\lambda_{\max}>0$ pedig felső korlátot ad annak normájára. Zérus lépésnél a becslés változatlan, és a normával való osztás nem értékelendő ki. A normakorlát túllépésekor mindkét tengely korrekciója azonos arányban csökken, így a lépés iránya megmarad. A felső $+$ jel a frissített fluxusbecslést jelöli.

A frissített becsléssel új beállási és mérési szakasz következik. Az ismét megmért áramhiba mutatja meg, hogy a korrekció javított-e az eredményen. Ha a hiba normája nő, az előző becslés visszaállítható, és kisebb lépéssel újrapróbálható a korrekció. A következő lépés előtt az érzékenység újramérése frissíti a lokális közelítést. A keresés az áramhibára és a további javulásra előírt feltételek, illetve az iterációszám korlátja alapján zárul le.

### 6.3.4. Ellenállás- és feszültséghiba hatása a fluxusbecslésre

Az ellenállás szerepe a stacionárius modellből közvetlenül megmutatható. Legyen a feszültségmodell ellenálláshibája $\delta R$, és a fluxusbecslés eltérése $\delta\boldsymbol\lambda$. Ha ugyanaz az árammunkapont alakul ki, akkor:

$$
\delta R\,\mathbf i_{dq}^{*}
+\omega_e\mathbf J\delta\boldsymbol\lambda\approx\mathbf 0,
\qquad
\delta\boldsymbol\lambda
\approx\frac{\delta R}{\omega_e}\mathbf J\mathbf i_{dq}^{*}.
\tag{6.19}
$$

Komponensenként $\delta\lambda_d\approx-\delta R\,i_q^{*}/\omega_e$ és $\delta\lambda_q\approx\delta R\,i_d^{*}/\omega_e$. A hiba nagy áramnál erősödik, kis fordulatszámnál pedig a sebességgel fordított arányban növekszik. A 6.2.1. pontban kapott $0{,}037\ \text{m}\Omega$ referenciaeltérés $200\ \text{A}$ nagyságú áramvektornál és $1000\ \text{min}^{-1}$ fordulatszámon a (6.19) szerint körülbelül $18\ \mu\text{Wb}$ fluxuseltolódást okoz. Ez a $10\ \text{mWb}$ nagyságrendű átlagfluxushoz képest kicsi, de egy $1\ \text{m}\Omega$ nagyságú modellhiba már több száz mikroweber eltérést eredményezne. Az ellenállásmérés ezért a fluxusazonosítás egyik lényeges feltétele.

Hasonlóan, az alkalmazott és a modellezett feszültség közötti $\delta\mathbf u$ eltérés nagyságrendi fluxushatása $\|\delta\boldsymbol\lambda\|_2\sim\|\delta\mathbf u\|_2/|\omega_e|$. Itt a normák a fluxus-, illetve a feszültséghiba két tengelykomponenséből számított vektornagyságot jelentik, a (6.16) után megadott definíció szerint. Az ellenállás és az inverter bizonytalanságának jelentősége a szakirodalmi fluxustérkép-azonosításban is megjelenik [[65]](https://doi.org/10.1109/TII.2017.2722470). Az áramhiba csökkentése ezért a megadott ellenállás- és feszültségmodell mellett azonosít fluxust. A különböző sebességeken és forgásirányokban kapott felületek összehasonlítása e modell érzékenységének értékelésére is alkalmas.

## 6.4. A szögfüggő fluxuskomponensek azonosítása

### 6.4.1. Fourier-modell és feszültségkapcsolat

Az átlagos fluxus azonosítása után a forgórészhelyzethez kötött periodikus áramhiba a szögfüggő motorleírás javítására használható. A térbeli periodicitás Fourier-felbontásának fizikai hátterét Jebai és munkatársai energiaalapú modellje is tárgyalja [[57]](https://doi.org/10.1109/CDC.2014.7040330). Az azonosítás a kiválasztott rendek áramfüggő fluxusegyütthatóit határozza meg. Ezek ugyanazon az áramrácson helyezkednek el, mint az átlagfluxus.

A (6.1) modell szögderiváltja:

$$
\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta_e}
=\sum_{h\in\mathcal H}h
\left[-\mathbf a_h\sin(h\theta_e)
+\mathbf b_h\cos(h\theta_e)\right].
\tag{6.20}
$$

Állandó céláramnál az azonosítás teljes feszültségparancsa:

$$
\mathbf u_{dq}^{*}
=R_\Sigma\mathbf i_{dq}^{*}
+\omega_e\left(
\frac{\partial\hat{\boldsymbol\lambda}_{dq}}{\partial\theta_e}
+\mathbf J\hat{\boldsymbol\lambda}_{dq}
\right).
\tag{6.21}
$$

Egyetlen $h$ rend feszültségjáruléka ennek megfelelően:

$$
\mathbf u_h^{*}
=\omega_e\left[
(\mathbf J\mathbf a_h+h\mathbf b_h)\cos(h\theta_e)
+(\mathbf J\mathbf b_h-h\mathbf a_h)\sin(h\theta_e)
\right].
\tag{6.22}
$$

Az együtthatók tehát nem különálló $d$ vagy $q$ feszültségtagokat határoznak meg. A forgó koordinátarendszer és a szög szerinti deriválás a két tengelyt, valamint a szinuszos és koszinuszos részt is összekapcsolja. A szögderivált elhagyása a rendenként $h$-val súlyozott járulékot veszítené el.

### 6.4.2. A felharmonikus áramhiba kiértékelése

Az állandó céláram és a mért áram különbsége $\mathbf e_I(\theta_e)=\mathbf i_{dq}^{*}-\mathbf i_{dq,\mathrm m}(\theta_e)$. Ez a hiba a forgórész helyzetével periodikusan változhat. A mérésből azt kell meghatározni, mekkora a kiválasztott $h$ rendhez tartozó szinuszos és koszinuszos összetevő. A $h$ rend azt jelenti, hogy az összetevő egy villamos fordulat alatt $h$ periódust tesz meg:

$$
\mathbf e_I(\theta_e)\approx
\mathbf e_0+\mathbf e_{c,h}\cos(h\theta_e)
+\mathbf e_{s,h}\sin(h\theta_e).
\tag{6.23}
$$

Itt $\mathbf e_0$ a szögtől független hibarész, $\mathbf e_{c,h}$ és $\mathbf e_{s,h}$ pedig a koszinuszos és szinuszos összetevő együtthatóvektora. Mindkét vektor egy $d$ és egy $q$ tengelyű értéket tartalmaz, így egy rendhez négy áramegyüttható tartozik. Az állandó hibarészt külön kell kezelni, hogy az átlagfluxus maradó hibája ne módosítsa a felharmonikus becslést.

A rend és a mért forgórészszög ismert, ezért az illesztésben csak az együtthatókat kell keresni. A zajos jelek szinuszos összetevőinek becsléséhez Rife és Boorstyn munkája ad elméleti hátteret [[69]](https://doi.org/10.1002/j.1538-7305.1976.tb02941.x).

A $k$-adik árammintához tartozó szögből $c_k=\cos(h\theta_{e,k})$ és $s_k=\sin(h\theta_{e,k})$ számítható. Az állandó hibarész elkülönítéséhez e sorozatokból és az áramhibából levonjuk a saját mintaátlagukat. Ezt jelöli a hullámvonal. Az így kapott szinusz- és koszinuszértékek négyzetösszegeit, valamint szorzatösszegét a következő Gram-mátrix foglalja össze:

$$
\mathbf G_h=
\begin{bmatrix}
\sum_k\tilde c_k^2&\sum_k\tilde c_k\tilde s_k\\
\sum_k\tilde c_k\tilde s_k&\sum_k\tilde s_k^2
\end{bmatrix},
\qquad
\tilde c_k=c_k-\langle c\rangle,
\qquad
\tilde s_k=s_k-\langle s\rangle.
\tag{6.24}
$$

A hibamintákat a hozzájuk tartozó központosított koszinusz- és szinuszértékkel megszorozva, majd összegezve megkapjuk, mennyire követi a hiba a két hullámformát. A $\mathbf G_h^{-1}$ mátrix ebből számítja ki az illesztett együtthatókat. Ugyanaz a kétszer kettes egyenletrendszer oldható meg a $d$ és a $q$ áramhibára:

$$
\begin{bmatrix}
\mathbf e_{c,h}^{T}\\
\mathbf e_{s,h}^{T}
\end{bmatrix}
=
\mathbf G_h^{-1}
\begin{bmatrix}
\sum_k\tilde c_k(\mathbf e_{I,k}-\langle\mathbf e_I\rangle)^T\\
\sum_k\tilde s_k(\mathbf e_{I,k}-\langle\mathbf e_I\rangle)^T
\end{bmatrix}.
\tag{6.25}
$$

A (6.25) eredményében a két sor a koszinuszos és a szinuszos, a két oszlop pedig a $d$ és a $q$ tengelyű együtthatókat adja. A Gram-mátrix nem feltételezi, hogy a tényleges mintákon a szinusz és a koszinusz szorzatösszege pontosan zérus. Így a mintavétel eltérései miatt sem keveredik össze a két együttható. A mérési ablak három villamos fordulatot fog át, ami a külön kiértékelt rendek egymásra gyakorolt hatását is mérsékli.

A négy áramegyütthatóból az optimalizáló egyetlen, amperben kifejezett hibamértéket képez:

$$
q_h=
\sqrt{\frac{
\|\mathbf e_{c,h}\|_2^2+\|\mathbf e_{s,h}\|_2^2
}{4}}.
\tag{6.26}
$$

A $q_h$ a négy együttható négyzetének átlagából vont négyzetgyök. Az adott rend hibájának összehasonlítására szolgál, a teljes motoráram effektív értékétől különböző mutató. Egyenletes szögátlagolásnál az adott rendhez tartozó periodikus áramhiba vektornagyságának effektív értéke $\sqrt{2}\,q_h$.

### 6.4.3. A dinamikus harmonikus korrekció levezetése

Az előző pontban meghatározott áramhibából azt kell kiszámítani, milyen feszültségváltoztatás hozza létre a hiányzó áramot. Ebből határozható meg a fluxusmodell $\mathbf a_h$ és $\mathbf b_h$ együtthatóinak korrekciója. A $\delta\mathbf i$ a munkaponti áramhoz képesti kis áramváltozást, a $\delta\mathbf u$ az ehhez szükséges feszültségváltozást jelöli. Mindkettő $d$ és $q$ tengelyű komponenst tartalmaz. A $\delta\dot{\mathbf i}$ az áramváltozás idő szerinti deriváltja.

A levezetés a szögátlagolt motorleírást használja, közel állandó fordulatszámon. Az adott munkapont környezetében $\delta\bar{\boldsymbol\lambda}\approx\bar{\mathbf L}\delta\mathbf i$, ahol $\bar{\mathbf L}$ a szögátlagolt differenciális induktivitás tenzor. Egy korrekció számítása alatt ezt a mátrixot állandónak tekintjük, így $\delta\dot{\bar{\boldsymbol\lambda}}\approx\bar{\mathbf L}\delta\dot{\mathbf i}$. A dq-feszültségegyenlet két közeli állapota közötti különbségben az ellenállás, a fluxus időderiváltja és a forgási feszültség egyaránt szerepel:

$$
\begin{aligned}
\delta\mathbf u
&=R_\Sigma\delta\mathbf i
+\bar{\mathbf L}\,\delta\dot{\mathbf i}
+\omega_e\mathbf J\bar{\mathbf L}\,\delta\mathbf i\\
&=\underbrace{(R_\Sigma\mathbf I+\omega_e\mathbf J\bar{\mathbf L})}_{\mathbf Z}
\delta\mathbf i
+\bar{\mathbf L}\,\delta\dot{\mathbf i}.
\end{aligned}
\tag{6.27}
$$

Az $R_\Sigma\delta\mathbf i$ tag az ohmos feszültségesés változása, a $\bar{\mathbf L}\delta\dot{\mathbf i}$ az áram időbeli változásához szükséges induktív feszültség, az $\omega_e\mathbf J\bar{\mathbf L}\delta\mathbf i$ pedig a megváltozott fluxushoz tartozó forgási feszültség. A $\mathbf Z$ a két, $\delta\mathbf i$-vel arányos tag összevonásának rövid jelölése. Itt $\mathbf I$ az egységmátrix, $\mathbf J$ a (6.9) szerinti forgatómátrix.

Beállt áramnál $\delta\dot{\mathbf i}=\mathbf 0$, így $\delta\mathbf u=\mathbf Z\delta\mathbf i$. Periodikusan változó áramnál viszont az induktív tag is megmarad, ezért nem elegendő a beállt áramválaszból számított korrekció. Az átlagfluxus becslésének változtatása $\delta\mathbf u=\omega_e\mathbf J\,\delta\hat{\bar{\boldsymbol\lambda}}$ feszültségváltozást okoz. Ezt a beállt áramválasszal összevetve az előzőleg mért áram–fluxus érzékenység ideális lokális alakja:

$$
\mathbf S=\mathbf Z^{-1}\omega_e\mathbf J,
\qquad
\mathbf S^{-1}=(\omega_e\mathbf J)^{-1}\mathbf Z.
\tag{6.28}
$$

A számítás a perturbációból mért $\mathbf S$ mátrixot használja. A (6.28) azt mutatja meg, hogyan kapcsolódik ez az érzékenység a harmonikus áramválasz modelljéhez.

A kívánt áramváltozás a (6.23) szinuszos és koszinuszos hibarészét pótolja. Időderiváltja $h\omega_e[-\mathbf e_{c,h}\sin(h\theta_e)+\mathbf e_{s,h}\cos(h\theta_e)]$. A deriválás tehát felcseréli a szinuszos és koszinuszos szerepet, és az egyik tag előjelét megfordítja. Ezt a (6.27) egyenletbe helyettesítve a szükséges feszültségkorrekció két együtthatója:

$$
\delta\mathbf u_{c,h}
=\mathbf Z\mathbf e_{c,h}
+h\omega_e\bar{\mathbf L}\mathbf e_{s,h},
\qquad
\delta\mathbf u_{s,h}
=\mathbf Z\mathbf e_{s,h}
-h\omega_e\bar{\mathbf L}\mathbf e_{c,h}.
\tag{6.29}
$$

A (6.29) első tagjai a beállt áramválaszhoz, a második tagjai az áram időbeli változásához tartoznak. Ez utóbbiak számításához a mért érzékenységből a következő segédmátrix képezhető:

$$
\mathbf M=\frac{R_\Sigma}{\omega_e}\mathbf I-\mathbf J\mathbf S^{-1}.
\tag{6.30}
$$

A (6.27)–(6.28) közelítésben $\mathbf M=-\mathbf J\bar{\mathbf L}$, ezért ez a mátrix írja le az induktív tag hozzájárulását, mértékegysége $\text{Wb}/\text{A}$. A feszültségkorrekciót a forgási feszültségkapcsolat visszafordításával fluxusmértékű segédvektorokká alakítjuk: $\mathbf A_h=(\omega_e\mathbf J)^{-1}\delta\mathbf u_{c,h}$ és $\mathbf B_h=(\omega_e\mathbf J)^{-1}\delta\mathbf u_{s,h}$. A (6.28)–(6.30) felhasználásával:

$$
\mathbf A_h=\mathbf S^{-1}\mathbf e_{c,h}
+h\mathbf M\mathbf e_{s,h},
\qquad
\mathbf B_h=\mathbf S^{-1}\mathbf e_{s,h}
-h\mathbf M\mathbf e_{c,h}.
\tag{6.31}
$$

A nagybetűs $\mathbf A_h$ és $\mathbf B_h$ még nem a táblázatban tárolt fluxusegyütthatók korrekciója. A (6.22) szerint ugyanis egy fluxusegyüttható megváltoztatása a szinuszos és a koszinuszos feszültségkomponenst is módosítja. A keresett $\Delta\mathbf a_h$ és $\Delta\mathbf b_h$ ezért a következő kapcsolt egyenletrendszerből számítható:

$$
\mathbf A_h=\Delta\mathbf a_h-h\mathbf J\Delta\mathbf b_h,
\qquad
\mathbf B_h=\Delta\mathbf b_h+h\mathbf J\Delta\mathbf a_h.
\tag{6.32}
$$

A két egyenletből az egyik ismeretlen kiküszöbölhető. A $\mathbf J^2=-\mathbf I$ azonosság felhasználásával a koszinuszos és szinuszos fluxusegyüttható korrekciója:

$$
\Delta\mathbf a_h
=\frac{\mathbf A_h+h\mathbf J\mathbf B_h}{1-h^2},
\qquad
\Delta\mathbf b_h
=\frac{\mathbf B_h-h\mathbf J\mathbf A_h}{1-h^2}.
\tag{6.33}
$$

A (6.33) adja meg, mennyivel kell módosítani az adott rend fluxusegyütthatóit a mért periodikus áramhiba csökkentéséhez. Ehhez az átlagos érzékenység mérése és a felharmonikus áramhiba illesztése elegendő, külön harmonikus perturbációs mérés nem szükséges. A nevező $h=1$ esetén zérus, ezért a képlet erre a rendre nem alkalmazható. Az azonosításban használt $\{2,4,6\}$ rendeknél ez a probléma nem lép fel.

A levezetés közel állandó sebességre és az adott munkapont körüli kis változásokra érvényes. A mérés és a feszültségparancs szögreferenciáját össze kell hangolni: egy $\delta\theta$ szöghiba a $h$-adik rendben $h\delta\theta$ fázishibát okoz. Emiatt a késleltetett feszültségkorrekció más forgórészhelyzetben hatna, mint amelyhez az áramhibát meghatároztuk.

### 6.4.4. Lépéskorlátozás és eredménymegőrzés

Egy rend négy fluxusegyütthatója közös vektorként kezelhető:

$$
\mathbf x_h=
\begin{bmatrix}
a_{d,h}&a_{q,h}&b_{d,h}&b_{q,h}
\end{bmatrix}^{T}.
\tag{6.34}
$$

Az optimalizáló a (6.33) szerinti korrekciót lépéstényezővel skálázza, majd a négydimenziós lépés normáját korlátozza. A tárolható teljes együtthatóvektorra külön amplitúdókorlát vonatkozik. A közös skálázás itt is megőrzi az együtthatók arányát, szemben a négy elem egymástól független levágásával.

Az új együtthatókkal ismét mérési ablak következik. A kiértékelés rendenként megőrzi azt az együtthatókészletet, amely a mért ablakok között a legkisebb $q_h$ értéket adta. A rácspont lezárásakor ezek a megőrzött értékek kerülnek a táblába. A keresés így elkülöníti az éppen próbált korrekciót a tárolásra kiválasztott eredménytől.

A lezárási feltételek között a harmonikus hiba kis értéke, a javulás mértéke és az iterációkorlát szerepel. Nem invertálható illesztési bázis esetén az adott rend kiértékelése nem alkalmas új korrekció képzésére. Az átlagos érzékenység érvényessége a harmonikus szakasz közös belépési feltétele.

## 6.5. Mérési folyamat és táblázatos motorleírás

### 6.5.1. A rácspontok bejárása

A 6-4. ábra a 6.1.3. pontban előrebocsátott mérési folyamatot funkcionális állapotokkal foglalja össze. Az eredményábrák a kijelölt mérési tartomány azonosítási pontjait használják, nem a teljes tárolórácsot.

![6-4. ábra: Az automatikus fluxusazonosítás funkcionális állapotai](<abrak/figures/chapter6/fig_6_autotune_state_machine.png>)

*6-4. ábra: Az automatikus fluxusazonosítás rácsbejárásának fő lépései. A felharmonikus azonosítás $15\ \text{A}$-nél nagyobb céláramvektor és érvényes áram–fluxus érzékenység esetén történik meg. Az egyes pontokban kapott eredmények tárolása után a folyamat a következő munkapontra lép, szükség esetén hűtési szakaszt közbeiktatva.*

A hűtési szakasz a nagyáramú pontok között az ellenállás és az inverterállapot eltolódását is mérsékli. A mérési időt az optimalizáló lépések száma mellett a rámpák, a beállási ablakok, a fordulatszám és a termikus feltételek együtt határozzák meg.

A beágyazott megvalósítás az állapotokat több, $T_s=100\ \mu\text{s}$ időtartamú mintavételi ciklusra bontja. Az áramátlaghoz összegek, a harmonikus illesztéshez pedig korrelációk és bázisszorzatok gyűlnek. A teljes időjel helyett ezek az összegzett mennyiségek elegendők a kiértékeléshez. A mátrixműveletek az ablakok lezárásakor történnek, míg a feszültségképzés és a védelmi feltételek ellenőrzése a mérés során folyamatos feladat.

Négy póluspár esetén $1000\ \text{min}^{-1}$ mechanikai fordulatszámhoz $15\ \text{ms}$ villamos periódusidő tartozik, így a háromfordulatos harmonikus ablak közel $45\ \text{ms}$. Ugyanez $1500\ \text{min}^{-1}$ mellett $30\ \text{ms}$. A rácsponton belüli együtthatókorrekció tehát több villamos periódus mérését igényli, miközben a feszültségparancs mintavételi ütemben frissül.

### 6.5.2. Adatérvényesség és a szimmetriák szerepe

A fluxusadatok feldolgozásában három esetet kell megkülönböztetni: az újonnan azonosított értéket, a korábbi táblából megtartott értéket és a táblában pusztán kitöltésként szereplő tárolóhelyet. A mérési pontok számát az érvényes ponthalmazból kell meghatározni. A zérus $q$ fluxus fizikailag helyes eredmény is lehet, ezért az adatérvényesség megítéléséhez a számérték mellett a mérési állapotot is figyelembe kell venni.

A fejezet eredményábrái a kijelölt mérési pontokat használják. A mérési maszk a bejárt tartományt határolja, nem az egyes pontok hullámformájának minőségét vagy az optimalizáló konvergenciáját igazolja. A feldolgozott táblázatexportokban rácspontonkénti adatfelvételi és minőségi jelzők nem állnak rendelkezésre. A sorozatok közötti összehasonlítás ezért a két felület közös kijelölt, véges értékeket tartalmazó tartományára korlátozódik. Így a rácspontonkénti különbség a tárolt becslés változását jellemzi, az eltérő kitöltési tartományok hatását kizárva, de nem helyettesít független pontossági vagy ismételhetőségi mérést.

Az ideális szimmetrikus gép szögátlagolt karakterisztikájára $\bar\lambda_d(i_d,-i_q)=\bar\lambda_d(i_d,i_q)$ és $\bar\lambda_q(i_d,-i_q)=-\bar\lambda_q(i_d,i_q)$ összefüggés teljesül. A két előjelű $q$ áramú pontokat együtt használó szimmetrizálás csökkentheti a mintaszórást, de megváltoztatja a közvetlen mérési eredményt. Ezért az eredményértékelés és az ismételt bejárások összevetése a szimmetrizálás előtti pontokra épül. A fizikai szimmetria modellképzési feltételként külön alkalmazható.

### 6.5.3. Interpoláció és differenciális induktivitás tenzor

A fluxustérkép csak a rácspontokban tartalmaz értékeket, a szabályozás árammunkapontja azonban két rácspont közé is eshet. Ilyenkor a keresett érték a munkapontot körülvevő négy rácspont fluxusából közelíthető. Ezt nevezzük bilineáris interpolációnak: először az egyik áramtengely mentén, majd a másik mentén végzünk lineáris interpolációt.

Legyen a munkapontot tartalmazó cella két $d$ tengelyű határa $i_{d,0}$ és $i_{d,1}$, két $q$ tengelyű határa pedig $i_{q,0}$ és $i_{q,1}$. A cellán belüli helyzetet a $\xi=(i_d-i_{d,0})/(i_{d,1}-i_{d,0})$ és $\eta=(i_q-i_{q,0})/(i_{q,1}-i_{q,0})$ arány adja meg. Mindkettő $0$ és $1$ közötti érték. A $\lambda_{ab}$ az $(i_{d,a},i_{q,b})$ sarokpont fluxusértékét jelöli, ahol $a,b\in\{0,1\}$. A négy sarok súlyozásával:

$$
\begin{aligned}
\lambda(i_d,i_q)\approx{}&
(1-\xi)(1-\eta)\lambda_{00}
+\xi(1-\eta)\lambda_{10}\\
&+(1-\xi)\eta\lambda_{01}
+\xi\eta\lambda_{11}.
\end{aligned}
\tag{6.35}
$$

A négy súly összege $1$. A cella közepén $\xi=\eta=1/2$, ezért a becslés a négy sarokérték egyszerű átlaga. A képlet külön alkalmazható a $d$ és a $q$ fluxuskomponensre. Ehhez mind a négy sarokban érvényes fluxusadat szükséges, így a módszer önmagában nem pótolja a kihagyott mérési pontokat.

A szögátlagolt differenciális induktivitás elemei a fluxusfelületek parciális deriváltjai:

$$
\bar{\mathbf L}=
\frac{\partial\bar{\boldsymbol\lambda}}{\partial\mathbf i_{dq}}
=
\begin{bmatrix}
\dfrac{\partial\bar\lambda_d}{\partial i_d}
&
\dfrac{\partial\bar\lambda_d}{\partial i_q}
\\[4pt]
\dfrac{\partial\bar\lambda_q}{\partial i_d}
&
\dfrac{\partial\bar\lambda_q}{\partial i_q}
\end{bmatrix}.
\tag{6.36}
$$

Az ábrázolt rácsponti deriváltak belső pontokon központi differenciával számíthatók. Például:

$$
\bar L_{dd}(i_d,i_q)
\approx
\frac{\bar\lambda_d(i_d+\Delta i,i_q)
-\bar\lambda_d(i_d-\Delta i,i_q)}
{2\Delta i},
\qquad \Delta i=20\ \text{A}.
\tag{6.37}
$$

Az eredmény csak akkor kerül a deriválttérképbe, ha a középpont és a szükséges szomszédok is a kijelölt mérési tartományban szerepelnek. Ez a fluxusábrához képest kisebb értékelhető tartományt adhat. A differenciálás a szomszédos pontok hibáját a lépésközzel osztva erősíti, ezért a deriválttérkép érzékenyebb az egyedi ponteltérésekre, mint maga a fluxusfelület.

A szögfüggő teljes induktivitás a harmonikus táblák deriváltjait is tartalmazza:

$$
\mathbf L_{\mathrm{diff}}(\mathbf i_{dq},\theta_e)
=\bar{\mathbf L}(\mathbf i_{dq})
+\sum_{h\in\mathcal H}
\left[
\frac{\partial\mathbf a_h}{\partial\mathbf i_{dq}}\cos(h\theta_e)
+\frac{\partial\mathbf b_h}{\partial\mathbf i_{dq}}\sin(h\theta_e)
\right].
\tag{6.38}
$$

A felharmonikus fluxusamplitúdó és a felharmonikus induktivitás amplitúdója tehát eltérő mennyiséget jellemez. Az előbbi a periodikus fluxusérték nagyságát, az utóbbi annak áramérzékenységét adja meg.

Veszteségmentes, kvázistatikus és differenciálható mágneses modellben a koenergia második deriváltjából következik az $\bar L_{dq}=\bar L_{qd}$ reciprocitás [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330). A külön-külön azonosított, numerikusan differenciált felületeken a kereszttagok eltérése a mintahibák, a rácsfelbontás és a modellközelítés együttes hatását jelzi. Az adatok elemzésében ezért mindkét kereszttag saját értékével, külön szerepel.

### 6.5.4. Teljes rácsbejárások és iteratív finomítás

Egy mérési pont lokális optimalizálási lépéseit és a teljes áramrács ismételt bejárását külön kell megnevezni. Az előbbi ugyanazon munkapont fluxusértékét módosítja több mérési ablakban. Az utóbbi a kijelölt összes pontot ismét feldolgozza, az előző bejárás során kapott fluxustáblákat kezdőértékként használva.

A mérések két alkalommal, ugyanazzal az automatikus fluxusazonosítási eljárással készültek. Az I. sorozat több pozitív fordulatszámú, valamint $-1000$ és $-1750\ \text{min}^{-1}$ fordulatszámú, ellenkező forgásirányú mérést tartalmaz. A II. sorozatban $1000\ \text{min}^{-1}$ mellett öt, $1500\ \text{min}^{-1}$ mellett négy egymásra épülő teljes rácsbejárás történt.

A különböző fordulatszámokon és forgásirányokban kapott fluxusfelületek összevetése a mérési feltételek hatását mutatja meg. Az azonos fordulatszámú, egymást követő bejárások változása az iteratív finomítást jellemzi. Az értékelés e két szempontot az I. és a II. sorozat eredményein külön vizsgálja.

A két egymást követő bejárás szögátlagolt fluxusának összevont változását a közös $\mathcal M$ mérési ponthalmazon:

$$
D_{k,k-1}
=
\sqrt{\frac{1}{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
\left\|
\bar{\boldsymbol\lambda}^{(k)}(\mathbf i)
-\bar{\boldsymbol\lambda}^{(k-1)}(\mathbf i)
\right\|_2^2}.
\tag{6.39}
$$

A $D_{k,k-1}$ a két átlagfluxus-komponens együttes változásának RMS-értéke a közös mérési pontokon, mértékegysége weber. A $k$ az új bejárás sorszáma, a $k-1$ az azt közvetlenül megelőző bejárásé. Például $D_{2,1}$ a második és az első bejárás átlagfluxustáblái közötti eltérést jellemzi. E táblaváltozási mutatót az optimalizáló áramhibájától külön kell értelmezni. Kisebb táblaváltozás a becslés kisebb módosulását jelenti. A változás értelmezésében az átlagos eltérés mellett a lokális maximum és az árammunkaponti eloszlás is lényeges.

## 6.6. Az azonosítási eredmények értékelése

Az eredményértékelés a mérési alapparamétereket, a szögátlagolt fluxustérképet, a felharmonikus fluxuskomponenseket és a bejárások közötti változást kapcsolja össze, majd ezek alapján a hajtás ellenállásmodelljét is felülvizsgálja. A fluxus és a differenciális induktivitás ábrái ugyanabból az azonosított ponthalmazból készülnek, de a deriváláshoz szükséges szomszédok miatt eltérhet az ábrázolható tartományuk.

### 6.6.1. Az átlagos fluxus és a differenciális induktivitások

A 6-5. ábra a II. mérési sorozat $1000\ \text{min}^{-1}$ mellett végzett ötödik bejárásának szögátlagolt fluxusértékeit mutatja. Ez a sorozat utolsó rendelkezésre álló bejárása. A megjelenítés a kijelölt $246$ pontban tárolt eredményeket használja, szimmetrizálás és a kihagyott tartomány kitöltése nélkül.

![6-5. ábra: Az EPS-motor szögátlagolt fluxustérképei](<abrak/figures/chapter6/fig_6_mean_flux.png>)

*6-5. ábra: Az EPS-motor szögátlagolt fluxuskapcsolódása a II. mérési sorozat $1000\ \text{min}^{-1}$ fordulatszámú, ötödik rácsbejárása után. A két panel $\bar\lambda_d$ és $\bar\lambda_q$ értékét mutatja a kijelölt $246$ rácsponton. A szürke háttér a mérési maszkon kívüli tartományt jelöli, az áramok fáziscsúcsértékek.*

A $d$ tengelyű fluxus a kijelölt tartományban $-6{,}103\ldots15{,}513\ \text{mWb}$, a $q$ tengelyű pedig $-14{,}154\ldots14{,}579\ \text{mWb}$ között változik. A $d$ fluxus a negatív $i_d$ irányában csökken, miközben az azonos $i_d$-hez tartozó értékek az $i_q$ függvényében is módosulnak. A $q$ fluxus az $i_q$ előjelével együtt változik, meredeksége azonban nem minden árammunkapontban azonos. A két felület ezért a tengelyek saját telítődése mellett a kereszttelítődést is leírja.

A 6-6. ábra ugyanezeknek a fluxusfelületeknek a numerikusan számított differenciális induktivitásait tartalmazza. A központi differencia az adott irányban két szomszédot igényel. Az $i_d$ szerinti deriváltak $204$, az $i_q$ szerintiek $215$ pontban számíthatók ki a kijelölt tartományon belül. A 6-3. táblázat a megfelelő saját tartományukon kapott szélsőértékeket foglalja össze.

![6-6. ábra: A szögátlagolt differenciális induktivitás tenzor elemei](<abrak/figures/chapter6/fig_6_differential_inductance.png>)

*6-6. ábra: A szögátlagolt differenciális induktivitás tenzor négy eleme a 6-5. ábra fluxusadataiból. A deriváltak központi differenciával, $\pm20\ \text{A}$ távolságú rácsszomszédokból készülnek. Csak olyan hely szerepel, ahol a középpont és mindkét szükséges szomszéd a mérési maszkban található. A kereszttagok előjelesek, a kitöltetlen határsáv szürke.*

**6-3. táblázat: A szögátlagolt differenciális induktivitások tartománya a II. sorozat ötödik, $1000\ \text{min}^{-1}$ fordulatszámú bejárásában.**

| Tenzorelem | Minimum | Maximum | Értékelhető pontok száma |
|:---:|:---:|:---:|:---:|
| $\bar L_{dd}$ | $28{,}294\ \mu\text{H}$ | $96{,}892\ \mu\text{H}$ | 204 |
| $\bar L_{dq}$ | $-18{,}324\ \mu\text{H}$ | $29{,}329\ \mu\text{H}$ | 215 |
| $\bar L_{qd}$ | $-24{,}461\ \mu\text{H}$ | $20{,}167\ \mu\text{H}$ | 204 |
| $\bar L_{qq}$ | $35{,}319\ \mu\text{H}$ | $107{,}686\ \mu\text{H}$ | 215 |

A diagonális elemek legnagyobb és legkisebb értékének aránya $\bar L_{dd}$ esetén $3{,}4$, $\bar L_{qq}$ esetén $3{,}0$, ami a munkapontfüggő modell használatát indokolja. A kereszttagok abszolút értéke $29\ \mu\text{H}$-ig terjed, ami a diagonális elemek alsó tartományával összemérhető, így az áramválaszban érdemi tengelykapcsolatot képvisel. A négy elem közös, $196$ pontos tartományán a számított $\det\bar{\mathbf L}$ mindenütt pozitív, a táblázatos mátrix tehát minden értékelt pontban invertálható.

Ez pontonkénti eredmény: önmagában nem igazolja az interpolált, kalibrált tábla teljes üzemi tartományának pozitív definitását vagy megfelelő kondícióját. A tárolási rács $18\times27$ eleme nem azonos a közvetlenül kiértékelt mérési pontok halmazával. A maszkon kívüli és a hiányzó adatokra nem terjeszthető ki automatikusan a következtetés.

A reciprocitást a két kereszttag közvetlen összevetése vizsgálja. A közös tartományon $\bar L_{dq}$ és $\bar L_{qd}$ mintázata erősen hasonló, korrelációs együtthatójuk $0{,}92$, négyzetes átlaguk egyaránt körülbelül $10\ \mu\text{H}$. A $\bar L_{dq}-\bar L_{qd}$ különbség átlaga $5{,}63\ \mu\text{H}$, négyzetes átlaga $6{,}77\ \mu\text{H}$, legnagyobb értéke $18{,}08\ \mu\text{H}$. A hasonló mintázat ellenére a reciprocitási egyenlőség nem teljesül pontosan: a kereszttagok között egy közel egyenletes eltolódás marad.

A (6.19) összefüggés az eltolódás egy lehetséges mechanizmusát írja le. A $\delta R=R_{\mathrm{valós}}-R_{\mathrm{modell}}$ konvenció mellett az azonosított fluxus $\hat{\boldsymbol\lambda}=\boldsymbol\lambda-(\delta R/\omega_e)\mathbf J\mathbf i_{dq}$. A fluxustorzítás áram szerinti deriváltja antiszimmetrikus, ezért $\hat L_{dq}-\hat L_{qd}=(L_{dq}-L_{qd})+2\delta R/\omega_e$. A reciprocitási eltérés így a fluxusfelület mellett az ohmos és inverteres feszültségmodell pontosságáról is információt hordoz. A referencia-bejárás $5{,}63\ \mu\text{H}$-s átlagos eltérése $1000\ \text{min}^{-1}$ mellett körülbelül $1{,}2\ \text{m}\Omega$ egyenértékű ellenállás-eltérésnek felel meg. A 6.6.5. pont ezt az összevetést valamennyi bejárásra elvégzi, és ennek alapján értékeli a hajtás ellenállásmodelljét.

### 6.6.2. A térbeli fluxus felharmonikusok

A szögfüggő komponensek áramtérbeli összehasonlításához a koszinuszos és szinuszos együtthatók tengelyenkénti csúcsamplitúdója használható:

$$
\Lambda_{h,d}=\sqrt{a_{d,h}^{2}+b_{d,h}^{2}},
\qquad
\Lambda_{h,q}=\sqrt{a_{q,h}^{2}+b_{q,h}^{2}}.
\tag{6.40}
$$

A $\Lambda_{h,d}$ és $\Lambda_{h,q}$ egyetlen rend adott tengelyű fluxusmodulációjának csúcsamplitúdója. Nem a teljes $dq$ fluxusvektor normája és nem effektív érték. A 6-7. ábra a $d$ tengely, a 6-8. ábra a $q$ tengely három rendjét mutatja a II. sorozat utolsó $1000\ \text{min}^{-1}$ bejárásából. Az $i_d=0$ metszet a pozitív és negatív $q$ áramú munkapontok közvetlen összehasonlítását segíti.

![6-7. ábra: A d tengelyű fluxus felharmonikus amplitúdói](<abrak/figures/chapter6/fig_6_harmonic_amplitudes_d.png>)

*6-7. ábra: A $d$ tengelyű fluxusmoduláció $\Lambda_{2,d}$, $\Lambda_{4,d}$ és $\Lambda_{6,d}$ csúcsamplitúdója, valamint az $i_d=0$ metszet a II. sorozat ötödik, $1000\ \text{min}^{-1}$ fordulatszámú bejárása után. A rendek színskálái eltérnek. A szürke háttér a mérési maszkon kívüli helyeket jelöli.*

![6-8. ábra: A q tengelyű fluxus felharmonikus amplitúdói](<abrak/figures/chapter6/fig_6_harmonic_amplitudes_q.png>)

*6-8. ábra: A $q$ tengelyű fluxusmoduláció $\Lambda_{2,q}$, $\Lambda_{4,q}$ és $\Lambda_{6,q}$ csúcsamplitúdója, valamint az $i_d=0$ metszet. A mérési sorozat és a pontkészlet a 6-7. ábrával azonos, a rendek itt is külön színskálát használnak.*

A $d$ tengelyen a második rend maximuma $0{,}746\ \text{mWb}$, a negyediké $0{,}205\ \text{mWb}$, a hatodiké $0{,}513\ \text{mWb}$. A $q$ tengelyen rendre $0{,}797$, $0{,}376$ és $0{,}902\ \text{mWb}$ a legnagyobb amplitúdó. A domináns rend így a két tengelyen eltér: a teljes kijelölt tartomány maximumait tekintve a $d$ tengelyen a második, a $q$ tengelyen a hatodik rend adja a legnagyobb értéket.

A harmonikus fluxusértékek az átlagos fluxusnál kisebbek, de a feszültségre gyakorolt hatásukat a (6.22) szerinti rendfüggő szögderivált is meghatározza. A hatodik rendet ezért nem pusztán a fluxusamplitúdó alapján célszerű értékelni. Az áramfüggő harmonikus térképek megőrzik azt is, hogy ugyanazon rend hatása a terhelési munkaponttal változik.

A $d$ és $q$ tengelyű ábrák $i_d=0$ metszetében mindhárom rend amplitúdója a zérus áramú pontban zérus. Ez a 6.1.3. pontban leírt $15\ \text{A}$-es küszöb következménye: ebben a pontban a harmonikus szakasz nem fut le, ezért a tábla a kezdeti zérus együtthatót tárolja. A megjelenített zérus tehát hiányzó harmonikus mérés tárolt kezdőértéke, nem a harmonikus fluxus fizikai eltűnésének eredménye. Az átlagfluxus mérése ettől még értékelhető.

A táblázatos motorleírás kiértékelése a tárolt együtthatók bilineáris interpolációjára épül, külön harmonikus mérésérvényességi maszk nélkül. A rácshatárok kezelése ezért önmagában nem biztosít mérési lefedettséget. A szabályozói táblába átvitt zérus kezdőérték a szomszédos cellák interpolált harmonikus amplitúdóját is módosítja, így a 6.5.3. pontban megadott négy érvényes sarokadat feltétele e cellákban nem teljesül. A hiányzó együtthatók szomszédos pontokból vagy üresjárási hullámformából becsülhetők, ez azonban külön modellképzési eljárást igényel. A bemutatott eredmények ilyen pótlást nem tartalmaznak, ezért a zérus áramú pont környezetének harmonikus modelljét mérésileg nem lefedett közelítésként kell értelmezni.

### 6.6.3. Az egymásra épülő bejárások változása

Az ismételt rácsbejárások összehasonlítása azt mutatja meg, mennyit módosul az azonosított fluxusmodell egy újabb teljes mérés során. Ehhez az egymást követő bejárások értékeit azonos árammunkapontokban kell kivonni egymásból. A 6-9. ábra bal panelje a két átlagfluxus-komponens változását foglalja össze a (6.39) szerint. A jobb panel ugyanígy a 2., 4. és 6. rend fluxusegyütthatóinak változását mutatja. Egy rendhez négy együttható tartozik, ezért a három rendet összefoglaló $\mathbf x$ vektor tizenkét elemből áll. A felharmonikus táblák változásának mutatója:

$$
D_{h,k,k-1}
=\sqrt{\frac{1}{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
\left\|
\mathbf x^{(k)}(\mathbf i)-\mathbf x^{(k-1)}(\mathbf i)
\right\|_2^2}.
\tag{6.41}
$$

Az áramhiba konvergenciájának értékeléséhez az optimalizáló mérési ablakában képzett kezdeti és végső árammaradékok rácspontonkénti összevetése szükséges. Az összehasonlított táblázatos mérési adatok ezeket nem tartalmazzák, ezért a táblaváltozásból az áramhiba csökkenése nem állapítható meg. A helyettesítő adatként rendelkezésre álló utolsó pillanatnyi referencia–mért áramkülönbség eltér az ablakolt hibától, így erre a célra nem használható. A konvergencia kísérleti igazolásához azonos mérési ablakokhoz rendelt kezdeti és végső maradékok naplózása szükséges.

A (6.41) minden munkapontban összeadja a tizenkét együttható változásának négyzetét, majd a közös mérési pontokra átlagol és négyzetgyököt von. Így a mutató az együtthatóvektor teljes változását jellemzi, nem az egyetlen együtthatóra jutó átlagos eltérést. A százalékos változás e mutató és az előző bejárás megfelelő vektornagyságának RMS-értéke közötti arány százszorosa. A viszonyítás mindkét esetben ugyanazon közös rácspontokra történik, az átlagfluxusnál a kétkomponensű fluxusvektorra, a harmonikus tábláknál a tizenkét elemű együtthatóvektorra. Ez a modell relatív módosulását jellemzi, míg a (6.26) szerinti $q_h$ a munkapontban mért áramhibát.

![6-9. ábra: A fluxustáblák bejárások közötti változása](<abrak/figures/chapter6/fig_6_pass_comparison.png>)

*6-9. ábra: Az egymást követő teljes rácsbejárások relatív táblaváltozása $246$ közös ponton. Balra az átlagfluxus, jobbra a 2., 4. és 6. rend együtthatóvektorának változása szerepel az előző bejárás megfelelő vektorának RMS-nagyságához viszonyítva, százalékban. A sorozatok külön adatsorok, a vízszintes tengely az új bejárás sorszáma.*

A II. sorozat egymást követő bejárásainak abszolút és relatív változását a 6-4. táblázat tartalmazza. A $D_{k,k-1}$ az átlagfluxus, a $D_{h,k,k-1}$ a felharmonikus együtthatók változásának RMS-értéke. Mindkettő a $k$-adik és az előző, $(k-1)$-edik bejárást hasonlítja össze. A $h$ index a harmonikus együtthatókra utal, itt nem egyetlen harmonikus rendet jelöl, hanem a 2., 4. és 6. rend együttes változását. A zárójelben szereplő százalékok viszonyítási alapja a 6-9. ábrával azonos.

**6-4. táblázat: A II. mérési sorozat egymást követő bejárásainak térbeli fluxusváltozása.**

| Fordulatszám | Összehasonlított bejárások | Átlagfluxus változása, $D_{k,k-1}$ | Felharmonikus együtthatók változása, $D_{h,k,k-1}$ |
|:---:|:---:|:---:|:---:|
| $1000\ \text{min}^{-1}$ | 1. → 2. | $229{,}335\ \mu\text{Wb}$ ($1{,}92\%$) | $39{,}617\ \mu\text{Wb}$ ($4{,}82\%$) |
| $1000\ \text{min}^{-1}$ | 2. → 3. | $297{,}247\ \mu\text{Wb}$ ($2{,}50\%$) | $45{,}046\ \mu\text{Wb}$ ($5{,}45\%$) |
| $1000\ \text{min}^{-1}$ | 3. → 4. | $74{,}737\ \mu\text{Wb}$ ($0{,}63\%$) | $21{,}936\ \mu\text{Wb}$ ($2{,}64\%$) |
| $1000\ \text{min}^{-1}$ | 4. → 5. | $51{,}387\ \mu\text{Wb}$ ($0{,}43\%$) | $17{,}535\ \mu\text{Wb}$ ($2{,}10\%$) |
| $1500\ \text{min}^{-1}$ | 1. → 2. | $129{,}543\ \mu\text{Wb}$ ($1{,}08\%$) | $29{,}422\ \mu\text{Wb}$ ($3{,}46\%$) |
| $1500\ \text{min}^{-1}$ | 2. → 3. | $102{,}819\ \mu\text{Wb}$ ($0{,}86\%$) | $26{,}392\ \mu\text{Wb}$ ($3{,}10\%$) |
| $1500\ \text{min}^{-1}$ | 3. → 4. | $94{,}125\ \mu\text{Wb}$ ($0{,}79\%$) | $27{,}355\ \mu\text{Wb}$ ($3{,}21\%$) |

A II. sorozatban $1000\ \text{min}^{-1}$ mellett a második és harmadik bejárás között mindkét táblaváltozás nagyobb, mint az előző átmenetben. Ezután jelentősen csökkennek: az utolsó két bejárás között az átlagfluxus mutatója $51{,}387\ \mu\text{Wb}$, a harmonikus együtthatóké $17{,}535\ \mu\text{Wb}$. $1500\ \text{min}^{-1}$ mellett az átlagfluxus-változás minden újabb bejárásban kisebb, a harmonikus mutató azonban az utolsó átmenetben kissé növekszik. A finomítás tehát nem jár minden lépésben mindkét táblázat változásának csökkenésével.

Az I. sorozat két $1000\ \text{min}^{-1}$ bejárása között a két mutató $154{,}853$ és $34{,}920\ \mu\text{Wb}$, ami a II. sorozat első két átmenetével azonos nagyságrendű. Ebben a sorozatban egyetlen bejáráspár áll rendelkezésre, ezért hosszabb változási tendencia a II. sorozatból követhető.

A teljes rácsra számított mutató mellett a pontonkénti változás is lényeges. A II. sorozat utolsó $1000\ \text{min}^{-1}$ átmenetében az átlagfluxus legnagyobb helyi változása $283{,}955\ \mu\text{Wb}$, jóval nagyobb a rács egészére kapott $51{,}387\ \mu\text{Wb}$ mutatónál. A kisebb összesített változás tehát nem jelenti azt, hogy minden munkapontban ugyanilyen kicsi korrekció történt.

Az utolsó bejárások kisebb táblaváltozása azt jelzi, hogy az új mérés már kevésbé módosítja a fluxusmodellt. Ez a modell finomításának mértékét jellemzi. Az áramkövetés pontosságának megítéléséhez ettől külön a munkapontokban mért áramhibát kell vizsgálni.

### 6.6.4. Fordulatszám- és forgásirány-összehasonlítás

A 6-10. ábra a mérési feltételek változtatásakor kapott fluxuskülönbségeket mutatja. Az I. sorozatban azonos fordulatszám-nagyság mellett a két forgásirány hasonlítható össze, továbbá a pozitív sebességek eredményei az $1000\ \text{min}^{-1}$ referenciához viszonyíthatók. A II. sorozatban a két sebesség azonos sorszámú bejárásai alkotnak párt.

Az egyes komponensek előjeles átlaga és négyzetes átlagból képzett különbségmutatója:

$$
\mu_{\Delta\lambda_j}
=\frac{1}{|\mathcal M|}\sum_{\mathbf i\in\mathcal M}
\Delta\bar\lambda_j(\mathbf i),
\qquad
\sigma_{\mathrm{RMS},j}
=\sqrt{\frac{1}{|\mathcal M|}\sum_{\mathbf i\in\mathcal M}
\Delta\bar\lambda_j(\mathbf i)^2},
\qquad j\in\{d,q\}.
\tag{6.42}
$$

A $\sigma_{\mathrm{RMS},j}$ itt a teljes különbség négyzetes mutatója, nem az átlag körüli szórás. Az előjeles átlaggal együtt elkülöníti az egységesebb eltolódást a rácspontonként változó eltéréstől. A 6-10. ábrán mindkét mutató százalékosan szerepel: a (6.42) szerinti értéket a referencia-mérés megfelelő $d$ vagy $q$ fluxuskomponensének ugyanazon közös pontokon számított RMS-értékével kell osztani, majd százzal szorozni. Irányösszehasonlításkor a pozitív forgásirányú mérés a referencia, sebesség-összehasonlításkor az $1000\ \text{min}^{-1}$ mérés. A II. sorozatban a referencia mindig az azonos sorszámú bejárás.

![6-10. ábra: A fluxustérképek fordulatszám- és forgásirány-függő különbségei](<abrak/figures/chapter6/fig_6_speed_direction.png>)

*6-10. ábra: A szögátlagolt fluxuskomponensek relatív eltérései $246$ közös rácsponton, a megfelelő referencia-komponens RMS-éhez viszonyítva, százalékban. Fent balra az I. sorozat negatív mínusz pozitív forgásirányú eltérése, jobbra a pozitív fordulatszámok eltérése az $1000\ \text{min}^{-1}$ első bejárásától szerepel. Mindkét felső panel RMS-eltérést mutat. Lent a II. sorozat $1500$ mínusz $1000\ \text{min}^{-1}$ eltérése látható azonos sorszámú, 1–4. bejárásokban, balra RMS-ként, jobbra előjeles átlagként. Az ötödik, $1000\ \text{min}^{-1}$ bejáráshoz nem tartozik azonos sorszámú sebességpár.*

Az I. sorozat $\pm1000\ \text{min}^{-1}$ iránypárjában a $d$ és $q$ komponens különbségének mutatója $142{,}395$ és $144{,}905\ \mu\text{Wb}$, ami a megfelelő referencia-komponens RMS-ének $1{,}63\%$-a és $1{,}79\%$-a. A kétkomponensű különbségvektoré $203{,}160\ \mu\text{Wb}$. A $\pm1750\ \text{min}^{-1}$ párban ez utóbbi $404{,}825\ \mu\text{Wb}$, a komponensenkénti relatív RMS-eltérés pedig $1{,}94\%$ és $4{,}54\%$. Ebben a párban tehát a $q$ komponens eltérése nagyobb súllyal jelenik meg.

A II. sorozat negyedik bejárásában az $1500$ mínusz $1000\ \text{min}^{-1}$ sebességpár kétkomponensű különbségének mutatója $244{,}983\ \mu\text{Wb}$. A $d$ és $q$ komponens relatív RMS-eltérése rendre $1{,}73\%$ és $2{,}37\%$. A $d$ komponens előjeles átlaga $-105{,}581\ \mu\text{Wb}$, a $q$ komponensé $75{,}478\ \mu\text{Wb}$, ami a megfelelő referencia-komponens RMS-éhez viszonyítva $-1{,}21\%$ és $0{,}92\%$. A különbség tehát nem írható le csupán előjel nélküli, véletlenszerű pontszórással.

A sebesség- és irányösszevetés a teljes azonosítási elrendezés érzékenységét jellemzi. Az eltérésekben az ohmos modell, az inverter feszültségképzése, a hőmérséklet, a szögreferencia és az egymásra épülő bejárások kezdőértéke egyaránt szerepet kaphat. A (6.19) megmutatja az ellenálláshiba sebesség- és irányfüggő hatásának egyik mechanizmusát. A sorozatok összehasonlítása e hatásokat együtt értékeli, nem választja szét őket külön paraméterekké.

### 6.6.5. A hajtás ellenállásmodelljének felülvizsgálata

Az automatikus fluxusazonosítás feszültségmodellje a (6.3) szerinti $R_\Sigma$ eredő ellenállást használja. Ennek három tagját és a hőmérsékleti meredekségeket a 6-5. táblázat foglalja össze. Az eredő ellenállás $22\,{}^\circ\text{C}$-on $7{,}821\ \text{m}\Omega$, amelynek $82\%$-a az állórész-ellenállás.

**6-5. táblázat: Az azonosító hajtás ellenállásmodelljének összetevői.**

| Összetevő | Alapérték | Referencia-hőmérséklet | Meredekség | Relatív együttható |
|:---|:---:|:---:|:---:|:---:|
| Állórész, $R_s$ | $6{,}43\ \text{m}\Omega$ | $22\,{}^\circ\text{C}$ | $22{,}4\ \mu\Omega/\text{K}$ | $0{,}348\ \%/\text{K}$ |
| Csatlakozások, $R_{\mathrm{csatl}}$ | $0{,}60\ \text{m}\Omega$ | $22\,{}^\circ\text{C}$ | $0{,}78\ \mu\Omega/\text{K}$ | $0{,}13\ \%/\text{K}$ |
| Félvezetők, $R_{\mathrm{FET}}$ | $0{,}80\ \text{m}\Omega$ | $25\,{}^\circ\text{C}$ | $3{,}0\ \mu\Omega/\text{K}$ | $0{,}375\ \%/\text{K}$ |
| Eredő, $R_\Sigma$ | $7{,}821\ \text{m}\Omega$ | $22\,{}^\circ\text{C}$ | $26{,}18\ \mu\Omega/\text{K}$ | – |

Az állórész-tag alapértékét és meredekségét a 6.2.1. pont klímakamrás mérése $0{,}6\%$-on, illetve $1{,}2\%$-on belül igazolja. A félvezető-tag az adatlap szerinti legnagyobb vezetési ellenállás. A két kiegészítő tag hőmérsékleti meredeksége egy korábbi, kisebb alapértékhez tartozó relatív együtthatóból adódott, és az alapértékek módosításakor nem követte azokat. A jelenlegi alapértékekre vetítve ezért a csatlakozásoknál $0{,}13\ \%/\text{K}$, a félvezetőknél $0{,}375\ \%/\text{K}$ relatív együttható szerepel a szándékolt $0{,}39\ \%/\text{K}$ és $0{,}5\ \%/\text{K}$ helyett. Az alapértékekhez igazított meredekség $2{,}34$, illetve $4{,}0\ \mu\Omega/\text{K}$. Az eltérés $85\,{}^\circ\text{C}$-on összesen $0{,}16\ \text{m}\Omega$, ami a (6.19) szerint $200\ \text{A}$-nél és $1000\ \text{min}^{-1}$ fordulatszámon körülbelül $77\ \mu\text{Wb}$ fluxuseltolódást okoz.

A feszültségmodell feltételes diagnosztikájára a 6.6.1. pontban bevezetett kereszttag-összefüggés használható. Reciprok kvázisztatikus mágneses modellt és domináns, áramarányos feszültségmodell-hibát feltételezve a (6.19) szerinti torzítás áram szerinti deriváltjából a kereszttagok átlagos különbsége egyenértékű ellenállás-eltérésre számítható át:

$$
\delta R_{\mathrm{eq}}
=\frac{\omega_e}{2}\,
\frac{1}{|\mathcal M|}\sum_{\mathbf i\in\mathcal M}
\left[\bar L_{dq}(\mathbf i)-\bar L_{qd}(\mathbf i)\right].
\tag{6.43}
$$

A pozitív $\delta R_{\mathrm{eq}}$ ($\delta R=R_{\mathrm{valós}}-R_{\mathrm{modell}}>0$) e feltevések mellett a feszültségesés alulbecslésével összeegyeztethető diagnosztikai jel. Nem a tényleges ellenállás vagy feszültséghiba független mérése, mert a mintavételi és differenciálási hiba, a rácsfelbontás, valamint a modellközelítések is hozzájárulhatnak a kereszttagok eltéréséhez. A 6-6. táblázat valamennyi rendelkezésre álló bejárásra megadja az átlagos kereszttag-különbséget és az ebből számított egyenértékű eltérést, a négy elem közös, $196$ pontos tartományán.

**6-6. táblázat: A kereszttagok átlagos különbsége és az egyenértékű ellenállás-eltérés bejárásonként.**

| Sorozat | Fordulatszám | Bejárás | $\langle\bar L_{dq}-\bar L_{qd}\rangle$ | $\delta R_{\mathrm{eq}}$ |
|:---:|:---:|:---:|:---:|:---:|
| I. | $750\ \text{min}^{-1}$ | 1. | $4{,}01\ \mu\text{H}$ | $+0{,}63\ \text{m}\Omega$ |
| I. | $1000\ \text{min}^{-1}$ | 1. | $1{,}90\ \mu\text{H}$ | $+0{,}40\ \text{m}\Omega$ |
| I. | $1000\ \text{min}^{-1}$ | 2. | $3{,}16\ \mu\text{H}$ | $+0{,}66\ \text{m}\Omega$ |
| I. | $1500\ \text{min}^{-1}$ | 1. | $4{,}64\ \mu\text{H}$ | $+1{,}46\ \text{m}\Omega$ |
| I. | $1750\ \text{min}^{-1}$ | 1. | $1{,}71\ \mu\text{H}$ | $+0{,}63\ \text{m}\Omega$ |
| I. | $2000\ \text{min}^{-1}$ | 1. | $2{,}11\ \mu\text{H}$ | $+0{,}88\ \text{m}\Omega$ |
| I. | $-1000\ \text{min}^{-1}$ | 1. | $0{,}05\ \mu\text{H}$ | $-0{,}01\ \text{m}\Omega$ |
| I. | $-1750\ \text{min}^{-1}$ | 1. | $-1{,}78\ \mu\text{H}$ | $+0{,}65\ \text{m}\Omega$ |
| II. | $1000\ \text{min}^{-1}$ | 1. | $2{,}89\ \mu\text{H}$ | $+0{,}60\ \text{m}\Omega$ |
| II. | $1000\ \text{min}^{-1}$ | 2. | $2{,}37\ \mu\text{H}$ | $+0{,}50\ \text{m}\Omega$ |
| II. | $1000\ \text{min}^{-1}$ | 3. | $4{,}94\ \mu\text{H}$ | $+1{,}04\ \text{m}\Omega$ |
| II. | $1000\ \text{min}^{-1}$ | 4. | $5{,}37\ \mu\text{H}$ | $+1{,}12\ \text{m}\Omega$ |
| II. | $1000\ \text{min}^{-1}$ | 5. | $5{,}63\ \mu\text{H}$ | $+1{,}18\ \text{m}\Omega$ |
| II. | $1500\ \text{min}^{-1}$ | 1. | $5{,}14\ \mu\text{H}$ | $+1{,}61\ \text{m}\Omega$ |
| II. | $1500\ \text{min}^{-1}$ | 2. | $5{,}02\ \mu\text{H}$ | $+1{,}58\ \text{m}\Omega$ |
| II. | $1500\ \text{min}^{-1}$ | 3. | $5{,}01\ \mu\text{H}$ | $+1{,}57\ \text{m}\Omega$ |
| II. | $1500\ \text{min}^{-1}$ | 4. | $4{,}93\ \mu\text{H}$ | $+1{,}55\ \text{m}\Omega$ |

A tizenhét bejárásból tizenhatban az egyenértékű eltérés pozitív, értéke $+0{,}40\ldots+1{,}61\ \text{m}\Omega$. A $\pm1750\ \text{min}^{-1}$ párban a kereszttag-különbség a forgásiránnyal együtt előjelet vált, az egyenértékű eltérés viszont mindkét irányban közel azonos, $+0{,}63$ és $+0{,}65\ \text{m}\Omega$. Ez összhangban van az irányfüggetlen, ellenállásjellegű hiba hipotézisével, de önmagában nem azonosítja annak fizikai okát. A $-1000\ \text{min}^{-1}$ bejárásban a különbség gyakorlatilag zérus. A II. sorozatban $1000\ \text{min}^{-1}$ mellett az érték a bejárásokkal $+0{,}60$-ról $+1{,}18\ \text{m}\Omega$-ra változik, tehát az abszolút értéke nő, és a negyedik bejárástól alig változik. $1500\ \text{min}^{-1}$ mellett mind a négy bejárásban $+1{,}55\ldots+1{,}61\ \text{m}\Omega$.

A felülvizsgálat három további vizsgálati szempontot ad. A domináns ellenállásjellegű hiba feltevése mellett az adatok a feszültségesés szisztematikus alulbecslésére utalnak, az egyenértékű hiány az eredő ellenállás $5\ldots21\%$-a. Az állórész-ellenállás alapértéke a klímakamrás mérésben $0{,}04\ \text{m}\Omega$-on belül egyezett, de ez nem zárja ki a tényleges üzemi hőmérséklet vagy más mérési feltétel eltérését. Lehetséges hozzájárulás a csatlakozási és a félvezető-tag, a modellben külön nem szereplő vezetékezés, a holtidő-kompenzáció maradó feszültséghibája és a tekercs, illetve a teljesítményfokozat közötti hőmérséklet-különbség. Utóbbi $30\ \text{K}$ feltételezett értéke a mért meredekséggel $0{,}68\ \text{m}\Omega$ eltérésnek felelne meg. E hozzájárulások nagyságát a kereszttagokból önmagukban nem lehet szétválasztani.

A második szempont a sebességfüggés. Változatlan mérési feltételek és állandó $\delta R$ esetén a kereszttag-különbség $1/\omega_e$ szerint skálázódna, így a II. sorozat két fordulatszámán azonos $\delta R_{\mathrm{eq}}$ adódna. A kapott értékek körülbelül $30\%$-os eltérése arra utal, hogy egyetlen állandó ellenállásjellegű korrekció nem feltétlenül elegendő. Ez felveti áram- vagy fordulatszámfüggő feszültséghiba lehetőségét, de a hőállapot, a mérési feltételek és a numerikus feldolgozás hatása külön vizsgálat nélkül nem zárható ki.

A harmadik szempont a fluxustáblák torzulása. Az azonosítás az áramhibát a fluxusbecslés módosításával csökkenti, ezért feszültségmodell-hiba is beépülhet a táblákba. A II. sorozat $1000\ \text{min}^{-1}$ fordulatszámú bejárásaiban a $\delta R_{\mathrm{eq}}$ növekvő, majd beálló abszolút értéke összeegyeztethető e mechanizmussal, de nem bizonyítja annak időbeli lefolyását. A $+1{,}18\ \text{m}\Omega$ egyenértékű eltérés ellenállásjellegű torzításként értelmezve, $200\ \text{A}$-nél és $1000\ \text{min}^{-1}$ fordulatszámon a (6.19) szerint körülbelül $0{,}56\ \text{mWb}$ fluxuseltolódásnak, az alapfluxus $4{,}5\%$-ának felel meg.

A modell felülvizsgálatához két lépés indokolt. A kiegészítő tagok meredekségét az alapértékekhez kell igazítani, és közvetlenül vizsgálni kell a teljes áramút feszültség–áram kapcsolatát. Az azonosítás tartalmaz egy álló helyzetű ellenőrző szakaszt, amely négy irányban legfeljebb $1\ \text{V}$ nagyságú, lassan növelt feszültséget ad ki. E próba az inverterrel és a vezetékezéssel együtt értelmezett eredő viselkedést adja, a tagokat külön mérések nélkül nem választja szét. Az áramfüggés az inverter maradó feszültséghibájának vizsgálatát is segítheti [[26]](https://doi.org/10.1109/63.486169), [[60]](https://doi.org/10.1109/TPEL.2018.2856589), [[65]](https://doi.org/10.1109/TII.2017.2722470). Újabb bejárásban a (6.43) szerinti diagnosztikai érték csökkenése a felsorolt feltevések mellett támogathatja a korrekciót, de önmagában nem igazolja a teljes feszültségmodell helyességét.

### 6.6.6. Kapcsolat a szabályozással és a további modellhasználattal

Az azonosítás eredménye egy közös motorleírás. A szögátlagolt fluxusfelületek az 5.2. alfejezet nyomatéki munkapontkereséséhez és feszültség-előrecsatolásához adnak adatot. A differenciális induktivitás tenzor a lokális áramválaszt írja le, a harmonikus fluxusegyütthatók és azok deriváltjai pedig a forgórészhelyzethez kötött periodikus viselkedést egészítik ki.

Az alapmérések és a térképes azonosítás szerepe így világosan elkülönül. A klímakamrás mérés a hőmérsékletfüggő ohmos modellt alapozza meg. Az üresjárási mérés és az automatikus fluxusazonosítás zérus áramú értéke egymástól független mérőláncból $1{,}6\%$-on belül azonos alapfluxust ad. A kereszttagok reciprocitási eltérése a 6.6.5. pont feltevései mellett a feszültségmodell feltételes, számszerű diagnosztikáját teszi lehetővé, de nem adja annak független pontosságmérését. Az áramrács bejárása az átlagos fluxus és a térbeli felharmonikusok terhelésfüggését adja meg, az ismételt teljes bejárások pedig a táblák változását teszik számszerűen követhetővé.

Ez a felépítés az alapparaméterek és a nagyáramú nemlineáris modell közötti folytonos gondolatmenetet biztosítja. A következő fejezetek szenzor nélküli eljárásai ugyanazt a fluxuskapcsolódási és differenciális induktivitás modellt használhatják, amelyet a mezőorientált szabályozás és az itt bemutatott azonosítás is követ.

## Irodalomjegyzék

* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996.
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003.
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014.
* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019.
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008.
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013.
* **[[64]](https://doi.org/10.1109/TEC.2017.2704114)** S. Hall, F. J. Márquez-Fernández és M. Alaküla: „Dynamic Magnetic Model Identification of Permanent Magnet Synchronous Machines”. *IEEE Transactions on Energy Conversion*, 32(4), 1367–1375, 2017.
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018.
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006.
* **[[69]](https://doi.org/10.1002/j.1538-7305.1976.tb02941.x)** D. C. Rife és R. R. Boorstyn: „Multiple Tone Parameter Estimation From Discrete-Time Observations”. *Bell System Technical Journal*, 55(9), 1389–1410, 1976.
