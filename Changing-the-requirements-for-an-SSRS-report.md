# Changing the requirements for an SSRS report
You can achieve this using any text editor and running the executable (option
1), or by using Visual Studio (option 2). The former will be faster.

Before you begin, read this about `ReportDependencies.json`:

`ReportDependencies.json` is a configuration file that maps each report to the
modules it needs from the `SSRSCode` project. The elements in the `dependencies`
array match against the names of any number of module files, without the ".vb"
extension. They are interpreted as
[regular expressions](https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex?view=net-5.0),
so for example:
*  `"^Arrays$"` Exactly matches the filename `Arrays.vb` and nothing else
* `"Param"` matches every filename containing `"Param"`

## Option 1: Using any editor and the executable
This method will be faster. But if you prefer to use Visual Studio, follow
[the Option-2 instructions](#option-2-using-visual-studio) instead.

### Make shortcuts (optional, one-time step)
When you cloned the repository, the `DeploySSRSCustomCode` folder included an
executable file of the same name. If you haven't already, I recommend creating
a folder in a handier locations and in it placing shortcuts to:
* the executable `DeploySSRSCustomCode.exe`
* the config file `ReportDependencies.json`
* the `output` folder
Note: these must be _shortcuts_; copies will not work.

### Edit `ReportDependencies.json`
Using any editor you like, edit the `dependencies` values of the reports you
need to change.

### Run `DeploySSRSCustomCode.exe`
Double-click the exe file, or its shortcut to run the program and reproduce
the output files.

Open the `Output` folder and open any changed report files in any text editor.

Then [replace the custom code in the SSRS reports](#replace-custom-code-in-ssrs)

## Option 2: Using Visual Studio
This method will be slower, but it's more robust, and you'll learn more about
Visual Studio.

### Edit `ReportDependencies.json`
Open the solution in Visual Studio and open `ReportDependencies.json` in the
`DeploySSRSCode` project.

Edit the `dependencies` values of the reports you need to change.

### Run `DeploySSRSCustomCode` to regenerate outputs
Press Ctrl+F5. This will run the the project and 

The output folder is not visible in Visual Studio's Solution Explorer, so you'll
need to use file explorer: right-click `DeploySSRSCustomCode` in the Solution
Explorer and click `Open Folder in File Explorer`. In file explorer, open the
`Output` folder and open any changed report files in any text editor.

Once you've done this, [replace the custom code in the SSRS reports](#replace-custom-code-in-ssrs)

## Replace custom code in SSRS
In the SSRS reports, right-click anywhere in the grey background, open 
Report Properties, and then the Custom Code box. Replace the existing custom
code with the full contents of the output file.