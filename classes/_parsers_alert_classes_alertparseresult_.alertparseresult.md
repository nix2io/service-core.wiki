**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/alert/classes/AlertParseResult"](../modules/_parsers_alert_classes_alertparseresult_.md) / AlertParseResult

# Class: AlertParseResult

Class that represents an alert parse result.

## Hierarchy

* [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md)

  ↳ **AlertParseResult**

## Index

### Constructors

* [constructor](_parsers_alert_classes_alertparseresult_.alertparseresult.md#constructor)

### Properties

* [error](_parsers_alert_classes_alertparseresult_.alertparseresult.md#error)
* [node](_parsers_alert_classes_alertparseresult_.alertparseresult.md#node)

### Methods

* [failure](_parsers_alert_classes_alertparseresult_.alertparseresult.md#failure)
* [register](_parsers_alert_classes_alertparseresult_.alertparseresult.md#register)
* [success](_parsers_alert_classes_alertparseresult_.alertparseresult.md#success)

## Constructors

### constructor

\+ **new AlertParseResult**(`error?`: [ParseError](_parsers_shared_errors_.parseerror.md) \| null, `node?`: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) \| null): [AlertParseResult](_parsers_alert_classes_alertparseresult_.alertparseresult.md)

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[constructor](_parsers_shared_classes_parseresult_.parseresult.md#constructor)*

*Defined in [src/parsers/alert/classes/AlertParseResult.ts:9](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertParseResult.ts#L9)*

Constructor for the `AlertParseResult` class.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`error` | [ParseError](_parsers_shared_errors_.parseerror.md) \| null | null | Parse error if exists. |
`node` | [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) \| null | null | Parse result alert node if exists.  |

**Returns:** [AlertParseResult](_parsers_alert_classes_alertparseresult_.alertparseresult.md)

## Properties

### error

•  **error**: [ParseError](_parsers_shared_errors_.parseerror.md) \| null

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[error](_parsers_shared_classes_parseresult_.parseresult.md#error)*

*Defined in [src/parsers/alert/classes/AlertParseResult.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertParseResult.ts#L16)*

Parse error if exists.

___

### node

•  **node**: [AlertNode](../modules/_parsers_alert_classes_index_.md#alertnode) \| null

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[node](_parsers_shared_classes_parseresult_.parseresult.md#node)*

*Defined in [src/parsers/alert/classes/AlertParseResult.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/alert/classes/AlertParseResult.ts#L17)*

Parse result alert node if exists.

## Methods

### failure

▸ **failure**(`error`: [ParseError](_parsers_shared_errors_.parseerror.md)): this

*Inherited from [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[failure](_parsers_shared_classes_parseresult_.parseresult.md#failure)*

*Defined in [src/parsers/shared/classes/ParseResult.ts:62](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L62)*

A failed parse result.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`error` | [ParseError](_parsers_shared_errors_.parseerror.md) | Parsing error. |

**Returns:** this

The parse result.

___

### register

▸ **register**(`result`: [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md) \| [Token](_parsers_shared_classes_token_.token.md)): [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md) \| [Node](_parsers_shared_classes_node_.node.md)

*Inherited from [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[register](_parsers_shared_classes_parseresult_.parseresult.md#register)*

*Defined in [src/parsers/shared/classes/ParseResult.ts:34](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L34)*

Register a result.

**`function`** register

**`memberof`** ParseResult

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`result` | [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md) \| [Token](_parsers_shared_classes_token_.token.md) | The result to register. |

**Returns:** [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md) \| [Node](_parsers_shared_classes_node_.node.md)

The given result or node.

___

### success

▸ **success**(`node`: [Node](_parsers_shared_classes_node_.node.md)): this

*Inherited from [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[success](_parsers_shared_classes_parseresult_.parseresult.md#success)*

*Defined in [src/parsers/shared/classes/ParseResult.ts:52](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L52)*

A successful parse result.

**`function`** success

**`memberof`** ParseResult

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`node` | [Node](_parsers_shared_classes_node_.node.md) | Node that was successful. |

**Returns:** this

The parse result.
