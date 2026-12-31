# Padangos protektorius ir jo atspaudas

[Peržiūroje](../Preview/Rubber.jpg) abi eilutės rodo tą pačią fizinę 24 × 31,5 cm atkarpą. Iš kairės matyti guma, guma su grioveliuose likusiu šlapiu moliu ir atitinkami įspaudai sniege, purve bei molyje. Antroje skiltyje `Clay_Clod` medžiagą dengia gumos griovelių kaukė.

## Kur priskirti

Kataloge `Textures/Rubber` yra du rinkiniai po penkis 1024 × 4096 px žemėlapius. `Rubber_V` turi kryptinius blokus, `Rubber_Block` turi penkias skirtingų blokų juostas. Jų iškilimams naudojama ta pati protektoriaus geometrija kaip [provėžoms](Tracks.md). Žemėje spaudimas nukreiptas žemyn, o gumoje kontakto blokai iškilę. Ant grunto rašto kraštus natūraliai keičia vietinė medžiaga.

Patikrink tikrą E34 ratų tinklelių medžiagų lizdų priskyrimą ir UV. Išlaikyk esamas automobilio medžiagas. Sukurk atskirą protektoriaus medžiagos variantą. Jei ratlankis, padangos šonas ir protektorius dalijasi lizdą, raštą apribok paviršiaus kauke ir vietinėmis cilindrinėmis UV koordinatėmis. Nepakeisk ratlankio, padangos šonų ar kėbulo ir nekeisk fizikinio rato spindulio.

| Failo pabaiga | Paskirtis |
|---|---|
| `_BC.png` | Švarios gumos sRGB spalva. Trys kanalai be alfa |
| `_N.png` | Tiesinė „DirectX“ tangentinė normalė. „OpenGL“ konvencijai vieną kartą apversk žalią kanalą |
| `_ORM.png` | R aplinkos okliuzija, G šiurkštumas, B metališkumas. Tiesiniai duomenys |
| `_H.png` | 16 bitų tiesinis aukštis. Kai H yra 0–1, poslinkis centimetrais yra `(H - 0.5) * 2.4`. Aukščio skirtumas tarp pagrindinio griovelio ir bloko yra apie 8 mm |
| `_FX.png` | Tiesinis RGB. R yra blokų kontaktas su įpjovomis, G yra griovelių gebėjimas išlaikyti nuosėdas, B yra vandens plėvelės kaukė |

## UV ir rato pasisukimas

1. **U ribok, V kartok**. Visas plotis apima 24 cm, iš kurių apie 22 cm liečia kelią. V periodas apima 112 cm. Padangos centrui priskirk U = 0,5. To paties taško koordinatė 56 cm pločio provėžoje yra `U_track = 0.5 + (U_rubber - 0.5) * 24/56`.
2. `Rubber_V` turi 23 protektoriaus žingsnius per 112 cm, `Rubber_Block` turi 25. Naudok atitinkamą V arba Block grunto ir pernešimo raštą. Fizinį rato plotį keičiant, tiek padangos, tiek provėžos plotį daugink iš to paties koeficiento.
3. Išmatuok padangos apskritimo ilgį C metrais. Jei UV uždarymui reikia vientisos siūlės, pasirink sveiką pilnų tekstūros periodų skaičių `n = max(1, round(C / 1.12))`. Tada vienas periodas užima `L = C / n` metrų. Pavyzdžiui, kai C yra 2,10 m, du periodai duoda L = 1,05 m. Naudok tą patį L tiek ant rato, tiek jo paliekamam pėdsakui.
4. Vietines UV suk kartu su rato tinkleliu. Jei tinklelis jau sukasi, antro sukimosi tekstūroje nepridėk. Atramos taško V fazę imk iš rato kampo su tuo pačiu nuliniu poslinkiu. Riedant be praslydimo `ΔV = ds / L`, kur ds yra pasirašytas kelias metrais. Patikrink ženklą ties apatiniu bloku ir važiuojant atbulomis. Persivertus vienai UV ašiai keisk ir atitinkamą iškoduotos normalės komponentą.
5. Interpoliuok nepertraukiamą fazę iki pat tekstūros mėginio. Slystant atskirk kampo pokytį nuo rato nueito kelio. Didesnio praslydimo vietose pėdsaką palaipsniui keisk išteptu variantu. Sustojęs, vietoje besisukantis ratas gali kaupti vietinį įspaudą. Naujos ilgos juostos ten nekurk.

## Vanduo, molis ir purvas

Kiekvienam ratui naudok jo paties drėgmės ir užterštumo būseną. Laikyk jas vietinėje padangos erdvėje, kad prie gumos prilipęs molis suktųsi kartu su ratu.

- Griovelių užpildymą pradėk nuo `FX.g * molio_atsarga`. Molio spalvai ir faktūrai tinka [Clay_Clod](Clay.md). Rudam purvui tinka `Textures/Particles/Mud`. Maišyk ir šiurkštumą, užpildytuose grioveliuose švelnink gumos normalę bei okliuziją.
- Nuo bloko viršaus likučius nuvalyk greičiau, įdubose dalį išlaikyk. FX.r riboja kontaktą. Šlapiai gumai daugink FX.b iš ratui tenkančios drėgmės, mažink šiurkštumą ir lengvai patamsink gumą.
- Po balos nuplauk tik panirusią dalį. Pernešamą kiekį skaičiuok iš to paties rato atsargos, kuri matoma grioveliuose. Išdžiūvusi švari padanga nepalieka naujo rusvo pėdsako.
