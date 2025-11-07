# Epic 1: It Should be possible register buyers

I as a buyer.  
I want to register with DLS Games.  
So I can search and buy games.  

Rules

- The system should request Name, Email and Password for register
- After register should be possible realize login, inserting Email and password
- The login should be create a token
- If the buyer input Email or password invalid the login should not be attempted and the token should not be create.

## Test scenarios  

@HighPriority  
**Scenario: Register buyer sucess**  
  Given that the buyer has the information for registration  
  When insert Name, Email and Password  
  Then the token must be generated  

@HighPriority  
**Scenario: Login byuer sucess**  
 Given that the buyer have a token  
 When the buyer insert Email, Password and token  
 Then the login should be successful  

@HighPriority
Scenario: It should not login if the token is invalid  
 Given that the buyer have a invalid token
 


 




