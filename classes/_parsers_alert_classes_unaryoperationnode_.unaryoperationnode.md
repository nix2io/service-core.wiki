**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/UnaryOperationNode"](../modules/_parsers_alert_classes_unaryoperationnode_.md) / UnaryOperationNode

# Class: UnaryOperationNode

Class for representing a unary operation node.

## Hierarchy

* **UnaryOperationNode**

## Implements

* [RelationshipNode](_parsers_alert_classes_alertnode_.relationshipnode.md)

## Index

### Constructors

* [constructor](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md#constructor)

### Properties

* [node](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md#node)
* [operationToken](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md#operationtoken)

### Methods

* [run](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md#run)

## Constructors

### constructor

\+ **new UnaryOperationNode**(`operationToken`: [Token](_parsers_shared_classes_token_.token.md), `node`: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode)): [UnaryOperationNode](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md)

*Defined in [src/parsers/alert/classes/UnaryOperationNode.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/UnaryOperationNode.ts#L17)*

Constructor for a unary operation node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`operationToken` | [Token](_parsers_shared_classes_token_.token.md) | The type of operation token. |
`node` | [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) | The node that is getting affected.  |

**Returns:** [UnaryOperationNode](_parsers_alert_classes_unaryoperationnode_.unaryoperationnode.md)

## Properties

### node

•  **node**: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode)

*Defined in [src/parsers/alert/classes/UnaryOperationNode.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/UnaryOperationNode.ts#L23)*

The node that is getting affected.

___

### operationToken

•  **operationToken**: [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/alert/classes/UnaryOperationNode.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/UnaryOperationNode.ts#L23)*

The type of operation token.

## Methods

### run

▸ **run**(`_`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)): void

*Defined in [src/parsers/alert/classes/UnaryOperationNode.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/UnaryOperationNode.ts#L29)*

Runs the node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`_` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md) | Alert rule.  |

**Returns:** void
