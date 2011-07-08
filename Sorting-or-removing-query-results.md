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
