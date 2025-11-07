# Epic 1: Sellers can register games  

I as a seller.  
Want to register a game.  
So I can sell the games.  

Rules  
- Only seller can register games.  
- should be register a game inserting "title", "description", "price", every fields are mandatories  
- If a buyer try to register a game, the system should return error  

@highPriority  
**Scenario: Seller Register game sucess**
 Given that the seller has a valid token  
 When try to register a game, inserting "title", "description" and "price"  
 Then the game should be registered  

// vendedor com token invalido  
// comprador tentando gravar um jogo  
// vendedor tentando salvar o jogo sem os campos obrigatorios  


