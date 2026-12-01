# Hibrid, szenzor nélküli rotorhelyzet-becslés

## 4. Mi történik a 100 µs-os ciklusban?

### 4.1. Közös helyzetbecslés a két tekercsrendszerhez

A két háromfázisú tekercsrendszer közül a H1 futtatja a helyzetbecslőt. Egy ciklusban a nagyfrekvenciás feszültséginjektálás (HFI) vagy a csúszómód megfigyelő (SMO) számol új szöget és sebességet. A H2 ugyanazt a sebességet használja, a szöghöz pedig hozzáadja a saját tekercselési eltolását. A ciklus elején rögzített szöggel dolgozik mindkét áramszabályozó. A ciklusban kiszámított új becslést a következő ciklus veszi át.

**A becslő és az áramszabályozó más áramjelet használ.** A HFI a nyers árammintákban keresi a vivőválaszt. A mezőorientált szabályozás (FOC) ugyanazt a vivőt szűri ki, hogy az áramhurok ne próbálja leszabályozni az injektált jelet. A legfrissebb $\mathbf i_0$ és a két ciklussal korábbi $\mathbf i_2$ mintában a vivő ellentétes előjelű, így átlagolással kioltható.

$$
\mathbf i_{\mathrm{FOC}}=\frac{\mathbf i_0+\mathbf i_2}{2}
\qquad\text{aktív, beállt HFI-vivőnél.}
$$

A vivő az inverz Park-transzformáció után adódik hozzá az áramszabályozó feszültségparancsához. A H1 ezt a teljes parancsot tárolja a következő becsléshez. A H2 saját áramhurkot futtat, és ugyanazt a vivőt injektálja a tekercselési eltolással elforgatva. Induláskor a pólusirány megerősítéséig az áramreferencia és az előrecsatolt sebesség nulla.

### 4.2. Melyik feszültséghez tartozik az áramváltozás?

A két áramminta közötti időablak átnyúlik az impulzusszélesség-moduláció (PWM) két periódusán. Az effektív mintavétel a periódus kezdetétől $56{,}8\ \mu\text{s}$-ra esik, ezért az $\mathbf i_m$ és $\mathbf i_{m-1}$ közötti áramváltozást két feszültségparancs együtt okozza. A motormodell az időarányukkal súlyozott feszültséget használja.

$$
\bar{\mathbf u}_m=0{,}432\,\mathbf u_{m+1}+0{,}568\,\mathbf u_m,
\qquad
\begin{array}{l}
\mathbf u_{m+1}\ \text{a korábbi parancs},\\
\mathbf u_m\ \text{az újabb parancs}.
\end{array}
$$

Ez a súlyozás mindkét becslőágra érvényes. A fizikai szögszenzor diagnosztikai referencia. A szögek összevetésekor a becslésből $1{,}5\,\omega_e T_s$ szögelfordulást kell visszavenni a becslés és a szenzorjel eltérő időzítése miatt. Itt $T_s=100\ \mu\text{s}$, $\omega_e$ a villamos szögsebesség.

### 4.3. A HFI és az SMO közös feszültségegyenlete

A *How to FOC* az álló $\alpha\beta$ rendszerben írja fel a feszültségegyenletet. A fluxuskapcsolódás időbeli változásából különválasztja az áramváltozás és a rotorforgás hatását. [How to FOC, „Common exact stationary-frame model”](<../Docs/How to FOC.docx>)

$$
\mathbf u_{\alpha\beta}
=R_s\mathbf i_{\alpha\beta}+\frac{\mathrm d\boldsymbol\lambda_{\alpha\beta}}{\mathrm dt}
=R_s\mathbf i_{\alpha\beta}
+\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}
+\mathbf e_{\alpha\beta}^{\mathrm{LUT}}.
$$

A $\mathbf P(\theta)$ a $dq$ rendszerből az álló rendszerbe forgat. Így $\boldsymbol\lambda_{\alpha\beta}=\mathbf P(\theta)\boldsymbol\lambda_{dq}$ és $\mathbf i_{dq}=\mathbf P^T(\theta)\mathbf i_{\alpha\beta}$. A $\mathbf J$ a pozitív $90^\circ$-os forgatás mátrixa. A keresőtábla helyi áramderiváltja adja a differenciális induktivitást, a $\mathbf b_{dq}$ pedig a szögsebességgel arányos feszültségtagokat foglalja össze.

$$
\begin{aligned}
\mathbf L_{dq}&=\frac{\partial\boldsymbol\lambda_{dq}}{\partial\mathbf i_{dq}},
\qquad
\mathbf L_{\alpha\beta}=\mathbf P(\theta)\mathbf L_{dq}\mathbf P^T(\theta),\\
\mathbf b_{dq}&=\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta}
 +\mathbf J\boldsymbol\lambda_{dq}-\mathbf L_{dq}\mathbf J\mathbf i_{dq},\\
\mathbf e_{\alpha\beta}^{\mathrm{LUT}}&=\omega_e\mathbf P(\theta)\mathbf b_{dq}.
\end{aligned}
$$

## 5. HFI álló helyzetben és kis fordulatszámon

A HFI a közös feszültségegyenletet az áramváltozásra rendezi. A hozzáadott vivőfeszültség ismert. Az áramválasz iránya függ a rotor szögétől, mert a differenciális induktivitás irányfüggő.

### 5.1. A mért vivőválasz

A vezérlő a $2{,}5\ \text{kHz}$-es $\mathbf u_{\alpha\beta,h}$ forgó vivőt adja hozzá a feszültségparancshoz. A négy irány sorrendje $-\beta$, $-\alpha$, $+\beta$, $+\alpha$. Bekapcsoláskor az első két lépés $2{,}5\ \text{V}$-os, a továbbiak $5\ \text{V}$-os amplitúdóval futnak. A fél amplitúdójú indítás szimmetrikus vivőáramot épít fel.

A mért vivőválasz $\Delta\mathbf i_{\mathrm{meas}}$ a legutóbbi négy, álló koordináta-rendszerbeli áramminta harmadik differenciája. Ez kiemeli a gyors választ az áramszabályozás lassabban változó áramából.

$$
\Delta\mathbf i_{\mathrm{meas}}
=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4}.
$$

### 5.2. Mit számít a modell a két szögjelöltnél?

A modell ugyanarra a három mintaközre számít áramválaszt, amelyből a mérés származik. A két jelölt $\vartheta_\pm=\hat\theta_H\pm\delta$, ahol $\hat\theta_H$ a mérési ablak közepére igazított HFI-szögbecslés. A beágyazott számításban $\delta=5^\circ$.

Mindkét jelöltnél a saját szögével $dq$-ba forgatott átlagáram adja a keresőtábla munkapontját. A jelöltek ugyanazt, az ablak közepén kiértékelt hatodik felharmonikus korrekciót kapják.

#### A $dq$ feszültségegyenlet levezetése

A 4.3. pontban $\mathbf u_{\alpha\beta}=R_s\mathbf i_{\alpha\beta}+\mathrm d\boldsymbol\lambda_{\alpha\beta}/\mathrm dt$. A $dq$ alakhoz az egyenletet balról $\mathbf P^T(\theta)$-val kell megszorozni. A forgatómátrix szinusz- és koszinuszelemeinek deriváltja $\partial\mathbf P/\partial\theta=\mathbf P\mathbf J$, ezért $\dot{\mathbf P}=\omega_e\mathbf P\mathbf J$. A $\boldsymbol\lambda_{\alpha\beta}=\mathbf P(\theta)\boldsymbol\lambda_{dq}$ összefüggésre a szorzatszabály és a $\mathbf P^T\mathbf P=\mathbf I$ azonosság alkalmazható.

$$
\mathbf P^T\frac{\mathrm d\boldsymbol\lambda_{\alpha\beta}}{\mathrm dt}
=\mathbf P^T\left(\dot{\mathbf P}\boldsymbol\lambda_{dq}
  +\mathbf P\dot{\boldsymbol\lambda}_{dq}\right)
=\omega_e\mathbf J\boldsymbol\lambda_{dq}+\dot{\boldsymbol\lambda}_{dq}.
$$

A fluxustérkép értéke az áramtól és közvetlenül a szögtől is függ. A láncszabály szerint $\dot{\boldsymbol\lambda}_{dq}=\mathbf L_{dq}\dot{\mathbf i}_{dq}+\omega_e\,\partial\boldsymbol\lambda_{dq}/\partial\theta$. Behelyettesítés után a $dq$ feszültségegyenletben két $\omega_e$-vel arányos tag szerepel.

$$
\mathbf u_{dq}
=R_s\mathbf i_{dq}
+\mathbf L_{dq}\dot{\mathbf i}_{dq}
+\omega_e\mathbf J\boldsymbol\lambda_{dq}
+\omega_e\frac{\partial\boldsymbol\lambda_{dq}}{\partial\theta}.
$$

#### Az áramváltozás kiszámítása

A HFI helyi modellje a közös felharmonikus korrekciót rögzíti, ezért ebben a közelítésben a fluxustérkép közvetlen szögderiváltját nullának veszi. A $dq$ tengelyek közben forognak, így az $\omega_e\mathbf J\boldsymbol\lambda_{dq}$ tag megmarad. A $\mathbf J\boldsymbol\lambda_{dq}$ vektor komponensei $-\lambda_q$ és $+\lambda_d$. Egy mintaközre $\bar{\mathbf u}_{dq}=\mathbf P^T(\theta)\bar{\mathbf u}_m$, ahol $\theta$ a jelölthöz tartozó szög az adott mintaköz közepén. Az ohmos és a forgási feszültség levonása után a $\mathbf L_{dq}^{-1}$ szorzás adja a $dq$-áram deriváltját.

$$
\dot{\mathbf i}_{dq}=\mathbf L_{dq}^{-1}
 \left(\bar{\mathbf u}_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq}\right).
$$

#### Visszaalakítás az álló rendszerbe

A mért válasz $\alpha\beta$-ban van, ezért a modell áramnövekményét is ebben a rendszerben kell kiszámítani. Az $\mathbf i_{\alpha\beta}=\mathbf P(\theta)\mathbf i_{dq}$ összefüggést deriválva megint két tag adódik. Az egyik a $dq$-áram változása, a másik a koordináta-rendszer forgása. A kód a mintaköz közepén kapott deriváltat szorozza meg $T_s$-sel.

$$
\begin{aligned}
\dot{\mathbf i}_{\alpha\beta}
&=\dot{\mathbf P}\mathbf i_{dq}+\mathbf P\dot{\mathbf i}_{dq}
 =\mathbf P(\theta)\left(\dot{\mathbf i}_{dq}+\omega_e\mathbf J\mathbf i_{dq}\right),\\
\Delta\hat{\mathbf i}_{\alpha\beta}
&=T_s\mathbf P(\theta)\left(\dot{\mathbf i}_{dq}+\omega_e\mathbf J\mathbf i_{dq}\right).
\end{aligned}
$$

Állandó $dq$-áramnál $\dot{\mathbf i}_{dq}=\mathbf 0$, de az áramvektor az álló rendszerben együtt fordul a rotorral. Ezt a változást írja le a $+\omega_e\mathbf J\mathbf i_{dq}$ tag. A három mintaköz számított áramnövekményeiből az 5.1. pont szűrőjével egyező súlyozás adja a két $\Delta\hat{\mathbf i}_{\mathrm{demod}}(\vartheta_\pm)$ modellválaszt.

### 5.3. Az illesztésből szögkorrekció lesz

A becslő egy teljes vivőperiódus négy válaszvektorát hasonlítja össze. Az $n$ index a perióduson belüli lépés, a $\pm$ index a jelöltet adja meg. Az $s_\pm$ tényező mindkét jelölt amplitúdóját külön a méréshez igazítja. A skálázott modell és a mérés közötti $\mathbf r_{H,\pm,n}$ eltérésből adódik az illesztési költség.

$$
\begin{aligned}
s_\pm
&=\frac{\sum_{n=0}^{3}\Delta\hat{\mathbf i}_{\mathrm{demod},\pm,n}^{T}
        \Delta\mathbf i_{\mathrm{meas},n}}
        {\sum_{n=0}^{3}\|\Delta\hat{\mathbf i}_{\mathrm{demod},\pm,n}\|^2},\\
\mathbf r_{H,\pm,n}
&=\Delta\mathbf i_{\mathrm{meas},n}-s_\pm\Delta\hat{\mathbf i}_{\mathrm{demod},\pm,n},\\
J_H(\vartheta_\pm)
&=\frac{\sum_{n=0}^{3}\|\mathbf r_{H,\pm,n}\|^2}
        {2\sum_{n=0}^{3}\|\Delta\mathbf i_{\mathrm{meas},n}\|^2}.
\end{aligned}
$$

Ha például $J_H(\vartheta_+)<J_H(\vartheta_-)$, az előrébb lévő jelölt illeszkedik jobban, ezért a fáziszárt hurok (PLL) pozitív hibajelet kap.

$$
\varepsilon_H=\frac{J_H(\vartheta_-)-J_H(\vartheta_+)}{2\delta}.
$$

A korrekcióhoz teljes válaszablak, pozitív $s_-$ és $s_+$, valamint $0{,}12\ \text{rad}^{-1}$ fölötti szögérzékenység szükséges. Az érzékenység azt mutatja, mennyire különbözik a két skálázott modellválasz. Ha közel azonosak, a hurok a tárolt sebességgel viszi tovább a szöget, a gyorsulásbecslést pedig nullázza.

A **harmadrendű PLL** a szög mellett sebességet és gyorsulást is becsül. Az érzékenység alapján korlátozott $\varepsilon_H$ hibajel frissíti a gyorsulásbecslést. A gyorsulás és az integráló korrekció a sebességet, az arányos tag közvetlenül a szöget módosítja. Gyors irányváltáskor nagyobb erősítés segíti a követést.

**Külön eset a $q$-tengely közelében induló becslés.** Mindkét jelölt rosszul illeszkedhet, miközben a költségkülönbség kicsi. Ilyenkor a kis hibajel önmagában félrevezető. A becslő nagy illesztési költségnél egyszeri $45^\circ$-os lépést tesz a jobb jelölt felé, és újratölti a mérési ablakot.

### 5.4. A mágneses tengely iránya

A tengely befogása után még két lehetséges irány marad, $\theta$ és $\theta+180^\circ$. A vezérlő a becsült $d$-tengely mentén 16 ciklusos, $+4/-8/+4$ sorrendű feszültségimpulzust ad. Az az áramirány, amelyik erősíti az állandómágnes fluxusát, jobban telíti a vasat. Ettől csökken a differenciális induktivitás, és nagyobb lesz a vivőáram.

A pozitív és negatív áramcsúcsnál mért, modellre normált vivőenergiából adódik a pólusteszt mutatója.

$$
h=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
$$

Ha $h$ a beállított negatív küszöb alá esik, a becsült tengely a déli pólus felé mutat. A vezérlő $180^\circ$-kal átfordítja a szöget. A pólusirány megerősítése után engedélyezhető a nyomaték.

![A HFI szögjelöltjei és a pólusteszt](<abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

## 6. SMO nagyobb fordulatszámon

Az SMO a 4.3. pont állórész-feszültségegyenletéből indul ki. Nagyobb fordulatszámon az $\mathbf e_{\alpha\beta}^{\mathrm{LUT}}$ forgási eredetű tag már elegendő információt ad a rotorhelyzetről. Az árammegfigyelő a mért áramból becsül feszültséget, a fluxustérkép pedig a becsült szögnél várható feszültséget számítja ki.

```text
Mért áram + feszültségparancs           Mért áram + becsült szög és sebesség
              ↓                                     ↓
     Árammegfigyelő                          Fluxustérkép
              ↓                                     ↓
     Megfigyelt feszültség                  Modellfeszültség
              └───────── összehasonlítás ──────────┘
                                  ↓
                           Szögkorrekció
```

Mindkét ág használja a motorleírást. Az **árammegfigyelő** a mért áram alapján korrigálja a feszültségbecslését. A **fluxustérképes modell** azt számítja ki, milyen feszültséget indokolna a becsült szög.

### 6.1. A mért áramtól a megfigyelt feszültségig

A közös feszültségegyenlet egyetlen tengelyen $u=R_s i+L\dot i+e^{\mathrm{LUT}}$. Az árammegfigyelő a forgási tag helyére a saját $v_s$ feszültségkorrekcióját teszi. Ha ez túl kicsi, túl sok feszültség marad az áram növelésére, így a becsült áram nagyobb lesz a mértnél. A Super-Twisting algoritmus erre növeli a levont $v_s$ feszültséget.

**Számpélda, első lépés.** Az effektív feszültségparancs $10\ \text{V}$, az ohmos esés $2\ \text{V}$. A mért áramnövekményhez $3\ \text{V}$ induktív feszültség tartozik. Ha a megfigyelő $4\ \text{V}$ forgási feszültséget feltételez, akkor $10-2-4=4\ \text{V}$ jutna az áram növelésére. A méréshez csak $3\ \text{V}$ illik, ezért a forgási tag becslésének $5\ \text{V}$ felé kell mozdulnia. Ekkor a megfigyelt **nem ohmos** feszültség $v_{\mathrm{obs}}=3+5=8\ \text{V}$.

#### Az árammodell a feszültségegyenletből

A 4.3. pont egyenletében a megfigyelő az $\mathbf e_{\alpha\beta}^{\mathrm{LUT}}$ forgási tag helyére teszi a saját $\mathbf v_s$ feszültségkorrekcióját. Az alkalmazott feszültségből az ohmos esés és a korrekció levonása adja az áramváltozást hajtó feszültséget. Ezt a differenciális induktivitás inverzével megszorozva adódik a becsült áram deriváltja.

$$
\dot{\hat{\mathbf i}}_{\alpha\beta}
=\hat{\mathbf L}_{\alpha\beta}^{-1}
\left(\mathbf u_{\alpha\beta}
-R_s\hat{\mathbf i}_{\alpha\beta}-\mathbf v_s\right).
$$

#### Az implicit áramlépés egy mintaközben

A mintaközre az alkalmazott feszültséget a 4.2. pont szerinti $\bar{\mathbf u}_{\alpha\beta}$ közelíti. A vezérlő az induktivitást a mért átlagáram és a becsült szög alapján értékeli ki, és a lépésben rögzítettnek veszi. Az áramderiváltat az új és az előző becslés különbségéből számítja, az ohmos eséshez pedig a két becslés átlagát használja. Az árammodell feszültségegyenlegként így írható fel.

$$
\bar{\mathbf u}_{\alpha\beta}=
\underbrace{R_s\frac{\hat{\mathbf i}_{\alpha\beta}+\hat{\mathbf i}_{\alpha\beta}^{+}}{2}}_{\text{ohmos esés}}
+\underbrace{\hat{\mathbf L}_{\alpha\beta}\frac{\hat{\mathbf i}_{\alpha\beta}^{+}-\hat{\mathbf i}_{\alpha\beta}}{T_s}}_{\text{becsült áramlépés feszültsége}}
+\mathbf v_s.
$$

Az $\mathbf s$ áramhiba az új becsült és az aktuális mért áram különbsége. Ebből adódik a $\mathbf v_s$ feszültségkorrekció. A fenti egyenletből az új áramot csak a korrekció ismeretében lehet kiszámítani, a korrekcióhoz viszont az új áram szükséges. A két értéket ezért ugyanabban a lépésben kell meghatározni. Ez az implicit áramlépés.

$$
\begin{aligned}
\mathbf s &= \hat{\mathbf i}_{\alpha\beta}^{+}-\mathbf i_{\alpha\beta,\mathrm{cur}},\\
\mathbf z^+ &= \mathbf z_r+K_2T_s\boldsymbol\sigma(\mathbf s),\\
\mathbf v_s &= K_1\sqrt{|\mathbf s|}\odot\boldsymbol\sigma(\mathbf s)+\mathbf z^+,\\
\mathbf v_{\mathrm{obs}} &= \mathbf v_s+\mathbf u_{L,\alpha\beta}.
\end{aligned}
$$

A $\mathbf z_r$ az előző ciklusból átvett és előreforgatott integrátorállapot. A $K_2T_s\boldsymbol\sigma(\mathbf s)$ az integrátor növekménye, a $K_1$-gyel szorzott tag a pillanatnyi korrekció. A $\boldsymbol\sigma$ simított előjelfüggvény, az $\odot$ elemenkénti szorzás. Az összehasonlításhoz a vezérlő a $\mathbf v_s$ korrekcióhoz hozzáadja a mért áramváltozásból számított $\mathbf u_{L,\alpha\beta}$ induktív feszültséget. Ez felel meg a példában a forgási és az induktív feszültség $(5+3)\ \text{V}$ összegének.

### 6.2. Mit mond a fluxustérkép a becsült szögről?

#### Az áramváltozás a forgó rendszerben

A modell a két szomszédos áramminta átlagát a mintaköz közepére becsült $\theta_c$ szöggel forgatja $dq$-ba. Itt $\mathbf P_c=\mathbf P(\theta_c)$ és $\hat\omega$ a becsült villamos szögsebesség. Az 5.2. pontban levezetett $\dot{\mathbf i}_{\alpha\beta}=\mathbf P_c(\dot{\mathbf i}_{dq}+\hat\omega\mathbf J\mathbf i_{dq})$ összefüggést most $\dot{\mathbf i}_{dq}$-ra kell rendezni. Az álló rendszerben mért áramkülönbséget előbb visszaforgatja a vezérlő, majd levonja belőle a koordináta-rendszer forgásának hatását.

$$
\begin{aligned}
\mathbf i_{dq}&=\mathbf P_c^T\frac{\mathbf i_0+\mathbf i_1}{2},\\
\dot{\mathbf i}_{dq}&\approx
 \mathbf P_c^T\frac{\mathbf i_0-\mathbf i_1}{T_s}
 -\hat\omega\mathbf J\mathbf i_{dq}.
\end{aligned}
$$

#### Az induktív és a forgási feszültség összeadása

A 4.3. pontban a nem ohmos feszültség az induktív és a keresőtáblás forgási tag összege. Az SMO itt az átlagos fluxustérképet értékeli ki, így $\partial\boldsymbol\lambda_{dq}/\partial\theta=\mathbf 0$. Az $\hat{\mathbf e}_{\mathrm{LUT}}$ alakja ebből közvetlenül adódik. Az induktív taghoz a vezérlő a tényleges $dq$-áramváltozást $0{,}25$-ös súllyal használja, hogy a mintakülönbség hullámossága kevésbé hasson a szögbecslésre. Az álló rendszerbe visszaalakításkor a koordináta-rendszer forgását teljes súllyal veszi figyelembe.

$$
\begin{aligned}
\mathbf u_{L,\alpha\beta}
&=\mathbf P_c\mathbf L_{dq}
   \left(0{,}25\,\dot{\mathbf i}_{dq}+\hat\omega\,\mathbf J\mathbf i_{dq}\right),\\
\hat{\mathbf e}_{\mathrm{LUT}}(\theta_c,\hat\omega)
&=\hat\omega\,\mathbf P_c
 \left(\mathbf J\boldsymbol\lambda_{dq}-\mathbf L_{dq}\mathbf J\mathbf i_{dq}\right),\\
\mathbf v_{\mathrm{mod}}(\theta_c)
&=\mathbf u_{L,\alpha\beta}+\hat{\mathbf e}_{\mathrm{LUT}}(\theta_c,\hat\omega)\\
&=\mathbf P_c\left[
  \underbrace{\hat\omega\,\mathbf J\boldsymbol\lambda_{dq}}_{\text{forgási feszültség}}
  +\underbrace{0{,}25\,\mathbf L_{dq}\dot{\mathbf i}_{dq}}_{\text{áramváltozás hatása}}
  \right].
\end{aligned}
$$

A két tag összegében a $+\hat\omega\mathbf L_{dq}\mathbf J\mathbf i_{dq}$ és a $-\hat\omega\mathbf L_{dq}\mathbf J\mathbf i_{dq}$ kiejti egymást. Állandó $dq$-áramnál így csak a forgási feszültség marad. A középszögön ugyanaz az $\mathbf u_{L,\alpha\beta}$ szerepel a megfigyelt és a modellből számolt feszültségben, így a különbségük $\mathbf v_s-\hat{\mathbf e}_{\mathrm{LUT}}(\theta_c,\hat\omega)$. A két szögpróbán a vezérlő az induktív tagot is újraszámítja, ezért a szögérzékenység a teljes nem ohmos modellfeszültségre vonatkozik.

**A példa folytatása.** A jelenlegi becsült szögnél a modell $7{,}50\ \text{V}$-ot ad. Ugyanazt a számítást a becsült szög két oldalán is elvégzi, így látszik, hogy a szög növelése merre mozdítaná a modellfeszültséget.

| A modellbe adott szög | Modellfeszültség a példa tengelyén |
| --- | ---: |
| Becsült szög $-0{,}33^\circ$ | $7{,}434\ \text{V}$ |
| Becsült szög | $7{,}500\ \text{V}$ |
| Becsült szög $+0{,}33^\circ$ | $7{,}566\ \text{V}$ |

### 6.3. A feszültségkülönbségből szögkorrekció lesz

A példában a két szélső érték különbsége $0{,}132\ \text{V}$, a hozzá tartozó szögköz $0{,}66^\circ$. A modellfeszültség tehát fokonként körülbelül $0{,}2\ \text{V}$-tal nő. A megfigyelő és a modell között $8{,}0-7{,}5=0{,}5\ \text{V}$ az eltérés. Ezt az érzékenységgel elosztva $0{,}5/0{,}2=2{,}5$ fok adódik. A pozitív hibajel hatására a hurok nagyobb szög felé korrigál.

A vezérlőben a feszültség kétdimenziós. A két szögpróba különbségéből kapott $\mathbf q_\theta$ vektor megadja a feszültségváltozás irányát és meredekségét a becsült szög környezetében. A $\delta$ szöglépés radiánban szerepel, így $\mathbf q_\theta$ egysége $\text{V/rad}$. Kis $\Delta\theta$ szögváltozásra a modellfeszültség közelítőleg $\mathbf q_\theta\Delta\theta$-val változik, ezért az új feszültségeltérés $\mathbf r_S-\mathbf q_\theta\Delta\theta$.

A fázisdetektor ennek az eltérésnek a négyzetes normáját minimalizálja, az $\epsilon_{\mathrm{reg}}(\Delta\theta)^2$ taggal kiegészítve. A szög szerinti derivált nullára állításával $(\|\mathbf q_\theta\|^2+\epsilon_{\mathrm{reg}})\Delta\theta=\mathbf q_\theta^T\mathbf r_S$ adódik. A megoldás az $\varepsilon_S$ nyers szöghiba.

$$
\begin{aligned}
\mathbf q_\theta &=
  \frac{\mathbf v_{\mathrm{mod}}(\theta_c+\delta)-\mathbf v_{\mathrm{mod}}(\theta_c-\delta)}
       {2\delta},\qquad \delta=0{,}33^\circ,\\
\mathbf r_S &= \mathbf v_{\mathrm{obs}}-\mathbf v_{\mathrm{mod}}(\theta_c),\\
\varepsilon_S &= \frac{\mathbf q_\theta^T\mathbf r_S}{\|\mathbf q_\theta\|^2+\epsilon_{\mathrm{reg}}},
\qquad \epsilon_{\mathrm{reg}}=10^{-6}.
\end{aligned}
$$

A fázisdetektor $0{,}1\ \text{V/rad}$ fölötti érzékenységnél ad korrekciót, amelyet $\pm10^\circ$-ra korlátoz. Az arányos–integráló (PI) fáziszárt hurok ezt a kapuzott és korlátozott $\varepsilon_S$ hibajelet használja. A sebesség telítési határain belül az integráló tag a sebességet, az arányos tag a szögfrissítést módosítja.

$$
\begin{aligned}
\omega_I^+ &= \omega_I+K_{I,\mathrm S}T_s\varepsilon_S,\\
\hat\theta^+ &= \operatorname{wrap}_{2\pi}\!
 \left(\hat\theta+T_s\bigl(\omega_I^++K_{P,\mathrm S}\varepsilon_S\bigr)\right),
\qquad \hat\omega^+=\omega_I^+ .
\end{aligned}
$$

Az áramszabályozó és a koordinátor a sebességintegrátor $\omega_I^+$ értékét kapja.

### 6.4. Az implicit egyenlet megoldása a kódban

A 6.1. pont feszültségegyenlegébe $\hat{\mathbf i}_{\alpha\beta}^{+}=\mathbf i_{\alpha\beta,\mathrm{cur}}+\mathbf s$ kerül. A $\mathbf B=\hat{\mathbf L}_{\alpha\beta}/T_s$ jelöléssel az $\mathbf s$-sel arányos induktív és ohmos tag a bal oldalra kerül, a korábbi áramhoz és a méréshez tartozó ismert tagok a jobb oldalra. Az előző ciklus integrátorát Cayley-forgatás igazítja a rotor várható elfordulásához, a vektor hosszát megőrizve. Az így kapott $\mathbf z_r$ szintén ismert a lépés elején.

$$
\begin{aligned}
\mathbf A_o\mathbf s+\bigl(\mathbf v_s(\mathbf s)-\mathbf z_r\bigr)&=\mathbf b,\\
\mathbf A_o&=\mathbf B+\tfrac12 R_s\mathbf I,\\
\mathbf b&=\mathbf B(\hat{\mathbf i}_{\alpha\beta}-\mathbf i_{\alpha\beta,\mathrm{cur}})
 +\bar{\mathbf u}_{\alpha\beta}
 -\tfrac12 R_s(\hat{\mathbf i}_{\alpha\beta}+\mathbf i_{\alpha\beta,\mathrm{cur}})
 -\mathbf z_r .
\end{aligned}
$$

A $\mathbf v_s(\mathbf s)-\mathbf z_r$ tag a 6.1. pont Super-Twisting korrekciójának áramhibától függő része. Ez teszi nemlineárissá az egyenletet. A vezérlő az $\mathbf s=\mathbf 0$ körüli linearizálásból számít kezdőbecslést, majd egy Newton–Raphson-lépéssel finomítja. Az így kapott áramhiba adja az új $\hat{\mathbf i}_{\alpha\beta}^{+}$ áramot és a $\mathbf v_{\mathrm{obs}}$ feszültséget.

[Részletes SMO-blokkvázlat](<abrak/figures/chapter8/fig_8_4_midpoint_smo_and_cayley.png>)

## 7. Hogyan vált a koordinátor a két ág között?

### 7.1. A normál ágváltás

A sebességhatárok a mechanikai fordulatszám abszolút értékére vonatkoznak. A külön fel- és visszaváltási határ elkerüli a sűrű oda-vissza váltást.

| Váltás | Feltétel | Átadott állapot |
| --- | --- | --- |
| HFI → SMO | Legalább $400\ \text{min}^{-1}$, befogott HFI és megerősített pólusirány | Az SMO az előtöltött áram- és integrátorállapottal kezdi a befogást. |
| SMO → HFI | $300\ \text{min}^{-1}$ alatt, SMO-befogásból vagy -követésből | A HFI átveszi a szöget és sebességet, a korábbi pólusmegerősítés érvényben marad. |

**HFI → SMO.** A `BEMF_Track` a vivő egy teljes periódusát lefedő négy áram- és feszültségminta átlagát használja. Az átlagáram az SMO kezdeti árama. Az átlagfeszültség és az ohmos esés különbsége ($\bar{\mathbf u}-R_s\bar{\mathbf i}$) az integrátor kezdeti feszültsége, a megfelelő mintaközre előreforgatva. Az első SMO-lépés a pufferben maradt vivőt félperiódusnyi eltolással végzett átlagolással oltja ki.

**SMO → HFI.** Az újrainduló vivő után az első négy ciklus az áram- és feszültségmintákat, a következő négy a válaszablakot tölti fel. A HFI a kilencedik ciklusban zárja a hurkot. Addig az átvett sebesség alapján viszi tovább a szöget.

### 7.2. Szögugrás kezelése

A koordinátor az SMO szögét az előző szögből és sebességből számított $\theta_{\mathrm{pred}}$ előrejelzéshez méri. A $W_\pi$ a szögkülönbséget a $-\pi$ és $+\pi$ közötti tartományba képezi vissza.

$$
\left|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\right|>30^\circ
\quad\Longrightarrow\quad \theta^+=\theta_{\mathrm{pred}}.
$$

Ugrás esetén $1200\ \text{min}^{-1}$-ig hét ciklusos HFI-előtöltés indul. E fölött a koordinátor az SMO-t tölti elő az előrejelzett szöghöz igazítva, mivel a HFI elérné a saját sebességkorlátját.

![Az ágváltás és a helyreállítás állapotai](<abrak/figures/chapter8/fig_8_5_state_machine_and_isr_timing.png>)
