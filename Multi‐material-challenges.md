## Overall

The reasons multi-material is so much more difficult can be attributed to three general groups of parameters, which are the compromised print environment, the filament management in each tool-head, and general material properties.

## Print Environment

The two specific parameter that are shared between all filaments in a print:
1. Bed temperature
2. Chamber temperature

For multi-colour, there is nothing to consider, just print with the same temperatures as you would do in a traditional single nozzle system.

For multi-material. There need to be a compromise between the materials. Depending on the materials bed temp setting need to be somewhere between 60-80°C, for ABS/PETG/PLA/FLEX, which can not ideal for any material.

**To mitigate the problems:**
1. Ask yourself whether you actually need to combine materials that is this dissimilar in term of print environment parameters, like ABS-PLA. Most of the times, no, no you don't. You will have a far smoother experience if you can swap the ABS out for PETG, or ASA.
2. Use a textured bed. The one that MissChanger is using (as of this writing) here is from LDO, and the texture is so rough that it acts like sand paper and destroyed every cloth that I had used to wipe it. I don't like that, but it works.
3. Use a bed adherence assistance agent. Try a general solution like glue stick first, since it work decently well with everything, and you can always buy some speciality stuff if needed.
4. Avoid printing multiple material on the bed if possible. For example, only print PLA at the interface between the 0 gap support and the PETG overhang. Doing this will allows the avoidance of compromising the PETG print settings, as the bed temp does not need to accommodates any PLA.
5. Active chamber temperature management. This is not the same as adding a chamber heater. It is actually the opposite, most of the times (even with ABS) the chamber will need to be cooled down. It need to stay between 30-40°C for the prints (ABS-PETG-PLA-FLEX) to be more likely to succeed.

## Filament Management
TBD

## Material Properties
TBD