# How to deploy a Laravel project on eso.vse.cz server

In this guide, you will learn how to deploy your Laravel project on eso.vse.cz which is an Apache server.

## Step 1 - Create a Laravel project via composer on your local machine
```console
$> composer create-project laravel/laravel my-project
```
- This command will download and install a fresh copy of Laravel in a new `my-project` folder within your current directory.
- Test and develop your project locally at http://localhost:8000
```console
$> cd my-project
$> php artisan serve
```

## Step 2 - Change the project .htaccess file
- the default Laravel `.htaccess` file does not work on eso.vse.cz so we must modify it
- change the content of the file `~/my-project/public/.htaccess` to the following

```apacheconf
Options -Indexes

RewriteEngine On

# Handle Authorization Header
RewriteCond %{HTTP:Authorization} .
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

# Redirect Trailing Slashes If Not A Folder...
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} (.+)/$
RewriteRule ^ %1 [L,R=301]

# Send Requests To Front Controller...
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```


## Step 3 - Upload the entire project to the server and add write permissions
- upload the Laravel `my-project` folder (including the `vendor` folder) to your web root folder `public_html`
- add write `+w` permissions for `~/my-project/storage/` folder and all files and folders inside it (recursively)

![image](https://user-images.githubusercontent.com/20724910/220974923-a1dce1ad-e9a7-4246-ad9b-55f28672b7d5.png)


## Step 4 - Create a public-accessible symlink folder
- create a new symlink `app` - you can name this symlink however you want, depending on how the URL to your application should look like
- this symlink should point to the `~/my-project/public/` folder

![image](https://user-images.githubusercontent.com/20724910/220977051-47e87bd9-caa5-44f9-b74b-08196ae425e2.png)


## Step 4 - Test your app
- go to you app's URL, e.g. https://eso.vse.cz/~xname/app/

## Step 5 - Hide your project folder
- we do not want to expose the Laravel files and any sensitive information in the `.env` file
- currently, if anyone goes to `https://eso.vse.cz/~xname/my-project/.env` they will be able to view the content of this file, which is obviously dangerous
- to hide everything inside the `my-project` folder, create the following `.htaccess` file and upload it to that folder

`~/my-project/.htaccess`
```apacheconf
RewriteEngine on
RewriteRule ^.*$ - [R=403]
```

## References
- https://laravel-news.com/subfolder-install
- https://github.com/nvbach91/4IZ278-2020-2021-LS/issues/273
