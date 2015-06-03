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
	<b>constructor</b>(ParameterList) <b>{</b> StatementList <b>}</b>

PropertyDeclaration:
	Identifier<b>:</b> TypeAnnotation;

MethodDeclaration:
	Identifier(ParameterList)<b>:</b> TypeAnnotation <b>{</b> StatementList <b>}</b>

TypeAnnotation:
	Identifier
	
StatementList:
	Statement
	StatementList   Statement

Statement:
	ExpressionStatement;
	LocalVariableDeclaration;

LocalVariableDeclaration:
	<b>let</b> Identifier TypeAnnotation<sub>opt</sub> <b>=</b> Expression;
	<b>let</b> Identifier TypeAnnotation;

TypeAnnotation:
	: Type

ExpressionStatement:
	Expression
	
Expression:
	BinaryExpression
	ArrowFunctionExpression

BinaryExpression:
	Expression Operator Expression

ArrowFunctionExpression:
	Identifier(ParameterList) <b>=></b> Statement

</pre>