Program → *Source* <br>
Source → *Import*  *Source* | *SourcePart* <br>
Import → 'Import' location Import | ε <br>
SourcePart → *UDT* | *Script* <br>

UDT → *UserDefinedType* <br>
UserDefinedType → *Attributes* *Methods* <br>
Attributes → 'Uat' '{' *Variable** '}' <br>
Methods → 'Ufn' '{' *FunctionDefinition** '}' <br>

Script → *FunctionDefinition* *Script* | *Start* <br>
FunctionDefinition → '(' **NAME** ')' <br>
Start → 'start' *Block* <br>

Start → *Source* <br>
Start → *Source* <br>
Start → *Source* <br>
Start → *Source* <br>
Start → *Source* <br>
Start → *Source* <br>
Start → *Source* <br>
