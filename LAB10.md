# Cvičení 10 - There is nothing more deceptive than an obvious fact.

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni (06, 07, 08)

## Náplň cvičení
- local authentication

![hash](https://user-images.githubusercontent.com/20724910/55518332-e681ba00-5673-11e9-9d40-39959da23425.png)

- hašovací funkce, hašování a osolení hesel při registraci
- [rainbow table](https://en.wikipedia.org/wiki/Rainbow_table)
- autentizace - zjištění totožnosti uživatele
- autorizace - rozlišení rolí uživatelů
- databázové indexování, unique, složitost vyhledávání a aktualizace
- datum a čas: 
  - date, timezone, Y, m, d, l, H, h, i, s, a, mktime, strtotime, 
  - Y-m-d H:i:s (YYYY-MM-DD HH:mm:ss) do MySQL
  - konstanty formátů datumu
  - https://www.w3schools.com/php/php_ref_date.asp

## Bodovaná samostatná práce
- Nachystejte tabulku pro ukládání uživatelů s potřebnými atributy.

![image](https://github.com/user-attachments/assets/6f80391c-1c2b-4a86-92a1-1288ddb89bc0)

- Vytvořte index na sloupci `email` pro urychlení vyhledávání záznamů podle emailu.
- Index slouží k urychlení vyhledávání a dotazů v databázové tabulce. Bez indexu musí databáze procházet všechny řádky (tzv. full table scan), což je pomalé, hlavně u větších tabulek. Např. v tabulce s 10000 záznamy musí databáze projít všech 10000 rádků, aby našla shodu, nebo potvrdila, že shodu nenašla. S indexem naopak musí databáze projít pouze cca `log_2(10000)` = 13 záznamů, což je podstatně rychlejší.
- Nastavte navíc také, aby hodnoty v tomto sloupci byly unikátní, protože v této tabulce nebudeme chtít ukládat duplicitní hodnoty emailu. Pokud nastavíte ve sloupci, aby obsahoval unikátní hodnoty, v rámci tabulky se automaticky zaindexují.

![image](https://github.com/user-attachments/assets/10cee2c4-7b55-4ccd-8357-abd31f4fd05c)


- Vytvořte registrační stránku, kde pro registraci budete vyžadovat pouze email a heslo. Heslo ukládejte do databáze v zahašované podobě pomocí funkce `password_hash()`.
- Při ukládání uživatele z registrace defaultně nastavte stupeň oprávnění `privilege` na `1` (běžný uživatel)
- Zaregistrujte se několik krát a ručně v phpmyadmin u jednoho z nich změňte stupeň oprávnění `privilege` na `2` (manažer) a u jednoho dalšího nastavte hodnotu `3` (administrátor)
- Vytvořte stránku pro přihlášení pomocí emailu a hesla. Heslo zde porovnáte s hashem pomocí funkce `password_verify`. Po přihlášení přesměrujte uživatele na hlavní stránku.
- Vytvořte potřebné stránky pro testování následujících požadavků, nebo použijte stránky z předchozího domácího úkolu (registration.php, update-item.php, remove-item.php, create-item.php)
- Omezte přístup webu tak, aby ho mohli používat jen přihlášení uživatelé, tj. ve všech stránkách (kromě `index.php`, `registration.php` a `login.php`) provedete kontrolu, zda je uživatel přihlášen, pokud ne, přesměrujete ho na přihlašovací stránku
- Omezte přístup k stránkám `update`-item, `remove-item`, `create-item`, aby byly přístupné jen manažerovi a administrátorovi
- Vytvořte stránku `user-privileges.php`, která bude přístupná jen administrátorovi, zde budou zobrazeni všichni uživatelé. U každého uživatele umožníte nastavování jeho stupně oprávnění `privilege`.

<!--
- Vytvořte stránku `world-clock`, kde budou zobrazeny hodiny z minimálně 5 časových zón. Zóny definujte dle měst. U každého času uveďte název města. Použijte formáty datumu a času dle lokálních zvyklostí, viz https://en.wikipedia.org/wiki/Date_format_by_country. Uveďte i časový rozdíl u jednotlivých zón na `Europe/Prague`.
-->

## That's all folks
- Ukázkové řešení: https://eso.vse.cz/~nguv03/cv10/ - nemá rozlišení oprávnění ;)
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv10/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- termín odevzdání den před příštím cvičením

![joke](http://2.bp.blogspot.com/-lPUHMvUOSvU/UrdAJaa6cCI/AAAAAAAAAUE/rZaz7axnl4Y/s1600/tech_support_security.jpg)