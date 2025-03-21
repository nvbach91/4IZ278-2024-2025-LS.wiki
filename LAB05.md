# Cvičení 05 - In Code We Thrust.

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni (04, 05, 06)

## Náplň cvičení
- https://eso.vse.cz/~nguv03/cv05/oop/
- OOP **zapouzdření**
- OOP přetěžování metod
- OOP konstanty, statické proměnné a statické metody
- OOP abstraktní třídy a abstraktní metody
- OOP **dědičnost**
- OOP **rozhraní**
- OOP **polymorfismus**
- OOP magické metody
- phpmyadmin
  - http://localhost/phpmyadmin
  - https://eso.vse.cz/myadmin ([VPN required](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-eso.vse.cz))
- SQL CREATE TABLE
```sql
CREATE TABLE Users (
    UserId int NOT NULL AUTO_INCREMENT,
    Name varchar(255),
    Age int,
    Email varchar(255),
    PRIMARY KEY(UserId)
);
```
- SQL INSERT (Create)
```sql
INSERT INTO Users(Name, Age, Email) VALUES ('Nathan Drake', 38, 'nathan@drake.net');
INSERT INTO Users(Name, Age, Email) VALUES ('Samuel Drake', 42, 'samuel@drake.net');
INSERT INTO Users(Name, Age, Email) VALUES ('Elena Fisher', 34, 'elena@fisher.org');
INSERT INTO Users(Name, Age, Email) VALUES ('Victor Sullivan', 62, 'victor@sullivan.biz');
```
- SQL SELECT (Read)
```sql
SELECT * FROM Users;
SELECT Name, Email FROM Users;
SELECT * FROM Users WHERE Email = 'nathan@drake.net';
SELECT * FROM Users WHERE Age > 40;
```
- SQL UPDATE (Update)
```sql
UPDATE Users SET Age = 39
             WHERE Email = 'nathan@drake.net';
```
- SQL DELETE (Delete)
```sql
DELETE FROM Users WHERE Email = 'nathan@drake.net';
```

## Příklad připojení k databázi
```php
<?php
// pdo database connection example

const DB_HOSTNAME = 'localhost'; // pokud MySQL bezi na stejnem serveru jako PHP tak 'localhost'
const DB_DATABASE = 'starwars';  // nazev databaze, viz http://localhost/phpmyadmin, nebo https://eso.vse.cz/myadmin, viz wiki https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-eso.vse.cz
const DB_USERNAME = 'root';      // username, pro lokalni server je to 'root', pro server eso je to vas 'xname'
const DB_PASSWORD = '';          // password, pro lokalni server je to 'root', pro server eso je to viz wiki https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-eso.vse.cz

$pdo = new PDO(
    'mysql:host=' . DB_HOSTNAME . ';dbname=' . DB_DATABASE,
    DB_USERNAME,
    DB_PASSWORD
);

$statement = $pdo->prepare("SELECT * FROM characters WHERE 1");
$statement->execute();
$characters = $statement->fetchAll(PDO::FETCH_ASSOC);
?>
```

<h1>POZOR: v LS 2024/2025 toto zadání úkolu neplatí. Platí zadání úkolu dalšího cvičení.</h1>

## Bodovaná samostatná práce
- Vytvořte strukturu tříd a rozhraní pro práci s databází MySQL. Struktura tříd bude umožňovat operace jako čtení, zápis, změna a odstranění záznamů z jedné tabulky.

## Postup
- Nadefinujte konfigurační parametry pro připojení k MySQL databázi (hostname, dbname, username, password) jako konstanty
- Vytvořte singleton třídu se statickou metodou pro vytvoření PDO připojení k databázi
- Dále zde vytvořte metodu pro výpis konfiguračních parametrů pro připojení k databázi
- Vytvořte rozhraní `DatabaseOperations` s metodami:
  - create(...) - (INSERT - Create)
  - find(...) - (SELECT - Read)
  - update(..., ...) - (UPDATE - Update)
  - delete(...) - (DELETE - Delete)
### Tyto metody budou pouze vypisovat hlášky, že něco se mělo vykonat, bez skutečných volání do databáze. To budeme dělat příště (SQL dotazy a jejich spuštění).
- Vytvořte abstraktní třídu `Database` která "implementuje" toto rozhraní
  - s magickou metodou `__construct` jako konstruktor, kde si nastavíte připojení k databázi do proměnné
- Vytvořte její podtřídy a naimplementujte zmíněné 4 metody ze rozhraní `DatabaseOperations`
  - pro práci s fotbalisty `PlayersDB`.
  - pro práci s týmy `TeamsDB`.
  - pro práci s zápasy `MatchesDB`.
- V neposlední řadě otestujte vaše implementace vytvářením instancí a voláním jejich metod.
- ukázka řešení: https://eso.vse.cz/~nguv03/cv05/oop/15-oopdatabase.php
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv05/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- termín odevzdání den před příštím cvičením