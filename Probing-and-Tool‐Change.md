# 2 different mechanisms
Misschanger doesn't use tap itself as part of the tool-changing system, that's handled by separate pins and bushings.

It is done as such to have two mechanisms that are dedicated and optimised for their specific function. This is in oppose to finding the magnetic attraction strength such that it is strong enough for reliable tool-change engagement while being low enough for accurate probing.

## Probe
The probing weight is 260g, excluding the tool-head weight.

The same MGN9H rail (and 2 N52 magnets) as that for Voron-Tap is fixed to the x/y axis and is used by all the tool-heads for nozzle probing purposes. The Voron-Tap optical sensor is duplicated to all tool-heads, and acts as the detection pin for tool-change.

It is currently not possible to have multiples means of z-offset probing, with MissChanger. Some efforts have been made upstream, in Tapchanger and Stealthchanger in this regard. However, the software is still not polished; and it is too early for anyone but developers to use. Furthermore, the relevant hardware is still rather costly, limiting the number of people (devs and users) who can actually adopt and test this solution.

## Tool-Change
The mounting weight is 1700g, excluding the tool-head weight.

Four pair pin & bushing, in combination with 2 pairs of N25-magnet, are dedicated to the tool-change function.