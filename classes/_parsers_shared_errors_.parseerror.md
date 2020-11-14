**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/shared/errors"](../modules/_parsers_shared_errors_.md) / ParseError

# Class: ParseError

Class for representing Parser Error.

## Hierarchy

* [Error](_errors_nixserviceerror_.nixserviceerror.md#error)

  ↳ **ParseError**

  ↳↳ [IllegalCharacterError](_parsers_shared_errors_.illegalcharactererror.md)

  ↳↳ [InvalidSyntaxError](_parsers_shared_errors_.invalidsyntaxerror.md)

## Index

### Constructors

* [constructor](_parsers_shared_errors_.parseerror.md#constructor)

### Properties

* [details](_parsers_shared_errors_.parseerror.md#details)
* [errorName](_parsers_shared_errors_.parseerror.md#errorname)
* [message](_parsers_shared_errors_.parseerror.md#message)
* [name](_parsers_shared_errors_.parseerror.md#name)
* [positionEnd](_parsers_shared_errors_.parseerror.md#positionend)
* [positionStart](_parsers_shared_errors_.parseerror.md#positionstart)
* [stack](_parsers_shared_errors_.parseerror.md#stack)
* [Error](_parsers_shared_errors_.parseerror.md#error)

## Constructors

### constructor

\+ **new ParseError**(`positionStart`: number, `positionEnd`: number, `errorName`: string, `details`: string): [ParseError](_parsers_shared_errors_.parseerror.md)

*Defined in [src/parsers/shared/errors.ts:13](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L13)*

Contructor for the ParseError.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`positionStart` | number | Starting position of the parse error. |
`positionEnd` | number | Ending position of the parse error. |
`errorName` | string | Name of the error. |
`details` | string | Error details.  |

**Returns:** [ParseError](_parsers_shared_errors_.parseerror.md)

## Properties

### details

•  **details**: string

*Defined in [src/parsers/shared/errors.ts:25](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L25)*

Error details.

___

### errorName

•  **errorName**: string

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

*Defined in [src/parsers/shared/errors.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L23)*

Ending position of the parse error.

___

### positionStart

•  **positionStart**: number

*Defined in [src/parsers/shared/errors.ts:22](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/shared/errors.ts#L22)*

Starting position of the parse error.

___

### stack

• `Optional` **stack**: undefined \| string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[stack](_errors_nixserviceerror_.nixserviceerror.md#stack)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:975*

___

### Error

▪ `Static` **Error**: ErrorConstructor

*Defined in node_modules/typescript/lib/lib.es5.d.ts:984*
