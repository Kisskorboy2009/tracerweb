# Adatimport és mentett fiókok

Az átvétel a **Beállítások → Importálás** oldalon van. Minden lépés a gépen történik,
semmi nem kerül kiszolgálóra, és a másik böngésző fájljait a Tracer csak olvassa.

- **Minden átvétele** – megnyitja a másik böngésző összes nyitott ablakát és lapját (vagy
  ha az be van zárva, a legutóbbiakat), és átveszi a könyvjelzőket, az előzményeket és az
  ikonokat. A lapok sorrendje, rögzítése és csoportja megmarad. A privát ablakok nem
  jönnek át, a már nyitott ablakok nem nyílnak meg újra.
- **Átvétel** – ugyanez az ablakok megnyitása nélkül.

## Források

| Forrás                                       | Átvehető adatok                                     |
| -------------------------------------------- | --------------------------------------------------- |
| Chrome, Edge, Brave, Vivaldi, Opera, Firefox | Nyitott ablakok, könyvjelzők, előzmények, ikonok    |
| Könyvjelző-export HTML (bármely böngésző)    | Könyvjelzők                                         |
| Jelszó-export CSV (Chromium-alapú böngészők) | Mentett fiókok                                      |

A meglévő könyvjelzők és előzmények megmaradnak, az ismétlődések összevonódnak.
Az átvett ablakokban csak az elöl lévő lap tölt be, a többi akkor, amikor megnyitod.

## Mentett fiókok

A jelszavak a rendszer titkosításával (Windows alatt a felhasználóhoz kötött DPAPI)
kerülnek a lemezre. A **Mentett fiókok** panelen kérheted a bejelentkezési mezők
kitöltését – csak a fiókhoz tartozó HTTPS webhelyen, gombnyomásra –, másolhatod a
jelszót (30 másodpercig marad a vágólapon) vagy törölheted a fiókot.

Más böngésző sütijei, kétlépcsős kódjai és titkosított jelszóadatbázisa nem
importálható, ezért az első belépésnél a webhely további azonosítást kérhet. Az
exportált CSV-fájl titkosítatlan, import után érdemes törölni.
