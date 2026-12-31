# Paviršiai, vanduo ir purslai

Pradiniai dydžiai skirti apžiūrai žaidimo masteliu. Pritaikyk prie tikrųjų UV ir pasirinkto automobilio padangų. Aukščių reikšmės nurodo visą kodavimo diapazoną, o ne kiekvieno pikselio poslinkį. Naudok H kanalo reikšmę nuo 0 iki 1.

| Grupė | Žemėlapio aprėptis | Aukštis centimetrais | UV |
|---|---|---|---|
| Ground | 400 × 400 cm | (H − 0,5) × 12 | Kartok U ir V |
| Tracks | 56 × 112 cm vienam ratui | (H − 0,5) × 12 | Ribok U, kartok V |
| Water | 400 × 400 cm | (H − 0,5) × 9 | Kartok U ir V |
| Particles / Snow, Mud, Ice, Drop | 16 × 16 cm | (H − 0,5) × 1,2 | Kartok U ir V |
| Particles / Impact | Vienas langelis apie 10–35 cm | (H − 0,5) × 1,8 | 4 × 4, ribok abu |
| Garages | Atskirai pagal mūrą ir vartus | Nuo nulio, žr. [Garažai](Garages.md) | Pagal paskirtį |

## Kelias

- `Snow_Powder` yra purus šviežias sniegas. Apvažinėtose vietose mažink jo storį ir atidenk `Snow_Pack`. Kai dugne telkiasi vanduo, įmaišyk `Slush`. Išlaikyk melsvą šešėlį ir siaurą šviesią briauną.
- `Mud_Churn` yra išdraskytas molis su akmenukais. `Mud_Pool` turi lygesnes, drėgnas įdubas. Atspindį stiprink vietose, kur kaupiasi vanduo. Palik šiurkščias grumstų viršūnes.
- `Asphalt_Dry` ir `Asphalt_Thaw` skirti sausoms bei atlydžio zonoms. Ant pliko asfalto grunto deformacijos nerašyk. Vanduo ir perneštas purvas gali keisti spalvą bei šiurkštumą.
- `Grass_Winter` yra gelsva pernykštė žolė palei sniego ribą. Stambias formas maišyk pagal pasaulio koordinates.
- `Noise_MacroBrush` yra tiesinė RGB triukšmo tekstūra. R valdo stambias spalvų dėmes, G smulkina ribas, B duoda kryptingus potėpius. Iš pradžių bandyk 12–24 m plotą R kanalui ir 2–5 m G bei B. Ant judančio objekto naudok jo vietinę koordinačių sistemą. Nepastumk rato kontakto nuo matomos dangos ribos.

Visi aštuoni grunto variantai turi papildomą `_FX` tekstūrą. Tai tiesinės kaukės.

| Danga | R | G | B |
|---|---|---|---|
| Snow_Powder, Snow_Pack | Sklaidos stiprumas | Drėgnos įdubos | Ledo kristalai |
| Slush | Tirpstantis ledas | Drėgmė ir balutės | Smulkūs intarpai |
| Mud_Churn, Mud_Pool | Rezervuota, 0 | Drėgmė ir balos | Akmenukai |
| Asphalt_Dry, Asphalt_Thaw | Rezervuota, 0 | Drėgmė ir vandens plėvelė | Plyšių kraštai |
| Grass_Winter | Žolės sklaida | Drėgmė | Lapai ir šiaudai |

## Vanduo

`Lake_Glass` turi vos pastebimą bangavimą. Ramiam veidrodžiui pradėk nuo 0,04–0,10 šiurkštumo ir mažo normalės svorio. `Lake_Breeze` naudok tik vėjui sustiprėjus. `Water_Rain` yra erdvinių lietaus žiedų raštas. Norint animuotų susidūrimų, žiedo spindulį didink nuo realaus kritimo taško. Baloms iš pradžių pakanka vietinių atspindžių ir drėgmės kaukės. Tikras ežero atspindys turi būti skaičiuojamas scenoje.

## 3D dalelės ir kontaktinės dėmės

`Meshes` kataloge yra keturios uždarų trikampių tinklų šeimos po keturis variantus. Priskirk tokio pat pavadinimo medžiagų šeimą iš `Textures/Particles`. Failuose vertikali ašis yra Y, didžiausias matmuo yra vienas OBJ vienetas. Bandomasis UE 5.9 importas jį perskaitė kaip 1 cm. Pagal importuoto tinklo ribas parink mastelį. Jei normalizuoji iki 100 cm importuodamas, 4 cm gabalėliui reikės 0,04 mastelio. Lašo ilgąją ašį orientuok pagal greitį. Įjunk normalėms tinkamą sukimąsi.

`Impact_Mud` ir `Impact_Snow` yra atskiri 2048 × 2048 atlasai. Kiekvienoje eilėje yra keturi skirtingi 512 × 512 atspaudai. Pirma eilė tinka statesniam kritimui, paskutinė labiau ištęsta slydimo kryptimi. Visus keturis žemėlapius imk iš to paties indeksuoto langelio. Naudok `(float2(index % 4, floor(index / 4)) + localUV) / 4`, `index = 0…15`. Palik 2–4 px vidinę paraštę nuo langelio krašto, ribok per tolimus mip lygius ir toli esančias dėmes išblukink. Spalvos alfa valdo visų kanalų dengiamumą. Viršus ties V = 0 žymi ilgojo purslo kryptį. Šie atlasai yra ant grunto ar kėbulo liekantys kontakto pėdsakai. Ore naudok tūrinį 3D tinklą.
