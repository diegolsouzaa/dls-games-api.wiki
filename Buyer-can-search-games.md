# Epic 4: Buyers can search games to buy  

I as a Buyer.  
Want to search games.  
So i can decide my purchase.  

Rules
- Only buyers can search games.  
- It should be possible to view a list of registered games in alphabetical order.  
- It should be possible to search for a game using its title.
- The list should contain a maximum of 10 games; if there are more registered games, they should be displayed on subsequent pages, limited to 10 items per page.
- Sellers can't search games.  

## Test scenarios  

@HighPriority  
**Scenario: Buyer to be able to  search games at list**  
 Given that have a buyer registered in system  
 And that have games registered  
 When the buyer search a list of games  
 Then should see a list in alphabetical order  
 

@HighPriority  
**Scenario: The game list should contain 10 games per page**  
 Given that have a buyer registered in system  
 And that have 20 games registered  
 When the buyer search a list of games  
 Then should see 2 pages  
 And each page should have 10 games  

@highPriority  
**Scenario: The game list should contain 10 games per page**  
 Given that have a buyer registered in system  
 And that have 4 games with title "resident evil"  
 When the buyer search by title "resident evil"    
 Then should see 4 games in list  

@highPriority  
**Scenario: Seller cannot search game**  
 Given that have a seller registered in system  
 And that have 4 games with title "resident evil"  
 When the seller search game by title "resident evil"  
 Then no list should be returned  
 And the system should return error message about permission  

@highPriority  
**Scenario: Seller cannot search game**  
 Given that have a seller registered in system  
 And that have games registered in system  
 When the buyer search a list of games  
 Then no list should be returned  
 And the system should return error message about permission
 


