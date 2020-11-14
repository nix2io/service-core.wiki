**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/relationship/classes/RelationshipNode"](../modules/_parsers_relationship_classes_relationshipnode_.md) / RelationshipNode

# Class: RelationshipNode

Base class for representing a Relationship Node.

**`abstract`** 

## Hierarchy

* [Node](_parsers_shared_classes_node_.node.md)

  ↳ **RelationshipNode**

## Implemented by

* [BinaryOperationNode](_parsers_relationship_classes_binaryoperationnode_.binaryoperationnode.md)
* [RelationshipNameNode](_parsers_relationship_classes_namenode_.relationshipnamenode.md)

## Index

### Methods

* [run](_parsers_relationship_classes_relationshipnode_.relationshipnode.md#run)

## Methods

### run

▸ `Abstract`**run**(`_`: [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md)): string[]

*Defined in [src/parsers/relationship/classes/RelationshipNode.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipNode.ts#L10)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md) |

**Returns:** string[]
