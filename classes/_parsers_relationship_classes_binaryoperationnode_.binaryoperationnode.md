**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/relationship/classes/BinaryOperationNode"](../modules/_parsers_relationship_classes_binaryoperationnode_.md) / BinaryOperationNode

# Class: BinaryOperationNode

Class for representing a binary operation node for the relationship parser.

## Hierarchy

* **BinaryOperationNode**

## Implements

* [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

## Index

### Constructors

* [constructor](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md#constructor)

### Properties

* [leftNode](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md#leftnode)
* [operationToken](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md#operationtoken)
* [rightNode](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md#rightnode)

### Methods

* [run](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md#run)

## Constructors

### constructor

\+ **new BinaryOperationNode**(`leftNode`: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md), `operationToken`: [Token](_parsers_shared_classes_token_.token.md), `rightNode`: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)): [BinaryOperationNode](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md)

*Defined in [src/parsers/relationship/classes/BinaryOperationNode.ts:19](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/BinaryOperationNode.ts#L19)*

Constructor for a binary operation node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`leftNode` | [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md) | Left alert node. |
`operationToken` | [Token](_parsers_shared_classes_token_.token.md) | Token of the operator. |
`rightNode` | [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md) | Right alert node.  |

**Returns:** [BinaryOperationNode](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md)

## Properties

### leftNode

•  **leftNode**: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

*Defined in [src/parsers/relationship/classes/BinaryOperationNode.ts:27](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/BinaryOperationNode.ts#L27)*

Left alert node.

___

### operationToken

•  **operationToken**: [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/relationship/classes/BinaryOperationNode.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/BinaryOperationNode.ts#L28)*

Token of the operator.

___

### rightNode

•  **rightNode**: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

*Defined in [src/parsers/relationship/classes/BinaryOperationNode.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/BinaryOperationNode.ts#L29)*

Right alert node.

## Methods

### run

▸ **run**(`context`: [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md)): string[]

*Defined in [src/parsers/relationship/classes/BinaryOperationNode.ts:39](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/BinaryOperationNode.ts#L39)*

Runs the binary operation node.

**`function`** run

**`memberof`** BinaryOperationNode

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`context` | [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md) | Root command context to be modified. |

**Returns:** string[]

The result of the binary operation.
