

# Cvičení 12 - Such pattern, much intel, wow!

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni (12)

## Náplň cvičení
- Model (Beginner friendly)
- View (Beginner friendly)
- Controller (Beginner friendly)
- Laravel ToDo app
<!-- - Teamwork -->

## Model-View-Controller (MVC)
- Softwarová architektura - Návrhový vzor (Design pattern)
  - Vzor/Pattern = Osvědčený přístup k řešení problému, vznik z výzkumu
- Jedním z nejčastěji používaných (je základem populárních knihoven a frameworků)
- Cílem je separovat funkcionalitu, logiku a UI v aplikacích
- Snahou je dobře organizovat aplikace (organized programming) pro snadnou týmovou práci
  - Nejen u MVC, ale i jiných
- Webové frameworky založené na MVC - i částečně:
  - Ruby on Rails - složky Models, Views, Controllers
  - Codeigniter - složky Models, Views, Controllers
  - Django - nemá striktní složkovou strukturu
  - Laravel - 
  - Zend - 
  - Express - velmi flexibilní
  - Angular - client framework - View
  - Vue - client framework - View
  - React - client framework - View
- Je vidět, že existuje více způsobů implementace MVC

## Standardní průchod MVC
![image](https://user-images.githubusercontent.com/20724910/57068627-975e9180-6cd2-11e9-8d1b-afec771b8ff7.png)

## Model
- Mozek aplikace - získává data z DB a manipuluje s nimi
- Interaguje s jakoukoliv databází pomocí nějakého driveru
  - Nemusí to být RDB nebo DDB, může to být i jednoduchý soubor
  - CRUD operace
- Komunikuje s Controller
  - Controller si vyžádá data z Model a zaktualizuje View
- V některých případech může Model přímo aktualizovat View

## View
- Uživatelské rozhraní, to co uvidí uživatel
- HTML, CSS, zahrnuje dynamické hodnoty z Modelu
- Komunikuje s Controller
- V praxi se používá tzv. template engine - šablonovací pluginy
  - Blade
  - Handlerbars
  - Pug/Jade
  - EJS
  - ERB
  - Hammer
  - Mustache
  - Underscore

## Controller
- Přijímá a zpracovává vstupy z View nebo URL
- Naslouchává tyto data na GET, POST, PUT, DELETE, ... requesty
- Vkládá data do Model
- Mění data v Model
- Získává data z Model, vloží je do View v podobě proměnných
- Lze poslat stránku bez jakýchkoliv proměnných (statická stránka)

## "Pseudocode"
```php
URL: https://example.com/users/profile/1

/routes
    users/profile/:id <- $Users.getProfile(id)

/controllers
    /Users
        require '../models/UserModel';
        class Users {
            function getProfile (id) {
                $profile = $UserModel.getProfile(id)
                renderView('../views/users/profile', $profile)
            }
        }

/models
    /UserModel
        require '../database/pdo';
        class UserModel {
            function getProfile(id) {
                return $pdo.prepare('SELECT * FROM users WHERE id = :id').execute(['id' => id]).fetchAll();
            }
        }

/views
    /header
    /footer
    /users
        /profile
            // include '../../header';
            <h1>${profile.name}</h1>
            <ul>
                <li>Email: ${profile.email}</li>
                <li>Phone: ${profile.phone}</li>
            </ul>
            // include '../../footer';
```

## Návod k rozchození Laravel projektu
- Nainstalujte si Laravel framework pomocí `composer` a vytvořte nový Laravel projekt a spusťte ho
- POZOR: musí to být Laravel verze 10.3.3, protože Laravel 11 potřebuje PHP 8.2 a na serveru eso je pouze PHP v8.1.20

![image](https://github.com/nvbach91/nvbach91/assets/20724910/f338f24c-f82a-4ecc-82d5-c7fb1d4b93aa)
- Před spuštením `composer` si ověřte jeho instalaci podle https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/LAB11#composer-tutorial
```bash
$> composer -V
Composer version 2.7.5 2024-05-03 16:23:40
PHP version 8.2.12 (C:\xampp\php\php.exe)
$> type C:\xampp\php\php.ini | findstr extension=zip
extension=zip
$> mkdir cv12
$> cd cv12
$> composer create-project laravel/laravel:10.3.3 todoapp
   // nainstalujeme Laravel verzi 10.3.3 kvůli kompatibilitě s PHP v8.1.20 která je na serveru eso.vse.cz
   // ... Installation in progress ...
$> cd todoapp
$> php artisan serve
``` 
- po instalaci se nám vygeneruje defaultní Laravel projekt, jehož struktura vypadá následovně:

![image](https://github.com/nvbach91/nvbach91/assets/20724910/99c4440c-df70-45d6-9395-d9cb8f2ca292)

### Kompatibilita na serveru eso.vse.cz
- na serveru eso.vse.cz běží PHP verze 8.1.20, přitom některé dependencies Laravelu vyžadují PHP 8.2+
- můžeme však donutit composer aby nainstaloval kompatibilní verze dependencies tak, že do souboru `/composer.json` pod `"config"` přidáme položku
```json
"config": {
  ...
  "platform": {
    "php": "8.1.20"
  }
}
```
- zastavíme `php artisan serve` a poté spustíme příkaz `composer update` a dostaneme downgrade některých balíčků a projekt bude kompatibilní s PHP v8.1.20:
```ruby
$> composer update
Package operations: 0 installs, 4 updates, 0 removals
  - Downgrading symfony/string (v7.0.7 => v6.4.7): Extracting archive
  - Downgrading symfony/css-selector (v7.0.7 => v6.4.7): Extracting archive
  - Downgrading symfony/event-dispatcher (v7.0.7 => v6.4.7): Extracting archive
  - Downgrading symfony/yaml (v7.0.7 => v6.4.7): Extracting archive
```
- opět spustíme `php artisan serve` pro lokální vývoj

### Vytvoření view a vygenerování HTML obsahu včetně dat
-  nyní otevřeme stránku `http://localhost:8000` - jedná se o vzorovou stránku od Laravelu, jejíž zdrojový kód najdeme ve složce `/resources/welcome.blade.php`
- tento soubor promažeme a nahradíme vlastním HTML obsahem, např. stránka s nadpisem `Welcome` poté stránku v prohlížeči znovu načteme pomocí F5
- vytvoříme další stránku `/resources/profile.blade.php` s nadpisem `Profile` a aby tato stránka byla přístupná, musíme ji vystavit jako URL v router souboru `/routes/web.php` přidáním následujícího kódu
```php
// add a GET route /profile and return the profile view /resources/profile.blade.php
Route::get('/profile', function () {
    return view('profile');
});
```
- stránku `Profile` otevřeme v prohlížeči pomocí odkazu `http://localhost:8000/profile`
- do této stránky bychom chtěli předat data, to uděláme takto
```php
// in file /routes/web.php
return view('profile')->with(['key1' => 'value1', 'key2' => 'value2']);

// in file /resources/profile.blade.php
<div>{{ $key1 }}</div>
<div>{{ $key2 }}</div>
```
- stránku včetně předaných dat ověřte znovunačtením stránky `Profile`
  - je zřejmé, že v praxi nebudou data takto staticky v kódu - je potřeba je získat z databáze a pak je předat do views - tohle si ukážeme v aplikaci todo list níže
- jako procvičení si vytvořte další stránku např. `/resources/shop.blade.php` a vystavte je pod vhodným URL route

### Todo aplikace
- **Popis aplikace**: v aplikaci bude možné vytvářet záznamy todo s názvem a stavu dokončení, každé todo lze odstranit, označit jako dokončené, vrátit do nedokončeného stavu.
- Zdrojový kód této aplikace najdete [zde](https://github.com/nvbach91/4IZ278-2023-2024-LS/commit/9e7afa467e520269a50355820fabe534634b5882) (pouze změny oproti výchozímu kódu, který byl vygenerován Laravelem - založíme si Laravel projekt pomocí composera a provedeme úpravy v kódu)

![image](https://github.com/nvbach91/nvbach91/assets/20724910/4bcce218-9aad-41ec-9a04-afded394f01a)

#### Databaze - pripojeni, Model, migrace
- pro tuto aplikaci budeme pouzivat databazi MySQL, takze spustime databazi v XAMPP, vytvorime novou databazi s nazvem `todolist` a pote v Laravel projektu nastavime udaje propojeni k databazi v souboru `/.env`
```env
# set the database connection parameters
# don't forget to change to production parameters when deploying
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=todolist
DB_USERNAME=root
DB_PASSWORD=

# change the session mechanism to use file instead of database
SESSION_DRIVER=file
```
- nyni potrebujeme v databazi vytvorit tabulku a jeji strukturu kam budeme ukladat todo zaznamy, toto muzeme udelat klasicky klikanim v phpmyadmin, nicmene Laravel umoznuje lepsi zpusob definice databazove struktury pomoci tzv. `migrations` kde muzeme strukturu definovat v PHP kodu a pote ji aplikovat v databazi
  - spustime prikaz `php artisan make:model Todo -m` a tim vytvorime model, resp. tridu `Todo` (pro tabulku `todos`) v souboru `/app/Models/Todo.php` a k ni i migracni soubor `/database/migrations/YYYY_MM_DD_HHMMSS_create-todos_table.php` v ramci ktereho budeme definovat jednotlive sloupce tabulky 
  - v metode `up()` uvedeme jake sloupce potrebujeme v tabulce `todos`
```php
 public function up(): void {
    Schema::create('todos', function (Blueprint $table) {
        $table->id();                // column primary key
        $table->timestamps();        // column created_at, updated_at
        $table->string('title');     // column title - text
        $table->boolean('finished'); // column finished - 0 / 1
    });
}
```
- spustime migraci prikazem `php artisan migrate` a po jeho provedeni se podivame do phpmyadmin a zjistime, ze tabulka `todos` je vytvorena s nasimi pozadovanymi sloupci

![image](https://github.com/nvbach91/nvbach91/assets/20724910/aab66052-e00d-4b93-8adf-07dcc7b43d34)
- pokud potrebujeme zmenit databazovou strukturu tak jen zmenime tyto migracni soubory podle potreby a pote resetujeme databazi a zaroven znovu migrujeme strukturu pomoci prikazu `php artisan migrate:fresh`
- POZOR: spouštět příkazy na serveru eso je složité, proto pro nastaveni databazove tabulky na serveru eso pouzijte metodu export/import do SQL z lokalni databaze do databaze na serveru (z phpmyadmin na lokalnim PC do phpmyadmin na serveru eso)

#### Controller
- pro veškerou logiku ovládání modelu používáme tzv. controllery
- vytvoříme `TodoListController` pomocí prikazu `php artisan make:controller TodoListController` tim se nam vytvori novy soubor `/app/Http/Controllers/TodoListController.php` kde najdeme tridu `TodoListController` v ramci ktere budeme implementovat metody pro ovladani modelu
```php
namespace  App\Http\Controllers;
use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\Todo;

class  TodoListController extends Controller {
	public function saveTodo(Request $request) {
	    $newTodo = new Todo();
	    $newTodo->title = $request->title;
	    $newTodo->finished = 0;
	    $newTodo->save();
	    return redirect('todos');
	}
}
```
- metoda `saveTodo` bude mit za ukol vytvorit novou instanci tridy Todo a do ni ulozi
  - nazev todo, ktery je obsazen v HTTP pozadavku,
  - stav todo nastavi defaultne na 0 (nedokonceno),
- tuto metodu budeme volat, kdyz nam prijde HTTP pozadavek, a tohle chování si nadefinujeme v router souboru `/routes/web.php`
```php
use App\Http\Controllers\TodoListController;
...
Route::post('/todo', [TodoListController::class, 'saveTodo'])->name('saveTodo');
```
#### View
- pro vygenerování konečného HTML obsahu použijeme blade šablony
- vytvoříme novou stránku/šablonu `todos.blade.php` kde bude formular s jednim textovym polem a tlacitkem pro odeslani formulare pomoci HTTP metody POST na URL `/todo` ktery je definovan v router souboru `/routes/web.php`
- to, na jaký URL se formulář odešle, se definuje jako hodnota atributu `action` elementu `<form>`, zde použijeme funkci `route($nazev_routu)` kde `$nazev_routu` je nazev routu definovaneho v router souboru `/routes/web.php`
- v ramci elementu `<form>` nezapomeneme vlozit i CSRF token pomoci direktiry `@csrf` a v inputu nezapomeneme na atribut `name` abychom na serveru dostali hodnotu z tohoto inputu
```php
<form method="POST" action="{{ route('saveTodo') }}">
    @csrf
    <input placeholder="title" name="title">
    <button>Submit</button>
</form>
```
- vystavime stranku `todos.blade.php` pod URL GET `/todos` a stranku otevreme
```php
Route::get('/todos', function () {
  return view('todos');
});
```
![image](https://github.com/nvbach91/nvbach91/assets/20724910/d769fabd-4575-47a4-80a6-bebc0214db55)

- podíváme se na zdrojový kód HTML pomocí Ctrl+U a podíváme se na to, jak vypadá výsledný URL v atributu `action` pro odeslání formuláře
```html
<form method="POST" action="http://localhost:8000/todo">
```
- aplikaci vyzkousime zadanim nazvu todo do formulare a odesleme - co by se melo stat:
  - vytvori se HTTP pozadavek POST a odesle se na URL POST `/todo`
  - aplikace tento pozadavek prijme a spusti patricnou metodu `TodoListController::saveTodo` ktera dostane na argumentu datovy objekt se hodnotou `title` z inputu z formulare
  - provede se ukladani zaznamu do databaze, coz si muzeme overit v phpmyadmin
  - nakonec skript presmeruje uzivatele zpatky na stranku GET `/todos` pomocí funkce `redirect()`

![image](https://github.com/nvbach91/nvbach91/assets/20724910/13c745d3-9035-4b5a-8ca7-d2def4a888bc)

- nyni zobrazime tyto todo zaznamy na strance `todos.blade.php` tak, ze zavolame metodu `Todo::all()` modelu `Todo` a vracena data predame do metody view
```php
Route::get('/todos', function () {
    $todos = Todo::all();
    return view('todos')->with([ 'todos' => $todos ]);
});
```
- v souboru `todos.blade.php` tato data zobrazime
```php
<ul>
    @foreach ($todos as $todo)
        <li>
            <div>{{ $todo->id }} {{ $todo->title }}</div>
        </li>
    @endforeach
</ul>
```
![image](https://github.com/nvbach91/nvbach91/assets/20724910/cd915264-d4ac-4a29-959f-f85c4bb6c0fc)

- dále přidame k jednotlivým todo jedno tlačítko Delete v podobě elementu `<form>` s CSRF tokenem, metodou DELETE a název routu `deleteTodo`, a potřebujeme dodat i `id zaznamu` do funkce `route()` jako druhý argument, abychom potom na serveru věděli, který záznam budeme odstraňovat z databáze
```php
<form method="POST" action="{{ route('deleteTodo', $todo->id) }}">
    @csrf @method('DELETE')
    <button>Delete</button>
</form>
```
![image](https://github.com/nvbach91/nvbach91/assets/20724910/a6301e2c-eeda-49b9-a6b5-e417228d8988)

- tento `id zaznamu` zjistíme na serveru jako parametr metody `TodoListController::deleteTodo` do níž byl tento id předán z routu `Route::delete(...)` - všimněte si syntaxi URL routu, konkrétně proměnné části `{id}`
```php
// /routes/web.php
Route::delete('/todo/{id}', [TodoListController::class, 'deleteTodo'])->name('deleteTodo');

// /app/Http/Controllers/TodoListController.php
public function deleteTodo($id) {
    Todo::where('id', $id)->delete();
    return redirect('todos');
}
```
- obdobně postupujeme pro změnu hodnoty `finished` todo záznamu, akorát použijeme HTTP metodu PUT v routu a v metodach `finishTodo` a `unfinishTodo` 
```php
// /resources/views/todos.blade.php
 @if($todo->finished == 1)
    <form method="POST" action="{{ route('unfinishTodo', $todo->id) }}">
        @csrf @method('PUT')
        <button>Unfinish</button>
    </form>
@else
    <form method="POST" action="{{ route('finishTodo', $todo->id) }}">
        @csrf @method('PUT')
        <button>Finish</button>
    </form>
@endif

// /routes/web.php
Route::put('/todo/{id}/finish', [TodoListController::class, 'finishTodo'])->name('finishTodo');
Route::put('/todo/{id}/unfinish', [TodoListController::class, 'unfinishTodo'])->name('unfinishTodo');

// /app/Http/Controllers/TodoListController.php
public function finishTodo($id) {
    $todo = Todo::find($id);
    $todo->finished = 1;
    $todo->save();
    return redirect('todos');
}

public function unfinishTodo($id) {
    $todo = Todo::find($id);
    $todo->finished = 0;
    $todo->save();
    return redirect('todos');
}
```
![image](https://github.com/nvbach91/nvbach91/assets/20724910/0253cf1d-195e-4d02-a0cc-bc9a4ff57168)

#### Validace vstupu
- pokud input necháme prázdný a formulář odešleme, dostaneme chybu
```
SQLSTATE[23000]: Integrity constraint violation: 1048 Column 'title' cannot be null
```
- musíme definovat, že title je pro routu POST `/todo` povinným parametrem a v případě jeho absence se musí vypisovat chybu, k tomu si vytvoříme `Request` třídu `TodoRequest` spuštěním příkazu `php artisan make:request TodoRequest` a tím se nám vytvoří nový soubor `/app/Http/Requests/TodoRequest.php`
- v této třídě nalezneme 3 metody
  - metoda `authorize()` pro autentizaci (`true` = uspěšná autentizace, `false` = neúspěšná autentizace), nastavíme proto návratovou hodnotu na `true` a tím říkáme, že tento požadavek nevyžaduje autentizaci
  - metoda `rules()` vrací pole pravidel, které popisují parametry požadavku, zde přidáme dvojici `'title' => 'required|string|max:32'` a tím říkáme, že požadavek má povinnou textovou hodnotu `title` a maximální délka tohoto textu je 32 znaků
  - metoda `messages()` slouží jako překlad chyb, to této metody můžeme napsat něco jako:
```php
public  function  messages() {
  return [
	'title.required' => 'Missing title',
	'title.string' => 'Invalid title format',
	'title.max' => 'Title exceeded max length of 32 characters',
  ];
}
```
- Třídu `TodoRequest` použijeme v souboru `TodoListController.php` následovně:
```php
use App\Http\Requests\TodoRequest;
...
public  function  saveTodo(TodoRequest  $request) {
  ...
}
```
- Pokud by došlo k porušení definovaných pravidel požadavku (server dostane požadavek bez hodnoty `title`, v blade šabloně dostaneme objekt s chybami, které můžeme pak vypsat do HTML
```php
@if($errors->has('title'))
  <p style="background-color: red">{{  $errors->first('title') }}</p>
@endif
```
![image](https://github.com/nvbach91/nvbach91/assets/20724910/7a4438dc-008f-4c9a-b999-2594158d8b7a)

## Jak nasadit projekt na server eso.vse.cz
- https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-deploy-Laravel-on-eso.vse.cz

<!--
## Týmová práce na cvičení
- Studenti se rozdělí do 3 skupin - Model, View, Controller - a vytvoří webovou aplikaci v PHP Laravel pro NeoNASA
  - Aplikace bude umět zobrazovat seznam vesmírných stanic (space station - SS) a galaxií (GX)
  - Zobrazte i jednotlivé SS a GX podle jejich id z URL parametru
  - Každá SS patří do nějaké galaxie - je potřeba mít i tabulku galaxií
  - Když uživatel rozklikne jednu GX tak dostane ji včetně seznam SS, které se v ní nachází
  - Pro každou SS evidujte název, vesmírný 3D GPS a obrázek
  - Pro každou GX evidujte název, velikost a obrázek
- Jeden student bude mít speciální roli Project Manager a bude mít za úkol koordinovat týmy, zkompletovat kód od všech skupin, rozchodit aplikaci na eso.vse.cz a dodat zdrojové kódy na GitHub
- Práce bude hodnocena 2 body pro všechny účastníky
- Práci odevzdejte do konce semestru (před zkouškovým obdobím)
  - Všechny skupiny odevzdají svou práci v Pull Requestu
  - Skupina Model = název PR: neo-nasa-model
  - Skupina View = název PR: neo-nasa-view
  - Skupina Controller = název PR: neo-nasa-controller
  - v Pull Request napište všechny xname členů v týmu
- Pracujte ve svých složkách
  - /models/
  - /resources/views/
  - /routes/

-->

- [Návod jak nahrát Laravel project na server eso.vse.cz](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-deploy-Laravel-on-eso.vse.cz)

## Domácí úkol
- dodělat todolist aplikaci
- Ukázkové řešení: 
  - https://eso.vse.cz/~nguv03/cv12-todoapp/todos
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv12-todoapp/todos
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2024-2025-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- termín odevzdání den před příštím cvičením

## It kinda ends here
![joke](https://i.imgur.com/Rpi4aoh.jpg)