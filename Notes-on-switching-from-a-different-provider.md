# For Those Switching From A Different Data or XML Feed Provider
The Ticket Evolution API web service will look familiar to anyone who has previously worked with a different data/XML feed provider before, but there will be some obvious differences as well.

# For Those Switching From Event Inventory’s XML Feed
If you are switching from Event Inventory’s XML feed there are a few differences in data structure and naming you will want to familiarize yourself with. The first has to do with naming of resources.

<table>
<tr><th>Ticket Evolution Name</th><th>Event Inventory Name</th></tr>
<tr><td>Performer</td><td>Event</td></tr>
<tr><td>Event</td><td>Production</td></tr>
<tr><td>Venue</td><td>Venue</td></tr>
</table>

Another major difference is that an Event Inventory `Production` relates to one or two Events via their unique IDs. The headliner or home team is referred to via the `EventID` for a Production, while an opening act or away team is referred to via the `OpponentEventID`.

Ticket Evolution has the ability to attach an infinite number of Performers to an Event. (Imagine having the entire lineup of Coachella performers being attached to the Coachella event, or all 8 teams of a March basketball tournament being attached to the single event.)

As such, Ticket Evolution’s Events may return a list of Performers for a single Event. Home teams or headliners are denoted by having the `is_primary` value set to true.
