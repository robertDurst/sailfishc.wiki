
```
Start := Source 
Source := SourcePart* 

SourcePart := FunctionDefinition | GeneralDecleration | InitialExecutionBody | UserDefinedTypeDefinition

FunctionDefinition := '(' FunctionName FunctionInput FunctionOutput FunctionBody ')'
FunctionName := 'fun' Identifier 
FunctionInput := '(' Variable (',' Variable)* ')'
FunctionOutput := '(' Typename ')' 
FunctionBody := Block 

GeneralDecleration := 'dec' GeneralDefinition 
GeneralDefinition := NewUDTDefinition | PrimitiveDefinition

NewUDTDefinition := Variable '=' NewExpression 
PrimitiveDefinition := Variable '=' BinaryExpression

Variable := TypeName Identifier 
Typename := Identifier

InitialExecutionBody := 'start' 'Block 

UserDefinedTypeDefinition := 'Uat' UserDefinedTypeAttributes UserDefinedTypeMethods
UserDefinedTypeAttributes := Identifier '{' Variable '}'
UserDefinedTypeMethods := 'Ufn' Identifier '{' FunctionDefinition '}'

Block := '{' Statement* '}' 

Statement := TreeStatement | Block | ReturnStatement | GeneralDecleration | ExpressionStatement

TreeStatement := '(' BranchStatement+ ')'
BranchStatement := '(' GroupingExpression Block ')'
ReturnStatement := 'return' Expression 

Expression := Exponentiation | MultDivMod | Arithmetic | Comparison | Equivalence | LogicalComparison | Assignment | ParenthesisExpression | ExpressionOnlyStatement

Exponentiation := '**' Expression
MultDivMod := ['*' | '/' | '%'] Expression
Arithmetic := ['+' | '-'] Expression
ConvenientArithmetic := ['+=' | '-=' | '*=' | '/='] Expression
Comparison := ['<', '<=', '>', '>='] Expression
Equivalence := ['!=', '=='] Expression
LogicalComparison := ['and' | 'or'] Expression
Assignment := '=' Expression
FunctionCall := Identifier '(' [Identifier] (',' Identifier)*')' 
ParentheisExpression := '(' Expression ')'
ExpressionOnlyStatement := Expression

Expression := NewExpression |
              GroupingExpression | 
              UnaryExpression | 
              PrimaryExpression              

NewExpression := 'new' New 
New := UserDefinedType

GroupingExpression := '|' BinaryExpression '|'

MemberAccess := AttributeAccess | AttributeMethodAccess | MethodAccess
AttributeAccess := Identifier '.' Identifier
AttributeMethodAccess := AttributeAccess '...' Identifier FunctionCall
MethodAccess := Identifier '...' Identifier FunctionCall

UnaryExpression := Negation

Negation := '!' Expression

PrimaryExpression := Primary

Primary := BooleanLiteral | NumberLiteral | StringLiteral | Identifier | MethodAccess | AttributeAccess | FunctionCall

BooleanLiteral := 'true' | 'false'

UserDefinedType := Identifier '{' [UDTitem (',' UDTitem)*] '}'
UDTitem := Identifier : Primary

NumberLiteral := Integer | Decimal 
Integer := [0-9]+ 
Decimal := [0-9]+.[0-9]+ 
StringLiteral := "' ([^"\r\n\] | '\' .)* '"' 
Identifier := [a-zA-Z] [a-zA-Z_0-9]* 
```
