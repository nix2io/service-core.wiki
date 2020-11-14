**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/DeserializationError"](../modules/_errors_deserializationerror_.md) / DeserializationError

# Class: DeserializationError

Class for representing an deserialzation error.

## Hierarchy

* [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

  ↳ **DeserializationError**

## Index

### Constructors

* [constructor](_errors_deserializationerror_.deserializationerror.md#constructor)

### Properties

* [message](_errors_deserializationerror_.deserializationerror.md#message)
* [name](_errors_deserializationerror_.deserializationerror.md#name)
* [stack](_errors_deserializationerror_.deserializationerror.md#stack)

## Constructors

### constructor

\+ **new DeserializationError**(`message`: string): [DeserializationError](_errors_deserializationerror_.deserializationerror.md)

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)*

*Defined in [src/errors/DeserializationError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/DeserializationError.ts#L7)*

Constructor for a value error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`message` | string | Reason for the error.  |

**Returns:** [DeserializationError](_errors_deserializationerror_.deserializationerror.md)

## Properties

### message

•  **message**: string

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[message](_errors_nixserviceerror_.nixserviceerror.md#message)*

*Defined in [src/errors/DeserializationError.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/DeserializationError.ts#L12)*

Reason for the error.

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
