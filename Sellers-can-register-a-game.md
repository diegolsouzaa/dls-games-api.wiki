# Epic 1: Sellers can register games  

I as a seller.  
Want to register a game.  
So I can sell the games.  

Rules  
- Only seller can register games.  
- should be register a game inserting "title", "description", "price", every fields are mandatories  
- If a buyer try to register a game, the system should return error  

## Test Scenarios

@highPriority  
**Scenario: Seller Register game sucess**  
 Given that the seller has a valid token  
 When try to register a game inserting "title", "description" and "price"  
 Then the game should be registered  

@highPriority  
**Scenario: Seller cannot register game if token is invalid**  
 Given that the seller has a invalid token  
 When try register a game inserting "title", "description" and "price"  
 Then the system dont should register the game  
 And should return error message  


@highPriority  
**Scenario: Buyer cannot register game**  
 Given that the buyer has a valid token  
 When try register a game inserting "title", "description" and "price"  
 Then the system dont should register the game  
 And should return error message   
  
@LowPriority  
**Scenario: seller cannot register game without mandatory fields**  
 Given that the seller has a valid token  
 When try register a game without "title", "description" and "price"  
 Then the system dont should register the game  
 And should return error message  
 


