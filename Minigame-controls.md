`	GM:PlayerLoadout(ply)`   


	Controls gamemode loadout or uses default loadout


***
`	GM:PlayerSpawnProp(ply, model)`   


	Only make the player be able to spawn the allowed props


***
`	GM:PlayerInitialSpawn(ply)`   


	Delays timer creation 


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
`	BBS:AllowProps(table propindex)`   


	Adds the prop to the allowedprops table and networks to the client


***
` 	BBS:AddMinigame(string name, int buildtime, table loadout, table phases)`   


 	Add a custom Minigame to the game

 	phases = {{["name"] = "", ["time"] = 0}}
 
***
`	BBS:GetMinigame()`   


	Returns the current Minigame table


***
`	BBS:GetMinigameTools()`   


	Returns the Minigame tools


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
`	Player:CanTouch(Entity ent)`   


	Returns if player is allowed to touch/interact with that entity.


***
`	Entity:SetBBSOwner(Player ply)`   


	Sets the owner of entity.


***
`	Player:GetBBSEntities()`   


	Returns player's entities.


***
` 	BBS:StartRoundTimer()`   


 	Manages the round timer on the clientside

 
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
` 	BBS:StartCLTimer()`   


 	Broadcast signal to players to start their round timer

 
***
`	BBS:SendTimer(ply)`   


	Sends the current timer and roundstate to the player


***
`	BBS:SetIdle()`   


	Called after the voting ends


***
`	BBS:SetIdle()`   


	Called after the voting ends


***
`	BBS:AddTheme(string name, table customtools, table customprops)`   


	Add a theme with a choice of customtools and customprops


***
`	BBS:GetTheme()`   


	Returns the current selected theme

