# Importas į „Unreal Engine 5.9“

Pirmiausia skaityk [UE medžiagų grafų diegimo tvarką](Shaders.md). Bibliotekos šaltiniai yra `Textures` ir `Meshes`. `Concepts` ir `Preview` skirti žmonėms. `manifest.json` nurodo originalius kelius, raiškas, formatus, trikampių skaičius ir SHA-256 kontrolines sumas. Importuok per įprastas projekto „Unreal Editor“ priemones. Neperrašyk esamų objektų. Pavadinimus bei grupes išsaugok.

| Failai | Nustatymai |
|---|---|
| `_BC` | „Default“, sRGB įjungta, „Compress Without Alpha“ išjungta. A saugo tiesinę kontakto kaukę ten, kur ji naudojama |
| `_N` | „Normalmap“, sRGB išjungta, „Flip Green Channel“ išjungta |
| `_ORM` | „Masks“, sRGB išjungta. R → AO, G → Roughness, B → Metallic |
| `_H` | 16 bitų pilkumo PNG, „Grayscale“, sRGB išjungta. Skaityk R. Patikrink tikslumą tikslinėje platformoje |
| `_FX`, `Noise_MacroBrush` | „Masks“, sRGB išjungta. Kiekvienos grupės kanalai aprašyti atskirai |
| `_AO`, `_Shadow` | „Grayscale“, sRGB išjungta, „Clamp“. Balta kaukė reiškia didžiausią užtemdymą |
| `.hdr` | „TextureCube“, HDR, tiesinės spalvos. Nekoreguok kaip 8 bitų paveikslo |
| `_LUT` | 256 × 16, „ColorLookupTable“, be mip, be sRGB, nesuglaudintas RGBA8, „Clamp“ |

**UV taisyklės.** Provėžoms „Clamp“ U ir „Wrap“ V. Avalynei, smūgių atlasams, balų atlasams, vartams, `Painted`, atskiriems balkonams, langams bei durims „Clamp“ abiem kryptimis. Procedūriniam gruntui, vandeniui, trinkelių bei mūro medžiagoms „Wrap“. Vartų, apdailos ir daugiabučių motyvams patikrink tikslią UV aprėptį atskiruose aprašuose. `Painted` kanalams vienodai taikyk „Stretch to Power of Two“. Išsaugok pradinį failą ir mastelį.

| Nauji katalogai | Adresavimas ir mastelis |
|---|---|
| Masonry ir Facade | Abu 4K mūrus kartoti abiem ašimis. Pavieniam „Salmon“ naudoti „Clamp“ ir „Stretch to Power of Two“. [Sienų medžiagos](Facade.md) |
| Auto | `Midnight`, `Grille`, `Trim` kartoti. Kitus riboti abiem ašimis. [Matmenys ir optika](Auto.md) |
| Coat | `Wiper` ir `ArchClay` riboti abiem ašimis. Keturi kiti kartojami. [Matmenys ir kryptis](Coat.md) |
| Rubber | Riboti U, kartoti V. [Sutapimas su vėže](Rubber.md) |
| Clay | Wet ir Clod kartoti U ir V. Ratų žymėms riboti U ir kartoti V. [Parametrai](Clay.md) |
| Jets | U kartoti, V riboti. [Importavus patikrinti pagrindo V](Jets.md) |
| Wheel, Spray, Action, Blood, Flecks, WeatherFX | Riboti abi ašis. Atlasams 4 × 4. Spray, Flecks/Beads ir Flecks/Spots langelius pasirink po vieną. Action, WeatherFX ir likusios Flecks sekos atkuriamos vieną kartą |

Visų failų, turinčių galūnę `_FX`, kanalų reikšmės priklauso nuo šeimos. Antai judesio apvadas ir vandens plėvelės storis naudoja skirtingas formules. Tikslūs aprašai pateikti [rinkinio lentelėje](../README.md).

**Atmintis.** Bibliotekoje yra 657 tekstūrų failai. Vienu metu į atmintį krauk tik tuo metu rodomus variantus ir tinkamus mip lygius. Žemesniam kokybės režimui mažink naudojamą raišką ir dalelių biudžetą. Originalus laikyk nepakeistus. Žymėms svarbūs alfa kanalai ir vienoda UV fazė.

**Patikra.** Visus 657 tekstūrų šaltinius importavome į atskirus UE 5.9 bandymų projektus be vaizdo išvesties. Pakartotinėje sesijoje nuskaityti visų objektų nustatymai. Papildomai 20 OBJ sėkmingai importuota kaip „Static Mesh“. Įspėjimai buvo apie vietinės „Metal“ kūrimo aplinkos nebuvimą ir pasikartojančias variklio importavimo parametrų paieškas. Ši patikra neapėmė galutinės medžiagų kompiliacijos, veikimo žaidime ar spartos. Integracijos bandymus aprašo [Claude Code užduotis](../CLAUDE_CODE.md).
