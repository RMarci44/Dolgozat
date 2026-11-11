## 5.2. IPMSM mezőorientált szabályozása

Az 5.1. alfejezet a feszültség, az áram és az elektromágneses nyomaték kapcsolatát vezette le a motor fizikai modelljéből. A mezőorientált szabályozás (FOC) ezt a kapcsolatot fordított irányban használja: a kívánt nyomatékigényhez az üzemi korlátok között optimális $(i_d^*, i_q^*)$ árammunkapontot választ, majd az áramhiba megszüntetéséhez feszültségparancsot képez. Mivel a forgórésszel együtt forgó $dq$ koordináta-rendszerben az állórész szinuszos áramai állandósult üzemben egyenmennyiségekké válnak, a két tengely árama arányos–integráló (PI) szabályozókkal követhető [[16]](https://doi.org/10.1002/9780470876541), míg a tengelyek közötti nemlineáris mágneses csatolásokat a teljes fluxusmodellből képzett feszültség-előrecsatolás kompenzálja.

### 5.2.1. Két időléptékű felépítés

A szabályozó két időléptékű felépítését az 5-3. ábra mutatja. Mivel a kormányrásegítési nyomatékigény és a motor fordulatszámától függő mezőgyengítési munkapont a villamos tranzienseknél lassabban változik, a felső szintű $(i_d^*, i_q^*)$ áramreferencia-generálás $1\ \text{ms}$-os periódussal fut. A kis induktivitású motor fázisáramainak pontos követése és a nagyfrekvenciás helyzetbecslés ezzel szemben gyors beavatkozást igényel, ezért a belső áramszabályozó hurok az $f_{\mathrm{PWM}}=10\ \text{kHz}$-es kapcsolási frekvenciával azonos, $T_s=100\ \mu\text{s}$-os mintavételi periódussal működik (az analóg–digitális átalakító mintavétele és a PWM-frissítés cikluson belüli fázisviszonyát az 5.2.3. alfejezet tárgyalja). Normál üzemben a két háromfázisú tekercsrendszer egyenlő arányban osztozik a nyomatékigényen. Ha az egyik csatorna meghibásodik, az ép tekercsrendszer a saját áram- és hőkorlátjáig (felezett maximális nyomatékkal) önállóan is képes fenntartani a kormányrásegítést [[3]](https://www.iso.org/standard/68383.html).

![5-3. ábra: A mezőorientált szabályozás funkcionális felépítése](<../abrak/figures/chapter2/fig_5_9_foc_cascade_architecture.png>)

*5-3. ábra: A duális háromfázisú EPS-hajtás referencia-generáló és gyors áramszabályozó szintje. A mezőgyengítés a lassabb szint feladata.*

Az 5-4. ábra egy csatorna áramszabályozóját és becslőjét mutatja. Az $\mathbf i^*_{dq}$ referenciát a PI-szabályozó és fluxustérképes előrecsatolás alakítja feszültségparanccsá. Ezt az inverz Park-transzformáció és a térvektor-moduláció (SVPWM) kapcsolójelekké alakítja. Szenzor nélküli módban a koordináta-transzformációk és az előrecsatolás a hibrid becslő $\hat\theta_e,\hat\omega_e$ értékeit használják. Kis fordulatszámon a HFI-jel a feszültségparancsra szuperponálódik.

![5-4. ábra: A mezőorientált és szenzor nélküli szabályozás blokkvázlata](<../abrak/figures/chapter2/fig_5_16_foc_sensorless_block_diagram.png>)

*5-4. ábra: Az áramszabályozó és a hibrid szenzor nélküli helyzetbecslő blokkvázlata. A szaggatott nyíl a HFI-injektálást jelöli a feszültségparancson.*

### 5.2.2. Áramreferencia és üzemi tartomány

**Maximális nyomaték/áram (MTPA) vezérlés.**

Egy adott nyomatékot több $(i_d,i_q)$ pár is létrehozhat, ezért a referencia-generátor az üzemi tartományban választ munkapontot. Alapfordulatszám alatt az MTPA a kért nyomatékot a legkisebb áramamplitúdóval, így a legkisebb rézveszteséggel adja [[18]](https://doi.org/10.1109/28.60058). A telítődés, kereszttelítődés és hőmérséklet módosítja az optimális pályát [[54]](https://doi.org/10.1109/tte.2016.2528505), ezért a munkapontot a szögátlagolt fluxustérkép nyomatékfüggvényén végzett feltételes minimalizálás adja:

$$
\begin{aligned}
\mathbf i_{dq,\mathrm{MTPA}}^*
&=\arg\min_{\mathbf i_{dq}\in\mathcal D_{\mathrm{LUT}}}
(i_d^2+i_q^2),\\
\bar T_{e,1}(\mathbf i_{dq})&=T_{\mathrm{ref}},
\qquad i_d^2+i_q^2\le I_{\max}^2 .
\end{aligned}
\tag{5.91}
$$

Itt $\bar T_{e,1}$ egy tekercsrendszer átlagnyomatéka, $\mathcal D_{\mathrm{LUT}}$ a fluxus-keresőtábla (LUT) tartománya, $I_{\max}$ a csatornaáram-korlát. Ha a kért nyomaték nem érhető el, az igény az előjelének megfelelő, megengedett nyomatékhatárra korlátozódik, majd ehhez a legkisebb áramú munkapont választható.

Telítetlen, állandó $L_d<L_q$ paraméterű határesetben az (5.66) nyomaték adott $I_a=\sqrt{i_d^2+i_q^2}$ áramamplitúdónál $i_d$ szerint analitikusan maximalizálható, ahol $i_q=\sqrt{I_a^2-i_d^2}$. A $\Delta L=L_q-L_d$ jelöléssel a derivált nullhelye a $2\Delta L\,i_d^2-\Psi_{\mathrm{PM}}i_d-\Delta L\,I_a^2=0$ egyenletet adja. Ennek negatív gyöke adja a klasszikus MTPA-összefüggést [[17]](https://doi.org/10.1109/TIA.1986.4504786):

$$
i_{d,\mathrm{MTPA}}=
\frac{\Psi_{\mathrm{PM}}}{4(L_q-L_d)}
-\sqrt{\frac{\Psi_{\mathrm{PM}}^2}{16(L_q-L_d)^2}+\frac{I_a^2}{2}} .
\tag{5.89}
$$

Szaliencia nélküli ($L_d=L_q$) gépben a reluktancianyomaték eltűnik, így $i_{d,\mathrm{MTPA}}=0$ adja a legkisebb áramot, szaliens ($L_q>L_d$) IPMSM-ben azonban a reluktancianyomaték kihasználásához negatív $i_d$ áram szükséges. Telítődő motorban az (5.89) zárt képlet helyett az (5.91) térképalapú keresés adja a pontos munkapontot.

**Feszültségkorlát és mezőgyengítés (FW).**

Állandósult áramnál és az ohmos esést elhanyagolva az (5.36) lineáris határesete $\mathbf u_{dq}\approx\omega_e[-L_qi_q,\Psi_{\mathrm{PM}}+L_di_d]^T$. A fordulatszám növekedésével e vektor normája eléri az inverter határát. SVPWM mellett a torzításmentes fázisfeszültség csúcsértéke $U_{\max}=U_{\mathrm{DC}}/\sqrt3=16{,}17\ \text{V}$, ha $U_{\mathrm{DC}}=28\ \text{V}$. A holtidő és a szabályozási tartalék miatt a referencia-generátor $k_v=0{,}89$-et, azaz $U_{\mathrm{lim}}\approx14{,}4\ \text{V}$-ot engedélyez. Nagy fordulatszámon az állandóparaméterű feszültségkorlát az áramsíkon ellipszis [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
\left(\Psi_{\mathrm{PM}}+L_di_d\right)^2+\left(L_qi_q\right)^2
\le\left(\frac{U_{\max}}{|\omega_e|}\right)^2 .
\tag{5.94}
$$

Az (5.94) feszültségellipszis középpontja az $(i_d,i_q)=(-\Psi_{\mathrm{PM}}/L_d,0)$ pontban fekszik, féltengelyei pedig $U_{\max}/(|\omega_e|L_d)$ és $U_{\max}/(|\omega_e|L_q)$ nagyságúak, így a fordulatszám növekedésével a megengedett feszültségtartomány a középpont felé zsugorodik. Fizikailag a középpont az az állapot, amelyben a negatív $i_d$ áram pontosan kioltja az állandómágnes $\Psi_{\mathrm{PM}}$ fluxusát ($\lambda_d=0$). Az ehhez szükséges áram nagysága a karakterisztikus áram, $I_{\mathrm{ch}}=\Psi_{\mathrm{PM}}/L_d$ [[19]](https://doi.org/10.1109/TIA.2002.803013). Az 5-1. táblázat mezőgyengítési tartományra jellemző $L_d=84{,}7\ \mu\text{H}$ és $\Psi_{\mathrm{PM}}=12{,}482\ \text{mWb}$ értékeivel $I_{\mathrm{ch}}\approx147\ \text{A}$ adódik (a nemlineáris motorban a pontos középpontot a fluxustérkép $\lambda_d(i_d,0)=0$ helye jelöli ki).

Ha az igényelt $U_{\mathrm{mag}}=\sqrt{(u_d^*)^2+(u_q^*)^2}$ eléri $U_{\mathrm{lim}}=k_vU_{\max}$ értékét, az FW-szabályozó negatív $\Delta i_{d,\mathrm{FW}}$ korrekcióval csökkenti a fluxust, és a munkapontot a feszültséghatárra viszi [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
\begin{aligned}
e_U&=U_{\mathrm{lim}}-U_{\mathrm{mag}},\\
\Delta i_{d,\mathrm{FW}}
&=\operatorname{sat}_{[\Delta i_{d,\min},0]}
\left(K_{p,\mathrm{fw}}e_U+
K_{i,\mathrm{fw}}\int e_U\,dt\right),\\
i_d^*&=\operatorname{sat}_{[i_{d,\min},i_{d,\max}]}
(i_{d,\mathrm{MTPA}}^*+\Delta i_{d,\mathrm{FW}}).
\end{aligned}
\tag{5.95}
$$

Ha $U_{\mathrm{mag}}\le U_{\mathrm{lim}}$, az FW-korrekció nulla, a munkapont MTPA-n marad. Túllépéskor a pozitív erősítésű PI negatívabb $i_d^*$-t ad, $i_q^*$-t az áramkorláthoz igazítja.

**Maximális nyomaték/feszültség (MTPV) határpálya.**

Mivel $I_{\mathrm{ch}}<I_{\max}$, a feszültségellipszis középpontja az áramkorláton belül van. Nagy sebességnél ezért a legnagyobb nyomaték a feszültséghatáron, az MTPV-pályán adódik. Veszteségmentes állandóparaméterű modellben a (5.94) ellipszis a fluxussíkon $C=U_{\max}/|\omega_e|$ sugarú kör. A lineáris fluxusmodellben az (5.66) nyomaték $\lambda_q(L_q\Psi_{\mathrm{PM}}-\Delta L\,\lambda_d)$-vel arányos. A $\lambda_q=\sqrt{C^2-\lambda_d^2}$ feltételt behelyettesítve a derivált nullhelye $2\Delta L\,\lambda_d^2-L_q\Psi_{\mathrm{PM}}\lambda_d-\Delta L\,C^2=0$. A kisebb gyökből és az $i_d=(\lambda_d-\Psi_{\mathrm{PM}})/L_d$ összefüggésből adódik az (5.97) pálya [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013), [[53]](https://doi.org/10.1109/ISIE.2010.5637031):

$$
i_{d,\mathrm{MTPV}}=
-\frac{\Psi_{\mathrm{PM}}}{L_d}
+\frac{L_q\Psi_{\mathrm{PM}}-
\sqrt{(L_q\Psi_{\mathrm{PM}})^2+8(L_q-L_d)^2C^2}}
{4L_d(L_q-L_d)} .
\tag{5.97}
$$

Az $i_{q,\mathrm{MTPV}}=\sqrt{C^2-(\Psi_{\mathrm{PM}}+L_di_{d,\mathrm{MTPV}})^2}/L_q$ érték addig érvényes, amíg az áramkorlát teljesül. A sebesség növelésével $C$ csökken, az MTPV-munkapont a $(-\Psi_{\mathrm{PM}}/L_d,0)$ középpont felé tart, a maximális nyomaték pedig mérséklődik. Telítődő motorban az MTPV-pályát a szögátlagolt fluxustérképből, az ohmos eséssel együtt kell meghatározni.

**Az állandó paraméterű és a fluxustérképes munkapontgörbék összevetése.**

Az 5-5. ábra egy motorfél munkapontgörbéit hasonlítja össze állandó paraméterekkel ($L_d=84{,}7\ \mu\text{H}$, $L_q=101{,}1\ \mu\text{H}$, $\Psi_{\mathrm{PM}}=12{,}482\ \text{mWb}$), illetve a telítést és kereszttelítést figyelembe vevő szögátlagolt fluxustérképpel. Mindkét panel $U_{\mathrm{DC}}=28\ \text{V}$, $U_{\mathrm{lim}}\approx14{,}4\ \text{V}$ és $\|\mathbf i_{dq}\|_{\max}=230\ \text{A}$ mellett készült. A térképes modellben a nagy $i_q$-hoz tartozó telítés módosítja a nyomatékkontúrokat és az MTPA/MTPV-pályát. A 230 A-es határkörön motorfelenként kb. 14,3 N m adódik, míg a szabályozó korlátja 12 N m/csatorna.

![5-5. ábra: Projektparaméteres állandó modell és szögátlagolt fluxustáblák munkapontgörbéinek összehasonlítása](<../abrak/figures/chapter2/fig_5_10_operating_regions_dq_plane.png>)

*5-5. ábra: Egy motorfél munkapontgörbéi a $dq$ áramsíkon: (a) állandó paraméterű modell, (b) a szögátlagolt fluxustáblákon alapuló nemlineáris modell. A zöld pálya az MTPA, a kék a mezőgyengítés, a narancssárga a feszültségoptimum (MTPV) szakasz. A feszültséghatárok $n=2000$, $3000$ és $4500\ \text{min}^{-1}$ fordulatszámhoz tartoznak, az áramkorlát $230\ \text{A}$.*

### 5.2.3. Gyors áramszabályozás

**Diszkrét PI-szabályozó és hangolás.**

A $T_s=100\ \mu\text{s}$ periódusú belső áramhurokban a $d$ és $q$ tengelyű $e_x=i_x^*-i_x$ ($x\in\{d,q\}$) áramhibát diszkrét, inkrementális arányos–integráló (PI) szabályozó dolgozza fel:

$$
u_{x,\mathrm{PI}}(k)=u_{x,\mathrm{PI}}(k-1)
+K_{p,x}[e_x(k)-e_x(k-1)]
+K_{i,x}T_se_x(k),\qquad x\in\{d,q\}.
\tag{5.99}
$$

Az előrecsatolás csökkenti a tengelyek közötti csatolást, ezért egy-egy áramkomponens viselkedése az $L_{xx}\dot i_x+R_si_x=u_x$ elsőrendű modellel közelíthető. A belső modellen alapuló (Internal Model Control, IMC) hangolás ebből a folytonos idejű közelítésből indul ki.

A $C_x(s)=K_{p,x}+K_{i,x}/s$ PI-szabályozó erősítéseit úgy választja meg, hogy $K_{i,x}/K_{p,x}=R_s/L_{xx}$ teljesüljön. Ekkor a szabályozó nullája kompenzálja a motormodell pólusát, és a zárt áramhurok $G_{\mathrm{cl}}(s)=1/(1+st_{cc})$ alakú. A választott $t_{cc}$ időállandóhoz $K_{p,x}=L_{xx}/t_{cc}$ és $K_{i,x}=R_s/t_{cc}$ erősítések tartoznak [[37]](https://doi.org/10.1109/28.658735).

Az ideális modell egy referenciaáram-lépés végértékének körülbelül 63%-át $t_{cc}$ idő alatt éri el. Kisebb időállandó gyorsabb áramkövetést és nagyobb erősítéseket jelent. A szimulációs $t_{cc}=0{,}45\ \text{ms}$ választásnál $\omega_{\mathrm{bw}}=1/t_{cc}\approx2222\ \text{rad/s}$, vagyis $f_{\mathrm{bw}}=\omega_{\mathrm{bw}}/(2\pi)\approx354\ \text{Hz}$. A tényleges áramhurok válaszát a mintavételi és végrehajtási késleltetés is befolyásolja (5.2.4. alfejezet).

Az 5-2. táblázat az állandó szimulációs és ECU-profilértékeket mutatja. 500 min$^{-1}$ felett az ECU arányos erősítése megfelel az IMC-nek, alatta a nagyobb erősítés gyorsítja az áramfelépülést és segít tartani a HFI-munkapontot.

*5-2. táblázat: A belső áramszabályozó PI-erősítései a szimulációs modellben és a beágyazott ECU-szoftverben.*

| Változat / fordulatszám-tartomány | $K_{p,d}$ [$\text{V/A}$] | $K_{p,q}$ [$\text{V/A}$] | $K_i$ [$\text{V/(A\,s)}$] |
|:---|:---:|:---:|:---:|
| MIL szimuláció (állandó, $L_d=40{,}8\ \mu\text{H}$, $L_q=45{,}8\ \mu\text{H}$, $R_s=8{,}0\ \text{m}\Omega$) | $0{,}091$ | $0{,}102$ | $17{,}8$ |
| ECU 1. profil (álló helyzet, $0\ldots250\ \text{min}^{-1}$) | $0{,}255$ | $0{,}255$ | $315$ |
| ECU 2. profil (átmeneti tartomány, $250\ldots500\ \text{min}^{-1}$) | $0{,}175$ | $0{,}175$ | $150$ |
| ECU 3. profil (normál üzem, $>500\ \text{min}^{-1}$) | $0{,}090$ | $0{,}090$ | $50$ |

**Teljes fluxustérképes feszültség-előrecsatolás.**

A tengelyek közötti nemlineáris mágneses csatolást és a forgási indukált feszültséget az (5.36) motormodellből, az $(\mathbf i_{dq}^*,\hat\theta_e)$ referencia-munkapontban kiértékelt előrecsatolás kompenzálja [[16]](https://doi.org/10.1002/9780470876541):

$$
\begin{aligned}
u_d^*&=u_{d,\mathrm{PI}}+R_\Sigma(T)i_d^*
+L_{dd}\dot i_d^*+L_{dq}\dot i_q^*
+\omega_e\left(\frac{\partial\lambda_d}{\partial\theta_e}-\lambda_q\right),\\
u_q^*&=u_{q,\mathrm{PI}}+R_\Sigma(T)i_q^*
+L_{qd}\dot i_d^*+L_{qq}\dot i_q^*
+\omega_e\left(\frac{\partial\lambda_q}{\partial\theta_e}+\lambda_d\right).
\end{aligned}
\tag{5.101}
$$

Az $R_\Sigma(T)$ a hőmérséklet-kompenzált tekercs-, csatlakozás- és félvezető-ellenállás (6.2. alfejezet). A differenciális induktivitások, fluxusok és szögderiváltak az azonosított táblákból származnak. A referenciaáramok deriváltját a szoftver korlátozott különbségi hányadossal becsüli. A modellhibát és tranziens eltérést a PI-visszacsatolás kompenzálja.

**Iránytartó feszültségkorlátozás.**

Ha az (5.101) feszültségvektorának hossza meghaladja az $U_{\mathrm{lim}}$ értéket, a szabályozó a komponensek arányát, vagyis a vektor irányát megtartva korlátozza az amplitúdót [[16]](https://doi.org/10.1002/9780470876541):

$$
\mathbf u_{dq,\mathrm{sat}}^*=
\begin{cases}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|\le U_{\mathrm{lim}},\\
\dfrac{U_{\mathrm{lim}}}{\|\mathbf u_{dq}^*\|}
\mathbf u_{dq}^*,&\|\mathbf u_{dq}^*\|>U_{\mathrm{lim}}.
\end{cases}
\tag{5.103}
$$

Aktív feszültségkorlátozás idején a PI-szabályozó integrátorának túltöltődését a korlátozott $\mathbf u_{dq,\mathrm{sat}}^*$ és a korlátozás előtti $\mathbf u_{dq}^*$ feszültségvektor különbségére épülő telítésgátlás akadályozza meg.

### 5.2.4. Moduláció, mintavételi késleltetés és holtidő-kompenzáció

A mintavételi, számítási és modulációs késleltetés határozza meg az áramszabályozó fázistartalékát [[16]](https://doi.org/10.1002/9780470876541), [[37]](https://doi.org/10.1109/28.658735). Az ADC a $T_s=100\ \mu\text{s}$ PWM-periódus közepén, $51{,}8\ \mu\text{s}$-nál mintavételez (szűréssel és átalakítással kb. $56{,}8\ \mu\text{s}$). A zérusrendű tartó a feszültség súlypontját az érvényesítési periódus közepére, kb. $0{,}5T_s$-re teszi. Ha a számítás a periódushatár előtt kész, a késleltetés $T_d\approx1{,}5T_s=150\ \mu\text{s}$, kb. $19^\circ$ fáziskéséssel. A kétcsatornás számítás túlfutásakor $T_d\approx2T_s=200\ \mu\text{s}$, kb. $25^\circ$ (2222 rad/s sávszélességnél). Részletek: 10.1.2. és 10.4. alfejezet.

A forgórész időközbeni elfordulását a szoftver külön áramoldali ($\tau_i$) és feszültségoldali ($\tau_u$) szögelőretartással kompenzálja a Park-, illetve az inverz Park-transzformációban [[16]](https://doi.org/10.1002/9780470876541):

$$
\theta_{e,i}(k)=W
[\theta_{e,\mathrm{ctrl}}(k)+\omega_{e,\mathrm{ctrl}}(k)\tau_i],
\qquad
\theta_{e,u}(k)=W
[\theta_{e,\mathrm{ctrl}}(k)+\omega_{e,\mathrm{ctrl}}(k)\tau_u].
\tag{5.108}
$$

A $\theta_{e,\mathrm{ctrl}}$ és $\omega_{e,\mathrm{ctrl}}$ a visszacsatolási módtól függően a szenzor vagy a megfigyelő villamos szög- és sebességjele. A szögelőretartás a $\mathrm d\theta_e/\mathrm dt=\omega_e$ kapcsolat időben állandó sebességű közelítése. A $\tau_i$ a szögkiolvasás és árammintavétel, $\tau_u=\tau_i+T_d$ a szögkiolvasás és PWM-feszültség közötti idő. ECU-kalibráció: $\tau_i=89\ \mu\text{s}$, $\tau_u=300\ \mu\text{s}$. Különbségük 211 $\mu$s, a kétperiódusos késleltetéssel összhangban. A szinkron MIL-modellben mindkettő nulla. Az SVPWM az 5.1.5. alfejezet (5.76) holtidőhibáját áramelőjel-függő $D_{\mathrm{dead}}=0{,}02425$ kitöltéskorrekcióval kompenzálja (8.2.3. alfejezet) [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469).

### 5.2.5. Rendszerszintű felügyelet és próbapadi terhelésszabályozás

Járműbeli üzemben a $T_{\mathrm{req}}$ nyomatékigényt egy magasabb szintű kormányzási felügyelet képezi a torziósrúd-nyomaték, a kormánykerékszög és a járműsebesség alapján (alaprásegítés, visszatérítés és aktív csillapítás) [[1]](https://doi.org/10.1109/MCS.2003.1251179), miközben a termikus védelem túlmelegedéskor fokozatosan mérsékli az áramkorlátot.

A paraméterazonosítási (6. fejezet), szimulációs (9. fejezet) és próbapadi (10. fejezet) vizsgálatokban aktív terhelőgép helyettesíti a járműkormányművet. Az EPS-motor nyomatékot, a terhelőgép pedig az $\omega_m-\omega_{\mathrm{ref}}$ hibából az (5.67) szerinti fékező $T_L$ nyomatékot szabályozza, így az álló, kis- és nagyfordulatszámú profilok külön bejárhatók.

### Hivatkozott szakirodalom

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** A. W. Burton: „Innovation drivers for electric power-assisted steering”. *IEEE Control Systems Magazine*, 23(6), 30–39, 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[3]](https://www.iso.org/standard/68383.html)** ISO: *Road vehicles — Functional safety — Part 1: Vocabulary*. ISO 26262-1:2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011.
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman és T. W. Neumann: „Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives”. *IEEE Transactions on Industry Applications*, IA-22(4), 738–747, 1986.
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa és K. Taniguchi: „Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity”. *IEEE Transactions on Industry Applications*, 26(5), 866–871, 1990.
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002.
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996.
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors és H.-P. Nee: „Model-based current control of AC machines using the internal model control method”. *IEEE Transactions on Industry Applications*, 34(1), 133–141, 1998.
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando és P. Guglielmi: „Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range”. *2010 IEEE International Symposium on Industrial Electronics (ISIE)*, 1271–1277, 2010.
* **[[54]](https://doi.org/10.1109/tte.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo és E. A. Grunditz: „Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications”. *IEEE Transactions on Transportation Electrification*, 2(2), 150–159, 2016.
* **[[55]](https://doi.org/10.1109/TEC.2006.875469)** N. Urasaki, T. Senjyu, K. Uezato és T. Funabashi: „Adaptive Dead-Time Compensation Strategy for Permanent Magnet Synchronous Motor Drive”. *IEEE Transactions on Energy Conversion*, 22(2), 271–280, 2007.
