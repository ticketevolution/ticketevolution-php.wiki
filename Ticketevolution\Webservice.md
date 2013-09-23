#Ticketevolution\Webservice
## Introduction
The `Ticketevolution\Webservice` is a simple client for using Ticket Evolution’s API web service. It has been designed to make utilizing the web service extremely simple.

`Ticketevolution\Webservice` enables developers to retrieve information from all endpoints of the Ticket Evolution API. 

Examples include:

* Brokerage information such as
    * Brokerages
    * Offices
    * Users
* Catalog Resources such as
    * Categories
    * Events
    * Performers
    * Venues
    * Venue Configurations
* Inventory information such as
    * Ticket Groups
    * Orders
    * Quotes
* EvoPay information such as
    * Accounts
    * Transactions

As the API grows to include even more options, `Ticketevolution_Webservice` will be updated to include all new options.

In order to use `Ticketevolution\Webservice`, you should already have a Ticket Evolution *API token* as well as a *secret key*. To get a key and for more information, please visit the [API Credentials section](https://settings.ticketevolution.com/brokerage/credentials) of the Ticket Evolution Settings app.

>### Attention
>Your Ticket Evolution API token and secret keys are linked to your Ticket Evolution identity, so take appropriate measures to keep them private. 

#### Example #1 Search For A Performer

In this example, we search for performers with ‘Chris’ in the name.

    $cfg['params']['apiToken'] = (string) 'TEVO_API_TOKEN';
    $cfg['params']['secretKey'] = (string) 'TEVO_SECRET_KEY';
    
    $tevo = new Ticketevolution\Webservice($cfg['params']);
    
    $options = array('page' => 1,
                     'per_page' => 10);
    
    $results = $tevo->searchPerformers('Chris', $options);
    
    foreach ($results as $performer) {
        echo $performer->name . '<br />' . PHP_EOL;
    }
> Note:
>Note: You may instantiate the `Ticketevolution\Webservice` object by passing an associative array of options as shown above or by passing a `Zend_Config` object. 

## Types of Methods
Currently there are three main types of methods in `Ticketevolution\Webservice`: `List`, `Search` and `Show`. You will find that each method name is a combination of the method type and the resource you are querying such as `listBrokers()`, `searchEvents()` and `showVenue()`.

Refer to the [Ticket Evolution API documentation](http://api.ticketevolution.com/) to see what possible key/values are returned for each operation.

Any results which include a date or datetime will return that value as a `[[Ticketevolution\Date]]` object which extends the standard [`Zend_Date`](http://framework.zend.com/manual/en/zend.date.html) object, making it very simple to display or compare dates and times in any format.

### list*() Methods
`List*()` methods generally return multiple results based upon the specific method and return results based upon the parameters supplied. See the [Ticket Evolution API documentation](http://api.ticketevolution.com/) to see what parameters are valid for each method.

#### Example #2 List Venues
In this example, we return a list of venues. We return 25 venues starting with the 51st venue available.

    $tevo = new Ticketevolution\Webservice($cfg['params']);
    
    $options = array('page' => 3,
                     'per_page' => 25);
    
    $results = $tevo->listVenues($options);
    
    foreach ($results as $venue) {
        echo $venue->name . '<br />' . PHP_EOL;
    }

### search*() Methods
`search*()` methods are used to search for a result matching the query string and may return zero to many results. Not all resources that have `list*()` or `show*()` methods have a `search()` method. See the [Ticket Evolution API documentation](http://api.ticketevolution.com/) to see which resources allow searching.

####Example #3 Search For Events
In this example, we search for any events with ‘World Series’ in the name.

    $tevo = new Ticketevolution\Webservice($cfg['params']);
    
    $options = array('page' => (int)1,
                     'per_page' => (int)10);
    
    $results = $tevo->searchEvents('World Series', $options);
    
    foreach ($results as $event) {
        echo $event->name . '<br />' . PHP_EOL;
    }

### show*() Methods
`show*()` methods are used to display a single item based upon its unique ID. `show*()` methods do not return multiple items and have no required or optional options.

#### Example #4 Show a Performer by ID
In this example, we retrieve a single performer (Rolling Stones) based upon their unique ID (9688).

    $tevo = new Ticketevolution\Webservice($cfg['params']);
    
    $results = $tevo->showPerformer(9688);
    
    foreach ($results as $performer) {
        echo $performer->name . '<br />' . PHP_EOL;
    }

####Example #5 Exception Handling
As of version 2.1.0 `Exception` handling has been improved to return different types of `Exception`s depending on what the problem is. in **ANY** place where you make an API call you should be catching and handling `Exception`s. Here’s an example:

    $tevo = new Ticketevolution\Webservice($cfg['params']);
    
    $options = array(
        'page' => (int) 1,
        'per_page' => (int) 10
    );
    
    try {
        $results = $tevo->searchEvents('World Series', $options);
    } catch(\TicketEvolution\ApiInvalidRequestException $e) {
        // Invalid parameters were supplied

        // Put something here to gracefully handle this situation

    } catch (\TicketEvolution\ApiAuthenticationException $e) {
        // Authentication with the API failed

        // Put something here to gracefully handle this situation

    } catch (\TicketEvolution\ApiConnectionException $e) {
        // Network communication failed

        // Put something here to gracefully handle this situation

    } catch (\TicketEvolution\ApiException $e) {
        // Something went wrong with the request

        // Put something here to gracefully handle this situation

    } catch (\Exception $e) {
        // Something else happened, probably unrelated to TicketEvolution

        // Put something here to gracefully handle this situation

    }

    
    foreach ($results as $event) {
        echo $event->name . '<br />' . PHP_EOL;
    }

