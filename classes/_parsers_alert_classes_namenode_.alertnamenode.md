**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/NameNode"](../modules/_parsers_alert_classes_namenode_.md) / AlertNameNode

# Class: AlertNameNode

Class for representing an alert name node.

## Hierarchy

* **AlertNameNode**

## Implements

* [RelationshipNode](_parsers_alert_classes_alertnode_.relationshipnode.md)

## Index

### Constructors

* [constructor](_parsers_alert_classes_namenode_.alertnamenode.md#constructor)

### Properties

* [token](_parsers_alert_classes_namenode_.alertnamenode.md#token)

### Methods

* [run](_parsers_alert_classes_namenode_.alertnamenode.md#run)

## Constructors

### constructor

\+ **new AlertNameNode**(`token`: [Token](_parsers_shared_classes_token_.token.md)): [AlertNameNode](_parsers_alert_classes_namenode_.alertnamenode.md)

*Defined in [src/parsers/alert/classes/NameNode.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/NameNode.ts#L16)*

Constructor for an alert name node.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`token` | [Token](_parsers_shared_classes_token_.token.md) | Token with the value of the alert name.  |

**Returns:** [AlertNameNode](_parsers_alert_classes_namenode_.alertnamenode.md)

## Properties

### token

•  **token**: [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/alert/classes/NameNode.ts:21](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/NameNode.ts#L21)*

Token with the value of the alert name.

## Methods

### run

▸ **run**(`_`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)): void

*Defined in [src/parsers/alert/classes/NameNode.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/NameNode.ts#L29)*

Runs the node.

**`function`** run

**`memberof`** RelationshipNameNode

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`_` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md) | Alert rule.  |

**Returns:** void
