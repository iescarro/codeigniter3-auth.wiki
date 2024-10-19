<p align="center"><img src="https://github.com/iescarro/codeigniter3-auth/raw/main/art/logo.png" alt="Logo CodeIgniter3 Auth"></p>

<p align="center">
    <a href="https://packagist.org/packages/iescarro/codeigniter3-auth"><img src="https://img.shields.io/packagist/dt/iescarro/codeigniter3-auth" alt="Total Downloads"></a>
    <a href="https://packagist.org/packages/iescarro/codeigniter3-auth"><img src="https://img.shields.io/packagist/v/iescarro/codeigniter3-auth" alt="Latest Stable Version"></a>
    <a href="https://packagist.org/packages/iescarro/codeigniter3-auth"><img src="https://img.shields.io/packagist/l/iescarro/codeigniter3-auth" alt="License"></a>
</p>

## Introduction

To give you a head start building your new CodeIgniter3 application, we are happy to offer authentication and application starter kits. These kits automatically scaffold your application with the routes, controllers, and views you need to register and authenticate your application's users.

While you are welcome to use these starter kits, they are not required. You are free to build your own application from the ground up by simply installing a fresh copy of CodeIgniter3. Either way, we know you will build something great!

## CodeIgniter3 Auth

CodeIgniter3-Auth is a minimal, simple implementation of all of CodeIgniter3's authentication features, including login, registration, password reset, email verification, and password confirmation. In addition, it includes a simple "profile" page where the user may update their name, email address, and password.

CodeIgniter3-Auth's default view layer is made up of simple templates, no styles.

## Installation

First, you should create a new CodeIgniter3 application. Follow the manual installation instructions below.

```
composer require iescarro/codeigniter3-auth
```

After Composer has installed the package, you should run the install command. This command publishes the authentication views, routes, controllers, and other resources to your application. CodeIgniter3-Auth publishes all of its code to your application so that you have full control and visibility over its features and implementation.

```
php vendor/iescarro/codeigniter3-auth/install
```
