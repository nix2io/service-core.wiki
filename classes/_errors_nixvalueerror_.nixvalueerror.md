**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/NixValueError"](../modules/_errors_nixvalueerror_.md) / NixValueError

# Class: NixValueError

Class for representing an invalid value.

## Hierarchy

* [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

  ↳ **NixValueError**

  ↳↳ [InvalidVersionError](_errors_invalidversionerror_.invalidversionerror.md)

  ↳↳ [InvalidPluginError](_errors_invalidpluginerror_.invalidpluginerror.md)

## Index

### Constructors

* [constructor](_errors_nixvalueerror_.nixvalueerror.md#constructor)

### Properties

* [details](_errors_nixvalueerror_.nixvalueerror.md#details)
* [message](_errors_nixvalueerror_.nixvalueerror.md#message)
* [name](_errors_nixvalueerror_.nixvalueerror.md#name)
* [stack](_errors_nixvalueerror_.nixvalueerror.md#stack)
* [value](_errors_nixvalueerror_.nixvalueerror.md#value)
* [valueName](_errors_nixvalueerror_.nixvalueerror.md#valuename)

## Constructors

### constructor

\+ **new NixValueError**(`valueName`: string, `value`: string, `details?`: string): [NixValueError](_errors_nixvalueerror_.nixvalueerror.md)

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)*

*Defined in [src/errors/NixValueError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L7)*

Constructor for a value error.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`valueName` | string | - | Name of the invalid value. |
`value` | string | - | The given value. |
`details` | string | "" | Details about the invalid error.  |

**Returns:** [NixValueError](_errors_nixvalueerror_.nixvalueerror.md)

## Properties

### details

•  **details**: string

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

*Defined in [src/errors/NixValueError.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L16)*

The given value.

___

### valueName

•  **valueName**: string

*Defined in [src/errors/NixValueError.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixValueError.ts#L15)*

Name of the invalid value.
