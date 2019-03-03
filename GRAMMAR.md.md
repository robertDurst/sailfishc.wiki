# Grammar
**Update 2/26/19:** While this is a work in progress, it is closer to freezing for a point release as I move from the parser to semantic analyzer.

```
Start := Source 
Source := SourcePart* 

SourcePart := ExportDefinition | 
              FunctionDefinition |
              GeneralDecleration | 
              UserDefinedTypeDefinition | 
              InitialExecutionBody 

ExportDefinition := 'exp' Exportable 
Exportable := FunctionDefinition | 
              GeneralDecleration 

FunctionDefinition := FunctionName FunctionInput FunctionOutput FunctionBody 
FunctionName := 'fun' Identifier 
FunctionInput := '<-' InputList 
FunctionOutput := '->' OutputList 
FunctionBody := Block 

InputList := Input (',' Input)* 
Input := Variable 
OutputList := Output (',' Output)* 
Output := Typename 

GeneralDecleration := 'dec' GeneralDefinition 
GeneralDefinition := ListDefinition | 
                     DictionaryDefinition | 
                     NewVariableDefinition 
ListDefinition := 'list' Identifier '<[' Typename ']>' '=' Expression 
DictionaryDefinition := ''dictionary' Identifier '<[' Typename ':' Typename ']>' '=' Expression
NewVariableDefinition := Variable '=' Expression 
Variable := TypeName Identifier 

UserDefinedTypeDefinition := 'Cat' UserDefinedTypeAttributes [UserDefinedTypeMethods] 
UserDefinedTypeAttributes := Identifier '{' Variable* '}' 
UserDefinedTypeMethods := 'Cfn' Identifier '{' FunctionDefinition* '}' 

InitialExecutionBody := 'start' 'Block 

Block := '{' Statement* '}' 

Statement := IfStatement | 
             Block | 
             ReturnStatement | 
             GeneralDecleration |
             ExpressionStatement
IfStatement := 'if' Expression Block 'else' Block 
ExpressionStatement := Expression 
ReturnStatement := 'return' Expression 

Expression := NewExpression | 
              ArrayExpression | 
              GroupingExpression | 
              MemberAccess | 
              FunctionCall | 
              BinaryExpression |
              UnaryExpression 
              '!' Expression | 
              '**' Expression | 
              ('*' | '/' | '%') Expression | 
              ('+' | '-') Expression | 
              ('>' | '<' | '>=' | '<=') Expression | 
              ('==' | '!=') Expression| 
              'and' Expression | 
              'or' Expression | 
              Assignment | 
              PrimaryExpression 

NewExpression := New 
New := ListLiteral | DictionaryLiteral | UserDefinedType

UserDefinedType := identifier'{' [DictionaryItem (',' DictionaryItem)] '}' 

ArrayExpression := '[' Expression (',' Expression)* ']' 
GroupingExpression := '|' Expression* '|'

MemberAccess := AttributeAccess | 
                MethodAccess 
AttributeAccess := '.' Identifier MethodAccess := '...' Identifier FunctionCall

FunctionCall := '(' [Expression] (',' Expression)*')' 

UnaryExpression := Negation

Negation := '!' Expression

BinaryExpression := Exponentiation |
                    MultDivMod |
                    Arithmetic |
                    Comparison |
                    Equivalence |
                    LogicalComparison |
                    Assignment |
                    PrimaryExpression |

Exponentiation := Expression '**' Expression
MultDivMod := Expression ['*' | '/' | '%'] Expression
Arithmetic := Expression ['+' | '-'] Expression
Comparison := Expression ['<', '<=', '>', '>='] Expression
Equivalence := Expression ['!=', '=='] Expression
LogicalComparison := Expression ['and' | 'or'] Expression
Assignment := Expression '=' Expression
PrimaryExpression := Primary

Primary := BooleanLiteral | 
           NumberLiteral | 
           StringLiteral | 
           Identifier 

BooleanLiteral := 'true' | 
                  'false' 
DictionaryLiteral := '{' [DictionaryItem (',' DictionaryItem)] '}' 
DictionaryItem := Identifier ':' Identifier 
ListLiteral := '[' [ListItem (',' ListItem)] ']' 
ListItem := Identifier 
NumberLiteral := Integer | Decimal 
Integer := [0-9]+ 
Decimal := [0-9]+.[0-9]+ 
StringLiteral := "' ([^"\r\n\] | '\' .)* '"' 
ByteLiteral := [a-zA-Z] or other special chars
Identifier := [a-zA-Z] [a-zA-Z_0-9]* 
Typename := 'bool' | 
            'str' | 
            'int' | 
            'flt' | 
            'void' 
```
