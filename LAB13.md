# Cvičení 13 - It Ain't Over 'til It's Over

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/main/10-mvc
- https://github.com/4iz278/cviceni/tree/main/11-json-xml
- https://github.com/4iz278/cviceni/tree/main/12-crud

## Náplň cvičení
- .htaccess
- generování PDF
- emailování
- SMTP servery
- strukturované datové formáty
- HTTP metody, CRUD, REST API
- reminder: pilotní pull request SP

## .htaccess
- soubor pro lokalni konfiguraci Apache serveru, případně i PHP
- konfigurace platí pro aktuální adresář a všechy pod adresáře
- časté využití pro PHP projekty je např. znepřístupnění zdrojových souborů a konfiguračních souborů projektu tak aby je nešlo zobrazovat pomocí URL, [viz např. zde](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-deploy-Laravel-on-eso.vse.cz)
- příklady: [příklad](https://github.com/nvbach91/4IZ278-2024-2025-LS/tree/main/www/nguv03/cv13/htaccess1), [příklad](https://github.com/nvbach91/4IZ278-2024-2025-LS/tree/main/www/nguv03/cv13/htaccess2)
```apache
# allow indexing with +, disallow with -
Options +Indexes

# fancy indexing
IndexOptions FancyIndexing

# change the default entry point (default is index.php)
DirectoryIndex main.php

# ignore/exclude/hide file extensions
IndexIgnore *.txt *.ico

# define custom extension for php parsing
AddType application/x-httpd-php .xp

# restricting access to a certain file
<files python.conf>
    order allow,deny
    deny from all
</files>

# block access of multiple files
<FilesMatch "\.(ps|ts|pem)">
    order allow,deny
    deny from all
</FilesMatch>
```
```apache
# directive to enable rewrite
RewriteEngine On

# set conditions for the rules that follow

## if the request URL matches a directory dont apply any rules
RewriteCond %{REQUEST_FILENAME} !-d

## if the request URL matches a file dont apply any rules
RewriteCond %{REQUEST_FILENAME} !-f

## if the request URL matches a symlink dont apply any rules
RewriteCond %{REQUEST_FILENAME} !-l

# rules

## RewriteRule   pattern       substitution      modificators/flags
RewriteRule      ^(.*)$        index.php?path=$1   [QSA,L]


# R - redirect
# R=301 - redirect permanent
# QSA - append the query string to the final URL
# L - last rule/redirect in the list
# F - disable access to files
```

## Generování PDF
- http://mpdf.github.io/
- generuje PDF z HTML - WOW!
- instalace:
```bash
composer require mpdf/mpdf
```
- příklad
```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

$mpdf = new \Mpdf\Mpdf();
$mpdf->WriteHTML('<h1>Hello world!</h1>');
$mpdf->Output('doc.pdf');
```


## Posílání emailů
- funkce `mail()` - viz [příklad](https://github.com/nvbach91/4IZ278-2024-2025-LS/tree/main/www/nguv03/cv13/mailing/mail.php)
```php
mail($to, $subject, $message, $headers);
```
- pro pokročilejší maily s přílohami atp. je k dispozici řada knihoven, pomocí kterých si e-mail postupně seskládáte
  - **PHP Mailer** - viz [příklad](https://github.com/nvbach91/4IZ278-2024-2025-LS/tree/main/www/nguv03/cv13/PHPMailer.php)
    - jednoduchá, srozumitelná knihovna umožňující poslat např. HTML mail s přílohami nejen sendmailem, ale i přes SMTP server
    - pro základní použití stačí jen jeden soubor, pro komplexní instalaci využijte composer
- Doporučeno využít SMTP služby např. Google Workspace, Sendgrid, Amazon SES - jsou na to knihovny
- obecné doporučení: neprovozujte vlastní SMTP server, musí se záplatovat, škálovat, balancovat, a pravděpodobně skončíte na blacklistu

## JSON
- jednoduchý formát odvozený od zápisu objektů v jazyce JavaScript (JavaScript Object Notation)
- výhody
  - podpora ve velkém množství jazyků
  - datově úsporný
  - jednoduchý i při ručním vytváření
- nevýhody:
  - není standartní mechanismus kontroly dat - je nutné kontrolovat v rámci zpracovávající aplikace
  - existuje json schema, ale není moc podporované a využívané
  - nepodporuje jmenné prostory
```json
[
    {
        "name": "dave",
        "age": 42
    }, 
    {
        "name": "jessie",
        "age": 17
    },
    {
        "name": "dana",
        "age": 23
    }
]
```
```json
{
    "10": {
        "jmeno": "Josef",
        "prijmeni": "Novák",
        "email": ["josef.novak@nekde.cz", "josef.novak@nikde.com"]
    },
    "12": {
        "jmeno": "Eva",
        "prijmeni": "Adamová"
    }
}
```

## AJAX aplikace
- komunikace mezi prohlížečem a serverem bez znovu načtení celé stránky
- prohlížeč pošle asychronní požadavek na server a server vrátí příslušný obsah
- klient:
```js
$.post({
    url: './users.php',
    dataType: 'json',
}).done((resp) => {
    const users = resp.map((user) => $(`<li class="user">${user.name}: ${user.age}</li>`));
    $('#users').empty().append(users);
});
```
- server:
```php
<?php
    $data = 
    [                               // [
        [                           //   {
            'name' => 'dave',       //     "name": "dave",
            'age' => 42,            //     "age": 42,
        ],                          //   },
        [                           //   {
            'name' => 'jane',       //     "name": "jane",
            'age' => 22,            //     "age": 22,
        ]                           //   }
    ];                              // ]
    echo json_encode($data);
```

## CRUD aplikace REST API
- použijeme [Postman](https://www.postman.com/) jako REST testovací klient
- principy
  - `Create - POST`
  - `Read   - GET`
  - `Update - PUT`
  - `Delete - DELETE`
- **hlavička**
```php
<?php
    header("Content-Type: application/json;charset=utf-8");
    $usersDB = new UsersDB();
```
- **Read**
```php
<?php
    //if $_SERVER['REQUEST_METHOD'] == 'GET';
    $data = $usersDB->fetchAll();
    echo json_encode($data);
```
- **Create**
```php
<?php
    //if $_SERVER['REQUEST_METHOD'] == 'POST';
    $newUser = ['name' => $_POST['name'], 'age' => $_POST['age']];
    $id = $usersDB->create($newUser);
    echo json_encode(['success' => true, 'id' => $id]);
```
- **Update**
```php
<?php
    //if $_SERVER['REQUEST_METHOD'] == 'PUT';
    parse_str(file_get_contents("php://input"), $put_vars);
    $user = ['name' => $put_vars['name'], 'age' => $put_vars['age']];
    $data = $usersDB->update($put_vars['id'], $user);
    echo json_encode(['success' => true]);
```
- **Delete**
```php
<?php
    //if $_SERVER['REQUEST_METHOD'] == 'DELETE';
    parse_str(file_get_contents("php://input"), $delete_vars);
    $data = $usersDB->delete($delete_vars['id']);
    echo json_encode(['success' => true]);
```

## Lepší je to přes Laravel
```php
// disable CSRF token verification for API routes
// Laravel 11 -> /bootstrap/app.php ->withMiddleware $middleware->validateCsrfTokens(except: [ '/presidents/*' ])
// Laravel 10 -> /app/Http/Middleware/VerifyCsrfToken.php

// /routes/api.php
// these functions should be methods of a Controller
// see this tutorial: https://dev.to/rohitsondigala/creating-a-restful-api-in-laravel-a-comprehensive-guide-27oi

use Illuminate\Http\Request;

function readPresidents ($id) {
    $presidents = [ // obviously fetch data from DB
        [ 'id' => '1', 'name' => 'Barrack Obamama', 'job' => 'US Ex-President' ],
        [ 'id' => '2', 'name' => 'Joe Bidenen',     'job' => 'US President'    ],
        [ 'id' => '3', 'name' => 'Donald Trump',    'job' => 'US Ex-President' ],
    ];
    if ($id) { // filter if there is $id, obviously use SQL SELECT WHERE
        return array_values(array_filter($presidents, function ($president) use ($id) {
            return $president['id'] == $id;
        }));
    }
    // otherwise return all items
    return $presidents;
}
function createPresident (Request $request) {
    // $request->name;
    // $request->job;
}
function deletePresident (Request $request) {
    // $request->id;
}
function updatePresident (Request $request) {
    // $request->id;
    // $request->name;
    // $request->job;
}

// READ all
Route::get('/presidents', function () {
    return response()->json([ 'data' => readPresidents('') ]);
});
// READ by id
Route::get('/presidents/{id}', function (Request $request) {
    return response()->json([ 'data' => readPresidents($request->id) ]);
});

// CREATE
Route::post('/presidents', function (Request $request) {
    return createPresident($request);
});

// DELETE
Route::delete('/presidents/{id}', function (Request $request) {
    return deletePresident($request);
});

// UPDATE
Route::put('/presidents/{id}', function (Request $request) {
    return updatePresident($request);
});
```
