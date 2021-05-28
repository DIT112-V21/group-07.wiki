To be able to run the application and operate in a virtual environment you need [SMCE](https://github.com/DIT112-V21/group-07/wiki/Windows-developer-guidance/_edit#step-1-get-a-package-manager) and [Android Studio](https://developer.android.com/studio/install#mac).


***
To be able to run the application on SMCE please refer to the following steps
***
# Step 1: Get a package manager

Use Chocolatey to install the dependencies. for installation guide click [here](https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey). The most suitable one is "Basic Chocolatey Install".

Note: To open an administrative PowerShell, Click Start, type "PowerShell", right-click "Windows PowerShell", and then click "Run as administrator".

***
# Step 2: Install dependencies
In the administrative PowerShell window, use these commands:

```bash
choco install cmake -y --installargs 'ADD_CMAKE_TO_PATH=System'
choco install arduino-cli openssl -y
choco install visualstudio2019buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"
```

***
# Step 3: Install SMCE-Godot

Now we need to install the SMCE-Godot app, go to [this page](https://github.com/ItJustWorksTM/smce-gd/releases) --> download the latest .msi installer --> Run it --> disregarding SmartScreen security warning (see this [picture](https://openmindsoftware.org/wp-content/uploads/smartscreen-1024x484.png). 

***
# Step 4: Contemplate success
Now the MCE-Godot is ready to be launched and you can find it in your start menu.
***
Now clone the Pathfinder repository by invoking the following command line

```bash
git clone git@github.com:DIT112-V21/group-07.git
```