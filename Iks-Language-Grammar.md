## TODO
Add function expressions using fat arrow syntax

## Lexical Grammar
<pre>
Literal ::
	NumericLiteral
	BooleanLiteral
	StringLiteral
	NullLiteral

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
//TODO: distinc between class types 
Type:
	Identifier
	number
	string
	boolean

SourceCode:
	ClassDeclarationList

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
	ModifierList<sub>opt</sub> Identifier<b>(</b>ParameterList<b>)</b> TypeAnnotation Block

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
	TryStatement
	ContinueStatement
	BreakStatement
	ForStatement
	WhileStatement

ForStatement:
	<b>for (</b>LocalVariableDeclaration<b>;</b> Expression<b>; </b>Condition<b>)</b> Statement

WhileStatement
	<b>while (</b>Condition<b>)</b> Statement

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
	BinaryExpresssion

PrimaryExpression:
	this
	Literal
	ParenthesizedExpression
	ArrayCreationExpression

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
	MemberExpression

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