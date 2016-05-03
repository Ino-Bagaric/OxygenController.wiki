# Oxygen Controller

## Functions

**IsPlayerInWater**

_Description:_ Checking is player in water

_Parameters:_ `(playerid)`

_Returning:_ 1 if is, 0 if not


***


**IsPlayerUnderWater**

_Description:_ Checking is player under water

_Parameters:_ `(playerid)`

_Returning:_ 1 if is, 0 if not


***


**SetPlayerOxygenValue**

_Description:_ Sets the amount of the player's oxygen

_Parameters:_ `(playerid, Float:value)`

_Returning:_ 0 if is amount less than minimum


***


**GetPlayerOxygenValue**

_Description:_ Returning current amount of player's oxygen

_Parameters:_ `(playerid)`

_Returning:_ Float of amount


***

**SetPlayerMaxOxygenValue**

_Description:_ Sets the max amount of the player's oxygen

_Parameters:_ `(playerid, Float:value)`

_Returning:_ 0 if is amount less than minimum(100.0) and more than maximum(5000.0)


***


**GetPlayerMaxOxygenValue**

_Description:_ Returning current maximum amount of player's oxygen

_Parameters:_ `(playerid)`

_Returning:_ Float of amount


***

**GivePlayerOxygenValue**

_Description:_ It adds a certain amount of oxygen to the current amount

_Parameters:_ `(playerid, Float:value)`

_Returning:_ 0 if is amount less than 1.0


***

**GetPlayerOxygenStatus**

_Description:_ Returning current status of player's oxygen

_Parameters:_ `(playerid)`

_Returning:_ 
`OXYGEN_NONE`, 
`OXYGEN_SPENDING` or 
`OXYGEN_REFILL`