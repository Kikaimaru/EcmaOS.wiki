SourceFile:
	ClassDeclarationList

ClassDeclarationList:
	ClassDeclaration
	ClassDeclarationList   ClassDeclaration

ClassDeclaration:
	*class* Identifier *{* ClassElementList *}*

ClassElementList:
	ClassElement
	ClassElementList   ClassElement

ClassElement:
	PropertyDeclaration
	MethodDeclaration
	ConstructorDeclaration

ConstructorDeclaration:
	*constructor*(ParameterList) *{* StatementList *}*

PropertyDeclaration:
	Identifier*:* TypeAnnotation;

MethodDeclaration:
	Identifier(ParameterList)*:* TypeAnnotation *{* StatementList *}*

TypeAnnotation:
	Identifier
	
StatementList:
	Statement
	StatementList   Statement

Statement:
	ExpressionStatement;
	LocalVariableDeclaration;

LocalVariableDeclaration:
	*let* Identifier: TypeAnnotation = Expression;

ExpressionStatement:
	Expression
	
Expression:
	BinaryExpression
	ArrowFunctionExpression

BinaryExpression:
	Expression Operator Expression

ArrowFunctionExpression:
	Identifier(ParameterList) *=>* Statement