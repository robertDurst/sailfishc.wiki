# Grammar
**Update 2/26/19:** While this is a work in progress, it is closer to freezing for a point release as I move from the parser to semantic analyzer.

**Update 3/3/19:** Still WIP as it becomes clear that, in attempt to write the TypeChecker, some of the previous grammar was nonsensical.

**Update 3/11/19:** Seriously major changes since implementing semantic analysis. Going into code generation, I believe this should be very close to finalized for 0.1.0.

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
FunctionOutput := '->' Output 
FunctionBody := Block 

InputList := Input (',' Input)* 
Input := Variable  
Output := Typename 

GeneralDecleration := 'dec' GeneralDefinition 
GeneralDefinition := ListDefinition | 
                     DictionaryDefinition | 
                     NewUDTDefinition |
                     PrimitiveDefinition

ListDefinition := 'list' Identifier '<[' Typename ']>' NewExpression 
DictionaryDefinition := ''dictionary' Identifier '<[' Typename ':' Typename ']>' NewExpression
NewUDTDefinition := Variable '=' NewExpression 
PrimitiveDefinition := Variable '=' BinaryExpression

Variable := TypeName Identifier 

UserDefinedTypeDefinition := 'Cat' UserDefinedTypeAttributes UserDefinedTypeMethods
UserDefinedTypeAttributes := Identifier '{' Variable '}'
UserDefinedTypeMethods := 'Cfn' Identifier '{' FunctionDefinition '}'

InitialExecutionBody := 'start' 'Block 

Block := '{' Statement* '}' 

Statement := IfStatement | 
             Block | 
             ReturnStatement | 
             GeneralDecleration |
             BinaryExpression

IfStatement := 'if' GroupingExpression Block 'else' Block 
ReturnStatement := 'return' Expression 

BinaryExpression := Exponentiation |
                    MultDivMod |
                    Arithmetic |
                    Comparison |
                    Equivalence |
                    LogicalComparison |
                    Assignment |
                    ExpressionOnlyStatement

Exponentiation := Expression '**' Expression
MultDivMod := Expression ['*' | '/' | '%'] Expression
Arithmetic := Expression ['+' | '-'] Expression
Comparison := Expression ['<', '<=', '>', '>='] Expression
Equivalence := Expression ['!=', '=='] Expression
LogicalComparison := Expression ['and' | 'or'] Expression
Assignment := Expression '=' Expression
FunctionCall := Expression '(' [Identifier] (',' Identifier)*')' 
ExpressionOnlyStatement := Expression

Expression := NewExpression |
              GroupingExpression | 
              UnaryExpression | 
              PrimaryExpression              

NewExpression := 'new' New 
New := ListLiteral | DictionaryLiteral | UserDefinedType

GroupingExpression := '|' BinaryExpression '|'

MemberAccess := AttributeAccess | MethodAccess
AttributeAccess := Identifier '.' Identifier
MethodAccess := Identifier '...' Identifier FunctionCall

UnaryExpression := Negation

Negation := '!' Expression

PrimaryExpression := Primary

Primary := BooleanLiteral | 
           NumberLiteral | 
           StringLiteral | 
           Identifier |
           MethodAccess |
           AttributeAccess |
           FunctionCall |
           ListLiteral |
           DictionaryLiteral

BooleanLiteral := 'true' | 
                  'false' 
DictionaryLiteral := '{' [DictionaryItem (',' DictionaryItem)] '}' 
DictionaryItem := Primary ':' Primary 

ListLiteral := '[' [ListItem (',' ListItem)] ']' 
ListItem := Primary 

UserDefinedType := Identifier '{' [DictionaryItem (',' DictionaryItem)*] '}'

NumberLiteral := Integer | Decimal 
Integer := [0-9]+ 
Decimal := [0-9]+.[0-9]+ 
StringLiteral := "' ([^"\r\n\] | '\' .)* '"' 
ByteLiteral := [a-zA-Z] or other special chars
Identifier := [a-zA-Z] [a-zA-Z_0-9]* 
Typename := Identifier
```
