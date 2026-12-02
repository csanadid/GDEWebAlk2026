# MeetingNotes HTML5 – Két megbeszélés összehasonlítása (W04)

Keretrendszer nélküli (Vanilla JS, HTML5, CSS3) böngészős kliens a MeetingNotesAPI szolgáltatáshoz, kiegészítve a **W04 – Két megbeszélés összehasonlítása** modullal.

## Főbb funkciók (W04)
- **Két megbeszélés párhuzamos lekérdezése (`Promise.all` / `Promise.allSettled`):** A bejelentkezett felhasználó saját megbeszélései közül két tetszőleges elem kiválasztható és egymás mellett megjeleníthető.
- **Átirat és összesítő összehasonlítása:** Egyetlen kattintással váltható, hogy a teljes hangátirat vagy a Qwen által generált összefoglaló kerüljön összevetésre.
- **Szószintű különbségkiemelés (`jsdiff`):** A különbségek vizuálisan elkülönülnek (törölt és hozzáadott részek jelölése), míg az azonos szövegeknél nincs hamis eltérés.
- **XSS-biztos DOM-építés:** A lekérdezett szövegek és különbségek kizárólag `document.createTextNode()` segítségével kerülnek a DOM-ba, így a szövegben előforduló HTML/JavaScript kódok ártalmatlan szövegként jelennek meg.
- **Hiányzó eredmények kezelése:** Feldolgozás alatt álló vagy hiányzó átirat/összesítő esetén a felület nem omlik össze, hanem tájékoztató üzenetet jelenít meg.

## Telepítés és indítás
1. Állítsd be a backend API elérési útját a `MeetingNotes_HTML5/js/config.js` fájlban (`apiBaseUrl`).
2. Indíts egy helyi statikus webszervert a `MeetingNotes_HTML5` mappából (pl. VS Code Live Server vagy `python -m http.server 5500`).
3. Nyisd meg a böngészőben a `http://localhost:5500` címet.

## Tesztjegyzőkönyv (W04)
| Teszteset | Bemenet / Lépések | Elvárt eredmény | Eredmény |
| :--- | :--- | :--- | :--- |
| **1. Két eltérő megbeszélés összevetése** | Két különböző tartalmú megbeszélés kiválasztása (`Teszt A` és `Teszt B`), átirat és összesítő nézetben is. | Párhuzamos lekérdezés, cím és dátum megjelenítése, eltérő szavak kiemelése. | **Megfelelt** |
| **2. Azonos szövegek összevetése** | Ugyanazon megbeszélés kiválasztása mindkét oldalon. | `0 eltérés` jelzés, hamis kiemelések nélkül. | **Megfelelt** |
| **3. XSS biztonsági teszt** | `<script>alert("XSS")</script> <b>Nem fut le</b>` tartalmú szöveg összehasonlítása. | A script nem fut le, a HTML tagek nem értelmeződnek, szövegként jelennek meg. | **Megfelelt** |
| **4. Hiányzó / folyamatban lévő adat** | Még feldolgozás alatt álló megbeszélés kiválasztása. | Kulturált státuszüzenet megjelenítése hiba vagy összeomlás nélkül. | **Megfelelt** |