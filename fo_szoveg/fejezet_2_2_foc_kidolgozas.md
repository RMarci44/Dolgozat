## 2.2. IPMSM mezőorientált szabályozása

A 2.1. alfejezet a motor áramából és fluxusából vezette le a nyomatékot. A mezőorientált szabályozás (FOC) a nyomatékigényhez választ áramreferenciát az üzemi korlátok között. A forgórésszel együtt forgó $dq$ rendszerben az állórész szinuszos áramainak alapösszetevője állandósult üzemben konstans. A két tengely áramhibájából arányos–integráló (PI) szabályozó képez feszültségkorrekciót [[16]](https://doi.org/10.1002/9780470876541). A forgási indukált feszültséget és a mágneses csatolást a fluxustérképből számított előrecsatolás kezeli.

### 2.2.1. Két időléptékű felépítés

A felső szintű $(i_d^*, i_q^*)$ áramreferencia-generálás $1\ \text{ms}$-os, a belső áramszabályozó hurok és az $f_{\mathrm{PWM}}=10\ \text{kHz}$-es kapcsolás $T_s=100\ \mu\text{s}$-os periódussal fut (blokkvázlat: F.3.1. alfejezet, F-1. ábra). Normál üzemben a két háromfázisú tekercsrendszer egyenlően osztozik a nyomatékigényen. Egycsatornás hiba esetén az ép tekercsrendszer a teljes hajtás maximális nyomatékának feléig képes fenntartani a rásegítést [[3]](https://www.iso.org/standard/68383.html).

A 2-4. ábra egy csatorna jelútját mutatja az $\mathbf i^*_{dq}$ referenciától a kapcsolójelekig. A feszültségparancsot a PI-szabályozó és a fluxustérképes előrecsatolás adja, majd az inverz Park-transzformáció és a térvektoros impulzusszélesség-moduláció (SVPWM) alakítja kapcsolójelekké. Szenzor nélküli üzemben a szabályozó a becslő $\hat\theta_e,\hat\omega_e$ jeleit használja. Kis fordulatszámon a feszültségparancshoz a HFI gerjesztőjele is hozzáadódik.

![2-4. ábra: A mezőorientált és szenzor nélküli szabályozás blokkvázlata](<../abrak/figures/chapter2/fig_5_16_foc_sensorless_block_diagram.png>)

*2-4. ábra: Egy tekercsrendszer áramszabályozójának és hibrid helyzetbecslőjének jelútja. A szaggatott nyíl a HFI gerjesztés injektálását jelöli.*

### 2.2.2. Áramreferencia és üzemi tartomány

**Maximális nyomaték/áram (MTPA) vezérlés.** Alapfordulatszám alatt a szabályozó azt a munkapontot keresi a szögátlagolt fluxustérképen, amelyben a motor a kért nyomatékot a legkisebb áramamplitúdó mellett fejti ki [[18]](https://doi.org/10.1109/28.60058), [[54]](https://doi.org/10.1109/tte.2016.2528505). Telítetlen motorban, állandó induktivitások ($L_d<L_q$) mellett a megoldás analitikusan is megadható. A vasmagveszteség és a térbeli felharmonikusok elhanyagolásával adott $I_a=\sqrt{i_d^2+i_q^2}$ áramamplitúdónál a (2.9) szerinti nyomaték nagysága a következő hosszirányú áramkomponens mellett maximális [[17]](https://doi.org/10.1109/TIA.1986.4504786):

$$
i_{d,\mathrm{MTPA}}=
\frac{\Psi_{\mathrm{PM}}}{4(L_q-L_d)}
-\sqrt{\frac{\Psi_{\mathrm{PM}}^2}{16(L_q-L_d)^2}+\frac{I_a^2}{2}} .
\tag{2.13}
$$

**Feszültségkorlát és mezőgyengítés (FW).** SVPWM mellett a lineáris modulációs tartományban elérhető legnagyobb fázisfeszültség-csúcsérték $U_{\max}=U_{\mathrm{DC}}/\sqrt3=16{,}17\ \text{V}$. A 2.2.1. alfejezetben bevezetett, $1\ \text{ms}$-os ciklusú áramreferencia-generátor $k_v=0{,}89$ feszültségkihasználási tényezővel $U_{\mathrm{lim}}=k_v U_{\max}\approx14{,}4\ \text{V}$ feszültségkorlátot engedélyez, hogy $11\%$-os tartalék maradjon a belső áramszabályozó dinamikus beavatkozására, az inverter holtidejére, a félvezetők feszültségesésére és a kis sebességű HFI injektálásra. Nagy fordulatszámon, állandósult üzemben az eredő állórész-ellenállás ($R_\Sigma$) és az áramderiváltak elhanyagolásával az állandó paraméterű feszültségellipszis középpontja a $(-\Psi_{\mathrm{PM}}/L_d,0)$ pontban fekszik ($I_{\mathrm{ch}}=\Psi_{\mathrm{PM}}/L_d\approx147\ \text{A}$ karakterisztikus áram, a 2-1. táblázat szerinti $L_d=84{,}7\ \mu\text{H}$ mezőgyengítési értékkel), a szabályozó $U_{\mathrm{lim}}$ korlátjával [[18]](https://doi.org/10.1109/28.60058), [[19]](https://doi.org/10.1109/TIA.2002.803013):

$$
\left(\Psi_{\mathrm{PM}}+L_di_d\right)^2+\left(L_qi_q\right)^2
\le\left(\frac{U_{\mathrm{lim}}}{|\omega_e|}\right)^2 .
\tag{2.14}
$$

A feszültséghatár elérésekor az FW PI-szabályozó negatív $\Delta i_{d,\mathrm{FW}}$ korrekciót ad, majd nagy sebességnél, mivel $I_{\mathrm{ch}}<I_{\max}$, a legnagyobb nyomaték a feszültséghatár maximális nyomaték/feszültség (MTPV) pályáján adódik [[19]](https://doi.org/10.1109/TIA.2002.803013), [[53]](https://doi.org/10.1109/ISIE.2010.5637031). A 2-5. ábra az állandó paraméterű és a szögátlagolt fluxustérképes munkapontgörbéket veti össze egy motorfélre. A $230\ \text{A}$-es áramhatáron a nyomaték $\approx14{,}3\ \text{N}\,\text{m}$. A szimulációs szabályozó csatornánként $12\ \text{N}\,\text{m}$, összesen $24\ \text{N}\,\text{m}$ nyomatékot enged meg. Az ábra feszültséghatárai az $U_{\mathrm{lim}}$ korlát és az $R_\Sigma$ eredő ellenállás alapján adódnak.

![2-5. ábra: Projektparaméteres állandó modell és szögátlagolt fluxustáblák munkapontgörbéinek összehasonlítása](<../abrak/figures/chapter2/fig_5_10_operating_regions_dq_plane.png>)

*2-5. ábra: Egy motorfél munkapontgörbéi a $dq$ áramsíkon, állandó paraméterű (a) és szögátlagolt fluxustérképes (b) modellel.*

### 2.2.3. Gyors áramszabályozás

A $T_s=100\ \mu\text{s}$ periódusú belső áramhurokban a $d$ és $q$ tengelyű $e_x=i_x^*-i_x$ áramhibát diszkrét, inkrementális PI-szabályozó dolgozza fel:

$$
\begin{gathered}
u_{x,\mathrm{PI}}(k)=u_{x,\mathrm{PI}}(k-1)
+K_{p,x}[e_x(k)-e_x(k-1)]
+K_{i,x}T_se_x(k),\\
 x\in\{d,q\}.
\end{gathered}
\tag{2.15}
$$

A belső modellen alapuló (IMC) hangolás $K_{i,x}/K_{p,x}=R_s/L_{xx}$ pólus–zérus kiejtéssel $K_{p,x}=L_{xx}/t_{cc}$, $K_{i,x}=R_s/t_{cc}$ erősítéseket ad (szimulációs $t_{cc}=0{,}45\ \text{ms}$ mellett $f_{\mathrm{bw}}\approx354\ \text{Hz}$, 2-2. táblázat) [[37]](https://doi.org/10.1109/28.658735). Az áramhurok kimenetét a (2.5) motormodellből származó teljes fluxustérképes előrecsatolás és az iránytartó $U_{\mathrm{lim}}$ feszültségkorlátozás egészíti ki telítésgátlással [[16]](https://doi.org/10.1002/9780470876541). A referencia és az előrecsatolás egyenleteit az F.3.1. alfejezet részletezi. A zárt hurkú áramkövetést a 7.3. alfejezet 7-5. ábrája mutatja be a próbapadon mért $(i_d, i_q)$ áramkomponensek alapján.

**2-2. táblázat: A belső áramszabályozó PI erősítései a szimulációs modellben és az ECU szoftverében.**

| Változat / fordulatszám-tartomány | $K_{p,d}$ [$\text{V/A}$] | $K_{p,q}$ [$\text{V/A}$] | $K_i$ [$\text{V/(A\,s)}$] |
|:---|:---:|:---:|:---:|
| MIL szimuláció (állandó, $L_d=40{,}8\ \mu\text{H}$, $L_q=45{,}8\ \mu\text{H}$, $R_s=8{,}0\ \text{m}\Omega$) | $0{,}091$ | $0{,}102$ | $17{,}8$ |
| ECU 1. profil (álló helyzet, $0\ldots250\ \text{min}^{-1}$) | $0{,}255$ | $0{,}255$ | $315$ |
| ECU 2. profil (átmeneti tartomány, $250\ldots500\ \text{min}^{-1}$) | $0{,}175$ | $0{,}175$ | $150$ |
| ECU 3. profil (normál üzem, $>500\ \text{min}^{-1}$) | $0{,}090$ | $0{,}090$ | $50$ |

### 2.2.4. Moduláció, mintavételi késleltetés és holtidő-kompenzáció

A $100\ \mu\text{s}$-os, középpontos (szimmetrikus) PWM periódusban az analóg–digitális átalakítás (ADC) az $50\ \mu\text{s}$-os periódusközép után $1{,}8\ \mu\text{s}$-os eltolással, $51{,}8\ \mu\text{s}$-nál indul, hogy a kapcsolási tranziensek és a holtidő okozta áramlengések lecsengjenek a mintavétel előtt. Az effektív áramminta időpontja a szűrési és átalakítási késleltetéssel együtt közel $56{,}8\ \mu\text{s}$ (2-6. ábra). A feszültségparancs érvényesüléséig a forgórész továbbfordul, ezért a Park-transzformációhoz az áramminta, az inverz Park-transzformációhoz a feszültség érvényesülésének időpontjára kell előretartani a szöget. Az ECU mindkét szöget a szenzor vagy a megfigyelő szög- és sebességjeléből ($\theta_{e,\mathrm{ctrl}}$, $\omega_{e,\mathrm{ctrl}}$) számítja, állandó villamos szögsebességet feltételezve [[16]](https://doi.org/10.1002/9780470876541):

$$
\begin{gathered}
\theta_{e,i}(k)=W
[\theta_{e,\mathrm{ctrl}}(k)+\omega_{e,\mathrm{ctrl}}(k)\tau_i],\\
\theta_{e,u}(k)=W
[\theta_{e,\mathrm{ctrl}}(k)+\omega_{e,\mathrm{ctrl}}(k)\tau_u].
\end{gathered}
\tag{2.16}
$$

A szögjel időpontjához képest a kalibrált áramoldali előretartás $\tau_i=89\ \mu\text{s}$, a feszültségoldali $\tau_u=300\ \mu\text{s}$. Különbségük a mintavétel és a feszültség érvényesülése közötti effektív késleltetés, $T_{d,\mathrm{kal}}=\tau_u-\tau_i=211\ \mu\text{s}$. A szinkron szimulációs modellben mindkét előretartás nulla.

![2-6. ábra: A PWM- és a szögjel-időalap illesztése](<../abrak/figures/chapter2/fig_5_17_sampling_and_angle_timing.png>)

*2-6. ábra: A PWM és a szögjel időzítése az effektív áramminta és feszültség időpontjához viszonyítva.*

Az áramhurok késleltetését $T_{d,\mathrm{kal}}$ értékű tiszta késleltetéssel közelítve a becsült fáziskésés a 2.2.3. alfejezet szerinti $2222\ \text{rad/s}$ névleges sávszélességnél $\omega_{\mathrm{bw}}T_{d,\mathrm{kal}}\approx27^\circ$ [[16]](https://doi.org/10.1002/9780470876541), [[37]](https://doi.org/10.1109/28.658735).

Az inverz Park-transzformáció után az SVPWM a feszültségparancsból kitöltési tényezőket számít. A (2.10) szerinti holtidőhibát $D_{\mathrm{dead}}=0{,}02425$ értékű, áramelőjel-függő kitöltéskorrekció mérsékli [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469). A végleges ECU változatban a megfigyelő a tárolt parancsok időbeli súlyozásával közelíti a két áramminta közötti effektív feszültséget (5.2.3. és 7.1.2. alfejezet).

### 2.2.5. Rendszerszintű felügyelet és próbapadi terhelésszabályozás

Járműbeli üzemben a $T_{\mathrm{req}}$ nyomatékigényt egy magasabb szintű kormányzási felügyelet képezi a torziósrúd-nyomaték, a kormánykerékszög és a járműsebesség alapján (alaprásegítés, visszatérítés és aktív csillapítás) [[1]](https://doi.org/10.1109/MCS.2003.1251179), miközben a termikus védelem túlmelegedéskor fokozatosan mérsékli az áramkorlátot.

A paraméterazonosítási (3. fejezet), szimulációs (6. fejezet) és próbapadi (7. fejezet) vizsgálatokban aktív terhelőgép helyettesíti a jármű kormányművét. Az EPS motorja nyomatékszabályozásban működik. A terhelőgép az $\omega_m-\omega_{\mathrm{ref}}$ sebességhiba alapján állítja be a $T_L$ fékezőnyomatékot. Így külön vizsgálható az álló helyzet, valamint a kis és a nagy fordulatszámú üzem.

### Hivatkozott szakirodalom

* **[[1]](https://doi.org/10.1109/MCS.2003.1251179)** A. W. Burton: „Innovation drivers for electric power-assisted steering”. *IEEE Control Systems Magazine*, 23(6), 30–39, 2003, doi: [10.1109/MCS.2003.1251179](https://doi.org/10.1109/MCS.2003.1251179).
* **[[3]](https://www.iso.org/standard/68383.html)** ISO: *Road vehicles — Functional safety — Part 1: Vocabulary*. ISO 26262-1:2018.
* **[[16]](https://doi.org/10.1002/9780470876541)** S.-K. Sul: *Control of Electric Machine Drive Systems*. Wiley, 2011, doi: [10.1002/9780470876541](https://doi.org/10.1002/9780470876541).
* **[[17]](https://doi.org/10.1109/TIA.1986.4504786)** T. M. Jahns, G. B. Kliman és T. W. Neumann: „Interior Permanent-Magnet Synchronous Motors for Adjustable-Speed Drives”. *IEEE Transactions on Industry Applications*, IA-22(4), 738–747, 1986, doi: [10.1109/TIA.1986.4504786](https://doi.org/10.1109/TIA.1986.4504786).
* **[[18]](https://doi.org/10.1109/28.60058)** S. Morimoto, Y. Takeda, T. Hirasa és K. Taniguchi: „Expansion of operating limits for permanent magnet motor by current vector control considering inverter capacity”. *IEEE Transactions on Industry Applications*, 26(5), 866–871, 1990, doi: [10.1109/28.60058](https://doi.org/10.1109/28.60058).
* **[[19]](https://doi.org/10.1109/TIA.2002.803013)** W. L. Soong és N. Ertugrul: „Field-weakening performance of interior permanent-magnet motors”. *IEEE Transactions on Industry Applications*, 38(5), 1251–1258, 2002, doi: [10.1109/TIA.2002.803013](https://doi.org/10.1109/TIA.2002.803013).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[37]](https://doi.org/10.1109/28.658735)** L. Harnefors és H.-P. Nee: „Model-based current control of AC machines using the internal model control method”. *IEEE Transactions on Industry Applications*, 34(1), 133–141, 1998, doi: [10.1109/28.658735](https://doi.org/10.1109/28.658735).
* **[[53]](https://doi.org/10.1109/ISIE.2010.5637031)** G. Pellegrino, E. Armando és P. Guglielmi: „Direct-flux field-oriented control of IPM motor drives with robust exploitation of the maximum torque per voltage speed range”. *2010 IEEE International Symposium on Industrial Electronics (ISIE)*, 1271–1277, 2010, doi: [10.1109/ISIE.2010.5637031](https://doi.org/10.1109/ISIE.2010.5637031).
* **[[54]](https://doi.org/10.1109/tte.2016.2528505)** A. Rabiei, T. Thiringer, M. Alatalo és E. A. Grunditz: „Improved Maximum-Torque-Per-Ampere Algorithm Accounting for Core Saturation, Cross-Coupling Effect, and Temperature for a PMSM Intended for Vehicular Applications”. *IEEE Transactions on Transportation Electrification*, 2(2), 150–159, 2016, doi: [10.1109/tte.2016.2528505](https://doi.org/10.1109/tte.2016.2528505).
* **[[55]](https://doi.org/10.1109/TEC.2006.875469)** N. Urasaki, T. Senjyu, K. Uezato és T. Funabashi: „Adaptive Dead-Time Compensation Strategy for Permanent Magnet Synchronous Motor Drive”. *IEEE Transactions on Energy Conversion*, 22(2), 271–280, 2007, doi: [10.1109/TEC.2006.875469](https://doi.org/10.1109/TEC.2006.875469).
