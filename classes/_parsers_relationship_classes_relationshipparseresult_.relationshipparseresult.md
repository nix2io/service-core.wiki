**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/relationship/classes/RelationshipParseResult"](../modules/_parsers_relationship_classes_relationshipparseresult_.md) / RelationshipParseResult

# Class: RelationshipParseResult

Class for representing a relationship parse result.

## Hierarchy

* [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md)

  ↳ **RelationshipParseResult**

## Index

### Constructors

* [constructor](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#constructor)

### Properties

* [error](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#error)
* [node](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#node)

### Methods

* [createCommand](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#createcommand)
* [failure](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#failure)
* [register](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#register)
* [success](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md#success)

## Constructors

### constructor

\+ **new RelationshipParseResult**(`error?`: [ParseError](_parsers_shared_errors_.parseerror.md) \| null, `node?`: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md) \| null): [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md)

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[constructor](_parsers_shared_classes_parseresult_.parseresult.md#constructor)*

*Defined in [src/parsers/relationship/classes/RelationshipParseResult.ts:9](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipParseResult.ts#L9)*

Constructor for the `RelationshipParseResult` class.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`error` | [ParseError](_parsers_shared_errors_.parseerror.md) \| null | null | Parse error if exists. |
`node` | [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md) \| null | null | Parse result relationship node if exists.  |

**Returns:** [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md)

## Properties

### error

•  **error**: [ParseError](_parsers_shared_errors_.parseerror.md) \| null

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[error](_parsers_shared_classes_parseresult_.parseresult.md#error)*

*Defined in [src/parsers/relationship/classes/RelationshipParseResult.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipParseResult.ts#L16)*

Parse error if exists.

___

### node

•  **node**: [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md) \| null

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[node](_parsers_shared_classes_parseresult_.parseresult.md#node)*

*Defined in [src/parsers/relationship/classes/RelationshipParseResult.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipParseResult.ts#L17)*

Parse result relationship node if exists.

## Methods

### createCommand

▸ **createCommand**(): [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md)

*Defined in [src/parsers/relationship/classes/RelationshipParseResult.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipParseResult.ts#L28)*

Create a command context from the parse result.

**`function`** createCommand

**`memberof`** ParseResult

**Returns:** [CommandContext](_parsers_relationship_classes_commandcontext_.commandcontext.md)

The command context to create the schemas.

___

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

▸ **register**(`result`: [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md) \| [Token](_parsers_shared_classes_token_.token.md)): [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md) \| [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

*Overrides [ParseResult](_parsers_shared_classes_parseresult_.parseresult.md).[register](_parsers_shared_classes_parseresult_.parseresult.md#register)*

*Defined in [src/parsers/relationship/classes/RelationshipParseResult.ts:42](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/RelationshipParseResult.ts#L42)*

Register a result.

**`function`** register

**`memberof`** RelationshopParseResult

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`result` | [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md) \| [Token](_parsers_shared_classes_token_.token.md) | The result to register. |

**Returns:** [RelationshipParseResult](_parsers_relationship_classes_relationshipparseresult_.relationshipparseresult.md) \| [RelationshipNode](_parsers_relationship_classes_relationshipnode_.relationshipnode.md)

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
