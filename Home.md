Class ChargeAttacker v 0.1  (2023-06-05)

By Hairy77

Usage:
     CA = ChargeAttacker:New('MainAttack')  -- (Mainattack being it's designated name)
     CA.reinforceDistance = 10000           --Change reinforcedistance out to 10kms)
     CA:Start()
 Optional Parameters:
 Default values
ChargeAttacker.retaliateGroupTypes   = { "2S6 Tunguska", "BMP-1" }  -- Specify which group types should retaliate. (Has a default set if not assigned)
ChargeAttacker.reinforceGroupTypes   = { "2S6 Tunguska", "BMP-1" }  -- Specify which unit types are willing to respond to reinforcement calls. (Has a default set if not assigned)
ChargeAttacker.reinforceGroups       = { 'MYGROUP-1' }              -- Use to specify individual groups that can be used for reinforcement
ChargeAttacker.resetDistance         = 1000                         -- (Defaults 1km) - If the attacker has moved more than this from the original place, recalculate the attack
ChargeAttacker.directChargeDistance  = 3000                         -- (Defaults 3km) - If the attacked group is within this range, it will attack directly regardless of other parameters
ChargeAttacker.reinforceDistance     = 7000                         -- (Defaults 7kms) Specify the maximum distance from which reinforcements will be called in
ChargeAttacker.excludeNames          = {'NOMOVE', 'POW'}            -- Specify a substring of group names for excluding. This is a PARTIAL match. Defaults so groups with NOMOVE and POW will not respond
ChargeAttacker.excludeReinforcements = {'NOREINF'}                  -- Specify a substring of group names for excluding as part of reinforcements. This is a PARTIAL match. Defaults so groups with NOREINF in the name will not reinforce. (Handy if you want a group to retaliate directly but ignore requests for reinforcements)
 ChargeAttacker.ChargeRandom          = true                         -- Specify if you want the attacked group to consider flanking or just charge directly
 ChargeAttacker.callReinforcements    = true                         -- (Defaults true) Specify if you want the attacked group to call in reinforcements

                     W A R N I N G 
     -- DO NOT SET THE BELOW PARAMETERS - BROKEN AT THIS TIME
   ChargeAttacker.returnHome   (Leave false) - Specifies if you want the groups to return back to original position when finished ** BROKEN **