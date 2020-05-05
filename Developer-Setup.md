## VS Code
1. Get VS Code: https://code.visualstudio.com/
2. Install extensions (using the Extensions tab on the left) SQF Language and SQFLint:  
![image](https://user-images.githubusercontent.com/1453936/58346318-84169000-7e52-11e9-90b2-f16a1c76a0a8.png)
3. Install the OOP-Light extension from here: <https://github.com/Sparker95/vscode-sqf-oop-light/releases> . Download the .vsix file, go to VS Code, press F1, type `vsix` and push `Extensions: Install from VSIX`. Make sure you open the Outline view: View->Open View...->Outline.
4. Go to File/Open Workspace and navigate to `vscode.code-workspace` file in the project root

You can run unit tests, including compiling classes, directly in VSCode (using [SQF-VM](https://github.com/SQFvm/vm)). To do this, press F1, type `tasks`, click `Tasks: run task` and then `Tests: All`. You can also run tasks by using Terminal menu -> Run Task.  
![Annotation 2019-05-18 134401](https://user-images.githubusercontent.com/1453936/57969967-14486700-7973-11e9-95ea-34e546cd1be5.png)

### The VSCode workspace includes:
* snippets to help with writing OOP_light classes
* exclusions to help SQF-lint ignore some false positives
* tasks for a few things, including copying around the sqm file, building the PBO, and running test code

##  Setup project and addons for development
1. Load all mods here: https://steamcommunity.com/sharedfiles/filedetails/?id=1729568870
2. Get the mission here: https://github.com/Sparker95/Vindicta
3. Run `devsetup.bat` in the root directory
3. **Disable BattlEye**  
![Annotation 2019-05-18 132848](https://user-images.githubusercontent.com/1453936/57969853-42797700-7972-11e9-9d9d-d1cb7ce885d4.png)
4. ### **Disable BattlEye!**
5. Don't dare to step into SQF territory without Arma Debug Engine armed. Just don't.

## Building the mission PBOs only
1. Install node from https://nodejs.org/en/download/ if you don't have it already.
2. In VSCode press `Ctrl+Shift+B` to open build tasks and select `Build PBOs`.  
![Annotation 2019-05-18 141105](https://user-images.githubusercontent.com/1453936/57970236-df3e1380-7976-11e9-9572-22681d1b2e89.png)
3. The PBOs should be built to the _build\pbo folder:  
![Annotation 2019-05-18 141239](https://user-images.githubusercontent.com/1453936/57970256-0d235800-7977-11e9-9ee0-ef77f273b6f9.png)

## Building the whole add-on
1. Make sure you installed node as above
2. In VSCode press `Ctrl+Shift+B` to open build tasks and select `Build All`.
3. The whole add-on should be built into the Vindicta-Addon\release directory.

## Source Code Documentation
You can access the .html documents for all our functions in \Docs\HTML folder. This should be your main source of information about function arguments.
We use Natural Docs to generate documentation for functions: https://www.naturaldocs.org/
You can rebuild the documents yourself with \Batch\NaturalDocs.bat . You must install Natural Docs on your PC prior to that and add it to your PATH.

## Logging
The project uses a custom mod for logging (arma-ostream, installed as part of the requirements above). This separates out logging from different modules into different rpt files.
Log Expert is a program that can help with viewing the logs: https://github.com/zarunbal/LogExpert