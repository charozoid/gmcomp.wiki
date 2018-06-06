`local minigame = {}`

`minigame.name = "Random Props"`
`minigame.loadout = nil`
`minigame.phases = {{	["name"] = "Prebuild", 
		["time"] = 10,
		["startfunc"] = function() 
			print("Prebuild start")
		end,
		["endfunc"] = function() 
			print("Prebuild end")
		end
	}}

`minigame.customtools = {"weld", "axis", "wheel"}`
`minigame.propfunc = function()`
		`if SERVER then`
			`BBS:PickRandomProps(10)`
		`end`
	`end`

`BBS:AddMinigame(minigame)`