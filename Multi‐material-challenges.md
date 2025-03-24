## Overall

The reasons multi-material is so much more difficult can be attributed to three general groups of parameters, which are the compromised print environment, the filament management in each tool-head, and general material properties.

## Print Environment

The two specific parameter that are shared between all filaments in a print:
1. Bed temperature
2. Chamber temperature

For multi-colour, there is nothing to consider, just print with the same temperatures as you would do in a traditional single nozzle system.

For multi-material. There need to be a compromise between the materials. Depending on the materials bed temp setting need to be somewhere between 60-80°C, for ABS/PETG/PLA/FLEX, which is not ideal for any material.

**To mitigate the problems:**
1. Ask yourself whether you actually need to combine materials that is this dissimilar in term of print environment parameters, like ABS-PLA. Most of the times, no, no you don't. You will have a far smoother experience if you can swap the ABS out for PETG, or ASA.
2. Use a textured bed. The one that MissChanger is using (as of this writing) here is from LDO, and the texture is so rough that it acts like sand paper and destroyed every cloth that I had used to wipe it. I don't like that, but it works.
3. Use a bed adherence assistance agent. Try a general solution like glue stick first, since it work decently well with everything, and you can always buy some speciality stuff if needed.
4. Avoid printing multiple material on the bed if possible. For example, only print PLA at the interface between the 0 gap support and the PETG overhang. Doing this will allows the avoidance of compromising the PETG print settings, as the bed temp does not need to accommodates any PLA.
5. Active chamber temperature management. This is not the same as adding a chamber heater. It is actually the opposite, most of the times (even with ABS) the chamber will need to be cooled down. It need to stay between 30-40°C for the prints (ABS-PETG-PLA-FLEX) to be more likely to succeed.

## Filament Management

The three problems that you will need to look out for are: heat creep, oozing, and Filament-Air Retraction-induced Thrashing (FART).

Heat creep is when the heat at the nozzle get soaked up to the cold side of the hot-end, causing the filament to swell and cloaks up. The reason why this is more of a problem for a tool-changer is because there will be long periods of time when the filament is staying still inside the nozzle, i.e. when it is docked. And, specifically for multi-material, a warmer chamber certainly does not help for materials like PLA and FLEX. Solution(s):
* Reduce the nozzle temperature when it is docked, or just out-right turn off the heater.

Oozing occurs when the water inside filament gets boiled, then turned into steam and push more material out than what we would wanted creating these strings and blobs that you now need to deal with. This is most prominent with hydro-scopic materials. Solution(s):
* Use filament dryer for material such as PETG and TPU. 
* Increase the length of length of material to retract before docking the tool.

FART. For materials that are very prone to stringing. The need retraction length upon tool-change is rather substantial, as to ensure that there is not strings forming on the side of the part pulling toward the dock. However, whenever the machine re-extrude that length, it will deliver a blob of material right at the edge of your wipe tower. This happens because air got pulled into with the nozzle during that big retraction, then get trapped and heated up when the filament being pushed through again. It then behave not unlike the oozing problem I spoke of early. The only different is that it will happen to every filament, regardless of how dry they are. Solution(s):
* Retract as little as possible.
* Set negative number for the "extra length on restart" option of the extruder.

## Material Properties
For this, you will to pay attention to: how the material is expected to behave in the compromised print environment, and how all the materials in the print interact with each other. These problems will reveal themselves via the wipe tower. 

PETG and PLA do not stick to each other. So, the wipe may just slap midway through the print. Solution(s):
* Dictate a specific extruder to be responsible for the brim and outer shell of the wipe tower.

Material warping, specifically for ABS. Solution(s):
* Slow down the extruder, via it's maximum volumetric speed.
