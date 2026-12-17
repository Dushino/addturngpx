# Postup implementace

Každý cyklus: vyjasnění specifikace → implementace → test → oprava chyb →
potvrzení od uživatele → další cyklus.

| # | Feature | Stav |
|---|---|---|
| 0 | Vyjasnění cílů, založení poznámek | hotovo (2026-10-16) |
| 1 | Kostra aplikace: mapa OSM, responzivní layout, tmavý/světlý režim, PWA | hotovo, potvrzeno uživatelem (2026-10-16) |
| 2 | Načtení GPX (lokální soubor + URL), zobrazení trasy a waypointů | hotovo, potvrzeno uživatelem (2026-10-16) |
| 3 | Ikony typů odboček (mapa natočená podle příchozího směru + seznam), varování „mimo bod trasy“ | hotovo, potvrzeno uživatelem (2026-10-16) |
| 3b | Soulad se Suunto specifikací: typy case-insensitive, neznámý typ, více tras, název trasy na hodinkách | hotovo, potvrzeno uživatelem (2026-10-16) |
| 3c | D kruhové objezdy, E ikona pro každý bod zájmu, F waypointy z rtept/trkpt (jen zobrazení) | hotovo, potvrzeno uživatelem (2026-10-16) |
| 4 | Editace waypointů (přidat, přesunout po bodech trasy, upravit typ/název, smazat) | hotovo, potvrzeno uživatelem (2026-10-16) |
| 5 | Uložení GPX na lokální filesystém (přesné zachování formátu) | hotovo, potvrzeno uživatelem (2026-10-16) |
| 6 | Ovládání mapy: vložení bodu trasy na dlouhém úseku, jemnější zoom kolečkem, tlačítko Fit route | hotovo, potvrzeno uživatelem (2026-10-16) |
| 7 | Mapové podklady: přepínač OSM / OpenTopoMap / Esri World Imagery (satelit) | hotovo, potvrzeno uživatelem (2026-10-16); poznámka k podmínkám Esri vzata na vědomí |
| 7b | Typ nového bodu převzatý z editoru (bod zájmu) | potvrzeno „funguje dle zadání“ (2026-10-16); uživatel se k chování ještě vrátí |
| 8 | Automatické generování odboček (jen na křižovatkách z OSM, vč. rozcestí) | hotovo, potvrzeno uživatelem (2026-10-16) — ověřeno na trase Vracov |
| 9 | Udržování `suunto-rp:waypointIndices` (Suunto Routeplanner) v souladu s waypointy | hotovo (uživatel pokračuje dál, 2026-10-16) |
| 9b | Instalace PWA na Androidu (PNG ikony, manifest id) + tip ke sdílení; totéž v OK-Traineru | hotovo — obě aplikace nainstalované a funkční (2026-10-16) |
| 10 | Dotykové pero na tabletu | uzavřeno bez změn — pero funguje jako přesnější prst, což uživateli vyhovuje (2026-10-16) |
| 11 | README (EN/CZ) se snímky obrazovky | hotovo, potvrzeno uživatelem (2026-10-18) |
| 12a | Generate turns: robustnost (chyby Overpass, cache), testy v `tests/` | hotovo, potvrzeno uživatelem (2026-10-18) |
| 12b | Přidání bodu klikem na trasu (bez tlačítka Add), klik na bod = editace | hotovo, potvrzeno uživatelem (2026-10-18) |
| 12c | Generator: trvalé uložení dat o křižovatkách + automatické opakování | hotovo, první testy uživatele „výborné“ (2026-10-18); dlouhodobé ověření v běžném používání |
| 13 | Kategorie bodů zájmu (barvy) + seskupení ve výběru typu | hotovo, potvrzeno uživatelem (2026-10-18) |
| 14 | Dokončení: klikací logo (odkaz na GitHub), vzorek Praha na body trasy | hotovo, potvrzeno uživatelem (2026-10-18) |
| 15 | README: kapitola „Na hodinkách“ (foto navigace, nastavení, varování před opačným směrem) | rozpracováno — čeká na fotku nastavení |
| 16 | `<ele>` k novým wpt nepřidávat; waypointIndices bez instrukcí Routeplanneru | **nahrazeno cyklem 17** (rozhodnutí uživatele) |
| 17 | Výstup vždy ve formátu test51 (export z mobilní aplikace Suunto): převod při otevření | hotovo, potvrzeno uživatelem (2026-10-29) |
| 18 | Editace názvu trasy v panelu + návrh názvu souboru podle trasy | hotovo, potvrzeno uživatelem (2026-10-29) |
| 19 | Křižovatky z vektorových dlaždic (OpenFreeMap → OSMF Shortbread → Overpass) | hotovo, potvrzeno uživatelem („funguje výborně“, 2026-10-21) |
| 20 | Karta generátoru: „Turns generator“ jen otevře kartu, výpočet tlačítkem „Generate turns“ | hotovo, potvrzeno uživatelem (2026-10-21) |
| 21 | Kurzor myši podle toho, co udělá kliknutí | hotovo, potvrzeno uživatelem (2026-10-29) |
| 22 | Ikona: větší okraje (obsah zmenšený a vycentrovaný) | hotovo, potvrzeno uživatelem (2026-10-29) |
| 23 | Service worker maže jen vlastní cache (společný origin s OK Trainerem) | hotovo, potvrzeno uživatelem (2026-10-30) |
| 24 | Start bez signálu: soubory aplikace cache-first, nová verze přes lištu „New version available – Reload“ | hotovo, potvrzeno uživatelem (2026-10-30; lišta a aktualizace ověřeny, start bez signálu zatím nevyzkoušen) |
| 25 | Plánovač tras – jádro za `?planner=1`: klíč GraphHopper, New route, profil, přidání bodu, Undo, délka a převýšení | hotovo, potvrzeno uživatelem (2026-10-30) |
| 26 | Plánovač tras: tažení bodů a čáry, mazání bodu, Redo, „Finish“ → soubor test51, obnovení po reloadu | hotovo, potvrzeno uživatelem (2026-10-30) |
| 27 | Plánovač tras: dotyk (posun, mazání, vložení bodu), „Back to start“, lišta na 320 px, README, přepínač `?planner=1` odstraněn | hotovo, potvrzeno uživatelem (2026-10-30) |
| 28 | Odstranění tlačítka Share a kódu pro sdílení | hotovo, potvrzeno uživatelem (2026-10-31) |
| 29 | Výstup: `creator="AddTurn gpx 1.0"` a konce řádků (pokus s hodinkami) | hotovo, potvrzeno uživatelem včetně importu do aplikace Suunto (2026-10-31); chování na hodinkách zatím nenahlášeno |
| 30 | Generátor doplňuje Name; Fit route při plánování; poloha se dá skrýt | hotovo, potvrzeno uživatelem (2026-10-31) |
| 31 | Settings: drawer zprava s API klíčem a parametry generátoru | hotovo, potvrzeno uživatelem (2026-10-31) |
| 32 | Otevření GPX ze systému: Android přes Sdílet (`share_target`), počítač přes `file_handlers` | hotovo, Android (Sdílet) potvrzen uživatelem (2026-11-03), počítač (2026-12-17) |
| 33 | „Already installed“ u dvou aplikací: chyba Chrome 154–156, oprava README; **doplněno 2026-11-06:** rozhodla až oprava manifestu (absolutní `start_url` a `scope`, commit uživatele) | vyřešeno uživatelem (2026-11-06), instalace obou ověřena i na tabletu |
| 34 | Turns in advance: odbočky z generátoru X m před křižovatkou (Settings); opravy rozcestí, bariéry předstihu, U-turn na otočkách | hotovo, potvrzeno uživatelem (2026-11-05); na hodinkách T10 |
| 35 | Edit route: posun, smazání a vložení bodů trasy mimo plánovač (mezikrok k přeplánování) | hotovo, potvrzeno uživatelem (2026-11-05) |
| 36 | Edit route: hledání cesty (Follow roads, GraphHopper) při posunu, vložení a smazání bodu | hotovo, potvrzeno uživatelem (2026-11-05) |
| 37 | Zjednodušení: Generate turns jedním tlačítkem (Replace, hned zapsat), karta generátoru zrušena | hotovo, potvrzeno uživatelem (2026-11-05) |
| 38 | Zjednodušení editoru waypointu: bez Position on route (Previous / Next point, tip o tažení) | hotovo, potvrzeno uživatelem (2026-11-05) |
| 39 | Pokyny podle tvaru křižovatky, jedna funkce pro generátor i nápovědu v editoru, Minimum angle zrušeno | hotovo, potvrzeno uživatelem (2026-12-17) |
| 40 | Volba průchodu pro waypoint na místě, kudy trasa vede víckrát (dialog, Pass v editoru) | hotovo, potvrzeno uživatelem (2026-11-05) |
| 41 | Edit route: klik bod vybere (Remove / Delete), průchozí body (ručně upravené a z plánovače) | hotovo, potvrzeno uživatelem (2026-11-07) |
| 42 | Úhel odbočky z větví křižovatky na mapě místo z čáry trasy | hotovo, testy 220/220 na Linuxu (2026-11-10), oprava ověřena uživatelem |
| 43 | Úzké rozcestí: větve pod 10° sloučit jen u čar ležících přes sebe (5–30 m) | hotovo, potvrzeno uživatelem (2026-11-10) |
| 45 | Pokyn přímo na křižovatce, kterou trasa projíždí; směry větví v 5/10/20 m (největší úhel); oprava „T“ na okraji dlaždice | implementováno na PC bez Node.js, ověřeno v headless Chrome; sady na Linuxu upraveny (2026-11-14, 229/229); potvrzeno uživatelem (2026-12-17); vlastní testy pravidel doplněny 2026-12-17 |
| 44 | Výstup ve formátu Suunto Routeplanner podle vzoru od uživatele (nahrazuje test51) | implementováno na PC bez Node.js; testy uloženého formátu na Linuxu upraveny a doplněny (2026-11-14, 229/229); čeká na test uživatele (hodinky) |
| 46 | Fork / Bear sensitivity v Settings (Low / Normal / High = 40 / 60 / 75°), každou větev řídí nejvýš jedna citlivost | implementováno na PC bez Node.js, ověřeno v headless Chrome; sady na Linuxu procházejí (2026-11-14), vlastní test citlivosti chybí; zrušeno cyklem 65 |
| 47 | Výběr větve trasy v křižovatce podle směru trasy v 10 a 20 m (oprava Keep right → Keep left, Brno 2026-11-13) | hotovo, potvrzeno uživatelem (2026-11-13, i Okruh 12 km); sady na Linuxu procházejí (2026-11-14) |
| 48 | Výstup bez doprovodných „Waypoint N“ k odbočkám (Route waypoints jen body zájmu) | implementováno, ověřeno v headless Chrome; testy na Linuxu (2026-11-14); potvrzeno uživatelem (2026-12-17) |
| 49 | Volba Settings → Saved file: Crossroads hned za každou odbočkou (pokus pro pole vzdálenosti k POI) | implementováno, ověřeno v headless Chrome; čeká na test uživatele na hodinkách |
| 50 | Volba Settings → Saved file: Write waypointIndices (Begin, odbočky, body zájmu, End; vypnuto = bez sekce, výchozí) | implementováno, ověřeno v headless Chrome; test na Linuxu (2026-11-14); potvrzeno uživatelem (2026-12-17) |
| 51 | Klička: dvojice pokynů na opačné strany blíž než rozestup → oba (dá-li se splést), jinak žádný | implementováno, ověřeno v headless Chrome na 13 trasách; sady na Linuxu procházejí (2026-11-14), testy kliček doplněny 2026-11-20; potvrzeno uživatelem (2026-12-17) |
| 52 | Crossroads ke každé odbočce z generátoru s vlastním předstihem od křižovatky (Settings → Generate turns), pořadí v souboru podle trasy | implementováno, ověřeno v headless Chrome; testy na Linuxu (2026-11-14); čeká na test uživatele na hodinkách |
| – | Regresní testy na Linuxu po změnách z Windows (cykly 44–52): sady upraveny a doplněny | hotovo (2026-11-14), 229/229; čeká na potvrzení uživatele |
| 53 | Odlišení vygenerovaných Crossroads na mapě (menší, potlačené, pod ostatními; odznak na odbočce při 0 m), ruční úprava = uživatelův bod | implementováno (v78), testy 232/232; potvrzeno uživatelem (2026-12-17) |
| 54 | Crossroads podřízená odbočce: nebrání odbočkám; vygenerovaná se nevytvoří do 20 m za předchozím waypointem ani před ním | implementováno (v79), testy 236/236; potvrzeno uživatelem (2026-12-17) |
| 55 | Seznam waypointů: vzdálenost od startu, od předchozí odbočky, od předchozího waypointu (ne odbočky), výška | implementováno (v80), testy 237/237; potvrzeno uživatelem (2026-12-17) |
| 56 | Přichycení waypointů na trasu při otevření (do 20 m od čáry, Settings → Opening a file), Snap to the route na čáru (nový bod trasy), červené označení bodů mimo trasu | implementováno (v81), potvrzeno uživatelem (2026-12-17) |
| 57 | Kurzor přesýpací hodiny, když aplikace pracuje (wait při otevírání souboru, progress při čekání na síť) | hotovo, potvrzeno uživatelem (2026-11-14) |
| 58 | Přichycení trasy k cestám (Snap to roads): map matching po síti z dlaždic / Overpass, náhrada tvarem cest, nepřichycené části červeně; tlačítko + Settings (při otevření, max. 25 m) | hotovo, potvrzeno uživatelem (2026-11-14) |
| 59 | Přesýpací hodiny (wait) i při výpočtu Generate turns a Snap to roads | hotovo, potvrzeno uživatelem (2026-11-14) |
| 60 | Bez hlášky o převodu souboru při otevření (převod a *Modified* zůstávají) | hotovo, potvrzeno uživatelem (2026-11-14) |
| 61 | Víc waypointů na jednom místě: sbalená ikona s počtem, po kliknutí V / kruh panelů s číslem průchodu a ikonou | implementováno (v87); potvrzeno uživatelem (2026-12-17) |
| 62 | Settings → Debug turns: pod editorem waypointu na trase výřez s křižovatkami, jak je vidí generátor, úhly, rozhodující pravidlo a osud kandidáta v Generate turns; Copy report, Download SVG | hotovo, potvrzeno uživatelem (2026-11-17) |
| 63 | Druhý průchod křižovatkou u krátké odbočky tam a zpět (úseky trasy končí přímo v křižovatce): průchod končí, kde trasa opustí kruh 15 m | hotovo, potvrzeno uživatelem (2026-11-17, odbočka vznikne); uzavřeno uživatelem 2026-11-20 (test na hodinkách až jindy) |
| 64 | Měřítko mapy vlevo dole (metrické) | implementováno (v90), potvrzeno uživatelem (2026-12-17) |
| 65 | Pokyny podle 8 sektorů po 45° (pravidla uživatele), zmírnění hranic o 7,5°, zrušení Fork / Bear sensitivity; sektory v Debug turns; v92 úhel mediánem, v B/H rozcestí místo Bear / Turn | implementováno (v91, oprava v92), potvrzeno uživatelem (2026-12-17) |
| 66 | Odstraněno otevření z URL (tlačítko Open URL, dialog, `?url=`, `sourceUrl`) | implementováno, ověřeno v headless Chrome; potvrzeno uživatelem (2026-12-17) |
| 67 | Export FIT – kurz pro Garmin s odbočkami a body zájmu (tlačítko v panelu, Settings → sport a rychlost) | implementováno, ověřeno dekodérem FIT SDK; **potvrzeno uživatelem** – přes USB hodinky Garmin ukazují naše odbočky (ikona, vzdálenost); Garmin Connect je při importu zahazuje; celá trasa při běhu čeká |
| 68 | Verze v liště aktualizace („v96 → v97“) a dole v Settings | implementováno (v97), testy 298/298; verze v Settings potvrzena uživatelem, lišta se ověří při další aktualizaci |
| 69 | Reverse route – obrácení trasy, přegenerování odboček a Crossroads, „ reversed“ v názvu, Save do nového souboru | implementováno (v98), testy 306/306; **potvrzeno uživatelem** (2026-11-19) |
| 70 | Menu File / Route v horní liště místo tlačítek Open, New route a tlačítek v panelu souboru; Save zůstává v liště, Close v menu i křížek v panelu | implementováno (v99), testy 313/313; potvrzeno uživatelem (2026-12-17) |
| 72 | Kontrola jednoznačnosti pokynu (model vnímání: směry v 5 m proti příjezdu v 5 m): diagnostika v Debug turns (v104), nápravy – bez pokynu, je-li trasa nejméně zalomená a ostatní cesty aspoň 60° stranou; doplnit chybějící pokyn (v105) | implementováno (v105), testy 323/323; potvrzeno uživatelem (2026-12-17) |
| 71 | Křižovatka na souběžné cestě vedle trasy se nepočítá (uzel > 1 m od čáry, jeho větev se od trasy vzdaluje); rozcestí hned u otočky: průchod rozdělený vrcholem, U-turn i pokyn na křižovatce bez ohledu na rozestup | implementováno (v100), testy 318/318; doplněna otočka přímo v uzlu (v101), testy 321/321; šipka pokynu za otočkou (v102); Snap to roads bez přejetí a návratu (v103); potvrzeno uživatelem (2026-12-17) |
| 73 | Šipky ↓ / ↑ = další / předchozí odbočka; zámek pozice panelu po posunu uživatelem k editoru / Debug turns (v106) | potvrzeno uživatelem (šipky 2026-11-20, zámek panelu 2026-11-21) |
| 74 | U-turn na křižovatce jen zpět po téže cestě; otočka v uzlu po jiné cestě = Sharp (varianta B, v107) | potvrzeno uživatelem (2026-11-21) |
| 75 | Minimum spacing výchozí 0 m; jedno místo = 4 m (sloučení, zóna bodu zájmu), klička 15 m (v108) | implementováno, testy 340/340; dvojice 4,7 m řešena cyklem 76 (varianta C); potvrzeno uživatelem (2026-12-17) |
| 76 | Trasa vede po cestě, na které leží: větev z úhlu v 10/20 m dál než 3 m od trasy (5 m od uzlu) a jiná do 1 m → ta jiná (v109) | potvrzeno uživatelem (2026-12-17), testy 341/341 |
| 77 | Narrow fork angle v Settings (výchozí 25°): v sektoru A je rozcestím i jiná cesta vpřed do tohoto úhlu od trasy (v110) | potvrzeno uživatelem (2026-11-21) |
| 78 | Go to: souřadnice nebo km po trase (tlačítko na mapě, Ctrl+G), kroužek na místě, výběr waypointu do 5 m (v111) | potvrzeno uživatelem (2026-11-21) |
| 79 | Begin / End: ikony se symboly ▶ a vlaječka místo písmen S / F, záložní popisky Begin / End (v112) | potvrzeno uživatelem (2026-11-21) |
| 80 | Souřadnice každého waypointu v seznamu (6 desetinných míst, zápis jako pro Go to), README (v113) | potvrzeno uživatelem (2026-11-21) |
| 81 | Šipky ↓ / ↑ dojdou i na Begin a End (body zájmu a Crossroads dál přeskočí), v114 | potvrzeno uživatelem (2026-11-21) |
| 82 | Moje poloha: v ikoně se při zjišťování točí kolečko, při chybě červená přeškrtnutá ikona s důvodem, další klik zkusí znovu (v115) | potvrzeno uživatelem (2026-11-22) |
| 83 | Trasa prostřední mezi cestami po obou stranách a zároveň nejméně zalomená → žádný pokyn místo Bear (Route 2026-11-22 err1, Vracov 5km 4,53 km), v116 | potvrzeno uživatelem (2026-11-22), testy 355/355 |
| 84 | Otevření souboru FIT (kurz i aktivita z hodinek): rozpoznání podle obsahu, převod na GPX, typy bodů kurzu → typy Suunta, Save do nového GPX; Open, přetažení, Sdílet, Otevřít v programu (v117) | potvrzeno uživatelem (2026-11-23), testy 368/368 |
| 85 | Bez otevřené trasy rovnou plánovač (jen s klíčem GraphHopperu; po startu, Close, Discard route, uložení klíče), otevření souboru ho ukončí, dotaz na zahození až od dvou bodů; oprava pozdní události `close` dialogu potvrzení (v118) | potvrzeno uživatelem (2026-11-27), testy 378/378 |
| 86 | Begin a End ve skupině waypointů na jednom místě (okruh, Back to start), panely v barvě značky, jen výběr, ne tažení; sbalená ikona s malými ikonami všech waypointů místa rozmístěnými jako panely; oprava středu kolečka s počtem a středu rozbaleného V o 2 px (v119) | potvrzeno uživatelem (2026-11-27), testy 384/384 |
| 87 | Výškový profil pod mapou (na telefonu nad sbaleným panelem): vzdálenost po trase × výška bodů trasy, souhrn ↗ / ↘ / min / max, Route → Elevation profile a ✕ (zapamatované, výchozí zapnuto), bez výšky se neukáže; stoupání s prahem 3 m i v plánovači a Export FIT (v120) | potvrzeno uživatelem (2026-11-27), testy 404/404 |
| 88 | Výškový profil, krok 2: kurzor nad grafem (čára, bod, vzdálenost / výška / sklon) a zelená tečka na mapě, klik / klepnutí místo připíchne a posune mapu, zruší ho klik do mapy, Esc, úprava; dotyk tažením; vždy aspoň dva popisky výšky, dolní okraj o 2 px větší (v121) | potvrzeno uživatelem (2026-11-27), testy 414/414 |
| 89 | Výškový profil, krok 3: waypointy jako malé ikony na křivce (barvy z mapy, symbol nenatočený, bez vygenerovaných Crossroads a waypointů mimo trasu), vybraný větší s modrým kroužkem, klik vybere jako šipka; nové snímky README (v122) | potvrzeno uživatelem (2026-11-27), testy 422/422 |
| 90 | Výškový profil, krok 4: profil plánované trasy (výška z GraphHopperu, nalezené úseky, přerušení u čekajícího úseku), stoupání v kartě plánovače a v profilu jednou funkcí (souvislé úseky vcelku), mock GraphHopperu s výškou podle polohy; popisky výšky 16 px od začátku osy (překryv s ikonou Begin); mapa se při zobrazení profilu neposouvá; „1.00 km“ místo „1000 m“ (v123) | potvrzeno uživatelem (2026-11-27), testy 433/433 |
| 91 | Výškový profil, krok 5: plocha barevná podle strmosti s legendou, zvětšení úseku tažením myší / dvěma prsty s mapou na úsek (zpět tlačítkem nebo dvojklikem), myš nad trasou v mapě ukáže místo v profilu, výška pruhu tažením za hlavičku (zapamatovaná pro počítač a telefon); nové snímky README (v124) | potvrzeno uživatelem (2026-11-27), testy 444/444 |
| 92 | Zelená tečka na mapě (kurzor profilu) nad ikonami waypointů, pod jejich popisky (v125) | potvrzeno uživatelem (2026-11-27), testy 445/445 |
| 93 | Výškový profil: plynulá barva podle strmosti (modrá – modrozelená – zelená – žlutá – červená od 20 %) zprůměrovaná přes ±3 px grafu, bez legendy; nové snímky README (v126) | potvrzeno uživatelem (2026-11-28), testy 446/446 |
| 94 | Měřítko mapy nad atribucí, když se vedle ní nevejde (na telefonu po Generate turns nebo s OpenTopoMap zmizelo), v127 | potvrzeno uživatelem (2026-11-28), testy 448/448 |
| 95 | Mapa po spuštění tam, kde ji uživatel opustil: výškový profil obnovené trasy se při startu ukáže se zachovaným středem, posun pod 1 px (zaokrouhlení Leafletu) se neukládá (v128) | potvrzeno uživatelem (2026-12-17), testy 456/456 |
| 96 | README (EN i CZ): obecné GPX, FIT / Garmin a GPX pro Suunto jako tři rovnocenné druhy souborů, obecný Quick start, samostatné oddíly (jen dokumentace, v128) | nahrazeno cyklem 98 |
| 97 | Texty v aplikaci bez přednosti Suunta: popis v manifestu, název trasy, varování u waypointů mimo trasu i pro Export FIT; nové snímky README (v129) | nahrazeno cyklem 98, testy 457/457 |
| 98 | README a texty aplikace: rozlišené obecné GPX, GPX upravené pro Suunto a FIT; Suunto jen tam, kde je nutné (v130) | potvrzeno uživatelem (2026-12-17), testy 457/457 |
| 99 | Cesta, po které trasa vede, podle polohy i tehdy, když směr v 10 / 20 m neodpovídá žádné (falešné Keep right at fork, Route 2026-12-17, 38 m); testy pravidel cyklu 45 (v131) | potvrzeno uživatelem (2026-12-17), testy 465/465 |

## Deník
### Cyklus 0 (2026-10-16)
- Prostudován OK-Trainer jako vzor (jeden index.html, PWA, prefers-color-scheme).
- Rozhodnutí uživatele: editují se waypointy; import URL přímo + záloha; UI anglicky; poznámky v `docs/dev/`.

### Cyklus 1 (2026-10-16)
- Specifikace: název „AddTurn GPX“; mapa vždy ve světlém provedení, tmavý režim jen pro GUI.
- Soubory: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `vendor/leaflet/` (Leaflet 1.9.4 z npm, ověřen sha512 integrity hash).
- Desktop: horní lišta + boční panel (skrývatelný, stav v localStorage). Mobil (≤760 px nebo dotyk s výškou ≤500 px): ikonová tlačítka 44 px, vysouvací spodní panel.
- Mapa: OSM dlaždice, atribuce, tlačítko „moje poloha“, pamatuje si pozici/zoom (localStorage `addturngpx.view`).
- Service worker cachuje jen soubory aplikace (stejný origin), ne mapové dlaždice.
- Test: headless Chrome přes CDP (desktop/mobil × světlý/tmavý, rozbalený panel, skrytý panel, telefon na šířku, tablet) — bez chyb v konzoli, dlaždice načteny, žádný horizontální scroll.
- Opraveno: úchyt spodního panelu přes celou šířku, těsná výška sbalené hlavičky.
- Chyba od uživatele: v Chrome přes `file://` vrací OSM dlaždice 403 „Access blocked“ — prohlížeč u file:// neposílá Referer, který OSM tile policy vyžaduje. Nelze obejít z aplikace. Řešení: u file:// trvalá hláška s návodem (lokální http server); u tile layer explicitně `referrerPolicy: strict-origin-when-cross-origin`. Přes http(s) (localhost, GitHub Pages) funguje.
- Uživatel otestoval v Chrome na desktopu, vše OK. Dále bude testovat přes GitHub Pages.

### Cyklus 2 (2026-10-16)
- Specifikace: `?url=` ano; relace v IndexedDB ano; šipky směru + značky start/cíl; vzorky v `samples/`.
- Během cyklu upřesněno uživatelem: hlavní cíl = Suunto GPX (sdílený odkaz na api.sports-tracker.com); formát souboru zachovat naprosto přesně, editovat jen wpt; začátek/konec zobrazit, needitovat.
- Implementováno: Open (File System Access API / input), drag & drop, Open URL dialog s chybovými hláškami a „Open local file instead“, `?url=`, převod github blob → raw, parsování GPX 1.0/1.1, kreslení trk/rte, šipky směru, S/F, seznam waypointů s výběrem (mapa ↔ seznam), info o souboru, zavření souboru, relace v IndexedDB.
- Test (headless Chrome, `scratchpad/test/scenario.mjs` + `cycle2.json`, `cycle2b.json`): 28 kroků — všechny vzorky, chybné soubory, 404, CORS blokace, neplatná URL, skutečný Suunto odkaz, `?url=` OK i chyba, obnovení relace, mobil (sheet, výběr sbalí sheet), zavření souboru. Bajtová shoda `gpx.text` se souborem po načtení i po obnovení relace, BOM zachován.
- Opraveno: overlay „Drop“ viditelný stále (`display:flex` přebíjel `hidden` → globální `[hidden]{display:none!important}`); u Begin/End duplicitní typ v seznamu; vybraný Begin ukazoval „F“.
- Uživatel otestoval import (GitHub Pages) — OK. `Waypoint1` je jeho testovací bod (použít pro test mazání).
- Chyba od uživatele: po výběru ze seznamu zůstal otevřený popisek předchozího (blízkého) bodu a překryl nový. Opraveno: při změně výběru `closeTooltip()` předchozího, vybraný marker `zIndexOffset 3000`. Cache v4.
- Uživatel potvrdil: popisky při přepínání aktivního waypointu OK (GitHub Pages).

### Cyklus 3 (2026-10-16)
- Specifikace: šipka v oranžovém kroužku natočená podle příjezdu; v seznamu nenatočená; varování u wpt mimo bod trasy (Suunto ho ignoruje). Typy dle tabulky od uživatele (DESIGN.md).
- Implementováno: `TURN_TYPES` (10 typů, levé = zrcadlené pravé SVG), obecná ikona pro bod bez typu / neznámý typ („Waypoint“), čitelné názvy typů (Bear right…), natočení podle příchozího úseku (index vrcholů podle souřadnic; u více výskytů — trasa tam a zpět — první výskyt za předchozím wpt), fallback nejbližší úsek; varování se vzdáleností k nejbližšímu bodu trasy (šedá značka s červeným čárkovaným okrajem); soubor bez trasy → upozornění v info o souboru; číslování jen editovatelných bodů.
- Nový vzorek `samples/all-turn-types.gpx` (Suunto styl, geometrie odpovídá typům, bod bez typu „Water“, bod „Off route“).
- Test: `cycle3.json` + regrese (`cycle2`, `cycle2b`, `tooltip`) — natočení všech typů odpovídá příjezdu, varování jen u „Off route“ (a u syntetických vzorků, které na trase neleží), bajtová shoda zachována.
- Opraveno během testu: bod za U-turn bral směr z dřívějšího průjezdu stejným bodem.

### Analýza Suunto specifikace + cyklus 3b (2026-10-16)
- Analýza https://apizone.suunto.com/route-description → DESIGN.md („Suunto specifikace – analýza“): 78 typů, pravidla vzniku waypointů, více trk/rte = více tras, priorita názvu trasy, credentials nejsou potřeba.
- Rozhodnutí uživatele: hned B+C+G+H; F (wpt z rtept/trkpt) jen zobrazit — později; E ikona pro každý typ bodu zájmu — později; D kruhové objezdy — později.
- Implementováno: `SUUNTO_TYPES` + `canonType` (case-insensitive), neznámý typ → „Waypoint“ + upozornění, „Name on watch“, upozornění na více tras, body zájmu se nenatáčí. Cache v6.
- Vzorek `samples/suunto-spec-cases.gpx` (malá písmena, neznámý typ, POI, jen name, jen type, 2× rte s name/desc).
- Test `cycle3b.json` + regrese (cycle2, cycle2b, cycle3, tooltip) bez chyb.

### Cyklus 3c (2026-10-16)
- Uživatel potvrdil 3b, chce dokončit D/E/F před editací.
- D: 6 typů kruhových objezdů (`Roundabout_exit_{1..5,n}_turn`) — kruh + příjezd (natáčí se), číslo výjezdu nenatočené.
- E: `POI_TYPES` — 60 typů (vč. Waypoint) s ikonou; Tabler Icons 3.19.0 (MIT, ověřen sha512) + 5 vlastních SVG; kategorie poi/danger/generic → barva značky.
- F: waypointy z rtept/trkpt s name/type — zobrazeny jen pro čtení, natočené podle příjezdu, Begin/End z bodů trasy → S/F (bez zdvojení).
- Vzorky: `samples/roundabouts-and-pois.gpx`, `samples/route-point-waypoints.gpx`.
- Test `cycle3c.json` (list všech 78 typů, objezdy, POI, body z trasy, mobil tmavý) + plná regrese — bez chyb. Upraveno: větší kruh objezdu, aby číslo bylo čitelné.
- Dotaz uživatele: „Separate wpt“ byl v seznamu před „Begin“ — nebyl to záměr (seznam = nejdřív wpt, pak body z trasy). Opraveno: seznam řazen podle polohy podél trasy (`routePos`: pořadí čáry + pořadí bodu, u bodu mimo trasu místo na nejbližším úseku), Begin vždy první, End poslední, při shodě/bez trasy pořadí v souboru. Kliknutí na značku přes `indexOf(item)`. Cache v8.
- Pozn.: bod mimo trasu vedle úseku, kudy trasa vede tam i zpět, se zařadí k prvnímu průjezdu (nejednoznačné).

### Cyklus 4 – specifikace (2026-10-16)
- Umístění jen na existující body trasy (přichycení, souřadnice textově zkopírované); trasa se nemění.
- Návrh typu podle úhlu trasy v bodě (≤15° rovně, ≤45° mírně, ≤135° odbočka, ≤170° ostře, jinak U-turn; směr ±), vždy jde změnit.
- Undo/Redo vícekrokové (Ctrl+Z / Ctrl+Y), historie jen v paměti.
- Editor: typ (výběr s ikonami: odbočky + objezdy, body zájmu) + název; existující desc a ostatní obsah zůstanou.
- Přidat (režim přidávání, klepnutí na trasu), přesun ◀/▶ po bodech trasy + tažení na desktopu (přichytí se), smazat s potvrzením; `<ele>` z bodu trasy.
- Všechny změny přímo v původním textu (jen dotčené úseky `<wpt>`); nový wpt ve stylu sousedů, pořadí wpt v souboru = pořadí na trase.
- Značka „Modified“, potvrzení před zavřením / otevřením jiného souboru. Relace ukládá upravený text (beforeunload netřeba — práce přežije reload).

### Cyklus 4 – implementace (2026-10-16)
- Textové úpravy otestovány nejdřív samostatně v Node (scratchpad/tt/run.js) na Suunto, víceřádkovém, bez-wpt a self-closing souboru + BOM; všechny výstupy well-formed.
- UI: tlačítka Add / Undo / Redo v liště; editor v panelu (typ – mřížka ikon: odbočky+objezdy, rozbalovací body zájmu; název; ◀/▶ po bodech trasy nebo „Snap to nearest route point“ u bodu mimo trasu; Delete s potvrzením); režim přidávání s lištou a tečkami bodů trasy; tažení na desktopu; „Modified“; potvrzovací dialog před zavřením / otevřením jiného souboru (i při startu s `?url=` a neuloženou relací).
- Test `cycle4.json` (17 kroků) + plná regrese: změna typu/názvu mění jen obsah elementu, Undo vrátí bajtově přesný originál (dirty=false), Ctrl+Y, ◀/▶ s přeřazením, přidání s návrhem typu, klik mimo trasu → hláška, smazání, relace po reloadu (Modified), potvrzovací dialog, přichycení cizího bodu (víceřádkový formát), tažení, mobil.
- Opraveno během testu: přesun za jiný wpt posouval zalomení řádků → „sloty“; headless nehlásí `pointer: fine` → tažení povoleno pro `not coarse`; zkrácená lišta přidávání na mobilu. Cache v9.

### Cyklus 5 – specifikace (2026-10-16)
- Ukládá se přesně text v paměti (UTF-8; BOM, konce řádků, deklarace beze změny). Po uložení zmizí „Modified“.
- Chrome/Edge desktop: Save přepíše původní soubor (File System Access, oprávnění jednou), Save as… = systémový dialog; soubor z URL → Save = Save as. Ostatní prohlížeče / mobil: stažení. Ctrl+S / Ctrl+Shift+S.
- Mobil: navíc „Share…“ (Web Share API se souborem), jen kde to prohlížeč umí (Chrome Android .gpx nejspíš nepovolí — ověřit v praxi).
- Název souboru stejný jako původní.
- Soubory s jiným kódováním než UTF-8: načíst ve svém kódování, při uložení převést na UTF-8 + upravit deklaraci (s upozorněním).

### Cyklus 5 – implementace (2026-10-16)
- `saveGpx`: Save = přepsat přes uložený file handle (oprávnění `readwrite` dle potřeby), jinak `showSaveFilePicker`, jinak stažení (`<a download>`). Save as… a Share… v info o souboru (Share jen když `navigator.canShare` soubor přijme). Ctrl+S / Ctrl+Shift+S (i při psaní v poli). Po uložení `cleanText` = uložený text → „Modified“ zmizí, Undo funguje dál.
- Kódování: `decodeText` čte podle deklarace (např. windows-1250), `textForSave` převede na UTF-8 a upraví jen deklaraci; upozornění v panelu a v hlášce.
- Vzorek `samples/windows-1250.gpx`.
- Test `cycle5.json` (mock `showSaveFilePicker`/handle + skutečné stažení přes CDP `Page.setDownloadBehavior`): uložení beze změn = bajtově stejné (i stažený soubor, `cmp`), Ctrl+S po úpravě přepíše přes handle a změní jen typ, Undo po uložení → Modified, Save as, windows-1250 → UTF-8 s češtinou, BOM zachován, zrušení dialogu bez chyby, mobil. Plná regrese bez chyb. Cache v10.
- Opraveno: hláška o převodu kódování ukazovala „UTF-8 to UTF-8“.
- Během cyklu nahlášeno uživatelem (TODO): přidání wpt na dlouhém úseku bez bodů; satelitní mapa.
- **Reálný test uživatele (test51.gpx):** upravený soubor naimportován do Suunto, hodinky trasu načetly, navigovaly a ukazovaly vzdálenost k dalšímu POI (= navigační instrukci). Pravidlo shodných souřadnic wpt/rtept potvrzeno v praxi.

### Cyklus 6 – specifikace (2026-10-16)
- Uživatel potvrdil výklad A: waypoint kdekoli na čáře trasy; kde v místě není bod trasy, vloží se nový bod přímo na čáru (tvar trasy beze změny). Odmítnuté výklady: B (bod mimo čáru), C (vždy nový bod jako Suunto).
- Detaily (navrženo Claudem, bez námitek): přichycení k existujícímu bodu do 12 px, jinak vložení; souřadnice/ele/time interpolované; styl od souseda; bez name/type; vložený bod po smazání wpt zůstává; ◀/▶ jen existující body; totéž při tažení.
- Dále: jemnější zoom kolečkem, tlačítko Fit route (ikona ⤢, „Show the whole route“) pod zoomem.

### Cyklus 6 – implementace (2026-10-16)
- Textové funkce `locateLinePoints`, `insertPointText`, `buildPointXml` (styl souseda vč. `" />"`), nejdřív otestované v Node (scratchpad/tt/run2.js): Suunto jednořádkový i podivně zalomený, track s time, self-closing trkpt, styl ze specifikace.
- `trackLines` nesou `kind`/`parent`/`idxs` (místo v souboru). `routeTargetAt`: bod do 12 px → existující; jinak do 40 px od čáry → nový bod na úseku (u konce úseku do 12 px → existující bod). `pointOnSegment`: poloha na čáře (Mercator), min. 6 desetinných míst, interpolace ele a u trkpt time. Nový bod uprostřed úseku → výchozí typ Waypoint. Totéž při tažení.
- Zoom: `zoomSnap 0.25`, `wheelPxPerZoomLevel 180` → kolečko po ½ úrovně, tlačítka +/− po 1. Ovládací prvek Fit route (⤢) pod „moje poloha“, neaktivní bez souboru; `fitRoute()` sdílí výřez s načtením.
- Test `cycle6.json` (10 kroků) + regrese: vložení uprostřed 225 px dlouhého úseku, Undo bajtově přesné, u bodu/konce úseku bez vložení, daleko → nová hláška, tažení na úsek, track s interpolovaným ele/time bez extensions, kolečko 0,5, Fit route. Cache v11.
- Pozn.: test BOM v cycle5.json potřebuje dočasný `samples/_bom-test.gpx` (po testu mazán) → bez něj 404.

### Cyklus 7 – specifikace (2026-10-16)
- Průzkum poskytovatelů (DESIGN.md „Mapové podklady“). Rozhodnutí uživatele: přepínač podkladů OSM (výchozí) + **OpenTopoMap** + **Esri World Imagery**; bez hybridní vrstvy; ČÚZK a Mapy.com ne → správa credentials není potřeba.
- Implementováno: `BASE_LAYERS` (OSM, OpenTopoMap {s} a–c maxNativeZoom 17 → zoom do 19 zvětšením, Esri World Imagery), `L.control.layers` vpravo nahoře, volba v localStorage. Cache v12.
- Test `cycle7.json`: přepínač, dlaždice Esri + atribuce, zapamatování po reloadu, OpenTopoMap na z19 bez chyb, mobil tmavý režim; regrese cycle2/2b/3c/4/6 bez chyb.

### Cyklus 7b – typ nového bodu z editoru (2026-10-16)
- Uživatel potvrdil výklad; implementováno samostatně kvůli jasnému commitu.
- Je-li vybraný editovatelný waypoint s typem bodu zájmu (POI_TYPES vč. Waypoint), nový bod dostane tento typ (`presetAddType`); typy odboček se nepřebírají (návrh podle úhlu). Lišta přidávání ukazuje typ („Tap the route to add a waypoint: Water point“), na mobilu zkrácená se třemi tečkami.
- Test `preset.json`: POI převzat i proti návrhu Left_turn, řetězení stejného typu, vybraná odbočka → návrh, bez výběru → návrh, mobil bez překryvu i s „Marine reserve“; regrese cycle4/6/2b. Cache v13.

### Cyklus 8 – specifikace (2026-10-16)
- Tlačítko „Generate turns…“ (v info o souboru) → karta v panelu s nastavením a **náhledem** na mapě (poloprůhledné značky, počet) → Apply. Jeden krok Undo.
- Režimy: **Add missing** (výchozí; doplní jen tam, kde v okolí není žádný waypoint) a **Replace all turns** (smaže odbočky typů, které generátor umí — Left/Right/Slight/Sharp/U-turn — a vypočítá nové; rozcestí, objezdy, rovně, body zájmu a Begin/End zůstanou — návrh Clauda, předložen uživateli).
- Výchozí min. úhel **20°**, min. rozestup **15 m** (rozhodnutí uživatele; v kartě jdou změnit, pamatují se).
- Úhel měřen na vzdálenost (okno = rozestup) před a za bodem; jedna zatáčka = jeden bod (z kandidátů v rozestupu podél trasy vítězí největší úhel); ochranná zóna = rozestup kolem všech zachovaných waypointů (i Begin/End, body z trasy) a začátku/konce čáry. Typ podle úhlu (≤45° mírně, ≤135° odbočka, ≤170° ostře, jinak U-turn). Rozcestí/objezdy/rovně se negenerují (z geometrie nelze poznat). Waypointy jen na existující body trasy, bez názvu.
- **Upřesnění uživatele během implementace:** instrukce mají smysl jen na křižovatkách — v zatáčce bez křižovatky negenerovat. Ověřeno: Overpass API (OSM) povoluje CORS, na test49 našel 1 křižovatku přesně v místě „Sharp right“. Rozhodnutí: **Overpass** (souřadnice trasy se posílají na overpass-api.de), větve = **všechny cesty vč. pěšin a stezek** (bez proposed/construction/abandoned…), navíc **rozcestí (fork)**, „rovně“ ne.

### Cyklus 8 – implementace (2026-10-16)
- Karta „Generate turns“ (tlačítko v info o souboru): režim Add missing / Replace all turns, min. úhel (výchozí 20°), min. rozestup (15 m), náhled na mapě, Apply = jeden krok Undo. Nastavení v localStorage `addturngpx.generator`.
- Křižovatky: Overpass `way(around:30, zjednodušená trasa (DP 5 m))[highway]; out geom;` → uzly s ≥ 3 sousedy; cache podle tvaru trasy; časový limit 90 s; srozumitelné chyby (síť, 429, HTTP, timeout).
- Detekce: nejbližší bod trasy ke křižovatce (≤ rozestup); úhel na okno = rozestup; rozcestí = právě 2 větve před jezdcem do ±60° (priorita, i při malém úhlu); jinak odbočka při |úhel| ≥ min. úhel; dedup podél trasy + ochranné zóny. Replace maže i fork typy (generátor je umí); objezdy, rovně, POI, Begin/End zůstávají.
- Test na „Vracov 5km.gpx“ (uživatel: problematické křižovatky, kde selhal Garmin i Suunto): 40 křižovatek, 8 pokynů (3× rozcestí s úhlem trasy 0–6°, 5 odboček); zatáčky −35°/+20° 300/200 m od křižovatky správně vynechány; průjezdy rovně bez pokynu. Apply: wpt přesně na rtept, pořadí trasy, `<rte>` i komentáře beze změny; opakované Add missing → 0; Replace 8/8; 2× Undo bajtově přesné; mobil. Regrese cycle4/6/preset/2b.
- Zjištění: Overpass blokuje HeadlessChrome (502) a curl (406) — běžný prohlížeč OK; test runner nastavuje běžný User-Agent. Hlavní server bývá pomalý (26–34 s); alternativní instance (private.coffee, kumi) z prohlížeče nefungují.
- Cache v15.

### Cyklus 9 – specifikace (2026-10-16)
- Pořadí dalších kroků dle uživatele: 1) waypointIndices, 2) pero na tabletu, 3) README.
- Ověřeno na „Vracov 5km.gpx“: `waypointIndices` = 0-based indexy rtept, na kterých leží wpt (Begin=0, End=36 ze 37 bodů).
- Řešení: po každé úpravě (commitEdit) seznam přepočítat z `<wpt>` ležících na bodech daného `<rte>` (shoda souřadnic, u opakovaných poloh výskyt v pořadí trasy), seřadit vzestupně, změnit jen text elementu a jen při rozdílu. Jen u souborů, které rozšíření mají; nic se nepřidává. Body z trasy (rtept s name/type) se nezapočítávají.
- Implementováno: `syncSuuntoIndices(text)` volané v `commitEdit` (všechny úpravy vč. generátoru a vložení bodu trasy). Cache v16.
- Test `cycle9.json` na Vracov: načtení beze změny (0,36); vložení POI na dlouhém úseku → 0,3,37; přidání na bod → 0,3,11,37; smazání POI → 0,11,37; 3× Undo bajtově přesné; mimo indexy a wpt se text nezmění; soubor bez rozšíření beze změny. Generátor ověřen s podstrčenými křižovatkami (Overpass měl výpadek, neodpovídal ani /api/status) → 0,14,16,21,36. Regrese bez chyb (cycle5 404 = známý chybějící dočasný BOM soubor).

### Cyklus 9b – instalace a sdílení (2026-10-16)
- Hlášení uživatele: Share nešlo ověřit; instalace na Androidu hlásí „This app is already installed“, i když není. Ověřeno: identifikátor z OK-Trainer převzatý není (start_url se liší). Pravděpodobná příčina: jen SVG ikony (WebAPK potřebuje PNG; OK Trainer Editor s PNG se instaluje) a/nebo zaseknutý stav dřívější instalace.
- Share: Chrome Android nepovoluje Web Share pro .gpx → tlačítko se nezobrazí (nezávisí na instalaci).
- Implementováno: `icons/icon-192.png`, `icon-512.png`, `icon-maskable-512.png` (obsah v bezpečné zóně 80 %), `apple-touch-icon.png` (z icon.svg přes Inkscape); manifest: `"id": "/addturngpx/"`, description, lang, PNG ikony + SVG; apple-touch-icon PNG; SW cachuje ikony (v17). Na dotykových zařízeních bez sdílení .gpx tip „Save the file, then open it from Downloads in the Suunto app“.
- Test: CDP `Page.getAppManifest` bez chyb, `Page.getInstallabilityErrors` prázdné, appId `…/addturngpx/`; tip jen na mobilu.
- Uživatel může zkontrolovat `chrome://webapks` a Nastavení → Aplikace.
- Výsledek u uživatele (Android): ani po 9b instalace nešla („already installed“, „Could not open app“); `chrome://webapks` AddTurn GPX neobsahoval. **Po odinstalaci OK-Trainer šla AddTurn GPX nainstalovat** → konflikt dvou PWA na stejném originu dushino.github.io (OK-Trainer manifest nemá `id`, rozsah vždy `./`). Doporučeno: nainstalovat AddTurn, pak znovu OK-Trainer a ověřit obě; případně doplnit `id` + PNG ikony i do OK-Traineru (jiný repozitář — jen se souhlasem uživatele).
- `chrome://webapks` po instalaci AddTurn (uživatel): Scope `https://dushino.github.io/addturngpx/`, Manifest Id `…/addturngpx/` — rozsah správný. Po instalaci AddTurn naopak nejde nainstalovat OK-Trainer („already installed“) → konflikt oboustranný.
- Hypotéza: manifest jen se SVG ikonami → Chrome nevytvoří WebAPK, „instaluje“ náhradně a takové instalace se na stejném originu blokují. AddTurn po 9b = řádný WebAPK.
- **Se souhlasem uživatele upraven i repozitář OK-Trainer** (necommitováno, commit/push dělá uživatel): `icons/` (192, 512, maskable 512, apple-touch 180 z jeho icon.svg), manifest `"id": "/OK-Trainer/"` + PNG ikony, apple-touch-icon PNG, sw.js ikony + `ok-trainer-v5`. CDP: bez chyb manifestu i instalovatelnosti. Čeká na ověření na Androidu (instalace OK-Traineru vedle AddTurn).
- **Vyřešení (uživatel):** problém s instalací byl zaseknutý stav Chrome v telefonu — pomohlo „Delete browsing data“; nyní jsou AddTurn GPX i OK-Trainer nainstalované a fungují. Můj mezitímní závěr „Chrome dovolí jen jednu PWA na origin“ byl **mylný**. Oprava ikon/id v obou aplikacích zůstává (je správná sama o sobě). Do README: při „This app is already installed“ / „Could not open app“ pomůže vymazat data prohlížení.

### Cyklus 10 – dotykové pero (2026-10-16)
- Specifikace (uživatel): Android tablet + aktivní pero (ne Samsung), používá nainstalovanou aplikaci. Pero: **tažení značek** (prst dál posouvá mapu) + **popisek při najetí perem**.
- Řešení: Pointer Events `pointerType` — v capture fázi `pointerdown` na mapě: pero/myš → tažení editovatelných značek povolit, prst → zakázat (Leaflet začíná tažení až na následném mousedown/touchstart). Najetí perem (`pointerover` s pointerType pen) otevře popisek značky. Nápověda k tažení v editoru i po prvním použití pera.
- **Zrušeno uživatelem během testu:** pero se chová jako přesnější klepnutí prstem, přesně podle očekávání → žádné zvláštní chování pera. Rozpracovaná implementace (tažení perem, popisek při najetí) byla ručně vrácena; index.html a sw.js jsou shodné s posledním commitem (cache zůstává v17).

### Cyklus 11 – README (2026-10-16)
- Osnova schválena (14 kapitol, CZ tyká jako OK-Trainer), se snímky, sdílený odkaz Suunto popsán obecně (bez neověřených názvů tlačítek).
- `README.md` (EN) a `README-CZ.md`; snímky `docs/img/` (overview, editor, generator, mobile — z trasy Vracov s vygenerovanými pokyny, JPEG). Neověřené názvy položek nastavení Chrome v CZ popsány obecně; tvrzení z fóra zmírněno.

### Cyklus 12 – specifikace (2026-10-18)
- Hlášení uživatele: Generate turns po smazání některých wpt (bez uložení) nenašel nic; nyní nenajde nic ani na čerstvé trase Vracov.
- Rozbor: (1) Overpass při přetížení vrací 200 s `remark` a prázdnými daty → bráno jako 0 křižovatek; (2) prázdný výsledek se cachuje → další pokusy nic, do reloadu; (3) odmítnutí bez CORS → zavádějící „no internet“. Navíc: API teď neodpovídá (homepage ano) — přetížení nebo limit IP; **moje testy jdou ze stejné veřejné IP jako uživatel** → v testech už Overpass neoslovovat (uložená data).
- 12a: `remark` = chyba, necachovat neúspěch, srozumitelné hlášky (přetížení / offline / timeout), tlačítko Try again, výrazný počet křižovatek; testy v repu `tests/` (runner + scénáře s očekáváním + uložená OSM data pro Vracov, mock Overpass).
- 12b (rozhodnutí uživatele): klik/klepnutí na trasu bez wpt → přidat (typ = typ vybraného bodu, je-li to bod zájmu, jinak návrh podle úhlu; jen v rámci sezení); klik na wpt nebo do ~20 px → výběr + editor; klik daleko od trasy → zrušit výběr; tlačítko Add a lišta zmizí; stejně na telefonu; ◀/▶ beze změny. Po 12b aktualizovat README a snímky.
- 12a implementováno: `remark` / prázdná či nečekaná odpověď = chyba; HTTP 429/502/503/504 a odmítnutí bez CORS → „server overloaded…“, offline → vlastní hláška, timeout `OVERPASS_TIMEOUT_MS`; cachuje se jen úspěch; karta: Try again, řádek s počtem křižovatek (0 → vysvětlení). Cache v18.
- **Chyba nalezená testem:** min. rozestup se používal i jako okno měření úhlu a max. vzdálenost bodu trasy od křižovatky → při větším rozestupu nesmyslné návrhy (300 m dalo víc návrhů než 45°). Opraveno: pevné `TURN_ANGLE_WINDOW_M = 15`, `JUNCTION_MATCH_M = 15`; rozestup jen pro odstup pokynů a od začátku/konce.
- **Testy v repu `tests/`:** `run.mjs` (vlastní statický server + headless Chrome + mock Overpass z `tests/fixtures/vracov-overpass.json` — data OSM API 0.6 kolem trasy Vracov, 76 cest; skutečný Overpass se v testech nevolá), `generator.json` (16 kroků vč. regrese „smazat bez uložení → znovu navrhne přesně smazané“ a „větší rozestup jen ubírá“), `editing.json` (11 kroků přesnosti textu). Vše prošlo.
- Závěr k hlášení uživatele: logika generátoru po smazání bodů funguje; pozorování způsobil nedostupný/přetížený Overpass (aplikace to dřív hlásila jako „0 nových“ a výsledek cachovala).
- **Hlášení uživatele po nasazení 12a (snímek):** „No junctions found near the route“ na trase Vracov. Reprodukováno: stejný dotaz na Overpass jednou vrátil 34 cest, o minutu později 0 cest bez `remark` (nejspíš vadná/přetížená instance za load balancerem). Oprava: `overpassQuery()` + v `loadJunctions` při prázdné odpovědi jedno automatické opakování po `OVERPASS_RETRY_MS` (2 s), pak chyba `OVERPASS_EMPTY` s Try again; prázdno se necachuje. Mock „empty“/„emptyOnce“ + 2 regresní testy; celkem 29/29. Cache v19.

### Cyklus 12b – implementace (2026-10-18)
- Uživatel potvrdil návrh beze změn (vč. kliku do prázdna = zavřít editor). Vlastní rozhodnutí (předloženo): dvojklik nepřibližuje (`doubleClickZoom: false`) — jinak by dvojklik na trasu přidal a hned vybral bod.
- Odstraněno tlačítko Add, lišta režimu přidávání a `addMode`. `map.on("click")`: otevřená karta generátoru → klik mimo trasu ji zavře, jinak nic; waypoint do 20 px (`nearestWptPx`) → výběr + editor; trasa (`routeTargetAt`) → `addWptAtTarget(target, presetAddType())`; jinak `deselectWpt()` (zavře editor, na mobilu sbalí panel). Esc zavře generátor / editor. Nápověda v panelu „Click/Tap the route to add a waypoint, … a waypoint to edit it.“ Cache v20.
- Test `tests/clicks.json` (11 kroků vč. mobilu, dlouhého úseku, generátoru); všechny sady 40/40. README EN/CZ a snímky `docs/img/` aktualizovány (bez tlačítka Add).

### Cyklus 12c – odolnost generátoru (2026-10-18)
- Uživatel: Overpass „víc nefunguje, než funguje“ — zvážit odstranění generátoru. Prověřeno: OSM editing API (`/api/0.6/map`) by technicky šlo (CORS, rychlé), ale API Usage Policy ho zakazuje pro read-only použití (odkazuje na Overpass) → nepoužít. Jiné instance Overpass z prohlížeče nefungují (CORS).
- Rozhodnutí uživatele: **A — ponechat a zodolnit**, pak vyzkoušet při běžném používání; při neúspěchu odstranit.
- Plán: trvalá cache dat o křižovatkách v IndexedDB (klíč = zjednodušený tvar trasy → vložení bodu na čáru nemění klíč; platnost 30 dní; „Refresh road data“), automatické opakování (max 3 pokusy, pauzy 5 s a 15 s) jen u opakovatelných chyb, průběh v kartě, zavření karty opakování zruší.
- Implementováno 12c: `overpassQuery` hází chyby s `retryable`; prázdná odpověď = opakovatelná chyba; `loadJunctions({force, onProgress, cancelled})`: paměť → IndexedDB store `junctions` (DB verze 2, klíč `roadDataKey()` = zjednodušená trasa DP 5 m na 5 des. míst, platnost 30 dní, max. 30 tras) → Overpass s až 3 pokusy (`OVERPASS_RETRY_DELAYS_MS` = 5 s, 15 s), zavření karty opakování zastaví. Karta: průběh pokusů, „Road data stored in this browser on … / downloaded now“ + „Refresh road data“. Cache v21.
- Testy: mock režimy `seq` a `http400`; generator.json 23 kroků (opakování, trvalé uložení po reloadu bez sítě, vložení bodu bez stahování, Refresh, HTTP 400 bez opakování, zavření karty zastaví opakování); všechny sady 45/45. README EN/CZ doplněno.

### Cyklus 13 – kategorie bodů zájmu (2026-10-18)
- Rozhodnutí uživatele: varianta B — skupiny Voda a moře (13), Příroda/terén/zvěř vč. lovu a rybaření (22), Jídlo a nocleh (12), Orientace a doprava (8) + beze změny Nebezpečí (4) a Obecný waypoint (1); ve výběru jeden oddíl „Points of interest“ s nadpisy skupin.
- Vlastní rozhodnutí (předloženo): vybraný bod už není modře vyplněný (kolize s modrou vody) — ponechá barvu typu, dostane modrý obrys + zvětšení. Barvy: voda #1c7ed6, příroda #5c940d (odlišná od S #2f9e44), jídlo a nocleh #8d5a2b, orientace #1098ad.
- Implementováno: `POI_GROUPS` (jediný zdroj kategorií; z dat ikon odstraněno `cat`), CSS barvy skupin, výběr = barva typu + modrý obrys (`box-shadow`) a zvětšení 1.3, výběr typu v editoru s nadpisy skupin a barevnou tečkou. Cache v22.
- Test `tests/categories.json` (5 kroků: 60 typů v 6 skupinách bez duplicit, dohodnuté přiřazení, odlišná barva každé skupiny na mapě, výběr ponechá barvu + obrys, 6 nadpisů a 60 tlačítek ve výběru); všechny sady 50/50. README EN/CZ: tabulka barev; snímek editoru znovu.

### Cyklus 14 – dokončení (2026-10-18)
- Logo + název v liště = odkaz na https://github.com/Dushino/addturngpx (nová záložka, `rel=noopener`, podtržení při najetí, focus obrys). README EN/CZ zmínka. Cache v23.
- `samples/prague-loop-1.1.gpx`: 4 wpt přichyceny na nejbližší trkpt (5,7 m, souřadnice textově zkopírované), jinak soubor beze změny. Brno už na bodech trasy leželo (49.1990 = 49.199 číselně) — v TODO byl omyl; multi-track nemá wpt.
- Testy: categories.json +2 kroky (odkaz loga, Praha bez varování); všechny sady 52/52.

### README – kapitola Na hodinkách (2026-10-18)
- Foto hodinek od uživatele → `docs/img/watch-navigation.jpg` (EXIF odstraněn). Popis jen podle uživatele: modré pole dole = upozornění na blížící se POI s ikonou a vzdáleností; pravé spodní pole = zbývající vzdálenost k dalšímu POI; ostatní pole dle nastavení displeje.
- Varování: při navigaci trasy pozpátku ukazují šipky špatně (pokyny platí pro směr plánování).
- Nastavení hodinek: vypnout navigaci po trase, zapnout upozornění na POI — přesné názvy a fotku dodá uživatel.

### README – doporučený postup (2026-10-18)
- Na přání uživatele: „Quick start“ nahrazen kapitolou **„Recommended workflow (tested on a watch)“ / „Doporučený postup (ověřeno na hodinkách)“**: aplikace Suunto → sdílený odkaz → AddTurn GPX (Open URL) → Generate/přidat → Save → import do aplikace Suunto → nastavení hodinek. Upozornění, že exporty odjinud (Routeplanner GPX, jiné plánovače) nejsou ověřené.
- Neověřeno (k potvrzení uživatelem): krok 1 „naplánovat v Routeplanneru a uložit do účtu Suunto, aby se objevila v aplikaci“; přesné názvy položek v aplikaci Suunto.
- Návrh k dotazu „ukládat ve struktuře test51“: soubory z doporučeného postupu už v této struktuře jsou (aplikace mění jen wpt). Pro soubory odjinud raději nejdřív import do aplikace Suunto → sdílený odkaz (struktura vznikne sama) než vlastní převod (nevíme, které rysy struktury jsou podstatné; falšovat `creator="Sports Tracker"` nedoporučeno).

### Cyklus 17 – výstup ve formátu test51 (2026-10-18)
- **Upřesnění cíle uživatelem:** AddTurn GPX má vždy ukládat soubory ve formátu `test51.gpx` (sdílený odkaz z mobilní aplikace Suunto) — ten se v hodinkách chová správně (waypointy hlásí jako waypointy). Soubory ze Suunto Routeplanneru se chovají jinak → jejich formát pro výstup nepoužívat; žádné vazby na Routeplanner.
- Rozhodnutí: `creator="Sports Tracker"` (jako test51); převod **při otevření** (upozornění + Modified); **všechny wpt s `<ele>`** (ruší rozhodnutí „nikdy“ z cyklu 16).
- Formát test51: `<?xml version="1.0" encoding="UTF-8" standalone="no"?>`, `<gpx xmlns=GPX1.1 xmlns:xsi creator version="1.1" xsi:schemaLocation>`, vše na jednom řádku; `<metadata><name>` (+ `<author>` ze zdroje); wpt: Begin (ele,name,desc Auto-generated,type) → wpt v pořadí trasy (ele, [name], [desc], type) → End; `<rte>` jen `<rtept lat lon><ele/></rtept>`; žádné komentáře, extensions, waypointIndices, jmenný prostor suunto-rp.
- Převod: soubor už ve formátu (creator Sports Tracker, bez extensions/komentářů/trk) zůstane beze změny; jinak: trk/rte → jeden `<rte>` (souřadnice textově zachované), rtept/trkpt s name/type → samostatný wpt, chybějící Begin/End doplnit, instrukce Routeplanneru ponechat jako obyčejné wpt, z wpt ponechat jen ele/name/desc/type (ele z bodu trasy, chybí-li).
- Důsledek: `syncSuuntoIndices` (cykly 9, 16) odstraněn — po převodu waypointIndices neexistuje.
- Implementováno: `isSuuntoAppFormat` (creator Sports Tracker, GPX 1.1, jediný `<rte>`, bez trk/extensions/komentářů → beze změny), `convertToSuuntoFormat`, `prepareOpened` + `announceConversion` (toast, `dirty: true`) v `loadGpxText`, `openFromUrl` i `restoreSession` (starší relace s nepřevedeným souborem). Název do metadat: název rte/trk → metadata → `<gpx><name>` → název souboru. Author jen ze zdroje. Wpt mimo trasu → pořadí podle nejbližšího bodu trasy (zůstanou s varováním). Duplicitní rtept z Routeplanneru (u jeho waypointů) se zachovají.
- `<ele>` znovu: nový wpt, přesun (vždy nastaví), generátor. `syncSuuntoIndices`/`suuntoPlacement` odstraněny. Cache v26.
- Testy: zastaralé testy waypointIndices nahrazeny 7 kroky převodu (test51 beze změny, idempotence, Routeplanner → hlavička/1 řádek/bez extensions/Begin…End v pořadí/ele, pořadí prvků wpt, track → jeden rte + Begin/End Auto-generated, rtept s name/type → wpt, obnova staré relace); všechny sady 60/60. README EN/CZ (Saving, úvod, doporučený postup), tests/README.

### Cyklus 18 – název trasy (2026-10-21)
- Požadavek uživatele: editovat `<name>` trasy (původně dialog při Save as…). Rozhodnutí: pole **kdykoli v panelu** (místo řádku „Name on watch“), změna = běžná úprava s Undo a Modified; při vzniku nového souboru (Save as…, stažení) navrhnout `<název trasy>.gpx`.
- Implementace: `setRouteNameText` mění element, ze kterého Suunto název bere: `<name>` v rte/trk, má-li rte/trk název nebo popis; jinak `<metadata><name>` (chybí-li, vloží se jako první potomek metadata; chybí-li metadata, vloží se `<metadata><name>` jako první potomek gpx). Prázdný název odmítnut (toast). `suggestedFileName()` (nepovolené znaky → „_“). Soubor bez trasy nebo needitovatelný: jen text „Name on watch“. Cache v27.
- Testy: editing.json +5 kroků; všechny sady 65/65. README EN/CZ, tests/README.

### Cyklus 19 – křižovatky z vektorových dlaždic (2026-10-21)
- Analýza a prototyp: DESIGN.md „Křižovatky z vektorových dlaždic“. Rozhodnutí uživatele: pořadí OpenFreeMap → OSMF → Overpass; testovací dlaždice v repu OK; ověření na dalších trasách provede ručně. Nápad „stáhnout dlaždici s větším zvětšením“: nejde, obě služby mají max. z14 (vyšší zoomy jsou jen zvětšené z14).
- Implementace (`index.html`): `TILE_SOURCES`, `routeTiles` (pás 30 m, z14), `mvtLines` (vlastní dekodér MVT), `junctionsFromTiles` (síť v pixelech P18 = z14×4096; body ořezu se nepřichytávají; T a X opravy sbírají všechna dělicí místa úseku a dělí najednou; průsečík v existujícím bodě jedné čáry dělí jen druhou; mosty/tunely se nekříží; skoro souběžné úseky < 10° nejsou křížení; větve < 10° sloučené; jen uzly do 40 m od trasy), `loadJunctionsFromTiles` (TileJSON u OpenFreeMap, max. 4 souběžně, 1 opakování dlaždice, 204/404 = prázdná, žádná cesta ve všech dlaždicích = chyba, strop 300 dlaždic), `loadJunctionsOverpass` (dřívější kód). Záznam v IndexedDB má `source`; karta: „Road data … from OpenFreeMap …“ a atribuce podle zdroje. Cache v28.
- Opravené chyby během vývoje: druhé a další dělení téhož úseku se přeskočilo; průsečík padnuvší do bodu jedné čáry se zahodil.
- Testy: nový `tests/tiles.json` (11 kroků; mock dlaždic v `run.mjs` s režimy fixture/blocked/down/empty/failOnce/live), fixture `tests/fixtures/tiles/` (24 dlaždic, 636 kB); `generator.json` běží se zablokovanými dlaždicemi (testuje Overpass). Všechny sady 76/76.
- Ověření naživo (2026-10-21, Vracov 5km): OpenFreeMap 1,7 s, OSMF 1,3 s, obě 25 křižovatek u trasy a stejných 8 odboček jako Overpass.
- Oprava (hlášení uživatele 2026-10-21): neuložené návrhy generátoru zůstaly na mapě po otevření jiné trasy. `setGpx` teď kartu generátoru zavře (náhled smazán, rozběhnuté stahování se zastaví) – platí pro otevření souboru, URL, obnovu relace i zavření souboru. Regresní test v generator.json; všechny sady 77/77. Cache v29.

### Cyklus 20 – karta generátoru (2026-10-21)
- Požadavek uživatele: tlačítko v panelu přejmenovat na „Turns generator“ (jen otevře kartu); ke Apply a Cancel přidat „Generate turns“, které spustí generátor s nastavenými parametry.
- Rozhodnutí: změna parametru (úhel, rozestup, režim) náhled smaže a zamkne Apply („Settings changed – press Generate turns…“); data o cestách se stahují až po prvním Generate turns.
- Implementace: `openGenerator` jen vytvoří kartu; `runGenerator({force})` (poprvé / Refresh stáhne data, jinak přepočet z načtených křižovatek); `invalidateGenerator`; hlavní tlačítko (`primary`) je Generate turns, dokud není platný návrh, pak Apply; id `gen-run`, `gen-apply`; nadpis karty „Turns generator“. Cache v30.
- Testy: generator.json +3 kroky (otevření nic nestahuje, Generate turns, změna parametru zruší návrh a další Generate použije uložená data); ostatní testy volají `runGenerator()` po otevření; všechny sady 80/80. README EN/CZ, nový snímek `docs/img/generator.jpg`.

### Cyklus 21 – kurzor myši (2026-10-21)
- Požadavek uživatele: výchozí kurzor ruka neodpovídá tomu, že klik přidá waypoint. Rozhodnutí uživatele: kurzor „podle místa“.
- Implementace: `mapCursorMode` (stejná pravidla jako obsluha kliknutí: u waypointu do 20 px → `pick`; jinak nad trasou, je-li soubor editovatelný a karta generátoru zavřená → `add`; jinak nic = ruka Leafletu), `updateMapCursor` (třídy `cur-add` / `cur-pick` na kontejneru mapy, CSS crosshair / pointer, při tažení mapy zůstává ruka díky `body:not(.leaflet-dragging)`), `mousemove` přes requestAnimationFrame, `mouseout` vrací ruku; jen pro myš (`canDrag`), po přidání bodu kliknutím se kurzor hned obnoví. Cache v31.
- Test clicks.json +1 krok; všechny sady 81/81. README EN/CZ.
- README (2026-10-22, požadavek uživatele): nové snímky `docs/img/overview.jpg`, `editor.jpg`, `mobile.jpg` (pole Route name, tlačítko Turns generator); `generator.jpg` už byl nový z cyklu 20. Snímky z headless Chrome s mockem dlaždic, panel odscrollovaný nahoru, „Downloaded from dushino.github.io“.

### Cyklus 22 – ikona s většími okraji (2026-10-29)
- Požadavek uživatele (snímek z Androidu): kolečko a začátek šipky jsou moc blízko okraje ikony.
- `icon.svg`: obsah zabalen do `<g transform>`. Zmenšen na 0,76 a vycentrován (střed obsahu 85,95 → 96,96), takže okraje jsou asi 21–23 % místo 9–11 %.
- PNG vyrenderované headless Chromem ze stejného zdroje. Chrome neumí okno menší než ~500 px, proto se 192 a 180 px zmenšují z 512 px (LANCZOS).
  - `icon-192.png` a `icon-512.png` (purpose any, zaoblený čtverec): měřítko 0,76.
  - `icon-maskable-512.png` (plná plocha): měřítko 0,6, obsah asi 45 % strany. Android z adaptivní ikony ukazuje jen asi 2/3, takže obsah tvoří asi 2/3 viditelné plochy.
  - `apple-touch-icon.png` (plná plocha, iOS jen zaoblí rohy): měřítko 0,76.
- Cache v32.

### Cyklus 23 – service worker nemaže cache jiných aplikací (2026-10-29)
- Zjištěno při řešení instalace na Androidu: AddTurn GPX a OK Trainer běží na stejném originu `dushino.github.io`, takže sdílejí úložiště cache (a localStorage/IndexedDB, AddTurn má klíče s předponou `addturngpx.`). `sw.js` při aktivaci mazal **všechny** cache kromě aktuální, tedy i cache OK Traineru. Po aktualizaci jedné aplikace tak druhá přišla o offline verzi.
- (Hlášení „aplikace je již nainstalována“ po odinstalaci s tím nesouviselo: manifesty mají různé `id` i `scope`. Pomohlo ukončit a znovu spustit Chrome.)
- Oprava: `CACHE_PREFIX = "addturngpx-"`, `CACHE_NAME = CACHE_PREFIX + "v33"`. Při aktivaci se mažou jen cache s touto předponou. Cache v33.
- Test v headless Chrome (incognito, s profilem na disku hlásil CacheStorage interní chybu): stránka na stejném originu založí `OK-Trainer-v9` a `addturngpx-v1`, zaregistruje `/addturngpx/sw.js` → zůstanou `["OK-Trainer-v9","addturngpx-v33"]`.
- Obdobná oprava v OK Traineru (2026-10-29): `CACHE_PREFIX = "ok-trainer-"`, cache `ok-trainer-v6`. Stejný test: zůstanou `["addturngpx-v33","ok-trainer-v6"]`.
- Potvrzeno uživatelem 2026-10-30.

### Cyklus 24 – start bez signálu (2026-10-30)
- Hlášení uživatele: ve vlaku na místě, kde Android hlásí nulový signál, aplikace zůstala na splash screenu (ikona uprostřed); v režimu letadlo naběhla hned. OK Trainer stejně.
- Příčina: `sw.js` byl network-first bez časového limitu. V režimu letadlo `fetch` hned selže (`ERR_INTERNET_DISCONNECTED`) → cache. Při „lie-fi“ (připojení hlášené, síť neodpovídá, `navigator.onLine` = true) `fetch` visí desítky sekund až minuty a cache se nepoužije; čekání se sčítá (`index.html`, pak `leaflet.js`/`.css` blokující vykreslení).
- Varianty (analýza pro uživatele): A network-first s limitem (pořád ~2× limit čekání), **B cache-first + aktualizace novým service workerem a lištou** (zvoleno uživatelem, B1), C podle `navigator.connection` (nespolehlivé).
- Implementace: `sw.js` – `CORE_URLS`, navigace na `./` i `./index.html?…` → `index.html` z cache; instalace s `cache: "reload"`; `networkFirst` s `NETWORK_TIMEOUT_MS = 3000` (bez kopie v cache čeká na síť, do cache jen `response.ok`, `waitUntil` pro dokončení na pozadí); neúspěšná navigace mimo aplikaci → `index.html` jen pro navigace (dřív i pro obrázky apod.). `index.html` – lišta `#update-bar` nahoře uprostřed mapy, `controllerchange` jen pokud stránka už měla controller (první instalace nic nenabízí), Reload = `await saveSession()` + `location.reload()`, ✕ = skrýt; `reg.update()` při návratu do popředí nejvýš 1× za 10 min. Cache v34.
- Pozn.: po pushi se první spuštění ukáže ještě ve staré verzi, nová přijde lištou (README EN/CZ doplněno).
- Testy: `run.mjs` – řízení serveru `/__server` (`?hang=1/0` = síť bez odpovědi, `?sw=<verze>` = podvržená nová verze sw.js); nový `tests/offline.json` (11 kroků). Se starým `sw.js` se běh zasekne na navigaci bez signálu (ověřeno). Všechny sady 92/92.
- Nepožadováno / na později: časový limit pro `openFromUrl` (odkaz `?url=` bez signálu visí, UI ale funguje); vlastní cache mapových dlaždic; stejná oprava v OK Traineru (uživatel: zatím neměnit).
- Potvrzeno uživatelem 2026-10-30 (lišta se zobrazila, aktualizace proběhla; start bez signálu zatím nevyzkoušen – uživatel se ozve při problému). Následně stejná oprava v OK Traineru.
- OK Trainer (2026-10-30, požadavek uživatele, `../OK-Trainer`, necommitováno): stejný `sw.js` (cache-first pro `CORE_ASSETS` vč. fontů a `keepalive.wav`, ostatní network-first 3 s), cache `ok-trainer-v7`. Do cache jen status 200 a chyba `cache.put` se ignoruje (audio chodí po částech 206). Lišta `#updateBar` s překlady `update_available` / `update_reload` / `update_later` (EN v `EN_STRINGS`, CZ v `Languages/Český jazyk pro aplikaci.json`; uživatel s dříve importovaným českým balíčkem uvidí lištu anglicky, dokud balíček neimportuje znovu). Reload bez ukládání (vše je průběžně v localStorage). README EN/CZ. Ověřeno stejným scénářem jako `tests/offline.json` (runner z tohoto repa s `ROOT` na OK Trainer): 11/11.
- OK Trainer potvrzen uživatelem 2026-10-30 (chová se stejně jako AddTurn GPX), commitnut. Test s pomalými / žádnými daty u obou aplikací uživatel provede později.

### Testy na hodinkách – fórum Suunto, odložení (2026-10-30)
- Prostudována vlákna fóra Suunto 15997 (dotaz uživatele) a 15071 (odpovědi Joaquina ze Suunta) a odpověď supportu; shrnutí v DESIGN.md → „Fórum Suunto a odpověď supportu“. Hlavní zjištění: pole „k místu zájmu / waypointu“ počítá jen waypointy, odbočky TbT jen v dosahu notifikace (~20 m).
- Rozhodnutí uživatele: AddTurn neměnit, počkat na nový firmware a pak testy zopakovat; do té doby pokusy jen příležitostně při běhu.

### Plánovač tras – revize přístupu (2026-10-30)
- Uživatel: nečekat na firmware, začít s plánovačem. Revize: OSRM vyřazeno definitivně (bez výšky; AddTurn výšku nezjišťuje, jen přebírá ze souboru; horší volba cest pro pěší, málo profilů).
- GraphHopper ověřen klíčem uživatele (Free plán): kvalita na Vracov 5km 100 % do 10 m, výška ano, CORS ano, jen profily car/bike/foot, přísný minutový limit. BRouter: MIT platí jen pro software, podmínky serveru nezveřejněné. Podrobnosti v DESIGN.md.
- **Rozhodnutí uživatele:** GraphHopper s vlastním klíčem každého uživatele; API klíč už nepovažuje za překážku. Autorovi BRouteru se psát nebude. Spec prvního cyklu čeká na potvrzení.

### Cyklus 25 – plánovač tras, jádro (2026-10-30)
- Rozsah potvrzen uživatelem: klíč, New route, profil, klik přidá bod, Undo, délka, převýšení; jen nová trasa; na mobilu klepnutí + Undo. Vše za `?planner=1`.
- Implementováno v `index.html` (oddíl „Plánovač tras“), fronta podle DESIGN.md. Hotovou trasu zatím nejde uložit ani přežít reload (další cyklus). Cache v35.
- Testy: `tests/planner.json` (22 kroků, mock GraphHopperu v `run.mjs`), všechny sady 114/114. Ověřeno i se skutečným API v headless Chrome (4 body, 3 úseky, desktop i mobil, snímky).
- Na mobilu je karta ve sbaleném panelu skrytá → délka v hlavičce panelu, chyby i jako toast.

### Cyklus 26 – plánovač tras, úpravy a výstup (2026-10-30)
- Cyklus 25 uživatel potvrdil („funguje výborně“).
- Implementováno podle plánu (DESIGN.md). Na dotyku zůstává přidání a Undo/Redo, tažení a mazání je jen pro myš.
- Testy: planner.json 35 kroků, všechny sady 127/127. Se skutečným API a skutečnými událostmi myši (CDP) ověřeno: tažení bodu, tažení čáry, klik na bod, klik na čáru, klik do mapy, Finish; výstup `isSuuntoAppFormat` = true.

### Cyklus 27 – plánovač tras, dotyk a zveřejnění (2026-10-30)
- Cyklus 26 uživatel potvrdil.
- Dotyk a „Back to start“ podle DESIGN.md. Lišta se na šířce do 350 px zúží. `?planner=1` odstraněn, plánovač vidí všichni. README EN/CZ: oddíl o plánování, klíč, Free plán, soukromí, atribuce. Doporučený postup se nemění. Cache v37.
- Při ověření skutečnými dotykovými událostmi (CDP) se ukázalo, že dlouhý stisk přes `contextmenu` přidal bod na konec místo do čáry → vlastní rozpoznání. Znovu ověřeno: klepnutí, výběr, přesun, dlouhý stisk (úsek 1100 m rozdělen), Back to start.
- Testy: planner.json 43 kroků, všechny sady 135/135. Na skutečném telefonu ověří uživatel.
- Test uživatele: dlouhý stisk na tabletu funguje, na desktopu myší podle návrhu nic. Klepnutí na bod a pak do mapy uživatel neodhalil, zkoušel bod táhnout prstem → doplněno tažení bodu prstem (výběr klepnutím zůstává). Cache v38, testy 137/137; ověřeno i skutečnými dotykovými událostmi.

### Oprava: generátor na okruhu (2026-10-30)
- Uživatel: na okruhu z plánovače nejdou vygenerovat odbočky. Příčina: `simplifyLine` měřil vzdálenost od přímky začátek–konec; u okruhu (shodné souřadnice) je to nulová úsečka, vyšlo 0 a zbyly 2 body → jen 1 dlaždice kolem startu. Týkalo se každého přesně uzavřeného okruhu, nejen plánovače; plánovač je kvůli „Back to start“ jen odhalil.
- Oprava: vzdálenost od úsečky (`L.LineUtil.pointToSegmentDistance`). Na souboru uživatele: dřív 1 dlaždice / 1 křižovatka / 0 návrhů, teď 4 / 28 / 9. Regresní test v generator.json, cache v39.

### Hranice ostré odbočky (2026-10-30)
- Uživatel: bod 7 na trase „Route 2026-10-30-7-WP-wrong“ je Turn left, má být Sharp left. Změřeno: 131° vlevo, okno 15 m nezkreslené (úhel je stejný do 25 m), hranice ostré byla 135°.
- Změna: ostrá odbočka od 120° (úhel cest ≤ 60°), do 170°. Pravidlo sjednoceno v `turnTypeFor`, ruční přidání (`suggestType`) ho používá také. Cache v40.
- Potvrzeno uživatelem. Oprava okruhu a hranice 120° fungují.

### Cyklus 28 – odstranění Share (2026-10-31)
- Uživatel: Share na Androidu vždy hlásí „Could not share the file: Permission denied.“
- Příčina: Chromium povoluje Web Share jen pro seznam přípon a MIME typů (`share_service_impl.cc`), `.gpx` ani `application/gpx+xml` v něm nejsou. `navigator.canShare` typ nekontroluje (jen že soubory jsou), proto se tlačítko zobrazilo a `share()` pak selhal s `NotAllowedError`. Zápis z cyklu 9b, že se tlačítko nezobrazí, byl chybný a tip se na Androidu nikdy neukázal.
- Jinde to nemělo smysl: Chrome na Linuxu sdílení nemá, Windows/ChromeOS stejný seznam, Safari na iOS 17/18 podle WebKit bugu 261498 GPX do aplikací nenabízí.
- Rozhodnutí uživatele: Share úplně odstranit. Pryč je tlačítko, `canShareGpx`, `shareGpx` i tip na dotykových zařízeních. Postup „ulož a otevři ze Stažených“ zůstává v README. Cache v41.

### Cyklus 29 – vlastní creator a konce řádků (2026-10-31)
- Požadavek uživatele: pole vzdálenosti k dalšímu waypointu se nepodařilo rozchodit, proto pokus: `creator="AddTurn gpx 1.0"` a konce řádků kvůli čitelnosti. Tím se ruší pokyn „v AddTurn zatím nic neměnit“.
- `version="1.1"` zůstává: je to verze schématu GPX, kterou `xmlns` a `xsi:schemaLocation` vyžadují. Řádky jsou bez odsazení.
- Řádky: deklarace, `<gpx>`, `<metadata>`, každý `<wpt>`, `<rte>`, každý `<rtept>`, `</rte>`, `</gpx>`. Vložení a mazání bodů konce řádků převezme z mezer v souboru.
- **Změna chování:** beze změny zůstává jen soubor s `creator="AddTurn gpx 1.0"`. Export ze Suunta (`Sports Tracker`) se teď při otevření převádí a je hned *Modified*, jinak by se ho pokus netýkal. Ověřeno na 23 vzorcích: obsahují jen prvky, které převod zachová (`ele`, `name`, `desc`, `type`, `metadata`, `author`).
- Testy: nové fixtures `tests/fixtures/addturn-example.gpx` a `addturn-test51.gpx`, 2 nové kroky (přesný text převodu test51, konce řádků po úpravách). Všechny sady 141/141. Cache v42.
- Návrat při neúspěchu: konstanta `GPX_CREATOR` a `join("\n")` v `convertToSuuntoFormat`; `isSuuntoAppFormat` při návratu zase přijme `Sports Tracker`.
- Test uživatele: změna v pořádku, aplikace Suunto vygenerovaný soubor importovala bez problémů. Chování na hodinkách (pole vzdálenosti) zatím nenahlášeno.

### Cyklus 30 – Name z generátoru, Fit route, skrytí polohy (2026-10-31)
- Generátor: nové waypointy mají `<name>` = `typeLabel(typ)` (text tooltipu, např. „Bear right“). Tooltip se nezmění, `wptLabel` stejný název neopakuje.
- Doplněno navíc (rozhodnutí Claude): když se změní typ a název se rovná textu starého typu, změní se s ním, jinak by zůstal např. typ Turn left s názvem Bear right. Vlastní název zůstává.
- Fit route při plánování: `fitRoute` znal jen `gpxBounds` ze souboru, při plánování je `null`, proto bylo tlačítko vypnuté. Nově `routeBounds()`: u plánu body + nalezené úseky. Stav tlačítka se obnovuje v `renderPlan` a `closePlan`.
- Poloha: přepínač místo kliku do mapy (uživatel navrhl obojí, klik do mapy má v editoru a plánovači jiný význam). Stavy off → busy → on, ikona zapnutá = modrá s plným středem, title „Hide my location“, `aria-pressed`. Klepnutí při hledání ho zruší; pozdní odpověď se ignoruje.
- Testy: 5 nových kroků, všechny sady 146/146. Cache v43, po zjednodušení níže v44.
- Zjednodušení (uživatel): Name dostane každá nově vytvořená odbočka, ručně i generátorem (`turnName`, typy z `TURN_TYPES`), bod zájmu ne. Při změně typu se prázdný název nebo text starého typu nahradí textem nového typu, u bodu zájmu se odebere; vlastní název zůstává. Starší waypointy se hromadně nemění, název dostanou až při změně typu. Cache v44.

### Cyklus 31 – Settings (2026-10-31)
- Rozhodnutí uživatele: drawer zprava (ozubené kolo v liště vedle tlačítka panelu), na telefonu přes celou obrazovku. Z karty generátoru Minimum angle / spacing úplně pryč. Dialog klíče zrušen: chybějící nebo odmítnutý klíč otevře Settings a po uložení plánování pokračuje. Tlačítko „API key“ z karty plánovače pryč.
- Implementace: `<dialog id="settings-drawer">` (modální, Esc, klik mimo), `openSettings`, `askGhKey` (kurzor v poli), `genSettings`, `commitGenInput`. Parametry platí hned; změna při otevřené kartě zruší návrh (`invalidateGenerator`), beze změny návrh zůstane. Hodnota rozepsaná při zavření přes Esc se taky uloží. Esc v draweru nezavře kartu generátoru.
- Otevření / import souboru uživatel do tohoto cyklu nezařadil, zůstává na později.
- **Oprava lišty:** sedmé tlačítko způsobilo přetečení na telefonech 351–388 px (běžné šířky) i na 320 px. Zúžení teď začíná na 390 px (38 px), pod 330 px je 36 px. Test dřív hlídal jen 320 px, nově 320, 330, 331, 360, 390, 391.
- Testy: nová sada `tests/settings.json`, všechny sady 157/157. Vzhled ověřen na snímcích (desktop, telefon). Cache v45.

### Oprava: odbočka v křížení bez společného bodu (2026-11-01)
- Uživatel: generátor na trase Vracov 5.5km nenavrhl odbočku 90° vlevo (Windows, Chrome, poprvé). Se systémem to nesouvisí, stejný výsledek na Linuxu (28 křižovatek, 8 odboček).
- Příčina: v dlaždici jedna cesta bod křížení nemá (ležel v přímce) a bod druhé cesty (3540, 3015) leží přesně na jejím úseku (3385, 2906)–(4160, 3451). Test křížení bral jen `t`, `u` v otevřeném intervalu, takže vyšlo `t = 1` a `t = 0` a křižovatka nevznikla. Test T to nezachytí, cesta tam nekončí.
- Oprava: `junctionsFromTiles` bere i krajní hodnoty, kromě umělých bodů ořezu dlaždice. Na trase uživatele teď 29 křižovatek, 9 odboček, `Left_turn` −91° v bodě 9, stejné typy a místa jako v ručně doplněném GPX uživatele. Tolerance 1 px zamítnuta, viz DESIGN.md (bod 4 u prototypu), tam i zbývající díra.
- Testy: nová fixture `tests/fixtures/vracov-5.5km.gpx` (trasa uživatele bez odboček), 2 nové kroky v tiles.json, bez opravy oba selžou. Všechny sady 159/159. Cache v46.
- Test uživatele: po Refresh road data se odbočka objevila, oprava potvrzena (2026-11-01).

### Mazání road data při nové verzi (2026-11-01)
- Rozhodnutí uživatele: při přechodu na novou verzi smazat uložená road data, aby se změna výpočtu projevila bez ručního Refresh road data. Původní nápad mazat vše kromě Settings zamítnut: `session` drží neuloženou otevřenou a plánovanou trasu a aktualizace přijde sama na pozadí; výřez mapy a podklad jsou drobnosti; mapové podklady aplikace neukládá.
- Implementace: `clearRoadData` v `sw.js`, volá se v `activate` vedle mazání starých cache. Názvy databáze a úložiště jsou v `sw.js` napevno a musí se shodovat s `index.html`. Chyba úložiště aktivaci nezastaví. Nevýhoda: po aktualizaci generátor potřebuje síť.
- Testy: 2 nové kroky v offline.json (bez mazání selžou), README EN/CZ doplněny. Všechny sady 161/161. Cache v47.
- Test uživatele na GitHub Pages: po přechodu na v47 karta ukázala „Road data downloaded now from OpenFreeMap“, potvrzeno (2026-11-01).

### Cyklus 32 – otevření GPX ze systému (2026-11-01)
- Požadavek uživatele: aby aplikace byla v androidím seznamu „Otevřít v aplikaci“. PWA to neumí (viz DESIGN.md → „Otevření GPX ze systému“). Rozhodnutí uživatele: varianta bez nativní aplikace, tedy Sdílet; tvorbě APK se zatím vyhnout.
- Manifest: `share_target` (POST, multipart, pole `gpx`) a `file_handlers` (`.gpx`). `launch_handler` záměrně není: `focus-existing` by na Androidu mohl sdílení doručit bez navigace, takže by se POST do service workeru vůbec nedostal.
- `sw.js`: POST na `shared-gpx` uloží soubor do cache `addturngpx-shared` (název v hlavičce `X-File-Name`) a přesměruje 303 na `index.html?shared=1`. Funguje bez sítě. Tu cache `activate` nemaže, aby ji aktualizace nesmazala mezi POSTem a načtením stránky; stránka ji po vyzvednutí smaže sama.
- `index.html`: `openSharedFile` (`startup` větev `?shared`: odstranit parametr, obnovit relaci, zeptat se na neuloženou práci, otevřít, jinak hláška). `openLaunchedFile` přes `launchQueue` počká na `started`, soubor si nechá handle, takže Save přepíše originál.
- Známá drobnost na počítači: bez `launch_handler` se soubor otevře v novém okně. To nejdřív obnoví relaci, takže při neuloženém souboru v jiném okně se zeptá. Práce v původním okně tím nezmizí.
- Ověřeno: nová sada `tests/shared.json` (19 kroků), všechny sady 180/180. `Page.getAppManifest` v Chrome 156: žádné chyby, aplikace jde nainstalovat, `shareTarget` načtený. `file_handlers` DevTools nevypisují, parser ale nehlásí chybu.
- **Neověřeno:** skutečné sdílení na telefonu a skutečné otevření souboru na počítači. DevTools příkazy `PWA.*` na Linuxu nejsou, testy proto dostávají náhradní handle. Cache v48.
- 2026-11-03: uživatel potvrdil sdílení na Androidu: AddTurn GPX je v seznamu *Sdílet* a sdílený soubor otevře. Otevření na počítači (*Otevřít v programu*) zatím neověřeno.
- Počítač (Otevřít v programu) potvrzen uživatelem (2026-12-17).

### Cyklus 33 – skutečná příčina „already installed“ (2026-11-01)
- Hlášení uživatele: AddTurn GPX a OK Trainer nejdou nainstalovat vedle sebe, oboustranně, hláška „aplikace je již nainstalována“. Dřívější závěry (cyklus 9b „zaseknutý stav Chrome“, cyklus 23 „pomohlo restartovat Chrome“) byly **mylné**, šlo jen o obcházení.
- **Příčina: chyba Chrome pro Android** ([crbug.com/568841400](https://crbug.com/568841400)). Od M154 (crrev.com/c/8257064) `WebappRegistry.isAppInstalledForUrl()` porovnává jen origin (`hasAtLeastOneWebApkForOrigin`), takže jedna WebAPK na `dushino.github.io` označí za nainstalovaný celý origin. Spuštění je přitom podle `scope`, proto „Open“ končí hláškou „Could not open app“. Popis v commitu odpovídá přesně našim příznakům včetně obou hlášek. Na manifestech, ikonách ani `id` to nezáleží, u nás jsou v pořádku.
- **Oprava v Chromiu:** commit `2e165cdb08d7` (2026-10-13, main #1717887), rozhodování podle `scope`. Ověřeno na tazích zdrojového kódu: 155.0.8058.0 a 156.0.8078.79 chybu mají, 157.0.8103.5 taky, 157.0.8103.14 a novější opravu mají, 158 taky. Plán stabilní 157: 2026-11-03, postupné nasazování (na Androidu byla 157.0.8103.30 k 2026-10-28 jen na 0,25 %).
- Proč pomáhalo „Delete browsing data“: *Cookies and site data* obsahuje `DATA_TYPE_WEB_APP_DATA`, to vyprázdní `WebappRegistry`, Chrome pak o první aplikaci neví a druhá se nainstaluje. Zároveň to ale maže `localStorage` a IndexedDB, tedy API klíč GraphHopperu a nastavení (a data OK Traineru). Proto tip z README odstraněn.
- Obejít z webu to nejde bez přechodu na jiný origin (vlastní doména, jiný hosting). Kvůli chybě, kterou Chrome opravuje, to nemá smysl: přesun by přišel o data uživatelů. V kódu aplikace se nic nemění, verze `sw.js` zůstává v48.
- Chrome Beta (158) opravu má a má vlastní seznam WebAPK, jde v něm tedy druhou aplikaci nainstalovat hned. Taková aplikace ale běží nad daty Chrome Beta, ne stabilního Chrome.
- Na originu jsou další PWA (Czech-HAREC-A-Trainer, OK-Trainer-Editor, TTSSpeller, bez manifest `id`). Chyba se týká i jich. `id` nemají, ale mají různé `start_url`, takže nesplývají.
- **Neověřeno:** instalace na telefonu s Chrome 157 (zdrojový kód ano, zařízení ne).
- Uživatel potvrdil, že na telefonu má Chrome 156 (2026-11-01), tedy verzi s touto chybou. Diagnóze to odpovídá.
- 2026-11-03: uživatel aktualizoval Chrome na 156.0.8078.79, chyba trvá. Odpovídá to diagnóze (156.0.8078.79 je mezi ověřenými verzemi s chybou). Čeká se na stabilní 157 přes Google Play.
- **2026-11-06, vyřešil uživatel:** na telefonu i PC už instalace obou šla, na tabletu se stejnou verzí Chrome ne, ať zkoušel cokoliv. Pomohla změna `manifest.json` (commit 571932a): `start_url` `./index.html` → `/addturngpx/index.html`, `scope` `./` → `/addturngpx/` (OK Trainer to tak měl už dřív). Závěr cyklu 33 „na manifestech nezáleží“ byl tedy **chybný**. Proč to pomohlo, když se oba tvary podle specifikace vyhodnotí na stejnou adresu, zůstává nevysvětleno (DESIGN.md → „Instalace vedle dalších PWA“). Claude doplnil zvýšení cache na v62, aby nový manifest dostala i zařízení s uloženou starou verzí (`manifest.json` je v cache-first `CORE_ASSETS`).

### Oprava: odbočky na cestě zpět (2026-11-05)
- Uživatel: na trase s „Back to start“ generátor nenavrhl odbočky na cestě zpět. Příčina: `computeTurns` přiřadil každé křižovatce jen jeden nejbližší bod trasy; trasa zpět vede přes stejné body, takže druhý průchod se nezkoumal. Na trase uživatele (živé dlaždice): dřív 2 odbočky (body 2, 6), teď 4 (+ 12 `Right_turn`, 16 `Right_at_fork_turn`).
- Další dvě chyby při ověřování: ochranná zóna měřená vzdušnou čarou by odbočku zpět zablokovala, když už je v souboru odbočka tam (soubor uživatele); `analyzeWpt` přiřadil druhý waypoint se stejnými souřadnicemi ke stejnému průchodu (`>=` místo `>`), takže ikona a pořadí patřily cestě tam.
- Rozhodnutí uživatele: odbočka zpět na stejných souřadnicích. Chování hodinek neověřené → TODO T9.
- Testy: fixture `tests/fixtures/vracov-out-and-back.gpx` (Vracov 5.5km, body 0–13 a zpět), 4 nové kroky v tiles.json (na původním kódu 3 selžou). Všechny sady 184/184. Cache v49.
- Test uživatele na GitHub Pages: generátor navrhuje odbočky na cestě zpět správně, potvrzeno (2026-11-05). Test na hodinkách (T9) později.

### Cyklus 34 – Turns in advance (2026-11-05)
- Nápad uživatele: generovat odbočky s předstihem v metrech – dřívější ohlášení v hodinkách a na trase tam a zpět vizuálně oddělené pokyny pro oba směry.
- Rozhodnutí uživatele: odbočka se **posune** (na křižovatce nic nezůstane); když by předstih přeskočil jinou křižovatku, **zkrátí se**; výchozí hodnota **0 m** (beze změny chování).
- Implementace: volba `lead` (Settings, 0–100 m po 5 m). `computeTurns` si pamatuje polohy všech průchodů kolem křižovatek; bod odbočky = `s − lead`, ale nejdřív `LEAD_GAP_M` (10 m) za předchozí křižovatkou nebo zachovaným waypointem a ne blíž začátku čáry než rozestup; existující bod trasy do 1 m, jinak nový bod na úseku (`at.seg/at.t`). `applyGenerator` vloží body trasy od konce čáry (indexy dřívějších bodů platí), pak waypointy; jeden krok Undo. Ochranná zóna zachovaných waypointů pokrývá i úsek předstihu, ale nesahá za předchozí křižovatku (při lead 0 beze změny).
- Opraveno navíc: pole v Settings neuložilo 0 (`Number(v) || předchozí`).
- Známé omezení: po změně předstihu může Add missing turns u odbočky z dřívějšího generování navrhnout druhou → README radí Replace all turns. Vložené body trasy po Replace zůstanou (tvar trasy se nemění).
- Ověření: Vracov 5.5km s 30 m: 9 odboček na nových bodech, u bodu 5 zkráceno na 11 m (předchozí křižovatka 21 m); trasa tam a zpět: odbočka tam a zpět u rohu 42 m od sebe. Snímky Settings (desktop, telefon) a karty v pořádku.
- Testy: 3 kroky v tiles.json, 1 v settings.json, upravená očekávání uloženého nastavení (settings.json, generator.json). Všechny sady 188/188. Cache v50.
- Oprava po testu uživatele (trasa Okruh 12km, předstih 10 m): waypoint 2 „Keep left at fork“ místo „Turn left“. Dvě příčiny: (1) rozcestí 12 m od bodu trasy, kde trasa už odbočila (−101°), mělo přednost, i když trasa nejede po žádné jeho větvi → kontrola větve (45°); (2) křižovatka ležící mezi body trasy se do bariéry předstihu zapsala polohou bodu za ní → předstih bod odbočky vložil 0,8 m od této křižovatky (pokyn o křižovatku dřív) → kolmý průmět. Výsledek: `Left_turn` na křižovatce bez předstihu.
- Testy: fixture `tests/fixtures/okruh-start.gpx` (začátek trasy uživatele bez dvou vložených bodů) + 2 dlaždice OpenFreeMap (2026-11-05), 2 kroky v tiles.json (na kódu bez opravy selžou). Všechny sady 190/190. Cache v51.
- Uživatel potvrdil, že po opravě rozcestí a bariéry generátor funguje lépe (2026-11-05).
- Otočka bez waypointu (trasa Okruh 12km): obě otočky leží na konci krátké odbočky slepou cestou (22 m za křižovatkou s `Right_turn`, 23 m), ne na křižovatce, a generátor dával pokyny jen na křižovatkách. Na hodinkách: „Turn right“, pak otočka bez pokynu. Rozhodnutí uživatele: U_turn na každé otáčce, i mimo křižovatku. Moje upřesnění: jen kde se trasa vrací po stejné cestě (serpentiny ne). Text karty generátoru a README EN/CZ upraveny (i rada opravit nechtěnou odbočku slepou cestou).
- Testy: fixture `tests/fixtures/okruh-uturn.gpx` (bez bodu vloženého předstihem) + dlaždice 8974/5622, syntetická slepá cesta a serpentina (poloměr 3 m – bez kontroly stejné cesty by U-turn dostala; poloměr 8 m test nehlídal, obrátí se o méně než 150°). Všechny sady 192/192. Cache v52.
- Test uživatele: generování U-turn v pořádku, potvrzeno (2026-11-05). Cyklus 34 tím uzavřen (na hodinkách T10).

### Cyklus 35 – Edit route (2026-11-05)
- Dotaz uživatele: body existující trasy mimo plánovač posunout nešlo – aplikace to neuměla (po Finish se plán zahodí, v editaci jsou body trasy jen neinteraktivní tečky). Cíl uživatele: editace trasy s přeplánováním; tento cyklus je mezikrok (varianta 1, bez hledání cesty).
- Rozhodnutí uživatele: režim přes tlačítko **Edit route** (klik na čáru v něm nepřidává waypoint); posun, smazání i vložení (ovládání jako v plánovači); zatím bez přichycení ke křižovatkám.
- Rozhodnutí Claude: waypointy na posunutém bodu jdou s ním (jen ty na tomto průchodu – `hit`), se smazaným bodem zmizí (toast); Begin/End drží první/poslední bod (při smazání krajního bodu přejdou na nový krajní); min. 2 body; posunutý bod si nechá výšku (není odkud ji vzít), vložený ji má interpolovanou; souřadnice s desetinnými místy jako sousedé (`coordDecimals`, sdíleno s `pointOnSegment`).
- Implementace: body trasy nejsou značky (stovky bodů) – myš zachytí `mousedown` ve fázi capture na kontejneru mapy, je-li do 8 px od bodu / čáry (jinak se mapa posouvá normálně, ovládací prvky Leafletu vynechány); dotyk stejně jako plánovač (24 px, dlouhý stisk `PLAN_HOLD_MS`), lišta `plan-bar` sdílená. Úpravy textu bajt po bajtu (atributy lat/lon, `cutElement`, `insertPointText`), každá jeden krok Undo. Waypointy v režimu nejdou vybrat ani táhnout, otevření generátoru režim ukončí, na telefonu se panel zavře a toast řekne, kde je Done.
- Opraveno po snímcích: aktivní tlačítko s třídou `primary` bylo v panelu prázdné (styl `.file-actions` přebíjí pozadí) → `aria-pressed` s rámečkem; nápověda „Click the route to add a waypoint“ se v režimu skryje.
- Testy: nová sada `tests/routeedit.json` (10 kroků, myš i dotyk; ověřeno, že bez posunu waypointu selže). Všechny sady 202/202. README EN/CZ: oddíl Editing the route / Úpravy trasy. Cache v53.
- Test uživatele: Edit route funguje, potvrzeno (2026-11-05). Další krok: hledání cesty při úpravě bodu (cyklus 36).

### Cyklus 36 – Follow roads v Edit route (2026-11-05)
- Rozhodnutí uživatele: přeplánovat úsek **mezi sousedními waypointy, nejdál 500 m** na každou stranu; waypointy v úseku: **odbočky smazat, body zájmu přichytit** (do 50 m, jinak smazat); **přepínač Follow roads**, výchozí zapnuto (vypnuto = rovné úpravy z cyklu 35).
- Důsledek (upřesněno): kotvami jsou všechny waypointy na trase, takže v úseku jsou vždy jen waypointy na upravovaném bodu. Kotvy = poslední bod před hranicí a první za ní; body kotev zůstávají beze změny (jejich text i waypointy), odpověď GraphHopperu bez krajních (přichycených) bodů je nahradí body mezi nimi. Krajní bod trasy: kotva jen na jedné straně, Begin/End přejde na nový krajní bod; smazání krajního bodu bez hledání cesty.
- Implementace: `reroute` → `rerouteAnchors` + `ghRoute` (1 požadavek, 2–3 body, profil z plánovače) → `rerouteText` (textová náhrada rozsahu `rtept`, souřadnice na 6 míst, výška z GraphHopperu, body zájmu vložené znovu v pořadí trasy); jeden krok Undo. Během čekání `redit.busy`: karta „Finding the route…“, další úpravy ignorovány; změna trasy mezitím (Undo) odpověď zahodí. Chyby: 400 → rada zkusit jinam / vypnout Follow roads, 401 → Settings, bez klíče → Settings.
- Testy: 9 nových kroků v routeedit.json (mock; ověřeno, že bez kotev z waypointů selžou), stávající kroky si Follow roads vypnou. Všechny sady 211/211. README EN/CZ. Cache v54.
- **Neověřeno se skutečným GraphHopperem** (jen mock) – čeká na test uživatele.
- Test uživatele se skutečným GraphHopperem: funguje, potvrzeno (2026-11-05).

### Cyklus 37 – Generate turns jedním tlačítkem (2026-11-05)
- Požadavek uživatele: místo tlačítka Turns generator (karta s režimy, náhledem, Apply/Cancel) rovnou **Generate turns** s chováním „Replace all turns“, výsledek hned zapsat; kartu odstranit.
- Rozhodnutí uživatele: atribuce dat o křižovatkách **do řádku atribuce mapy** (po prvním použití zdroje, v rámci relace); Refresh road data → tlačítko **Clear road data v Settings** (smaže všechna uložená data o cestách).
- Rozhodnutí Claude: průběh stahování pod tlačítkem („Generating…“, tlačítko zakázané), výsledek a chyby v hlášce; zavření souboru stahování (opakování) zastaví bez hlášky; změna trasy během stahování → hláška „press again“; Edit route zůstává otevřený. Hláška počítá **skutečný rozdíl** (odbočka se stejným typem a polohou smazaná a znovu přidaná se nepočítá) – jinak by Replace hlásil „Added 10, removed 11“ i při změně jedné odbočky; beze změny „The turns are already up to date.“ (a žádný krok Undo).
- Implementace: `proposeTurns()` (data + `computeTurns`, mode replace, parametry ze Settings, `over` pro testy) + `generateTurns()` + `applyTurns()` (dřívější applyGenerator, vrací rozdíl); odstraněny `gen`, karta, náhled `genLayer`, invalidace při změně nastavení, CSS karty. Settings: nadpis „Generate turns“, vysvětlení Replace, Clear road data.
- Testy: generator.json přepsán (21 kroků; ověřeno, že při režimu „missing“ selžou); tiles.json přes `proposeTurns` (pomocník `__T.open` plní `window.gen` ve starém tvaru), settings/clicks/routeedit/planner upraveny. Všechny sady 202/202 (méně kroků než dřív – sloučené chyby serveru, zrušené kroky karty). README EN/CZ přepsány, nový snímek `docs/img/generator.jpg`. Cache v55.
- Test uživatele: Generate turns funguje správně, potvrzeno (2026-11-05).

### Cyklus 38 – editor waypointu bez Position on route (2026-11-05)
- Požadavek uživatele: odstranit oblast „Position on route“ (◀ Previous point / Next point ▶ a tip „you can also drag the marker“) – v praxi málo použitelná.
- Rozhodnutí Claude: tlačítko **Snap to nearest route point** zůstává (na snímku uživatele nebylo): ukazuje se jen u waypointu mimo bod trasy, jediná rychlá oprava varování „Suunto will ignore it“, README na něj odkazuje v legendě barev; je teď bez nadpisu.
- Testy: nový krok v clicks.json. Všechny sady 203/203. README EN/CZ (řádek o Previous / Next), nový snímek `docs/img/editor.jpg` (starý ukazoval Turns generator i Position on route). Cache v56.
- Test uživatele: změna v pořádku, potvrzeno (2026-11-05).

### Cyklus 39 – pokyny podle tvaru křižovatky (2026-11-05)
- Podnět uživatele: „Bear left“ na křižovatce, kde trasa jen mírně uhýbá a jiná cesta vede jinam, může být chápán jako příkaz odbočit; generátor a nápověda v editoru se navíc lišily (generátor 15 m okna a od 20°, editor k bodu trasy ≥ 15 m, rovně do 15°).
- Analýza: tabulka všech průchodů křižovatkami na Vracov 5km, Vracov 5.5km, Okruh start/u-turn (46) s úhly větví; simulace pravidel. Samotná hranice úhlu nerozliší potvrzené rozcestí (větev 52°) od křížení (větve 41–54°) → rozlišení konce cesty, která trasu kříží (protější větev do 20°).
- Pravidla schválená uživatelem (s jeho doplněním: z více větví na jednu stranu → prudší „Turn“, mírnější „Bear“; bez zesílení, je-li na té straně ještě prudší větev): > 45° odbočka; žádná jiná větev vpřed → nic; 15–45° s blízkou větví na téže straně → Turn / Bear podle pořadí; jinak blízké větve na jedné straně → Keep left/right at fork, na obou → Straight on (při ohybu Bear), žádné → nic. Pokyn netřeba → nic (ne Straight on); editor pak navrhne Straight on. Minimum angle zrušeno.
- Rozhodnutí Claude: generátor teď vytváří i Straight_turn, proto ho Generate turns nahrazuje (GEN_TYPES) – i ručně přidané „rovně“. Editor bere křižovatku z dat o cestách v paměti; po otevření souboru se uložená data načtou z prohlížeče (bez stahování), editor se pak překreslí.
- Implementace: `routeTurnAt` (okna 15 m), `turnInstruction(e, inB, branches)` (bez větví jen úhel: ≤15 rovně, ≤45 mírně, jinak `turnTypeFor`), `suggestType` + `junctionNear`, `storedJunctions` (čtení z úložiště vyčleněno z `loadJunctions`). Priorita kandidátů: rozcestí a rovně 1000, otočka mimo křižovatku 900, jinak úhel.
- Výsledek na testovacích trasách: 6 změn ze 46 (Vracov 5km/4, 5.5km/3, Okruh/2, Okruh/13 bez pokynu; 5.5km/5 Keep right; Vracov 5km/1 Keep left přibyl). Vracov 5.5km 8 odboček místo 9.
- Testy: modelové křižovatky, typy na reálných dlaždicích, shoda editoru a generátoru, editor z uložených dat; ověřeno, že bez zesílení i bez rozlišení křížení testy selžou. Upravena očekávání (počty, předstihy, Settings bez úhlu). Všechny sady 206/206. README EN/CZ. Cache v57.
- Oprava (hlášení uživatele: vygenerováno „Turn right“, nápověda „Bear right“): s předstihem leží odbočka před křižovatkou a nápověda měřila úhel v bodě předstihu. Nápověda teď hledá křižovatku jako generátor: v bodě, nebo první křižovatku / otočku před ním ve směru jízdy nejdál o nastavený předstih; poloha křižovatky = průmět na trasu (`alongRoute`), takže křižovatka těsně za bodem (jejímž nejbližším bodem se vložený bod stal) se nepočítá. Společné `junctionPasses`, `isTurnaround`, `turnPrio`. Test shody na 5 trasách × předstih 0/10/30 m (78 odboček, bez hledání dopředu selže). Všechny sady 207/207. Cache v58.
- Další hlášení uživatele (2026-11-05, čeká na data): (a) dvě místa, kde trasa jde rovně a odbočuje vedlejší pěšina → vygenerováno Keep left/right, uživatel chce nic / rovně; (b) trasa se na křížení stáčí ~40° a rovně pokračuje křižující cesta → nic, uživatel čeká Keep left. Příčina (b): vyřazení konce křižující cesty se uplatní i při ohybu trasy. Hypotéza (a): úhly nestačí, rozhodne druh cesty (track × path) – ověřit na GPX uživatele.
- Vyřešení hlášení: uživatel poslal GPX Okruh 12km (WP 2 a WP 11), druh cesty jako rozlišení zamítl, bod 2 (vyřazení křížení jen u rovné trasy) schválil. Data (živé dlaždice): WP 2 trasa 5°, větve −46° / +66° = křižovatka se zalomenou křižující cestou; WP 11 trasa 1°, větve +20° / −152° = cesta křížící trasu ostře (protější konec za trasou); 2442 m trasa −37°, rovně +17° = křižující cesta, ze které trasa sjíždí. Tři zpřesnění v DESIGN.md. Na celé trase Okruh 12km změna právě těchto tří míst (Keep right → nic, nic → Keep left, Keep left → nic), ostatních 21 beze změny; testovací trasy beze změny. Test s úhly z dat (každé zpřesnění má vlastní selhání). Všechny sady 208/208. README EN/CZ. Cache v59.
- Test uživatele: odbočky na trase Okruh 12km odpovídají jeho představě o terénu, potvrzeno (2026-11-05). Uživatel testuje dál; cyklus 39 zůstává otevřený pro další hlášení.
- Hlášení uživatele (trasa tam a zpět, cesta zpět u `49.063847`): čekal Keep right at fork, nebylo nic. Nebyla to chyba kódu, ale mezera pravidla: blízká větev se měřila jen od směru trasy (65° > 60°); dřívější pravidlo rozcestí („obě větve do ±60° od příjezdu“) by ho poznalo. Návrh: blízká i větev do 60° od příjezdu. Změní jen toto místo (testovací trasy a Okruh 12km beze změny). Test (bez úpravy selže). Všechny sady 209/209. Cache v60. Schváleno uživatelem (2026-11-05).
- Dotaz uživatele k „Bear left“ (WP 1 trasy Route 2026-11-05, 48.967605): podle dat trasa −22°, druhá cesta −66° na téže straně → mírnější ze dvou vlevo = Bear left, podle pravidel správně; uživatel souhlasí. Vysvětlen význam pokynů (Turn / Sharp / Bear / Keep / Straight / U-turn).
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 40 – volba průchodu (2026-11-05)
- Hlášení uživatele: waypoint na místě, kudy trasa vede tam i zpět, se vždy přiřadí k prvnímu průchodu; chce dialog.
- Rozhodnutí uživatele: dialog při přidání i přesunu waypointu (Edit route beze změny); tlačítka „1st pass · 1.65 km · ↙“ (km od startu, šipka směru jízdy) + zvýraznění na mapě; přepínač **Pass** v editoru waypointu. Zápis: stejné souřadnice, když průchod pozná pořadí waypointů v souboru (mezi průchody leží jiný waypoint, např. U-turn), jinak **vlastní bod trasy 1 m před místem** ve směru jízdy zvoleného průchodu.
- Proč: průchod u stejných souřadnic pozná aplikace (a nejspíš hodinky) jen podle pořadí waypointů; bez waypointu mezi průchody se pořadím nedá zapsat, že jde o druhý průchod. Dva waypointy se stejnými souřadnicemi se přiřadí k po sobě jdoucím průchodům, takže druhý waypoint na tomtéž průchodu dostane vlastní bod.
- Implementace: `targetPasses` (bod se stejnými souřadnicemi, souvislé opakování = jeden průchod; úsek se stejnými konci i opačně), `passInfo`, `passPlacement` (nanečisto přiřazení jako `analyzeWpt` → případně cíl na úseku 1 m před bodem), `choosePass` (dialog `#pass-dialog` dole, světlé pozadí, mapa posunuta, aby místo bylo nad dialogem; najetí / fokus tlačítka zvýrazní 80 m trasy před místem), `placeWpt` / `moveWptToPass`; typ nového waypointu se navrhne podle zvoleného bodu trasy. Kliknutí doprostřed společného úseku: nový bod jen v úseku zvoleného průchodu (souřadnice jedinečné).
- Snímky: dialog původně zakrýval místo i zvýraznění → přesunut dolů. Na telefonu (bez najetí myší) je zvýrazněný první průchod.
- Testy: nová sada `tests/passes.json` (5 kroků; bez rozhodnutí o vlastním bodu selže). Všechny sady 214/214. README EN/CZ. Cache v61.
- Test uživatele: volba průchodu funguje, potvrzeno (2026-11-05).

### Oprava: rozdělené křižovatky v datech (2026-11-07)
- Hlášení uživatele (trasa Vřesky kopec 8.2 km, WP 10 = cesta zpět přes `49.066824`): Keep right at fork na cestě zpět nedává smysl. Data: silnice (tertiary) vede křižovatkou rovně, lesní cesta z ní odbočuje o 13° vpravo; na cestě tam je Keep right správně, na cestě zpět lesní cesta jen ústí do silnice. Příčina: dva uzly 0,3 m od sebe s náhodnými směry větví (artefakt opravy T/X), z jednoho falešné Keep right, z druhého Keep left.
- Oprava: sloučení uzlů do ≈ 1,2 m, směr větve na 5 m (DESIGN.md). Dopad viz DESIGN.md; Okruh 12km (potvrzený) se mění na dvou místech ze stejné příčiny – čeká na posouzení uživatele.
- Testy: fixture `tests/fixtures/vresky-fork.gpx` (úsek tam a zpět přes křižovatku, uložené dlaždice), krok v tiles.json (na původním kódu selže). Všechny sady 215/215. Cache v62.
- Test uživatele (2026-11-07): WP 10 se už negeneruje a všechny odbočky na trase Vřesky kopec jsou správně, potvrzeno. Dvě změny na Okruhu 12km (bod 238 Keep left, bod 245 bez pokynu) uživatel potvrdil jako správné (2026-11-07).

### Cyklus 41 – výběr bodu a průchozí body v Edit route (2026-11-07)
- Hlášení uživatele (Okruh 12km u školy): po ručním přesunu trasy na hlavní silnici klikl na waypoint „Turn right“ a trasa se vrátila na původní místo. Příčina: v Edit route klik na bod trasy mazal bod (i s waypointem na něm) a s Follow roads se úsek mezi sousedními waypointy přeplánoval; ručně posunuté body nebyly kotvami, takže GraphHopper vedl trasu svou cestou zpět kolem školy.
- Rozhodnutí uživatele: **klik bod vybere**, smazání tlačítkem Remove v liště (a klávesou Delete), další klik do mapy vybraný bod přesune (jako na telefonu); **ručně posunuté a vložené body = průchozí body**, přeplánování se o ně zastaví, na mapě plné, pamatují se k souboru (relace), ne v GPX.
- Rozhodnutí Claude: průchozími body jsou i body naklikané v plánovači (po Finish) – jsou to přesně body trasy uživatele; přichycené nové místo bodu po přeplánování (konec prvního úseku odpovědi GraphHopperu) je průchozí bod; Esc nejdřív zruší výběr; po puštění myši se ignoruje jen click, který prohlížeč pošle hned za ním (ne 300 ms – rychlý klik do mapy by se ztratil).
- Implementace: `gpx.vias` (klíče souřadnic, `setVias`, `viaSet`), ukládání v relaci (`saveSession` / `restoreSession`), kotvy `rerouteAnchors` = waypointy + průchozí body, `drawRouteEdit` (plné body, text lišty Click / Tap), myš: klik → `redit.sel`, klik na čáru / do mapy s výběrem → přesun, `reditSwallowClick`; klávesy Delete / Backspace / Esc.
- Testy: routeedit.json upraven (mazání přes výběr a Remove), nové kroky: výběr, přesun klikem, Delete, Esc, klik na značku waypointu nic nemaže, průchozí bod zastaví přeplánování (bez kotev z průchozích bodů selže), přichycený bod je průchozí, přežijí obnovení stránky; planner.json: body plánu po Finish jsou průchozí. Všechny sady 220/220. README EN/CZ (ovládání, průchozí body, klávesy). Cache v63.
- Test uživatele: chování při editaci je intuitivní a funguje podle očekávání, potvrzeno (2026-11-07).

### Cyklus 42 – úhel z mapy (2026-11-09)
- Hlášení uživatele: na trase Route 2026-11-09 nevznikla odbočka v místě, kam dal waypoint Danger. Analýza (data z API OSM, přepočet v Pythonu): křižovatka tří silnic (tertiary), trasa −43,8° v okně 15 m, druhá cesta +110° → pravidlo „ohyb bez blízké cesty“ → nic. Okno 10 m by dalo −51°.
- Návrh uživatele (maximum z úhlů na 5/10/15 m) zvážen, Claude navrhl úhel z větví mapy, uživatel schválil s podmínkou, že waypoint zůstane na trase (zůstává, umísťuje se na bod trasy jako dřív).
- Implementace: `mapTurn` v `turnInstruction` (generátor i nápověda editoru). Popis v DESIGN.md → Pokyny podle tvaru křižovatky. README EN/CZ. Cache v64.
- Ověřeno jen v headless Chrome na tomto PC (bez Node.js): skript jde zparsovat; `turnInstruction` na modelových případech: místo uživatele → Left_turn (z mapy −55°), bez dat Slight_left, rovné křížení nic, Y rozcestí Keep left, otočka U_turn, trasa mimo větve → úhel trasy.
- **Neověřeno:** automatické sady (`tiles.json` – typy na reálných dlaždicích, shoda editoru a generátoru, potvrzená trasa Okruh 12km). Očekávání se mohou změnit. Spustit na Linuxu.
- Automatické sady na Linuxu (2026-11-10): 220/220 beze změny očekávání (typy na reálných dlaždicích, shoda editoru a generátoru, Okruh 12km). Test uživatele: oprava na trase Route 2026-11-09 funguje.

### Cyklus 43 – úzké rozcestí (2026-11-10)
- Hlášení uživatele (trasa Route 2026-11-10 err1, waypoint Danger na místě chybějící odbočky): na rozcestí tracku a pěšiny pod malým úhlem nevznikla odbočka.
- Analýza (aplikace v headless Chrome se skutečnými dlaždicemi + data z API OSM): v uzlu 3777443492 vedou vpřed track (347°) a pěšina (338°), 9° od sebe; `junctionsFromTiles` je sloučil (`MERGE_BRANCH_DEG` 10°) → jediná cesta dál → nic. Pozn.: waypoint Danger (bod zájmu) chrání okolí, takže v souboru uživatele by generátor odbočku nepřidal ani po opravě.
- Návrh Claude: varianta A (sloučit jen čáry, které leží přes sebe) / B (snížit práh úhlu). Uživatel zvolil A a navrhl měřit i ve 20–30 m; použito pro porovnání čar (5, 10, 20, 30 m), úhel větve se dál měří v 5 m.
- Implementace: `junctionsFromTiles` sleduje čáru větve až 30 m (přes uzly bez větvení), `sameWay` (vzdálenost čar v `MERGE_CHECK_M` ≤ `MERGE_GAP_M` 1,5 m). Ladicí výpis: souběžné čáry ve fixturách ≤ 0,5 m, rozcestí uživatele 0,8 / 1,7 / 3,6 / 10,5 m. Cache v65.
- Testy: tiles.json + syntetické dlaždice (rozcestí 8°, dvojitá čára, čára 0,8 m a 2 m vedle) a reálná dlaždice `fixtures/vracov-narrow-fork.gpx` (4 větve, Keep right at fork, stejná nápověda editoru); dlaždice 14/8975/5628 už ve fixturách byla. Všechny sady 222/222.
- Test uživatele: funguje dobře, potvrzeno (2026-11-10).

### Cyklus 44 – výstup ve formátu Suunto Routeplanner (2026-11-11)
- Uživatel našel GPX „Vracov 6.2km“, o kterém autor tvrdí, že je pro Suunto ve správném formátu (hlavička a komentáře Routeplanneru, `waypointIndices`, každá odbočka 3× – Turn guidance, „Waypoint N“ Auto-generated, rtept).
- Claude upozornil: není to skutečný export Routeplanneru (ten má „Waypoint N“ jinde na zdvojeném rtept a pokyny mimo `waypointIndices`); doplněk „Waypoint N“ typu POI odpovídá nápadu „odbočka + POI“ z TODO (T2b: POI je v poli vzdálenosti trvale).
- Rozhodnutí uživatele: (1) nahradit test51, (2) přesně podle vzoru, (3) „Waypoint N“ ke všem odbočkám, body zájmu do Route waypoints, (4) i hlavička a creator přesně podle vzoru, wpt bez ele; soubor se sestaví celý znovu.
- Implementace: `toRoutePlannerFormat`, `routePlannerCompanions`, `prepareOpened(…, { fromFile })`, `textForSave` / `markSaved(internal)`. Popis v DESIGN.md. README EN/CZ (oddíl File format / Formát souboru, úvod, doporučený postup, Finish). Cache v66.
- Ověřeno v headless Chrome na kopii aplikace (Python http server, bez Node.js): vzorový soubor po otevření a uložení **shodný znak po znaku** (kromě mezery na konci jednoho řádku ve vzoru), otevře se se 6 waypointy (bez „Waypoint N“), vlastní výstup se otevře jako nezměněný a uloží znovu stejně, starý soubor AddTurn se označí jako převedený, Danger jde do Route waypoints, trasa bez odboček bez prázdných skupin, po uložení zůstává pracovní text.
- **Neověřeno:** automatické sady – `editing.json` (zachování bajt po bajtu při uložení, převod), `shared.json`, `planner.json` a další, které kontrolují uložený text, **selžou a musí se upravit** na Linuxu. Chování na hodinkách – test uživatele.

### Kontrola README (2026-11-11)
- Na žádost uživatele kontrola README EN/CZ proti kódu. Opraveno (oba jazyky): doporučený postup (ověřeno s dřívějším formátem; Open URL soubor převede; Save nedělá „jen waypointy“, ale formát Routeplanneru), lišta (tlačítko panelu, na telefonu jen ikony), „already installed“ (oprava manifestu 2026-11-06 + Chrome 157, místo „jen chyba Chrome“), Data a soukromí (GraphHopper i u Follow roads), zkratka Delete / Backspace, úplný příkaz testů (CZ měl jen 6 sad). CLAUDE.md: věta o úpravách „bajt po bajtu“.
- Screenshoty overview, generator, editor, mobile znovu nafoceny (headless Chrome na Windows, živé dlaždice OSM a OpenFreeMap, trasa Vracov 5km: 7 odboček). overview a mobile byly zastaralé (bez New route a Settings, s tlačítkem Turns generator). Telefon přes iframe 390 px (headless Chrome na Windows neumí okno užší než ~500 px). watch-navigation beze změny.
- Odstavec „Nastavení hodinek“ na pokyn uživatele **odstraněn** (není prokázané), krok 7 doporučeného postupu odkazuje jen na varování o jízdě pozpátku. Původní stav: odstavec (vypnout navigaci po trase, zapnout upozornění na POI) – z kódu ověřit nejde, výsledky T2b/T6 mu zčásti odporují; varování nahoře psal uživatel.

### Cyklus 45 – pokyn na křižovatce, směry v 5/10/20 m (2026-11-11)
- Hlášení uživatele (Brno, Route 2026-11-11): u WP 1 vygenerováno „Keep left at fork“, uživatel tam vidí spíš „Keep right“. Analýza (data OSM, přepočet v Pythonu): pokyn vznikl z křižovatky na Nádražní (uzel 370329011) 7,5 m vedle trasy, kterou trasa neprojíždí; skutečná křižovatka (uzel 8232609566) dává „nic“ (chodník doleva 90° = křižovatka, ne rozcestí).
- Pravidla uživatele: pokyn se vztahuje k místu, kde leží (jinde jen s Turns in advance); chybí-li tam bod trasy, přidat; směry měřit v 5, 10 a 20 m a rozhodnout podle největšího úhlu (uživatel to považoval za hotové z cyklu 42 – nebylo).
- Implementace: viz DESIGN.md → „Pokyn patří ke křižovatce, na které leží“ a „Oprava dlaždic“. Nové / změněné: `JUNCTION_LINE_M`, `BRANCH_DIR_M`, `routeTurnAtS`, `branchDirs`, `mapTurn(e, inB, J)`, `turnInstruction(e, inB, J)`, `junctionPasses(pts, cum, J)` (úseky, průmět), `junctionTurn`, umístění v `computeTurns`, `suggestType`, `J.dirs` v dlaždicích, Overpass a úložišti, `inTile` v `junctionsFromTiles`. `alongRoute` zrušeno. README EN/CZ. Cache v67.
- Ověřeno v headless Chrome (živé dlaždice OpenFreeMap), stará verze (HEAD) × nová na 9 trasách, předstih 0 a 10 m: Brno – Keep left zmizel, Turn left na novém bodu přímo v křižovatce (0,1 m, dřív bod 2 m vedle); Danger 9. 11., úzké rozcestí 10. 11., Vracov 5km / 5.5km / tam a zpět, okruh s otočkou – stejné typy i místa, předstih 10 m teď přesně 10,0 m od křižovatky (dřív 9,8–10,9); `okruh-start` a `vresky-fork` – navíc Keep left at fork na skutečném rozcestí uprostřed dlouhého úseku (dřív přehlédnuto, žádný bod trasy do 15 m); `okruh-start` Turn left zůstal, nově díky skutečné křižovatce (oprava dlaždic), ne rozcestí 10,8 m dál; `vresky-fork` s předstihem 10 m jen 2 m (nově viditelná křižovatka 12 m před rozcestím = bariéra). Nápověda editoru = generátor na všech trasách. Overpass (podvržená data `vracov-overpass.json`) = stejné odbočky jako dlaždice.
- **Neověřeno:** automatické sady (`tiles.json`: očekávané počty a polohy – nové odbočky u okruh-start/vresky-fork, předstih vresky-fork, polohy na nových bodech trasy; `passes.json`). Spustit a upravit na Linuxu.
- Test uživatele (v67, Brno): Keep left zmizel, „asi dobrý“ (na skutečné křižovatce žádný pokyn, v terénu nejspíš nevadí). Hlášení: ikona Turn left špatně natočená. Příčina: trasa zahýbá v bodě 4, 2 m před křižovatkou z mapy; waypoint teď leží v křižovatce a `incomingBearing` bral směr posledního úseku (už po odbočení, 60° místo 143°). Oprava: příchozí směr měřený `TURN_ANGLE_WINDOW_M` (15 m) zpět po trase (platí pro všechny šipky odboček i šipku v dialogu volby průchodu). Ověřeno v headless Chrome na souboru uživatele (143°, snímek). Cache v68.
- Test uživatele: šipka správně, chování cyklu 45 v pořádku (2026-11-11). Dotaz (Route 2026-11-11 err3, Danger 14,6 m od startu): odbočka vpravo nevznikla, protože leží blíž ke startu než Minimum spacing (15 m; vynechání kandidátů u začátku/konce + ochrana Begin). Návrh oddělit odstup od startu/cíle (např. 5 m) uživatel **nechce**: Minimum spacing zůstává jedno pro všechno (15 m je rozumné minimum kvůli chybě GNSS a mapových podkladů, i když selhává u hustých odboček).
- Potvrzeno uživatelem (2026-12-17).


### Cyklus 46 – citlivost rozcestí a Bear v Settings (2026-11-12)
- Požadavek uživatele: nastavitelná citlivost pro „at fork“, pak i pro Bear, s kontrolou, že se parametry nepřekrývají. Rozhodnutí: volba Low / Normal / High (ne číslo); fork se týká jen rozcestí (ne Straight on); pod hranicí pokyn nevzniká.
- `SENS_DEG` = { low 40, normal 60 (= `NEAR_BRANCH_DEG`), high 75 }, `genSettings()` → `fork`, `bear` (výchozí normal), `sensDeg` → `turnInstruction(e, inB, J, sens)` přes `junctionTurn` (generátor i nápověda v editoru). Settings: dva výběry `set-fork`, `set-bear` + vysvětlení. Cache v69.
- Pravidla a překryv: viz DESIGN.md → „Citlivost rozcestí a Bear“. Normal/Normal = beze změny proti cyklu 45.
- Ověřeno v headless Chrome (umělé křižovatky, všech 9 kombinací + výchozí): fork mění jen výsledky rozcestí, bear jen Bear; Turn, Straight on a bez dat beze změny. UI na šířce 400 px (výběr rozšířen, `width: auto`). Automatické testy na Linuxu čekají; testy, které kontrolují obsah `GEN_KEY`, nově uvidí i `fork` / `bear`.

### Cyklus 47 – výběr větve trasy v křižovatce (2026-11-13)
- Hlášení uživatele: trasa Route 2026-11-13 (Brno), bod 2 dával Keep right, správně Keep left. Rozbor a zkoušené varianty: DESIGN.md → „Chyba: špatně určená odjezdová větev“.
- `routeBranches` (směr trasy v 10 a 20 m × směry větví, průměr ≤ 45°), `mapTurn(…, match)`, `turnInstruction(…, sens, match)`, `junctionTurn` předává shodu. Cache v70.
- Ověřeno: HEAD × nová verze na 8 trasách (Brno 2026-11-13, Brno---work, 6 testovacích fixtures) – změna jen v hlášeném bodě a u jedné křižovatky vedle trasy (bez pokynu v obou verzích). Okruh 12 km vyzkouší uživatel.

### Cyklus 48 – výstup bez doprovodných „Waypoint N“ (2026-11-13)
- Rozhodnutí uživatele: doprovodné body „Waypoint N“ (typ Waypoint, Auto-generated) ke každé odbočce z cyklu 44 nejsou potřeba, na hodinky neměly vliv → nezapisovat.
- `toRoutePlannerFormat`: *Route waypoints* = jen body zájmu, `waypointIndices` = Begin, body zájmu, End. Zahazování doprovodných bodů při otevření zůstává (starší soubory se otevřou jako změněné). README EN/CZ (Formát souboru, Otevírání souborů). Cache v71.
- Ověřeno v headless Chrome: soubor ve starém tvaru (3 odbočky + 3× Waypoint N + Water_point) → otevře se jako změněný; uložený text má Turn guidance waypoints, v Route waypoints jen Water_point, indices `0,26,48`; znovu otevřený uložený soubor je nezměněný. Testy na Linuxu, které kontrolují uložený text, čekají na úpravu.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 49 – Crossroads ke každé odbočce (2026-11-13)
- Pokus uživatele: na místo každé odbočky ještě waypoint typu Crossroads se stejným názvem → pole „vzdálenost k POI / waypointu“ by mohlo ukazovat další odbočku a TbT fungovat dál. Zadání: zaškrtávací volba v nastavení; při zapnutí v GPX hned za odbočkou `<wpt …><name>Turn left</name><type>Crossroads</type></wpt>`.
- Implementace: nová sekce Settings „Saved file“ s volbou *Add a Crossroads waypoint at every turn* (`OUTPUT_KEY` = `addturngpx.output`, `outputSettings()`), `toRoutePlannerFormat(…, { crossroads })`; při otevření se doprovodná Crossroads zahodí (`routePlannerCompanions`). Do `waypointIndices` se nedávají. README EN/CZ. Cache v72.
- Ověřeno v headless Chrome: zapnuto → za každou ze 3 odboček Crossroads se stejným názvem a souřadnicemi, Water_point zůstává v Route waypoints, indices beze změny; znovu otevřený soubor nezměněný, v editoru 6 bodů (bez Crossroads); vypnuto → bez Crossroads, soubor se zapnutými se otevře jako změněný; výchozí stav vypnuto. UI na šířce 400 px.
- Upřesnění uživatele (2026-11-13): při otevření zahazovat jen Crossroads ze skupiny „Turn guidance waypoints“; Crossroads v „Route waypoints“ je uživatelova a zůstává. `routePlannerCompanions` sleduje komentáře mezi waypointy. Ověřeno: 3 doprovodné Crossroads zahozeny a znovu zapsány, 2 uživatelské (jedna na odbočce se stejným názvem) v editoru i v Route waypoints zůstaly, znovu otevřený soubor nezměněný. Cache v73.

### Cyklus 50 – waypointIndices na volbu (2026-11-13)
- Dotaz uživatele: má `waypointIndices` vliv? Nevíme – specifikace ji nezmiňuje, export z aplikace Suunto ji nemá; nejspíš ji čte jen Routeplanner. Rozhodnutí uživatele: volba v nastavení; zapnuto = indexy Begin, všech odboček, bodů zájmu a End (bez doprovodných Crossroads); vypnuto = sekce se nezapíše; výchozí vypnuto.
- `outputSettings().waypointIndices`, `toRoutePlannerFormat` (indexy i z `turns`, řádek jen při zapnuté volbě), Settings → Saved file (druhá zaškrtávací volba, pořadí volba + vysvětlení). README EN/CZ. Cache v74.
- Ověřeno v headless Chrome (soubor se 3 odbočkami, doprovodnými Crossroads, Water_point a 2 uživatelskými Crossroads): zapnuto → `0,1,11,16,26,38,48` (odbočky 1, 11, 16; uživatelská Crossroads na 16; body zájmu 26, 38), vypnuto → bez sekce; všechny kombinace s volbou Crossroads se znovu otevřou nezměněné; výchozí obě vypnuté. UI na šířce 400 px.
- Pozor: výchozí výstup se změnil (dřív sekce vždy) – testy na Linuxu kontrolující uložený text upravit.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 51 – kličky (2026-11-13)
- Měření hranice 5 → 8 / 10 m a směrů 10/20/30 m (DESIGN.md → „Měření …“), kontrola míst uživatelem (`samples/_MERENI_2026-11-13/`): hranice zůstává 5 m; u kličky Brno Test 1 chce uživatel oba pokyny, nebo žádný – dnes jen jeden. Volba uživatele: pravidlo c) podle situace.
- `JOG_MAX_DEG` = 30, `junctionTurn` vrací i `inB` a `straight`, v `computeTurns` párování dvojic (`pairAt`, `drop`, skupina kandidátů do 2 m). Napoprvé dvojice s dvěma uzly jedné křižovatky (Brno---work 72 m) spárovala nevybraný uzel a rozcestí v kličce se zahodilo – opraveno (skupina, rozcestí = oba). README EN/CZ. Cache v75.
- Ověřeno: viz DESIGN.md. Uživatel případně commit zruší.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 52 – Crossroads s předstihem (2026-11-13)
- Výsledek uživatele: Crossroads na stejném místě jako odbočka (cyklus 49) na hodinkách bez efektu. Požadavek: volba předstihu Crossroads; když má odbočka větší předstih, je v souboru před Crossroads, a naopak. Upřesnění: předstih od křižovatky.
- Implementace: viz DESIGN.md (cyklus 52). `computeTurns` (`place`, `ahead`, Crossroads s `cross`, řazení), `applyTurns` (sdílený nový bod přes objekt `at`, `name`/`desc`, počty jen odboček), `buildWptXml` s `desc`, `toRoutePlannerFormat` (Crossroads ve skupině odboček), `routePlannerCompanions` vrací `{ companions, autoCross }`, Settings (volba + Crossroads in advance v Generate turns, ze Saved file pryč). README EN/CZ. Cache v76.
- Oprava po hlášení uživatele (2026-11-13): Crossroads se měřila od křižovatky a zkracovala → u 3 odboček na stejném místě. Nově přesně X m po trase zpět od waypointu odbočky, bez zkracování, u všech vygenerovaných odboček (`place(li, sl, snap)`, snap 0,5 m). Settings a README EN/CZ přepsány. Cache v77.

### Regresní testy na Linuxu (2026-11-14)
- Požadavek uživatele: cykly 44–52 vznikly na Windows bez Node.js → spustit všechny sady na Linuxu. Výsledek před úpravou 190/222: žádná chyba aplikace, všechna selhání odpovídala záměrným změnám.
  - Starý formát testovacích souborů (22): `fixtures/addturn-*.gpx` jsou ve formátu test51, od cyklů 44/48/50 se otevřou jako „Modified“ (editing, shared; v planner se kvůli tomu *New route* zeptal a 17 kroků padalo za sebou).
  - Ukládání ve formátu Routeplanneru (2): Save nezapisuje pracovní text, deklarace bez `standalone`.
  - Nová nastavení (2): `fork`, `bear`, `crossroads`, `crossLead`, pole `set-cross-lead`.
  - `turnInstruction(e, inB, J)` bere od cyklu 45 objekt křižovatky (3 kroky s modelovými křižovatkami).
  - Výsledky generátoru z cyklu 45 (4): 81 místo 78 odboček (navíc Keep left at fork u `okruh-start` pro předstih 0/10/30 m; porovnáno se stavem v65, ostatní typy a místa stejné, předstih posunutý ≤ 1 m), Vřesky navíc `15:Left_at_fork_turn` (rozcestí 70 m dál uprostřed dlouhého úseku), Overpass × dlaždice: stejná odbočka jednou na bodu 16, podruhé na 17 – oba body mají stejné souřadnice (zdvojený rtept).
- Kontrola formátu: uložení a nové otevření všech 9 fixtures a 32 vzorků v `samples/` dá nezměněný soubor se stejným počtem waypointů (ztrácí se jen `<author>`, odbočky bez názvu dostanou název).
- Úpravy: nové fixtures `tests/fixtures/saved-example.gpx` a `saved-test51.gpx` (výstup aplikace z `addturn-*.gpx`, výchozí volby) pro „otevře se beze změny“ a „Save zapíše stejné bajty“; `addturn-test51.gpx` dál pro „starší soubor se otevře jako Modified“, převod exportu z aplikace Suunto a `setRouteNameText`. Overpass × dlaždice se porovnává podle polohy (≤ 1 m) a typu, ne čísla bodu. Modelové křižovatky jako `{ branches }`. Očekávání: nastavení, 81 odboček, Vřesky.
- Nové kroky: formát uloženého souboru (hlavička, metadata, skupiny, názvy odboček, bez ele u wpt, bez koncového konce řádku, znovu otevřený beze změny), *Write waypointIndices* (výchozí vypnuto, indexy `0,1,2,5,7`, soubor s indexy se otevře beze změny jen se zapnutou volbou), Crossroads z generátoru (0 m: stejné místo a název hned za odbočkou; 20 m: přesně 20,0 m po trase zpět, před odbočkou; další Generate je nahradí; v souboru ve skupině odboček bez desc a mimo waypointIndices; vypnutí je smaže). Hodnoty ověřeny (7 odboček, 7× Crossroads 20,0 m).
- Všechny sady 229/229. `tests/README.md` (editing, generator). Soubory aplikace beze změny → `CACHE_NAME` se nemění.
- Bez vlastních testů zůstávají pravidla z cyklů 45 (křižovatka vedle trasy, pokyn na novém bodu v průmětu, největší úhel z 5/10/20 m, „T“ v přesahu dlaždice), 46 (citlivost) a 51 (kličky) – v TODO.

### Cyklus 53 – odlišení vygenerovaných křižovatek (2026-11-14)
- Požadavek uživatele: Crossroads z generátoru (pokus pro pole vzdálenosti k odbočce) odlišit na mapě od bodů, které položil uživatel. Návrhy uživatele: zprůhlednit generované / zvětšit uživatelské / okraj uživatelských. Doporučeno a schváleno: odlišit generované – menší, mírně potlačené, pod ostatními značkami, při předstihu 0 m jen odznak na ikoně odbočky; v seznamu menší ikona a „generated“. Spojnici k odbočce uživatel zatím nechce; generované odbočky se zatím neodlišují.
- Rozhodnutí uživatele: ručně upravená vygenerovaná křižovatka se stane ručně přidanou (`ownWptText` odebere desc Auto-generated při změně názvu, typu a přesunu).
- Navíc oprava hlášky: když Generate turns změní jen křižovatky, hláška dřív tvrdila „The turns are already up to date.“.
- Podrobnosti: DESIGN.md → „Zobrazení vygenerovaných křižovatek“. README EN/CZ (tabulka barev, odstavec o Crossroads). Cache v78.
- Testy: 3 nové kroky v generator.json (0 m: skrytá značka, odznak, klik vybere odbočku, seznam, výběr ze seznamu; 20 m: vlastní značka 22 px pod odbočkou; ruční úprava názvu a přesun → uživatelův bod, Generate ho nechá), hláška při změně jen křižovatek. Všechny sady 232/232. Vzhled zkontrolován na snímcích (headless Chrome).
- Otevřené: uživatelova křižovatka na místě odbočky (0 m) chrání okolí jako každý zachovaný waypoint → další Generate turns tu odbočku smaže. Vyřešeno cyklem 54.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 54 – Crossroads jen tam, kde ji hodinky potřebují (2026-11-14)
- Podnět uživatele: ve městě s hustými odbočkami může vygenerovaná Crossroads vyjít těsně za předchozí křižovatkou nebo před ni. Pole hodinek ukazuje vzdálenost k odbočce správně samo na posledních 20 m (pevný dosah upozornění Suunta), tam Crossroads netřeba.
- Rozhodnutí uživatele: (1) odbočce nikdy nebrání žádná Crossroads, ani uživatelova (řeší otevřenou otázku z cyklu 53); (2) vygenerovaná Crossroads se nevytvoří, když by ležela nejvýš 20 m po trase za předchozím waypointem (odbočka, bod zájmu, uživatelova Crossroads, Begin), nebo před ním – varianta „negenerovat“, ne posun; měřeno ke Crossroads (ne k odbočce); 20 m pevně, ne v Settings.
- Implementace: `CROSS_FIELD_M`, `keptAt[].cross / auto`, `protects` a `barrier` bez Crossroads, `marks` v `computeTurns` (i waypoint na místě odbočky, aby uživatelova Crossroads při 0 m nedostala dvojnici). Nápověda v Settings, README EN/CZ, DESIGN.md. Cache v79.
- Testy (generator.json, 4 nové kroky, 1 upravený): Vracov 5km s předstihem 470 m – odbočky 17 m za předchozí a 49 m před ní bez Crossroads, ostatních 5 s ní; Begin 18 m / 23 m; bod zájmu 19,9 m / 20,2 m; uživatelova Crossroads na místě odbočky odbočku nesmaže (dřív 7 → 6) a nevznikne druhá. Všechny sady 236/236.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 55 – vzdálenosti a výška v seznamu waypointů (2026-11-14)
- Požadavek uživatele (před testy na hodinkách): u každé položky seznamu vzdálenost od startu, od předchozí odbočky, od předchozího jiného waypointu a nadmořská výška.
- Upřesnění uživatele: „jiný waypoint“ = předchozí waypoint, který není odbočka (bod zájmu, Crossroads i vygenerovaná, obecný Waypoint); Begin se nepočítá, chybí-li předchozí, ukáže se `---`; údaje vždy.
- `wptMetrics()`: vzdálenosti po trase v pořadí seznamu (`pos` → m, i víc čar za sebou), Begin 0, End celková délka; odbočka = `typeCat` „turn“ (i kruhové objezdy, rovně, otočka); výška z bodu trasy, jinak z waypointu, zaokrouhlená; waypoint mimo bod trasy jen „off the route · alt.“ a do předchozích se nepočítá. Řádek `.wdist` pod názvem, každý údaj nezalomitelný. README EN/CZ. Cache v80.
- Test (editing.json): saved-test51 + Café na bodu 5 + bod mimo trasu, hodnoty proti vzdálenostem spočítaným z bodů trasy. Všechny sady 237/237. Vzhled na snímku (počítač, telefon).
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 56 – waypointy blízko trasy na trasu (2026-11-14)
- Podnět kolegy uživatele (soubor z UTMB): POI na mapě leží na trase, ve skutečnosti kousek vedle → hodinky ho ignorují. Stažený `samples/UTMB_2026_25e2a492e6.gpx` (LiveTrail) waypointy nemá (14 084 `trkpt`, souřadnice s plovoucím šumem `45.923519999999996`), chybu z něj ověřit nešlo.
- Analýza: aplikace už bod mimo bod trasy poznala a varovala (šedá ikona s čárkovaným okrajem), *Snap to nearest route point* ho ale dávalo na nejbližší **bod** trasy – na řídké trase třeba 100 m daleko. Vzdálenost ve varování byla k bodu, ne k čáře.
- Rozhodnutí uživatele: (1) tolerance 20 m výchozí; (2) automaticky při otevření, s Undo; (3) vždy, bez ohledu na původ souboru (i vlastní výstup AddTurn); (4) přesun na čáru všude, kde se přichytávalo na nejbližší bod.
- Implementace: `routePlaces` (místní minima vzdálenosti k čáře, v pixelech P18, metry z měřítka), `nearestRoutePlace` (nejbližší kandidát mezi polohami sousedních waypointů v souboru, jinak nejbližší vůbec), `placeTarget` (bod trasy do 1 m, jinak nový bod), `snapWaypointsText` + `snapOnOpen` (jeden krok Undo, jedna hláška i s převodem), `snapSettings` (`addturngpx.snap`), `ownPointBefore` (z `passPlacement`). Použito v: otevření souboru (`loadGpxText`, `openFromUrl`; ne obnova relace ani Finish plánovače), *Snap to the route* v editoru, Follow roads (bod zájmu na nový bod cesty v průmětu), řazení bodů mimo trasu při převodu, vzdálenost ve varování. `nearestVertexGeo` odstraněno.
- Rozhodnutí Claude: bod trasy, kudy trasa vede víckrát → při hromadném přichycení vlastní bod 1 m před ním (průchod nezávisí na pořadí); waypoint na bodu trasy se souřadnicemi jinak zapsanými dostane text bodu trasy (počítá se jako přesunutý o 0 m); 0 = vypnuto úplně; obnova relace se nepřichytává (uživatel mohl přichycení vrátit Undo). Vzhled: šedá ikona, plný červený okraj a červený odznak „!“, text v seznamu červeně, v panelu počet waypointů mimo trasu.
- Pozn.: uložený formát Routeplanneru má waypointy ve skupinách (odbočky, pak body zájmu), takže pořadí odbočky vůči bodu zájmu v souboru neplatí; volba průchodu pro bod mimo trasu je v takovém souboru jen přibližná (nejbližší, nebo mezi sousedy ve skupině).
- Testy: nová sada `snap.json` (11 kroků), `clicks.json` upraveno (tlačítko *Snap to the route*, nový bod trasy), `generator.json` (seznam polí generátoru v Settings bez `set-snap`). Všechny sady 248/248. Cache v81.
- Další krok (požadavek uživatele 2026-11-14): přichycení importované trasy (záznam GNSS, např. UTMB) k mapě, aby generátor odboček pracoval s cestami z mapy – viz TODO.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 57 – přesýpací hodiny (2026-11-14)
- Požadavek uživatele (z TODO): kurzor myši jako přesýpací hodiny, když aplikace pracuje. Test cyklu 56 proběhne později.
- Rozhodnutí Claude: dva druhy kurzoru. `wait` (přesýpací hodiny) při blokující práci – otevření souboru (Open, přetažení, sdílení z Androidu, Otevřít v programu, Open URL včetně stahování): čtení, převod, vykreslení a přichycení waypointů. `progress` (šipka s hodinami) při čekání na síť, kdy mapa dál reaguje – Generate turns, plánovač (GraphHopper, i během čekání na minutový limit), Follow roads. Ukládání, Finish plánovače a obnova relace bez kurzoru (rychlé, nebo při startu).
- Implementace: `busyStart` / `busyEnd` / `whileBusy` (počítadla pro každý druh, třídy `busy` / `busy-wait` na `<html>`, CSS `cursor … !important` pro všechny prvky), `nextPaint` (rAF + setTimeout – blokující práce začne až po vykreslení kurzoru), `openText` (obal `loadGpxText` pro UI; `loadGpxText` zůstává synchronní pro testy), `openFromUrl` → `openFromUrlNow`, `generateTurns` → `generateTurnsNow`, `planPump` s try/finally.
- Chyba nalezená testem a opravená: obal `planPump` další `await` vrstvou odložil `p.busy = false` o mikroúlohu → klik ve stejné úloze (test) se ztratil. Smyčka zůstala v jedné funkci.
- Testy: nová sada `busy.json` (6 kroků: Open URL i s chybou, otevření souboru – kurzor dřív než práce, Generate turns, plánovač s pozdrženou odpovědí, Follow roads). Všechny sady 254/254. Cache v82.

### Cyklus 58 – přichycení trasy k cestám (2026-11-14)
- Podnět uživatele: `samples/UTMB_2026_25e2a492e6.gpx` je záznam GNSS (14 084 bodů po ~12,5 m), ne trasa z mapy; generátor odboček potřebuje trasu na cestách (křižovatka do 5 m, trasa po větvi).
- Analýza: přichycení bod po bodu by dělalo zuby na křižovatkách (body před křižovatkou na příčné cestě), skákalo na sousední serpentinu a mezi body zkracovalo rohy. GraphHopper Map Matching: 1 kredit / 50 bodů (UTMB ≈ 280 z 500 denních), limit bodů na požadavek, jiná mapa než data generátoru → zamítnuto.
- Rozhodnutí uživatele: (1) tlačítko i volba v Settings „při otevření“; (2) přichycené části **nahradit** tvarem cest; (3) max. 25 m výchozí; (4) červeně jen části, které se nepodařilo přichytit (automaticky / tlačítkem); po novém přichycení nebo ruční úpravě modře; po uložení a novém přichycení jsou červené jen nepřichycené části.
- Implementace: refaktoring stahování (`fetchRouteTiles`, `fetchOverpassWays`, `tileNetwork` / `junctionsFromNetwork`, `overpassNodes` / `overpassNetwork` / `overpassJunctions`, pás `corridorM`); `loadRoadNetwork` (síť v paměti, `roadNetCache`), `stitchNetwork`, `roadGraph`, `roadCands`, `roadDijkstra` / `roadDistTo` / `roadPath`, `matchLine` (Viterbi: cena 0,5·(d/7 m)² + |po síti − v záznamu| / 5 m), `snapRouteText`, `snapRouteToRoads`, `snapRoadsOnOpen`, `redParts`, `applyRed`; `gpx.redLines` v historii Undo/Redo (`commitEdit(…, { red })`) a v relaci. Po přichycení se křižovatky pro novou trasu spočítají ze stejné sítě a uloží (Generate turns nic nestahuje).
- Zjištění při ladění (Vracov, skutečné UTMB): (a) síť z dlaždic je na hranicích dlaždic přerušená – generátor dlaždic zjednodušuje čáry v každé dlaždici zvlášť, takže tatáž cesta nemá v přesahu společný bod; i v OSM cesta někdy končí pár metrů od jiné → `stitchNetwork`: volný konec čáry se připojí k úseku jiné čáry do 3 m (i k překrývající se čáře se společným vzdáleným uzlem), jen pro přichycení, křižovatky dál z nesešité sítě; (b) kandidáti na překrývajících se čarách téže cesty se nesmí slučovat (spojené bývají jen na jednom konci) – slučují se jen na úsecích se společným uzlem; (c) rozkmit záznamu na místě dával zuby tam a zpět 2–5 m → otočky tam a zpět kratší než 15 m se odstraní (delší odbočka zůstane).
- Výsledek na UTMB (skutečné dlaždice OpenFreeMap, ruční ověření): 103 dlaždic, stažení + přichycení 4,7 s, 173,0 ze 174,4 km na cestách, 1,37 km v 15 červených úsecích (10× body 25–69 m od cest, 6× krátká spojnice 30–46 m bez cesty po síti), 14 084 → 11 999 bodů; Generate turns pak bez stahování 424 odboček (na nepřichyceném záznamu 340). Opakované přichycení změní ~20 bodů z 12 000.
- Rozhodnutí Claude: přichycení po otevření počká na konec úlohy s předchozím souborem; řetěz kratší než 3 body se nepoužije; síť v paměti se drží i pro původní trasu (Undo → nové přichycení bez stahování).
- Testy: nová sada `roadsnap.json` (13 kroků, záznam GNSS vyrobený z trasy Vracov 5,5 km: body po 10 m, rozkmit ±8 m, objížďka 80 m přes pole), `generator.json` (seznam polí generátoru bez `set-roadsnap-max`). Všechny sady 267/267. Cache v83.
- Potvrzeno uživatelem 2026-11-14 („snap to route funguje výborně“).

### Cyklus 59 – přesýpací hodiny při výpočtu odboček (2026-11-14)
- Požadavek uživatele: čekací kurzor i při vytváření odboček – u dlouhých tras to chvíli trvá.
- Příčina: Generate turns sice od cyklu 57 nastavoval `progress`, ale když jsou data cest už v paměti / v prohlížeči, výpočet (`computeTurns`) a zápis (`applyTurns` + překreslení) běžely hned bez vykreslení – prohlížeč kurzor nestihl ukázat, a `progress` (šipka) navíc neříká, že stránka nereaguje.
- Řešení: `generateTurnsNow` načte data (`loadJunctions`, kurzor `progress`), pak text „Finding the turns…“ pod tlačítkem, kurzor `wait`, `nextPaint()` a teprve potom výpočet a zápis. Rozhodnutí Claude: stejně Snap to roads – výpočet přichycení s `wait` (dřív `progress`). `proposeTurns` beze změny (používají ho testy).
- Testy: `busy.json` (výpočet odboček s uloženými daty: v okamžiku výpočtu `busy-wait` už vykreslený), `roadsnap.json` (totéž pro přichycení). Všechny sady 269/269. Cache v84.
- Potvrzeno uživatelem 2026-11-14. Otevřené dlouhodobé testy (hodinky aj.) zůstávají otevřené.

### Cyklus 60 – bez hlášky o převodu (2026-11-14)
- Požadavek uživatele: zprávu „The file was converted to the format for Suunto watches, so that the watch announces the waypoints correctly. Save it to keep the result.“ úplně odebrat.
- Implementace: zrušeno `CONVERSION_MSG` a `announceConversion` (otevření souboru, Open URL, sdílení, obnova relace); `snapOnOpen()` hlásí jen přichycení waypointů. Převod sám a označení *Modified* zůstávají. Hláška o převodu kódování na UTF-8 při uložení zůstává (jiná věc).
- Testy: `editing.json` (3 kroky) a `shared.json` (1 krok) teď ověřují, že se hláška neukáže. Cache v85.
- Potvrzeno uživatelem 2026-11-14.

### Cyklus 61 – víc waypointů na jednom místě (2026-11-14)
- Požadavek uživatele: na místě s víc pokyny (dvě odbočky tam a zpět) je vidět jen ikona posledního – dočasné řešení, teď udělat pořádně. Návrh uživatele: V se spodním vrcholem v místě, na horních koncích malé panely s pořadovým číslem průchodu a ikonou; víc ikon do kruhu (z V hvězda), když se nevejdou, větší poloměr; 1 úplně nahoře, dál po směru hodinových ručiček.
- Vyjasnění (odpovědi uživatele): (1) všechny waypointy na stejných souřadnicích (odbočky i body zájmu), start a cíl ne, Crossroads v odznaku odbočky ne; (2) dva = V (1 vlevo, 2 vpravo), od tří rovnou kruh s 1 nahoře; (3) číslo = číslo průchodu místem, jen když jím trasa vede víckrát (stejný průchod = stejné číslo); (4) klik na panel vybere, tažení přesune; (5) **hvězda jen po kliknutí**, jinak sbalená ikona – tmavé kolečko s počtem („balíček“); (6) rozbalí se klikem nebo výběrem jejího waypointu (seznam), sbalí klikem mimo, Esc, zavřením editoru nebo výběrem waypointu jinde; rozbalená nejvýš jedna.
- Implementace: `buildStars` (po vykreslení waypointů; skupiny podle `ptKey`, číslo průchodu z `targetPasses` a `item.place` = bod trasy waypointu, u bodů trasy s názvem / typem jejich index), `starIcon` (sbalená: `.wpt-stack`; rozbalená: SVG s čarami a středem `.hub`, kontejner bez událostí myši), `panelIcon` (značka waypointu zůstává na místě, ikona posunutá přes `iconAnchor`, popisek přes `tooltipAnchor`), `setOpenStar`, `toggleStar`, `wptScreenPos`, `nearestStarPx`; `iconFor` schová waypointy sbalené skupiny; `selectWpt` / `deselectWpt` / Esc / klik do mapy / kurzor ukazováček; tažení panelu počítá cíl s posunem ramene.
- Rozhodnutí Claude: rameno 58 px, V ±40° od svislice (±30° bylo moc úzké), u kruhu poloměr tak, aby středy sousedních panelů byly aspoň 58 px od sebe (9 waypointů → 85 px); panel s číslem = bílý štítek s číslem a barevným kolečkem ikony, bez čísla jen kolečko; velikost v pixelech nezávislá na přiblížení.
- Testy: nová sada `stars.json` (10 kroků), `categories.json` (barvy značek: skupinu před čtením rozbalit, vzorek `roundabouts-and-pois.gpx` má dvě odbočky na kruhovém objezdu tam a zpět). Runner: volitelný klíč kroku `shot` (snímek PNG pro ruční kontrolu). Všechny sady 279/279. Cache v86.
- Test uživatele (2026-11-14): pro dvě odbočky na jednom místě funguje dobře, víc zatím nezkoušel. Výhrada: kolečko „balíčku“ v pozadí působí větší než to v popředí → odebráno, zůstává jen tmavé kolečko s počtem (v87).
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 62 – Debug turns (2026-11-17)
- Podnět uživatele: hlášení chybějící TbT instrukce od jiného uživatele (snímek mapy, bez souřadnic). Místo dohledávání míst dát uživatelům rozbor jako dřív SVG „Brno Test 1 – bod 9“ (`docs/dev/img/brno-test1-bod9.svg`): Settings → checkbox *Debug turns* (výchozí vypnuto), po kliknutí na odbočku výřez vektorové mapy s trasou a úhly v postranním panelu.
- Vyjasnění (odpovědi uživatele): (1) karta u **jakéhokoli waypointu na bodu trasy** (u chybějící odbočky si uživatel na místo přidá waypoint); (2) kreslit **jen to, co vidí generátor** (uzel + větve přes body 5/10/20 m z uložených dat, nic se nestahuje); (3) obsah: rozbor pravidel včetně osudu kandidáta v generátoru, **Copy report**, **Download SVG**.
- Implementace: `turnInstruction(…, why)` a `junctionTurn(…, why)` doplní mezivýsledky (úhly větví od příjezdu `rel`, odjezdová / příjezdová větev, blízké větve) a text pravidla, které rozhodlo (u „pokyn netřeba“ i důvod: křižující cesta, ostřejší větev mimo Bear, žádná větev do Fork); `computeTurns({ trace })` zapíše všechny kandidáty s osudem `added / start / end / jog / spacing (+ by) / kept (+ kept)`, výsledek se nemění (test). `turnDebug(w)` – křižovatky do 35 m (+ předstih) od waypointu, průchody v okně ±35 m po trase, Generate turns nanečisto (`debugTrace`, výsledek v paměti do změny textu / nastavení / dat); `debugSvg` – 320 px, sever nahoře, měřítko, větve šedě (čárkovaný střed), trasa průsvitným pásem s osou, šipkami a body (všude, kde zasahuje do výřezu – i druhý průchod tam a zpět), příjezd / odjezd zeleně se šipkami, nepoužitá křižovatka červeně / šedě (vzdálenost od trasy), plné popisky větví jen u hlavní křižovatky (nejblíž po trase), u ostatních jen písmena; `renderDebugCard` pod editorem (`#editor-slot`), `debugReport` (verze z cache SW, soubor, waypoint, nastavení, zdroj dat, u každé křižovatky souřadnice a směry větví v 5/10/20 m, body trasy kolem), `copyText` (schránka, záložně `execCommand`). Poznámka u křižovatky, kterou trasa projíždí ještě jindy („select a waypoint on that pass“).
- Rozhodnutí Claude: písmena větví a, b, c… v pořadí dat (shodně v obrázku, textu i reportu); úhly v textu = hodnota, se kterou pravidla počítají (z 5/10/20 m vybraná podle role větve); pevné barvy obrázku (bílé pozadí, i v tmavém režimu a ve staženém SVG); „similar“ = do 60° (NEAR_BRANCH_DEG).
- Zjištění při ověření: bod zájmu do minimálního rozestupu od křižovatky odbočku potlačí (zachovaný waypoint chrání okolí) – karta to ukáže („the waypoint … (this waypoint) is closer than the minimum spacing“). Na snímku od uživatele leží oranžový bod pár metrů za křižovatkou – možná příčina.
- Trasa uživatele „Route 2026-11-17“ (`samples/Route 2026-11-17 err1.gpx`, odbočka, krátká odbočka tam a zpět s U-turn, druhý průchod křižovatkou): chybí Turn left při druhém průchodu. Příčina: `junctionPasses` dělí průchody podle **úseků** trasy do 15 m od křižovatky; všechny 4 úseky mají bod trasy přímo v křižovatce → jeden průchod (s = 82 m), druhý (s = 221 m) se nevyhodnotí. Oprava v cyklu 63.
- Testy: nová sada `debug.json` (15 kroků, vlastní fixture `vracov-5km-snapped.gpx`). Celá sada nejdřív 279/294: commit uživatele 47b405a přichytil `samples/Vracov 5km.gpx` k cestám a 15 testů na něm stálo (s původním vzorkem 294/294) → testy teď používají kopii původního vzorku `tests/fixtures/vracov-5km.gpx`. Všechny sady 294/294. Cache v88.

### Cyklus 63 – druhý průchod křižovatkou u krátké odbočky tam a zpět (2026-11-17)
- Hlášení uživatele: trasa „Route 2026-11-17“ (`samples/Route 2026-11-17 err1.gpx`, 5 bodů: Begin → křižovatka 82 m → otočka 152 m → křižovatka 221 m → End) – při druhém průchodu křižovatkou chybí Turn left. Rozbor v cyklu 62: `junctionPasses` dělil průchody po celých úsecích do 15 m; všechny 4 úseky začínají / končí v křižovatce → jeden průchod (82 m), druhý se nevyhodnotil.
- Rozhodnutí uživatele: opravit jako samostatný cyklus („uvidíme, jak se to bude chovat“).
- Oprava: průchod = souvislá část trasy uvnitř kruhu 15 m; úsek, jehož počáteční bod leží mimo kruh, začíná nový průchod (trasa kruh mezitím opustila). Platí pro generátor, nápovědu v editoru i Debug turns.
- Ověřeno se skutečnými dlaždicemi OpenFreeMap (headless Chrome): průchody 82 a 221 m, Turn left (−96°) / U-turn / Turn left (−89°), Debug turns u obou odboček uvádí druhý průchod.
- Testy: `tiles.json` +3 kroky (fixture `spur-uturn.gpx` = soubor uživatele, modelová křižovatka s větvemi z dlaždic: dva průchody, zápis Turn left / U-turn / Turn left na stejných souřadnicích v pořadí trasy, opakované generování beze změny, Debug turns). Všechny sady 297/297. Cache v89.
- Potvrzeno uživatelem 2026-11-17 (cykly 62 i 63: „debug informace ke TbT generátoru jsou OK, odbočka také vznikne“).
- Uzavřeno uživatelem 2026-11-20: GPX i FIT se generují správně; mají-li hodinky v takovém místě problém s navigací, je to problém hodinek a ten neopravíme. Test na hodinkách až jindy.

### Cyklus 64 – měřítko mapy (2026-11-17)
- Požadavek uživatele: přidat do mapy měřítko („velmi to zpřehlední zobrazení“).
- Rozhodnutí Claude (bez dotazu, běžné volby): `L.control.scale` vlevo dole (pravý dolní roh má atribuce, levý byl volný), jen metrické, šířka nejvýš 120 px; klik na měřítko nepropadne do mapy (`disableClickPropagation` – Leaflet to u měřítka sám nedělá a klik na trasu přidává waypoint). Na telefonu sedí nad sbaleným spodním panelem díky dosavadnímu posunu `.leaflet-bottom`.
- Testy: `clicks.json` +2 kroky; všechny sady 299/299. Cache v90.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 65 – pokyny podle sektorů (2026-11-17)
- Požadavek uživatele: revize kritérií TbT podle obrázku 8 sektorů po 45° (otočených o 22,5°) a jeho shrnutí pravidel (E→A, E→B/H, E→C/G, E→D/F, E→E). Porovnání se stávajícími pravidly a 8 otázek; odpovědi: (1) rovně (A) žádné pokyny, Keep/Bear v zaužívaném významu; (2) úzké rozcestí v A → Keep; (3) T-křižovatka → Turn; (4) souměrné Y → Keep; (5) dvě cesty ve stejném sektoru – rozlišit ostřejší jako dosud; (6) Fork / Bear sensitivity zrušit; (7) hranice zmírnit; (8) otočka mimo křižovatku beze změny.
- První verze (tolerance jen pro ostatní cesty) porovnána s v90 na 16 trasách (75 → 58 pokynů); uživatel potvrdil zmizení Keep na rovné trase, zmírnění hranice i pro sektor trasy (Test-042 −67°, Brno---work 217 m) a Prahu 6572 m bez pokynu. Výsledek 75 → 68 pokynů, seznam v DESIGN.md → „Pokyny podle sektorů“.
- Implementace: `SECTOR_DEG`, `SECTOR_TOL_DEG`, `sectorLevel`, `sectorName`, `inSector`, `sectorType`; `turnInstruction(e, inB, J, match, why)` bez citlivosti, pravidla v `at(k)`, sousední sektor u hranice; `junctionTurn` / `computeTurns` / `suggestType` bez `sens`; Settings bez Fork / Bear sensitivity (uložené hodnoty se ignorují); Debug turns se sektory.
- Testy: `tiles.json` modelové křižovatky přepsány na tabulku sektorů (16 případů + bez dat), Okruh / Vracov / Vřesky podle nových pravidel; `generator.json` typy podle sektorů, Crossroads na nových pozicích odboček Vracov 5km (1944, 2481, 3236, 4533 m), rozestup na Vracov 5,5 km; `settings.json` (Vracov 5,5 km, uložené nastavení bez fork/bear); `debug.json` (sektory v obrázku, „none needed“ na rovné trase, rozestup 30 m na okruh-uturn: Turn right × U-turn), `roadsnap.json` (5 odboček). Všechny sady 299/299. Cache v91.
- Hlášení uživatele (UTMB 46,2 km): „Bear right“ tam, kde čekal nic nebo Keep left. Rozbor a oprava (v92): úhel z mapy jako medián dvojic 5/10/20 m místo maxima z 9 kombinací; v B/H je jiná cesta v A, ve stejném i v protějším sektoru rozcestím (Keep na stranu trasy), cesty po obou stranách → Bear. Na místě teď J1 Keep left, J2 nic. Srovnání v91 × v92 na 16 trasách: 68 → 60 pokynů (DESIGN.md). Testy: `tiles.json` modelové křižovatky (Keep místo Bear / Turn ve stejném sektoru, trasa mezi cestami → Bear, medián), Vracov 5,5 km bod 18 Keep right. Cache v92.
- Potvrzeno uživatelem (2026-12-17).


### Cyklus 66 – bez otevření z URL (2026-11-18)
- Rozhodnutí uživatele: otevření souboru z URL opustit. Odstraněno: tlačítko *Open URL*, dialog `url-dialog`, `openFromUrl`, `normalizeUrl` (github.com → raw), `fileNameFor`, parametr `?url=` při startu (teď se ignoruje), `gpx.sourceUrl` (v relaci, v panelu „Downloaded from …“), styly `input[type=url]`, zmínky v nápovědě prázdného panelu. Zůstává: Open, přetažení, Sdílet na Androidu (`?shared=1`), Otevřít v programu na počítači.
- README EN/CZ: doporučený postup krok 3 – sdílený odkaz otevřít v prohlížeči (stáhne `.gpx`) a soubor otevřít přes Open / Sdílet; odebrány odrážky Open URL a `?url=`, lišta, Data a soukromí. Cache v93.
- Testy: aplikace `openFromUrl` už nemá, ale testy ji používají k načtení souboru (~65×) → `tests/run.mjs` ji vkládá do stránky (fetch + `openText`, název souboru z adresy). Z `busy.json` odebrán krok „neplatná adresa“, krok 1 přejmenován; `offline.json` krok 4 přejmenován. Bez Node.js nespuštěno – ověřit na Linuxu.
- Ověřeno v headless Chrome: start s `?url=…` → nic se nestahuje, tlačítko a dialog nejsou, lišta Open / New route / Save, otevření souboru funguje, konzole bez chyb.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 67 – export do FIT pro Garmin (2026-11-18)
- Požadavek uživatele: uložit trasu s odbočkami ve formátu FIT pro hodinky Garmin. Upřesnění: tlačítko *Export FIT* v panelu; sport a rychlost v Settings (výchozí běh, 10 km/h); odbočky i body zájmu.
- Implementace: viz DESIGN.md (cyklus 67). `encodeFit`, `fitCrc`, `fitCourse`, `exportFit`, `fitSettings` (`addturngpx.fit`), `FIT_POINT`, `wptAlongFn` (z `wptMetrics`). README EN/CZ – nový oddíl *Garmin watches (FIT)*. Cache v94.
- Ověřeno: oficiální dekodér FIT SDK (stažený do scratchpadu) soubor přečte bez chyb, CRC v pořádku; názvy bodů původně oříznuté na 15 znaků (pole 16 B) → pole 32 B. UI na 1100 px. Automatické testy pro FIT chybí (TODO na Linuxu).
- Hlášení uživatele (2026-11-18): Garmin Connect po importu FIT ukazuje jen začátek a konec. Soubor odpovídá pořadí zpráv z Garminova návodu; sjednoceno se vzorem (čas a vzdálenost bodu kurzu = záznam trasy, bez message_index), v95. Čeká na test přes USB / Garmin Connect.
- Garmin Connect (web i Android) odbočky zahazuje (test A/B, rešerše – DESIGN.md). **Test USB (2026-11-19): funguje** – kurz v hodinkách, na mapě vzdálenost k další odbočce; v mobilní aplikaci kurz z USB není. Test s ručně přidanou odbočkou *Sharp right* 114 m od startu: hodinky ukázaly správnou ikonu i vzdálenost → **odbočky z AddTurn hodinky Garmin převezmou (potvrzeno uživatelem 2026-11-19)**. Zbývá celá trasa při běhu. README EN/CZ a nápověda v Settings: do hodinek přes USB (GARMIN/NewFiles), Garmin Connect odbočky zahodí (v96).

### Cyklus 68 – verze v liště aktualizace a v Settings (2026-11-19)
- Požadavek uživatele: v liště „New version available“ ukázat nainstalovanou a novou verzi („verze1 → verze2“), v Settings nainstalovanou verzi.
- Implementace: `sw.js` odpovídá na zprávu `{type:"version"}` portem `MessageChannel` verzí = `CACHE_NAME` bez předpony. Stránka (`swVersion`, `showVersions`, `appVersion`, `newVersion`) se ptá svého workeru hned při startu (po převzetí novým workerem už starý neodpovídá), při prvním spuštění po `controllerchange`; novou verzi zjistí po `controllerchange`. Lišta: druhý řádek „v96 → v97“ (šedě, pod textem – na telefonu se jinak lámalo na 3 řádky), Settings dole „AddTurn GPX version v96“, před Reload „(v97 after Reload)“. Bez service workeru (file://) se verze neukazuje. README EN/CZ. Cache v97.
- Celá sada testů: 296/298 – obě chyby z cyklu 67 (testy nepočítaly s tlačítkem *Export FIT* v `roadsnap.json` a s polem `set-fit-speed` v `generator.json`), opraveny → **298/298**.
- Testy: `offline.json` kontroluje verzi v Settings po startu, „v… → test-next“ v liště a Settings po aktualizaci a „test-next“ po Reload. Ověřeno snímky na 360 a 1100 px.

### Cyklus 69 – obrácení trasy (2026-11-19)
- Požadavek uživatele: tlačítko, které obrátí trasu; jsou-li odbočky, přegenerovat je i s Crossroads; k názvu „reversed“, u obrácené trasy příponu odebrat, jen když je na konci přesně tak. Upřesnění (otázky): Save po obrácení do nového souboru; bez dat o cestách trasu neobracet.
- Implementace: viz DESIGN.md (cyklus 69). `reverseRoute`, `reverseRouteText`, `reorderSlots`, `reversedName`, `routeElement`; tlačítko `btn-reverse` před Edit route, `renderGenButton` (Generating… jen u Generate turns bez `task`). README EN/CZ – oddíl *Reversing the route* / *Obrácení trasy*. Cache v98.
- Testy: nová sada `tests/reverse.json` (8 kroků), `roadsnap.json` – pořadí tlačítek. Celá sada **306/306**. Snímky panelu na 360 a 1100 px.

### Cyklus 70 – menu File a Route (2026-11-19)
- Požadavek uživatele: tlačítek je moc, udělat menu *File* (New, Open, Save, Save as…, Export FIT) a *Route* (Snap to roads, Generate turns, Edit, Reverse route); pole Route name zůstává v panelu. Návrh přijat s doplňky: **Save zůstává i jako tlačítko v liště**, do File přibývá **Close** (křížek v panelu zůstává), odkaz na README do menu nedávat (není kam vést). Názvy *New route…*, *Edit route*, *Export FIT (Garmin)*.
- Lišta: `File ▾ | Route ▾ | Undo | Redo | Save | ⚙ | panel`. Na telefonu menu bez šipky, ostatní tlačítka jen ikony; vejde se od 320 px.
- Implementace: viz DESIGN.md (cyklus 70). Položky menu jsou tlačítka s původními id (`btn-new`, `btn-open`, `btn-fit`, `btn-snap-roads`, `btn-generate`, `btn-edit-route`, `btn-reverse`) a nová `menu-save`, `btn-save-as`, `btn-close`; posluchače jednou při startu, stav v `updateMenus` (volá `renderPanel`, `renderGenButton`, `updateSaveButton` a otevření menu). Z panelu souboru zmizel blok `file-actions`, průběh `gen-progress` zůstal. README EN/CZ (lišta, odkazy *File → …*, *Route → …*), nápověda v Settings u Snap to roads, hláška u sdílení bez souboru. Cache v99.
- Testy: nová sada `tests/menus.json` (7 kroků: položky bez souboru a se souborem, přepínání a zavírání, klávesnice, zaškrtnutí Edit route, klik do mapy jen zavře menu, Close souboru i plánování, telefon 320 px); upraveny `roadsnap.json` (pořadí v menu Route), `generator.json`, `reverse.json`, `routeedit.json` (`aria-checked`), `planner.json`, `shared.json` (text hlášky). Celá sada **313/313**. Snímky na 1200 a 360 px.
- Potvrzeno uživatelem (2026-12-17).

### Úklid TODO a test kliček (2026-11-20)
- Uživatel uzavřel cyklus 63 (GPX i FIT jsou správně, problém hodinek neopravíme, test na hodinkách až jindy), sledování falešných Keep left/right (podle jeho zkoušek OK) a úkol s časovým limitem pro `openFromUrl` (otevření z URL zrušeno cyklem 66).
- Úkol „Doplnit automatické testy“: testy citlivosti Fork / Bear škrtnuty (zrušeno cyklem 65), testy kliček (cyklus 51) doplněny na přání uživatele, i když algoritmus považuje za hotový (ochrana před regresí).
- Test: `tiles.json`, krok „Jogs“ – modelové křižovatky předané přímo `computeTurns`, trasa doprava a o 25 m dál doleva, rozestup 40 m: bez cesty rovně z první křižovatky žádný pokyn (osud *jog*), s cestou rovně oba, rozestup 20 m oba jako běžné odbočky, trasa za kličkou o 45° jinam → klička neplatí, rozestup nechá Keep left at fork. Ověřeno, že bez podmínky „cesta rovně“ test selže. Kód aplikace beze změny (bez nové verze `sw.js`). Všechny sady **314/314**.

### Cyklus 71 – křižovatka vedle trasy a rozcestí u otočky (2026-11-20)
- Hlášení uživatele: report Debug turns z trasy „Route 2026-11-20“ (uložena jako `samples/Bzenec err1.gpx`) – waypoint Keep left at fork mimo střed růžice. Rozbor: pokyn z uzlu J2 na souběžné cestě 3,7 m od trasy, skutečné rozcestí J1 je 5 m před vrcholem otočky a slilo se s ní do jednoho průchodu (U-turn). Strana vyšla náhodou.
- Rozhodnutí uživatele: A (nebrat uzly na souběžné cestě) ano; B – u otočky těsně za rozcestím zapsat **U-turn i Keep left**; minimální rozestup se chce časem zrušit (v poli 2 křižovatky ~8 m od sebe, obě potřebovaly pokyn) – v tomto cyklu jen výjimka pro otočku, zrušení samostatně (TODO).
- Měření před volbou hranice (226 průchodů skutečných tras, živé dlaždice): pevná hranice „body větve v 10 a 20 m do 2 m od trasy“ by ve městě vyřadila i uzly přímo na trase → kontrola jen u uzlů dál než 1 m od čáry a relativně k jejich vzdálenosti (bod větve v 10 m nejvýš o 1 m dál). Podrobnosti v DESIGN.md → „Křižovatka vedle trasy a rozcestí u otočky“.
- Implementace: `junctionPasses` dělí průchod i na otočce uvnitř kruhu (`lo` / `hi`), `routeTurnAtS` a `routeBranches` měří jen do vrcholu, `junctionTurn` – kontrola uzlu vedle trasy (`JUNCTION_ON_M`, `BESIDE_CHECK_M`, `BESIDE_GROW_M`, `routeDistNear`, `destPoint`), `computeTurns` – kandidáti se stejným `tip` bez rozestupu, Debug turns – řádek o otočce. README EN/CZ. Cache v100.
- Srovnání HEAD × nová verze na 20 trasách: změna jen Bzenec err1 (Keep left 133 m → 119 m v J1) a UTMB; přichycený UTMB 309 → 308 (83,16 km: uzly na souběžných chodnících 3,3 / 2,8 m vedle trasy už nerozhodují).
- Testy: `tiles.json` +4 kroky (fixture `bzenec-err1.gpx` = soubor uživatele, stávající dlaždice 8977/5628: tři pokyny, rozdělený průchod J1, J2 zamítnut, opakované generování beze změny; Debug turns; modelový uzel vedle trasy; modelové rozcestí za otočkou). Ověřeno, že bez obou změn 4 kroky selžou. Všechny sady **318/318**.
- **Doplnění (v101):** test uživatele na upravené trase s vrcholem otočky přímo v uzlu – Keep left chyběl (ne kvůli rozestupu: obě poloviny průchodu měly k vrcholu 0 m a zahodily se); ruční klik dal Bear left jen z úhlu čáry. Návrh Claude přijat: cesta zpět se posoudí, jako by trasa přijela z druhé strany cesty, po které do uzlu dojela (ta je jiná cesta) → Keep left at fork; umístění 4 m za otočkou (návrh uživatele, rozlišení GNSS). `backAtTip`, `TIP_GAP_M`, `suggestType`, Debug turns („route came in, now another way“). Fixture `bzenec-err1-tip-at-node.gpx`, `tiles.json` +3 kroky (skutečné dlaždice, Debug turns, model: jiná cesta → Keep left, stejná cesta → Keep right, T → jen U-turn). Srovnání HEAD × v101 na 22 trasách: změna jen u této trasy. Cache v101. Všechny sady **321/321**.
- **Oprava šipky (v102):** uživatel (screenshot Na Luži) – Keep left at fork vygenerován správně, ale šipka natočená podle cesty tam: `incomingBearing` měřil příjezd 15 m zpět přes vrchol otočky. Měření teď končí na otočce (úsek proti příjezdu ≥ 150°). Testy: kontrola šipky v obou krocích Bzenec (bez opravy −171° a −148°). Cache v102.
- **Oprava Snap to roads (v103):** uživatel – podivný U-turn na UTMB 3,93 km. Klička vznikla při přichycení (přejetí uzlu o 9 m a návrat po téže čáře, dvě čáry přes sebe spojené jen v uzlu), surový záznam ji nemá. `snapRouteText` nově vynechá vrchol takového přejetí (`ROAD_SPIKE_ON_DEG`). UTMB: 41 bodů méně, jediná změna v pokynech je zmizelý U-turn. Test `roadsnap.json` +1 krok (fixture `utmb-3.9km.gpx`, 4 dlaždice OpenFreeMap; bez opravy U-turn na 392 m). Cache v103. Všechny sady **322/322**.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 72 – kontrola jednoznačnosti pokynu, zatím diagnostika (2026-11-20)
- Podnět uživatele: UTMB 172,6 km – *Turn right* na křižovatce v zatáčce, kde odbočka „doprava“ je pro jdoucího pokračováním zatáčky a *Turn right* by vztáhl k ostřejší cestě. Data mapy: příjezd po tracku, track pokračuje ostře doprava, trasa přechází na pěšinu. Uživatel nechce rozlišovat druh cesty. Můj návrh (ignorovat opačnou stranu při stočeném příjezdu) nahradil konceptem konečné kontroly jednoznačnosti; postup (nejdřív diagnostika, přehled, pak nápravy) schválen.
- Implementace: `turnCheck` (model vnímání: směry v 5 m proti příjezdu v 5 m, vnímané rovně o 30° před další), výsledek v `junctionTurn` (`r.check`), řádek „Check (diagnostic only…)“ v Debug turns (panel i Copy report). Pokyny se nemění. README EN/CZ. Cache v104. Všechny sady **323/323**.
- Přehled po 18 trasách: UTMB 31 označených z 308 pokynů, Brno---work 2, Vracov 5km 1, ostatní 0 – tabulka v DESIGN.md → „Kontrola jednoznačnosti pokynu“. Čeká na rozhodnutí uživatele o nápravách.
- Test: `tiles.json` +1 krok (modelové křižovatky: zatáčka UTMB 172,6 km → unneeded, rovné „T“ → ok, dvě cesty vpravo → confusable, chybějící pokyn → missing; řádek v Debug turns); `debug.json` – text křižovatky hledá řádky podle obsahu, kontroluje i řádek kontroly.
- **Nápravy (v105, rozhodnutí uživatele 2026-11-20):** kontrolní místa – Vracov 3,24 km a UTMB 172,6 km bez pokynu, UTMB 51,8 km nic, UTMB 4,11 km (výjezd z kruhového objezdu) Turn right. Nižší náskok sám nestačí (úzká rozcestí, ramena „T“) → pravidlo „bez pokynu“: trasa nejméně zalomená, nejvýš 67,5°, aspoň 20° před další, ostatní aspoň 60° stranou (uživatel zvolil 60° ze 60 / 45°); *missing* → doplnit pokyn podle vnímaného úhlu; *confusable* a ostatní *unneeded* jen diagnostika. Kruhové objezdy uživatel řešit nechce (TODO zamítnuto). Implementace v `turnCheck` (`remedy`) a `junctionTurn` (typ a dovětek pravidla), Debug turns (*dropped* / *added*). README EN/CZ (odstavec „Check of the instruction“). Cache v105.
- Dopad na 23 trasách: UTMB −26 / +2 (dva Turn right dřív potlačené rozestupem kvůli zmizelému sousedovi), Brno---work −2, Test-042 −1 (Left turn 1,45 km, trasa −67°), Vracov 5km −1 (3,24 km); ostatní beze změny – podrobně v DESIGN.md. Testy přizpůsobeny (Vracov 5km má 3 odbočky, vracov-5.5km 4, kontrola s nápravami). Uklizeny pomocné soubory `chk2.js` / `chk2.json`, které jsem omylem nechal v kořeni projektu.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 73 – šipky mezi odbočkami a zámek pozice panelu (2026-11-20)
- Požadavek uživatele (lepší obsluha): šipka dolů / nahoru = další / předchozí odbočka, v seznamu udržet vybranou vidět; posune-li uživatel panel na editor nebo Debug turns, pozice panelu se drží i při šipkách a výběru z mapy; tento skrytý režim ukončí výběr ze seznamu.
- Analýza konfliktů (před implementací): Leaflet posouvá mapu šipkami, když má fokus (po kliknutí do mapy) → šipky zachytit dřív (capture na `window`, `stopPropagation`); prohlížeč roluje panel šipkami → `preventDefault`; menu File/Route, textová pole, Settings, dialogy, Edit route, plánovač → šipky ignorovat; výběr z mapy dnes posouvá seznam (`scrollIntoView`) – právě to uživatele vracelo z Debug turns; editor má u různých bodů různou výšku a scroll anchoring by panel posunul → pozici obnovit výslovně a anchoring při zámku vypnout.
- Rozhodnutí uživatele: z bodu zájmu skočit na nejbližší odbočku; na konci zůstat; mapa jako výběr ze seznamu (střed, zoom ≥ 15); zámek začne **jen posunem uživatelem** (ne kliknutím do editoru), pokud je pak vidět editor / Debug turns; konec i zavřením editoru (Esc, klik do prázdné mapy) a posunem editoru mimo dohled.
- Implementace: viz DESIGN.md → „Šipky mezi odbočkami a zámek pozice panelu“. README EN/CZ (tabulka klávesových zkratek + odstavec o zámku). Cache v106.
- Testy: nová sada `tests/keys.json` (15 kroků). Pozor: v headless Chrome nemá dokument fokus, Leaflet proto nedostane `focus` mapy – test ji vyvolá ručně (`FocusEvent`). Všechny sady **338/338**.

### Cyklus 74 – otočka v uzlu po jiné cestě = Sharp (2026-11-20)
- Podnět uživatele (report Debug turns, UTMB přichycená, 29,5 km): na křižovatce, kde trasa přijede po cestě a (350°) a odjede po cestě c (328°, 22° od a), dával generátor U-turn + Keep left at fork 4 m za ním; uživatel by čekal Sharp right.
- Rozbor: test otočky na čáře trasy (≥ 150°, body 5 m před / za vrcholem do 2 m) dal 1,9 m → otočka, průchod rozdělen jako v Bzenci (v101). Úhel z mapy 158° = sektor E o 0,5°. Bzenec err1 s vrcholem v uzlu je geometricky skoro stejný (cesty 18 / 9 / 20° od sebe, 162°) – rozumné pravidlo nemůže dát jiný výsledek pro oba.
- Rozhodnutí uživatele: **varianta B** – U-turn na křižovatce jen tehdy, když trasa odjíždí po stejné cestě, po které přijela; po jiné cestě Sharp left/right jedním pokynem v uzlu, i nad 157,5°. Ruší rozhodnutí z v101 pro Bzenec (vrchol v uzlu); Bzenec s vrcholem 5 m za rozcestím beze změny.
- Implementace: viz DESIGN.md → „Otočka v uzlu po jiné cestě = Sharp“. README EN/CZ (sektor E, odstavec o křižovatce u otočky). Cache v107.
- Dopad (HEAD v106 × v107, živé dlaždice, 30 vzorků ze `samples/` + 9 fixtures + UTMB přichycená s rozestupem 5 m): změna jen u Bzenec err1 (vzorek i fixture: U-turn + Keep left → Sharp right, 3 → 2 pokyny) a UTMB 304 → 303 (29,46 km U-turn + Keep left → Sharp right; 144,82 km U-turn → Sharp right – příjezd po 323°, odjezd po 298–302°, cesty 21–25° od sebe). Ostatní U-turny (skutečné otočky zpět po téže cestě, UTMB 33,25 a 52,01 km, otočky mimo křižovatky) beze změny.
- Testy: `tiles.json` – 3 kroky přepsány (Bzenec vrchol v uzlu → Sharp right, Debug turns, modelové otočky v uzlu: jiná cesta 8° → Sharp right, model UTMB 29,5 km → Sharp right, zpět po téže cestě → U-turn + Keep right, T → U-turn). Všechny sady **338/338**.
- Pozor: B platí bez ohledu na úhel mezi cestou tam a zpět – i u cest 8° od sebe (model) je to Sharp, ne U-turn.

### Cyklus 75 – minimální rozestup výchozí 0 m (2026-11-21)
- Přání uživatele (2026-11-20): v poli dvě křižovatky ~8 m od sebe, obě potřebovaly pokyn. Rozhodnutí uživatele 2026-11-21: pole *Minimum spacing* zůstává, výchozí **0 m**; začátek a konec trasy se berou jako pokyny → omezení u nich dává tatáž hodnota (0 = žádné); ochranná zóna zachovaného waypointu (bod zájmu, ručně upravená odbočka) **4 m**.
- Implementace (`computeTurns`): `TURN_SPOT_M` = 4 m – kandidáti blíž po trase = jedno místo (dva uzly jedné křižovatky, otočka z křižovatky i z tvaru trasy) → jeden podle priority; stejná zóna kolem zachovaných waypointů. Obojí `max(spacing, 4)`, takže rozestup 15 m dá staré chování. Begin/End jen podle rozestupu (vzdušnou čarou jako dřív). Klička (cyklus 51) má vlastní okno `JOG_GAP_M` = 15 m (nebo rozestup, je-li větší). Bariéra předstihu začíná na rozestupu (0 = začátek čáry). Pole Settings min. 0 m, nápověda. Debug turns: „less than 4 m away (one spot)“ místo „closer than the minimum spacing“, když platí 4 m. README EN/CZ. Uložené nastavení v prohlížeči (spacing 15 uložené s jakoukoli změnou generátoru) zůstává – uživatel si ho přepne ručně.
- Dopad (rozestup 15 × 0, živé dlaždice, 16 vzorků + 6 fixtures): změna jen UTMB 190 → 197 (+7: 4,03 km Left + Left 4,7 m od sebe, 4,07 km Right + Right 14,5 m, 32,95 km Right 10,3 m od Left, 36,21 km Left 14,8 m od Keep left, 66,50 km Left 12,1 m od Keep left, 67,24 km Right 13,6 m od Keep right, 145,52 km Keep left 11,0 m od Keep left). Ostatní trasy (Brno, Vracov, Vřesky, Bzenec, Praha, test51, komoot…) beze změny.
- **Otevřené:** UTMB 4,03 km – dvojice Turn left 4,7 m od sebe je ve skutečnosti jedna odbočka: J1 (křížení, uzly 4,8 m od sebe) má jako odjezd trasy cestu b 68° souběžnou s cestou c 65° z J2, na kterou trasa skutečně odbočí; trasa přes J1 jede rovně. 4 m ji nesloučí. Čeká na rozhodnutí uživatele.
- Testy: `tiles.json` +2 (UTMB 3,9 km: výchozí 0 → 4 pokyny, rozestup 15 → 2 s osudem spacing; bod zájmu 6 m před odbočkou ji nezastaví, 2 m ano, při 15 m i 6 m); upraveny `settings.json`, `debug.json`, `generator.json` (výchozí 0, texty), `roadsnap.json` (UTMB přejetí uzlu s rozestupem 15 m výslovně). Všechny sady **340/340**. Cache v108.
- Potvrzeno uživatelem (2026-12-17).

### Cyklus 76 – trasa vede po cestě, na které leží (2026-11-21)
- Volba uživatele C k otevřenému bodu cyklu 75 (UTMB 4,03 km, dva Turn left 4,7 m od sebe): opravit příčinu. J1 (křížení) – trasa jede 4,8 m rovně po cestě d k J2 a tam odbočí vlevo na cestu souběžnou s cestou b z J1 (68° / 65°). `routeBranches` vybírá větev podle směru trasy v 10 a 20 m (cyklus 47) → b, i když bod b 5 m od uzlu leží 4,5 m od trasy a bod d 0,5 m.
- Pravidlo (`routeBranches`, jen uzel na trase do `JUNCTION_ON_M` 1 m): vybraná větev (odjezd i příjezd) se ověří bodem 5 m od uzlu proti trase 30 m za / před uzlem (`routeDistRange`, jen do vrcholu otočky). Dál než `FOLLOW_OFF_M` = 3 m a jiná větev (ne ta druhá z dvojice příjezd / odjezd) do `FOLLOW_ON_M` = 1 m → platí ta jiná (nejbližší). Nevybere-li úhel žádnou větev, nic se nedoplňuje.
- Měření (generátor HEAD × nové, rozestup 0, živé dlaždice; 16 vzorků + 6 fixtures + přichycené UTMB, Praha, brno-route):
  - Hranice 2 m: na surovém záznamu GNSS (UTMB bez přichycení) měnila pokyny kvůli šumu 2–3 m (strana rozcestí 25,5 km, Sharp right → Keep left 143,4 km, Left → nic 85,2 km) → **3 m**.
  - Doplnění větve, když úhel žádnou nevybral (jen podle polohy 1 m): změnilo ověřená rozcestí Brno---work 755 / 762 m na Turn a desítky rozcestí v Praze → **nepoužito**.
  - Výsledek (3 m): vesnické a lesní trasy, Brno, Vracov, Vřesky, Bzenec, test51, komoot beze změny. UTMB surová 197 → 194 (4,03 km zdvojený Left; Keep right 92,89 a 132,62 km – záznam 3,3–3,4 m od vybrané větve, jiná do 1 m). UTMB přichycená 296 → 296 (−4,07 km zdvojený Left; +173,71 km Turn right – trasa odbočí na cestu c, dřív brána jako rovně po d, 4,8 m za ní Keep left). Praha přichycená 187 → 183: −11 zdvojených pokynů (trasa projede křižovatkou rovně a odbočí o 5–6 m dál na jiné; 8574, 3245, 9307, 8610, 7437, 4348, 11281, 2378, 12746, 9552, 8345 m), +7: 2128 Turn left (trasa zahne na sever, dřív rovně), 10331 Turn right (dřív klička Left + Right se špatným příjezdem), 1545 Turn right, dvojice 6903 Left + 6909 Right a 2695 Left + 2699 Right (přejezd na souběžnou cestu 4–6 m vedle, z první křižovatky vede cesta rovně → klička „oba“, cyklus 51). brno-route přichycená 579 m Keep right → Keep left (trasa jede po levé větvi b, 7 m dál Turn right).
- Debug turns: řádek „The route goes out / comes in along way d, not b: 5 m from the junction way b is 4.5 m from the route after it, way d 0.5 m (the direction of the route 10 and 20 m away pointed to b)“.
- Testy: `tiles.json` +1 (UTMB 3,9 km: J1 odjezd d místo b, žádný pokyn, Turn left jen na J2, Debug turns; bez pravidla selže), krok cyklu 75 upraven (3 pokyny místo 4). Všechny sady **341/341**. README EN/CZ. Cache v109.
- Ke kontrole uživatelem: Praha přichycená 6903/6909 a 2695/2699 (dva pokyny 4–6 m od sebe při přejezdu na souběžnou cestu) a UTMB 173,71 km.
- Potvrzeno uživatelem (2026-12-17).


### README – nové snímky (2026-11-21)
- Požadavek uživatele: snímky v README ukazovaly Vracov 5km se 7 odbočkami z dřívější verze (a tlačítka Open URL / New route z doby před menu). Generátor v109 dá na Vracov 5km (přichycená verze v `samples/`) jen 3 odbočky.
- Nové snímky `docs/img/` (headless Chrome, živé dlaždice OSM i data křižovatek z OpenFreeMap, v109): `overview.jpg` a `mobile.jpg` – Vřesky kopec 8km (8 odboček, „already up to date“), `generator.jpg` – Vřesky okruh 12km po smazání odboček a Generate turns („Added 19 turns“), `editor.jpg` – Turn right na Vřesky kopec 8km (po Generate turns, aby návrh v editoru bral tvar křižovatky). Pod hlavním obrázkem popisek EN/CZ, že jde o skutečné trasy u Vřesek. Aplikace beze změny, cache se nemění.

### README – nové snímky (2026-11-21)
- Požadavek uživatele: snímky v README ukazovaly Vracov 5km se 7 odbočkami z dřívější verze (a lištu s Open URL / New route z doby před menu). Generátor v109 dá na `samples/Vracov 5km.gpx` (přichycená verze) 3 odbočky: Keep left at fork, Turn left, Bear left.
- Nové snímky `docs/img/` z Vracov 5km (headless Chrome, živé dlaždice OSM i data křižovatek z OpenFreeMap, v109): `overview.jpg` a `mobile.jpg` – trasa s odbočkami ze souboru, `generator.jpg` – po smazání odboček a Generate turns („Added 3 turns“), `editor.jpg` – Keep left at fork (po Generate turns, aby návrh v editoru bral tvar křižovatky). Pod hlavním obrázkem popisek EN/CZ, co je na snímku (bez místa – přání uživatele). Aplikace beze změny, cache se nemění.

### Cyklus 77 – úhel úzkého rozcestí (2026-11-21)
- Hlášení uživatele: `samples/Route 2026-11-21 err1.gpx` / `err2.gpx` (trasa z plánovače, Begin + End), na křížení u konce (48.9627, 17.230515) Generate turns nic nevytvořilo, uživatel chce Keep left at fork. (Nejdřív jsem rozebíral rozcestí 48.962673, 17.233697, kde ručně doplnil Keep left at fork – tam ho generátor vytváří; omyl vyjasněn obrázkem.)
- Rozbor (Debug turns, živé dlaždice): trasa +13° (sektor A), pěšina +34° (H) – mimo zmírněnou hranici A (30°), trasa daleko od hranice H (pod 15°) → žádný pokyn.
- Návrh uživatele: zúžit A a rozšířit B/H. Měření (39 vzorků + fixtures, 324 odboček): A ±15° → +48 / −5, ±10° → +110 / −8 → nepoužito. Navrženo pravidlo podle rozdílu úhlu trasy a cesty: 20° → 0, 25° → +1 (UTMB 67,28 km), 30° → +5. Rozhodnutí uživatele: hranice nastavitelná, výchozí 25°.
- Implementace: Settings → Generate turns → *Narrow fork angle* (0–45°, krok 1, `set-fork-gap`, `forkGap` v `GEN_KEY`), `turnInstruction` v sektoru A: `inSector(rel, 0)` nebo |rel| ≤ 67,5° a |rel − e| ≤ forkGap; Debug turns vypisuje hodnotu v nastavení karty i reportu a pravidlo („another way leads ahead 24° from it, within the narrow fork angle 25°“). v110.
- Testy: `tiles.json` +2 (modelové křižovatky 24° / 26° / obě strany / 20° / 0; `fixtures/narrow-fork-err2.gpx` nad dlaždicemi fixtures – Keep left na křížení v generátoru i editoru, při 20° jen rozcestí 0,5 km), `settings.json` +1 (pole, meze, okamžitá změna pokynu); upraveny `settings.json`, `generator.json`, `debug.json` (forkGap v uloženém nastavení, text nastavení). Pozor: zavření Settings uloží hodnoty z polí – test musí pole vrátit na výchozí hodnotu, jinak 45° ovlivní další sady. Všechny sady **344/344**.
- Ke kontrole uživatelem: UTMB 67,28 km (45.766100, 6.838480) Keep right at fork. Zadání souřadnic s vycentrováním mapy – další cyklus po potvrzení (TODO).

### Cyklus 78 – Go to: souřadnice nebo km po trase (2026-11-21)
- Přání uživatele: místo podle souřadnic z mých poznámek / Debug turns nešlo najít (UTMB 67,28 km). Rozhodnutí uživatele (dotaz s možnostmi): tlačítko na mapě (+ Ctrl+G); zápisy desetinné stupně, km po trase i stupně / minuty / vteřiny; na místě značka + výběr waypointu do 5 m.
- Implementace: `GotoControl` (Leaflet, vlevo pod Fit route, ikona špendlíku, formulář vedle tlačítka s nápovědou a chybou), `parseGoTo` (km = samotné číslo s tečkou / čárkou, volitelně „km“; souřadnice = dvě složky, písmeno N/S/E/W před nebo za číslem určuje osu, jinak šířka, délka; ° ' ", i typografické ′ ″, minus −; minuty / vteřiny < 60, zlomek stupňů s minutami = chyba), `goTo` (km jako v seznamu: součet délek čar, `pointAtDist`; přesah do 5 m za konec povolen kvůli zaokrouhlení seznamu na 10 m; `setView` zoom ≥ 18; značka v panelu `gotoPane` z-index 590 pod waypointy; waypoint do `GOTO_NEAR_M` 5 m – u km podle vzdálenosti po trase (trasa tam a zpět), jinak vzdušnou čarou – `selectWpt(…, { from: "goto" })`, jinak se dosavadní výběr zavře; na mobilu s otevřeným editorem posun mapy o čtvrtinu výšky). Značka zmizí klikem do mapy, Esc nebo dalším Go to. Ctrl+G jen bez otevřeného Settings / menu / dialogu. Ne v plánovači a Edit route (jen vycentrování a značka). v111.
- Testy: nová sada `goto.json` (8 kroků; před `offline.json`), příkaz v CLAUDE.md a tests/README.md. Všechny sady **352/352**.

### Cyklus 79 – Begin / End místo S / F (2026-11-21)
- Dotaz uživatele: na mapě S (Start) a F (Finish), v seznamu Begin / End – nesourodé. Begin / End jsou typy (a jména) waypointů, které vyžaduje Suunto, v souboru zůstávají; písmena S / F zavedla aplikace. Rozhodnutí uživatele (z variant Begin/End + B/E, Start/Finish v aplikaci): **Begin / End + symboly**.
- Implementace: `END_SYMBOL` (bílé SVG: ▶ pro začátek, vlaječka pro konec) v `endIcon` (mapa, 20 px) i v seznamu (`.ticon.start/.finish`, 14 px); barvy beze změny (zelená / červená). Záložní popisky „Start“ / „Finish“ (značky trasy bez Begin/End, jméno chybí) → „Begin“ / „End“. Tlačítko Finish v plánovači je jiný význam (dokončit plánování), beze změny. README (EN i CZ) – legenda. v112.
- Testy: `categories.json` +1 (jména ze souboru, symboly bez písmen v mapě i seznamu, barvy, popisky). Všechny sady **353/353**.
- Snímky v `docs/img/` obnoveny (požadavek uživatele, 2026-11-21): `overview`, `generator`, `editor`, `mobile` ze `samples/Vracov 5km.gpx` stejně jako minule (headless Chrome, živé dlaždice OSM i data křižovatek z OpenFreeMap, v112) – Begin ▶ / End vlaječka, nově i tlačítko Go to. Popisky v README sedí beze změny.

### Cyklus 80 – souřadnice v seznamu waypointů (2026-11-21)
- Požadavek uživatele: u každého waypointu v panelu i jeho souřadnice, pak znovu aktualizovat README (EN i CZ).
- Implementace: pod řádkem se vzdálenostmi a výškou nový řádek `.wcoord` „48.957771, 17.209697“ (`fmtLatLng`, 6 desetinných míst, šířka, délka) – stejný zápis, jaký přijímá Go to a píše Debug turns; u všech položek včetně Begin / End a bodů mimo trasu. v113.
- README (EN i CZ): popis panelu a popisek pod hlavním obrázkem; snímky `overview.jpg` a `generator.jpg` znovu (stejný postup jako v cyklu 79), `editor.jpg` a `mobile.jpg` seznam neukazují – beze změny.
- Testy: `editing.json` +1 (souřadnice u všech položek, shodné se souborem, bod mimo trasu, text přijme Go to). Všechny sady **354/354**.

### Cyklus 81 – šipky i na Begin a End (2026-11-21)
- Požadavek uživatele: šipkami se nedalo dojít na začátek a konec trasy (v cyklu 73 se Begin/End přeskakovaly – nedorozumění při zadání).
- Implementace: `isTurnItem` → `isStepItem` (odbočky + Begin / End); ↑ z první odbočky → Begin, ↓ z poslední → End (body zájmu mezi nimi se přeskočí), na Begin / End šipka zůstane; z bodu zájmu bez další odbočky ↓ → End. v114.
- Testy: `keys.json` – kroky 1 a 2 přepsány (Begin / End vycentrované a vidět v seznamu, zůstane na nich, zpět na odbočku; bod zájmu ↓ → End), krok zámku panelu si odbočky vybírá vlastní podmínkou. Všechny sady **354/354**. README (EN i CZ) – tabulka kláves.

### Cyklus 82 – indikace zjišťování polohy (2026-11-22)
- Hlášení uživatele: po klepnutí na ikonu polohy není vidět, že se poloha zjišťuje (dosud jen ikona zprůhledněná na 50 %), ani že se to nepovedlo (jen zpráva dole). Návrh uživatele: točící se kolečko v ikoně; při chybě také indikace v ikoně.
- Implementace (`LocateControl`): stav **busy** – místo čárek zaměřovače se točí modrý oblouk (r 8, ~230°) s tečkou uprostřed (`.loc-spin`, animace `locate-spin` 0,9 s; při `prefers-reduced-motion` jen pulzuje); titulek „Finding your location… Click to cancel“, `aria-busy`. Nový stav **error** – červená (#d93025) přeškrtnutá ikona (`.loc-slash`), titulek „Location unavailable: <důvod>. Click to try again“, drží se do dalšího kliku, který zkusí znovu (v busy / on klik dál ruší / skryje). Důvod podle kódu Geolocation API (`locationErrorReason`: 1 permission denied – allow location for this site in the browser, 2 position not available, 3 timed out, 0 not supported); zpráva dole zůstává se stejným textem. Časový limit Leafletu (10 s) beze změny. v115.
- Testy: `clicks.json` – krok polohy rozšířen (spinner a skryté čárky v busy, titulky, chyba: třída, barva, přeškrtnutí, titulek i zpráva, opakování po chybě, timeout, úspěch po chybě). README (EN i CZ) – popis ikony polohy. Všechny sady **354/354**.

### Cyklus 83 – prostřední trasa bez Bear (2026-11-22)
- Hlášení uživatele: `samples/Route 2026-11-22 err1.gpx` – *Bear left* 41 m od začátku, podle uživatele by bylo lepší pokyn negenerovat. Důvod uživatele: *Bear left* se dá vyložit jako „držte se vlevo“ = na rozdvojení jít levou cestou, a to je tady špatně.
- Rozbor (Debug turns, živé dlaždice): druhá křižovatka 17 m za *Keep right at fork*; trasa −15,4° (sektor A, přesně na mezi zmírnění 7,5° → posouzena i jako B), d −46° vlevo, c +62° vpravo → pravidlo B „cesty po obou stranách, trasa je prostřední → Bear“. Kontrola z cyklu 72: *unneeded*, nezahozeno (d 46° stranou < 60°). U prostřední trasy leží na straně ohybu vždy ještě krajní cesta, takže Bear podle výkladu uživatele vždy svádí k ní.
- Měření (54 tras – vzorky, `_MERENI`, fixtures; živé dlaždice; funkce přepsané ve stránce, `index.html` beze změny): „prostřední → Bear“ zapsáno jen na 2 místech, obě přes zmírnění A→B: err1 41 m a Vracov 5km 4,53 km (všechny kopie Vracova; trasa −21°, d +34°, e −70°). Varianty: zrušit zmírnění A→B pro trasu → navíc −8 Keep na UTMB a −1 Vřesky okruh; povolit kontrole zahodit pokyn při cestách po obou stranách i pod 60° → −Keep left na křížení Route 2026-11-21 err1/err2 (potvrzeno v cyklu 77) a −1 UTMB → obě zamítnuty.
- Rozhodnutí uživatele (varianta A, 2026-11-22): když vede trasa mezi cestami po obou stranách a je ze všech nejméně zalomená, žádný pokyn – i na Vracově 4,53 km (tam je trasa jen o 13° rovnější než d; varianta B *Keep left at fork* nezvolena).
- Implementace: `turnInstruction`, sektor B/H, větev „cesty po obou stranách“: `others.every(j => |rel[j]| > |e|)` → bez pokynu s důvodem (`told`); u zmírněné hranice se důvod připojí k pravidlu A („judged as there too“), aby ho Debug turns ukázal. Bear zůstává, je-li jiná cesta rovnější než trasa. v116.
- Testy: `tiles.json` nový krok (modelové křižovatky err1, Vracov, přímo v H, rovnější cesta vpravo / vlevo → Bear, cesta jen na jedné straně → Keep, texty pravidel); úpravy po zmizení odbočky na Vracově (4 → 3 na Vracov 5,5 km, 3 → 2 na Vracov 5 km): `tiles.json` (počty, předstih, bod 28, editor 51 → 45), `generator.json` (počty, smazání 2 odboček, Crossroads), `settings.json` / `generator.json` – rozestup ověřen na Okruh U-turn se 100 m (na Vracově 5,5 km jsou odbočky 921 a 1315 m od sebe, víc než 500 m nastavit nejde), `routeedit.json`, `roadsnap.json`, `debug.json`, `reverse.json`, `keys.json` (zámek panelu na Vracov 5,5 km – potřebuje 3 odbočky). README (EN i CZ) – popis sektorů B/H. Všechny sady **355/355**.
- Potvrzeno uživatelem (2026-11-22): Route 2026-11-22 err1 – na 41 m žádný pokyn; Vracov – Bear left zmizel.

### Cyklus 84 – otevření souboru FIT (2026-11-23)
- Požadavek uživatele: asymetrie – soubor FIT umíme uložit (Export FIT, cyklus 67), ale ne otevřít.
- Implementace (podrobně DESIGN.md → „Otevření souboru FIT“): `openFile` místo `openText` pro všechny cesty otevření (Open, `<input>`, přetažení, Sdílet, Otevřít v programu); FIT se pozná podle hlavičky (`isFitData`), `decodeFit` (vlastní dekodér podle SDK: komprimované časy, big endian, pole vývojářů, víc souborů za sebou, bez kontroly CRC) → `fitToGpx` (trk + wpt) → běžný převod cizího souboru. Typy `FIT_POINT_IN` / `fitPointType` (název typu z vlastního exportu vrátí typ přesně). Název souboru `.gpx`, handle zahozen → Save do nového souboru. Výběr souboru a manifest (`file_handlers`, `share_target`) přijímají `.fit`. v117.
- Rozhodnutí bez dotazu (k potvrzení uživatelem): otevírá se kurz i aktivita z hodinek; bez hlášky o převodu (jako GPX od cyklu 60); typy bez protějšku v Suuntu → Waypoint / nejbližší typ s názvem podle významu, jen když bod vlastní název nemá; souřadnice 6 desetinných míst, 7. jen když není nula.
- Ověření na vzorcích: `samples/Vracov 5km.fit`, `_GARMIN/AddTurn test A/B.fit` (14 typů → správné typy Suunta), `_GARMIN/COURSE_531083917.fit` (export Garmin Connect: polohy shodné s jeho GPX, výška do 0,1 m).
- Testy: nová sada `tests/fit.json` (13 kroků); `run.mjs` (`openFromUrl` přes `openFile`), `busy.json` (`openFile` s Blob), `shared.json` (text „No file was received“). Všechny sady **368/368**. README (EN i CZ) – Otevření trasy, nový oddíl „Opening a FIT file“ / „Otevření souboru FIT“.
- Potvrzeno uživatelem (2026-11-23): otevření souboru FIT funguje; rozhodnutí 1–4 (i aktivity, bez hlášky o převodu, mapování typů, 6/7 desetinných míst) potvrzena.

### Cyklus 85 – bez otevřené trasy rovnou plánovač (2026-11-27)
- Požadavek uživatele (UX): když není nahraná žádná trasa (i po zavření), jít rovnou do režimu tvoření trasy; nahrání trasy v režimu tvoření ho ukončí (to už platilo: `setGpx` → `closePlan`).
- Rozhodnutí uživatele (návrh Clauda 1–5): (1) automaticky jen **s klíčem** GraphHopperu, bez něj prázdný panel s nápovědou a po uložení klíče rovnou plánovač; (2) po Discard route / Close zpět do prázdného plánovače, v něm Close a Discard route šedé; (3) nápověda k otevření souboru v kartě prázdného plánovače, titulek „New route“; (4) start: rozpracovaná trasa a relace se souborem se obnoví jako dřív, jinak prázdný plánovač; (5) dotaz na zahození až **od dvou bodů**.
- Implementace: `planIfIdle` (start, `openSharedFile`, `closeGpx`, `discardPlan`, uložení klíče), Remove key zavře prázdný plánovač, `confirmDiscard` od 2 bodů, `updateMenus` (Close), karta plánovače (nápověda, Discard route), text prázdného panelu. v118.
- Chyba nalezená testy: pozdní událost `close` dialogu potvrzení (Chrome ji posílá s dalším snímkem) po Cancel odpověděla hned následujícímu dotazu a Discard pak stránku znovu načetl (`index.html?`). V plném běhu testů se projevovala náhodně, ověřeno deterministickým scénářem. Oprava v `onClose` (dialog otevřený → ignorovat), regresní krok v `planner.json`.
- Testy: `planner.json` (Discard route s 1 / 2 body, Remove key → prázdný panel, nové kroky cyklu 85: start bez klíče / s klíčem, uložení klíče, 1 bod bez dotazu / 2 s dotazem, Close, otevření souboru, Finish + Close, Remove key s body, pozdní `close`), `menus.json` (Close v plánovači). Všechny sady **378/378**. README (EN i CZ) – oddíl o plánování.
- Potvrzeno uživatelem (2026-11-27): „funguje krásně“.

### Cyklus 86 – Begin a End ve skupině na jednom místě (2026-11-27)
- Požadavek uživatele: po *Back to start* je na místě začátku a konce vidět jen značka End, začátek trasy uživatel nevidí; vyřešit stejně jako překryv jiných waypointů (cyklus 61, kde Begin/End byly z rozhodnutí uživatele vyňaté).
- Vyjasnění: (1) Begin/End do skupiny se všemi waypointy na stejném místě – uživatel se ptal, jak se začátek může shodovat s pokynem TbT: generátor na první / poslední bod trasy pokyn nedá (potřebuje trasu před i za křižovatkou: „Too close to the start or end of the route line“, otočky jen na vnitřních bodech); shoda nastane u bodu zájmu na začátku / v cíli (soubor odjinud, přichycení do 20 m při otevření) a výjimečně u odbočky po Edit route (smazání prvního bodu posune Begin na další bod); (2) sbalená ikona s odznakem Begin (zelený ▶), bez Begin odznak End (vlaječka) – návrh Clauda, souhlas uživatele; pořadí po trase, číslo průchodu (okruh: Begin 1, End 2), Begin/End jen výběr, ne tažení, rozbalení ze seznamu / šipkami / Go to jako u ostatních.
- Implementace: `buildStars` bez výjimky pro `fixed`, `placeOf` (Begin = první bod první čáry, End = poslední bod poslední čáry, jen když na něm leží) pro průchody; `starIcon` odznak `.sbadge`; `panelIcon` pro Begin/End (`wpt-icon end-start / end-finish`, velikost jako ostatní panely); `wptZ`: Begin/End ve skupině z-index 1000 (dřív 900 → čáry rozbalené skupiny, 950, vedly přes jejich panely). v119.
- Testy: `stars.json` (krok s Begin upraven, 5 nových kroků včetně Back to start + Finish přes mock GraphHopperu), všechny sady **383/383**. README (EN i CZ) – odstavec o víc waypointech na jednom místě.
- **Rozšíření po náhledu (uživatel, 2026-11-27):** odznak jen pro Begin je logická nesrovnalost – proč ne i End a ikony ostatních waypointů? Malé ikony jsou překvapivě čitelné. → Sbalená ikona = kolečko s počtem (zůstává, rozhodnutí uživatele) a kolem něj malé ikony všech waypointů místa (14 px, symbol 9 px, odbočky natočené jako na mapě), rozmístěné stejným algoritmem jako panely (`starRing`: V ±40°, od tří kruh s 1 nahoře po směru hodinových ručiček; poloměr 19 px, sousedé aspoň 15 px od sebe → 9 ikon 22 px). Číslo výjezdu z kruhového objezdu v malé ikoně vynecháno (nečitelné), čísla průchodů jen v panelech, waypoint mimo trasu šedý s červeným okrajem, vygenerovaná Crossroads stejně jako ostatní. Náhled ve scratchpadu před implementací (podstrčená `starIcon`).
- **Oprava středů (uživatel si všiml na náhledu s 9 ikonami):** stránka má `* { box-sizing: border-box }`, takže kolečko s počtem mělo 26 px i s rámečkem a okraj −15 px ho posunul o 2 px doleva nahoru; stejně dřívější sbalené kolečko (26 px v rohu ikony 30 px) a středový bod rozbaleného V (10 px, okraj −7 px). Teď vše centrované přes `transform: translate(-50%, -50%)`; kontejner sbalené ikony bez událostí myši (jen kolečko a malé ikony), aby jeho průhledné rohy nebraly kliky trase.
- Testy: `stars.json` – počet z `.count`, malé ikony ve všech krocích cyklu 86, nový krok měří středy (kolečko na místě, kruh malých ikon soustředný, stejný poloměr, nepřekrývají se, střed rozbaleného V na místě; vše do 0,5 px). Všechny sady **384/384**.
- Potvrzeno uživatelem (2026-11-27).

### Cyklus 87 – výškový profil (2026-11-27)
- Námět uživatele: přehled o výškovém profilu – okno dole, vodorovně vzdálenost od startu, svisle výška. Nejdřív jen analýza (data už aplikace má: `<ele>` u bodů trasy, vzdálenost po trase jako v seznamu waypointů; body tras ze Suunta řídké, Vracov 5km 44 bodů ≈ 115 m/bod; měření stoupání prostým součtem a s prahem 3 m), návrh 5 kroků a 6 otázek.
- Odpovědi uživatele: pruh pod mapou (vlevo od panelu); telefon – nad sbaleným panelem, otevřený ho překryje (a na šířku skrytý, jak jsem navrhl); Route → Elevation profile + ✕, zapamatované, výchozí zapnuto; práh 3 m; bez výšky bez hlášky; všechny kroky postupně. Podrobnosti v DESIGN.md → „Výškový profil“.
- Implementace (krok 1): `#mapcol` s `#map` a `#profile`, `profileData`, `climb` (hystereze 3 m), `updateProfile` (volá `renderGpx` před panelem a před `fitRoute`), `drawProfile` (SVG, nejvýš 2 body na sloupec pixelů), `setProfileOn`, `profileBlocked` (titulek šedé položky), `ResizeObserver`; `planClimb` a `fitCourse` přes `climb`; `fitRoute` bez odsazení o sbalený panel, když je profil vidět. v120.
- Plánovač: první verze spojovala nalezené úseky do jednoho výpočtu – mock GraphHopperu začíná každou odpověď znovu od 200 m, takže na spojích vznikalo falešné klesání (4 testy `planner.json`). Skutečný GraphHopper má na společném bodu stejnou výšku, rozdíl by byl jen v okrajích prahu; ponechán výpočet po úsecích jako dřív.
- Testy: nová sada `profile.json` (20 kroků): výchozí zobrazení a rozložení (pod mapou, panel přes celou výšku, 150 px), souhrn, data (vzdálenosti = délka po trase, výšky, celá trasa, min / max, stoupání = `climb`), graf (37 bodů od okraje k okraji, nejvyšší a nejnižší bod, osa ≥ 100 m, popisky „200 m, 250 m“ a „0 km … 5 km“), `climb` na posloupnostech (šum pod 3 m, kopec, mezery), `planClimb` po úsecích, dlouhá trasa 6000 bodů (nejvýš 2 body na sloupec, špička a minimum zachované), úprava a Undo, ✕ (mapa o 150 px vyšší, uložená volba, i po obnovení stránky), znovu přes menu, zpráva nad profilem, skrytý panel waypointů (profil přes celou šířku), změna šířky okna, trasa bez výšky (žádná hláška, šedá položka s důvodem), jeden bod s výškou nestačí, každý druhý ano, bez souboru, telefon 390 × 844 (120 px mezi mapou a sbaleným panelem, měřítko nad profilem, otevřený panel ho překryje), na šířku skrytý, zpět na výšku. `menus.json` a `roadsnap.json`: nová položka v menu Route. Všechny sady **404/404**.
- README (EN i CZ): odstavec *Elevation profile* / *Výškový profil* v oddílu Obrazovka, menu Route s novou položkou. Snímky až po kroku 3.
- Potvrzeno uživatelem (2026-11-27), pokyn pokračovat krokem 2 a příležitostně opravit dolní okraj (o 2 px) a popisky výšky (aspoň dva).

### Cyklus 88 – výškový profil, krok 2: kurzor (2026-11-27)
- Zadání (krok 2 z analýzy): kurzor nad profilem (svislá čára, km / výška / sklon) a značka na mapě; klik nebo klepnutí posune mapu na místo. Drobnosti od uživatele: o 2 px větší dolní okraj; trasa 308–523 m měla na telefonu jen popisek „400 m“ – vždy aspoň dva popisky (uživatel napsal „minimum a maximum“; zvolil jsem aspoň dva kulaté popisky – přesné min / max jsou v souhrnu nad grafem, případně upravit).
- Rozhodnutí bez dotazu (k potvrzení): klik místo připíchne (zůstane po odjetí myší, jinak by uživatel místo na mapě ztratil hned, jak myší odjede z profilu do mapy); připíchnutí ruší klik do mapy a Esc stejně jako značku Go to; zoom mapy se při posunu nemění; sklon z výšek 50 m před a za místem (řídké body tras ze Suunta, šum záznamu); tečka na mapě zelená jako křivka profilu.
- Implementace: `#profile-plot` (SVG) a `#profile-cursor` (čára, bod, údaje) v `#profile-chart`; `profileEleAt`, `profileGrade`, `profileLatLngAt` (`profile.lines` s kumulativními délkami), `showProfileCursor`, `clearProfilePin`, `profileDAt`; Pointer Events (myš: najetí, klik; dotyk / pero: jen při tažení, pointer capture; `touch-action: none`); `profilePane` 595 a divIcon `.profile-mark`; `fmtAlong` sdílená se seznamem waypointů; Esc a klik do mapy volají `clearProfilePin`; `updateProfile` kurzor ruší. Popisky výšky: `smallerStep`, protažení osy k dalšímu dílku. v121.
- Testy: `profile.json` +10 kroků (kurzor myší – poloha čáry a bodu, text proti nezávislému výpočtu z bodů trasy, tečka na mapě do 1 cm, mapa se nehne; údaje u pravého okraje vlevo a uvnitř grafu, „300 m“ u startu, odjetí myši; klik – připíchnutí, mapa vycentrovaná do 1 px, zoom beze změny, najetí jinam a zpět; zrušení klikem do mapy daleko od trasy (žádný nový waypoint), Esc a úpravou; dotyk – pohyb bez dotyku nic, tažení, zvednutí; užší okno; skrytí profilu; popisky 308–523 m na telefonu „300, 400, 500 m“ a dolní okraj; 11 rozsahů výšek na telefonu i počítači – aspoň dva popisky, aspoň 18 px od sebe, uvnitř grafu, celý rozsah dat na ose). Všechny sady **414/414**.
- README (EN i CZ): kurzor, tečka na mapě, připíchnutí, Esc v tabulce kláves.
- Potvrzeno uživatelem (2026-11-27), pokyn pokračovat krokem 3.

### Cyklus 89 – výškový profil, krok 3: waypointy v profilu (2026-11-27)
- Zadání (krok 3 z analýzy): waypointy v profilu – malé ikony odboček a bodů zájmu, vybraný zvýrazněný, klik vybere, šipky ↓ / ↑ výběr posouvají; pak obnovit snímky README.
- Rozhodnutí bez dotazu (k potvrzení): ikona přímo na křivce (střed na výšce místa); symbol odbočky nenatočený (v profilu není sever, natočení podle mapy by mátlo); Begin a End také (na koncích osy, šipky na ně dojdou); vygenerované Crossroads ne (pomůcka pro Suunto, na mapě potlačené), waypointy mimo trasu ne (nemají vzdálenost po trase); klik na ikonu jako šipka (mapa na waypoint se zoomem aspoň 15, seznam, na telefonu editor); překrývání na husté trase zatím neřešené (zvětšení úseku v kroku 5).
- Implementace: `#profile-wpts`, `profileWaypoints` (v `updateProfile`), `drawProfileWpts` (v `drawProfile`), `markProfileWpt` (v `selectWpt`, `deselectWpt`), `selectWpt(…, { from: "profile" })` = větev šipky; CSS `.pf-wpt` (barvy kategorií sdílené s malými ikonami skupin). Nejdřív chyběla závorka u posluchače kliku – stránka se nenačetla; zachyceno snímkem před testy (`node --check` na vytažený skript). v122.
- Testy: `profile.json` +8 kroků (ikony – počet, pořadí, poloha na křivce, třídy a názvy, nenatočený symbol odbočky, která je na mapě natočená, titulek, Begin / End na koncích; vygenerovaná Crossroads a waypoint 1 km mimo trasu bez ikony; klik na ikonu – výběr, mapa vycentrovaná, zoom ≥ 15, editor, položka seznamu vidět, modrý kroužek, nic připíchnuté; zvýraznění po šipkách až na End, ze seznamu, z mapy, Esc; úprava typu vybrané odbočky – ikona nová a dál zvýrazněná, Undo; užší okno; telefon – klepnutí vybere, otevře panel s editorem, nic nepřipíchne, ikona 18 px). Všechny sady **422/422**.
- README (EN i CZ): waypointy v profilu, popisek hlavního snímku. Snímky `overview`, `generator`, `editor`, `mobile` znovu ze `samples/Vracov 5km.gpx` (živé dlaždice OSM a data křižovatek OpenFreeMap): s profilem a ikonami; Generate turns dnes dá 2 odbočky („Added 2 turns“), hlavní snímek proto také po Generate turns.
- Potvrzeno uživatelem (2026-11-27), pokyn pokračovat krokem 4; hlášení: ikona Begin se překrývá s popiskem výšky („200 m“ a Begin na 198 m, obrázek) – posunout začátek grafu doprava.

### Cyklus 90 – výškový profil, krok 4: plánovač (2026-11-27)
- Překryv: popisky výšky končí 16 px před začátkem osy (`PROFILE_LABEL_GAP`, levý okraj 62 px), vejde se i vybraná zvětšená ikona Begin.
- Zadání (krok 4 z analýzy): profil plánované trasy, výška z GraphHopperu; souhrn v kartě plánovače stejnou funkcí jako profil.
- Stoupání: v cyklu 87 se karta plánovače vrátila k výpočtu po úsecích kvůli mocku GraphHopperu (výška od začátku každé odpovědi). Karta a profil při plánování ale musí ukazovat stejná čísla a po Finish profil souboru počítá celou trasu vcelku – po úsecích by se čísla mohla lišit o metry na každém spoji (malý návrat pod 3 m na spoji). Proto `planClimb` zase po souvislých nalezených úsecích a mock opraven na model terénu (výška podle polohy, stejné místo = stejná výška). Testy plánovače: 4 z 5 souhrnů beze změny (krok o 0.01° na SV = 30 m), obnovená trasa 120 → 300 m (poslední úsek vede z 49.03, 17.03 do 49.1, 17.1 – opravdu do kopce, starý mock dával 30 m na úsek bez ohledu na polohu); Follow roads – výška nových bodů = výška mocku v jejich poloze (dřív 210–260).
- Implementace: `planProfileData` (z `profileData` při `plan`), `updateProfile` v `renderPlan` a `closePlan`, `profileBlocked` s textem pro plánovač, `profile.wpts` při plánování prázdné; `invalidateSize({ pan: false })`. Při testu kurzoru (dotyk na 1000 m, nový levý okraj) údaj ukázal „1000 m“ (vzdálenost 999,99999 m) → `fmtAlong` zaokrouhluje nejdřív na metry (týká se i seznamu waypointů). v123.
- Testy: `profile.json` +11 kroků (ikona Begin na 198 m a popisky – bez překryvu i vybraná, počítač i telefon; plánovač: prázdný a jeden bod bez profilu s důvodem v menu; první nalezený úsek – profil, mapa se nehne, o 150 px menší, výšky a délka z bodů úseků, souhrn = karta; další body i z kopce – ↗ 128 / ↘ 38 m ověřené ručně z výšek mocku; čekající úsek – přerušená čára, vzdálenost pokračuje, po odpovědi zase celá; Undo / Redo; kurzor a tečka na plánované trase, připíchnutí, klik do mapy přidá bod a připíchnutí zruší; obnovení stránky; Finish – profil souboru stejný jako plánovaný, ↗ 173 / ↘ 53 m; zahození trasy profil odebere). `planner.json` a `routeedit.json` upravené na nový mock. Všechny sady **433/433**.
- README (EN i CZ): profil při plánování (oddíl Plánování nové trasy a Obrazovka).

- Potvrzeno uživatelem (2026-11-27), pokyn pokračovat krokem 5.

### Cyklus 91 – výškový profil, krok 5 (2026-11-27)
- Zadání (krok 5 z analýzy): myš nad trasou ukáže místo v profilu, zvětšení úseku tažením, barva podle sklonu, výška pruhu tažením. Otázky uživateli (AskUserQuestion): zvětšení → **tažením, mapa na úsek** (telefon dvěma prsty, zpět tlačítkem / dvojklikem, klik bez tažení dál připíchne); barvy → **plocha podle strmosti, vždy** (5 tříd, stoupání i klesání stejně, čára zelená, malá legenda). Myš nad mapou a výška pruhu bez otázek.
- Implementace: viz DESIGN.md → „Výškový profil“ → krok 5. Přepsané `drawProfile` (rozsah úseku, osa výšky z úseku, plochy po třídách, `clipPath`), `profileDAt` v úseku, nové `clampProfileView`, `setProfileView`, `fitMapToProfileView`, `resetProfileView`, `gradeClass`, ovládání grafu (`profilePointerEnd`, `pinchMove`), `profileDAtMap`, výška (`applyProfileHeight`, `storeProfileHeight`, `profileHeightMax`). Chyby zachycené před testy: `canDrag` použité před definicí (stránka by spadla – nahrazeno vlastním `matchMedia`), zbytečně složitý konec dotyku po dvou prstech. Testy odhalily: otevření jiného souboru nechávalo zvětšený úsek (`setGpx` ho teď ruší); uložená výška se ořízla na 60 % okna, kdežto tažení dovolí „mapa aspoň 160 px“ (sjednoceno). Na telefonu legenda ořízla souhrn („max 52…“) → v úzkém pruhu menší písmo a mezery souhrnu. v124.
- Testy: `profile.json` +11 kroků (barvy: trasa s kilometrovými úseky známého sklonu +1, +4, +8, +12, +20, −8, 0, −16 % → třídy g0, g1, g2, g3, g4, g2, g0, g4, čára bez výplně, legenda; myš nad mapou – 6 px od čáry místo v profilu, text proti nezávislému výpočtu, tečka na čáře, 30 px nic, připíchnuté místo zůstane; zvětšení tažením – výběr, úsek 1–3 km, popisky po 0,2 km, osa výšky z dat úseku, křivka k okrajům, mapa obsahuje body úseku a přiblížila se, nic připíchnuté, tlačítko; v úseku klik připíchne, místo mimo úsek jen tečka, úprava úsek nechá; tlačítko a dvojklik zpět na celou trasu i v mapě, jiný soubor celý; ikony jen v úseku; dva prsty – místa pod prsty zůstanou, kurzor zrušen, mapa na úsek; výška – tažení +100 px, mapa o 100 px menší, uloženo, max 592 px (mapa 160), min 90, ✕ tažení nezačne, po obnovení stránky, telefon vlastní 120 px, dvojklik 150 px). Dva dřívější kroky: graf o 4 px nižší (hlavička s úchytem). Všechny sady **444/444**.
- README (EN i CZ): barvy, legenda, myš nad trasou, zvětšení, výška pruhu. Snímky `overview`, `generator`, `editor`, `mobile` znovu (barevný profil, legenda, úchyt).

- Potvrzeno uživatelem (2026-11-27): „naprosto perfektní“. Výškový profil (kroky 1–5, cykly 87–91) hotový.

### Cyklus 92 – tečka profilu nad waypointy (2026-11-27)
- Požadavek uživatele: při pohybu myší po profilu je kolečko v mapě pod ikonami odboček, na složité trase (UTMB) není vidět; dát ho do popředí jako v profilu.
- Změna: panel `profilePane` z-index 595 → 640 (nad waypointy 600 včetně vybraného, pod popisky 650). Tečka není interaktivní (pointer-events none), klik dál propadne na waypoint pod ní. v125. README beze změny (popisuje jen „zelenou tečku na mapě“).
- Test: `profile.json` +1 krok (tečka v `profilePane`, panel nad `markerPane` a pod `tooltipPane`, tečka přesně na odbočce, `elementFromPoint` v jejím středu vrací ikonu odbočky – při zoomu 19, protože 8 m vedle leží „Waypoint 1“). Všechny sady **445/445**.

- Potvrzeno uživatelem (2026-11-27).

### Cyklus 93 – plynulé barvy profilu (2026-11-28)
- Námět uživatele: barevné odlišení stoupání je dobré, ale na složitější trase působí chaoticky a na telefonu na výšku se do vysvětlivek nevejdou čísla → legendu zrušit, plynulý přechod modrá – modrozelená – zelená – žlutá – červená.
- Návrh Claude: chaos má dvě příčiny – ostré hranice tříd (sklon kolem 6 % přeskakuje mezi barvami) a na dlouhé trase sklon ze 100 m na pixel o 110–150 m (náhodný vzorek každého sloupce → proužky); proto navíc průměrování přes ±3 px. Rozhodnutí uživatele: **červená až od 20 %**, **průměrování zapnout**; ostatní opěrné body podle návrhu (0 / 3 / 6 / 10 %).
- Implementace: viz DESIGN.md → „Výškový profil“ → „Plynulé barvy podle strmosti“. `gradeColor`, `profileSteepness`, plocha jednou cestou s vodorovným přechodem `#pf-grade`; legenda a třídy odebrány. v126.
- Srovnání staré / nové (headless Chrome): UTMB – místo fialovo-žlutých proužků souvislá stoupání oranžovo-červená, roviny modré; Vřesky kopec 8 km a Brno beze změny tvaru, jen plynulé barvy; na telefonu se souhrn vejde celý. Překreslení UTMB 3,1 ms (dřív 4,9 ms).
- Testy: `profile.json` – krok barev přepsán (kilometrové úseky +1, +4, +9, +12, +20, −9, 0, −16, +30 % → barvy uprostřed úseků proti nezávisle spočítaným hodnotám, opěrné body, jedna plocha s `url(#pf-grade)` a průhledností 0,5, přechod od levého k pravému okraji grafu, čára bez výplně, legenda žádná; sklony 8 % nahrazeny 9 %, protože 8 % dává kanály přesně na ,5) a +1 krok (trasa 100 km nahoru a dolů o 5 m po 100 m: sklon z ±50 m kolísá 0–5 %, barva celé trasy rovnoměrná kolem 2,5 %, po zvětšení na 400 m zase sleduje každý svah). Všechny sady **446/446**.
- README (EN i CZ): barvy, bez legendy, tlačítko s lupou „nad grafem (vedle ✕)“. Snímky `overview`, `generator`, `editor`, `mobile` znovu.

- Potvrzeno uživatelem (2026-11-28): „perfektní“, škála funguje na UTMB i na Vřesky okruh 12km.

### Cyklus 94 – měřítko nad atribucí (2026-11-28)
- Hlášení uživatele: na telefonu je měřítko vidět, ale po Generate turns (doplněný text o datech křižovatek) zmizí. (Claude si toho všiml při snímcích README v cyklu 93.)
- Příčina a řešení: viz DESIGN.md → „Měřítko nad atribucí“. `placeScale` + `ResizeObserver`, v127. Rozhodnutí Claude (bez dotazu): měřítko zůstává vlevo dole a jen se zvedne nad atribuci; atribuci nezkracovat (licence) ani nezužovat (3–4 řádky by zabraly víc mapy).
- Ověřeno snímkem (headless Chrome, telefon 390 px, živé dlaždice): po Generate turns měřítko nad dvouřádkovou atribucí, s OpenTopoMap nad třířádkovou.
- Testy: `clicks.json` +2 kroky (telefon: atribuce 1 řádek → měřítko na místě; s údajem o datech křižovatek 2 řádky → měřítko 4 px nad ní, vlevo, nad sbaleným panelem, navrchu (`elementFromPoint`); po odebrání zpět přesně na místo; OpenTopoMap totéž; počítač 1280 px – beze změny). Všechny sady **448/448**.
- README (EN i CZ): věta o měřítku doplněna.

- Potvrzeno uživatelem (2026-11-28): měřítko na telefonu je vidět.

### Cyklus 95 – pohled mapy po spuštění (2026-12-06)
- Hlášení uživatele: v aplikaci nainstalované na Androidu se po každém spuštění výřez mapy posune nahoru (mapa klesne); má být přesně tam, kde ji uživatel opustil.
- Příčina (reprodukováno v headless Chrome, Vracov 5km, zoom 16): uložený střed mapy se při každém načtení posunul na sever o 117 m (počítač) / 139 m (telefon). Pruh výškového profilu se ukáže až s trasou obnovenou z relace a `invalidateSize({ pan: false })` (cyklus 90) nechá obsah mapy na místě → střed o půl výšky profilu (na telefonu i sbaleného panelu) výš → `moveend` ho uloží. Podrobnosti viz DESIGN.md → „Výškový profil“ → „Pohled mapy po spuštění“.
- Oprava: `mapStarting` – do konce obnovení relace / plánu při startu profil drží střed mapy (`pan: true`), potom zase obsah na místě (při plánování mapa pod rukou nepoposkočí); `moveend` neukládá posun pod 1 px (zaokrouhlení Leafletu na celé pixely při liché změně velikosti, jinak ½ px na spuštění). `startup` přepsán na jednu větev obnovení v `try … finally` (sdílený soubor se otevře až po obnovení, jako dřív). v128.
- Testy: `profile.json` +8 kroků (počítač a telefon: pohled nastavený s otevřenou trasou → dvakrát načíst znovu → střed mapy do 1 px na místě a uložený pohled beze změny; okno o 1 px vyšší neuloží posun; po startu skrytí / zobrazení profilu nechá obsah mapy na místě a uloží nový střed). Bez opravy 6 z 8 kroků selže, bez hlídání 1 px 6 z 8 (uloženo 48.955101 / 48.955108 místo 48.9551). Všechny sady **456/456**.
- Vedlejší zjištění (bez změny): po přepnutí emulace dotyku v testu (pointer coarse → fine) má Leaflet zastaralou velikost mapy (o 8 px, výška tlačítek v hlavičce profilu), protože změna `pointer` nevyvolá `resize`; ve skutečnosti se typ ukazatele za běhu nemění, proto neopraveno.

- Potvrzeno uživatelem (2026-12-17).

### Analýza – propojení s účtem Suunto (2026-12-17, bez změny aplikace)
- Požadavek uživatele: zjistit složitost importu tras z účtu Suunto a uložení trasy s odbočkami do účtu; aplikace dál jen v prohlížeči, přihlašovací údaje jen v prohlížeči. Nejdřív analýza, pak rozhodnutí.
- Závěr: přes oficiální Cloud API jen z prohlížeče nejde; viz DESIGN.md → „Propojení s účtem Suunto“.
- Rozhodnutí uživatele (2026-12-17): nepokračovat. Suunto Routeplanner přestal fungovat.

### Cyklus 96 – dokumentace bez přednosti Suunta (2026-12-17)
- Požadavek uživatele: z dokumentace musí být jednoznačně poznat, že aplikace pracuje s obecnými soubory GPX, se soubory FIT a s úpravou GPX pro Suunto (dosud psaná jako primárně pro Suunto).
- README EN i CZ: nový úvod s tabulkou tří druhů souborů (co aplikace umí, jak uložit), co je vyzkoušené na hodinkách, obecný *Quick start* (uložení podle zařízení), nové *General GPX files* (standardní GPX 1.1, jedna trasa `<rte>`, odbočky = waypointy, časy a tep se neukládají), *Garmin watches and FIT files*, *Suunto watches* (varování, doporučený postup, jak Suunto čte waypointy, na hodinkách). Varování o Suuntu přesunuto z úplného začátku, v úvodu je na něj odkaz.
- Opraveno zastaralé: Save u „trasy otevřené z URL“ (zrušeno v cyklu 66), místo „naplánuj trasu v opačném směru“ *Reverse route*, plánování v Suunto Routeplanneru z postupu odebráno (nefunguje).
- Ověřeno: uložené soubory `tests/fixtures/saved-*.gpx` odpovídají oficiálnímu schématu GPX 1.1 (`xmllint`), odkazy na oddíly v obou README. Aplikace beze změny, testy nespouštěny.

### Cyklus 97 – texty v aplikaci bez přednosti Suunta (2026-12-17)
- Rozhodnutí uživatele: sjednotit s README i aplikaci.
- Změněno: `manifest.json` (popis: GPX a FIT, Garmin i Suunto a další GPS přístroje), popisek *Route name (shown on the watch)*, waypoint mimo bod trasy „ignored by Suunto and Export FIT“ (seznam, panel, hláška po otevření, nápověda Settings → Opening a file – Export FIT takové waypointy vynechává), neznámý typ „treated as a plain Waypoint“, soubor bez trasy (Suunto waypointy nenaimportuje, Export FIT není dostupný).
- Ponecháno, protože platí jen pro Suunto: víc tras v souboru, `waypointIndices`. v129.
- Testy: `snap.json` nové texty, `editing.json` +1 krok (popisek, neznámý typ, v panelu běžného GPX není Suunto, soubor bez trasy, popis v manifestu). Všechny sady **457/457**.
- Snímky `overview`, `generator`, `editor` znovu (stejný postup jako v cyklu 93, živé dlaždice); `mobile` popisek neukazuje, beze změny.

### Cyklus 98 – Suunto jen tam, kde je nutné (2026-12-17)
- Požadavek uživatele (README začal upravovat sám, jeho změny ponechány a dotaženy): rozlišovat obecný soubor GPX, GPX upravený pro Suunto a FIT; odkazy na Suunto Routeplanner nahradit „jiným plánovačem tras“; Suunto vyhodit z veškerého textu kromě volby *waypointIndices*.
- README EN i CZ: tabulka tří druhů souborů (co to je, otevření, uložení), oddíly *General GPX files*, *GPX modified for Suunto* (podmínky, varování, cesta do hodinek, obrazovka hodinek, formát souboru) a *FIT files*. Popsáno podle skutečnosti: Save má jediný výstup GPX, ten upravený, který je zároveň platné GPX 1.1. Doporučený postup zkrácen ze 7 kroků na 4. Z 57 výskytů slova Suunto zbylo 16 (druh souboru, odkazy na jeho oddíl, `creator`, `suunto-rp:waypointIndices`, adresa popisu formátu).
- Aplikace (v130): „the watch will ignore it“ místo „ignored by Suunto and Export FIT“, hláška po otevření, soubor bez trasy, víc tras v souboru, nápověda *Opening a file* a *Write waypointIndices*, popis v manifestu. Platí i pro Garmin: waypoint mimo trasu se do FIT nedostane.
- Testy: `snap.json` nové texty; krok v `editing.json` nově hlídá, že se v celé stránce slovo Suunto objeví jen v `suunto-rp:waypointIndices`. Všechny sady **457/457**.
- Potvrzeno uživatelem (2026-12-17). Rozhodnutí uživatele: jediný výstup GPX (upravený pro Suunto) stačí, samostatné uložení obecného GPX bez hlavičky Suunto se dělat nebude.

### Testy pravidel cyklu 45 (2026-12-17, bez změny aplikace)
- `tiles.json` +6 kroků: hranice 5 m a trasa mimo všechny cesty křižovatky; umístění přímo do křižovatky (nový bod, existující do 1 m); předstih od křižovatky a bariéra jen z křižovatek na trase; šipka podle příjezdu 15 m zpět; směry cest v 5 / 10 / 20 m stejně z dlaždic i Overpass; „T“ v přesahu sousední dlaždice. Každý krok ověřen umělým porušením svého pravidla v dočasné kopii. Všechny sady **463/463**.

### Analýza – falešné Keep right at fork (2026-12-17, aplikace beze změny, čeká na rozhodnutí uživatele)
- Hlášení uživatele: `samples/problems/Route 2026-12-17.gpx`, 38 m od startu (48.971085, 17.272719): Keep right at fork, ačkoli trasa pokračuje rovně; doprava vede jiná cesta.
- Příčina: `routeBranches` vybírá odjezdovou cestu podle směru trasy v 10 a 20 m. Trasa za křižovatkou jede 7 m rovně a hned dvakrát zahne doprava, takže směr v 10 / 20 m je 135° / 181°; cesta rovně (112°, končí po 7 m v další křižovatce) má odchylku 23° / 69°, průměr 46° proti hranici 45° (`FORK_MATCH_DEG`) → žádná cesta. Pokyn se pak počítal z úhlu čáry trasy v okně 15 m (+43°, sektor H) a vlastní cesta trasy se brala jako „jiná cesta rovně“ → Keep right. Kontrola z cyklu 76 (bod cesty 5 m od uzlu do 1 m od trasy) by správnou cestu našla (0,0 m, ostatní 4,8 a 5,0 m), ale běží jen tehdy, když směr nějakou cestu vybral.
- Návrh: kontrolu použít i bez vybrané cesty (příjezd i odjezd, jen uzly do 1 m od trasy). Změřeno v dočasné kopii, živé dlaždice, 72 tras ze `samples` a `tests/fixtures`: změna jen na dvou – tady Keep right zmizí; Brno---work 755 a 762 m místo Keep right / Keep left at fork → Turn right / Turn left (křižovatka, trasa zahýbá o 111° a po 7,5 m zpět). 7 sad týkajících se generátoru se zkušební opravou prošlo (146/146).
- Neřeší: průchody, kde trasa opravdu neleží na žádné zakreslené cestě (nepřichycený záznam GNSS – UTMB 13 pokynů, Praha 1; Brno---work 1, uzel 3,5 m vedle trasy).
- Zvýšení hranice 45° nenavrženo: jen by posunulo místo, kde se chyba objeví.

### Cyklus 99 – cesta podle polohy, i když směr žádnou nevybere (2026-12-17)
- Rozhodnutí uživatele: zapracovat návrh z analýzy výše i s testem na jeho trase.
- `routeBranches`: kontrola polohy (cyklus 76) běží i bez větve vybrané směrem; nejdřív odjezd, pak příjezd bez větve odjezdu (dřív se vylučovala větev vybraná směrem, i když ji poloha opravila). Debug turns: „The route goes out along way c: 5 m from the junction it is 0.0 m from the route after it (the direction of the route 10 and 20 m away fits no way within 45°)“. README EN/CZ. Cache v131.
- **Oprava údaje z analýzy výše:** „změna jen na dvou trasách“ platí jen pro nepřichycené trasy. Cyklus 76 totéž rozšíření nepoužil, protože měnilo Brno---work 755 / 762 m a desítky rozcestí v přichycené Praze; při návrhu jsem to přehlédl. Doměřeno na přichycených trasách (*Snap to roads*, živé dlaždice, 10 tras): Praha 187 → 181 pokynů (22 průchodů), UTMB 299 → 297 (3), brno-route 18 → 18 (1), Brno---work 17 → 17 (2), ostatní beze změny.
- Všech 28 průchodů prohlédnuto podle geometrie: u každého leží do 1 m od trasy právě jedna cesta. Typicky trasa rovně s falešným Keep / Turn → nic (Praha 8311, 9358, 12912, 13840 m; UTMB 114,54 km), odbočka vydávaná za rozcestí → Turn (Praha 2134 m, Brno---work 757 / 764 m, UTMB 173,72 km), chybějící odbočka na „T“ doplněna (Praha 1551, 4922, 8675 m), dvě odbočky 4 m od sebe (Praha 8675 vlevo + 8679 vpravo).
- Brno---work 755 / 762 m: Turn right / Turn left tam dával generátor do cyklu 65 a Suunto tam samo zapsalo „Turn sharp right onto náměstí Svobody“ a „Turn sharp left“; Keep přišlo až se sektory.
- Testy: `tiles.json` +2 (trasa uživatele se skutečnou dlaždicí 14/8978/5628, modelové křižovatky); na v130 oba selžou. Všechny sady **465/465**.
- Potvrzeno uživatelem (2026-12-17).
