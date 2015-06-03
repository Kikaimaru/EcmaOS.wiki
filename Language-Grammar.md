==Lexical grammar==
<pre>
Literal ::
	NumericLiteral
	BooleanLiteral
	StringLiteral
	NullLiteral?
</pre>

==Syntactic grammar==
<pre>
SourceFile:
	ClassDeclarationList

ClassDeclarationList:
	ClassDeclaration
	ClassDeclarationList   ClassDeclaration

ClassDeclaration:
	<b>class</b> Identifier <b>{</b> ClassElementList <b>}</b>

ClassElementList:
	ClassElement
	ClassElementList   ClassElement

ClassElement:
	PropertyDeclaration
	MethodDeclaration
	ConstructorDeclaration

ConstructorDeclaration:
	<b>constructor(</b>ParameterList<b>) {</b> StatementList <b>}</b>

PropertyDeclaration:
	Identifier<b>:</b> TypeAnnotation;

MethodDeclaration:
	Identifier<b>(</b>ParameterList<b>):</b> TypeAnnotation <b>{</b> StatementList <b>}</b>

TypeAnnotation:
	Identifier
	
StatementList:
	Statement
	StatementList   Statement

Statement:
	Block
	ExpressionStatement
	LocalVariableDeclaration
	IfStatement
	ReturnStatement
	IterationStatement
	TryStatement
	ContinueStatement
	BreakStatement

Block:
	<b>{</b> StatementList<sub>opt</sub> <b>}</b>

ReturnStatement:
	return Expression;

IfStatement:
	<b>if (<b/>Expression<b>)</b> Statement
	<b>if (<b/>Expression<b>)</b> Statement <b>else</b>Statement

LocalVariableDeclaration:
	<b>let</b> Identifier TypeAnnotation<sub>opt</sub> <b>=</b> Expression
	<b>let</b> Identifier TypeAnnotation;

TypeAnnotation:
	: Type

ExpressionStatement:
	Expression
	
Expression:
	BinaryExpression
	NewExpression

PrimaryExpression:
	this
	Literal
	ParenthesizedExpression	

ParenthesizedExpression:
	<b>(</b> Expression <b>)</b>

UnaryExpression:
	PostfixExpression
	<b>-</b> UnaryExpression

CallExpression:
	Identifier<b>(</b>ArgumentList<sub>opt</sub><b>)</b>

LeftHandSideExpression:
	NewExpression
	CallExpression

PostfixExpression:
	LeftHandSideExpression <b>++</b>
        LeftHandSideExpression <b>--</b>

NewExpression:
	new Identifier(ArgumentList)

BinaryExpression:
	Expression Operator Expression

AssignmentExpression:
	LeftHandSideExpression <b>=</b> Expression
</pre>