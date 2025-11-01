# Microsoft Visual Studio 2022 with CMake

## 1. Download and Install the Required Software

To compile on Windows, you will need to download and install the following software:

* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler and english language pack)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)


## 2. Set Up vcpkg

Make sure to follow the full installation of `vcpkg` by referring to the [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start). Execute the following in **Powershell**:

To open Powershell, navigate to your desired directory (e.g., `C:\`) and choose **Open PowerShell window here** (Shift + Right-click).

Then, proceed with configuring vcpkg:

```powershell
cd C:\
git clone https://github.com/microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```

Execute the following command in **Powershell** with Administrator permissions to set the vcpkg environment variable:

```powershell
[System.Environment]::SetEnvironmentVariable('VCPKG_ROOT','C:\vcpkg', [System.EnvironmentVariableTarget]::Machine)
```

## 3. Download the Source Code

Run the following command to clone the source code:

```powershell
cd C:\
git clone --recursive https://github.com/zimbadev/crystalserver.git
```

## 4. Build the Project (Open Local Folder)

1. Open **Visual Studio**. In the **Get started** section, select **Open a local folder** and open the server's main folder.
   
2. Wait for **Visual Studio** to load the project. It will automatically install the required libraries and generate the CMake cache. (Be patient, as the first cache generation may take a few minutes).

3. Once the CMake cache is successfully generated, goto the top and check **Local Mahine**, **windows-release** and **crystalserver.exe (bin\crystalserver.exe)**, then you can compile the server by going to the **Build** menu and selecting **Build All**.
---

## 5. Build the Project (Solution File .sln)

1.Goto project folder find the folder **vcproj** and open file crystalserver.sln.
   
2. Wait for **Visual Studio** to load the project. On the right side, in the **Solution Explorer**, right-click on **crystalserver** and click on **Build** or  **Build All**.
---