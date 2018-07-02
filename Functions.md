`	BBS.ChatAddText(ply, Color(), string, Color(), string, etc)` 
  
        Displays a message in the chat box.

        ply is optional, it will send to all players if it is absent.


***

`	BBS:RandomTheme`   


	Returns random theme


***
`	BBS:SetTheme(int themeid)`   


	Sets the current theme


***
`	BBS:PickRandomProps(number rand)`   


	Pick a random table of props from the global prop list


***
`	BBS:PickProps(table propidtable)`   


	Pick a table of props from global prop list. Using table index

	Ex : propidtable = {1, 3, 5, 9, 15}

***


***
` 	BBS:SetMinigame(int Minigame ID)`   


 	Sets the current Minigame

 
***
`	BBS:StartMinigame()`   


	Starts the minigame


***
` 	Entity:GetBBSOwner(ply)`   


 	Gets the owner of entity.


***

`	Entity:SetBBSOwner(Player ply)`   


	Sets the owner of entity.


***
`	Player:GetBBSEntities()`   


	Returns player's entities.


***

`	BBS:GetPhaseTotalTime()`   


	Returns the current phase total time


***
`	BBS:GetPhaseName()`   


	Returns the current phase name


***
`	BBS:GetNextPhaseName()`   


	Returns the current phase name


***
`	BBS.GetPhaseTimeLeft()`   


	Returns the remaining time to the current phase


***
`	BBS:AddTheme(string name, table customtools, table customprops)`   


	Add a theme with a choice of customtools and customprops


***
`	BBS:GetTheme()`   


	Returns the current selected theme

