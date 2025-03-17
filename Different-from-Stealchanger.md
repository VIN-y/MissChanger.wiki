# Why did MissChanger (MC) decided to go with four 3mm pins instead the three 4mm pins,like the Stealthchanger (SC)?

Although the motion are very similar, the pin systems server difference purposes on MC versus SC.

On SC. The pins double-up as the mounting system and the bed probe rail. This dictates that the fit of the pins and sleeves must be tight enough for accurate probing, while also being loose enough for reliable tool-change. Pins and sleeves that has the required tolerance are mostly 4mm and above. The balance between mounting and probing also extended to the attachment force from the magnets, as high attraction means more successful tool-change, but lower probe precision.

On MC. The pins serve only as the mounting system, and the bed probe function is left to the MGN9H rail. This mean the pin system can be optimised for tool-change, which 2x the mounting force from the magnets. Furthermore, the fourth pin, as an additional constraint, serves to add a slight pre-load to the mount. That pre-load mitigates the trouble with low tolerance pins, sleeves, and printed parts. Also, keeping the pins on the corners leaves room in centre section for future modifications (if the MGN9H rail is to be replaced).

However, admittedly, the system of MC adds complexity and reduce rigidity.