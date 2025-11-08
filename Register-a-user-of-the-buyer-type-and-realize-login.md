# Epic 3: It Should be possible register buyers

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
  Then the buyer should be register  

@HighPriority  
**Scenario: Login byuer sucess**  
 Given that the buyer has been registered  
 When the buyer insert Email, Password  
 Then the login should be successful  
 And a token should be return  

@HighPriority  
**Scenario: It should not login if buyer not registered**  
 Given that the buyer has not registered  
 When the buyer tries insert email and password in login  
 Then a message de user not registered should return  

 
 


 




