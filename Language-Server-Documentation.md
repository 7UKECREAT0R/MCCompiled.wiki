`version 5.8`

The MCCompiled server is based on a two-way WebSocket connection, and can be started through a protocol URL if the user has it properly installed: `mccompiled://`. The server has partial WebSocket implementation, including message fragmenting.

# Address
The socket server is, by default, hosted on `ws://localhost:11830/`. The server is asynchronous, and can accept multiple connections on the same server, though note that this may cause unforeseen issues.

# Messages
Messages are sent both ways in UTF-8 JSON format. 

#### Action
The action must be included in every message, regardless of direction. The action indicates what should be performed on the destination device. Some actions have parameters that are included as regular properties. See the **Action List** to view a reference for all actions that are implemented in the vanilla client and server.
```json
{
	"action": "nameOfAction",
	// ... any additional properties
}
```

#### Data
Any JSON properties can be added as long as they are not called "action." These fields can be used in actions for additional parameters. Pretty standard JSON.

---

# Action List
This list serves partially as a guide for implementation, but mostly a reference for the existing vanilla client/server.

---

## Client -> Server

## `ping`
Prompts the server to respond with a pong message. The vanilla server responds with a `notification` action acknowledging the ping.

## `lint`
Compiles and executes the given code to check for errors. No files are written. Upon completion, the server always sends the client a "busy" action set to false.

Parameters:
- `code` Base64 encoded string containing all the code for the project.

## `info`
Requests information about the connected server, like MCC version, protocol version, Minecraft version, etc.. The server by default responds with a `menu` action containing all relevant information.

## `debug`
Tells the server to enter/leave debug mode, printing extra information out to the console during compilation/socket interfacing.

Parameters:
- `debug` A boolean value indicating whether to enable debug mode on the server.

## `close`
Closes the server.

## `compile`
Compiles and executes the given code, writing files to the development_x_packs directories. This method will NOT respond with error information if one occurs. Upon completion, the server always sends the client a "busy" action set to false.

Parameters:
- `code` Base64 encoded string containing all the code for the project.
- `project` Base64 encoded string containing the name of the project to export as.

## `save`
Runs a save on the server. This will either save the current file if one is selected, or prompt the user to choose a location/filename. Upon completion/cancellation, the server sends the client a "busy" action set to false. The server may encode the project name into the 

Parameters:
- `code` Base64 encoded string containing the code to be saved.
- `meta` Optional JSON metadata to save alongside the file. Will be returned on file load.

## `load`
Prompts the user on the server-side to open a file, thus selecting a new target file and loading the code inside. The server should send a "postload" to the client with the new code after this process has ended. Upon completion/cancellation, the server sends the client a "busy" action set to false.

## `openfolder`
Makes a request to open a folder on the filesystem.

Parameters:
- `folder` The key of the folder to open, not encoded.
	Valid keys include:
	1. `current` The current working directory.
	2. `user` The user directory.
	3. `bp` The com.mojang development_behavior_packs directory.
	4. `rp` The com.mojang development_resource_packs directory.
	5. `install` The server's installation directory.

## `property`
Set a project property for the project. The property will be stored along with the project file when saved, and restored when it's loaded. The vanilla server has a couple of built in properties that work like the CLI arguments.

Parameters:
- `name` Base64 encoded string containing the name of the property.
	Built in names:
	- `debug: bool` --> Enables debugging on the server, similar to `--debug`/`-db`
	- `decorate: bool` --> Enables decoration on the server, similar to `--decorate`/`-dc`
- `value`  Base64 encoded string containing the value of the property.

---

## Server -> Client

## `version`
Sent to clients upon loading. Contains an integer representing the version of the server, usually the version * 1000. For example, version `1.13` sends `1130` over. Present since server 1.13 and spec version 5.7.

Parameters:
- `version` An integer representing the current version. Explained above.

## `postload`
Sets the value of the code in the text area and sends over any project metadata. Called after a load operation has finished.

Parameters:
- `code` Base64 encoded string containing the text to be applied.
- `meta` Optional JSON metadata saved alongside the file. Will be an empty object `{}` if none.

## `properties`
List of every property defined in the active project.

Parameters:
- `properties` Array of property objects. Will be an empty array `[]` if none.

Each property object has the following structure:
- `name` Base64 encoded string containing the name of the property.
- `value` Base64 encoded string containing the value of the property.

## `seterrors`
Sets the present errors in the code. Called after a compile or lint action to indicate where in the code the errors are located.

Parameters:
- `errors` A JSON array containing all errors to highlight. Each error object has the following structure:
	- `line` The line index of the error.
	- `error` Base64 encoded description of the error.
	- `quickfix` May be null or missing. Base64 encoded code that may replace the line to fix it.

## `notification`
Indicates that the client should show the user a notification.

Parameters:
- `text` Base64 encoded text representing the text to show in the notification.
- `color` A string with the CSS color to show the text in. Not encoded.

## `menu`
Opens a menu that overrides what the user is currently doing. Can contain HTML, with all elements being placed in an inline div. Note that if you don't include a button to close the menu by calling `removeTakeover()`, the user will be stuck. An example menu to open the Wiki can look like this:
```html
<h1>Open Wiki?</h1>

<h2 style="max-width:400px">
    The wiki contains useful reference information for good code and use of features.
</h2>

<div>
    <button onclick="wiki()">YES</button>
    <button onclick="removeTakeover()">NO</button>
</div>

<!-- Script for the button press function below -->
<script>
	function wiki() {
		window.location.href = "https://github.com/7UKECREAT0R/MCCompiled/wiki/Cheat-Sheet";
	}
</script>
```


Parameters:
- `html` Base64 encoded string containing the HTML to show for the menu.

## `busy`
Updates the client as to whether the server is busy. The client should disable any buttons that cause the server to perform an action during this period. The server will consistently re-enable the buttons when it is finished.

Parameters:
- `busy` A boolean value indicating if the server is busy.

## `setsymbols`
Sets the current symbols/identifiers that are known after the latest lint operation. The SetSymbols action returns a complex structure which describes all of the PPVs, variables, and functions that are currently in the project.

Parameters:
- `ppvs` An array of strings for all PPVs.
- `variables` An array of "variable" objects.
	Each variable object's format:
	1. `name` A string containing the name of the variable.
	2. `type` A string containing the name of the variable's type.
	3. `docs` Base64 encoded string containing the documentation for this variable.
- `functions` An array of "function" objects.
	Each function object's format:
	1. `name` A string containing the name of the function.
	2. `arguments` An array of variable objects (see above) describing the arguments of the function.
	3. `return` A string containing the name of the return type.
	4. `docs` Base64 encoded string containing the documentation for this function.
- `macros` An array of "macro" objects.
	Each macro object's format:
	1. `name` A string containing the name of the macro.
	2. `arguments` An array of strings representing the macro's arguments.
	3. `docs` Base64 encoded string containing the documentation for this function.
