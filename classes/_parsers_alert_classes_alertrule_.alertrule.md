**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/AlertRule"](../modules/_parsers_alert_classes_alertrule_.md) / AlertRule

# Class: AlertRule

Class for representing an alert rule.

## Hierarchy

* **AlertRule**

## Index

### Constructors

* [constructor](_parsers_alert_classes_alertrule_.alertrule.md#constructor)

### Properties

* [\_all](_parsers_alert_classes_alertrule_.alertrule.md#_all)
* [exclude](_parsers_alert_classes_alertrule_.alertrule.md#exclude)
* [name](_parsers_alert_classes_alertrule_.alertrule.md#name)
* [rules](_parsers_alert_classes_alertrule_.alertrule.md#rules)

### Accessors

* [all](_parsers_alert_classes_alertrule_.alertrule.md#all)

### Methods

* [addRule](_parsers_alert_classes_alertrule_.alertrule.md#addrule)
* [setAll](_parsers_alert_classes_alertrule_.alertrule.md#setall)
* [toString](_parsers_alert_classes_alertrule_.alertrule.md#tostring)

## Constructors

### constructor

\+ **new AlertRule**(`name`: string, `rules?`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)[], `exclude?`: boolean, `_all?`: boolean): [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

*Defined in [src/parsers/alert/classes/AlertRule.ts:4](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L4)*

Constructor for an alert rule.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`name` | string | - | Rule name. |
`rules` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)[] | [] | Implemented rules. |
`exclude` | boolean | false | If the rule is getting excluded. |
`_all` | boolean | false | If the rule is using all of the parents rule's nodes.  |

**Returns:** [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

## Properties

### \_all

• `Private` **\_all**: boolean

*Defined in [src/parsers/alert/classes/AlertRule.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L16)*

If the rule is using all of the parents rule's nodes.

___

### exclude

•  **exclude**: boolean

*Defined in [src/parsers/alert/classes/AlertRule.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L15)*

If the rule is getting excluded.

___

### name

•  **name**: string

*Defined in [src/parsers/alert/classes/AlertRule.ts:13](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L13)*

Rule name.

___

### rules

•  **rules**: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)[]

*Defined in [src/parsers/alert/classes/AlertRule.ts:14](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L14)*

Implemented rules.

## Accessors

### all

• get **all**(): boolean

*Defined in [src/parsers/alert/classes/AlertRule.ts:40](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L40)*

Getter for the all value.

**`function`** all

**`memberof`** AlertRule

**Returns:** boolean

The value of all.

## Methods

### addRule

▸ **addRule**(`rule`: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)): [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

*Defined in [src/parsers/alert/classes/AlertRule.ts:63](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L63)*

Adds a rule to the rule.

**`function`** addRule

**`memberof`** AlertRule

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`rule` | [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md) | The alert rule to get added to the rule. |

**Returns:** [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

Returns itself.

___

### setAll

▸ **setAll**(`state?`: boolean): [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

*Defined in [src/parsers/alert/classes/AlertRule.ts:51](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L51)*

Set all to a state.

**`function`** setAll

**`memberof`** AlertRule

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`state` | boolean | true | State of all. Defaults to `true`. |

**Returns:** [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

Returns itself.

___

### toString

▸ **toString**(): string

*Defined in [src/parsers/alert/classes/AlertRule.ts:25](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertRule.ts#L25)*

Convert the rule into a string.

**`function`** toString

**`memberof`** AlertRule

**Returns:** string

Rule as a string.
