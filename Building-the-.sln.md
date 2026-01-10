## Building SysBot.Pokemon

### Before Building
* Ensure you have [.NET 10.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) installed.
* This need to be the Build App; Runtime is not sufficient.

### Building Instructions
1. Install an IDE. This example uses [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/).

1. Select `Git > Clone Repository` and provide the URL `https://github.com/kwsch/SysBot.NET`.  
    <img width="400" height="83" alt="image" src="https://github.com/user-attachments/assets/e9870368-1334-4d28-a279-a38a5591644f" />

    If you already had a folder at the Path, you can delete it to clone a fresh copy or select a new folder.  
    <img width="521" height="216" alt="image" src="https://github.com/user-attachments/assets/009af11c-eb15-4828-8d86-83d7cd7e216f" />

1. In the top menu bar, select "SysBot.Pokemon.WinForms" as the Startup project. You can choose either "Debug" or "Release".  
    <img width="598" height="74" alt="image" src="https://github.com/user-attachments/assets/28d787f1-b7fe-4aa4-a17d-8925ba0f7859" />

1. If there have been new changes since you cloned the repository, you can get them by selecting `Git > Pull`. This assumes you haven't made any changes.  
    <img width="213" height="239" alt="image" src="https://github.com/user-attachments/assets/0d537205-1fb6-43f4-84f9-afb43805cddf" />

1. Open the solution under Solution Explorer. Right-click on the solution and select "Rebuild Solution", or use `Build > Rebuild Solution` from the top menu.  
    <img width="348" height="170" alt="image" src="https://github.com/user-attachments/assets/2a311076-611f-4dad-9fb9-ad428922c090" /> <img width="296" height="221" alt="image" src="https://github.com/user-attachments/assets/c724c23b-c058-43dc-964b-e14f024995c6" />

1. The program will build to the location in the "Output" window at the bottom. Navigate to this Winforms folder to find `SysBot.exe`.  
    <img width="1055" height="431" alt="image" src="https://github.com/user-attachments/assets/57b897d8-d184-44bb-8087-aef90c8a722c" />

### Building as a Single File  
Optionally, you can build locally as a single file. This will not allow you to add extra DLLs in the same folder, so ensure you have added PKHeX Core to the NuGet folder and any dependencies in the solution prior to publishing.  
1. Right click on "SysBot.Pokemon.Winforms" in the Solution Explorer and select "Publish."  
    <img width="350" height="321" alt="image" src="https://github.com/user-attachments/assets/498fab0a-cd0a-4db3-9f84-85eab5ce78f8" />

2. Click on "Show All Settings" and ensure that your configuration uses an x64 profile (Release or Debug are both fine). Select a target location, and check "Produce Single File". Your settings should look like this.  
    <img width="913" height="582" alt="image" src="https://github.com/user-attachments/assets/b7d6301a-f4f8-4921-9dc6-b15ace3b6adf" />

3. Save your settings and click "Publish". This should build to the folder you selected.