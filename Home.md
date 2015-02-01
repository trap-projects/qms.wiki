Queue Management System.

Restaurant Example:

* Story 1: As a customer, i should be able to checkin to a restaurant, with X Guests.
* Story 2: As a customer, I should be able to see the estimated wait for a lunch/dinner table.
* Story 3: As a customer, once i m checked in it would notify me that the table is ready.
* Story 4: As a restaurant owner, I would be able to allocate table based on the people in queue. (optimization of allocation of tables)
* Story 5: As a customer, I should be able to view the menu while i m waiting and also be able to order food in advance, so that once i m at the table the food can be ready to await further wait time.
* Story 6: As a customer, I should be able to pay for food when i am done.
* Story 7: As a owner of the restaurant, i would be able to find out how many people were served and the distribution of party size that visited on each day of the week.
* Story 8: As a owner of the restaurant, i would be able to look at the estimated wait time on each day of the week and also by the hour.
* Story 9: As a owner of the restaurant, i would be able to see what kind of food gets consumed the most on a specific day.
* Story 10: As a owner of the restaurant i would be able to see how many people stopped waiting and quit (lost business) on a specific day of the week.
* Story 11: As a owner i get to see the loyalty of each customer and customers
* Story 12: As a owner, i would be able to look at a typical meal time spent by each party on the table for lunch/dinner.

This requires a rest api which allows you to do the above transactions and customer your phone to perform the transactions as a customer

The system also requires a console for the restaurant owner to allocate tables to manage queue and perform other transactions.

First Screen to Check in Customer with # of Guests

Once you checkin you get estimated wait time and a token. Hopefully we can use unique identifier from provider Id to track.

A visit id is created based on checkin for that customer and the date.

A tabbed view controller is displayed with Menu and table view controller. The user adds the items to the check out bucket.

Once the items are added, The user places order for the items.

Once the items are fulfilled the user goes to pay tab and pays with his phone.