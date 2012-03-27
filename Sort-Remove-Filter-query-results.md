
## Sorting Results
If you wish to sort your results after you have retrieved them you want to use the `sortResults()` method of `Ticketevolution_Webservice_ResultSet`. You can sort the results on multiple properties such as by section, then by row then by price.

#### Example #1 Sort ticket_groups results

    $tevo = new Ticketevolution_Webservice($cfg['params']);

    $options = array('event_id' => 136957);

    $results = $tevo->listTicketgroups($options);

    $sortOptions = array(
        'section', // Defaults to SORT_ASC if neither is specified
        'row' => SORT_DESC,
        'retail_price' => SORT_ASC
    );
    $results->sortResults($sortOptions);

## Removing Query Results
There are two methods available for removing results. Both `excludeResults()` and `exclusiveResults()` take an array defining what you wish to remove or keep. `excludeResults()` can be used to remove **ticket_groups** from specific brokers or offices while `exclusiveResults()` will remove all results except the specified brokerages or offices. `exclusiveResults()` is very handy if you are heavily stocked for a specific event and you wish to only show your own inventory or perhaps yours plus that of another broker or two.

Using these methods completely removes those results from your `ResultSet`. If you wish to just use a portion of the `ResultSet` without losing the others look below for how to filter your results (added in v1.9.3).



#### Example #2 Remove ticket_groups based on brokerage_id

    $results = $tevo->listTicketgroups($options);

    $excludeBrokerages = array(
        389,
        691,
        117
    );
    $results->excludeResults($excludeBrokerages, 'brokerage');




#### Example #3 Keep only ticket_groups from two specific offices based on office_id

    $results = $tevo->listTicketgroups($options);

    $exclusiveBrokerages = array(
        223,
        154
    );
    $results->exclusiveResults($exclusiveBrokerages, 'office');


## Filtering Query Results (v1.9.3+)
In some instances you may wish to filter your `ResultSet`. Unlike, `excludeResults()` and `exclusiveResults()` above filtering your results does not remove the results.

One example of when you might wish to filter your results instead of `excludeResults()` might be when listing `ticket_groups` you might wish to first show only those `ticket_groups` marked as `featured`, and then later show the `ticket_groups` that are *not* featured.

#### Example #4 Show *only* `ticket_groups` that are `featured` then ones that are not

    $results = $tevo->listTicketgroups($options);

    $featuredResults = new TicketEvolution_Webservice_ResultSet_Filter_TicketGroups_Featured($results, true);

    foreach ($featuredResult as $ticketGroup) {
        // Display your FEATURED results here
    }

    $nonFeaturedResults = new TicketEvolution_Webservice_ResultSet_Filter_TicketGroups_Featured($results, false);

    foreach ($nonFeaturedResults as $ticketGroup) {
        // Display your NON-FEATURED results here
    }


These filters are also “stackable” allowing you to combine multiple filters at once.


#### Example #5 Show only `ticket_groups` that are `in_hand` and `eticket`

    $results = $tevo->listTicketgroups($options);


    $inHandResults = new TicketEvolution_Webservice_ResultSet_Filter_TicketGroups_InHand($results, true);
    $inHandEticketResults = new TicketEvolution_Webservice_ResultSet_Filter_TicketGroups_ETicket($inHandResults, true);

    foreach ($inHandEticketResults as $ticketGroup) {
        // Display your IN HAND, ETICKET results here
    }

If you are using PHP >=5.4 you can create you own complex filters on the fly using [CallbackFilterIterator](http://us.php.net/manual/en/class.callbackfilteriterator.php).
