# Installing
Installation of Pepperminty Wiki is quite simple. All the steps you need to take are outlined below.

## Requirements
 - A webserver with PHP 5.4 or later (I haven't actually tested this though)
 - PHP Sessions - These are used to remember whether you have logged in or not. Informaiton about configuring PHP sessions can be found of the [PHP website](https://php.net/manual/en/session.installation.php).

## Getting the Code
Pepperminty wiki runs from a single `php` file. This file is called `index.php` and can be obtained in 4 ways:

### Download a release
You can download a release from the [releases page](https://github.com/sbrl/Pepperminty-Wiki/releases).

### Download the very latest `index.php`
You can download the [very latest version](https://raw.githubusercontent.com/sbrl/Pepperminty-Wiki/master/index.php) from the repository.

### Clone the repository
You can clone the repository to get the code.

### Pack your own box
If you are crazy enough to want to build your own version, you can. Simply clone the repository and run `php build.php`. The build script will not run if there is a file called `index.php` there already though, so you should delete that first. Alternatively, if you are on windows, run `build.bat` and it will delete it for you.

## Changing settings
The settings for your installation of Pepperminty Wiki can be found at the top of the file you downloaded called `index.php`. To change them, simply open `index.php` in your favourite text editor. If you need help / have a question, please either open an issue or send me an email.

Make sure that you don't change anything below the bit that looks like this:
```php
///////////////////////////////////////////////////////////////////////////////////////////////
/////////////// Do not edit below this line unless you know what you are doing! ///////////////
///////////////////////////////////////////////////////////////////////////////////////////////
```