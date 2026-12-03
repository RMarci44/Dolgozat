# 6. Szimulációs modellezés és MIL vizsgálatok

A 2–3. fejezet a motor mágneses modelljét és a mezőorientált szabályozást (FOC) mutatta be. A 4–5. fejezet erre építette a kiinduló, majd a teljes fluxustérképes helyzetbecslőt. Mindkettő nagyfrekvenciás feszültséginjektálást (HFI) és csúszómód-megfigyelőt (SMO) használ. A modell a hurokban (MIL) szimulációban a motormodell, a szabályozó és a becslő együtt működik, de eltérő időléptékben frissül.

## 6.1. A szimuláció szerepe és a teljes hajtáskörnyezet

### 6.1.1. Vizsgálati cél és a saját fejlesztés határa

A szenzor nélküli szabályozás a becsült rotorszöggel transzformálja az áramokat és a feszültségeket, így a szöghiba közvetlenül módosítja a tengelynyomatékot. Egy pólustévesztés vagy átváltási tranziens még olyan esetben is fékező nyomatéklökést válthat ki, amikor a becslő nyílt hurokban pontosan követi a szöget. A modell a hurokban (MIL) környezet feladata a zárt hurkú működés próbapadi vizsgálat előtti ellenőrzése és a becslő-, modell- és mérőlánchibák elkülönítése. A kiinduló környezetből származik az aktív terhelésű hajtásmodell, a 2. fejezet referencia-generátora, a C nyelvű motorvezérlő és a 4. fejezet helyzetbecslője. A dolgozat saját fejlesztései a mérési fluxustáblákra épülő motormodellek (3. fejezet), az inverter-holtidő modellje, a teljes fluxustérképes becslő integrációja (5. fejezet), valamint a nyílt és zárt hurkú próbák és párosított kontrollok közös vizsgálati kerete.

### 6.1.2. A teljes jelút

A hajtásmodellben (6-1. ábra) az EPS-motor nyomatékszabályozásban működik. A közös tengely fordulatszámát a terhelőgép diszkrét PID-szabályozója tartja az alapjel közelében (2.2.5. alfejezet). Emiatt a fordulatszám akkor is követheti az alapjelet, ha az EPS-motor nyomatéka a kéréssel ellentétes irányú. A referencia-generátor áramreferenciái alapján a C nyelvű FOC nyílt hurokban a motormodell, zárt hurokban a becslő szögével számítja a két inverter feszültségparancsát. A kiértékelés a két háromfázisú tekercsrendszer összegzett elektromágneses nyomatékát vizsgálja.

![A kéttekercselésű hajtás és az aktív mechanikai terhelés](<../abrak/figures/chapter9/fig_9_1_mil_dual_winding_architecture.png>)

*6-1. ábra: A kéttekercselésű EPS-hajtás és az aktív terhelés jelútja.*

### 6.1.3. Inverter, mérési jelek és visszacsatolás

Az átlagolt invertermodell az előző ciklus $d_{x,k-1}\in[0;1]$ kitöltési tényezőiből egy $T_s$ késleltetéssel számítja a fázisfeszültségeket ($x\in\{a,b,c\}$):

$$
u_{x,k}
=\bigl(d_{x,k-1}-0{,}5\bigr)\,U_{\mathrm{DC}},
\qquad x\in\{a,b,c\}.
\tag{6.1}
$$

A kiinduló becslő próbáiban az inverter holtidőmentes, míg a teljes fluxustérképes becslő vizsgálatai tartalmazzák a kapcsolók holtidejét (6.6.1. alfejezet). A mérési ág áramkorlátot, valamint próbától függően áram- és szögkvantálást és áramzajt tartalmaz (6.4. és 6.6.4. alfejezet).

## 6.2. A motor szimulációs modellváltozatai

A három MIL-motormodell (áttekintés: F-8. ábra, F.4.1. alfejezet) a feszültségegyenlet integrálásával frissíti a forgórészhez kötött fluxust, majd ebből adja meg az állórészáramot.

### 6.2.1. A paraméteres kiinduló motor

Az örökölt modell a (2.3) és (2.2) szerint állandó $L_d, L_q$, $R_s$ és $\Psi_{\mathrm{PM}}$ paraméterekkel számol:

$$
\frac{\mathrm d\boldsymbol\lambda_{dq}}{\mathrm dt}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
i_d=\frac{\lambda_d-\Psi_{\mathrm{PM}}}{L_d},
\qquad
i_q=\frac{\lambda_q}{L_q}.
\tag{6.2}
$$

### 6.2.2. Külön kis- és nagyfrekvenciás modellág

A második modell az alapharmonikus (LF) és a nagyfrekvenciás (HF) feszültséget $f_c=500\ \text{Hz}$-es elsőrendű szűrőpárral választja szét ($\mathbf u_{dq}^{\mathrm{HF}}=\mathbf u_{dq}-\mathbf u_{dq}^{\mathrm{LF}}$, adatutak: F-9. ábra). Az LF-ág a (2.3) egyenlet integrálása után kétdimenziós inverz keresőtáblából ($\mathbf g_{\mathrm{LF}}$) határozza meg az alapharmonikus áramot. A HF-ág a (2.6) és (2.12) nagyfrekvenciás egyenleteiből, valamint az $1850\ \text{Hz}$-es próbapadi mérésből származó $\mathbf L_{dq}^{\mathrm{HF}}(\mathbf i_{dq}^{\mathrm{LF}})$ mátrixból számítja a nagyfrekvenciás áramot ($12\times21$-es rácson, $i_d\in[-200;+20]\ \text{A}$, $i_q\in[-200;+200]\ \text{A}$):

$$
\begin{aligned}
\frac{\mathrm d\boldsymbol\lambda_{dq}^{\mathrm{LF}}}{\mathrm dt}
&=\mathbf u_{dq}^{\mathrm{LF}}-R_s\mathbf i_{dq}^{\mathrm{LF}}-\omega_e\mathbf J\boldsymbol\lambda_{dq}^{\mathrm{LF}}, &
\mathbf i_{dq}^{\mathrm{LF}}
&=\mathbf g_{\mathrm{LF}}\!\left(\boldsymbol\lambda_{dq}^{\mathrm{LF}}\right),\\[4pt]
\frac{\mathrm d\mathbf i_{dq}^{\mathrm{HF}}}{\mathrm dt}
&=\left[\mathbf L_{dq}^{\mathrm{HF}}\!\left(\mathbf i_{dq}^{\mathrm{LF}}\right)\right]^{-1}
\!\left(\mathbf u_{dq}^{\mathrm{HF}}-R_s\mathbf i_{dq}^{\mathrm{HF}}\right), &
\mathbf i_{dq}
&=\mathbf i_{dq}^{\mathrm{LF}}+\mathbf i_{dq}^{\mathrm{HF}}.
\end{aligned}
\tag{6.3}
$$

### 6.2.3. Közös fluxusállapotú, harmonikus motor

A harmadik modell közös fluxusállapotban egyesíti a telítődést, a térbeli felharmonikusokat ($\mathcal H=\{2,4,6\}$) és a nagyfrekvenciás választ a 3. fejezet táblái és a (3.1)–(3.2) egyenletek alapján [[23]](https://doi.org/10.1109/TIA.2006.882646), [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). Az áramot a (3.1) térkép tíz lépéses csillapított Newton-inverziója ($\mathbf g_\lambda$) állítja elő (F-10. ábra):

$$
\frac{\mathrm d\boldsymbol\lambda_{dq}}{\mathrm dt}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
\mathbf i_{dq}
=\mathbf g_\lambda\!\left(\boldsymbol\lambda_{dq},\theta_e\right).
\tag{6.4}
$$

A szimmetrizált Jacobi-mátrix a $200\ \text{A}$-es üzemi körön belül mindenütt pozitív definit ($442$ cellás $20\ \text{A}$-es rácson csak két üzemi körön kívüli cellában enyhén negatív a legkisebb sajátérték, $-0{,}774\ \mu\text{H}$, $\lvert L_{dq}-L_{qd}\rvert\le57{,}7\ \mu\text{H}$). A 4. fejezet kiinduló becslője a külön LF/HF modellen (6.5. alfejezet), az 5. fejezet továbbfejlesztett becslője a közös harmonikus modellen (6.6. alfejezet) fut.

## 6.3. A C nyelvű vezérlés integrációja és időzítése

A Simulink C Function blokkjai a kézzel karbantartott motorvezérlő C-függvényeket hívják. A MIL és az elektronikus vezérlőegység (ECU) így közös matematikai alapra épül. A referencia-generátor $1\ \text{ms}$-onként fut. A gyors szabályozás, a megfigyelő és a diagnosztikai mintavétel periódusa $100\ \mu\text{s}$. A motormodell harmadrendű, rögzített lépésközű megoldóval, $10\ \mu\text{s}$-onként frissül.

Az ECU-kód a szimulációs C-kódból fejlődött tovább. A teljes fluxustérképes HFI-predikció, a Super-Twisting SMO és a hiszterézises állapotgép közös maradt. A valós idejű futtatás és a próbapadi tapasztalatok miatt változott az ütemezés, az erőforrás-kezelés, az indítás, a kalibráció és a becslő feszültségbemenete. A nagy sebességű SMO-t érintő módosításokat is a 6-1. táblázat foglalja össze.

**6-1. táblázat: A szimulációs és a célhardveres motorvezérlő C-kód összevetése.**

| Szempont | Szimuláció (MIL) | Célhardver (ECU) |
|---|---|---|
| **A két tekercsrendszer helyzetbecslése** | Mindkét tekercsrendszeren önállóan fut a helyzetbecslő, így az SMO egy szabályozási ciklusban kétszer is lefuthat. | A megszakítási időkeret és a veremkeret miatt csak az első tekercsrendszer számít becsült szöget, a ciklus elején rögzített adatokból. A második átveszi ezt a szöget és szinkronizálja a saját nagyfrekvenciás vivőjét (5.2.1. alfejezet). |
| **Futásidő és veremmemória** | A lebegőpontos számítógépes szimuláció futását nem korlátozza az ECU megszakítási időkerete és veremkerete. | A vezérlés $100\ \mu\text{s}$ periódusú megszakításban fut, és a hardveres memóriavédelemmel határolt veremkeret $1024\ \text{B}$. |
| **Kezdeti tengelykeresés és behúzás** | A becslő álló helyzetben több szögjelölt vizsgálatával keresi a forgórész mágneses tengelyét. | A becslő segédszenzoros előtöltés nélkül, nulla kezdőszögből és kezdősebességből indul. A nyeregpontból való kilépést szögkorrekció segíti. A behúzás végén a sebességintegrátor nullázódik (5.3.4–5.3.5. alfejezet). |
| **Indulási pólusazonosítás** | A vizsgált módszer az ellentétes pólus illesztési költségét ellenőrzi és passzív másodharmonikus korrelációt használ. | Nullán tartott áramreferencia mellett a vezérlő bipoláris feszültségimpulzust ad a becsült $\hat d$ tengely mentén, majd az áramválaszból számított energiaarány alapján dönt (5.3.4–5.3.5. alfejezet). |
| **Induktivitási keresőtáblák** | A becslő a 3. fejezet forgó méréséből származó nyers referenciatáblákat használja. | A becslő a próbapadi áramválaszhoz kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ keresőtáblát használja, súlyozott kereszttag-korrekcióval és $2{,}5\ \text{kHz}$-re elforgatott induktivitási adatokkal (5.1.2–5.1.3. alfejezet). |
| **Hatodik térbeli felharmonikus** | A felharmonikus az SMO-ágban is bekapcsolható diagnosztikai vizsgálathoz. | A felharmonikust kizárólag a HFI-prediktor használja, közös középponti árammal és középszöggel (5.1.2–5.1.3. alfejezet). |
| **Feszültségút és árammintavétel** | A feszültségkiadás, a PWM-tartás és az árammintavétel szinkron, szögelőretartás nélkül (2.2.4. alfejezet). A becslő feszültségbemenetét a modell a térvektor-moduláció utáni kitöltési tényezőkből, az inverter-holtidő hatását figyelembe véve számítja vissza. | A modulátor végzi a holtidő-kompenzációt. A vezérlő a vivőt közvetlenül az $\alpha\beta$ feszültségparancshoz adja, és eltárolja a parancsot. A PWM-perióduson belüli $51{,}8\ \mu\text{s}$-os árammintavételi eltolást $w_u=0{,}568$ időbeli feszültségsúlyozás veszi figyelembe (5.2.3. alfejezet). |
| **Nagy sebességű SMO és átváltás** | Az SMO alapváltozata előrelépő Euler-integrálást használ. | A nagy sebességű pontosság és stabilitás érdekében az SMO felharmonikus-lekérdezés nélküli középponti, nem ohmos feszültségmodellt, $0{,}25$-ös forgórendszerbeli áramderivált-csillapítást és normamegőrző Cayley-integrátort használ. A HFI–SMO átadáskor a vivőt is kioltja (5.4. és 5.5.2. alfejezet). |

## 6.4. A szimulációs vizsgálatok módszertana

**Alapbeállítások.** A 6-2. táblázatban szereplő $8{,}0\ \text{m}\Omega$ névleges ellenállás a MIL összevont beállítása. A 3.2. alfejezetben mért tekercsellenállás $6{,}43\ \text{m}\Omega$. A csatlakozásokkal és a félvezető-híddal együtt számított $R_\Sigma(22\,{}^\circ\text{C})=7{,}82\ \text{m}\Omega$ közel áll a MIL-ben használt értékhez.

A kiinduló becslő (4. fejezet) próbái a külön LF/HF modellen, holtidőmentes inverterrel futottak (6.2.2. és 6.5. alfejezet). Az alapfutások áramkvantálási lépésköze $0{,}1554\ \text{A}$, a szögkvantálásé $0{,}000767\ \text{rad}$. A próbapadi analóg–digitális átalakító (ADC) felbontása körülbelül $0{,}125\ \text{A/LSB}$. A teljes fluxustérképes becslő vizsgálatai a közös harmonikus fluxusmodellre épülnek (6.2.3. alfejezet). A kapcsolók holtidejének és a vezérlő kompenzációjának beállításait a 6.6.1. alfejezet ismerteti.

**6-2. táblázat: A MIL-vizsgálatok alapbeállításai.**

| Beállítás vagy próbatípus | Érték és alkalmazás |
|:---|:---|
| **Villamos alapbeállítások** | |
| Névleges közbenső köri feszültség | $28\ \text{V}$ |
| Állórész-ellenállás a motormodellben | $8{,}0\ \text{m}\Omega$, állandó |
| Az impulzusszélesség-moduláció (PWM) frekvenciája | $10\ \text{kHz}$ |
| HFI-injektálás | $5\ \text{V}$ amplitúdó, $2{,}5\ \text{kHz}$ vivőfrekvencia |
| A teljes hajtás nyomatékkorlátja | A MIL referenciagenerátorában $24\ \text{N}\,\text{m}$, a próbapadon $25\ \text{N}\,\text{m}$ (7-1. táblázat) |
| Hozzáadott áramzaj az alapfutásokban | nulla |

**Szöghiba és pólushelyesség.** A tényleges és a becsült villamos szög különbségét a 2.1.2. alfejezet $W_\pi$ operátora hajtja vissza. Így adódik a teljes villamos szöghiba ($\tilde\theta_e$). A szalienciaalapú HFI hibajele $\pi$ ($180^\circ$) szerint periodikus, ezért a mágneses tengely követését és a pólus helyességét külön kell értékelni. A tengelyhiba ($\tilde\theta_{\mathrm{axis}}$) a teljes eltérést a $[-\pi/2;\pi/2)$ tartományba hajtja vissza.

$$
\tilde\theta_e(t)=W_\pi\bigl(\theta_e(t)-\hat\theta_e(t)\bigr),
\qquad
\tilde\theta_{\mathrm{axis}}(t)=W_{\pi/2}\bigl(\tilde\theta_e(t)\bigr).
\tag{6.5}
$$

Az idődiagramok visszahajtás nélkül mutatják a szöghibát, így a görbe folytonos marad. A számszerű kiértékelés a (6.5) szerinti visszahajtott értékeket használja. Egy $N$ mintás ablakban a teljes villamos szöghiba négyzetes középértékét (RMS) a (6.6) egyenlet adja. A tengelyhiba RMS-értéke ugyanígy számítható.

$$
\theta_{\mathrm{RMS}}
=\sqrt{\frac{1}{N}\sum_{k=1}^{N}\tilde\theta_{e,k}^{\,2}}.
\tag{6.6}
$$

A $180^\circ$-hoz közeli $\theta_{\mathrm{RMS}}$ és a kicsi $\tilde\theta_{\mathrm{axis}}$ együtt azt jelzi, hogy a becslő követi a mágneses tengelyt, de az ellenkező pólusra állt be.

**Értékelési szempontok.** A MIL-vizsgálatokban a cél $2{,}5^\circ$ alatti beállt effektív szöghiba ($\theta_{\mathrm{RMS}}$) és legfeljebb $30^\circ$ pillanatnyi szöghiba, induláskor a helyes pólus- és nyomatékirány, ágváltáskor a hibakódmentes működés, a beágyazott célhardveren pedig a $100\ \mu\text{s}$-os ciklusidő betartása (az összesített szimulációs és próbapadi mutatókat a 7-4. táblázat veti össze).

## 6.5. A kiinduló helyzetbecslő MIL-vizsgálata és hibadiagnosztikája

A 4. fejezetben levezetett korlátokat $111$ munkaponti és átváltási esetre (F-8. táblázat, F.4.1. alfejezet) futtatott nyílt és zárt hurkú szimulációk ellenőrizték. Az értékelés a $0{,}5\ \text{s}$-os állandó alapjeleknél a $0{,}4\ldots0{,}5\ \text{s}$ ablakra, az $500\ \text{min}^{-1}/\text{s}$-os rámpáknál pedig a teljes $2{,}2\ \text{s}$-os futásra vonatkozott. Mindkét esetben zárt az áramhurok: nyílt hurokban a szabályozó a motormodell szögét, zárt hurokban a becslő kimenetét használja, így elkülöníthető a tengelyvesztéshez, nyomatékmegforduláshoz vagy leálláshoz vezető visszacsatolási hatás.

### 6.5.1. Előzetes HFI-, SMO- és átváltási próbák

A munkaponti mátrix előtti négy alappróbát az F-9. táblázat foglalja össze. Terheletlen álló helyzetben a nyílt hurkú HFI $3{,}34^\circ$ RMS-hibát adott. A $100\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es HFI-próbában viszont mindkét hurokban a rossz pólust választotta az $52\ \text{ms}$-os pólusteszt (6-2. ábra). A (4.3) szerinti $\pi$-periodikus detektor megtartotta a hibás irányt. Nyílt hurokban így a tengelyhiba $1{,}00^\circ$, a teljes szöghiba $179{,}21^\circ$ lett ($\bar T=+5{,}532\ \text{N}\,\text{m}$, az állandó paraméteres MTPA és az LF-tábla eltéréséből adódó $+0{,}532\ \text{N}\,\text{m}$ többlettel). Zárt hurokban az elfordult koordinátarendszer miatt a nyomaték megfordult ($\bar T=-4{,}643\ \text{N}\,\text{m}$, $27{,}08^\circ$ tengelyhiba).

![A terhelt HFI-próba nyílt és zárt hurkú futásának összehasonlítása](<../abrak/figures/chapter9/pilot/pilot_hfi_open_closed_100rpm_5nm.png>)

*6-2. ábra: A terhelt nyílt és zárt hurkú HFI-próba visszahajtás nélküli villamos szöghibája (balra) és össznyomatéka (jobbra). A pontozott vonalak a végső pólusdöntéseket, az árnyékolás az RMS-kiértékelés ablakát jelöli.*

Az $1000\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es SMO-próbában a kereszttelítődési és ellenálláshiba ($0{,}15\ \text{V}$) kicsi maradt az $5{,}23\ \text{V}$-os mozgási feszültséghez képest, így a (4.6) megfigyelő stabilan, $0{,}38^\circ$ (nyílt) és $0{,}47^\circ$ (zárt) RMS-hibával működött. A terheletlen $200\to600\to200\ \text{min}^{-1}$ átváltási rámpa ($500\ \text{min}^{-1}/\text{s}$, F-11. ábra) azonban már mindkét hurokban közel $10{,}8^\circ$ RMS-szöghibát és mintegy $1{,}1\ \text{N}\,\text{m}$ nyomatékhibát okozott. A $350\ \text{min}^{-1}$-es visszaváltáskor fellépő $\Delta\theta_{HS}=-1{,}63^\circ$-os szögeltérés a (4.11) képlet szerint $13{,}6\ \text{min}^{-1}$-es látszólagos sebességugrást, valamint $63{,}8\ \text{min}^{-1}$-es és $8{,}72^\circ$-os tranziens hibacsúcsot idézett elő.

### 6.5.2. A teljes munkaponti mátrix eredményei

**HFI-munkapontok.** A $45$ nyílt hurkú futásból $18$-ban (forgás közben $17/36$, álló helyzetben $1/9$) közel $180^\circ$-os teljes RMS-szöghiba adódott, miközben a tengelyhiba legfeljebb $6{,}05^\circ$ maradt (6-3. ábra). A $36$ terhelt zárt hurkú pontból $19$-ben fordult meg az átlagnyomaték (mindegyiknél $|T|\ge10\ \text{N}\,\text{m}$, köztük mind a $10$ darab $\pm20\ \text{N}\,\text{m}$-es ponton). A nyílt hurokban helyes $27$ pontból zárt hurokban $4$ leállt, $15$-ben pedig a tengelyhiba elérte a $39{,}43^\circ$-ot.

![A HFI-munkapontok villamos RMS-szöghibája nyílt és zárt hurokban](<../abrak/figures/chapter9/comparison/comparison_hfi_angle_rms_open_closed.png>)

*6-3. ábra: A kiinduló becslő HFI-munkapontjainak villamos RMS-szöghibája a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. Balra a nyílt, jobbra a zárt hurkú próbák eredményei láthatók. A szürke cella numerikus leállást, a vörös keret a kéréssel ellentétes előjelű átlagnyomatékot jelöl.*

Nagy nyomatékon az $\mathbf L_{dq}^{\mathrm{HF}}$ relatív anizotrópiája erős marad ($\rho_L=0{,}263\to0{,}344$, 4-2. ábra). Ugyanakkor $\pm20\ \text{N}\,\text{m}$-nél ($i_d^*=-14{,}4\ \text{A}$, $i_q^*=\pm138{,}8\ \text{A}$) a telítődés miatt $L_{qq}=63{,}5\ \mu\text{H} < L_{dd}=67{,}2\ \mu\text{H}$ alakul ki. Ennek következtében a (4.4) diagonális detektor meredeksége előjelet vált ($k_H=+0{,}416\to -0{,}058$), miközben $L_{dq}=\mp22{,}4\ \mu\text{H}$ miatt $\varphi_\Delta=\mp47{,}4^\circ$-kal elfordul a főtengely (4.5). Zárt hurokban ez pozitív visszacsatolást hoz létre, amelyet a $30\ \text{A}$-es $\varphi_\Delta$ utótábla nem stabilizál (indokolva az 5.3.2–5.3.3. alfejezet teljes mátrixos előrejelzését és érzékenységi kapuját).

**SMO-munkapontok.** Üresjáratban $\pm500$, $\pm1000$ és $\pm2000\ \text{min}^{-1}$-en az RMS-szöghiba $0{,}57^\circ$, $1{,}96^\circ$ és $4{,}25^\circ$. Ez megfelel az egy lépés alatti $1{,}20^\circ$, $2{,}40^\circ$ és $4{,}80^\circ$ elfordulásból fakadó feszültség-, diszkretizációs és ütemezési késésnek, amelyet az 5.2.1., 5.2.3. és 5.4.2. alfejezet $w_u=0{,}568$ súlyozással és Cayley-forgatással szüntet meg. Terhelésen a nyílt hurkú hiba $\le 13{,}84^\circ$ maradt, zárt hurokban viszont a $24$ motoros pontból $10$-ben megfordult az átlagnyomaték (nyolcban $95{,}3^\circ\ldots134{,}9^\circ$, két $\pm1000\ \text{min}^{-1}$-es, $\pm10\ \text{N}\,\text{m}$-es ponton $28{,}72^\circ$ és $29{,}00^\circ$ RMS-hibával), míg mind a $24$ generátoros pont helyes maradt (6-4. ábra).

![Az SMO-munkapontok villamos RMS-szöghibája nyílt és zárt hurokban](<../abrak/figures/chapter9/comparison/comparison_smo_angle_rms_open_closed.png>)

*6-4. ábra: A kiinduló becslő SMO-munkapontjainak villamos RMS-szöghibája a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. Balra a nyílt, jobbra a zárt hurkú próbák eredményei láthatók. A vörös keret a kéréssel ellentétes előjelű átlagnyomatékot jelöl.*

Motoros üzemben három modellhiba adódik össze azonos irányú fázistolásként. Az alulbecsült $R_s^r=3{,}75\ \text{m}\Omega$ ellenállás $20\ \text{N}\,\text{m}$-nél $0{,}59\ \text{V}$ feszültséghibát okoz ($500\ \text{min}^{-1}$-en $12{,}8^\circ$, $1000\ \text{min}^{-1}$-en $6{,}5^\circ$ elfordulással). Ezt tovább növeli a $k_s=0{,}001\ \text{A}^{-1}$ paraméterhiba miatt gyengült (4.9) integrátor, valamint a (4.6) megfigyelő ($L_{dq}=0$) és a (4.10) $\vartheta_{\mathrm{flux}}$ korrekció közötti ellentmondás ($20\ \text{N}\,\text{m}$-nél $+12{,}5^\circ$). A nyomaték felfutásakor e hatások együtt átléphetik a $2\theta$-detektor $\pm90^\circ$-os vonzási tartományát, ezért a HFI és az SMO $84$ terhelt zárt hurkú próbájából $29$ adott ellentétes nyomatékot.

**HFI–SMO átváltás.** Mind a négy terheletlen zárt hurkú rámpa végigfutott ($4{,}16^\circ\ldots11{,}40^\circ$ RMS), ám mind a nyolc terhelt zárt hurkú átváltás sikertelen lett: kettő leállt, hat pedig $63{,}07^\circ\ldots102{,}53^\circ$ RMS-szöghibát adott (F-12. ábra).

### 6.5.3. Az eredeti üzemi profilok

A mérsékelt tartományban a becslő mind az öt kormányzási profilon végig működött (zárt hurkú RMS-szöghiba: $2{,}70^\circ\ldots6{,}74^\circ$). A három célzott terhelési próbában a munkaponti vizsgálatok során azonosított hibák ismét jelentkeztek (F-13. és F-14. ábra). Kis sebességen a diagonális HFI elvesztette a követést, így zárt hurokban $113{,}62^\circ$ szöghiba és $16{,}14\ \text{N}\,\text{m}$ nyomatékhiba adódott. A $350\ \text{min}^{-1}$-ről induló nagy sebességű profilon az SMO átvette és megtartotta a fordított pólust ($175{,}15^\circ$ nyílt, $103{,}91^\circ$ és $18{,}28\ \text{N}\,\text{m}$ zárt hurokban). A terhelt átváltási próba $t=7{,}13\ \text{s}$-nál túlcsordulás miatt leállt.

### 6.5.4. A polaritáshiba célzott diagnosztikája

A $100\ \text{min}^{-1}$-es, $+5\ \text{N}\,\text{m}$-es nyomatékmegfordulás okát külön kontrollok tisztázták (6-5. ábra). A rögzített tengelyű teszt álló helyzetben és terhelve még helyesen döntött ($\theta_{\mathrm{RMS}}=1{,}15^\circ$, $\bar T=+5{,}54\ \text{N}\,\text{m}$), $100\ \text{min}^{-1}$-en viszont már terheletlenül is félfordulatos hibát adott ($178{,}50^\circ$ teljes, $1{,}59^\circ$ tengelyhiba). Terhelt forgásnál a rögzített és a PLL-sebességgel mozgatott próbatengely egyaránt $-4{,}64\ \text{N}\,\text{m}$-es átlagnyomatékot és $\approx 152{,}8^\circ$ RMS-hibát okozott. Amikor viszont a modellből ismert valódi sebesség kizárólag a próbatengelyt mozgatta (miközben a szabályozás a becsült szöget használta), a követés és a nyomatékirány azonnal helyreállt ($\theta_{\mathrm{RMS}}=0{,}60^\circ$, $\bar T=+5{,}53\ \text{N}\,\text{m}$).

Ennek oka, hogy a $16\ \text{ms}$ különbséggel indított két ellentétes impulzus között a rotor $100\ \text{min}^{-1}$-en $38{,}4^\circ$-ot, $300\ \text{min}^{-1}$-en $115{,}2^\circ$-ot fordul el (a teljes $52\ \text{ms}$-os ciklus alatt $124{,}8^\circ$, illetve $374{,}4^\circ$), így a két impulzus iránya már nem ellentétes. Nyomatékzár nélkül ráadásul a pozitív impulzus túllépte az LF-tábla $i_d=+20\ \text{A}$ vágási határát. Az 5.3.4–5.3.5. alfejezet ezért $16$ ciklusra ($1{,}6\ \text{ms}$) rövidíti a mintánként követett tengelyű bipoláris pólusimpulzust, $\mathbf i_{\mathrm{ref}}=\mathbf 0$ nyomatékzárral és $\pm45^\circ$-os nyeregpont-kiléptetéssel.

![A polaritáskontrollok szöghibája és előjeles átlagnyomatéka](<../abrak/figures/chapter9/fig_9_polarity_control_results.png>)

*6-5. ábra: A pólusteszt kontrollpróbái a $0{,}4\ldots0{,}5\ \text{s}$-os ablakban. A nyomatékoszlopban a kék és a sárga rendre a kéréssel egyező és ellentétes előjelet, a szürke pedig a nulla nyomatékreferenciát jelöli.*

### 6.5.5. A kiinduló helyzetbecslő MIL-vizsgálatának következtetései

A 6.5.1–6.5.4. alfejezet eredményei igazolják a kétágú HFI–SMO felépítés megtartását, de a feltárt hibák szerkezeti módosításokat tettek szükségessé (6-3. táblázat).

**6-3. táblázat: A MIL-vizsgálat hibajelenségei és a tervezési válaszok.**

| Hibajelenség | Fő hibaforrás | Tervezési válasz |
|:---|:---|:---|
| HFI-pólustévesztés forgó indításkor | A rotor elfordulása a két próbaimpulzus között. | Indulási nyomatékzár és a követett tengelyhez igazított bipoláris pólusteszt (5.3.4. és 5.3.5. alfejezet). |
| HFI-tengelyvesztés nagy terhelésen | A diagonális detektor előjelváltása és az induktivitásmátrix főtengelyének elfordulása. | Teljes induktivitásmátrixra épülő áramválasz-előrejelzés és érzékenységi kapu (5.3.2. és 5.3.3. alfejezet). |
| Fordulatszámmal növekvő SMO-szöghiba üresjáratban | A feszültségút késése, valamint az ütemezés és a diszkretizáció hibái. | Időben illesztett feszültségbemenet és normatartó Cayley-forgatás (5.2.3. és 5.4.2. alfejezet). |
| Ellentétes előjelű SMO-átlagnyomaték motoros üzemben | Terhelésfüggő fázishiba és $\pi$-periodikus fázisdetektor. | Teljes fluxustérképes feszültségmodell és $2\pi$-periodikus fázisdetektor (5.4.1. és 5.4.3. alfejezet). |
| Instabil HFI–SMO átváltás terhelés alatt | Rögzített idejű áttűnés az eltérő ági becslések között. | A becslési minőséghez kötött átváltás, inaktív ági előtöltés és ugrásvédelem (5.5. alfejezet). |

## 6.6. A teljes fluxustérképes helyzetbecslő MIL-vizsgálata

A zárt hurkú szimulációk célja annak igazolása, hogy a teljes fluxustérképes helyzetbecslő megszünteti a 6.5. alfejezetben feltárt hibákat. A vizsgálatok az állóhelyzeti indulástól és a terhelt HFI-próbáktól (6.6.2. alfejezet) az átváltáson és zavarelhárításon át (6.6.3. alfejezet) a paraméterérzékenységi elemzésig és a párosított kontrollokig haladnak (6.6.4–6.6.5. alfejezet). Az egyes szimulációs fejlesztési lépcsők és a végleges ECU közötti eltéréseket a 6-1. és az F-10. táblázat, valamint az F.4.2. alfejezet rögzíti.

### 6.6.1. Inverter-holtidő és feszültségrekonstrukció a MIL-ben

A MIL-modell a (6.1) névleges $d_x$ kitöltés helyett a kapcsolók holtidejét ($D_{\mathrm{dead}}=0{,}02425$, telítési határ $I_{\mathrm{slope}}=5{,}0\ \text{A}$, fél vivőperiódusos áramátlag $\bar i_x$) az effektív $d_{x,\mathrm{eff}}$ értékkel veszi figyelembe (F-15. ábra) [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411):

$$
d_{x,\mathrm{eff}}
=d_x-\frac{D_{\mathrm{dead}}}{2}\,\operatorname{sat}_{[-1;\,1]}\!\left(\frac{\bar i_x}{I_{\mathrm{slope}}}\right),
\qquad
x\in\{a,b,c\}.
\tag{6.7}
$$

A robusztussági és kontrollvizsgálatokban (6.6.4–6.6.5. alfejezet) a C-kód a PWM-kitöltésekből és a (6.7) holtidő-korrekcióból állítja elő a megfigyelő $\alpha\beta$ feszültségét [[13]](https://doi.org/10.1109/TPEL.2017.2783920), míg a megelőző indulási és átváltási sorozatokban (6.6.2–6.6.3. alfejezet) még holtidő-kompenzáció nélküli feszültségút futott.

### 6.6.2. Állóhelyzeti indulás, kezdőszög-függés és dinamikus HFI-rámpák

**Állóhelyzeti indítás.** A $16$ kezdeti rotorszögön ($0^\circ$-os becslőkezdőszöggel, a $0{,}15\ \text{s}$-os végablakban megerősített pólussal és $\le 30^\circ$ hibával minősítve) a költségellenőrzés nélküli kiinduló HFI-változat $9/16$ esetben indult helyesen, hét szögön viszont az ellenkező póluson maradt (F-16. ábra, F-11. táblázat) [[88]](https://doi.org/10.1109/TIA.2008.921418). A továbbfejlesztett indulási logika $24$ szögjelöltet vizsgál, és ha $C_\mathrm{p}<1{,}0$ mellett az ellenpólus költsége $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$, $180^\circ$-kal átfordítja a becsült szöget. Ezzel a kiegészítéssel a rövid kezdőszög-sorozat $12/12$, a $20\ \text{N}\,\text{m}$-es terheléslépcsős teljes profil pedig $10/10$ indulással sikeres lett, $19{,}5\ldots29{,}1\ \text{ms}$ beállási idővel és $\le 1{,}10^\circ$ beállt hibával (6-6. ábra, F-17. ábra). Négy kezdőszögön ($45^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) a $\le 0{,}68^\circ$ szöghiba mellett $21{,}5\ldots21{,}9\ \text{N}\,\text{m}$ átlagnyomaték alakult ki az állandó paraméteres MTPA-referencia (2.2.2. alfejezet) és a szögfüggő fluxustérkép eltérése miatt. A végleges ECU aktív pólusimpulzusát az 5.3.5. és a 7.5. alfejezet mutatja be.

![Az állóhelyzeti indulás sikeressége a rotor kezdeti villamos szöge szerint](<../abrak/figures/chapter9/fig_9_21_startup_angle_sweep.png>){width=90%}

*6-6. ábra: Beállt villamos csúcsszöghiba a kezdeti rotorszög szerint, az első tekercsrendszeren.*

**Terheléses HFI-próbák és munkaponti feltételek.** A három zárt hurkú HFI-próba — zajos állóhelyzet $270^\circ$-on ($0{,}1\ \text{A}$ áramzajjal), kilencpontos irányváltás (F-18. ábra) és $34$ pontos négynegyedes rámpasorozat — $0{,}2\ \text{s}$ türelmi idő után mindkét tekercsrendszeren ellenőrzi a pólusfeltételt és a (6.8) határokat ($5\ \text{rad/s}\approx 11{,}9\ \text{min}^{-1}$, az átlagnyomaték eltérését külön rögzítve):

$$
|\Delta\theta_e|\le 10{,}0^\circ,
\qquad
|\Delta\omega_e|\le 5{,}0\ \text{rad/s},
\qquad
i_{\mathrm{peak}}\le 200\ \text{A}.
\tag{6.8}
$$

A térbeli felharmonikusok ($h\in\{2,4,6\}$) figyelembevétele döntő hatásúnak bizonyult (6-7. ábra). Felharmonikusok nélkül a három próba csak részlegesen teljesült: a zajos állóhelyzeti sorozat $1/3$ ($0$ és $20\ \text{N}\,\text{m}$-nél kismértékű, $5{,}2\ldots5{,}4\ \text{rad/s}$ sebességhiba), a kilencpontos irányváltás $8/9$ (egy pólusvesztés), a négynegyedes rámpasorozat pedig $33/34$ pontban felelt meg ($-400\ \text{min}^{-1}$-en $15{,}8\ \text{rad/s}$ sebességhiba). A három felharmonikus együttes bevonásával mindhárom sorozat $100\%$-osan teljesült ($3/3$, $9/9$ és $34/34$ munkapont, $-20\ \text{N}\,\text{m}$-es álló pontokon a nyomatékmodell-eltérés miatt $\approx -21{,}85\ \text{N}\,\text{m}$ átlagnyomatékkal).

![6-7. ábra, felső panelek](<../abrak/figures/chapter9/fig_9_hfi_profile_point_diagnostics_felso.png>)

*6-7. ábra: Terheléses HFI-próbák a MIL-ben. Zajos állóhelyzeti próba (a) és kilencpontos irányváltás (b). A mátrix a két tekercsrendszer közül a nagyobb beállt villamos csúcsszöghibát mutatja. A piros keret feltételsértést jelöl. V a villamos sebességhiba határértékének túllépését, P a pólusfeltétel sérülését jelöli.*

![6-7. ábra, alsó panelek](<../abrak/figures/chapter9/fig_9_hfi_profile_point_diagnostics_also.png>)

*6-7. ábra (folytatás): Négynegyedes rámpasorozat $0{,}1\ \text{s}$-os (c) és $0{,}2\ \text{s}$-os (d) rámpákkal. A színskála és a feltételsértések jelölése az első résszel közös.*

### 6.6.3. HFI–SMO átváltási profilok és nagy szöglökésből való helyreállás

A $270^\circ$-ról induló átváltási próbában (6-8. ábra) [[87]](https://doi.org/10.3390/electronics15163526) az indulási csúcshiba felharmonikusok nélkül $5{,}45^\circ$, három felharmonikussal pedig $30{,}45^\circ$ volt, mivel ebben a korai MIL-változatban még nem a közös középszögű hatodik harmonikus kiértékelés futott (5.3.2. alfejezet). A tranziens utáni ablakokban a csúcshiba mindkét esetben $4^\circ$ alatt ($600\ \text{min}^{-1}$-en $1{,}02^\circ$) maradt. Három felharmonikussal ugyanakkor átmeneti helyreállítási mód jelent meg az SMO-sávban, ami megerősíti az átlagfluxus-táblás ECU-SMO választását (5.4.1. alfejezet).

![A HFI–SMO átváltási próba kérései és a beállt szöghiba kiértékelési ablakai](<../abrak/figures/chapter9/fig_9_21_handover_and_evaluation_time_compact.png>){width=84%}

*6-8. ábra: HFI–SMO átváltási próba. A szürke sávok a kiértékelési ablakokat jelölik. A cellák az első tekercsrendszer ablakonkénti csúcshibáit adják meg. Az S jel a normál üzem feltételének sérülését mutatja, amelyet ezen a munkaponton a helyreállítási módba váltás okozott.*

A zavarelhárítási profil $15$ munkapontban összesen hat $\pm90^\circ$-os szöglökést és három vivőkimaradást vizsgált (6-9. ábra). Három felharmonikussal mind a $15$ munkapont és mind a $18$ tekercsrendszeri zavaresemény hibátlanul zárult ($15{,}6\ldots127{,}4\ \text{ms}$ újrazárási idő, $0{,}04^\circ\ldots0{,}82^\circ$ elengedési hiba). Felharmonikusok nélkül ezzel szemben már az első szöglökés után elakadt a helyreállítás, így csak az első három munkapont teljesült.

![A zavarelhárítási próba kérései, zavareseményei, munkaponti minősítése és újrazárási eredményei](<../abrak/figures/chapter9/fig_9_22_full_lut_recovery_and_clean_current.png>){width=100%}

*6-9. ábra: Zavarelhárítás a MIL-ben. (a) Zavarok (+/−: $\pm90^\circ$-os szöglökés, C: vivőkimaradás) és feltételsértések (P: pólus, S: üzemi állapot, első tekercsrendszer). (b) Újrazárási idő és elengedési szöghiba a három felharmonikusos futásban. (c) Diagnosztikai futás, ahol a helyreállítást hibaállapot követte.*

### 6.6.4. Paraméter-érzékenységi és robusztussági vizsgálat

**Paraméter-érzékenységi szűrés.** Az állóhelyzeti HFI- ($0\to20\ \text{N}\,\text{m}$, $0{,}6\ \text{s}$/pont) és a terhelt HFI–SMO átváltási ($0\to600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$, $0{,}8\ \text{s}$/pont) profil nyolc perturbációval együtt $18$ futást adott, az utolsó $0{,}15\ \text{s}$-on értékelve, aktív (6.7) holtidő-modellel és C nyelvű kompenzációval (részletek: F-12. táblázat). A $18$ futásból $16$ teljesült $<2{,}5^\circ$ RMS-hibával (6-10. ábra). Kizárólag a $4\times$-es ADC-kvantálás ($\approx0{,}62\ \text{A}$) nyomta el a HFI-irányinformációt ($46{,}50^\circ$ és $91{,}47^\circ$ RMS). A mágneses táblák $\pm10\%$-os skálázásánál az állóhelyzeti HFI-hiba $1{,}15^\circ$ és $1{,}30^\circ$ maradt, de az átlagnyomaték $1{,}69$ és $2{,}34\ \text{N}\,\text{m}$-rel eltért.

![A beállt villamos RMS-szöghiba a két üzemi profilon](<../abrak/figures/chapter9/fig_9_perturbation_matrix.png>)

*6-10. ábra: Beállt villamos RMS-szöghiba fokban az állóhelyzeti és a hibrid profilon. A sárga háttér legalább $2{,}5^\circ$-os RMS-szöghibát jelöl.*

**Fluxustábla-eltérés nagy terhelésen és fordulatszámon.** Mivel a korábbi megvalósítás a $-10\%$-os fluxuseltérésre volt a legérzékenyebb, Hermite-interpolációs keresőtáblákkal és harmonikus SMO-val ($10\ \mu\text{s}$ motormodell, $100\ \mu\text{s}$ vezérlés, zaj nélkül) külön skálázási sorozat futott a 6-11. ábra (a) profilján (összevetés: F-19. ábra). A névleges, a $0{,}95$-ös és a $0{,}90$-es HFI-futás egyaránt stabil maradt. A $20\ \text{N}\,\text{m}$-es állóhelyzeti munkaponton ($[1{,}45;1{,}60]\ \text{s}$) a $0{,}90$-es skálázás helyes pólust és mindössze $0{,}36^\circ$ RMS-szöghibát adott, az átlagnyomaték azonban $18{,}2314\ \text{N}\,\text{m}$-re esett vissza, vagyis az eltérés $1{,}7686\ \text{N}\,\text{m}$. A referencia-generátor ugyanis a névleges fluxushoz tartozó áramot kéri, amely gyengébb motorfluxusnál a (2.8) szerint kisebb fizikai nyomatékot termel. A kisebb szöghiba tehát önmagában nem biztosít pontosabb nyomatékképzést.

Nagy terhelésen ($20\ \text{N}\,\text{m}$) a $0{,}90$-es futás SMO-szöghibája $800\ \text{min}^{-1}$-en $5{,}88^\circ$, $1400\ \text{min}^{-1}$-en $6{,}04^\circ$ lett (6-11. ábra). A névleges futás első rámpáján ($t\approx 1{,}63\ \text{s}$, $\approx 108\ \text{min}^{-1}$) a szűrt HFI-költség éppen átlépte a $0{,}02$-es határt ($0{,}021$), ami rövid, $32\ \text{ms}$-os helyreállítási módot váltott ki, míg a $0{,}90$-es futás végig a küszöb alatt maradt.

![Fluxusmodell-eltérés hatása](<../abrak/figures/chapter9/fig_9_24_current_paired_diagnostics_linked_zoom.png>)

*6-11. ábra: A névleges és a $0{,}90$-es motorfluxusú hibrid futás. (a) Fordulatszám- és nyomatékprofil, alatta az első tekercsrendszer villamos szöghibája (függőleges vonal: az első helyreállítás kezdete). (b) Szűrt HFI-költség a helyreállítás kezdetéhez igazítva, a küszöbtúllépéssel és az üzemmódsávval.*

### 6.6.5. Párosított algoritmuskontrollok és dinamikus profilkövetés

A rögzített motormodellű (három felharmonikussal és Hermite-interpolációs keresőtáblával futó) párosított kontrollok (6-4. táblázat) a 6.6.4. alfejezet hibrid profilján mérik az egyes becslőelemek önálló hatását.

**6-4. táblázat: A párosított kontrollok beállt villamos RMS-szöghibája munkapontonként. A kontrolloszlopok csak a fejlécben megnevezett becslőelemben térnek el a referenciától. Az Euler-kontroll a csak HFI-t használó, kétpontos profilon futott.**

| Kért munkapont [min⁻¹ / N m] | Kiválasztott becslőág | Referencia [°] | Euler-prediktor [°] | SMO hatodik harmonikus korrekció nélkül [°] |
|---|---|---:|---:|---:|
| 0 / 0 | HFI | 1,550 | 0,344 | 1,550 |
| 0 / 20 | HFI | 0,592 | 2,175 | 0,592 |
| 800 / 20 | SMO | 0,695 | — | 1,212 |
| 1400 / 20 | SMO | 0,833 | — | 0,960 |
| 0 / 0 (visszatérés) | HFI | 3,443 | — | 3,453 |

Az SMO hatodik harmonikus korrekciója $800$ és $1400\ \text{min}^{-1}$-en ($20\ \text{N}\,\text{m}$) $79{,}3\%$-kal, illetve $83{,}0\%$-kal csökkentette a szöghiba hatodik harmonikusát (F-13. táblázat). A teljes RMS-szöghiba azonban legfeljebb $0{,}52^\circ$-kal, az átlagos nyomatékhiba pedig elhanyagolható mértékben ($0{,}006\ \text{N}\,\text{m}$-rel) változott, ami indokolja a kisebb számítási igényű átlagfluxus-tábla alkalmazását az ECU-n futó SMO-ban (6-1. táblázat, 5.4.1. alfejezet). A HFI-prediktor kontrolljában az optimális választás munkapontfüggő: üresjáratban az Euler-, míg $20\ \text{N}\,\text{m}$-en az RK4-változat bizonyult pontosabbnak (csúcsértékek: $1{,}05^\circ$ és $3{,}39^\circ$, az ECU a kiegyensúlyozott (5.12) középponti prediktort használja).

Dinamikus kormányzási terhelésen — a $120^\circ/\text{s}$-os parkolási profil első $1{,}6\ \text{s}$-án ($25{,}9\ \text{ms}$ behúzással) — a névleges becslő a $[0{,}2;1{,}6]\ \text{s}$-os aktív ablakban $1{,}02^\circ$ RMS- és $2{,}49^\circ$ csúcsszöghibát, valamint $0{,}48\ \text{N}\,\text{m}$ nyomaték-MAE-t ért el (indulással együtt $1{,}12^\circ$ RMS és $4{,}47^\circ$ csúcs).

### 6.6.6. A kiinduló és a továbbfejlesztett eljárás MIL-összevetése

**Az összevetés feltételei.** A kiinduló becslő külön LF/HF motormodellen, holtidőmentes inverterrel futott (6.2.2. és 6.5. alfejezet). Az alapjelek $0{,}5\ \text{s}$-ig állandók voltak, a kiértékelés a $[0{,}40;0{,}50]\ \text{s}$-os ablakra vonatkozott. A továbbfejlesztett becslő próbái a közös harmonikus fluxusmodellt (6.2.3. alfejezet) és a (6.7) szerinti holtidőt használták. A munkapontokat $0{,}25\ \text{s}$-os rámpa előzte meg, a $0{,}8\ \text{s}$-os pontok utolsó $0{,}15\ \text{s}$-a került az értékelésbe (6.6.1–6.6.5. alfejezet).

A két sorozatban eltér a motormodell, a gerjesztés előzménye és a kiértékelési ablak. A 6-5. táblázat ezért az egyes becslőváltozatok működését mutatja be jellemző üzemállapotokban. A 6-6. táblázat a 6-3. táblázatban azonosított hibák szerint összesíti a zárt hurkú eredményeket. A MIL és az ECU eltéréseit a 6-1. táblázat adja meg.

**Öt jellemző üzemállapot.** Az összevetés az állóhelyzeti üresjáratot és a $+20\ \text{N}\,\text{m}$-es terhelést, a nagy sebességű motoros üzemet ($+20\ \text{N}\,\text{m}$), a terhelt átváltást és a $120^\circ/\text{s}$-os parkolást fedi le (6-5. táblázat).

**6-5. táblázat: A kiinduló és a továbbfejlesztett helyzetbecslő zárt hurkú MIL-eredményei reprezentatív munkapontokban és üzemi profilokon.**

| Üzemállapot és kérés | Becslőváltozat (kiértékelési ablak) | Szög-RMS [°] | Átlagos össznyomaték [N m] | Nyomatékirány és üzemi állapot |
|:---|:---|---:|---:|:---|
| Állóhelyzeti üresjárat ($0\ \text{min}^{-1}$, $0\ \text{N}\,\text{m}$, HFI) | Kiinduló ($0{,}40\text{–}0{,}50\ \text{s}$) | 3,998 | 0,000 | Megfelelő állóhelyzeti követés |
| | Fejlesztett, referencia / Euler ($0{,}65\text{–}0{,}80\ \text{s}$) | 1,550 / 0,344 | 0,001 | Megfelelő állóhelyzeti követés |
| Állóhelyzeti névleges terhelés ($0\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$, HFI) | Kiinduló ($0{,}40\text{–}0{,}50\ \text{s}$) | 106,287 | −13,879 | Ellentétes ($k_H$ előjelváltás, tengelyvesztés) |
| | Fejlesztett, HFI- és hibrid közös szakasz ($1{,}45\text{–}1{,}60\ \text{s}$) | 0,592 | 20,148 | Helyes (stabil teljes mátrixos követés) |
| Nagy sebességű motoros terhelés ($+20\ \text{N}\,\text{m}$, SMO) | Kiinduló, $1000\ \text{min}^{-1}$ ($0{,}40\text{–}0{,}50\ \text{s}$) | 116,548 | −15,984 | Ellentétes (fázistolás és $2\theta$-átbillenés) |
| | Fejlesztett, $800$ / $1400\ \text{min}^{-1}$ ($2{,}25\text{–}2{,}40$ / $3{,}05\text{–}3{,}20\ \text{s}$) | 0,695 / 0,833 | 20,973 / 21,005 | Helyes (stabil $2\pi$-periodikus követés) |
| Terhelt HFI–SMO átváltási rámpa | Kiinduló, $200\to 600\to 200\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$ ($0\text{–}2{,}20\ \text{s}$) | 63,072 | 1,946 | Sikertelen átadás, követésvesztés |
| | Fejlesztett, $0\to 600\ \text{min}^{-1}$, $+10\ \text{N}\,\text{m}$ (beállt ablakok) | 1,270 | 10,389 | Helyes (tranziens RMS: $1{,}481^\circ$) |
| Dinamikus parkolási profil ($120^\circ/\text{s}$) | Kiinduló, teljes profil ($0\text{–}34{,}2\ \text{s}$) | 4,561 | — | Megfelelő (nyomaték-RMS-hiba: $1{,}439\ \text{N}\,\text{m}$) |
| | Fejlesztett, kezdeti szakasz ($0{,}20\text{–}1{,}60\ \text{s}$) | 1,017 | — | Megfelelő (nyomaték-MAE: $0{,}482\ \text{N}\,\text{m}$) |

- **Nagy terhelésű HFI.** Az állóhelyzeti $+20\ \text{N}\,\text{m}$-es ponton az $L_{qq}<L_{dd}$ feltétel mellett a diagonális detektor meredeksége negatív lett ($k_H=-0{,}058$), a mágneses főtengely pedig $\varphi_\Delta=-47{,}4^\circ$-kal elfordult. Ez magyarázza a kiinduló becslő tengelyvesztését és a fékezőnyomatékot (6.5.2. alfejezet). A teljes $2\times2$-es $\mathbf L_{dq}$ differenciális induktivitásmátrixot és érzékenységi kaput használó becslő ugyanezen a terhelésen $1^\circ$ alatti RMS-szöghibát és helyes átlagnyomaték-irányt adott.
- **Motoros SMO-üzem.** $+20\ \text{N}\,\text{m}$-nél a modellhibák együttes fázistolása túllépte a $2\theta$-detektor $\pm90^\circ$-os vonzási tartományát. A kiinduló becslő az $1000\ \text{min}^{-1}$-es pont mellett $500$ és $2000\ \text{min}^{-1}$-en is elvesztette a követést ($114{,}0^\circ$, illetve $95{,}3^\circ$ RMS). A teljes fluxustérképes feszültségmodell és a $2\pi$-periodikus, véges differenciás fázisdetektor $800$ és $1400\ \text{min}^{-1}$-en $1^\circ$ alatti hibával tartotta a helyes nyomatékirányt. A körülbelül $+1\ \text{N}\,\text{m}$-es nyomatéktöbblet a 6.6.2. alfejezetben ismertetett modellkülönbségből adódik.
- **Terhelt átváltás és dinamikus követés.** A rögzített $5\ \text{ms}$-os áttűnés terhelés alatt követésvesztést és hibás nyomatékképzést okozott. Az előszinkronizált koordinátor, amely a költség és az érzékenység alapján engedélyezi az átváltást, a terhelt rámpán és a $120^\circ/\text{s}$-os parkolási profilon is $1{,}5^\circ$ alatti RMS-szöghibát adott.

**A teljes vizsgálatsorozatok összevetése.** A 6-6. táblázat a hibajelenségek és a robusztussági próbák szerint rendezi az eredményeket. A kiinduló becslő $84$ terhelt próbája külön vizsgálatsorozat. A továbbfejlesztett becslő eredményei a ténylegesen lefuttatott profilokra és munkapontokra vonatkoznak.

**6-6. táblázat: A kiinduló és a továbbfejlesztett helyzetbecslő összesített MIL-eredményei eltérő vizsgálatsorozatokban.**

| Vizsgálati szempont | Kiinduló becslő (6.5. alfejezet) | Továbbfejlesztett becslő (6.6. alfejezet) |
|:---|:---|:---|
| Indulási polaritás | $18/45$ ($40{,}0\%$) nyílt hurkú HFI-ponton fordított pólus | Alapváltozat: $9/16$, javítási jelölt: $12/12$ és $10/10$ sikeres ($19{,}5\ldots 29{,}1\ \text{ms}$) |
| Nagy terhelésű HFI-követés | $19/27$ zárt hurkú összeomlás ($\pm 20\ \text{N}\,\text{m}$-en $10/10$, $4$ leállás) | $46/46$ megfelelő pont ($3/3$, $9/9$, $34/34$) a motor és a becslő együttes harmonikus módosításával, csúcshiba $<2{,}21^\circ$ |
| Ellentétes nyomatékirány | $29/84$ ($34{,}5\%$) terhelt zárt hurkú pont ($19/36$ HFI, $10/24$ SMO) | $0$ eset a vizsgált terhelt sorozatokban (a $4\times$ ADC-eset kivételével) |
| Terhelt átváltás és helyreállás | $8/8$ sikertelen terhelt átváltás ($63{,}07^\circ\ldots 102{,}53^\circ$ RMS, $2$ leállás) | Stabil átadás ($1{,}27^\circ$ RMS), $15/15$ zavarelhárítási pont ($15{,}6\ldots 127{,}4\ \text{ms}$) |
| Paraméterérzékenység | Nincs külön vizsgálat ($R_s$-eltérés névlegesen is átbillenéshez vezetett) | $16/18$ futás $<2{,}5^\circ$ RMS, $0{,}90$-es fluxusskálázásnál HFI $0{,}355^\circ$ RMS |

## 6.7. Összegzés és próbapadi folytatás

A fejezet eredményei zárt hurkú MIL-szimulációkból származnak, ahol a becsült szög közvetlenül visszahatott az áramszabályozásra: nem mért feszültség- és áramjelek megfigyelőalapú újrafeldolgozása történt, tehát minden itt közölt adat szimulációs és nem próbapadi eredmény. A vizsgált konfigurációk és profilok legfontosabb mérnöki következtetései az alábbiak:

1. **Zárt hurkú működés.** A kiinduló becslő forgó indítási, nagy terhelésű és átváltási hibáit a 4. fejezet modell- és ütemezési közelítései okozták, amelyeket az 5. fejezet fluxustérképes architektúrája a vizsgált próbákon sikeresen megszüntetett (6-5. és 6-6. táblázat). A durva ADC-kvantálás esetétől eltekintve minden terhelt sorozat helyes nyomatékirányt tartott fenn.
2. **Robusztusság és nyomatékképzés.** A $4\times$ durvább ADC-kvantálás elnyomta a nagyfrekvenciás irányinformációt és követésvesztéshez vezetett. A $0{,}90$-es fluxusskálázásnál a HFI stabilan, $0{,}36^\circ$ hibával követte a szöget, a nyílt hurkú áramreferencia miatt azonban az átlagnyomaték $1{,}77\ \text{N}\,\text{m}$-rel elmaradt a kéréstől, a nagy terhelésű SMO szöghibája pedig $5{,}88^\circ\ldots6{,}04^\circ$-ra nőtt (6.6.4. alfejezet).
3. **A becslőelemek önálló hatása.** Az SMO hatodik harmonikus korrekciója erősen elnyomta a szöghiba hatodik harmonikusát, a teljes RMS-szöghibát azonban legfeljebb $0{,}52^\circ$-kal javította, ami igazolja a végleges ECU átlagfluxus-táblás SMO-választását. A HFI-prediktor előnye munkapontfüggő: terhelésen az RK4-, üresjáratban az Euler-változat bizonyult pontosabbnak (6.6.5. alfejezet).
4. **Kiegészítő szimulációs irányok.** A jövőbeli MIL-bővítés során célszerű a továbbfejlesztett becslőt a kiinduló sorozat mind a $84$ terhelt munkapontján is ellenőrizni, valamint a párosított kontrollokat több zajsorozattal és egyidejű paramétereltérésekkel megismételni.

A szimulációs verifikáció után a 7. fejezet a kéttekercselésű hajtás próbapadi validációját mutatja be az Infineon AURIX TriCore TC36x mikrovezérlőn futó végleges ECU-kóddal.

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control (CDC)*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz: „Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”. *IEEE Transactions on Industry Applications*, 44(4), 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
