`version 5.1`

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
Compiles and executes the given code to check for errors. No files are written.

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
Compiles and executes the given code, writing files to the development_x_packs directories. This method will respond with error information similarly to 'lint' if one occurs.

Parameters:
- `code` Base64 encoded string containing all the code for the project.
- `project` Base64 encoded string containing the name of the project to export as.

## `save`
Runs a save on the server. This will either save the current file if one is selected, or prompt the user to choose a location/filename.

Parameters:
- `code` Base64 encoded string containing the code to be saved.

## `load`
Prompts the user on the server-side to open a file, thus selecting a new target file and loading the code inside. The server should send a packet to the client with the new code after this process has ended.

---

## Server -> Client

## `settextarea`
Sets the value of the code in the text area. Called after a load operation has finished.

Parameters:
- `code` Base64 encoded string containing the text to be applied.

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
    <button onclick="openWiki()">YES</button>
    <button onclick="removeTakeover()">NO</button>
</div>
```

Parameters:
- `html` Base64 encoded string containing the HTML to show for the menu.

## `busy`
Updates the client as to whether the server is busy.

Parameters:
- `busy` A boolean value indicating if the server is busy.

## `setsymbols`
Sets the current symbols/identifiers that are known after the latest lint operation. The JSON structure is quite complex, so an example is provided below this.

# SetSymbols Structure
The SetSymbols action returns a complex structure which describes all of the PPVs, variables, and functions that are currently in the project. Variables may include extra information depending on their `type`.

#### Valid Types as of 1.1
- `int` - Integer type.  
- `decimal` - Decimal type. Requires 'precision' integer field.  
- `bool` - Boolean type.  
- `time` - Time type.
- `struct` - Struct type. Requires 'structName' string field.

#### Example Payload
```json
{
	"action": "setsymbols",
	
    "ppvs": [ "dinger", "name" ],
    "variables": [
        {
            "name": "isRunning",
            "type": "bool"
        },
        {
            "name": "score",
            "type": "int"
        },
        {
            "name": "multiplier",
            "type": "decimal",
            "precision": 3
        }
    ],
    "functions": [
        {
            "name": "reset",
            "arguments": [],
            "return": null
        },
        {
            "name": "square",
            "arguments": [
                {
                    "name": "num"
                    "type": "int"
                }
            ],
            "return": "int"
        }
    ]
}
```