**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/FileNotFoundError"](../modules/_errors_filenotfounderror_.md) / FileNotFoundError

# Class: FileNotFoundError

Class for representing a file not found error.

## Hierarchy

* [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

  ↳ **FileNotFoundError**

## Index

### Constructors

* [constructor](_errors_filenotfounderror_.filenotfounderror.md#constructor)

### Properties

* [file](_errors_filenotfounderror_.filenotfounderror.md#file)
* [filePath](_errors_filenotfounderror_.filenotfounderror.md#filepath)
* [message](_errors_filenotfounderror_.filenotfounderror.md#message)
* [name](_errors_filenotfounderror_.filenotfounderror.md#name)
* [stack](_errors_filenotfounderror_.filenotfounderror.md#stack)

## Constructors

### constructor

\+ **new FileNotFoundError**(`filePath`: string): [FileNotFoundError](_errors_filenotfounderror_.filenotfounderror.md)

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)*

*Defined in [src/errors/FileNotFoundError.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/FileNotFoundError.ts#L10)*

Constructor for a file not found error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`filePath` | string | The file path it was looking for.  |

**Returns:** [FileNotFoundError](_errors_filenotfounderror_.filenotfounderror.md)

## Properties

### file

•  **file**: string

*Defined in [src/errors/FileNotFoundError.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/FileNotFoundError.ts#L10)*

___

### filePath

•  **filePath**: string

*Defined in [src/errors/FileNotFoundError.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/FileNotFoundError.ts#L16)*

The file path it was looking for.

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

### stack

• `Optional` **stack**: undefined \| string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[stack](_errors_nixserviceerror_.nixserviceerror.md#stack)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:975*
