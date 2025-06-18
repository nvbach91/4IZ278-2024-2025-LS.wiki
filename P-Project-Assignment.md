# Info k semestrální práci
- Semestrální práci vypracujte vždy samostatně
- Maximální počet bodů: 50

## Podrobný popis návrhu projektu
- 2 strany návrhu v Markdown (přímo do textu Issue - naučte se psát Markdown [zde](https://www.markdownguide.org/) a [zde](https://www.markdowntutorial.com/))
  - stručný popis aplikace
  - popis funkcionalit
  - usecase diagram
  - wireframe jednotlivých stránek, výčet stránek (název, k čemu slouží)
  - architektura
    - webový server (Apache)
    - back-end (PHP 8+)
    - databáze (MySQL)
    - návrhový vzor (MVC, atd.)
    - front-end (jazyky, frameworky, API, atd.)
    - způsob komunikace mezi databází, serverem a klientem
  - návrh databáze, tj. relační schéma databáze: logický + fyzický model databáze v diagramech
  - procesní diagram, sekvenční diagram
    - diagramy kreslete pomocí standardních notací - https://app.diagrams.net/, https://dbdiagram.io/
  - vyplněný [checklist s požadavky ke splnění v semestrální práci](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-SP-Checklist)
- Založte nový Issue do [Issues](https://github.com/nvbach91/4IZ278-2024-2025-LS/issues), název Issue `xname-sp`
- **deadline pro zaslání návrhu je konec 10. týdne výuky (neděle)**
  - deadline znamená, že pokud to nestihnete, rovnou dostanete známku nedostatečně

## Doporučená "komerční" témata:
- **E-shop** (auta, elektro, výpočetní technika, stavebniny, zahradnictví, knihkupectví, hudebniny, sportovní pomůcky, nábytek, oblečení, ...)
- **Prodej vstupenek na veřejné události** (koncerty, divadla, semináře, konference, festivaly, zápasy, ...)
- **Nabídky nemovitostí** (realitní kancelář, pronájmy, ...)
- **Plánování schůzek** (lékařské konzultace, kadeřnictví, bankovní poradce, psychoterapeuti, ...)
- **Vyhledávání místních služeb** (restaurace, obchody, kadeřnictví, hotely, doprava, posilovny, ...)
- **Dobročinné aktivity** (podpora chudoby, nezaměstnanosti, přírodní katastrofy, bezdomovectví, sirotčince, ...)
- **Sledování politických událostí** (podle státu) v podobě fóra nebo příspěvků
- **Prodej jízdenek** na vlak + jízdní řád
- **Hypoteční banky a pojišťovny**
- **Elektronické bankovnictví**
- **Vyhledávání vzdělávání** - kurzy, školy, univerzity, ...
- ...

## Doporučená herní témata:
- **Šachy, Go, Xiangqi, Shogi** online
- **Poker** online
- **Sudoku** online
- **Monopoly** online
- ~~**Lodě** online~~ - **toto téma nebude akceptováno**

## Doporučená "technická" témata
- **Bezpečnostní analýza** - kryptoanalýza, šifrování, hašhování, bezpečnostní útoky, ...
- **Dolování znalostí** z dat
- **Generování a editace dokumentů**

## Doporučená "vědecká" témata:
- Aplikace pro **Analýzu otevřených propojených dat (Linked Open Data) na sémantickém webu**. Např. data veřejné správy [https://www.hackujstat.cz/](https://www.hackujstat.cz/)
- **Znalostní báze** založená na otevřených propojených datech, ontologiích, atd.
- Aplikace pro **Analýzu virtuálních měn a block chainu**
- Aplikace pro **Analýzu publikačních propojených dat**
- Aplikace pro **Analýzu dat z Wikidata nebo DBPedia**
- Aplikace pro **Analýzu textu s použitím NLP + sémantických technologií**, např. [https://www.dbpedia-spotlight.org/demo/](https://www.dbpedia-spotlight.org/demo/)

## Požadavky a omezení
- Semestrálka musí být vypracována bez jakýchkoliv funkčních šablon "click and play" (např. wordpress, shoptet, wix, shopify, ...)
- PHP frameworky jako Laravel a front-endové knihovny jako Bootstrap, jQuery, React, ... lze použít
- Veškeré funkcionality musí být implementovány řešitelem

## Doporučení pro samostatnou práci:
- Nadefinujte si seznam funkčních požadavků a celkovou architekturu projektu
- Udělejte rozpad projektu na jednotlivé úlohy a deadliny a pokuste se je dodržet
- Zaveďte si záznam všech aktivit v projektu
- Projekt průběžně ukládejte a verzujte pomocí Gitu (commit do Pull Requestu)
- Průběžně konzultovat projekt se cvičícím, lze využít možnost komentářů v Pull Requestu
- Pokud nebudete chtít/stíhat chodit na cvika, podívejte se na PHP video tutoriály (např. YouTube) doma a skutečně si daná témata vyzkoušejte na vlastní kůži

## Základní požadavky pro SP 
- viz stránky předmětu: [http://4iz278.github.io/zakonceni/aplikace/](http://4iz278.github.io/zakonceni/aplikace/)

## Základní technické a funkční požadavky:
- Frontend: HTML, CSS, JavaScript
- Jazyk na backendu: PHP 8+
- Databáze: MySQL
- Backend v PHP musí být napsaný s použitím OOP přístupu, kde to dává smysl, nelze psát všechno jako tzv. [špagetový kód](https://cs.wikipedia.org/wiki/%C5%A0pagetov%C3%BD_k%C3%B3d)
- Projekt lze koncipovat jako RESTful API + samostatný AJAX front-end
- Lze používat frameworky, nástroje a knihovny jako Laravel, Nette, CodeIgniter, Symphony, Zend, ... (např. ke tvorbě REST API, routování, MVC, ...)
- Vhodná implementace návrhového vzoru (např. MVC)
- Implementace uživatelských účtů, autentizace, OAuth
- CRUD operace (POST, GET, PUT/PATCH, DELETE)
- Posílání e-mailu
- SEO URL (url musí být SEO-friendly)
- Zabezpečení aplikace (.htaccess, SQL injection, CSRF, XSS, user permission, user privileges, Optimistic/Pessimistic concurency control, ...)

## Způsob odevzdání
- SP se odevzdává přímo do tohoto repozitáře přes Pull Request stejně jako u domácích úkolů [viz návod](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- **Žádný jiný způsob odevzdání prací nebude akceptován**

## Termín pro odevzdání pilotní verze SP na GitHub
- termín do konce semestru, tj. poslední výukový týden
- pilotní verze musí mít hovotou alespoň strukturu souborů a složek a nějaký zárodek kódu, např. připojení k DB, založená schémata databáze, OOP třídy pro práci s databází, homepage, ...
- další verze/úpravy se nahrávají přímo do stávající vytvořená branch Pull Requestu
- nevytvářejte další branch na stejnou práci

## Termín pro odevzdání finální verze SP na GitHub
- po odevzdání pilotní verze mají studenti čas k doladění projektu až do 48h před začátkem termínu praktické obhajoby
- hotový projekt musí být odevzdán (zdrojový kód, odkaz do aplikace, potřené údaje k testování) k revizi alespoň 48h před zahájením obhajoby
- k hotovému projektu student dostane revizi, podle které se může připravit na obhajobu
- během obhajoby student dostane k projektu dodatečné úkoly k vyřešení na místě
- student musí mít s sebou vlastní počítač, na kterém je projekt připraven k vývoji
- na konci obhhajoby student odevzdá změny v projektu ještě jednou do stávajícího Pull Requestu (podle návodu) + SQL dump

> Pozn. Obhajoby projektů proběhnou ve zkouškovém období. Na konkrétní termíny obhajob se studenti přihlášejí skze studijní informační systém. V případě, že autor projektu při obhajobě nebude schopen adekvátně reagovat na otázky vyučujícího, má vyučující právo dle svého uvážení snížit počet bodů z jednotlivých kategorií až na 0, a to i v případě, že se bude jednat o kvalitní projekt.

