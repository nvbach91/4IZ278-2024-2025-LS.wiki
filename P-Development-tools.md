# Nastavení vývojového prostředí a nástrojů na vlastním PC

### Instalace prohlížeče
- https://www.google.com/chrome/

### Instalace editoru kódu VS Code
- https://code.visualstudio.com/download
- v editoru si nainstalujte Plugin [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)

![image](https://user-images.githubusercontent.com/20724910/218848828-49cdbed6-cc7d-48a0-98a4-2ee3c2630124.png)

<!--
### Instalace Git
- https://git-scm.com/downloads

## Integrace Gitu ve VS Code
1. Otevřete VS Code a klikněte na **File > Preferences > Settings**.
1. Klikněte na tři tečky vpravo nahoře a vyberte **Open settings.json**.
1. V pravé části vložte následující konfigurační kód a uložte. Tohle slouží k propojení Gitu ve VS Code.
    ```js
    {
        "terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
        "git.path": "C:\\Program Files\Git\\bin\\git.exe"
    }
    ```
1. Ve VS Code si otevřete integrovaný terminál pomocí **Ctrl + `**. Měl by Vám naskočit terminál s barevnými písmeny.
-->

### Instalace XAMPP (lokální Apache server pro vývojové účely)
- https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/ (nejnovější verze 8.x.x installer)
- Vytvořte si zástupci na soubor XAMPP Control Panel **`C:\xampp\xampp-control.exe`** a dejte ho na plochu
- Otevřete XAMPP Control Panel a u **Apache** klikněte na start
- V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP
- V průzkumníku Windows otevřete složku **`C:\xampp\htdocs`** a zde smažte vše
- Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5
- Obsah tohoto souboru může být např.:
```php
<?php
echo 'Hello world!';

```

### Instalace FTP pro nahrávání souborů na server
- WinSCP (Windows) https://winscp.net/eng/download.php
- nebo Filezilla (MacOS) https://filezilla-project.org/
- viz také návod na školní server https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-eso.vse.cz

---

# Nastavení vývojového prostředí a nástrojů v PC učebnách VŠE

### Instalace prohlížeče
- https://www.google.com/chrome/

### Instalace editoru kódu VS Code
- Stáhněte si **VS Code** v zip distribuci (portable) - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download).
- Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\vscode\`**
- Vytvořte si odkaz na soubor **`D:\Users\XNAME\Programs\vscode\Code.exe`** a umístěte ho na plochu.
- v editoru si nainstalujte Plugin [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)

![image](https://user-images.githubusercontent.com/20724910/218097913-eded14e0-1a2d-4636-a2dc-52e0a111eb67.png)

<!---
### Integrace Gitu ve VS Code
- Otevřete VS Code a klikněte na **File > Preferences > Settings**.
- Klikněte na tři tečky vpravo nahoře a vyberte **Open settings.json**.
- V pravé části vložte následující konfigurační kód a uložte. Tohle slouží k propojení Gitu ve VS Code.
```js
{
    "terminal.integrated.shell.windows": "D:\\Programy\\GIT\\bin\\bash.exe",
    "git.path": "D:\\Programy\\GIT\\bin\\git.exe"
}
```
- Ve VS Code si otevřete integrovaný terminál pomocí **Ctrl + `**. Měl by Vám naskočit terminál s barevnými písmeny.
-->

### Instalace XAMPP pro lokální vývoj
- Stáhněte si **XAMPP Portable** [https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/) (nejnovější verze 8.x.x)
- Rozbalte obsah zip souboru do nové složky **`D:\Users\XNAME\Programs\xampp\`**
- Vytvořte si odkaz na soubor XAMPP Control Panel **`D:\Users\XNAME\Programs\xampp\xampp-control.exe`** a dejte ho na plochu.
- Otevřete XAMPP Control Panel a u **Apache** klikněte na start.
  - Pokud se Vám Apache nespustí, spusťte tento soubor **`D:\Users\XNAME\Programs\xampp\setup_xampp.bat`** a zkuste znova
- V Google Chrome zadejte url **`http://localhost`**, měla by se Vám zobrazit domovská stránka XAMPP
- V průzkumníku Windows otevřete složku **`D:\Users\XNAME\Programs\xampp\htdocs`** a zde smažte vše
- Vložte sem Váš první **`index.php`** soubor a v Google Chrome dejte F5
- Obsah tohoto souboru může být:
```php
<?php
echo 'Hello world!';

```


### Instalace FTP pro nahrávání souborů na server
- na školním PC už by měl být nainstalován [WinSCP](https://winscp.net/eng/download.php)
- viz také návod na školní server https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-eso.vse.cz

<!---

### Poznámky: 
1. Pokud používáte vlastní PC, stáhněte si instalačku VSCode z [https://code.visualstudio.com/download](https://code.visualstudio.com/download).
2. Pokud používáte vlastní PC, stáhněte si instalačku Git z [https://git-scm.com/downloads](https://git-scm.com/downloads) a nainstalujte Git někam na disk **C:**, a pak je potřeba v tom nastavení nahradit odpovídajícími cestami k těmto souborům takto.
```js
{
    "terminal.integrated.shell.windows": "C:\\cesta\\ke\\slozce gitu\\bin\\bash.exe",
    "git.path": "C:\\cesta\\ke\\slozce gitu\\bin\\git.exe"
}
```
3. Pokud používáte vlastní PC, stáhněte si instalačku XAMPP z [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html).

-->

