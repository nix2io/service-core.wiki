**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/NixServiceError"](../modules/_errors_nixserviceerror_.md) / NixServiceError

# Class: NixServiceError

Base class for a Nix Service Error.

**`abstract`** 

## Hierarchy

* [Error](_errors_nixserviceerror_.nixserviceerror.md#error)

  ↳ **NixServiceError**

  ↳↳ [NixValueError](_errors_nixvalueerror_.nixvalueerror.md)

  ↳↳ [DeserializationError](_errors_deserializationerror_.deserializationerror.md)

  ↳↳ [FileNotFoundError](_errors_filenotfounderror_.filenotfounderror.md)

  ↳↳ [PluginNotFoundError](_errors_pluginnotfounderror_.pluginnotfounderror.md)

  ↳↳ [ImplementationError](_errors_implementationerror_.implementationerror.md)

## Index

### Constructors

* [constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)

### Properties

* [message](_errors_nixserviceerror_.nixserviceerror.md#message)
* [name](_errors_nixserviceerror_.nixserviceerror.md#name)
* [stack](_errors_nixserviceerror_.nixserviceerror.md#stack)
* [Error](_errors_nixserviceerror_.nixserviceerror.md#error)

## Constructors

### constructor

\+ **new NixServiceError**(`name`: string, `message`: string): [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

*Defined in [src/errors/NixServiceError.ts:6](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/NixServiceError.ts#L6)*

Constructor for a Nix Service Error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | Name of the Error. |
`message` | string | Error message.  |

**Returns:** [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

## Properties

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

### Error

▪ `Static` **Error**: ErrorConstructor

*Defined in node_modules/typescript/lib/lib.es5.d.ts:984*
