Just a concept...

This matrix, or something like it, should allow for faster Rotation logic updates as well as user-configurable setups.

An array of [Action] objects, containing these parameters:
* [Spell]
* [Priority]
* [Min Combo Points]
* [Max Combo Points]
* [Min Energy]
* [Max Energy]
* [Charges Avail]
* [Talent selected]
* [Current Buff] (Will need to support multiple)
* [Target Debuff] (Will need either/or logic)
* [Target Debuff expiring within (seconds)] (Will need to handle a dynamic value based on CP investment at application)
* [Unless Buffed with]
* [Gear]

So, roll through [Actions], return the first object where all parameters are met.  Rinse & repeat


Current matrix:

Spell	Priority	Min CP	Max CP	Min Energy	Max Energy	Charges Avail	Talent	With Buff	Debuff Maintain	Within	Unless Buffed	
	
***
											
Rupture	1	4		25								
Rupture	2	1		25					Rupture	7	Nightstalker	
Vendetta	3	0		0	80							
Vanish	4	0		0			Subterfuge	Vendetta				
Vanish	5	5		0	0			Vendetta				
Garrote	6	0		45					Garrote	2		
Toxic Blade	7	0		20								
Envenom	8	5		35			Deeper Strategem					
Envenom	9	4		35								
Blindside	10	0		30			Blindside					
Mutilate	11	0		50								
												
Spell	Priority	Min CP	Max CP	Min Energy	Max Energy		Talent	With Buff	Debuff Maintain	Within	Unless Buffed	
Roll the bones	1	4		25				Loaded Dice + Single RTB				
Roll the bones	2	4		25				Single RTB			Ruthless Precision -or- Grand Melee	
Roll the bones	3	4		25					Ruthless Precision -or- Grand Melee or 2xRTB	7		
Killing Spree	4	0		0			Killing Spree				Adrenaline Rush	
Blade Rush	5	0		0			Blade Rush					
Adrenaline Rush	6	0		0								
Marked For Death	7	0	1	0			Marked For Death					
Between The Eyes	8	5		25				Ruthless Precision				
Dispatch	9	5										
Pistol Shot	10		4	45				Opportunity				
Sinister Strike	11											
												
Spell	Priority	Min CP	Max CP	Min Energy	Max Energy		Talent	With Buff	Debuff Maintain	Within	Unless Buffed	Gear
Nightblade	1	1		25					Nighblade	5		
Shadowblade	2											
Shadow Dance	3			90		2						
Shadow Dance	3			80		2	Master of Shadows					
Shadowstrike	4		3	40				Stealthed				
Shadowstrike	5		3	40				Shadow Dance				
Secret Technique	6			30	60		Secret Technique	Symbols of death and Shadowdance				
Symbols of Death	7			35	60			Shadow Dance				
Marked for Death	8											
Vanish	9						Secret Technique					Mantle of the Master Assassin
Vanish	9		2									
Eviscerate	10	4		35								
Backstab	11			35								
