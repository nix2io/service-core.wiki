**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/shared/classes/ParseResult"](../modules/_parsers_shared_classes_parseresult_.md) / ParseResult

# Class: ParseResult

Class for representing a parse result.

## Hierarchy

* **ParseResult**

  ↳ [AlertParseResult](_parsers_alert_classes_alertparseresult_.alertparseresult.md)

  ↳ [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md)

## Index

### Constructors

* [constructor](_parsers_shared_classes_parseresult_.parseresult.md#constructor)

### Properties

* [error](_parsers_shared_classes_parseresult_.parseresult.md#error)
* [node](_parsers_shared_classes_parseresult_.parseresult.md#node)

### Methods

* [failure](_parsers_shared_classes_parseresult_.parseresult.md#failure)
* [register](_parsers_shared_classes_parseresult_.parseresult.md#register)
* [success](_parsers_shared_classes_parseresult_.parseresult.md#success)

## Constructors

### constructor

\+ **new ParseResult**(`error?`: [ParseError](_parsers_shared_errors_.parseerror.md) \| null, `node?`: [Node](_parsers_shared_classes_node_.node.md) \| null): [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md)

*Defined in [src/parsers/shared/classes/ParseResult.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L16)*

Constructor for the `ParseResult` class.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`error` | [ParseError](_parsers_shared_errors_.parseerror.md) \| null | null | Parse error if exists. |
`node` | [Node](_parsers_shared_classes_node_.node.md) \| null | null | Parse result node if exists.  |

**Returns:** [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md)

## Properties

### error

•  **error**: [ParseError](_parsers_shared_errors_.parseerror.md) \| null

*Defined in [src/parsers/shared/classes/ParseResult.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L23)*

Parse error if exists.

___

### node

•  **node**: [Node](_parsers_shared_classes_node_.node.md) \| null

*Defined in [src/parsers/shared/classes/ParseResult.ts:24](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/ParseResult.ts#L24)*

Parse result node if exists.

## Methods

### failure

▸ **failure**(`error`: [ParseError](_parsers_shared_errors_.parseerror.md)): this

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
