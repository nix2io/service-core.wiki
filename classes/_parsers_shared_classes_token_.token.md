**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/shared/classes/Token"](../modules/_parsers_shared_classes_token_.md) / Token

# Class: Token

Class for representing a Token.

## Hierarchy

* **Token**

## Index

### Constructors

* [constructor](_parsers_shared_classes_token_.token.md#constructor)

### Properties

* [positionEnd](_parsers_shared_classes_token_.token.md#positionend)
* [positionStart](_parsers_shared_classes_token_.token.md#positionstart)
* [type](_parsers_shared_classes_token_.token.md#type)
* [value](_parsers_shared_classes_token_.token.md#value)

## Constructors

### constructor

\+ **new Token**(`type`: string, `value?`: string \| null, `positionStart?`: number \| null, `positionEnd?`: number \| null): [Token](_parsers_shared_classes_token_.token.md)

*Defined in [src/parsers/shared/classes/Token.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/Token.ts#L12)*

Constructor for a Token.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`type` | string | - | Token type. |
`value` | string \| null | null | Token value. |
`positionStart` | number \| null | null | Token starting position. |
`positionEnd` | number \| null | null | Token ending position.  |

**Returns:** [Token](_parsers_shared_classes_token_.token.md)

## Properties

### positionEnd

•  **positionEnd**: number \| null

*Defined in [src/parsers/shared/classes/Token.ts:24](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/Token.ts#L24)*

Token ending position.

___

### positionStart

•  **positionStart**: number \| null

*Defined in [src/parsers/shared/classes/Token.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/Token.ts#L23)*

Token starting position.

___

### type

•  **type**: string

*Defined in [src/parsers/shared/classes/Token.ts:21](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/Token.ts#L21)*

Token type.

___

### value

•  **value**: string \| null

*Defined in [src/parsers/shared/classes/Token.ts:22](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/classes/Token.ts#L22)*

Token value.
