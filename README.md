> [!IMPORTANT]  
> This README is a work in progress and will soon contain a complete writeup of the inner workings of the vault, including the detailed usage of each plugin and QoL features such as [Hotkeys for Templates](https://github.com/Vinzent03/obsidian-hotkeys-for-templates).

# (Example) Obsidian Habit Tracker Vault

This is an example Obsidian vault for visually tracking daily habits and project progress, serving as supplemental material for [this video](https://youtu.be/hdYzsdUZ9Jg) demonstrating that usage. A version of this concept will eventually be added into my [Vault Template](https://github.com/CyanVoxel/Obsidian-Vault-Template) repository.

![](screenshot.png)


# What's New: Hours-Based Tracking

###### Hours-Based Heatmap:
The heatmap can now track the `worktime` property from within your notes to determine cell color intensities. You can adjust the min/max values in the Base settings (currently, a value of `10` represents the maximum intensity color).
###### Automation Templates:
The `worktime` property can be automated using two included templates:
- **`(INS) Start Task`**: Inserts a header with your start time into the note.
- **`(INS) End Task`**: Compares the current time against the start time header, calculates the elapsed hours, and automatically updates the note's `worktime` property. *(Requires the start time header to exist in the note).*
