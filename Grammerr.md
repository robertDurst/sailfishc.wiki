Program → *Source* <br>
Source → *Import*  *Source* | *SourcePart* <br>
Import → 'Import' location Import | ε <br>
SourcePart → *UDT* | *Script* <br>

UDT → *UserDefinedType* <br>
UserDefinedType → *Attributes* *Methods* <br>
Attributes → 'Uat' '{' *Variable** '}' <br>
Methods → 'Ufn' '{' *FunctionDefinition** '}' <br>

Script → *FunctionDefinition* *Script* | *Start* <br>
FunctionDefinition → '(' 'fun' **Identifier** *FunctionInputs* *FunctionOutput* *Block* ')' <br>
FunctionInputs → '(' *Variable* [',' *Variable*]* ')' <br>
FunctionOutput → '(' *Type* ')' <br>
Start → 'start' *Block* <br>

Block → '{' *Statement** '}' <br>

Statement → *Tree* | *Return* | *E<sub>0</sub>*
Tree → '(' *Branch** ')' <br>
Branch → '(' *Grouping* *Block* ')' <br>
Grouping → '|' *T* *E<sub>0</sub>* '|' <br>
Return → 'return' *T* <br>

E<sub>0</sub> → ['\*\*'] *T* *E<sub>0</sub>* | *E<sub>1</sub>* <br>
E<sub>1</sub> → ['\*'|'/'|'%'] *T* *E<sub>0</sub>* | *E<sub>2</sub>* <br>
E<sub>2</sub> → ['+'|'-'] *T* *E<sub>0</sub>* | *E<sub>3</sub>* <br>
E<sub>3</sub> → ['<'|'>'|'<='|'>='] *T* *E<sub>0</sub>* | *E<sub>4</sub>* <br>
E<sub>4</sub> → ['=='|'!='] *T* *E<sub>0</sub>* | *E<sub>5</sub>* <br>
E<sub>5</sub> → ['and'|'or'] *T* *E<sub>0</sub>* | *E<sub>6</sub>* <br>
E<sub>6</sub> → ['='] *T* *E<sub>0</sub>* | *E<sub>7</sub>* <br>
E<sub>7</sub> → ['!']* T* *E<sub>0</sub>* | *E<sub>8</sub>* <br>
E<sub>8</sub> → **Identifier** *MemberAccess* *E<sub>0</sub>* | *E<sub>9</sub>* <br>
E<sub>9</sub> → *new* *NewExpression* | *E<sub>10</sub>* <br>
E<sub>10</sub> → ***T**E<sub>0</sub>* | *E<sub>1</sub>* <br>

T → *Source* <br>

E<sub>0</sub> → *Source* <br>
E<sub>0</sub> → *Source* <br>
E<sub>0</sub> → *Source* <br>
