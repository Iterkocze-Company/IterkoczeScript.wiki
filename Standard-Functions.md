Standard Functions in IterkoczeScript are functions that are defined and known at runtime. You don't need to provide any additional files or libraries in order for this functions to work.

> ? - Optional argument. <br>
\* - Can raise an error.

### Basic

`Write(arg1, arg2?)`: <br>
NOTE: The `Write` function ignores `null` <br>
arg1 - Element to write <br>
arg2 - [Colour](https://github.com/Iterkocze-Company/IterkoczeScript/wiki/Predefined-Variables#colours) for text <br>
returns: null <br>

`Read(arg1?)`: <br>
arg1 - Prompt <br>
returns: User input -> string <br>

`*ReadAsInt(arg1?)`: <br>
arg1 - Prompt <br>
returns: User input -> int <br>

`Negative(number)`: <br>
returns: int <br>

### File I/O

`FileWrite(arg1, arg2)`: <br>
arg1 - Path to file <br>
arg2 - Element to write <br>
returns: written text -> string <br>

`*FileRead(arg1)`: <br>
arg1 - Path to file <br>
returns: Text from file -> string <br>

`FileExists(arg1)`: <br>
arg1 - Path to file <br>
returns: bool <br>

`DirectoryCreate(path)`: <br>
returns: null <br>

`AllFilesIn(path)`: <br>
returns: array of all files in a path <br>

`FileGetExtention(string)`: <br>
returns: string -> string <br>

`FileGetName(file)`: <br>
returns: string -> string <br>

`GetConfigDirectory()`: <br>
returns: string <br>

### Strings

`GetChar(arg1, arg2)`: <br>
arg1 - String <br>
arg2 - Index of character <br>
returns: Character at index from string -> string <br>

`ToLower(string)`: <br>
string - String <br>
returns: string but all lowercase -> string <br>

`ToUpper(string)`: <br>
string - String <br>
returns: string but all uppercase -> string <br>

`StringRemove(string, char)`: <br>
returns: processed string -> string <br>

`StringEndsWith(string, string)`: <br>
returns: bool <br>

`StringRemoveFirst(string)`: <br>
Removes first character from string
returns: string -> string <br>

### Conversion

`*ConvertToInt(value)`: <br> 
returns: Converted value -> int <br>

`*ConvertToDouble(value)`: <br> 
returns: Converted value -> int <br>

`ConvertToString(arg1)`: <br> 
arg1 - element <br>
returns: Converted value -> string <br>

### Utility

`OK(function)`: <br>
function - asserts if the function returned an error <br>
returns: boolean <br> 

`Exit(arg1)`: <br>
arg1 - Exit code <br>
returns: null <be>

`Sleep(time)`: <br>
time - Sleep time in ms <br>
returns: null <br>

`Argument(arg1)`: <br>
arg1 - Argument index <br>
returns: argument -> string <br>

`ArgumentCount()`: <br>
returns: argument count -> int <br>

`StartRuntimeTimer()`: <br>
Spins up the timer that can be used to measure the time that the script took to execute.
returns null <br>

`ClearRuntimeTimer()`: <br>
returns null <br>

`StopRuntimeTimer()`: <br>
returns null <br>

`GetRuntime()`: <br>
Returns the runtime up to this point. Does not stop the timer. <br>
returns int <br>

`Execute(arg1, arg2?)`: <br>
arg1 - Name of the command to execute <br>
arg2 - arguments <br>
returns: null <br>

`Linux()`: <br>
True if running on Linux, false if not
returns: bool <br>

### Network
`*Fetch(URL)` <br>
returns: A JSON data variable<br>

`*IsServerUp(IP, timeout?)` <br>
returns: null <br>

`*Download(URL, pathToFile)` <br>
returns: null <br>

### Security
`SHA1(string)` <br>
returns: SHA1 string <br>

`IterkoczeUUID()` <br>
returns: An UUID string. Very secure. I promise <br>

### Json
`Json(filePath)` <br>
returns: A JSON data variable <br>

`JsonRead(jsonDataVar, keyToRead)` <br>
returns: Read value <br>

`JsonArrayToArray(jsonData)` <br>
returns: An array <br>

### Debug

`DebugDump()`: <br>
returns: null <br>

