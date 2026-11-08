## 5.2. IPMSM mezőorientált szabályozása (FOC)

Az 5.1. alfejezet a feszültség, az áram és a nyomaték kapcsolatát vezette le. A szabályozás ezt a kapcsolatot fordított irányban használja: a nyomatékkéréshez árammunkapontot választ, majd az áramreferencia követéséhez feszültségparancsot képez. Az EPS-hajtásban a gyors nyomatékválasz, a kis nyomatékhullámosság, a veszteségek korlátozása és az inverter feszültségének kihasználása együttes követelmény [[1]](https://doi.org/10.1109/MCS.2003.1251179), [[47]](https://doi.org/10.1016/S0389-4304(01)00126-6).

A szabályozási célok mellett a funkcionális biztonsági követelményeket is figyelembe kell venni. A teljes rendszer veszélyelemzését és kockázatértékelését (HARA), valamint funkcionális biztonsági koncepcióját az [ISO 26262-3:2018, „Concept phase”](https://www.iso.org/standard/68385.html) tárgyalja, a kapcsolódó terminológiát az ISO 26262-1:2018 fogalomtára rögzíti [[3]](https://www.iso.org/standard/68383.html). A teljes rendszer funkcionális biztonságának igazolása a szabályozási architektúra ismertetésén túl rendszerszintű elemzést igényel.

A **mezőorientált szabályozás (FOC)** az 5.1.2. szakaszban bevezetett, rotorhoz kötött $dq$ koordinátarendszert használja. Közel stacionárius üzemben az alapfrekvenciás áramok itt közel állandó mennyiségekké válnak, ezért PI szabályozókkal követhetők [[16]](https://doi.org/10.1002/9780470876541). A teljes gépmodell tengelyek közötti csatolását feszültség-előrecsatolás kezeli.

A jelölések, a $\mathbf P$ forgatómátrix és a $\mathbf J$ negyedfordulat-mátrix az 5.1.2. szakasz (5.17)–(5.21) összefüggéseit követik. A szabályozó a mért áramot és a képzett feszültségparancsot ezekkel transzformálja:

$$
\mathbf i_{dq}=\mathbf P^T(\theta_e)\mathbf i_{\alpha\beta},
\qquad
\mathbf u_{\alpha\beta}^*=\mathbf P(\theta_e)\mathbf u_{dq}^*,
\qquad \omega_e=p\omega_m .
\tag{5.85}
$$

A további áram- és feszültségkorlátok a korábban rögzített amplitúdóinvariáns konvenciót követik. A vektornorma szimmetrikus szinuszos üzemben fáziscsúcsérték, a csatornánkénti teljesítményt pedig a (5.59) adja meg.

A vizsgált hajtásban a referencia-generálás periódusa $T_{\mathrm{slow}}=1\ \text{ms}$, a belső áramszabályozó mintavételi ideje $T_s=100\ \mu\text{s}$. Az inverter PWM kapcsolási frekvenciája szintén $f_{\mathrm{PWM}}=10\ \text{kHz}$, amelyhez $T_{\mathrm{PWM}}=100\ \mu\text{s}$ kapcsolási periódus tartozik. Ebben a konfigurációban tehát az áramszabályozás és a PWM periódusának időtartama megegyezik. A mintavétel, a szabályozási számítás és a kitöltési tényezők érvényesítésének PWM-en belüli időzítése ettől külön kérdés.

---

### 5.2.1. Két-időléptékű FOC architektúra és EPS hajtáslánci beágyazás

A két-időléptékű struktúrában a lassabb szint nyomatékigényből és üzemi korlátokból állítja elő az áramreferenciákat, a gyorsabb szint pedig a mért áramokat szabályozza és az inverter feszültségparancsát képzi. Az 5-9. ábra e funkcionális kapcsolatot szemlélteti.

![5-9. ábra: A két-időléptékű EPS mezőorientált szabályozási architektúra](<abrak/figures/chapter2/fig_5_9_foc_cascade_architecture.png>)

*5-9. ábra: Az EPS mezőorientált szabályozásának funkcionális felépítése két háromfázisú csatornával. A referencia-generálás periódusa $T_{\mathrm{slow}}=1\ \text{ms}$, a csatornánkénti belső áramszabályozás mintavételi ideje $T_s=100\ \mu\text{s}$, a PWM kapcsolási frekvenciája $f_{\mathrm{PWM}}=10\ \text{kHz}$. A mezőgyengítés a referencia-generáló szint feladata.*

Az 5-1c. ábra duális hajtásában mindkét inverterhez saját áramszabályozó hurok tartozik. A közös forgórész nyomatékigénye megosztható a csatornák között. Egy csatorna meghibásodásakor az ép csatorna csökkentett nyomatékképességgel tovább működhet, ha a hiba felismerhető, a hibás csatorna leválasztható, és a megmaradó csatorna biztonságos működésének feltételei teljesülnek [[46]](https://doi.org/10.1109/TPEL.2019.2900599). A továbbműködést a közös tápellátás, a felügyelet és a hibás tekercsrendszer elektromágneses hatása is befolyásolja.

Egyszerű nyomatékmegosztási leírásban az egyes csatornák referenciaértékei:

$$
T_{\mathrm{ref},1}=\alpha_1T_{\mathrm{req}},\qquad
T_{\mathrm{ref},2}=\alpha_2T_{\mathrm{req}},\qquad
\alpha_1+\alpha_2=1,\qquad 0\le\alpha_1,\alpha_2\le1 .
\tag{5.86}
$$

Szimmetrikus névleges üzemben $\alpha_1=\alpha_2=0{,}5$ választható. A tényleges megosztásnak figyelembe kell vennie az engedélyezett csatornákat és azok pillanatnyi nyomatékképességét. Egyetlen megmaradó csatornára a teljes nyomatékigény csak akkor rendelhető át, ha annak áram-, feszültség- és termikus korlátai ezt megengedik.

A (5.67) mechanikai egyenletben az eredő $T_e=T_{e,1}+T_{e,2}$ elektromágneses nyomaték szerepel. A kormánymű kimenő nyomatékát ebből a veszteségek és a mechanikai áttétel figyelembevételével kell meghatározni.

A két szint feladatmegosztása a következő:

- **Lassú referencia-generálás:** a nyomatékigény és az üzemi korlátok alapján megengedett árammunkapont meghatározása, MTPA és mezőgyengítés, valamint a referenciák változási sebességének korlátozása.
- **Gyors áramszabályozás:** áramtranszformáció, diszkrét PI szabályozás, teljes fluxustérkép-alapú feszültség-előrecsatolás és szétcsatolás, feszültségkorlátozás és integrátor-telítésgátlás, szögelőretartás, moduláció és inverterkompenzáció.
- **Adatátadás:** az áramreferenciák, szabályozóerősítések és állapotjelek időben összehangolt átadása. Egy szabályozási lépéshez összetartozó referencia- és paraméterértékek szükségesek.

A járműszintű rásegítési nyomaték képzése az áramreferencia-generálás fölötti felügyeleti funkció. A belső hurok feladata a megengedett árammunkapont követése.

Az elméleti munkapontfeltételek és a szabályozóban alkalmazott közelítések kapcsolatát az 5-3. táblázat foglalja össze. A referencia-generátor leírása az archivált első modellváltozatra vonatkozik. A megvalósított műveletek elkülönítése lehetővé teszi az elméleti optimumtól való eltérés és az üzemi korlátok értelmezését.

*5-3. táblázat: Az elméleti szabályozási feladat és az alkalmazott szabályozói közelítések.*

| Funkció | Elméleti leírás | Alkalmazott szabályozói művelet |
|:---|:---|:---|
| MTPA | A (5.91) fluxustérképes, korlátozott optimuma | A referencia-generátor állandó $L_d,L_q$ paramétereket és bemeneti motorfluxust használó algebrai közelítést alkalmaz. Telítődő motor esetén e munkapont eltérhet a nemlineáris optimumtól. |
| Mezőgyengítés | A (5.95) előjeles, negatív áramkorrekciója | A modell feszültségarányt szabályozó diszkrét PI-ágat, telítésgátlást és további áramkorlátozást alkalmaz. Saját előjel-konvenciójában a mezőgyengítési kimenetet kivonja az MTPA-referenciából. |
| MTPV | A (5.97) ideális határpályája, illetve a nemlineáris feszültségoptimum | Az ismertetett referencia-generátor külön MTPV-kereső ágat nem tartalmaz. Az ábrán számított optimum a munkapontválasztás elméleti viszonyítási alapja. |
| Gyors előrecsatolás | A (5.101) referencia-munkapontban számított feszültsége | A vizsgált beágyazott áramhurok fluxustáblákat, kereszttagokat és szögderiváltat használ, a referenciaáram különbségi hányadosát komponensenként korlátozza. |

A szerkezeti összevetésből a szabályozás pontossága és futásideje nem határozható meg. A 9. fejezet szimulációs eredményei az ott megadott modellváltozat és kapcsolóbeállítások mellett értelmezhetők.

---

### 5.2.2. Felső szintű áramreferencia-generálás

A referencia-generálás célja, hogy a kért nyomatékhoz olyan $\mathbf i_{dq}^*=[i_d^*,i_q^*]^T$ munkapont tartozzon, amely a rendelkezésre álló áram- és feszültségtartományban megvalósítható. Alapfordulatszám alatt a rézveszteség szempontjából kedvező MTPA-pálya követhető. A feszültségkorlát aktiválódásakor mezőgyengítés szükséges, nagy sebességnél pedig a maximálisan elérhető nyomatékot a feszültségkorlát menti optimum határozza meg [[18]](https://doi.org/10.1109/28.60058), [[35]](https://doi.org/10.1109/IECON.2016.7793556).

Az 5-10. ábra egy reprezentatív állandó paraméterű közelítést a projekt szögátlagolt fluxustábláiból számított munkapontgörbékkel hasonlít össze. Mindkét panel ugyanazt az áramkorlátot, egyenfeszültséget, feszültségtartalékot és ohmos ellenállást használja. A bal panelhez választott $L_d=84{,}733\ \mu\text{H}$ és $L_q=101{,}079\ \mu\text{H}$ értékek a differenciális induktivitás tenzor $(i_d,i_q)=(-140\ \text{A},0)$ munkapontbeli diagonális elemei. A $\Psi_{\mathrm{PM}}=12{,}496\ \text{mWb}$ érték a zérus áramú fluxuskapcsolódásból származik. A bal panel ezeket az értékeket az egész áramsíkon állandónak veszi, így a konstans modell munkapontgörbéit mutatja. A második panel a bilineárisan interpolált $\bar\lambda_d(i_d,i_q)$ és $\bar\lambda_q(i_d,i_q)$ táblákat használja, ezért a telítődést és a kereszttelítődést is figyelembe veszi.

Az 5-10. ábra összehasonlítása archivált paraméteradatokon alapul. A görbék az ábrához megadott modellfeltételek mellett érvényesek, ezért a 9. fejezet MIL-eredményeivel csak azonos paraméterek esetén vethetők össze közvetlenül.

![5-10. ábra: Projektparaméteres állandó modell és szögátlagolt fluxustáblák munkapontgörbéinek összehasonlítása](<abrak/figures/chapter2/fig_5_10_operating_regions_dq_plane.png>)

*5-10. ábra: Egy motorfél munkapontgörbéi a dq áramsíkon: (a) reprezentatív konstans modell, (b) a projekt szögátlagolt fluxustábláin alapuló nemlineáris modell. Az áramkomponensek fázisáram-csúcsértékek, a nyomatékszintvonalak csatornánkénti nyomatékot jelölnek. A feszültséghatárok $n=2000,\ 3000,\ 4500\ \text{min}^{-1}$ mechanikai fordulatszámhoz tartoznak. A zöld pálya az MTPA, a kék a mezőgyengítés, a narancssárga a folytonos feszültségoptimum-szakasz.*

Az ábra az 5-2. táblázat $p=4$ póluspárszámát és $230\ \text{A}$ csatornánkénti áramkorlátját használja. A tápfeszültség $28\ \text{V}$, a feszültségkorlát $U_{\mathrm{lim}}=0{,}89\,U_{\mathrm{DC}}/\sqrt3=14{,}39\ \text{V}$. Az 5.1.1. szakaszban megadott eredő hajtásellenállás itt $R_\Sigma=9{,}031\ \text{m}\Omega$, rögzített $22\,{}^\circ\text{C}$ hőmérsékleten. A teljes ohmos feszültségigény számításakor ez az eredő helyettesíti a motormodell tekercsellenállását. A $4500\ \text{min}^{-1}$ az ábrázolt tartomány felső határa.

A nyomatékértékek egy motorfélre vonatkoznak, a két csatorna nyomatéka összeadódik. A teljes hajtásra megadott $24\ \text{N}\cdot\text{m}$ korlát szimmetrikus megosztásnál $12\ \text{N}\cdot\text{m}$ csatornánként. A táblás modell $230\ \text{A}$ mellett körülbelül $14{,}29\ \text{N}\cdot\text{m}$ nyomatékot ad motorfelenként. Az ábra tehát a mágneses modell képességét mutatja, nem a nyomatékkorláttal levágott üzemi pályát. A választott paraméterekkel az MTPV-szakasz mindkét panelen megjelenik.

A táblás pályák simítása kizárólag a megjelenítésre hat, a fluxustáblák változatlanok. A kirajzolt pontok teljesítik az áram- és feszültségkorlátot, a nyomaték eltérése a nyers optimumtól $0{,}3\%$ alatt marad. A szögátlagolt modell a nyomaték átlagos értékét ábrázolja, a térharmonikusokból eredő hullámosság nélkül.

Az áramsík geometriai értelmezésénél az alábbi különbségek lényegesek:

- Az **áramkorlát** amplitúdóinvariáns koordinátákban $i_d^2+i_q^2\le I_{\max}^2$. Az $I_{\max}$ megengedett áramamplitúdót az adott konfiguráció tekercselése, invertere, mérési tartománya és üzemi hőállapota határozza meg.
- Az **állandó nyomaték görbéi** a választott nyomatékmodell szintvonalai. Állandó $L_d,L_q$ paraméterekkel hiperbolikus jellegűek lehetnek, a telítődő fluxustérkép mellett azonban a teljes térkép alapján kell számítani őket.
- A **feszültségkorlát** az inverter által előállítható feszültségből és a motor adott munkapontbeli feszültségigényéből adódik. Az áramsíkra leképezett határ nem azonos a feszültségsík kör alakú vektorlimiterével.
- Az **üzemi zónák** az aktív korlátokkal jellemezhetők: MTPA-tartomány, feszültségkorlátozott mezőgyengítés, majd – ha a gép és a korlátok lehetővé teszik – MTPV-tartomány. A zónák határsebességét az adott konfiguráció nyomatékigénye, egyenfeszültsége, hőállapota és fluxustérképe alapján kell meghatározni.

#### MTPA: minimális áram adott nyomatékhoz

A **maximális nyomaték/áram munkapont (MTPA)** a rögzített nyomaték előállításához szükséges áramnormát minimalizálja. Ez szimmetrikus tekercselés és adott $R_s$ mellett a rézveszteséget is minimalizálja. A munkapontkeresés itt a vasveszteségi ág nélküli fluxusmodellt használja. Az 5.1.5. szakaszban tárgyalt vasveszteség és az inverterveszteség munkapontfüggése miatt a teljes hajtásveszteség optimuma eltérhet az MTPA-pályától [[49]](https://doi.org/10.26190/unsworks/31194).

A zárt alakú pálya az 5.1.3. szakasz állandó paraméterű, szögfüggetlen határesetéből vezethető le, $L_q>L_d$ és $\Psi_{\mathrm{PM}}>0$ mellett. A (5.66) nyomatékmodellben $i_q=+\sqrt{I_a^2-i_d^2}$ helyettesítéssel az $I_a$ áramamplitúdóhoz tartozó pozitív nyomaték:

$$
T_e=\frac32p\big[\Psi_{\mathrm{PM}}-(L_q-L_d)\,i_d\big]i_q,
\qquad i_q=+\sqrt{I_a^2-i_d^2}
\tag{5.87}
$$

összefüggés írja le. Rögzített $I_a$ mellett a nyomaték maximumának feltétele

$$
2(L_q-L_d)\,i_d^2-\Psi_{\mathrm{PM}}i_d-(L_q-L_d)\,I_a^2=0.
\tag{5.88}
$$

A fizikailag megfelelő, negatív $d$ áramú gyök:

$$
i_{d,\mathrm{MTPA}}=
\frac{\Psi_{\mathrm{PM}}}{4(L_q-L_d)}
-\sqrt{\frac{\Psi_{\mathrm{PM}}^2}{16(L_q-L_d)^2}+\frac{I_a^2}{2}} .
\tag{5.89}
$$

A negatív $i_d$ ebben a konvencióban pozitív reluktancianyomaték-többletet ad pozitív $i_q$ mellett. Negatív nyomatékigénynél a szimmetrikus modell $q$ komponense előjelet vált, míg a megfelelő $d$ komponens változatlan.

Az $L_q=L_d$ határesetben a (5.89) az osztás miatt nem értékelhető közvetlenül. A megfelelő határérték $i_d=0$. Szaliencia és telítődés mellett az $i_d=0$ választás általában nem MTPA.

Ugyanezen lineáris határesetben a nyomatékból számítható $q$ referencia:

$$
i_{q,\mathrm{ref}}=
\frac{2T_{\mathrm{ref}}}
{3p\big[\Psi_{\mathrm{PM}}-(L_q-L_d)i_{d,\mathrm{ref}}\big]} .
\tag{5.90}
$$

A referencia-generátor bemenete a kért $T_{\mathrm{ref}}$ nyomaték, ezért az $I_a$ áramamplitúdó nem választható meg ettől függetlenül. Az MTPA-pályán először a kívánt nyomatékhoz tartozó áramamplitúdót kell megkeresni. Ebből a (5.89) adja a $d$ referenciát, majd a (5.90) a hozzá tartozó $q$ referenciát. A keresés előre elvégezhető, és az eredmény nyomaték szerint rendezett táblázatban tárolható.

A telítődő motorban a fenti analitikus pálya helyett a fluxustérképből kell meghatározni az MTPA-munkapontot. A (5.65) szögfüggetlen nyomatékösszefüggésből a szögátlagolt térképhez $\bar T_e(\mathbf i_{dq})=\tfrac32p(\bar\lambda_di_q-\bar\lambda_qi_d)$ adódik. Adott $T_{\mathrm{ref}}$ mellett azt a megengedett munkapontot kell kiválasztani, amely a legkisebb áramnormával állítja elő ezt a nyomatékot:

$$
\begin{aligned}
\mathbf i_{dq,\mathrm{MTPA}}^*
&=\arg\min_{\mathbf i_{dq}\in\mathcal D_{\mathrm{LUT}}}
             (i_d^2+i_q^2),\\
\text{feltételek:}\qquad
\bar T_e(\mathbf i_{dq})&=T_{\mathrm{ref}},
\qquad i_d^2+i_q^2\le I_{\max}^2 .
\end{aligned}
\tag{5.91}
$$

A $\mathcal D_{\mathrm{LUT}}$ a fluxustábla érvényes áramtartománya. A keresés ezen belül, az áramkorlát betartásával történik. Ha nincs a kért nyomatékot előállító megengedett munkapont, a nyomatékigényt korlátozni kell. A térképalapú keresés a telítődést és a kereszttelítődést is figyelembe veszi [[39]](https://doi.org/10.1109/TIA.2003.816538), [[54]](https://doi.org/10.1109/tte.2016.2528505).

A (5.91) az átlagos nyomatékra optimalizál. A pillanatnyi nyomatékhullámosság és az áram nélküli fogazási nyomaték az 5.1.4. szakasz (5.64) szögfüggő koenergia-modelljéhez tartozik. E szögfüggő összetevők szabályozása külön feladat.

Az optimalizálás eredménye nyomaték szerint paraméterezett keresőtáblában tárolható, így a referencia előállításához elegendő az interpoláció. A választott $d$ áramhoz tartozó $q$ referencia a nyomatéktérkép inverz kiértékelésével határozható meg. Ehhez a felhasznált nyomatékszelet monotonitása szükséges [[35]](https://doi.org/10.1109/IECON.2016.7793556).

#### Feszültségkorlát és zárt hurkú mezőgyengítés

Ideális, kétszintű inverter lineáris SVPWM-tartományában a minden irányban megengedett feszültségvektornorma $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. A $28\ \text{V}$ tápfeszültséghez így $16{,}17\ \text{V}$ fázisfeszültség-csúcsérték tartozik. Az 5-10. ábrán használt $0{,}89$-es tényező a holtidőre, a minimális impulzusszélességre és a tranziens feszültségigényre hagy tartalékot. Az alábbi munkapontfeltételekben az ideális $U_{\max}$ helyére a választott tartalékkal csökkentett feszültséghatár helyettesíthető.

A (5.36) teljes feszültségegyenlet rögzített $dq$ áramok és állandó sebesség mellett, $\dot{\mathbf i}_{dq}=0$ esetén a következő munkapontfeltételt adja:

$$
\begin{aligned}
\mathbf u_{dq}(\theta_e)
&=R_s\mathbf i_{dq}
+\omega_e\left(
\frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol{\lambda}_{dq}\right),\\
\max_{\theta_e\in\Theta}
\left\|\mathbf u_{dq}(\theta_e)\right\|^2
&\le U_{\max}^2 .
\end{aligned}
\tag{5.92}
$$

A $\Theta$ szögtartománynak a választott harmonikus reprezentáció teljes vizsgált periódusát kell lefednie. Harmonikusok nélküli átlagmodellben a feltétel

$$
\big(R_si_d-\omega_e\bar\lambda_q\big)^2+
\big(R_si_q+\omega_e\bar\lambda_d\big)^2\le U_{\max}^2
\tag{5.93}
$$

alakra egyszerűsödik. A harmonikus modellben a $\partial\boldsymbol{\lambda}_{dq}/\partial\theta_e$ tag általában nem hagyható el.

Tranziens áramváltozáskor a differenciális induktivitás és az áramderivált szorzata is feszültséget igényel. Az áramreferencia változási sebességét ezért a stacionárius feszültségigényen felül rendelkezésre álló feszültségtartalék korlátozza.

Az állandó $L_d,L_q$ paraméterű modellben az ellenállás elhanyagolásával a feszültségkorlát a tengelyekkel párhuzamos ellipszisre egyszerűsödik:

$$
\big(\Psi_{\mathrm{PM}}+L_di_d\big)^2+(L_qi_q)^2
\le\left(\frac{U_{\max}}{|\omega_e|}\right)^2,\qquad \omega_e\ne0 .
\tag{5.94}
$$

Ennek középpontja $(-\Psi_{\mathrm{PM}}/L_d,0)$, féltengelyei $U_{\max}/(|\omega_e|L_d)$ és $U_{\max}/(|\omega_e|L_q)$.

Nem nulla ellenállással az állandó paraméterű modell feszültséghatára továbbra is ellipszis, de annak középpontja és iránya a fordulatszámtól is függ. A telítődő fluxustérkép mellett a feszültséghatár általában **nemlineáris görbe**, ezért az állandó induktivitásokkal rajzolt ellipszis nem jellemzi a teljes üzemi tartományt. Kis egyenfeszültségű, nagyáramú EPS hajtásban az $R_si$ feszültségesés sem tekinthető általánosan elhanyagolhatónak.

A **feszültségszabályozott mezőgyengítés (Voltage Control Loop Field Weakening, VCL FW)** a feszültségkihasználtság növekedésekor negatívabb $d$ referenciával csökkenti a feszültségigényt [[36]](https://doi.org/10.1109/IPEC.2010.5543323). Egy lehetséges, pozitív erősítésekkel megadott elméleti PI struktúra:

$$
\begin{aligned}
e_U&=U_{\max,\mathrm{ref}}-U_{\mathrm{mag}},\\
\Delta i_{d,\mathrm{FW}}
&=\operatorname{sat}_{[\Delta i_{d,\min},\,0]}
\left(K_{p,\mathrm{fw}}e_U+K_{i,\mathrm{fw}}\int e_U\,dt\right),\\
i_d^*&=\operatorname{sat}_{[i_{d,\min},\,i_{d,\max}]}
\left(i_{d,\mathrm{MTPA}}^*+\Delta i_{d,\mathrm{FW}}\right),
\qquad U_{\max,\mathrm{ref}}=k_vU_{\max},\quad 0<k_v<1 .
\end{aligned}
\tag{5.95}
$$

Túltelítéskor $e_U<0$, ezért a korrekció negatív irányú. A képlet korrekciós áramot ad hozzá az MTPA-referenciához. Ettől eltér az a struktúra, amelyben a PI kimenete önálló, abszolút $d$ referencia, és ennek, valamint az MTPA-referenciának a minimumát választják. A korrekció korlátozásához integrátor-telítésgátlás is szükséges.

Az új $d$ referencia mellett a $q$ komponenst a nyomatéktérkép és az áramkorlát alapján ismét meg kell határozni. Az eredeti $i_q$ változatlan megtartása általában nem őrzi meg sem a nyomatékot, sem az áramkorlát teljesülését.

A vizsgált hajtás az 5-9. ábra szerinti feladatmegosztást követi: a mezőgyengítés a referencia-generátorban működik, a gyors áramhurok az így módosított referenciákat követi.

Az $U_{\mathrm{mag}}$ visszacsatolást a nyers feszültségigényből vagy a kihasználtsági hibából kell képezni. A már korlátozott feszültség normája nem őrzi meg a határ fölötti igény nagyságát. Kis sebességnél és induláskor a táblázati határok és a minimumfeszültség kezelése is lényeges.

#### MTPV és a mezőgyengítés elméleti határa

A mezőgyengítés során a maximális nyomatékú munkapontot kezdetben az áramhatár és a feszültséghatár metszése határozza meg. Nagyobb fordulatszámnál azonban a feszültségkorlát menti nyomatékmaximum az áramhatároló körön belülre kerülhet. Ekkor az áramkorlát már nem aktív, és az elérhető legnagyobb nyomatékot a **maximális nyomaték/feszültség munkapont (Maximum Torque Per Volt, MTPV)** pályája adja. A két tartomány közötti különbség tehát az, hogy az optimumot mindkét korlát, vagy már csak a feszültségkorlát határozza-e meg [[35]](https://doi.org/10.1109/IECON.2016.7793556), [[53]](https://doi.org/10.1109/ISIE.2010.5637031).

A zárt alakú levezetéshez a klasszikus, állandó $L_d,L_q$ paraméterű, ellenállás nélküli modellt használjuk, $\Psi_{\mathrm{PM}}>0$ és $L_q>L_d$ mellett [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013). A (5.94) szerint a feszültséghatár a fluxussíkon kör, ezért ebben a síkban egyszerűbb az optimum keresése. Legyen $x=\lambda_d$, $y=\lambda_q$ és $C=U_{\max}/|\omega_e|$, ahol $\omega_e\ne0$. Az aktív korlát $x^2+y^2=C^2$, a pozitív nyomatéki ágon pedig $y=+\sqrt{C^2-x^2}$. A nyomaték ezekkel a változókkal:

$$
T_e=\frac{3p}{2L_dL_q}\,y\big[L_q\Psi_{\mathrm{PM}}-(L_q-L_d)x\big],
\tag{5.96}
$$

A feszültséghatár mentén $y$ már $x$ függvénye, így a nyomaték egyetlen változó szerint maximalizálható. A $\mathrm dT_e/\mathrm dx=0$ feltételből $2(L_q-L_d)x^2-L_q\Psi_{\mathrm{PM}}x-(L_q-L_d)C^2=0$ adódik. A pozitív nyomaték maximumához a negatív $x$ gyök tartozik. Ezt az $i_d=(x-\Psi_{\mathrm{PM}})/L_d$ összefüggésbe helyettesítve:

$$
i_{d,\mathrm{MTPV}}=
-\frac{\Psi_{\mathrm{PM}}}{L_d}
+\frac{L_q\Psi_{\mathrm{PM}}-
\sqrt{(L_q\Psi_{\mathrm{PM}})^2+
8(L_q-L_d)^2\left(\dfrac{U_{\max}}{|\omega_e|}\right)^2}}
{4L_d(L_q-L_d)} .
\tag{5.97}
$$

A hozzá tartozó pozitív $q$ áram $i_q=\sqrt{C^2-x^2}/L_q$, ahol $x=\Psi_{\mathrm{PM}}+L_di_{d,\mathrm{MTPV}}$. Negatív nyomatékhoz az ideális modellben az $i_q$ előjele vált. A számított munkapont csak akkor követhető, ha $i_d^2+i_q^2\le I_{\max}^2$. Ellenkező esetben az optimumot továbbra is az áram- és feszültségkorlát együtt határozza meg. Az $\omega_e=0$ és az $L_q=L_d$ eset külön kezelendő.

A sebesség növekedésével a megengedett fluxuskör sugara, $C$, csökken. A kör középpontja a zérus fluxusú állapot, amelyhez a lineáris modellben $i_d=-\Psi_{\mathrm{PM}}/L_d$ és $i_q=0$ tartozik. Az ehhez szükséges áramnorma a karakterisztikus áram: $I_{\mathrm{ch}}=\Psi_{\mathrm{PM}}/L_d$. Ha $I_{\mathrm{ch}}<I_{\max}$, ez a pont az áramhatáron belül elérhető. Ez magyarázza, hogy az ideális modellben nincs véges villamos üresjárási sebességhatár [[53]](https://doi.org/10.1109/ISIE.2010.5637031). Nem következik belőle korlátlan sebességen fenntartható nyomaték: az MTPV mentén a nyomaték csökken, a zérus fluxusú pontban pedig nulla.

A valódi, telítődő motorra a zárt alakú pálya nem alkalmazható változatlanul. A munkapontot a fluxustérképből kell keresni, az ohmos feszültségesést is figyelembe véve. Ehhez a $\operatorname{sgn}(T_{\mathrm{ref}})\bar T_e$ célfüggvényt kell maximalizálni a (5.92) feszültségkorlát, az áramhatár és a fluxustábla érvényes tartománya mellett [[35]](https://doi.org/10.1109/IECON.2016.7793556), [[53]](https://doi.org/10.1109/ISIE.2010.5637031). A tényleges üzemi tartományt ezen felül a veszteségek, a mechanikai és lemágnesezési korlátok is szűkítik, ezért az ideális sebességhatár nem tekinthető a motor megengedett fordulatszámának.

A levezetés pozitív nyomatéki ága önmagában nem határozza meg, hogy motoros vagy generátoros üzemről van-e szó. Ezt a mechanikai teljesítmény $P_m=T_e\omega_m$ előjele dönti el: azonos előjelű nyomaték és sebesség motoros, ellentétes előjelű nyomaték és sebesség generátoros állapotot jelöl. Az $R_si$ tag miatt a feszültségkorlát a két teljesítményirányban különbözhet, ezért a motoros munkapontgörbe nem tükrözhető általánosan változatlanul a generátoros tartományra.

#### Külön engedélyezett fűtőáram

Az EPS referencia-generátor külső fűtőáram-kérést is kezelhet. A nyomatékképző referencia és a fűtési többlet összege csak az áram-, feszültség- és demagnetizációs korlátok mellett engedhető meg. Egy csatorna áramkorlátja és rézvesztesége:

$$
\begin{aligned}
i_{d,\mathrm{tot}}&=i_{d,\mathrm{base}}^*+\Delta i_{d,\mathrm{heat}},\\
i_{d,\mathrm{tot}}^2+i_q^{*2}&\le I_{\max}^2,\\
P_{\mathrm{Cu},1}&=\frac32R_s
\left(i_{d,\mathrm{tot}}^2+i_q^{*2}\right).
\end{aligned}
\tag{5.98}
$$

A negatív $d$ áramú ág geometriai széle $i_{d,\mathrm{tot}}=-\sqrt{I_{\max}^2-i_q^{*2}}$, de ez csak megengedett határ, nem automatikus fűtőáram-parancs. A határ minden körülmények közötti kihasználása túlzott hőterhelést vagy demagnetizációs igénybevételt okozhat. Két csatorna teljes rézvesztesége a csatornánként számított veszteségek összege.

Az átlagos, szimmetrikus dq-modellben $i_q=0$ és $\bar\lambda_q(i_d,0)=0$ mellett az átlagnyomaték zérus. Szögharmonikusok, szöghiba vagy aszimmetria mellett a pillanatnyi nyomaték ettől eltérhet.

Álló rotor esetén a rézveszteség hővé alakul. A villamos bemenő teljesítmény azonban inverterveszteséget és tranziens mágnesesenergia-változást is tartalmazhat, ezért nem azonosítható kizárólag a tekercselés Joule-hőjével.

A fűtési célú áramkomponenshez külön amplitúdó- és változásisebesség-korlát szükséges. A fűtés és a nyomatékképzés közötti prioritást a felügyelet határozza meg a rendelkezésre álló áram- és hőtartalék alapján.

---

### 5.2.3. Belső gyors áramszabályozó hurkok és nemlineáris szétcsatolás

A referencia-generátor által kijelölt munkapontot a gyors áramhurok követi. A (5.36) gépmodell az ehhez szükséges feszültség fő összetevőit adja meg, az áramhiba alapján működő PI visszacsatolás pedig korrigálja a modell és a tényleges viselkedés eltérését [[37]](https://doi.org/10.1109/28.658735), [[44]](https://doi.org/10.1109/28.845057).

Az 5-11. ábra a visszacsatolt áramszabályozás, a teljes fluxusmodellből képzett előrecsatolás és a közös feszültségkorlátozás funkcionális kapcsolatát foglalja össze.

![5-11. ábra: Nemlineáris előrecsatolás, dq áramszabályozás és feszültségkorlátozás](<abrak/figures/chapter2/fig_5_11_decoupled_current_control_loop.png>)

*5-11. ábra: A dq áramszabályozás elvi sémája teljes fluxustérkép-alapú előrecsatolással és vektoros feszültségkorlátozással. A $\mathbf L=\partial\boldsymbol\lambda/\partial\mathbf i$ differenciális induktivitás tenzor a kereszttelítődés nem diagonális tagjait is tartalmazza. A sebességi előrecsatolásban az explicit szögderivált és a $\mathbf J\boldsymbol\lambda$ forgatási tag együtt szerepel. A visszafejtéses integrátor-telítésgátlás a $\Delta\mathbf u=\mathbf u_{\mathrm{sat}}-\mathbf u^*$ különbséget vezeti vissza, ahol $\mathbf u^*$ a PI és az előrecsatolás teljes feszültségigénye. A rajz általános feszültségkimenetű PI modellt szemléltet.*

#### Diszkrét inkrementális PI szabályozó

Rögzített erősítések mellett a feszültségkimenetű, inkrementális PI egy szokásos alakja:

$$
u_{x,\mathrm{PI}}(k)=u_{x,\mathrm{PI}}(k-1)
+K_{p,x}\big[e_x(k)-e_x(k-1)\big]
+K_{i,x}T_s e_x(k),\qquad x\in\{d,q\}.
\tag{5.99}
$$

Itt $e_x=i_x^*-i_x$, $K_p$ mértékegysége $\text{V/A}$, $K_i$ mértékegysége $\text{V}/(\text{A}\,\text{s})$. A tárolt kimenet a szabályozó állapota, amelynek inicializálása és korlátozása meghatározza a szabályozás indulását és telítési viselkedését.

Az integráló tag minden mintában $K_iT_se_x(k)$ feszültségnövekményt ad az előző kimenethez. A $K_iT_s$ szorzat ezért egyetlen, diszkrét integráló erősítésként is megadható. Ilyen paraméterezésnél a mintavételi idő már be van építve az értékébe, ezért a $T_s$ tényezőt egyszer kell figyelembe venni.

Erősítésváltáskor az új paraméterezés az előző mintából megmaradt állapotból folytatja a szabályozást. A tárolt kimenet és hibajel megfelelő kezelésével a feszültségparancs a paramétercsere során is folytonos maradhat. Ez a lökésmentes erősítésváltás feltétele.

#### A teljes fluxustérképes előrecsatolása

Az előrecsatolás a (5.31) áram- és szögfüggő fluxusmodelljét a referencia-munkapontban értékeli ki. A Fourier-felbontás és deriváltjai az 5.1.3. szakaszban szerepelnek. A szabályozási kiértékelés jelölése:

$$
\boldsymbol{\lambda}_{dq}^*
=\left.\boldsymbol{\lambda}_{dq}(\mathbf i_{dq},\theta_e)
\right|_{\mathbf i_{dq}=\mathbf i_{dq}^*},
\qquad
\mathbf L_{\mathrm{diff}}^*
=\left.\frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\mathbf i_{dq}}
\right|_{(\mathbf i_{dq}^*,\theta_e)}.
\tag{5.100}
$$

A $\mathcal H=\{2,4,6\}$ harmonikus rendek és a bilineáris áraminterpoláció megegyeznek az 5.1.3. szakaszban megadott modellel.

Itt $\mathbf L_{\mathrm{diff}}\equiv\mathbf L_{dq}$ a (5.35) differenciális induktivitás tenzora. Az előrecsatolás a teljes tenzort és a (5.32) explicit szögderiváltat használja, így a kereszttelítődés és a térharmonikusok hatását is megtartja.

Az áramreferencia deriváltja a $\dot{\mathbf i}_{dq}^*\approx[\mathbf i_{dq}^*(k)-\mathbf i_{dq}^*(k-1)]/T_s$ különbségi hányadossal közelíthető. A vizsgált szabályozó ezt a becsült deriváltat komponensenként korlátozza, mérsékelve a referencialépés induktív feszültségigényét. A beavatkozás az előrecsatolás deriválttagját érinti, az áramreferencia meredekségét változatlanul hagyja.

A fluxusmodell és deriváltjai ugyanazon $(\mathbf i_{dq}^*,\theta_e)$ referencia-munkapontban értendők. Az előrecsatolás és a PI feszültségkorrekciójának összege:

$$
\begin{aligned}
u_d^*&=u_{d,\mathrm{PI}}+R_si_d^*
+L_{dd}\frac{di_d^*}{dt}+L_{dq}\frac{di_q^*}{dt}
+\omega_e\left(\frac{\partial\lambda_d}{\partial\theta_e}-\lambda_q\right),\\
u_q^*&=u_{q,\mathrm{PI}}+R_si_q^*
+L_{qd}\frac{di_d^*}{dt}+L_{qq}\frac{di_q^*}{dt}
+\omega_e\left(\frac{\partial\lambda_q}{\partial\theta_e}+\lambda_d\right).
\end{aligned}
\tag{5.101}
$$

A (5.101) a (5.37)–(5.38) feszültségegyenlet referenciaáramokkal kiértékelt alakját adja a PI-korrekcióhoz. Az ohmos, induktív és sebességi feszültségtagok fizikai jelentése változatlan.

A modell a referenciaáramnál értékelt, míg a tényleges áram ettől eltérhet. A megmaradó áramhibát és a modell pontatlanságából eredő eltéréseket a PI visszacsatolás korrigálja.

A szenzor nélküli állapotbecslés álló koordinátarendszerű modelljével való kapcsolatot a (5.48)–(5.49) összefüggés adja meg. A forgó rendszer sebességi feszültségét ehhez az alábbi koordinátarendszer-váltási tag különbözteti meg:

$$
\mathbf P^T\mathbf e_{\alpha\beta}^{\mathrm{LUT}}
-\omega_e\left(
\frac{\partial\boldsymbol{\lambda}_{dq}}{\partial\theta_e}
+\mathbf J\boldsymbol{\lambda}_{dq}\right)
=-\omega_e\mathbf L_{\mathrm{diff}}\mathbf J\mathbf i_{dq}.
\tag{5.102}
$$

A $-\mathbf L_{\mathrm{diff}}\mathbf J\mathbf i_{dq}$ tag tehát az álló koordinátarendszerű modellhez tartozik, a (5.101) forgó rendszerbeli előrecsatolásához nem adható hozzá külön.

#### Vektoros feszültségkorlátozás és telítésgátlás

Az inverter a rendelkezésre álló egyenfeszültségből csak korlátozott nagyságú feszültségvektort tud előállítani. Ezért a (5.101) szerinti, PI-korrekciót és előrecsatolást egyaránt tartalmazó parancsot korlátozni kell. A kör alakú korlátozás $U_{\mathrm{lim}}$ határa a vizsgált hajtásban a megengedett kitöltési tartományt és a modulációs indexet is figyelembe veszi, így nem feltétlenül egyezik meg az ideális $U_{\mathrm{DC}}/\sqrt3$ értékkel.

A radiális korlátozás a határon belüli parancsot változatlanul hagyja, a határon kívülit pedig azonos irányban a körre vetíti:

$$
\mathbf u_{dq,\mathrm{sat}}^*=
\begin{cases}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|\le U_{\mathrm{lim}},\\
\dfrac{U_{\mathrm{lim}}}{\|\mathbf u_{dq}^*\|}\mathbf u_{dq}^*,
&\|\mathbf u_{dq}^*\|>U_{\mathrm{lim}} .
\end{cases}
\tag{5.103}
$$

Az iránymegőrzés a korlátozott parancsvektorra vonatkozik. Az inverter nemidealitásai és a később hozzáadott feszültségkomponensek a tényleges feszültséget módosíthatják.

A feszültség korlátozása azonban önmagában nem kezeli a PI állapotát. A korlátozás miatt az áramhiba fennmaradhat, az integráló hatás pedig tovább növelheti a kért feszültséget. Ez az integrátortelítődés a korlátozás megszűnése után is késleltetheti az áram visszatérését a referenciához. A telítésgátlás (anti-windup) célja ennek megelőzése. A klasszikus visszafejtéses módszer a megvalósítható és a kért feszültség különbségével korrigálja az integráló állapotot:

$$
\begin{aligned}
\mathbf z_I(k+1)&=\mathbf z_I(k)
+T_s\mathbf K_i\mathbf e(k)
+T_sK_{\mathrm{aw}}
\left[\mathbf u_{dq,\mathrm{sat}}^*(k)-\mathbf u_{dq}^*(k)\right],\\
\mathbf u_{dq,\mathrm{PI}}(k)&=\mathbf K_p\mathbf e(k)+\mathbf z_I(k).
\end{aligned}
\tag{5.104}
$$

Itt $\mathbf z_I$ feszültségdimenziójú integráló állapot, a pozitív $K_{\mathrm{aw}}$ visszavezetési erősítés mértékegysége $\text{s}^{-1}$. Telítéskor a különbségi tag a kért feszültség csökkentésének irányába hat, korlátozás nélkül pedig nulla. A különbséget a **teljes**, előrecsatolást is tartalmazó feszültségvektorból kell képezni, mert az előrecsatolás is felhasználja az inverter feszültségtartalékát. A (5.104) a feszültségkimenetű PI általános visszafejtéses telítésgátlását írja le [[16]](https://doi.org/10.1002/9780470876541), [[38]](https://doi.org/10.1109/CPE.2009.5156047).

A vizsgált áramhurok ettől eltérő megoldást alkalmaz: a feszültségkihasználtság alapján feltételesen korrigálja a tárolt szabályozói állapotot, a $d$ tengelyt előnyben részesítve. Ez szintén telítésgátló funkció, de nem a (5.104) szerinti visszafejtéses algoritmus. Az állapotkorrekció a szabályozó tárolt állapotára hat, míg a motor áramváltozását a korlátozott feszültség és a (5.39) gépdinamika határozza meg.

A telítésgátlás és a mezőgyengítés így két külön, egymást kiegészítő feladatot lát el: az előbbi a gyors áramhurok szabályozóállapotát védi, az utóbbi a lassabb referencia-generátorban feszültségkorláton belül megvalósítható árammunkapontot keres. Mindkét funkcióra a saját feladatának megfelelően szükség van.

#### Munkapontfüggő erősítésütemezés

Az 5.1.5. szakaszban bemutatott differenciális induktivitás a telítődés miatt munkapontfüggő. Az erősítésütemezés ehhez igazítja a PI hangolását, hogy a különböző munkapontokban közel azonos áramkövetési dinamikát adjon.

A névleges hangolás kiindulópontja egy helyileg szétcsatolt, elsőrendű $L\dot i+R_si=u$ csatorna, ahol $L$ a helyi differenciális induktivitás. A belső modellen alapuló (Internal Model Control, IMC) PI-hangolás a célzott $\omega_{\mathrm{bw}}$ körfrekvenciához $K_p=\omega_{\mathrm{bw}}L$, $K_i=\omega_{\mathrm{bw}}R_s$ erősítéseket rendel [[37]](https://doi.org/10.1109/28.658735). A két tengely saját differenciális induktivitását használva ebből a következő diagonális közelítés adódik:

$$
K_{p,d}=\omega_{\mathrm{bw}}L_{dd},\qquad
K_{p,q}=\omega_{\mathrm{bw}}L_{qq},\qquad
K_{i,d}=K_{i,q}=\omega_{\mathrm{bw}}R_s .
\tag{5.105}
$$

A (5.105) feszültségkimenetű PI-re vonatkozik, és csak az $L_{dd}$, illetve $L_{qq}$ elemek változását követi. Az $L_{dq}$ és $L_{qd}$ keresztcsatolási elemek figyelembevételét a teljes mátrixos $\mathbf K_p=\omega_{\mathrm{bw}}\mathbf L_{\mathrm{diff}}$ névleges összefüggés szemlélteti.

Az erősítések a sebesség és a nyomaték szerint megadott profilokkal is ütemezhetők. A profilváltásnál a hiszterézis mérsékelheti a kapcsolgatást, a (5.99) után ismertetett lökésmentes állapotkezelés pedig a feszültségparancs ugrását előzi meg. A mintavételi idő a diszkrét integráló erősítésbe a korábban megadott $K_iT_s$ szorzattal épül be.

Az ütemezés a helyi gépmodellhez igazítja a névleges hangolást. A tényleges áramhurok sávszélességét és stabilitási tartalékát az erősítések mellett a megmaradó keresztcsatolás, a diszkrét késleltetés és a mérési szűrés határozza meg. Feszültségtelítéskor az áramváltozás sebességét a rendelkezésre álló feszültség korlátozza [[37]](https://doi.org/10.1109/28.658735), [[40]](https://doi.org/10.1109/ACCESS.2025.3571610).

---

### 5.2.4. Térvektor-moduláció, inverter-nemidealitások és diszkrét késleltetések

A korlátozott feszültségparancsot az inverter kapcsolási állapotainak időbeli átlagolásával kell előállítani. A térvektor-moduláció (Space Vector Pulse Width Modulation, SVPWM) a két szintű inverter hat aktív és két zérus kapcsolási állapotát használja [[41]](https://doi.org/10.1109/5.301684).

Az 5-12. ábra a feszültséghexagon geometriai korlátait, egy szimmetrikus kapcsolási sorrendet és a szögelőretartás elvét mutatja.

![5-12. ábra: SVPWM feszültséghexagon és digitális végrehajtási időzítés](<abrak/figures/chapter2/fig_5_12_svpwm_hexagon_timing.png>)

*5-12. ábra: Ideális SVPWM feszültséghexagon, szimmetrikus kapcsolási sorrend és szögelőretartás. A beírt kör sugara $U_{\max}=U_{\mathrm{DC}}/\sqrt3$. A 000 és 111 kapcsolási állapot zérusvektort ad. A normalizált példa feszültségnormája $\|\mathbf u_{\alpha\beta}^*\|/U_{\mathrm{DC}}=0{,}5$, szektoron belüli szöge $28^\circ$. A kapcsolássor e referencia időátlagát állítja elő, holtidő és kitöltési korlát nélkül. Az időtengely $t/T_{\mathrm{PWM}}$. Az áramtranszformációhoz használt $\theta_I$ és a feszültségtranszformációhoz használt $\theta_U$ külön időponthoz tartozik. A $k_I$ és $k_U$ a késleltetések $T_s$ egységben megadott dimenziómentes paraméterei.*

#### Feszültségszintézis és amplitúdókonvenció

A parancsolt $\mathbf u_{\alpha\beta}^*$ vektor egy szektorban a két szomszédos aktív vektor és a zérusállapotok súlyozott átlaga. A kapcsolási periódust $T_{\mathrm{PWM}}$ jelöli:

$$
\begin{aligned}
\mathbf u_{\alpha\beta}^*T_{\mathrm{PWM}}
&=\mathbf V_xT_x+\mathbf V_yT_y+\mathbf V_0T_0,\\
T_0&=T_{\mathrm{PWM}}-T_x-T_y,\\
T_x&=\frac{\sqrt3\,T_{\mathrm{PWM}}}{U_{\mathrm{DC}}}
\|\mathbf u_{\alpha\beta}^*\|
\sin\left(\frac{\pi}{3}-\theta_{\mathrm{sec}}\right),\\
T_y&=\frac{\sqrt3\,T_{\mathrm{PWM}}}{U_{\mathrm{DC}}}
\|\mathbf u_{\alpha\beta}^*\|\sin\theta_{\mathrm{sec}} .
\end{aligned}
\tag{5.106}
$$

A $\theta_{\mathrm{sec}}\in[0,\pi/3]$ szög a parancsolt álló feszültségvektor szektoron belüli iránya. Az aktív vektorok normája $2U_{\mathrm{DC}}/3$, a zérusvektor pedig $\mathbf V_0=\mathbf0$. A lineáris szintézis feltétele $T_x,T_y,T_0\ge0$. A hexagonba írt $U_{\mathrm{DC}}/\sqrt3$ sugarú kör minden szögben teljesíti ezt a feltételt.

Az 5.1.2. szakasz amplitúdóinvariáns konvenciójában a vektornorma szimmetrikus szinuszos üzemben a fázisfeszültség csúcsértéke. A fázisfeszültség egy tekercsre, a vonali feszültség két fáziskivezetés közé értendő. A csúcsérték $\sqrt2$-vel osztva adja a fázis effektív értékét, ennek $\sqrt3$-szorosa pedig a vonali effektív érték. Az $U_{\max}=U_{\mathrm{DC}}/\sqrt3$ vektorhatárhoz így $U_{\mathrm{DC}}/\sqrt6$ fázis- és $U_{\mathrm{DC}}/\sqrt2$ vonali effektív feszültség tartozik.

A (5.106) a feszültség előállítását az egyes kapcsolási állapotok időtartamával írja le. A vizsgált hajtásban az SVPWM megvalósítása közvetlenül a három félhíd kitöltési tényezőit számítja. Ehhez a $dq$ parancsot három fázisparanccsá transzformálja, ezeket az egyenfeszültséggel normálja, majd a legnagyobb és a legkisebb érték alapján mindháromhoz azonos eltolást ad. Ez a közös módusú eltolás a parancsokat a rendelkezésre álló kitöltési tartományban középre helyezi.

Az azonos eltolás a fázisparancsok különbségeiből kiesik, ezért a motor vonali feszültségeit nem változtatja meg. A módszer a lineáris tartományban az SVPWM-mel azonos feszültségkihasználást ad. Ha az eltolt parancsok mégis túllépik a megengedett kitöltési tartományt, a korlátozás levágja őket, és ekkor a kívánt vonali feszültség már torzulhat. A túlmoduláció ennek a tartománynak a külön kezelése, nem a lineáris SVPWM egyszerű folytatása [[42]](https://doi.org/10.1109/63.261026).

#### Mintavétel, számítás és szögelőretartás

A digitális szabályozás késleltetése az ADC mintavételi időpontjából, a számításból, a PWM regiszterfrissítésből és a feszültség átlagolásából adódik. Ezeket az adott hardveres időzítés alapján kell összegezni. Egy $T_u$ frissítési periódusú zérusrendű tartó és $\tau_c$ tiszta késleltetés folytonos közelítése:

$$
G_{\mathrm{delay}}(s)=
e^{-s\tau_c}\frac{1-e^{-sT_u}}{sT_u}
\approx e^{-s(\tau_c+T_u/2)} .
\tag{5.107}
$$

A közelítés a kisfrekvenciás fázisviselkedést írja le. A szabályozó hangolásához a tényleges mintavételi és frissítési időpontokból származó késleltetés szükséges. Ha a kapcsolási, frissítési és szabályozási periódus eltér, ezek hatását külön kell figyelembe venni.

A forgó feszültségparancsot a várható alkalmazási időponthoz tartozó szöggel kell visszatranszformálni. Állandó sebességű extrapolációval:

$$
\theta_{e,u}(k)=
\operatorname{wrap}_{2\pi}
\big[\theta_e(k)+\omega_e(k)\tau_u\big] .
\tag{5.108}
$$

A vizsgált hajtás külön áram- és feszültségoldali szögelőretartási paramétert használ. Az áramtranszformáció szögét a mérés időpontjához, a feszültségtranszformáció szögét pedig a parancs várható alkalmazási időpontjához kell igazítani.

Az extrapoláció a szögkésés hatását mérsékli, miközben a visszacsatolási késleltetés továbbra is fennáll. Gyorsulás, sebességbecslési hiba és változó mintavételi idő mellett maradék szöghiba keletkezhet. Az áramszabályozó sávszélességét ezért a számítási és frissítési késleltetéssel együtt kell megválasztani [[43]](https://doi.org/10.1109/TIA.2003.810660).

#### Holtidő és inverterkompenzáció

Az 5.1.5. szakasz (5.76) modellje a tényleges és a parancsolt hídágfeszültség különbségét írja le. A kompenzáció ennek ellentétes előjelű korrekcióját adja a parancshoz. A holtidőhöz rendelt hibát $-U_{\mathrm{DC}}(t_{d,\mathrm{eff}}/T_{\mathrm{PWM}})\operatorname{sgn}(i_x)$ alakkal közelítve, és a (5.13), illetve (5.19) transzformációkat alkalmazva a hozzáadandó $dq$ feszültség:

$$
\Delta\mathbf u_{dq,\mathrm{dt}}=
\mathbf P^T(\theta_e)\frac23U_{\mathrm{DC}}
\frac{t_{d,\mathrm{eff}}}{T_{\mathrm{PWM}}}
\begin{bmatrix}
\operatorname{sgn}(i_a)-\tfrac12\operatorname{sgn}(i_b)-\tfrac12\operatorname{sgn}(i_c)\\
\tfrac{\sqrt3}{2}\operatorname{sgn}(i_b)-\tfrac{\sqrt3}{2}\operatorname{sgn}(i_c)
\end{bmatrix}.
\tag{5.109}
$$

A $t_{d,\mathrm{eff}}$ a holtidő és a kapcsolási késedelmek átlagos feszültséghatását közelítő időparaméter. Az előjel a modellezési rész konvencióját követi: a pozitív áram az invertertől a motor felé folyik. Nullaátmenet közelében az előjel-alapú kompenzáció érzékeny a mérési zajra és a vezetési mód változására [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469).

A vizsgált hajtás a kitöltési tényezőkben alkalmaz amplitúdó- és szögfüggő kompenzációt. Kis áramnál és kis feszültségnél külön engedélyfeltételek korlátozzák a korrekciót, és a tizenkét szögszakasz között simított átmenet érvényesül.

A kompenzáció dimenziómentes kitöltéskorrekciós beállítása $0{,}02425$, amely a kitöltési tényező módosításának skáláját adja meg. A (5.109) ezzel szemben az átlagfeszültség-hibát idődimenziójú $t_{d,\mathrm{eff}}$ paraméterrel írja le. Az inverter-nemidealitásokhoz kapcsolódó harmonikus áramtorzulás mérséklése az áramszabályozás külön feladata [[45]](https://doi.org/10.1109/TPEL.2022.3155243).

---

### 5.2.5. Felügyeleti nyomatékigény és aktív terhelés

A járműszintű felügyelet és a próbapadi sebességszabályozó eltérő célt szolgál. A felügyelet a vezető rásegítési igényét és a kormányérzetet alakítja, az aktív terhelés pedig ellenőrizhető vizsgálati munkapontot hoz létre.

Az 5-13. ábra e két funkcionális láncot különíti el: a járműoldali nyomatékképzés mellett a próbapadi aktív terhelés sebességszabályozását szemlélteti.

![5-13. ábra: Felügyeleti nyomatékképzés és aktív terhelés funkcionális sémája](<abrak/figures/chapter2/fig_5_13_supervisory_and_active_load_control.png>)

*5-13. ábra: A járműszintű rásegítési nyomatékképzés és az aktív terhelés elvi felépítése. A terhelési ágban a pozitív $T_{\mathrm{load}}$ a pozitív forgásirány ellen hat, ezért $J_{\mathrm{eq}}\dot\omega_m=T_e-T_{\mathrm{load}}-B_{\mathrm{eq}}\omega_m$. Pozitív PI-erősítésekhez így $e_\omega=\omega_m-\omega_{\mathrm{ref}}$ hibajel tartozik: a túl nagy sebesség növeli a fékezőnyomatékot. A (5.111) pozitív forgásirányba gyorsító nyomatékkonvenciójához $T_{\mathrm{load}}=-T_{\mathrm{act}}$ tartozik. A sebességjelek mechanikai szögsebességek. Az $n$ percenkénti fordulatszámból $\omega_m=2\pi n/60$ adódik.*

#### Felügyeleti nyomatékképzés

A rásegítési nyomatékigény általános funkcionális felbontása:

$$
T_{\mathrm{req}}=
T_{\mathrm{assist}}(T_{\mathrm{bar}},v_{\mathrm{veh}})
+T_{\mathrm{return}}(\theta_{\mathrm{sw}},v_{\mathrm{veh}})
-D_{\mathrm{active}}(v_{\mathrm{veh}})\dot\theta_{\mathrm{sw}}
+T_{\mathrm{friction}}(\theta_{\mathrm{sw}},\dot\theta_{\mathrm{sw}},T).
\tag{5.110}
$$

A tagok rendre a rásegítést, a visszatérítést, a csillapítást és a súrlódáskompenzációt írják le. A csillapítási tényező nemnegatív, a visszatérítő és súrlódáskompenzáló tagok előjele a kívánt hatás szerint választandó. A súrlódáskompenzáció nem kezelhető pusztán a járműsebesség függvényében adott, állandó előjelű nyomatékként.

A (5.110) szakirodalmi funkcionális felbontása a járműszintű nyomatékigényt létrehozó fő hatásokat foglalja össze [[47]](https://doi.org/10.1016/S0389-4304(01)00126-6). Az így képzett nyomatékkérés a belső hajtásszabályozás bemenete.

#### Aktív terhelési sebességhurok

Az aktív terhelési sebességhurok a (5.67) mechanikai modelljére épül. A próbapad tengelyére redukált tehetetlenséget és viszkózus csillapítást itt $J_{\mathrm{eq}}$, illetve $B_{\mathrm{eq}}$ jelöli, a $T_e$ pedig a vizsgált motor két csatornájának eredő elektromágneses nyomatéka. A pozitív irányba gyorsító terhelőgépi nyomaték legyen $T_{\mathrm{act}}=-T_L$. Ezzel $J_{\mathrm{eq}}\dot\omega_m=T_e+T_{\mathrm{act}}-B_{\mathrm{eq}}\omega_m$, amelyből tehetetlenségi és súrlódási előrecsatolással a következő parancs adódik:

$$
\begin{aligned}
T_{\mathrm{act}}^*&=
J_{\mathrm{eq}}\frac{d\omega_{\mathrm{ref}}}{dt}
+B_{\mathrm{eq}}\omega_{\mathrm{ref}}-\hat T_e
+K_{p,\mathrm{spd}}(\omega_{\mathrm{ref}}-\omega_m)
+K_{i,\mathrm{spd}}\int(\omega_{\mathrm{ref}}-\omega_m)\,dt .
\end{aligned}
\tag{5.111}
$$

A $\hat T_e$ előrecsatolás opcionális. Nélküle a PI integráló tagja állítja elő a vizsgált motor nyomatékával szembeni stacionárius ellennyomatékot.

Ha a terhelőnyomatékot előjeles $T_{\mathrm{load}}$ mennyiségként definiálják, amely pozitív érték esetén a pozitív szögirány ellen hat, akkor $T_{\mathrm{load}}=-T_{\mathrm{act}}$, és a parancs előjelei ennek megfelelően átalakulnak. Az 5-13. ábra ezt a konvenciót követi: $J_{\mathrm{eq}}\dot\omega_m=T_e-T_{\mathrm{load}}-B_{\mathrm{eq}}\omega_m$, ezért pozitív PI-erősítésekhez $\omega_m-\omega_{\mathrm{ref}}$ hibajel tartozik. A (5.111) és az ábra ugyanazt a visszacsatolási irányt írja le két eltérő nyomatékelőjellel.

A terhelőgép nyomaték- és teljesítményhatára kijelöli a létrehozható vizsgálati munkapontokat. A sebességszabályozó nyomatékparancsa ezekhez a határokhoz igazodik, telítéskor pedig a telítésgátlás kezeli az integráló állapotot. A sebességkövetés jellemzői a mechanikai rotorfordulatszám referenciaeltérése és beállt állapotbeli ingadozása. A két motorcsatorna eredő elektromágneses nyomatéka és a terhelőgép ellennyomatéka együtt határozza meg a tengely dinamikáját.

---

### 5.2.6. Üzemi korlátok, hibakezelés és felügyelt nyomatékleépítés

A nyomatékkérés teljesíthetőségét a hajtás megengedett fordulatszám- és nyomatéktartománya, valamint áram-, feszültség- és hőmérsékleti korlátai határozzák meg. A normál működés közbeni korlátozás, a felügyelt leállítás és az azonnali hibavédelmi letiltás eltérő feladatot lát el.

#### Üzemi korlátozás és termikus leértékelés

Az **áramkorlátozás** a megengedett áramvektort határolja. Az áramnorma-korlát mellett a negatív $d$ áramot is korlátozni kell a permanens mágnesek demagnetizációs határa szerint. A megengedett nyomatékot ezért nemcsak az áram nagysága, hanem a választható $dq$ munkapont is meghatározza.

Az áramhatáron belüli munkapont csak akkor követhető, ha az inverter a szükséges feszültséget is elő tudja állítani. A **feszültségfelügyelet** ezért feszültségletöréskor szűkíti a megengedett munkaponttartományt. Generátoros üzemben a hajtás energiát ad vissza az egyenfeszültségű hálózatba. Ha a hálózat ezt nem tudja fogadni, a feszültség növekedése a generátoros nyomaték korlátozását is szükségessé teheti.

A **termikus leértékelés** a melegedés hatására tovább csökkenti a megengedett áramot. Elvi leírása $I_{\max,\mathrm{derated}}=k_{\mathrm{therm}}I_{\max}$, ahol $0\le k_{\mathrm{therm}}\le1$. A teljesítményfélvezetők, a tekercselés és a permanens mágnesek eltérő hőmérsékleti időállandóval és megengedett határral rendelkeznek. Az egyes mért vagy becsült hőállapotokhoz tartozó áramhatárok közül a legszigorúbb adja az eredő korlátot. A hőállapotok meghatározása és a leértékelési karakterisztikák külön kalibrációt igényelnek [[48]](https://doi.org/10.1109/OJPEL.2020.3014443).

Ezek a határok együtt jelölik ki a referencia-generátor számára megengedett árammunkapontokat. Az áramhurok a kiválasztott referenciát a rendelkezésre álló feszültséggel követi, a telítésgátlás pedig a szabályozóállapot felhalmozódását kezeli. A hibavédelem ezektől elkülönülő feladat.

#### Felügyelt leállítás és hibavédelmi letiltás

Ha a leállítási kérés és a hajtás állapota megengedi a fokozatos beavatkozást, alkalmazható **felügyelt nyomatékleépítés (ramp-down)**. Ennek során az áramreferenciák szabályozott ütemben nullára csökkennek, majd a felügyelet ellenőrzi a leépítés befejezését. Az 5-14. ábra az előbb tárgyalt termikus leértékelést és ezt a referencialeépítést szemlélteti normalizált koordinátákkal.

![5-14. ábra: Termikus leértékelés és felügyelt nyomatékleépítés szemléltetése](<abrak/figures/chapter2/fig_5_14_thermal_derating_and_rampdown.png>)

*5-14. ábra: Termikus leértékelés és felügyelt referencialeépítés normalizált elméleti szemléltetése. A hőmérsékleti koordináta $\xi=(T-T_1)/(T_2-T_1)$, ahol $T_2>T_1$. A bemutatott profil $I_{\max}/I_{\mathrm{nom}}=\max(0,\min(1,1-\xi))$. Az időkoordináta $t/\tau_{\mathrm{ramp}}$, ahol $\tau_{\mathrm{ramp}}>0$ a választott lefutási idő. A referencia a kezdeti $I_0$ értékkel normált. A normalizálás a profilok alakját a konkrét hőmérsékleti határoktól és lefutási időtől függetlenül mutatja be. A felügyelt leépítéstől elkülönül az azonnali hardveres letiltás útvonala.*

A referenciák csökkentésére egy komponensenkénti meredekségkorlátozó elvi alakja:

$$
i_{x,\mathrm{ref}}(k+1)=i_{x,\mathrm{ref}}(k)
+\operatorname{sat}_{[-r_xT_{\mathrm{slow}},\,r_xT_{\mathrm{slow}}]}
\big[-i_{x,\mathrm{ref}}(k)\big],\qquad x\in\{d,q\}.
\tag{5.112}
$$

Az $r_x>0$ megengedett áramváltozási sebesség mértékegysége $\text{A/s}$, a $T_{\mathrm{slow}}>0$ a referencia-generátor frissítési periódusa. A referencia egy lépésben legfeljebb $r_xT_{\mathrm{slow}}$ értékkel közelít a nullához, és az utolsó lépésben pontosan nullára áll be. A leépítés idejét így az induló áram és a választott meredekség határozza meg. A hozzá tartozó nyomaték lefutását az áramkövetés és a nemlineáris fluxustérkép alakítja, ezért az áramreferencia és a nyomaték időbeli lefutása különbözik.

A leépítés befejezését a referencia nullára csökkentése mellett a tényleges áram- és nyomatékállapot alapján kell megítélni. A visszaigazolás és az újraengedélyezés a felügyeleti hibakezelés része.

A normál üzemi áramkorlátozástól külön funkció a túláramvédelem, amely a szabályozási tartományon kívüli hibás állapotokat kezeli. Ha egy súlyos hardverhiba azonnali letiltást igényel, ennek haladéktalan végrehajtása elsőbbséget élvez a felügyelt leépítéssel szemben. Az egyes hibákhoz rendelt beavatkozást és annak időzítését a veszélyelemzés, a teljes hibakezelési lánc és a diagnosztikai lefedettség alapján kell meghatározni.

A modellezési és a szabályozási rész így közös összefüggésrendszert használ: a nyomatékmodell az áramreferencia kiválasztását, a feszültségegyenlet annak követését, a mechanikai modell pedig a terheléssel való kapcsolatot írja le. A felügyelet határozza meg az engedélyezett üzemi tartományt, a FOC ezen belül valósítja meg a nyomatékképzést.

---

### Hivatkozott szakirodalom az 5.2. alfejezethez

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** *“Innovation drivers for electric power-assisted steering,”* IEEE Control Systems Magazine, vol. 23, no. 6, pp. 30–39, Dec. 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[3]](https://www.iso.org/standard/68383.html)** International Organization for Standardization, *“Road vehicles — Functional safety — Part 1: Vocabulary,”* ISO 26262-1:2018, Geneva, Switzerland, 2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul, *Control of Electric Machine Drive Systems*, IEEE Press / Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa, and K. Taniguchi, *“Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity,”* IEEE Transactions on Industry Applications, vol. 26, no. 5, pp. 866–871, 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong and N. Ertugrul, *“Field-weakening performance of interior permanent-magnet motors,”* IEEE Transactions on Industry Applications, vol. 38, no. 5, pp. 1251–1258, Sep./Oct. 2002, doi: [10.1109/TIA.2002.803013](https://doi.org/10.1109/TIA.2002.803013).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi and S.-K. Sul, *“Inverter output voltage synthesis using novel dead time compensation,”* IEEE Transactions on Power Electronics, vol. 11, no. 2, pp. 221–227, Mar. 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[35]](https://doi.org/10.1109/IECON.2016.7793556)** E. Trancho, E. Ibarra, A. Arias, C. Salazar, I. Lopez, A. Diaz de Guerenu, and A. Peña, *“IPMSM Torque Control Strategies Based on LUTs and VCT Feedback for Robust Control under Machine Parameter Variations,”* in IECON 2016, Florence, Italy, pp. 2833–2838, 2016, doi: [10.1109/IECON.2016.7793556](https://doi.org/10.1109/IECON.2016.7793556).
* **[[36]](https://doi.org/10.1109/IPEC.2010.5543323)** J. H. Liaw, Y. H. Liao, C. W. Tung, S. M. Sue, and Y. S. Huang, *“A Robust Field-Weakening Control Strategy for IPMSM Drives,”* in IPEC 2010 – ECCE Asia, Sapporo, Japan, pp. 605–611, 2010, doi: [10.1109/IPEC.2010.5543323](https://doi.org/10.1109/IPEC.2010.5543323).
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors and H.-P. Nee, *“Model-based current control of AC machines using the internal model control method,”* IEEE Transactions on Industry Applications, vol. 34, no. 1, pp. 133–141, 1998, doi: [10.1109/28.658735](https://doi.org/10.1109/28.658735).
* **[[38]](https://doi.org/10.1109/CPE.2009.5156047)** J. Espina, A. Arias, J. Balcells, and C. Ortega, *“Speed Anti-Windup PI Strategies Review for Field Oriented Control of Permanent Magnet Synchronous Machines,”* in CPE 2009, Badajoz, Spain, pp. 279–285, 2009, doi: [10.1109/CPE.2009.5156047](https://doi.org/10.1109/CPE.2009.5156047).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler, and M. Trlep, *“Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor,”* IEEE Transactions on Industry Applications, vol. 39, no. 5, pp. 1264–1271, Sep./Oct. 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[40]](https://doi.org/10.1109/ACCESS.2025.3571610)** T. D. C. Busarello, A. Bubshait, O. V. S. R. Varaprasad, A. Alsaleem, and M. G. Simões, *“A Comprehensive Methodology of Field-Oriented Control Design With Parameter Variation Analysis for Interior Permanent Magnet Synchronous Machine Drives,”* IEEE Access, vol. 13, pp. 89524–89541, 2025, doi: [10.1109/ACCESS.2025.3571610](https://doi.org/10.1109/ACCESS.2025.3571610).
* **[[41]](https://doi.org/10.1109/5.301684)** J. Holtz, *“Pulsewidth modulation for electronic power conversion,”* Proceedings of the IEEE, vol. 82, no. 8, pp. 1194–1214, 1994, doi: [10.1109/5.301684](https://doi.org/10.1109/5.301684).
* **[[42]](https://doi.org/10.1109/63.261026)** J. Holtz, W. Lotzkat, and A. M. Khambadkone, *“On continuous control of PWM inverters in the overmodulation range including the six-step mode,”* IEEE Transactions on Power Electronics, vol. 8, no. 4, pp. 546–553, Oct. 1993, doi: [10.1109/63.261026](https://doi.org/10.1109/63.261026).
* **[[43]](https://doi.org/10.1109/TIA.2003.810660)** B.-H. Bae and S.-K. Sul, *“A compensation method for time delay of full-digital synchronous frame current regulator of PWM AC drives,”* IEEE Transactions on Industry Applications, vol. 39, no. 3, pp. 802–810, May/Jun. 2003, doi: [10.1109/TIA.2003.810660](https://doi.org/10.1109/TIA.2003.810660).
* **[[44]](https://doi.org/10.1109/28.845057)** F. Briz, M. W. Degner, and R. D. Lorenz, *“Analysis and design of current regulators using complex vectors,”* IEEE Transactions on Industry Applications, vol. 36, no. 3, pp. 817–825, 2000, doi: [10.1109/28.845057](https://doi.org/10.1109/28.845057).
* **[[45]](https://doi.org/10.1109/TPEL.2022.3155243)** Z. Chen, T. Shi, Z. Lin, Z. Wang, and X. Gu, *“Analysis and Control of Current Harmonic in IPMSM Field-Oriented Control System,”* IEEE Transactions on Power Electronics, vol. 37, no. 8, pp. 9571–9585, Aug. 2022, doi: [10.1109/TPEL.2022.3155243](https://doi.org/10.1109/TPEL.2022.3155243).
* **[[46]](https://doi.org/10.1109/TPEL.2019.2900599)** G. Feng, C. Lai, W. Li, J. Tjong, and N. C. Kar, *“Open-Phase Fault Modeling and Optimized Fault-Tolerant Control of Dual Three-Phase Permanent Magnet Synchronous Machines,”* IEEE Transactions on Power Electronics, vol. 34, no. 11, pp. 11116–11127, Nov. 2019, doi: [10.1109/TPEL.2019.2900599](https://doi.org/10.1109/TPEL.2019.2900599).
* **[[47]](https://doi.org/10.1016/S0389-4304(01)00126-6)** R. Chabaan, *“Control of electrical power assist systems: H∞ design, torque estimation and structural stability,”* JSAE Review, vol. 22, no. 4, pp. 435–444, Oct. 2001, doi: [10.1016/S0389-4304(01)00126-6](https://doi.org/10.1016/S0389-4304(01)00126-6).
* **[[48]](https://doi.org/10.1109/OJPEL.2020.3014443)** J. Wölfle, M. Nitzsche, J. Ruthardt, and J. Roth-Stielow, *“Junction Temperature Control System to Increase the Lifetime of IGBT-Power-Modules in Synchronous Motor Drives Without Affecting Torque and Speed,”* IEEE Open Journal of Power Electronics, vol. 1, pp. 273–283, 2020, doi: [10.1109/OJPEL.2020.3014443](https://doi.org/10.1109/OJPEL.2020.3014443).
* **[[49]](https://doi.org/10.26190/unsworks/31194)** M. Gao, *“Control of a High-speed (<50,000 rpm) Interior Permanent Magnet Synchronous Motor,”* Ph.D. dissertation, UNSW Sydney, 2025, doi: [10.26190/unsworks/31194](https://doi.org/10.26190/unsworks/31194).
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando, and P. Guglielmi, *“Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range,”* in ISIE 2010, Bari, Italy, pp. 1271–1277, 2010, doi: [10.1109/ISIE.2010.5637031](https://doi.org/10.1109/ISIE.2010.5637031).
* **[[54]](https://doi.org/10.1109/TTE.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo, and E. A. Grunditz, *“Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications,”* IEEE Transactions on Transportation Electrification, vol. 2, no. 2, pp. 150–159, Jun. 2016, doi: [10.1109/TTE.2016.2528505](https://doi.org/10.1109/TTE.2016.2528505).
* **[[55]](https://doi.org/10.1109/TEC.2006.875469)** N. Urasaki, T. Senjyu, K. Uezato, and T. Funabashi, *“Adaptive Dead-Time Compensation Strategy for Permanent Magnet Synchronous Motor Drive,”* IEEE Transactions on Energy Conversion, vol. 22, no. 2, pp. 271–280, Jun. 2007, doi: [10.1109/TEC.2006.875469](https://doi.org/10.1109/TEC.2006.875469).
