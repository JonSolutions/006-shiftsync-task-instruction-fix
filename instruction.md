Hey, I was looking into the TicketFlow app after the box office reported some issues this weekend, and I found a few things we need to patch.

First, there's a boundary logic bug in the checkout flow. If a VIP tier has exactly one seat left and someone tries to buy it, the system rejects it as sold out. The logic should accept the purchase if it perfectly hits the capacity limit. Also, the tax math is dropping pennies due to float rounding. A $19.99 ticket with a 10% tax evaluates to $21.98, but it needs to round properly to exactly $21.99.

I also noticed that refunded tickets aren't being filtered out of the venue's capacity totals. We need to make sure refunded orders are entirely excluded from the active ticket counts. Related to that, the UI state is stale; when you click the refund button, the "Tickets Sold" number doesn't update until you manually refresh the page. It should immediately fetch and display the updated count as soon as the refund action completes.

The delete button for canceled events is completely unresponsive, likely due to a route parameter mismatch, but clicking it should successfully remove the event. There's also a race condition on the "Buy Ticket" button where rapid double-clicking charges the user twice and issues duplicate tickets for the same seat. We need a guard to block duplicate rapid submissions. Finally, the attendee list container is missing its overflow CSS. Right now, it just cuts off after a few names, but it needs a vertical scrollbar so we can scroll down and see the rest of the list.

<img src="/app/problem_assets/broken.png" alt="the attendee list cut off after a few names with no way to scroll" width="900" />

<img src="/app/problem_assets/target.png" alt="the same attendee list scrolled down, showing later names like Attendee 4 and 5 that were unreachable before" width="900" />
