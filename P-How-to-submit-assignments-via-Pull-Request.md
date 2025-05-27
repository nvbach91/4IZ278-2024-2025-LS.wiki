## Cílem je dostat vaše práce na [main branch](https://github.com/nvbach91/4IZ278-2024-2025-LS/tree/main/www/) skrze `code review` pomocí tzv. Pull Requestu
- v návodu se vyskytují placeholdery:
  - `USERNAME` nahraďte svým GitHub `username`
  - `XNAME` nahraďte svým školním `xname`

## Prerekvizita
- Musíte mít právo na zápis do tohoto repozitáře
- Právo na zápis Vám přidělí vyučující na základě Vámi nahlášeného GitHub username v Issue https://github.com/nvbach91/4IZ278-2024-2025-LS/issues/1, viz úvodní e-mail ze začátku semestru a [tady](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki)

## Postup
- Vytvořte si ve svém PC složku `www`, v ní složku `XNAME` a v ní složku pro práci, kterou chcete odevzdat (např. `cv01`, `cv02`, `sp`) a kódy zde ukládejte
  - **vytvářejte názvy složek a souborů vždy malými písmeny (kromě souborů PHP tříd)**
  - takže pro prvním cvičení budete mít např. tyto soubory: 
    - `/www/XNAME/cv01/index.php`
    - `/www/XNAME/cv01/css/main.css`

![image](https://user-images.githubusercontent.com/44003338/108239499-44c1c400-714a-11eb-94bd-bb43be0ddd55.png)

- Zajděte na domovskou stránku tohoto repozitáře https://github.com/nvbach91/4IZ278-2024-2025-LS
- Klikněte na `Add file > Upload files`

![image](https://github.com/nvbach91/nvbach91/assets/20724910/f7b115f4-89ab-45be-8ba4-4ea8ec4187cc)

- Přetáhněte **celou** složku `www` na nahrávací plochu
- Ověřte si, že se nahrály všechy potřebné soubory
  - POZOR: pokud nahráváte projekt založený na nějakém frameworku, který využívá composer dependencies (např. Laravel), musíte nejprve složku `vendor` a případně `node_modules` ze složky projektu dočasně vyndat
- Do `Commit change message` doplňte `XNAME-cv01`
- Vyberte možnost `Create a new branch for this commit and start a pull request`
- Do názvu branch napište `XNAME-cv01` viz obrázek
- Do zprávy napište webový odkaz URL na svoji aplikaci

![image](https://github.com/nvbach91/nvbach91/assets/20724910/b26c74e4-d4fb-4382-acf5-f1f2b3bb2b16)

- Klikněte na `Commit changes`
- V dalším kroku si prohlídněte nahrané soubory
- Potom klikněte na `Create pull request`

![image](https://github.com/nvbach91/nvbach91/assets/20724910/8d6b35b8-720c-4d26-883e-7e447f903322)

- Poté bude práce řádně odevzdána. Student bude oznámen ohledně opravy v rámci Pull Requestu

![image](https://github.com/nvbach91/nvbach91/assets/20724910/7bfd4fec-d223-417c-a848-0cf4b2a50734)


## Průběh opravy 
- Vyučující bude psát komentáře přímo do zdrojového kódu v rámci Pull Requestu
- Sledujte průběh opravy a případně zareagujte na podněty vyučujícího

## Pokračování ve vývoji a odevzdání dalších verzí nebo oprav
- Další změny v odevzdaném kódu proveďte v původních souborech a odevzdáte ještě jednou stejným způsobem (ale už si nebudete vytvářet novou branch a budete nahrávat nové verze práce přímo do Vámi vytvořené branch, dokud nebude Pull Request schválen a uzavřen). 
- **Postup**: Na domovské stránce repozitáře si **vyberete tu svoji branch**, kterou jste vytvořili pro odezvdání tohoto kódu a nahrajete si novou verzi práce kliknutím na `Add file > Upload files` a nahráním celé složky `www`

![image](https://github.com/nvbach91/nvbach91/assets/20724910/487b5d79-f0d9-4930-80e0-b662374ac8c0)

![image](https://user-images.githubusercontent.com/44003338/108241162-d41ba700-714b-11eb-9371-7e410f4b0918.png)

![image](https://github.com/nvbach91/4IZ278-2024-2025-LS/assets/20724910/9629f513-16e0-4496-9041-88c3056cee36)


## Výmaz existujících souborů v branchi
V případě, že potřebujete smazat nějaký soubor nebo složku ve stávajícím Pull Requestu, postupujte následovně:
1. na domovské stránce repozitáře vyberte svoji branch,
1. otevřete soubor nebo složku, který chcete odstranit,
1. klikněte na ikonu koše,
1. vyplňte důvod mazání,
1. vyberte možnost `commit directly to the branch`,
1. klikněte na `Commit changes`.

![image](https://github.com/nvbach91/nvbach91/assets/20724910/609701e5-b6cd-4aa5-bbbf-a92dbb03833d)

