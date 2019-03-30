
```
Start := Source 
Source := SourcePart* 

SourcePart := FunctionDefinition | InitialExecutionBody | UserDefinedTypeDefinition

FunctionDefinition := '(' FunctionName FunctionInput FunctionOutput FunctionBody ')'
FunctionName := 'fun' Identifier 
FunctionInput := '(' Variable (',' Variable)* ')'
FunctionOutput := '(' Typename ')' 
FunctionBody := Block 

Variable := TypeName Identifier 
Typename := Identifier

InitialExecutionBody := 'start' 'Block 

UserDefinedTypeDefinition := 'Uat' UserDefinedTypeAttributes UserDefinedTypeMethods
UserDefinedTypeAttributes := Identifier '{' Variable '}'
UserDefinedTypeMethods := 'Ufn' Identifier '{' FunctionDefinition '}'

Block := '{' Statement* '}' 

Statement := TreeStatement | ReturnStatement | ExpressionStatement

TreeStatement := '(' BranchStatement+ ')'
BranchStatement := '(' GroupingExpression Block ')'
GroupingExpression := '|' Expression '|'
ReturnStatement := 'return' Expression 
ExpressionStatement := Expression 

Expression := Exponentiation | MultDivMod | Arithmetic | Comparison | Equivalence | LogicalComparison | Assignment | ParenthesisExpression | ExpressionOnlyStatement NewExpression | UnaryExpression | PrimaryExpression 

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
NewExpression := 'new' New 
New := UserDefinedType
UnaryExpression := Negation
PrimaryExpression := Primary

Negation := '!' Expression

Primary := BooleanLiteral | NumberLiteral | StringLiteral | Identifier | MethodAccess | AttributeAccess | AttributeMethodAccess | FunctionCall

MemberAccess := AttributeAccess | AttributeMethodAccess | MethodAccess
AttributeAccess := Identifier '.' Identifier
AttributeMethodAccess := AttributeAccess '...' Identifier FunctionCall
MethodAccess := Identifier '...' Identifier FunctionCall

BooleanLiteral := 'true' | 'false'

UserDefinedType := Identifier '{' [UDTitem (',' UDTitem)*] '}'
UDTitem := Identifier : Primary

NumberLiteral := Integer | Decimal 
Integer := [0-9]+ 
Decimal := [0-9]+.[0-9]+ 
StringLiteral := "' ([^"\r\n\] | '\' .)* '"' 
Identifier := [a-zA-Z] [a-zA-Z_0-9]* 
```
