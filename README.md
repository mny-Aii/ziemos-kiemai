# Žiemos kiemai

„Project1995“ · Panevėžys · „Unreal Engine 5.9“

[**Užduotis „Claude Code“**](CLAUDE_CODE.md) · [Grynas tekstas](https://raw.githubusercontent.com/mny-Aii/ziemos-kiemai/main/CLAUDE_CODE.md) · [Naujas garažų mūras](Docs/Facade.md) · [Kadrai ir jų komponentai](Docs/Components.md) · [Importas](Docs/Importas.md) · [Failų sąrašas](manifest.json)

![Lietus ant mėlyno E34, molis ir plona vandens vėduoklė](Concepts/08_E34.png)

Atskira grafikos biblioteka pagal šešis žaidimo vaizdus ir rato purslų fragmentą. **657 tekstūrų failai, 138 suderinti PBR rinkiniai, 20 erdvinių modelių, 17 „Unreal“ medžiagų grafų ir 8 koncepciniai kadrai.** Žaidimo kodas ir jo „Blueprint“ logika nepakeisti. Pėdsakų, purslų ir apšvietimo elgsena aprašyta užduotyje.

## Perduoti kūrėjui

1. Atsisiųsk ir išskleisk visą rinkinį. Palik `UE5.9`, `Textures`, `Meshes`, `Docs`, `Preview`, `Concepts` ir `manifest.json` kartu.
2. Vietinėje „Claude Code“ sesijoje nurodyk grafikos bibliotekos ir pilnos „Project1995“ darbo kopijos vietas. Duok užduotį iš [CLAUDE_CODE.md](CLAUDE_CODE.md).
3. Palygink vaizdą su [aštuoniais kadrais](Docs/Components.md). Pradėk nuo automobilio prie garažų, rato ant molio ir vieno žingsnio baloje. Kiekvieną patvirtintą efektą patikrink iš kelių kameros kampų.

## Rinkinio turinys

| Ištekliai | Failai | Kam skirti |
|---|---:|---|
| [Painted](Textures/Painted) | 25 | Pagal kadrus atkurtų vartų, mūro, balkono, žievės ir asfalto spalva, normalės, ORM, aukštis ir FX |
| [Garages](Textures/Garages) | 40 | Šeši vartų variantai, trys mūro variantai ir keturių juostų apdailos atlasas |
| [Masonry](Docs/Masonry.md) | 10 | Du kartojami 4K mūro variantai su įdubusiomis siūlėmis, nuskilimais ir smulkiomis keramikos poromis |
| [Facade](Docs/Facade.md) | 5 | Fotorealistinis pavienis mūro fragmentas prie vartų, su siūlių, įgeriamumo ir apnašų kaukėmis |
| [Blocks](Textures/Blocks) | 24 | Daugiabučio plokštės, balkonai, langai, laiptinės durys ir šaligatvis |
| [Ground](Textures/Ground) | 41 | Aštuonios 2K žemės dangos su FX kaukėmis ir procedūrinis triukšmas |
| [Tracks](Textures/Tracks) | 79 | 19 vieno rato žymių rinkinių, tarp jų purvo pernaša, slydimas ir šlapi takai |
| [Footprints](Textures/Footprints) | 96 | 24 žieminio bato ir sportbačio pėdsakų rinkiniai kairiajai bei dešiniajai pėdai |
| [Puddles](Textures/Puddles) | 15 | Trys 16 kadrų atlasų rinkiniai bangoms, vandens vainikui ir nusiplaunančiam purvui |
| [Particles](Textures/Particles) | 24 | Sniegas, purvas, ledas, lašai ir 32 skirtingi smūgio pėdsakai |
| [Water](Textures/Water) | 12 | Veidrodinis ežeras, vėjo bangos ir lietus |
| [Atmosphere](Textures/Atmosphere) | 14 | Šešios 4K HDR panoramos, keturios šešėlių ir AO kaukės bei keturios LUT |
| [Auto](Docs/Auto.md) | 40 | Dažai, stiklai, žibintai, ratlankis, grotelės ir apdaila |
| [Coat](Docs/Coat.md) | 30 | Lietaus lašai, srovelės, valytuvo zona, druska ir molis ant arkų |
| [Rubber](Docs/Rubber.md) | 10 | Dviejų rūšių padangų protektoriai, atitinkantys įspaudus |
| [Clay](Docs/Clay.md) | 44 | Šlapias molis, grumstai, guminio protektoriaus įspaudai, šoninis slydimas, pernaša |
| [Jets](Docs/Jets.md) | 4 | Trūkinėjančios vandens, molio, purvo ir pliurzės čiurkšlių kaukės |
| [WeatherFX](Docs/WeatherFX.md) | 6 | Šešios 16 kadrų šoninio išmetimo ir smulkių purslų sekos |
| [Wheel](Docs/Wheel.md) | 40 | Aštuonios nusėdusių medžiagų žymės ant arkos, slenksčio ir kelio |
| [Spray](Textures/Spray) | 4 | 64 nepriklausomi lašų, molio, purvo ir sniego raštai |
| [Action](Docs/Action.md) | 7 | Judesio potėpiai, dulkės, šalto oro garai ir slydimas ant pakopos |
| [Blood](Docs/Blood.md) | 80 | 16 kraujo dėmių ir nubėgimų rinkinių skirtingiems paviršiams |
| [Flecks](Textures/Flecks) | 7 | Penkios 16 kadrų sekos ir 32 pavienės lašų bei dėmių formos |
| [Meshes](Meshes) | 20 OBJ | 16 sniego, ledo, purvo bei vandens modelių ir 4 uždaros 3D čiurkšlių formos |
| [UE 5.9](Docs/Shaders.md) | 17 grafų | Atidaromos automobilio, dalelių ir mūro medžiagos. Jų naudojamos tekstūros į 657 įskaičiuotos vieną kartą |

## Automobilis ir slydimas

[Žaidimo E34 medžiagų lizdai](Docs/Car.md) · [Medžiagų grafai](Docs/Shaders.md) · [Kontakto pradžia ir išmetimas](Docs/Wheel.md)

![Momentas, kai iš po rato išlekia molis ir plona vandens srovė](Concepts/07_Protektorius.png)

| Kėbulo ir optikos paviršiai | Lietus ir apnašos |
|---|---|
| ![Automobilio detalės](Preview/Auto.jpg) | ![Lakas, vanduo, druska ir molis](Preview/Coat.jpg) |
| ![Protektoriai](Preview/Rubber.jpg) | ![Molis](Preview/Clay.jpg) |
| ![3D čiurkšlės](Preview/Jets.jpg) | ![Sniego ir purvo smulkiosios dalelės](Preview/WeatherFX.jpg) |

## Garažai ir daugiabučiai

[Du 4K mūro variantai ir atskiras artimo plano fragmentas](Docs/Facade.md) · [M_ZK_Masonry medžiagos nustatymai](Docs/Shaders.md)

![Naujas šviesus ir senas mūras su iškarpomis](Preview/Masonry.jpg)

![Vakarėjantis garažų kiemas](Concepts/01_Kiemas.png)

| [Garažai](Docs/Garages.md) | [Daugiabučiai](Docs/Blocks.md) |
|---|---|
| ![Vartai ir mūras](Preview/Garages.jpg) | ![Fasado dalys](Preview/Blocks.jpg) |

[Paviršiai ir apšvietimas](Docs/Materials.md) · [Dangus, AO ir šešėliai](Docs/Atmosphere.md) · [Penki piešti komponentai](Preview/Painted.jpg)

![Žemės dangos](Preview/Ground.jpg)

### Vieno rato provėžos

[Žemėlapiai, pernešamas purvas ir šlapios žymės](Docs/Tracks.md). Peržiūroje parodyta 16 iš 19 variantų. Dar trys skirti išvažiavimui iš balos.

![Sniego ir purvo provėžos, slydimas ir pernaša](Preview/Tracks.jpg)

### Žingsniai ir balos

[Pado kryptis, gylis ir pernaša](Docs/Footprints.md) · [Bangų trukmė, purslai ir nuosėdos](Docs/Puddles.md)

![Batų atspaudai](Preview/Footprints.jpg)

![Vandens paviršiaus ir purvo sluoksniai](Preview/Puddles.jpg)

## Prie laiptinės

[Smūgis ir blokas](Docs/Blood.md) · [Judesio ir kvėpavimo efektai](Docs/Action.md) · [Dėmės, lašai ir pernaša](Preview/Blood.jpg)

![Artimas veiksmo kadras prie laiptinės](Concepts/06_Laiptine.png)

## Ką patikrinome

Atskiruose UE 5.9 bandymų projektuose importavome ir pakartotinai nuskaitėme 657 tekstūras bei 20 OBJ modelių. Atidarėme 17 medžiagų grafų ir patikrinome 347 mazgus, 65 tekstūrų nuorodas bei 92 išvadų jungtis. Tikrinta failų struktūra, kontrolinės sumos, 16 bitų aukščio žemėlapiai, normalių ilgiai ir uždara objektų geometrija. Bandyta be atvaizdavimo. Tikro žaidimo scenoje medžiagų grafai ir kontaktų efektai dar nesujungti.

[„ImageGen“ užklausos](Docs/ImageGen.md) dokumentuoja aštuonis kadrus, penkis iš jų atkurtus spalvų motyvus ir naują fotorealistinio mūro fragmentą. [Kiemo](Preview/Kiemas.jpg), [sniego](Preview/Sniegas.jpg), [asfalto](Preview/Asfaltas.jpg) ir [ežero](Preview/Ezeras.jpg) techniniai pavyzdžiai gauti atskiroje „Godot“ bandymų scenoje. Jie rodo dalį tekstūrų ant 3D geometrijos. Nei šie pavyzdžiai, nei koncepcijų kadrai nėra „Project1995“ žaidimo ekrano vaizdai.
