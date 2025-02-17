### Návod k používání serveru eso.vse.cz

0. Přístup k serveru **eso.vse.cz** je možný pouze ze školní sítě. Pokud se připojujete z domova, musíte se přihlásit do školní VPN pomocí Cisco Any Connect, viz https://internet.vse.cz/vpn/nastaveni-vpn/
1. Spusťte program [WinSCP/FileZilla](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-Development-tools) a připojte se pomocí:
    - Host name: **eso.vse.cz**
    - User name: **XNAME**
    - Password: **heslo do InSISu**
    - Pokud se Vám to nepodaří, může to být tím, že na serveru eso nemáte založený účet, v tom případě požádejte správce o jeho založení, viz https://eso.vse.cz/
2. Zde uvidíte složku `public_html` (symlink na složku `/home/httpd/html/users/xname/`). Do této složky budete nahrávat své zdrojové kódy. 
    - např. jestli tam nahrajete složku `cv01` obsahující soubor `index.php`, tak tato stránka bude dostupná na adrese https://eso.vse.cz/~xname/cv01/
    - odpovídá to tedy tomuto path `/home/httpd/html/users/xname/cv01/index.php`
    - Nesmíte své soubory nahrávat mimo složku `public_html` a také nesmíte manipulovat se soubory a složkami, které nejsou v této složce.
3. Vedle složky `public_html` uvidíte soubor `mysql-heslo.txt`, ve kterém najdete **heslo** do své MySQL databáze a do phpmyadmin **http://eso.vse.cz/myadmin**

![image](https://user-images.githubusercontent.com/20724910/218310318-5e830962-1185-4674-a96a-767e91fc1a4b.png)

### Troubleshoot
- https://eso.vse.cz/