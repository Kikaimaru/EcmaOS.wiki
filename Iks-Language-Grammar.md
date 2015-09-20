## TODO
Add function expressions using fat arrow syntax

## Lexical Grammar
<pre>
Literal ::
	NumericLiteral
	BooleanLiteral
	StringLiteral
	NullLiteral?

BinaryOperator ::
	+
	-
	/
	*
	&&
	||

Modifier :: 
	declare
	static
	public
	private
</pre>

## Syntactic Grammar
<pre>
SourceFile:
	ClassDeclarationList

//TODO: distinc between class types 
Type:
	Identifier
	number
	string
	boolean

ClassDeclarationList:
	ClassDeclaration
	ClassDeclarationList   ClassDeclaration

ClassHeritage:
	extends Type

ClassDeclaration:
	<b>class</b> Identifier ClassHeritage<sub>[opt]</sub> <b>{</b> ClassElementList <b>}</b>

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
	Identifier TypeAnnotation;

ModifierList:
	Modifier
	ModifierList   Modifier

MethodDeclaration:
	ModifierList<sub>opt</sub> Identifier<b>(</b>ParameterList<b>)</b> TypeAnnotation <b>{</b> StatementList <b>}</b>

TypeAnnotation:
	<b>:</b> Type
	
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
	<b>if (</b>Expression<b>)</b> Statement
	<b>if (</b>Expression<b>)</b> Statement <b>else</b> Statement

LocalVariableDeclaration:
	<b>let</b> Identifier TypeAnnotation<sub>opt</sub> <b>=</b> Expression
	<b>let</b> Identifier TypeAnnotation;

TypeAnnotation:
	: Type

ExpressionStatement:
	Expression
	
Expression:
	AssignmentExpression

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
	CallExpression
	NewExpression

PostfixExpression:
	LeftHandSideExpression <b>++</b>
	LeftHandSideExpression <b>--</b>

MemberExpression:
	MemberExprssion . IdentifierName

NewExpression:
	<b>new</b> Type(ArgumentList)

BinaryExpression:
	Expression BinaryOperator Expression

AssignmentExpression:
	BinaryExpression
	LeftHandSideExpression <b>=</b> Expression
</pre>