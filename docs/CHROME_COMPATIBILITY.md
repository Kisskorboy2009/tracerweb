# Chrome-bővítmények kompatibilitása

A Tracer a Microsoft WebView2 beépített bővítménytámogatását használja. A webhelyeken
futó tartalomszkriptek és a tárolást használó egyszerű bővítmények működnek; az egész
böngészőt mélyen módosító bővítmények csak részben vagy egyáltalán nem.

## Korlátok

- A felugró panelből elérhetők a nyitott lapok (lekérdezés, üzenet, script futtatása,
  új lap); a háttérben futó rész `tabs` és `windows` hívásai hiányosak lehetnek.
- Az oldalpanelt (`sidePanel`) használó bővítmények panelje az oldal mellett nyílik meg, és
  a `tabs`, `windows` és `tabGroups` hívásaikat a Tracer szolgálja ki. Ehhez telepítéskor
  egy saját szkriptet tesz a bővítmény elé.
- A natív alkalmazásokkal való közvetlen kapcsolat (`nativeMessaging`) nem működik.
- Az `activeTab` engedélyt a WebView2 nem tudja megadni. Az ilyen bővítmény ezért minden
  webhelyhez kap hozzáférést; a Tracer ezt telepítés előtt kiírja.
- Chrome-témák nem támogatottak.

Telepítéskor a Tracer felsorolja, mihez kér hozzáférést a bővítmény. Ebből nem derül ki
minden használt funkció, ezért előfordulhat, hogy egy telepített bővítmény részben
működik.

A 0.4-es változatokban telepített bővítményeket a 0.5.0-ban újra hozzá kell adni.
