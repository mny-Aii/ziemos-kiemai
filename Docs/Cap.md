# VaidasV2 kepurė

[Modelis](../Characters/Accessories/VaidasV2/SM_VaidasV2_Cap.obj) ir [medžiagų aprašas](../Characters/Accessories/VaidasV2/SM_VaidasV2_Cap.mtl) yra kataloge `Characters/Accessories/VaidasV2`. Originalus aksesuaras turi šešias audinio skiltis, lenktą dvipusį snapelį, pamušalą, iškilias siūles, ventiliacijos akutes, sagutę, galinį dirželį ir sagtį. Modelyje yra 21 606 trikampiai, UV0, viršūnių normalės ir šeši medžiagų lizdai. Galvos geometrija pateikta [atskirai](Sculpt.md).

## Importas ir padėtis

Importuok OBJ kaip vieną „Static Mesh“, išlaikyk medžiagų lizdus ir pateiktas normales. Vienas vienetas yra centimetras. Išorės matmenys X × Y × Z yra **17,86 × 28,03 × 13,39 cm**. Viršus yra +Z, snapelis nukreiptas į −Y. Po importo patikrink, ar ašys bei mastelis nepasikeitė. Aksesuarui išjunk atskirą koliziją.

1. Etaloninėje VaidasV2 pozoje modelio pradžią nustatyk galvos modelio komponento erdvėje ties **(0, −1,80, 173,55) cm**, be papildomo posūkio, vienetiniu masteliu. Šie skaičiai priklauso viso veikėjo koordinačių sistemai.
2. Prisegimo tašką kurk prie kaulo `head`, kurio tėvas yra `neck_01`. Santykinį poslinkį ir posūkį apskaičiuok iš ką tik sulygiuotos kepurės transformacijos galvos kaulo atžvilgiu. Tam tinka `CapComponentSpace.GetRelativeTransform(HeadComponentSpace)` etaloninėje pozoje. Komponento aukščio 173,55 cm prie paties kaulo nepridėk.
3. Neutraliame modelyje patikrinta, kad galvos bei kepurės trikampiai nesikerta. Veikiančioje scenoje dar patikrink ausis, plaukus, gobtuvą, kaklo palenkimą ir galvos pasukimą. Jei reikia, koreguok tik prisegimo tašką 1–2 mm žingsniais. Prieš rodydamas iš toli paruošk paprastesnį LOD su mažiau siūlių.

## Medžiagos ir siuvinys

`M_Cap_Navy` yra tamsiai mėlynas audinys, `M_Cap_Underside` – tamsesnis pamušalas, `M_Cap_Seams` – siūlės, `M_Cap_Edge` – šviesi snapelio juostelė, `M_Cap_Buckle` – metalinė sagtis. Audiniui pradėk nuo 0,74–0,86 šiurkštumo ir nulinio metališkumo.

`M_Cap_Embroidery` yra atskiras, prie priekio prigludęs maždaug **5 × 5 cm** paviršius. Jam priskirk [tigro siuvinį](../Textures/Faces/T_Faces_Tiger_Color.png). PNG importuok atskirai, UE medžiagoje naudok „Masked“, RGB perduok į `Base Color`, A į `Opacity Mask`, pradinis slenkstis 0,45. Įjunk sRGB, išlaikyk alfa kanalą ir abiem ašimis naudok `Clamp`. Šiai 1254 × 1254 tekstūrai parink „Stretch to Power of Two“. Žiūrint iš priekio ausys turi būti viršuje, smakras prie snapelio. Tokia kryptis patikrinta su OBJ UV. Jei importuotojas apvertė tekstūrą, pataisyk V tik siuvinio medžiagoje.
