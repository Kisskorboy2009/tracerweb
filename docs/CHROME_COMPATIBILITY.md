# Chrome-bővítmények kompatibilitása

A Tracer a Microsoft WebView2 beépített bővítménytámogatását használja. A webhelyeken
futó tartalomszkriptek és a tárolást használó egyszerű bővítmények működnek; az egész
böngészőt mélyen módosító bővítmények csak részben vagy egyáltalán nem.

## Korlátok

- A bővítmény saját felülete (a felugró panel) külön lapon nyílik meg.
- A böngésző lapjait és ablakait kezelő API-kra (`tabs`, `windows`) épülő funkciók
  hiányosak lehetnek.
- Chrome-témák és a bővítmények automatikus frissítése nem támogatott.

Telepítéskor a Tracer felsorolja, mihez kér hozzáférést a bővítmény. Ebből nem derül ki
minden használt funkció, ezért előfordulhat, hogy egy telepített bővítmény részben
működik.

A 0.4-es változatokban telepített bővítményeket a 0.5.0-ban újra hozzá kell adni.
