Both the Ticket Evolution Framework for PHP and Zend Framework require PHP 5. We recommend the most current release of PHP for critical security and performance enhancements, and currently supports PHP 5.2.4 or later.

Although Ticket Evolution Framework for PHP and Zend Framework requires Zend Framework, it does not force you to fully utilize Zend Framework, nor does it force you to use any specific programming design pattern. To quote from the [Zend Framework overview](http://framework.zend.com/manual/en/introduction.overview.html):

>The component structure of Zend Framework is somewhat unique; each component is designed with few dependencies on other components. This loosely coupled architecture allows developers to use components individually. We often call this a "use-at-will" design.


## Where To Put The Files
Once you have a copy of Zend Framework and the Ticket Evolution Framework for PHP available, your application needs to be able to access the framework classes. Though there are [several ways to achieve this](http://www.php.net/manual/en/configuration.changes.php), your PHP [`include_path`](http://www.php.net/manual/en/ini.core.php#ini.include-path) needs to contain the path to the `Ticketevolution` and `Zend`  libraries.

### An Example Layout of Project Files
You can structure your project any way you like as long as both the Zend and Ticket Evolution Frameworks are in your `include_path`. Here is just a simple example.

    YourApplication
    |-- application
    |   |-- Bootstrap.php
    |   |-- configs
    |   |   `-- application.ini
    |-- library (THIS FOLDER MUST BE IN YOUR include_path)
    |   |-- Ticketevolution
    |   `-- Zend
    |-- public
    |   |-- .htaccess
    |   `-- index.php

## Use An Autoloader (Suggested)
Although it is not yet required, we do recommend utilizing `Zend_Loader_Autoloader`.

In this example, we show to to setup `Zend_Loader_Autoloader` to autoload your class files. Make sure the directory where you store your libraries or class is in your `include_path`. You probably want to put this bit of code into your `bootstrap.php` (or similar) file that is included in all your scripts.

    require_once 'Zend/Loader/Autoloader.php';
    $autoloader = Zend_Loader_Autoloader::getInstance();
    $autoloader->registerNamespace('Zend_');
    $autoloader->registerNamespace('Ticketevolution_');
    $autoloader->setFallbackAutoloader(true);