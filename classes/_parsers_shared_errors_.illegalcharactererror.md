**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/shared/errors"](../modules/_parsers_shared_errors_.md) / IllegalCharacterError

# Class: IllegalCharacterError

Class for representing an illegal character error.

## Hierarchy

* [ParseError](_parsers_shared_errors_.parseerror.md)

  ↳ **IllegalCharacterError**

## Index

### Constructors

* [constructor](_parsers_shared_errors_.illegalcharactererror.md#constructor)

### Properties

* [details](_parsers_shared_errors_.illegalcharactererror.md#details)
* [errorName](_parsers_shared_errors_.illegalcharactererror.md#errorname)
* [message](_parsers_shared_errors_.illegalcharactererror.md#message)
* [name](_parsers_shared_errors_.illegalcharactererror.md#name)
* [positionEnd](_parsers_shared_errors_.illegalcharactererror.md#positionend)
* [positionStart](_parsers_shared_errors_.illegalcharactererror.md#positionstart)
* [stack](_parsers_shared_errors_.illegalcharactererror.md#stack)

## Constructors

### constructor

\+ **new IllegalCharacterError**(`positionStart`: number, `positionEnd`: number, `details`: string): [IllegalCharacterError](_parsers_shared_errors_.illegalcharactererror.md)

*Overrides [ParseError](_parsers_shared_errors_.parseerror.md).[constructor](_parsers_shared_errors_.parseerror.md#constructor)*

*Defined in [src/parsers/shared/errors.ts:34](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L34)*

Constructor for an `IllegalCharacterError`.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`positionStart` | number | Starting position of the parse error. |
`positionEnd` | number | Ending position of the parse error. |
`details` | string | Details for an illegal character.  |

**Returns:** [IllegalCharacterError](_parsers_shared_errors_.illegalcharactererror.md)

## Properties

### details

•  **details**: string

*Overrides [ParseError](_parsers_shared_errors_.parseerror.md).[details](_parsers_shared_errors_.parseerror.md#details)*

*Defined in [src/parsers/shared/errors.ts:44](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L44)*

Details for an illegal character.

___

### errorName

•  **errorName**: string

*Inherited from [ParseError](_parsers_shared_errors_.parseerror.md).[errorName](_parsers_shared_errors_.parseerror.md#errorname)*

*Defined in [src/parsers/shared/errors.ts:24](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L24)*

Name of the error.

___

### message

•  **message**: string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[message](_errors_nixserviceerror_.nixserviceerror.md#message)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:974*

___

### name

•  **name**: string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[name](_errors_nixserviceerror_.nixserviceerror.md#name)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:973*

___

### positionEnd

•  **positionEnd**: number

*Overrides [ParseError](_parsers_shared_errors_.parseerror.md).[positionEnd](_parsers_shared_errors_.parseerror.md#positionend)*

*Defined in [src/parsers/shared/errors.ts:43](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L43)*

Ending position of the parse error.

___

### positionStart

•  **positionStart**: number

*Overrides [ParseError](_parsers_shared_errors_.parseerror.md).[positionStart](_parsers_shared_errors_.parseerror.md#positionstart)*

*Defined in [src/parsers/shared/errors.ts:42](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L42)*

Starting position of the parse error.

___

### stack

• `Optional` **stack**: undefined \| string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[stack](_errors_nixserviceerror_.nixserviceerror.md#stack)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:975*
