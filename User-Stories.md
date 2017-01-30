1) Card: As a Developer, I want simple methods to convert our battleship model from a JSON to a Java object (and vice versa) and communicate between the front and back-ends so that I can easily send the model back to the server or client.
* Conversation: Need to create Java object for model, then convert to JSON and send to client. Need to be able to fetch JSON from client, then convert all elements of the JSON back to Java object for computational operations. Communication between client and server will be done via HTTP methods GET and POST.
* Confirmation: 2 tests - printout/check Java class object values after conversion (and creation), then check the front-end and see if changes have been correctly applied to game board to prove that Java object has been transferred back into JSON.


2) Card: As a Developer, I want a Battleship model that can easily modify itself to implement game actions.
* Conversation: Initial Java object must be created for usage throughout program. Modification will occur server side via Java code - after JSON has been converted to Java object, conditionals can be used to check what the move made was (the GET request in question) and modify values in the Java class (the server side Battleship model).
* Confirmation: Easiest way to test would be via server side printouts (in Spark?)


3) Card: As a User, I want to be able to add a ship so that I can start a game.
* Conversation:
* Confirmation:


4) Card: As a User, I want to have a computerized opponent that can place ships and take turns so that I can play the game.
* Conversation:
* Confirmation:


5) Card: As a User, I want to be able to fire a shot so that I can play the game.
* Conversation: 
* Confirmation:  


6) Card: As a User, I want to see the game board so that I can play the game easily.
* Conversation:
* Confirmation:

7) Card: As a User, I want the game to have winning and losing conditions so I won't be stuck eternally playing the game until some external factor triggers some failure in the code.
* Conversation:
* Confirmation: