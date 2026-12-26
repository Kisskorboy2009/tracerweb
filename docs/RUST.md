# A Rust-változat

A Tracer Windows-alkalmazása és a szinkronszerver a `crates/` mappában Rust nyelven
készült. A weblapokat a Windows részeként frissülő **Microsoft WebView2** (Chromium)
jeleníti meg; minden más – ablakok, lapok, menük, szűrés, Tor, jelszótár, tárca,
szinkron, frissítés – Rust. A felületben nincs HTML, CSS vagy Node.js.

| Csomag                | Mi van benne                                                                  |
| --------------------- | ----------------------------------------------------------------------------- |
| `crates/tracer-core`  | Címek, szűrési szabályok, profil, szinkron-titkosítás, témák. Nem ablakfüggő. |
| `crates/tracer`       | A böngésző: ablak, felület (`src/ui`), weblapok (`src/engine.rs`).            |
| `crates/tracer-relay` | A szinkronszerver; csak titkosított adatot lát.                               |

## Hogyan működik

- Ablakonként egy DirectComposition-fa: alul a weblapok, felettük az átlátszó,
  `egui`-val rajzolt felület. Egy menü megnyitásához nem kell elrejteni a weblapot.
- A WebView2 visszahívásai csak eseményt tesznek egy sorba (`src/events.rs`), az
  `src/app.rs` egyenként dolgozza fel őket. A lassú munka külön szálon fut.
- A felület csak akkor rajzol, ha változik valami.

## Profil

Az adatok helye `%LOCALAPPDATA%\Tracer`. Az első indulás átveszi a korábbi,
`%APPDATA%\tracer-browser` alatti beállításokat, könyvjelzőket, előzményeket,
jelszavakat és tárcát; a régi mappát nem módosítja. A sütik nem vihetők át, ezért a
webhelyekre egyszer újra be kell jelentkezni.

## Fordítás

Kell hozzá a Rust (MSVC) és a Visual Studio Build Tools C++ része.

```powershell
cargo test --workspace
cargo run -p tracer -- --profile-dir=C:\Temp\tracer-proba
```

A `--profile-dir` külön profilt használ, így a sajátod érintetlen marad. További
kapcsolók: `--private` és `--background` (ablak nélkül, az óra mellett indul).

## Telepítő

```powershell
npm run vendor:tor
node scripts/package-rust.mjs
```

Az eredmény a `dist/Tracer-Setup-<verzió>-x64.exe` és a frissítéshez szükséges
fájlok. A verziószám a `Cargo.toml`-ból jön. A telepítő a korábbi, Electron-alapú
Tracer helyére települ, és a profilt nem törli. A `--tryout` kapcsoló egy külön,
„TracerTry” nevű próbatelepítőt készít, amely nem érinti a telepített böngészőt.

A `npm run release:prepare` a `package.json` verzióját várja el: kiadás előtt a két
verziószámnak egyeznie kell.

## Szinkronszerver

```powershell
$env:TRACER_SYNC_TOKEN = '<legalább 32 karakter>'
$env:TRACER_SYNC_DIR = 'C:\tracer-sync'
cargo run --release -p tracer-relay
```

Alapból csak a saját gépről érhető el, a 8787-es kapun (`TRACER_SYNC_PORT`).
Internetre csak HTTPS-t adó fordított proxy mögött tedd ki.
