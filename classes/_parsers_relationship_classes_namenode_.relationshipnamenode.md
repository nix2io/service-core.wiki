**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/relationship/classes/NameNode"](../modules/_parsers_relationship_classes_namenode_.md) / RelationshipNameNode

# Class: RelationshipNameNode

Class for representing a Relationship name node.

## Hierarchy

* **RelationshipNameNode**

## Implements

* [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

## Index

### Constructors

* [constructor](_parsers_relationship_classes_namenode_.relationshipnamenode.md#constructor)

### Properties

* [token](_parsers_relationship_classes_namenode_.relationshipnamenode.md#token)

### Methods

* [run](_parsers_relationship_classes_namenode_.relationshipnamenode.md#run)

## Constructors

### constructor

\+ **new RelationshipNameNode**(`token`: [Token](_parsers_shared_classes_token_.token.md)): [RelationshipNameNode](_parsers_relationship_classes_namenode_.relationshipnamenode.md)

*Defined in [src/parsers/relationship/classes/NameNode.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/NameNode.ts#L16)*

Constructor for a relationship name node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`token` | [Token](_parsers_shared_classes_token_.token.md) | Token will the name value.  |

**Returns:** [RelationshipNameNode](_parsers_relationship_classes_namenode_.relationshipnamenode.md)

## Properties

### token

•  **token**: [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/relationship/classes/NameNode.ts:21](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/NameNode.ts#L21)*

Token will the name value.

## Methods

### run

▸ **run**(`context`: [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md)): string[]

*Defined in [src/parsers/relationship/classes/NameNode.ts:32](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/NameNode.ts#L32)*

Runs the node.

Adds the name to the context.

**`function`** run

**`memberof`** RelationshipNameNode

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`context` | [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md) | Root command context. |

**Returns:** string[]

List with the name value.
