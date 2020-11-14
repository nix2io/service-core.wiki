**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/ImplementationError"](../modules/_errors_implementationerror_.md) / ImplementationError

# Class: ImplementationError

Class for representing an implementation error.

## Hierarchy

* [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

  ↳ **ImplementationError**

## Index

### Constructors

* [constructor](_errors_implementationerror_.implementationerror.md#constructor)

### Properties

* [message](_errors_implementationerror_.implementationerror.md#message)
* [method](_errors_implementationerror_.implementationerror.md#method)
* [name](_errors_implementationerror_.implementationerror.md#name)
* [stack](_errors_implementationerror_.implementationerror.md#stack)

## Constructors

### constructor

\+ **new ImplementationError**(`method`: string): [ImplementationError](_errors_implementationerror_.implementationerror.md)

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)*

*Defined in [src/errors/ImplementationError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/ImplementationError.ts#L7)*

Constructor for a value error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`method` | string | Method not implemented.  |

**Returns:** [ImplementationError](_errors_implementationerror_.implementationerror.md)

## Properties

### message

•  **message**: string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[message](_errors_nixserviceerror_.nixserviceerror.md#message)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:974*

___

### method

•  **method**: string

*Defined in [src/errors/ImplementationError.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/ImplementationError.ts#L12)*

Method not implemented.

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
