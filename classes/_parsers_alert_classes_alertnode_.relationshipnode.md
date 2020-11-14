**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/AlertNode"](../modules/_parsers_alert_classes_alertnode_.md) / RelationshipNode

# Class: RelationshipNode

Base class for representing an Alert Node.

**`abstract`** 

## Hierarchy

* [Node](_parsers_shared_classes_node_.node.md)

  ↳ **RelationshipNode**

## Implemented by

* [AlertNameNode](_parsers_alert_classes_namenode_.alertnamenode.md)
* [BinaryOperationNode](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md)
* [UnaryOperationNode](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md)

## Index

### Methods

* [run](_parsers_alert_classes_alertnode_.relationshipnode.md#run)

## Methods

### run

▸ `Abstract`**run**(`_`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)): void

*Defined in [src/parsers/alert/classes/AlertNode.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertNode.ts#L10)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md) |

**Returns:** void
