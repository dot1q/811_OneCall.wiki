# Template Design Requirements and Considerations
* Locate templates shall be interchangeable and support customization
* Files shall be located in the bo_server/locates/templates
* Templates shall be of type JSON 
* Templates shall contain a valid JSON object
* Templates shall contain an expressions object for parsing rules
* Templates shall contain a storage object for storage rules (Object storage object template section) 
* Templates shall be verified upon service startup



# JSON Object Definitions

### Top level (Object):
* name (String) - Template name to be used in configuration file
* message_start_text (String) - String used to search for start of the locate document
* expressions (Object) - See Expression level section

### Expression level (Object):
* rules (Array) - See Rule level section

### Rule level (Object):
* ruleName (String) - Human readable rule name
* canRepeat (Boolean) - Defines if rule can repeat more than once
* name (String) - Required when canRepeat is true, sets the key name on which to build an array of extract values in response object
* skipStartLine (Boolean) - Tells the parser to skip the line on which the lineStartText is detected (used when data to be parsed is on the next line)
* lineStartText (String) - Text to search for when parsing rule
* lineStopText (String) - Text used to tell parser to move on to next rule
* minStartLine (Number) - Sets the minimum allowed line number on which the parser will start its search (useful when attempting to reduce the number of useless iterations over the body)
* parameters (Array) - See Rule Parameter level sections

### Rule Parameter level (Object):
* name: (String) - Key name used when building the parsed response object
* column: (Number) - The line column on which to start parsing message.
* maxLength: (Number) [OPTIONAL] - The maximum length on which to extract information from line [If not defined, the max length is the last character or array]
* multiline: (Boolean) [OPTIONAL] - I response spans multiple lines
* multilinePrefix: (String) [REQUIRED IF MULTILINE EXISTS] - Prefix text on which to search for when parsing on multiple lines (If valid prefix is not found, parser moves onto next rule)