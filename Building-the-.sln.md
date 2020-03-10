## Building SysBot.Pokemon

### Before Building
* Ensure you have .NET 4.7 Framework installed.
* Ensure you have .NET Core 3.1 SDK installed.

### When building:
* Ensure the x64 option is selected in the top menu bar
* Ensure that SysBot.Pokemon.WinForms is selected as the Startup project.

**Note:**
Due to the dependencies required to run the Z3 solver logic (used to determine Raid Seeds for the Seed Check bot), any project using the SysBot.Pokemon project must be built with the x64 build option. Do not use AnyCPU.