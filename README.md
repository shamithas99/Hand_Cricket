HandCricket is a Multiplayer game which became popular among school Kids.Here we play it with a computer and its a one-on-one game.
Multiplayer games require socket programming in order to send and receive data bi-directionally at any moment. Sockets are endpoints of a communication link between two programs running on a network. It is bound to an IP address and port number. Thus by connecting two sockets we can allow them to communicate in real time. Internet connected applications that need to operate in real time use socket programming. For example:
Web pages showing live notifications (Facebook, Twitter)
 Chat apps (Whatsapp, Messenger)
 Multiplayer online games (Pubg, Fortnite)
KEY POINTS :
	1.It is a client-server model.
	2.IPV6 addressing mode is used
	3.Transport layer protocol : TCP protocol
METHODOLOGY
Connection Setup- A socket is created in the server program which is bound to an IP address and port number. The clients who participate in the game should be connected to this IP address to send and receive data to the server and vice versa. 

Game Setup- Multiple games can be created with a unique game id for each game. Each game requires two clients/players and all the clients are connected to the same server. If only one client is connected to the server at any time the client needs to wait for another client with the same game id in order to begin the game.

The client opens a socket connection with the server, only if the server program is currently running. The client then sends data to server, informing the server that it has connected to the respective address and port. A part of the server program is threaded (continuously running in background) and receives data from the client for resetting game, computing score, and accepting player’s moves. 

Moves- In each game of hand-cricket two clients are required one of whom is the batsman and the other is the bowler. Both the batsman and bowler are required to make a move, they can choose numbers from (1 to 6) as their move.

Score- Each time the players make a move the score of the batsman is cumulated. At any time if the move of the batsman is same as that of the bowler, the batsman is declared to be out. The players will now switch their role and the present batsman becomes the bowler and the present bowler becomes the batsman. Once again the players make their move and the score of the batsman is computed. Once the batsman is declared to be out, the score of the first and second batsman is compared. The batsman/client with the most score is declared as the winner and least score is declared as the loser. In case both the scores are equal the game is a tie. 
