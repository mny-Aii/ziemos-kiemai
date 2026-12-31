# Garažų mūras iš arti

![Lyginamos dvi tikrų 4K tekstūrų iškarpos ir visas jų plotas](../Preview/Masonry.jpg)

Pradėk nuo šviesios `Baltic` sienos. Jos persikinė spalva artima pirmam žaidimo kadrui. `Reclaimed` turi tamsiau išdegtų ir remontuotų plytų. Prie vienų vartų, ant piliastrų arba statmenoje nišoje įterpk `Salmon`. Šis atskiras fragmentas skirtas kamerai priartėjus prie mūro.

| Rinkinys | Failai | Raiška | UV aprėptis | Kartojimas |
|---|---|---|---|---|
| Baltic | [T_Masonry_Baltic](../Textures/Masonry/T_Masonry_Baltic_BC.png) | 4096 × 4096 | 208 × 204 cm | Wrap U ir V |
| Reclaimed | [T_Masonry_Reclaimed](../Textures/Masonry/T_Masonry_Reclaimed_BC.png) | 4096 × 4096 | 208 × 204 cm | Wrap U ir V |
| Salmon | [T_Facade_Salmon](../Textures/Facade/T_Facade_Salmon_BC.png) | 1254 × 1254 | 130 × 136 cm | Clamp U ir V |

Du 4K paviršiai procedūriškai sukurti iš atskirų plytų, skiedinio, apnašų, įskilimų ir keramikos porų. [4K medžiagų aprašas](Masonry.md). `Salmon` spalva sukurta „ImageGen“. Tai fotorealistinė sintetinė tekstūra. Paviršiaus gylis apskaičiuotas pagal siūlių padėtį, chromatiškumą bei keramikos tekstūrą. Laikyk jį meniniu įverčiu. Visuose rinkiniuose naudotas tas pats nominalus 26 × 8,5 cm mūro žingsnis.

![Pavienis mūro fragmentas prie vartų](../Textures/Facade/T_Facade_Salmon_BC.png)

## Penki suderinti žemėlapiai

- `BC` yra sRGB spalva. Palik neutralų apšvietimą, kad vakarinė šviesa ateitų iš žibinto.
- `N` yra „DirectX“ tangentinė normalė. Naudok „Normalmap“, išjunk sRGB ir žalio kanalo apvertimą.
- `ORM` yra tiesiniai R aplinkos okliuzijos, G šiurkštumo bei B metališkumo duomenys. Plytos ir skiedinys nemetaliniai.
- `H` yra 16 bitų aukštis nuo 0 iki 20 mm. Bandomajame grafe naudojamos normalės. Aukštis paliktas pasirinktiniam artimo plano reljefui. Parink atskaitos plokštumą pagal iškiliausią mūro dalį, kad siūlės įdubtų. Stebėk kampus ir vartų rėmus.
- `FX` turi tris tiesines kaukes. R yra siūlės, G yra įgeriamumas, B yra apnašos ir paviršiaus nusidėvėjimas.

## Medžiaga redaktoriuje

[Atidaryk M_ZK_Masonry](../UE5.9/Content/ZiemosKiemai/Materials/M_ZK_Masonry.uasset) pagal [UE 5.9 diegimo tvarką](Shaders.md). Pradinės keturios `Salmon` tekstūros jau pateiktos UE formatu. Jei importuoji šaltinius iš naujo, šiam fragmentui visuose kanaluose nustatyk vienodą „Stretch to Power of Two“ režimą, be papildomos paraštės. Pasilik `Tile = 1`.

Dviem 4K variantams importuok originalius PNG į `/Game/ZiemosKiemai/Textures/Masonry`. Sukurk du `M_ZK_Masonry` egzempliorius, abiejuose kartu pakeisk `BC`, `N`, `ORM` ir `FX`. Išlaikyk vienodą tekstūrų mėginių tipą su grafu. Šie keturi parametrai skirti įprastoms 2D tekstūroms. Jei projekte 4K šaltiniai automatiškai tampa virtualiomis tekstūromis, patikrink tų naujų tekstūrų „Virtual Texture Streaming“ nustatymą. Projekto konfigūracijos nekeisk.

- `Wetness` yra drėgmės svoris. Pradėk nuo 0,10 sausai sienai, 0,25 po atlydžio ir 0,55 ties aptaškytu cokoliu. Naudok vietinę aukščio arba purslų kaukę, jei to reikia viename paviršiuje. `WetValue` valdo drėgnos spalvos daugiklį, `WetRoughness` drėgnų vietų šiurkštumą.
- `Relief` keičia normalės stiprumą. Pradėk nuo 0,7–0,9. Stipresnio reljefo prireiks tik palyginus su vaizdu prie šoninės šviesos.
- `ClayTint` ir `MortarTint` leidžia atskirai derinti molio ir skiedinio atspalvius. `DepositTint` ir `Patina` reguliuoja paviršiaus apnašas. Šiltą paletę ir švarius didelius šešėlių plotus išsaugok net labai priartinus kamerą.
- Sienų UV pradžią skaičiuok nuo bendros mūro eilės. Laikyk siūles tame pačiame aukštyje kairėje ir dešinėje nuo vartų. Neuždenk spynos, vartų, stogelio, skardos ir sąramos. Ties pastato kampais sulygink eilių aukštį. `Salmon` kraštą slėpk ties konstrukcine riba.
- Patikrink 0,5 m, 3 m ir įprastu važiavimo atstumu. Esant šoninei šviesai turi matytis įdubusios siūlės. Važiuojant smulki faktūra neturi mirgėti. Šlapiame plote turi išlikti įskaitoma vienos plytos forma.

[Originalūs vartai ir apdaila](Garages.md) · [Kadrų komponentai](Components.md)
