## Building SysBot.Pokemon

Due to the dependencies required to run the Z3 solver logic (used to determine Raid Seeds for the Seed Check bot), any project using the SysBot.Pokemon project must be built with the x64 build option. Do not use AnyCPU.

### Before Building
* Ensure you have [.NET 7.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) installed.
* This need to be the Build App; Runtime is not sufficient.

### Building Instructions
1. Install an IDE. This example uses [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/).

1. Select `Git > Clone Repository` and provide the URL `https://github.com/kwsch/SysBot.NET`.  
    ![image](https://user-images.githubusercontent.com/30205550/225780794-1c973c99-c27d-4279-b7d8-ef4ebacba3d9.png)  
    If you already had a folder at the Path, you can delete it to clone a fresh copy or select a new folder.  
    ![image](https://user-images.githubusercontent.com/30205550/225830596-7008a442-3b78-4a24-8e24-49590ebabab3.png)  

1. In the top menu bar, select "x64." Then select "SysBot.Pokemon.WinForms" as the Startup project. You can choose either "Debug" or "Release".  
    ![image](https://user-images.githubusercontent.com/30205550/215206866-f7680356-f8e2-4656-8a73-87613a74e96a.png)

1. If there have been new changes since you cloned the repository, you can get them by selecting `Git > Pull`. This assumes you haven't made any changes.  
    ![image](https://user-images.githubusercontent.com/30205550/226114974-f8c44636-c957-414a-a12f-3da528d1c828.png)

1. Open the solution under Solution Explorer. Right-click on the solution and select "Rebuild Solution", or use `Build > Rebuild Solution` from the top menu.  
    ![image](https://user-images.githubusercontent.com/30205550/225781029-6bc76ed3-ea89-48b4-8f08-4b66ae8cbeb6.png)  ![image](https://user-images.githubusercontent.com/30205550/225823398-da3f8ca8-6308-48f7-a207-1840748f9827.png)  

1. The program will build to the location in the "Output" window at the bottom. Navigate to this Winforms folder to find `SysBot.exe`.  
    ![image](https://user-images.githubusercontent.com/30205550/225823013-27c953df-de21-49a6-bd50-768cf354807f.png)

### Building as a Single File  
Optionally, you can build locally as a single file. This will not allow you to add extra DLLs in the same folder, so ensure you have added PKHeX Core to the NuGet folder and any dependencies in the solution prior to publishing.  
1. Right click on "SysBot.Pokemon.Winforms" in the Solution Explorer and select "Publish."  
    ![image](https://user-images.githubusercontent.com/30205550/226063171-04b0d7c2-c5e6-4161-ab86-616cfb62d4ad.png)  

2. Click on "Show All Settings" and ensure that your configuration uses an x64 profile (Release or Debug are both fine). Select a target location, and check "Produce Single File". Your settings should look like this.  
    ![image](https://user-images.githubusercontent.com/30205550/226063262-7343dd31-5f89-4e2d-a17b-bc41b83ccd94.png)  

3. Save your settings and click "Publish". This should build to the folder you selected.  
    ![image](https://user-images.githubusercontent.com/30205550/226063381-70a0538e-38e2-4b46-8759-290a5f0b39a6.png)
