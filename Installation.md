The Ticket Evolution Framework for PHP requires PHP 5.3.3 We recommend the most current release of PHP for critical security and performance enhancements.

The recommended way to install is through [Composer](https://getcomposer.org/).

    # Install Composer
    curl -sS https://getcomposer.org/installer | php

    # Add TicketEvolution as a dependency
    php composer.phar require ticketevolution/ticketevolution-php:~2.1

After installing, you need to require Composer's autoloader:

    require '../vendor/autoload.php';
