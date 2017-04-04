Welcome to the MqSqlDatabaseInterface wiki!

## Current State
Currently the project will allow you to send and receive scores from a MySQL database. This will allow you to add your own global leaderboards with little effort

## Requirements
All that you need is a webserver that supports PHP and MySQL.

## Instructions
1. Create your self a MySQL database on you server. 
2. Setup the username and password for the database.
3. Edit the connect.php file and set the username and passwords for the database;
4. Edit both the getleaderboard.php and submitscore.php files. Find the line $database = "database name"; 
and replace "database name" with the name of your MySQL database.
5. Copy the files in the PHP folder to somewhere on your server. (remember the path)
6. Add the MySqlDatabaseInterface to your project
7. Add `using MySqlDI;`
8. Code
define your leaderboard
 `LeaderboardServer server;`

then create it and put in the url to the login.php that you copied to your server
` server = new LeaderboardServer("web address to login.php", "Leaderboard Server");`

Now set the url to the getleaderboard.php and submitscore.php

  `server.GetLeaderboardUrl = "http://riddlersoftgames.co.uk/database/osrh2h/getleaderboard.php";`
            `server.SendScoreUrl = "http://riddlersoftgames.co.uk/database/osrh2h/submitscore.php";`

Next you need to attach to the onHttpsucesses
first create a function
` static void OnGetLeaderBoard(object o)`
        `{`
            `if (o == null)`
                `return;`
            `List<HighScore> scores = (List<HighScore>)o; //get the scores`
            `//here you can do your code to handle the highscores`
        `}`

next you need to login to the server before you can use it

`server.Login("any name");` 
change any name to the name you want to submit
note this will run and a different thread so it will take time before you are connected

to send a score
`server.SendScore("lb0", 938261, LeaderboardServer.SortOrder.Desending);`

to get a leaderboard
`server.GetLeaderBoard("lb0", LeaderboardServer.SortOrder.Desending);`

## Limitations
There is currently no encryption on the sending of scores