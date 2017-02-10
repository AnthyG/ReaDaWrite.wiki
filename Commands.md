# Commands
This page explains every command, and it's parameters
`<PARAM>`-parameters have to be provided
`[PARAM]`-parameters are optional

### Attention:
Though many commands (except **setObj**) *seem* to take `[obj]` as an optional parameter,
this is actually not the case, until you use **setObj `<obj>`**, to set it!

---

### listObjs
Lists all objects that are located in the 'objects/'-Directory

### createObj `[obj]`
Creates the new object specified in the `[obj]`-parameter, if it not yet exists.

### printObj `[obj]`
Prints the specified object `[obj]`.

### delObj `[obj]`
Deletes the specified object `[obj]`.

### addAttr `[obj] <attribute>`
Adds a new attribute `<attribute>` to the object `[obj]`.

### delAttr `[obj] <attribute>`
Deletes the with `<attribute>`-specified attribute from the object `[obj]`.

### addFromText
This will prompt you to enter a sentence (or multiple `.`-seperated), which then get processed.
The processing is like the **addAttr**-Command, just that it is automated.

Currently, **addFromText** will check/apply every word with the following criteria:
 - strip out every non-alphanumeric character
 - at least 3 chars long
 - number of this word in all words > 0.125 * number of every word

### useTXT `[filename]`
This will read a complete file, and process it just like **addFromText**.
The `[filename]`-parameter defaults to 'input.txt'

### setObj `<obj>`
Sets the default object, to be used for the `[obj]`-parameter in every other command.
This will 

### exit
This will quit the program.