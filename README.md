# Žiemos kiemai

„Project1995“ · Panevėžys · „Unreal Engine 5.9“

[**Užduotis „Claude Code“**](CLAUDE_CODE.md) · [Kadrai ir jų komponentai](Docs/Components.md) · [Importas](Docs/Importas.md) · [Failų sąrašas](manifest.json)

![Vakarėjantis garažų kiemas](Concepts/01_Kiemas.png)

Atskira grafikos biblioteka pagal šešis žaidimo vaizdus. **370 tekstūrų failų, 84 suderinti medžiagų rinkiniai, 16 dalelių modelių ir 5 vizualiniai tikslai.** Žaidimo kodas ir jo „Blueprint“ logika nepakeisti. Pėdsakų, purslų ir apšvietimo elgsena aprašyta užduotyje.

## Perduoti kūrėjui

1. Atsisiųsk ir išskleisk visą rinkinį. Palik `Textures`, `Meshes`, `Docs`, `Preview`, `Concepts` ir `manifest.json` kartu.
2. Vietinėje „Claude Code“ sesijoje nurodyk grafikos bibliotekos ir pilnos „Project1995“ darbo kopijos vietas. Duok užduotį iš [CLAUDE_CODE.md](CLAUDE_CODE.md).
3. Palygink vaizdą su [penkiais kadrais](Docs/Components.md). Pradėk nuo garažų eilės, purvo perėjimo į sniegą ir vieno žingsnio baloje. Kiekvieną patvirtintą efektą patikrink iš kelių kameros kampų.

## Rinkinio turinys

| Ištekliai | Failai | Kam skirti |
|---|---:|---|
| [Painted](Textures/Painted) | 25 | Pagal kadrus atkurtų vartų, mūro, balkono, žievės ir asfalto spalva, normalės, ORM, aukštis ir FX |
| [Garages](Textures/Garages) | 40 | Šeši vartų variantai, trys mūro variantai ir keturių juostų apdailos atlasas |
| [Blocks](Textures/Blocks) | 24 | Daugiabučio plokštės, balkonai, langai, laiptinės durys ir šaligatvis |
| [Ground](Textures/Ground) | 41 | Aštuonios 2K žemės dangos su FX kaukėmis ir procedūrinis triukšmas |
| [Tracks](Textures/Tracks) | 79 | 19 vieno rato žymių rinkinių, tarp jų purvo pernaša, slydimas ir šlapi takai |
| [Footprints](Textures/Footprints) | 96 | 24 žieminio bato ir sportbačio pėdsakų rinkiniai kairiajai bei dešiniajai pėdai |
| [Puddles](Textures/Puddles) | 15 | Trys 16 kadrų atlasų rinkiniai bangoms, vandens vainikui ir nusiplaunančiam purvui |
| [Particles](Textures/Particles) | 24 | Sniegas, purvas, ledas, lašai ir 32 skirtingi smūgio pėdsakai |
| [Water](Textures/Water) | 12 | Veidrodinis ežeras, vėjo bangos ir lietus |
| [Atmosphere](Textures/Atmosphere) | 14 | Šešios 4K HDR panoramos, keturios šešėlių ir AO kaukės bei keturios LUT |
| [Meshes](Meshes) | 16 OBJ | Keturi skirtingi kiekvienos rūšies uždari 3D dalelių tinklai |

## Medžiagų peržiūra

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

## Ką patikrinome

UE 5.9 bandymų projekte importuota ir pakartotinai nuskaityta 370 tekstūrų. Atskirai importuota 16 OBJ modelių. Tikrinta failų struktūra, kontrolinės sumos, 16 bitų aukščio žemėlapiai, normalių ilgiai ir uždara objektų geometrija. Bandyta be atvaizdavimo. Tikro žaidimo scenoje medžiagų grafai ir kontaktų efektai dar nesujungti.

[„ImageGen“ užklausos](Docs/ImageGen.md) dokumentuoja penkis kadrus ir penkis iš jų atkurtus spalvų motyvus. [Kiemo](Preview/Kiemas.jpg), [sniego](Preview/Sniegas.jpg), [asfalto](Preview/Asfaltas.jpg) ir [ežero](Preview/Ezeras.jpg) techniniai pavyzdžiai gauti atskiroje „Godot“ bandymų scenoje. Jie rodo dalį tekstūrų ant 3D geometrijos. Nei šie pavyzdžiai, nei koncepcijų kadrai nėra „Project1995“ žaidimo ekrano vaizdai.
