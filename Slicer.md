This page aims to document the pros and cons of supported slicers and their required setting deviation.

# Prusa Slicer (Default)

The MissChanger project was built and tested with the use of Prusa Slicer. Thus, everything should work perfectly by default.

### Pros

1. Prusa Slicer offers the most coherent set of options to operate a tool-changer, due to the fact that it is developed to work with a specific piece of hardware (the Prusa XL)

2. This is where the latest tool-changer features will be released to.

3. Official Linux support.

### Cons

1. Latest is always a good thing. There are software bugs

2. Missing quality-of-life features that are present in other slicers.

# Orca Slicer

The tool-changer settings from Prusa Slicer have been slowly integrated and expanded in Orca Slicer.

### Pros

1. Additional feature for general 3D printing.

### Cons

1. Lack the small details that are enjoyed on Prusa Slicer.

2. Delay integration of tool-changer features (sometime for years, and counting).

### Required setting deviation

1. Under `[toolchanger]`, in misschanger_setting.cfg:
```
t_command_restore_axis: z      # The axis to restore, by default
```