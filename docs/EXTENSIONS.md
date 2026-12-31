# Bővítmények

A telepített bővítmények ikonja az eszköztáron van; rákattintva a paneljük az ikon alatt
nyílik meg, az oldalpanelt használóké pedig az oldal mellett. A bővítmények saját
billentyűi is működnek, ha a Tracer nem használja őket. A jobb gombos menüből el lehet rejteni őket az eszköztárról. A hozzáadás a
Beállítások → Bővítmények részben van. Bővítmények csak a normál profilban futnak; privát, Tor és Sandbox ablakban nem.

## Telepítés

- **A Tracer saját bővítményei** – két Manifest V3 bővítmény:
  - **Olvasáskomfort** – papírszínű vagy sötét olvasási nézet, nagyobb szöveg és
    sorköz. A felugró panelen kapcsolható be.
  - **Shorts Cleaner** – elrejti a YouTube Shorts ajánlásokat, és a Shorts címeket
    a normál lejátszóra irányíthatja.
- **Chrome Web Store** – a bővítmény áruházi linkjének beillesztésével.
- **Saját mappa** – egy kicsomagolt bővítmény, amely tartalmazza a `manifest.json`
  fájlt. A Tracer innen tölti be, ezért a mappa maradjon a helyén.

Telepítés előtt a Tracer felsorolja a kért engedélyeket és az elérhető webhelyeket;
jóváhagyás nélkül semmi nem települ.

## Kezelés

A Beállítások → Bővítmények részben a bővítmények be- és kikapcsolhatók, törölhetők. A már
nyitott lapokon a változás újratöltés után érvényesül.

Az áruházból telepített bővítmények új verzióját a Tracer indulás után és naponta kétszer
keresi, ha az automatikus frissítés be van kapcsolva; az új verzió a következő indításkor
lép életbe. Ha több engedélyt kér, mint a régi, nem települ magától.

## Ellenőrzések

Áruházi csomagnál a CRX3 aláírás, a Google áruházi igazolása és a bővítményazonosító
ellenőrzött; a sérült, túl nagy vagy tiltott fájlnevet tartalmazó csomag nem települ.

A Chrome bővítmény-API-k támogatásáról: [CHROME_COMPATIBILITY.md](CHROME_COMPATIBILITY.md).
