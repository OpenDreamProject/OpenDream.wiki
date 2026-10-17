## Introduction
This guide is intended for users with minor experience with VSCode, such as working on Space Station 13.

## Step 0: Install Dependencies & Extensions
Install the following extensions:
* .NET Install Tools: ms-dotnettools.vscode-dotnet-runtime
* C# for VSCode: ms-dotnettools.csharp
* C# Dev Kit: ms-dotnettools.csdevkit
* OpenDream Dev Tools: ss13.opendream
* DreamMaker Language Client: platymuus.dm-langclient

Install .NET 10 using your preferred method, such as the [website](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)or via `winget install -e --id Microsoft.DotNet.SDK.10`.

## Step 1: Fork & Clone
Fork the repository on Github. Clone your fork using your preferred method, such as VSCode's integrated git tools `CTRL + SHIFT + P -> Git: Clone`.

## Step 1.5: Choose slnx
If the C# Dev Kit extension asks you to select a solution, select `OpenDream.slnx`.

## Step 2: Update Submodules
Because OpenDream utilizes submodules such as RobustToolbox, `git pull upstream master` is not always enough to update your fork. You will need to update submodules by running `git submodule update --init --recursive` in the terminal.

## Step 3: Building
`CTRL + SHIFT + B -> dotnet build` will build all of OpenDream's modules and output them to the `./bin` folder. `dotnet build` can also be run in the terminal.

## Step 4: Basic Use
To use OpenDream, you need to compile a DreamMaker project into OpenDream's json format. Invoke the compiler and pass in a path to a `.dme` file, and it will output the compiled JSON in the same folder as the DME. `bin\DMCompiler\DMCompiler.exe C:path\to\your.dme`

After you have a compiled JSON, invoke the server passing in your json file. `bin\Content.Server\OpenDreamServer.exe C:path\to\your.json` This will launch the game, which you can connect to by running the client. `bin\Content.Client\OpenDreamClient.exe`

## Step 5: Debugging
There's two ways to debug with OpenDream, just OpenDream, and OpenDream + Dreammaker. The second way I have tried for several hours to get working but I can never remember how to do it and it stops working again.

### Dual Debugging
After building OpenDream and compiling a JSON, create a `launch.json` within `.vscode`, and paste in the following:
```
{
	"configurations": [
		{
			"type": "opendream",
			"request": "launch",
			"name": "Debug OpenDream",
			"preLaunchTask": "OpenDream: compile",
			"json_path": "C:/Users/Kapu/nvme_Programming/VSCode/DM/Gameserver/daedalus.json"
		},
	]
}
```
Replace the `json_path` argument with the path to your compiled JSON. Create `tasks.json` in the same location, and insert the following:
```
{
	"version": "2.0.0",
	"tasks":[
		{
			"type": "opendream",
			"problemMatcher": [
				"$openDreamCompiler"
			],
			"group": "build",
			"label": "OpenDream: compile"
		},
	]
}
```
You should now be able to press F5 and it will launch the debugger for both C# and Dreammaker.

### The Extension Doesn't Work
After building OpenDream and compiling a JSON, create a `launch.json` within `.vscode`, and paste in the following:
```
{
	"version": "0.2.0",
	"configurations": [
		{
			"name": "Launch OpenDream Server (C# Debugger)",
			"type": "coreclr",
			"request": "launch",
			"program": "${workspaceFolder}/bin/Content.Server/OpenDreamServer.exe",
			"args": [
				"--cvar", "server.port=0",
				"--cvar", "opendream.json_path=C:/Users/Kapu/nvme_Programming/VSCode/DM/Gameserver/daedalus.json"
			],
			"cwd": "${workspaceFolder}/bin/Content.Server",
			"console": "integratedTerminal",
			"stopAtEntry": false
		}
	]
}
```
Replace the `opendream.jsonpath` cvar with the path to your json. Now, you can launch the debug task with F5 and debug the Server side of your code.

## Bonus: Compile Before Building
Add the following task to your `tasks.json`:
```json
		{
			"label": "Compile OpenDream Project",
			"type": "process",
			"command": "${workspaceFolder}/bin/DMCompiler/DMCompiler.exe",
			"args": [
				"C:/Users/Kapu/nvme_Programming/VSCode/DM/Gameserver/daedalus.dme"
			],
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"problemMatcher": ["$openDreamCompiler"]
		}
```
Replace the argument path with your dme path, and change `launch.json`, adding `"preLaunchTask": "Compile OpenDream Project"` to the launch configuration.