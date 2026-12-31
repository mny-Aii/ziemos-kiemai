# Klampus molis ir pirmoji provėžos atkarpa

[Medžiagų peržiūroje](../Preview/Clay.jpg) matyti šlapias gruntas, molio paviršius ant tikro `Mud_03.obj` tinklo, įspaustas protektorius, šoninis slydimas ir ant skirtingų dangų perneštas molis. Tai rinkinio medžiagų apšvietimo bandymas. Elgseną žaidimo scenoje reikia prijungti prie esamų kontaktų.

## Failai ir mastelis

Visi 11 rinkinių yra kataloge `Textures/Clay`. Kiekvieną sudaro 4 PNG failai. Lentelėje nurodyta failo pradžia. Pavyzdžiui, `Clay_V` reiškia `Clay_V_BC.png`, `Clay_V_N.png`, `Clay_V_ORM.png` ir `Clay_V_H.png`.

| Rinkinys | Paskirtis |
|---|---|
| `Clay_Wet` | Šiltos ochros gruntas su lipniomis klostėmis, drėgnomis įdubomis ir skilinėjančia pluta |
| `Clay_Clod` | Smulki molio faktūra `Meshes/Mud_01.obj`–`Mud_04.obj` gabalėliams |
| `Clay_V`, `Clay_Block` | V formos ir blokinės padangos atspaudai su išstumtu molio kraštu |
| `Clay_Drift` | Šoninės vagelės, išteptas protektorius ir į vieną pusę sustumtas gruntas |
| `Clay_TransferSnow`, `Clay_TransferSnow_Block` | V formos ir blokinės padangos ant suspausto sniego paliekamas molis |
| `Clay_TransferAsphalt`, `Clay_TransferAsphalt_Block` | Tų pačių padangų paliekami molio lopai ant asfalto |
| `Clay_TransferSnow_Drift`, `Clay_TransferAsphalt_Drift` | Šonu slystančios purvinos padangos tepinys ant sniego ir asfalto |

| Grupė | Pikseliai | Aprėptis | U / V | Aukštis centimetrais |
|---|---|---|---|---|
| `Clay_Wet` | 2048 × 2048 | 400 × 400 cm | Wrap / Wrap | `(H - 0.5) * 12` |
| `Clay_Clod` | 1024 × 1024 | 16 × 16 cm | Wrap / Wrap | `(H - 0.5) * 1.2` |
| Kiti devyni rinkiniai | 1024 × 2048 | 56 × 112 cm vienam ratui | Clamp / Wrap | `(H - 0.5) * 12` |

- `_BC` spalva yra sRGB. Grunto ir gabalėlio tekstūros turi RGB kanalus. Ratų tekstūros turi tiesinį dengiamumą A kanale. Juo reguliuok spalvą, normalę, šiurkštumą ir aukštį.
- `_N` yra tiesinė „DirectX“ tangentinė normalė. „OpenGL“ konvencijai apversk žalią kanalą vieną kartą.
- `_ORM` yra tiesinis žemėlapis. R žymi vietinę aplinkos okliuziją, G šiurkštumą, B metališkumą. Molio metališkumas lygus nuliui.
- `_H` yra 16 bitų tiesinis pilkumo žemėlapis. H reikšmė yra 0–1. Neutralus lygis 0,5. Neigiama vertė žymi įdubą, teigiama žymi išstumtą kraštą arba ant kitos dangos nusėdusį molį.

## Pėdsakas nuo pirmo kontakto

1. Pradėk nuo `/Game/Project1995/Blueprints/Vehicles/Kvartalas/BP_P95Car_E34_KA` ir jo paveldėto `BP_P95Car_E34_KV`. Patikrink `SurfA`, `TyreA`, `SubStepA`, `Vezes` ir `Purslai` ryšius redaktoriuje. Šių pavadinimų buvimas faile neparodo vykdymo tvarkos. Kiekvienam ratui naudok jo faktinį atramos tašką.
2. Palik `PM_KV_Purvas` pavadinimą. Molio dalį nuo 0 iki 1 nuskaityk iš tos pačios pasaulio erdvės kaukės, kuri valdo `Clay_Wet` maišymą su `Ground/Mud_Churn` arba `Ground/Mud_Pool`. Prireikus kaukę pridėk medžiagoje ir pateik tą patį svorį kontaktų sistemai. Naujos fizinės medžiagos šis rinkinys nesukuria.
3. **Jau pirmame žingsnyje** gavęs apkrautą kontaktą minkštame grunte įrašyk trumpą pado dydžio atspaudą. Pradinis padangos sąlyčio plotas gali būti apie 22 × 12 cm. U dengia visą 56 cm juostą su pakraščiais. Iš V paimk tik sąlyčio ilgiui proporcingą atkarpą, `0.12 / P` periodo, kai P matuojamas metrais. Jeigu ratui sustojus kontaktas nesikeičia, pakartotinai jo nespausk.
4. Judant rodyk tęsinį iki naujausio rato taško dar nesukaupus viso 5–8 cm žingsnio. Ilgesnes atkarpas išsaugok pasaulio koordinatėse. Laikiną galą pakeisk užbaigta atkarpa. Taip tarp rato ir provėžos nelieka tarpo, o tas pats plotas netamsėja kas kadrą.
5. V periodą P suderink su [padanga](Rubber.md) ir jos žymėmis. Nominalus ilgis 1,12 m. Išvažiuojant iš molio tęsk tą pačią protektoriaus fazę. Ties dangos riba padalyk intervalą ir iškart dėk pirmą pernešimo žymę. Sniege pirmiausia išspausk `Tracks/Snow_V` ar `Tracks/Snow_Block`, tada dėk atitinkamą `Clay_TransferSnow*` sluoksnį. Ant asfalto pridėk nuosėdą, išlaikydamas kelio geometriją.
6. Didėjant šoniniam slydimui pereik į `Clay_Drift` arba dangai skirtą pernešimo variantą su `_Drift`. Stipresnė briauna yra +U pusėje. Priešingai krypčiai atspindėk tik slydimo sluoksnio U ir pakeisk iškoduotos normalės X ženklą. Praradus atramą užbaik atkarpą ties paskutiniu galiojančiu tašku.

## Kuo molis skiriasi nuo purvo

Šlapias molis prie padangos limpa didesniais gabalais. Įspaudo dugnas glotnus, ties kraštu gruntas susisuka į vientisą klostę. Purve palik daugiau smulkių trupinių ir skystų purslų. Šiuos skirtumus perteikia atskiros aukščio, normalių ir šiurkštumo tekstūros. Sniege ribok įspaudą likusiu sluoksnio storiu, molyje pakartotinį spaudimą artink prie ribinio gylio.

Toliau pateikti pradiniai vizualinio derinimo dydžiai. Jie neturi keisti automobilio sukibimo ar vairavimo fizikos.

| Atstumas arba koeficientas | Rudas purvas | Klampus molis |
|---|---:|---:|
| Paėmimo atstumas | 0,65 m | 0,45 m |
| L sniege | 3,5 m | 5,0 m |
| L pliurzėje | 2,2 m | 3,2 m |
| L ant asfalto | 7,5 m | 10,0 m |
| Nuplovimo koeficientas k baloje | 3,0 s⁻¹ | 1,7 s⁻¹ |

- Kiekvienam ratui skaidyk esamą užterštumą M į rudo purvo ir molio dalis. Jų suma negali viršyti vieneto. Įvažiuojant į gruntą kiekvienos dalies atsargą artink prie vietinio dangos svorio formule `nauja = tikslas + (sena - tikslas) * exp(-ds / L)`. Čia L yra paėmimo atstumas, ds yra neneigiamas kontakto kelias metrais ir važiuojant pirmyn, ir atgal. Jei reikia, normalizuok dalis.
- Ant švarios dangos tikslas yra nulis. Naudok atitinkamą pernešimo L. Per tokį atstumą lieka apie 37 % pradinės atsargos. Pernešimo žymės dengiamumą daugink iš tos medžiagos atsargos. Padangai nusivalius paliktos žymės išlieka.
- Baloje kiekvienai daliai taikyk `likutis = sena * exp(-k * q * dt)`, kur q yra panirusi kontakto dalis nuo 0 iki 1, dt yra sekundės. Nuplauta dalis nuspalvina dumblą. Toliau laikyk atskirą vandens atsargą. Žr. [Balos](Puddles.md).
- Bato įspaudo geometrijai naudok [pėdsakų](Footprints.md) `Boot` arba `Runner` purvo kaukę. Pagal molio svorį grunto spalvą bei šiurkštumą imk iš `Clay_Wet`, įspaudo formą palik pagal atitinkamą kairį arba dešinį padą. Išėjus ant kitos dangos naudok to paties pado pernešimo kaukę su šilta molio spalva.
- `Clay_Clod` priskirk uždariems `Mud_01`–`Mud_04` tinklams atskirame medžiagos variante. Pasirink mažiau, bet didesnių ir sunkiau išmetamų gabalėlių. Pradėk nuo 1–4 cm dydžio, stipriai slystant pavieniai gali siekti 7 cm. Išsaugok sukimąsi, kritimą, šoninį greitį ir susidūrimą. Dalelių medžiaga turi judėti kartu su jų paviršiumi.
