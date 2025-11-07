# Epic 2: It Should be possible register sellers  

I as a seller.  
I want to register with DLS Games.  
So I can list my games for sale.  

Rules
- the system should request Name, Email and Password for register
- After register should be possible realize login, inserting Email and passaword
- The login should be create a token
- If the seller input Email or password invalid the login should not be attempted and the token should not be create.

## Test scenarios  

@HighPriority  
**Scenario: Register seller sucess**  
  Given that the seller has the information for registration  
  When insert Name, Email and Password  
  Then the seller should be register 

@HighPriority  
**Scenario: Login seller sucess**  
 Given that the seller has been registered  
 When the seller insert Email, Password  
 Then the login should be successful  
 And a token should be return  

@HighPriority  
**Scenario: It should not login if seller not registered**  
 Given that the seller has not registered  
 When the seller tries insert email and password in login  
 Then a message de user not registered should return  