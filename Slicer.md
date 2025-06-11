This page aims to document the pros and cons of supported slicers and their required setting deviation.

# Prusa Slicer (Default)

The MissChanger project was built and tested with the use of Prusa Slicer. Thus, everything should work perfectly by default.

### Pros

1. Prusa Slicer offers the most coherent set of options to operate a tool-changer.

2. This is where the latest tool-changer features will be released.

3. Official Linux support.

### Cons

1. Latest is not always a good thing. There are software bugs:

    a. Random slicing bugs, require restarts

    b. Non-functional UI options

    c. etc. 

2. Missing quality-of-life features that are present in other slicers. This is unlikely to change, because this same software is used for Prusa's print-farm, where features that are not strictly required (or rarely used) are liabilities.

# Orca Slicer

The tool-changer settings from Prusa Slicer have been slowly integrated and expanded in Orca Slicer. In addition, this slicer host a lot of quality-of-life features and settings.

### Pros

1. Additional feature for general 3D printing. Including:

    a. Tuning prints

    b. Prefer print object location on the bed

    c. etc.

2. Linux support.

### Cons

1. Lack the small details that are enjoyed on Prusa Slicer. Including:

    a. No built in return moves after tool-change. This means that the restoring move for the z position needs to be done immediately after tool-change. It increases the risks of collisions between the nozzle / print job / wipe tower.

2. Delay integration of tool-changer features (sometime for years, and counting).

### Required setting deviation

1. Under `[toolchanger]`, in misschanger_setting.cfg:
```
t_command_restore_axis: z      # The axis to restore, by default
```