**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/InvalidPluginError"](../modules/_errors_invalidpluginerror_.md) / InvalidPluginError

# Class: InvalidPluginError

Class for representing an invalid plugin.

## Hierarchy

* [NixValueError](_errors_nixvalueerror_.nixvalueerror.md)

  ↳ **InvalidPluginError**

## Index

### Constructors

* [constructor](_errors_invalidpluginerror_.invalidpluginerror.md#constructor)

### Properties

* [details](_errors_invalidpluginerror_.invalidpluginerror.md#details)
* [message](_errors_invalidpluginerror_.invalidpluginerror.md#message)
* [name](_errors_invalidpluginerror_.invalidpluginerror.md#name)
* [packageName](_errors_invalidpluginerror_.invalidpluginerror.md#packagename)
* [stack](_errors_invalidpluginerror_.invalidpluginerror.md#stack)
* [value](_errors_invalidpluginerror_.invalidpluginerror.md#value)
* [valueName](_errors_invalidpluginerror_.invalidpluginerror.md#valuename)

## Constructors

### constructor

\+ **new InvalidPluginError**(`packageName`: string): [InvalidPluginError](_errors_invalidpluginerror_.invalidpluginerror.md)

*Overrides [NixValueError](_errors_nixvalueerror_.nixvalueerror.md).[constructor](_errors_nixvalueerror_.nixvalueerror.md#constructor)*

*Defined in [src/errors/InvalidPluginError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/InvalidPluginError.ts#L7)*

Constructor for an invalid plugin.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`packageName` | string | The invalid plugin package.  |

**Returns:** [InvalidPluginError](_errors_invalidpluginerror_.invalidpluginerror.md)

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

### packageName

•  **packageName**: string

*Defined in [src/errors/InvalidPluginError.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/InvalidPluginError.ts#L12)*

The invalid plugin package.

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
