**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/InvalidVersionError"](../modules/_errors_invalidversionerror_.md) / InvalidVersionError

# Class: InvalidVersionError

Class for representing an invalid value.

## Hierarchy

* [NixValueError](_errors_nixvalueerror_.nixvalueerror.md)

  ↳ **InvalidVersionError**

## Index

### Constructors

* [constructor](_errors_invalidversionerror_.invalidversionerror.md#constructor)

### Properties

* [details](_errors_invalidversionerror_.invalidversionerror.md#details)
* [message](_errors_invalidversionerror_.invalidversionerror.md#message)
* [name](_errors_invalidversionerror_.invalidversionerror.md#name)
* [stack](_errors_invalidversionerror_.invalidversionerror.md#stack)
* [value](_errors_invalidversionerror_.invalidversionerror.md#value)
* [valueName](_errors_invalidversionerror_.invalidversionerror.md#valuename)
* [version](_errors_invalidversionerror_.invalidversionerror.md#version)

## Constructors

### constructor

\+ **new InvalidVersionError**(`version`: string): [InvalidVersionError](_errors_invalidversionerror_.invalidversionerror.md)

*Overrides [NixValueError](_errors_nixvalueerror_.nixvalueerror.md).[constructor](_errors_nixvalueerror_.nixvalueerror.md#constructor)*

*Defined in [src/errors/InvalidVersionError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/InvalidVersionError.ts#L7)*

Constructor for a value error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`version` | string | The version given.  |

**Returns:** [InvalidVersionError](_errors_invalidversionerror_.invalidversionerror.md)

## Properties

### details

•  **details**: string

*Inherited from [NixValueError](_errors_nixvalueerror_.nixvalueerror.md).[details](_errors_nixvalueerror_.nixvalueerror.md#details)*

*Defined in [src/errors/NixValueError.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L17)*

Details about the invalid error.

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

___

### value

•  **value**: string

*Inherited from [NixValueError](_errors_nixvalueerror_.nixvalueerror.md).[value](_errors_nixvalueerror_.nixvalueerror.md#value)*

*Defined in [src/errors/NixValueError.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L16)*

The given value.

___

### valueName

•  **valueName**: string

*Inherited from [NixValueError](_errors_nixvalueerror_.nixvalueerror.md).[valueName](_errors_nixvalueerror_.nixvalueerror.md#valuename)*

*Defined in [src/errors/NixValueError.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L15)*

Name of the invalid value.

___

### version

•  **version**: string

*Defined in [src/errors/InvalidVersionError.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/InvalidVersionError.ts#L12)*

The version given.
