# Trasa vykládky

Webová aplikace pro plánování tras při vykládce zboží. Vyfotíš dodací listy, zvolíš počet aut a aplikace rozdělí zastávky mezi auta, seřadí je do nejkratší cesty, ukáže je na mapě barevně podle aut a odhadne časy. Hotovou trasu otevřeš v Google Maps.

Při otevření se ptá na heslo. Uložené trasy se ukládají na server a jsou vidět z jakéhokoli zařízení.

## 1. Nahrání na GitHub Pages

1. Vytvoř repozitář `trasa-vykladky` (Public).
2. Nahraj do něj soubory `index.html`, `config.js` a `README.md` (Add file, Upload files). `supabase.sql` stačí mít po ruce, na GitHub nemusí.
3. Settings, Pages, Source: Deploy from a branch, větev `main`, složka `/ (root)`.
4. Aplikace poběží na `https://kasalondrej1-bot.github.io/trasa-vykladky/`.

## 2. Ukládání na server (Supabase)

Můžeš použít svůj stávající projekt, nic z toho, co v něm máš, se nezmění. Aplikace používá jen jednu novou tabulku `trasa_routes`.

1. V Supabase otevři svůj projekt, SQL Editor, New query.
2. Vlož obsah souboru `supabase.sql` a dej Run.
3. Project Settings, API: zkopíruj `Project URL` a klíč `anon public`.
4. Na GitHubu otevři `config.js` (tužka u souboru), doplň `url` a `key` a ulož (Commit changes).

Po minutě se v aplikaci pod Uložené trasy objeví hláška, že se ukládá na server.

## Heslo a bezpečnost

- Heslo je `TurtoDoprava`. Stránka je veřejná, ale uložené trasy (názvy, adresy zákazníků) se v prohlížeči šifrují klíčem odvozeným z hesla. Na serveru jsou jen nečitelná data, bez hesla je nikdo nepřečte.
- Samotná aplikace (kód) veřejná je, to je v pořádku, žádná data v ní nejsou.
- Klíč `anon public` je veřejný z principu. Kdo ho získá, mohl by na serveru uložené záznamy smazat nebo přepsat, přečíst je ale ne. Pokud by to vadilo, napiš a navrhnu přísnější řešení.
- Rozpracovaný plán (aktuální zastávky) zůstává jen v daném telefonu a nesdílí se. Sdílí se jen to, co uložíš tlačítkem Uložit.
- Změna hesla: napiš a pošlu nový `index.html` s novým heslem. Heslo musí znát všichni, kdo aplikaci používají.

## Z čeho se skládá

- Mapa: Leaflet a OpenStreetMap. Zastávku na špatném místě přetáhneš na správné.
- Poloha adres: Nominatim (OpenStreetMap), zdarma.
- Silnice a časy: OSRM (veřejný demo server).
- Čtení fotek: Tesseract.js přímo v prohlížeči, při prvním použití stáhne češtinu.
