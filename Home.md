# Variant 5 "Music Salon"
"Music Salon" A constantly operating music store sells CDs with recordings of certain artists, received from various manufacturing companies.

**The management of the salon owns the information:**
| Basic | What does it contain? |
| -------------- | ---------- |
| About CDs | compact code, date of manufacture, manufacturer, price of one compact |
| About performers of musical works | the name of the musical work, the author, the performer, the code of the compact |
| About the receipt and sale of compacts | transaction date, transaction code (receipt or sale), compact code, number of copies. |

## The Music salon app has the following information ##
 - 1. Database tables with data integrity constraints.
 - 2. Using the Select statement, it can get the following information:
   - for all compacts – information about the number of sold and remaining compacts of the same type in descending order of the difference; 
   - for the specified compact – information about the number and cost of compacts sold during the specified period; 
   - for a compact, purchased the maximum number of times – give out all the information about it and musical works`(*)`;
   - by the most popular artist – information about the number of compacts sold with his works`(*)`;
   - for each author-information about the number of compacts sold with his records and the amount of money received.
 - 3. Use the Insert, Update, and Delete statements to update the information in the specified tables.
 - 4. A function that prohibits placing information about the sale of compacts in the table if the total number of compacts sold exceeds the total number of received compacts.
 - 5. A function that determines the number of received and sold compacts for each type over the specified period. Pass the start date of
the period and the end date of the period as a parameter. Enter the results in a special table.
 - 6. A function that outputs information about the results of its sale for the specified period`(*)` using the specified compact code.
  
  The buyer can find out the information: data only-see the item marked with `(*)` `(asterisk)` below.



