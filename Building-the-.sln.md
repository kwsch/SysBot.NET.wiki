## Building SysBot.Pokemon

### Before Building
* Ensure you have [.NET 7.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) installed.
* Ensure you have [.NET Core 3.1 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/3.1) installed.
* Both of these need to be the Build App; Runtime is not sufficient.

### When building:
* Ensure the x64 option is selected in the top menu bar
* Ensure that SysBot.Pokemon.WinForms is selected as the Startup project.
![image](https://user-images.githubusercontent.com/30205550/215206866-f7680356-f8e2-4656-8a73-87613a74e96a.png)

**Note:**
Due to the dependencies required to run the Z3 solver logic (used to determine Raid Seeds for the Seed Check bot), any project using the SysBot.Pokemon project must be built with the x64 build option. Do not use AnyCPU.