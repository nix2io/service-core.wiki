**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/BinaryOperationNode"](../modules/_parsers_alert_classes_binaryoperationnode_.md) / BinaryOperationNode

# Class: BinaryOperationNode

Class for representing a binary operation node.

## Hierarchy

* **BinaryOperationNode**

## Implements

* [RelationshipNode](_parsers_alert_classes_alertnode_.relationshipnode.md)

## Index

### Constructors

* [constructor](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md#constructor)

### Properties

* [leftNode](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md#leftnode)
* [operationToken](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md#operationtoken)
* [rightNode](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md#rightnode)

### Methods

* [run](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md#run)

## Constructors

### constructor

\+ **new BinaryOperationNode**(`leftNode`: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode), `operationToken`: [Token](_parsers_shared_classes_token_.token.md), `rightNode`: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode)): [BinaryOperationNode](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md)

*Defined in [src/parsers/alert/classes/BinaryOperationNode.ts:18](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/BinaryOperationNode.ts#L18)*

Constructor for a binary operation node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`leftNode` | [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) | Left alert node. |
`operationToken` | [Token](_parsers_shared_classes_token_.token.md) | Token of the operator. |
`rightNode` | [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) | Right alert node.  |

**Returns:** [BinaryOperationNode](_parsers_alert_classes_binaryoperationnode_.binaryoperationnode.md)

## Properties

### leftNode

•  **leftNode**: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode)

*Defined in [src/parsers/alert/classes/BinaryOperationNode.ts:26](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/BinaryOperationNode.ts#L26)*

Left alert node.

___

### operationToken

•  **operationToken**: [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/alert/classes/BinaryOperationNode.ts:27](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/BinaryOperationNode.ts#L27)*

Token of the operator.

___

### rightNode

•  **rightNode**: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode)

*Defined in [src/parsers/alert/classes/BinaryOperationNode.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/BinaryOperationNode.ts#L28)*

Right alert node.

## Methods

### run

▸ **run**(`alertRule`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)): void

*Defined in [src/parsers/alert/classes/BinaryOperationNode.ts:36](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/BinaryOperationNode.ts#L36)*

Runs the alert rule.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`alertRule` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md) | Alert rule. |

**Returns:** void
