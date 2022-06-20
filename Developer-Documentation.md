### About
Welcome to the MCCompiled developer documentation. A collection of information targeted at developers looking to extend or build upon MCCompiled as an application.

### Sections
A couple of available sections in the developer documentation are listed here:

1) Language JSON
2) Definitions File
3) Raw Language
4) Language Server

---

# Language JSON
todo

# Definitions File
todo

# Raw Language
todo

# Language Server
MCCompiled has the ability to host a local http server which enables the capabilities of compiling/error checking from an external application.

### Protocol
Running `mc-compiled --protocol` under elevated privileges will register its URL with windows. Protocol URL: `mccompiled://server`

### Launching
To launch the server, start MCCompiled either through the protocol URL, or `mc-compiled --server`. This will start the server that can be interfaced with. The MCCompiled server is a super rudimentary HTTP server which runs on port 11830, so the base address would be: `http://localhost:11830/action/argument` where **action** is the action to be performed.

### Interfacing
There are four main endpoints (or "actions") that can be accessed.

`/close` - Close the server. <br />
`/version` - Get the currently running version. <br />
`/compile/projectName` - Compiles code sent in through a UTF-8 string. <br />
`/lint/projectName` - Compiles code, suppressing file output and returning information about the compiled code: errors, identifiers, etc...

### `/close`
Responses:
- `200 OK` always

### `/version`
Responses:
- `200 OK` always

Sent back as an 'application/json' string that looks like this:
```json
{ "version": "1.04" }
```

### `/compile/projectName`
Responses:
- `413 PAYLOAD_TOO_LARGE` if code sent in is larger than 2147483647 bytes.
- `500 INTERNAL_SERVER_ERROR` if something exploded during compilation.
- `200 OK` if compilation was performed successfully.

Code is sent in through a UTF-8 encoded string. The content type is ignored. The implementation inside MCCompiled is as follows:
```cs
    int length = (int)request.ContentLength64;
    byte[] buffer = new byte[length];
    await request.InputStream.ReadAsync(buffer, 0, length);
    string code = Encoding.UTF8.GetString(buffer);
    // compile...
```
There is no response data that comes back from this action due to the nature of how it compiles. Use `/lint` to get compiler or error information.

### `/lint/projectName`
Responses:
- `413 PAYLOAD_TOO_LARGE` if code sent in is larger than 2147483647 bytes.
- `200 OK` valid payload was sent back.

Code is sent in through a UTF-8 encoded string, same as with `/compile` endpoint. Response is in one of the two following JSON structures documented ahead.

### Error Structure
An error has occurred with the compilation on a specific line.
```json
{
    "type": "error",
    "during": "tokenizer|execution"
    "line": 24,
    "message": "Descriptive error message."
}
```

### Lint Structure
Gathered information on the code successfully.
```json
{
    "type": "success",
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
    ],
    "structs": [
        {
            "name": "vector",
            "fields": [
                {
                    "name": "x"
                    "type": "int"
                },
                {
                    "name": "y"
                    "type": "int"
                }
            ]
        }
    ]
}
```
Valid `type`s as of 1.04 include:

- `int` - Integer type.<br />
- `decimal` - Decimal type. Requires 'precision' integer field. <br />
- `bool` - Boolean type.<br />
- `time` - Time type.<br />
- `struct` - Struct type. Requires 'structName' string field.