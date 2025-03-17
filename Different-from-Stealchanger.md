# Terminologies
MissChanger (MC)

Stealchanger (SC)

# Different tool mount design
Although the motion are very similar, the pin systems server difference purposes on MC versus SC.

On SC. The pins double-up as the mounting system and the bed probe rail. This dictates that the fit of the pins and sleeves must be tight enough for accurate probing, while also being loose enough for reliable tool-change. Pins and sleeves that has the required tolerance are mostly 4mm and above. The balance between mounting and probing also extended to the attachment force from the magnets, as high attraction means more successful tool-change, but lower probe precision.

On MC. The pins serve only as the mounting system, and the bed probe function is left to the MGN9H rail. This mean the pin system can be optimised for tool-change, which 2x the mounting force from the magnets. Furthermore, the fourth pin, as an additional constraint, serves to add a slight pre-load to the mount. That pre-load mitigates the trouble with low tolerance pins, sleeves, and printed parts. Also, keeping the pins on the corners leaves room in centre section for future modifications (if the MGN9H rail is to be replaced).

However, admittedly, the system of MC adds complexity and reduce rigidity.

# Tool-change mechanism
On SC. The tool-change motions (XYZ) are all handled by the gantry. More specifically, it requires the gantry to move down (Z) to dismount the tool-head. The benefit of this mechanism is its relative simplicity. The dock for SC is simple piece that latches-on and holds the tool-head. This make it much easier to expand the scope for the project to support more tool-heads. In addition, it is more space efficient to not have the docked tool-heads in the XY space all the time. 

On MC. The Z component of the docking motion is allocated to the dock, which has a sliding ramp that pushes the tool-head up. This design allows MC to avoid the need to travel all the way up to the static dock for tool-change. This mechanism is also much more suitable for Voron Trident, where the gantry is fixed in the Z direction.
