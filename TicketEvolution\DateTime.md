# TicketEvolution\DateTime
`TicketEvolution\DateTime` is an extension of PHP's [`DateTime`](http://php.net/manual/en/class.datetime.php). In addition to all the awesome date handling and comparison features of `DateTime` we have added a few handy constants and most importantly, the ability to easily handle displaying of dates for events which do not have a time and are considered “TBA.”

Upon instantiating a `TicketEvolution\DateTime` object the time is checked for known “TBA” times such as '23:59:59' and '23:59:20'. If the time is considered to be TBA then it is set to '00:00:00', the time that Ticket Evolution uses to indicate TBA.

Additionally, `TicketEvolution\DateTime` via its extension of `DateTime` makes it very easy to display dates and times in nearly any format. An additional method in `TicketEvolution\DateTime`, `formatTbaSafe()` will ensure that times that are considered TBA do not get displayed as '00:00:00'. Instead, “TBA” will be returned as the time portion of your requested date/time format.

#### Example #1 formatTbaSafe() - Output a “TBA Safe” Date
In this example we will output the date of a TBA event.

    // An example Date & Time that might be considered TBA in another system
    $eventDate = '2011-09-09 23:59:59';
    
    $date = new TicketEvolution\DateTime($eventDate);
    
    // Output a “TBA safe” date formatted for readability
    print $date->formatTbaSafe(TicketEvolution\DateTime::DATETIME_FULL_NOTZ);
    
    // Friday, September 9, 2011 TBA