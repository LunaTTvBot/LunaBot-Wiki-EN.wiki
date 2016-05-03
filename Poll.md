# Poll Plugin
by Patrick Conrad (SuNflOw1991)

## How it works:
The broadcaster and the moderators are able to create polls. You can manage them with !start, !list, !delete, !abort and !reset. Polls once created can not be changed afterwards because the command syntax would be to complex but you can create as many polls as you want. You can execute all commands directly to the bot via whisper chat or via public chat. There is only one exception: The start command. This can only be executed via public chat because the bot has to know where to send the message in which he tells the users to vote.  
Let's take a closer look at how it works:

### Create a poll
First, you have to create at least one poll. This can be made with a title (normally a question) or without.  
To create a poll with title use this syntax:
```
!poll create(TITLE) OPT1|OPT2|...
```
To create a simpler poll without a title:
```
!poll create OPT1|OPT2|...
```
As you can see, you can add as many options as you want. You have to separate them with the pipe character `|`.  
The bot will answer to you with an id. You need this id to work with this poll.

### List all polls
If you don't remember which poll´s you have created you can get a list of all created polls with:
```
!poll list
```
This will give you a list with all polls, their id´s and options. You can also see in which state what poll is.

### The poll states
A poll can have one of four different states:
* Created - The poll is created and you can start the poll
* Started - The poll is started and can be aborted
* Aborted - The poll is aborted and you can reset, delete or restart the poll
* Finished - The poll is finished and you can restart, delete and reset the poll. Also you can request the results.

### Start a poll
If you want to start a poll you need the poll id and you can tell the bot how long the users can vote.  
To start the poll with id 1 for 2 minutes type:
```
!poll start 1 2
```
If you don't specify the time parameter, the poll will be open for votes for 5 minutes.  
To start the poll with id 1 for 5 minutes type:
```
!poll start 1
```

### Abort a poll
Maybe you want to abort a poll.  
To abort the poll with id 1 type:
```
!poll abort 1
```
The poll is now in the aborted state. To restart this poll use the restart command or reset the poll and start it later. There are no results available for aborted polls.

### Restart a poll
Once you have aborted a poll you need to run the restart or reset command followed by the start command to reuse this poll. The restart command let you specify the time parameter. Of course, this command can also be used for finished polls to restart them.  
To restart a poll with id 1 for 2 minutes type:
```
!poll restart 1 2
```
To restart a poll with id 1 for 5 minutes type:
```
!poll restart 1
```

### Reset a poll
If a poll is aborted or finished and you want to restart it you can use the reset command to reset the poll. Then the poll will be in the created state again. This makes sense for finished polls that needs to be started later but the results should not longer be available.  
To reset the poll with id 1 type:
```
!poll reset 1
```

### Delete a poll
If you did a mistake or you no longer need a specific poll you can delete it with:
```
!poll delete 1
```

### Get results & detailed information
Once a poll has been finished successfully the bot will print which option has the most votes and how great the  percentage was. If you want to get the full result for all options, you can use the result command.  
To get detailed information about poll 1 type:  
```
!poll result 1
```

### Voting
Once a poll is started the bot will tell every user to vote for it. That can be made by typing:
```
!vote 1 1
```
The first 1 is the id of the poll. The second 1 is the id of the option which the user wants to vote. The option id follows the order options where given by poll create command.

## Change List:
| Date | Description |
| -------------- | --- |
| __2016.05.02__ | Simplify some commands by removing ':'.<br>Old Syntax is still supported.<br>Add !vote command Description |
| __2016.04.29__ | First release |