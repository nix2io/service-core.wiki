**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["errors/PluginNotFoundError"](../modules/_errors_pluginnotfounderror_.md) / PluginNotFoundError

# Class: PluginNotFoundError

Class for representing a plugin not found error.

## Hierarchy

* [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md)

  ↳ **PluginNotFoundError**

## Index

### Constructors

* [constructor](_errors_pluginnotfounderror_.pluginnotfounderror.md#constructor)

### Properties

* [message](_errors_pluginnotfounderror_.pluginnotfounderror.md#message)
* [name](_errors_pluginnotfounderror_.pluginnotfounderror.md#name)
* [plugin](_errors_pluginnotfounderror_.pluginnotfounderror.md#plugin)
* [stack](_errors_pluginnotfounderror_.pluginnotfounderror.md#stack)

## Constructors

### constructor

\+ **new PluginNotFoundError**(`plugin`: string): [PluginNotFoundError](_errors_pluginnotfounderror_.pluginnotfounderror.md)

*Overrides [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[constructor](_errors_nixserviceerror_.nixserviceerror.md#constructor)*

*Defined in [src/errors/PluginNotFoundError.ts:7](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/PluginNotFoundError.ts#L7)*

Constructor for a file not found error.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`plugin` | string | The plugin that was not found.  |

**Returns:** [PluginNotFoundError](_errors_pluginnotfounderror_.pluginnotfounderror.md)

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

### plugin

•  **plugin**: string

*Defined in [src/errors/PluginNotFoundError.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/errors/PluginNotFoundError.ts#L12)*

The plugin that was not found.

___

### stack

• `Optional` **stack**: undefined \| string

*Inherited from [NixServiceError](_errors_nixserviceerror_.nixserviceerror.md).[stack](_errors_nixserviceerror_.nixserviceerror.md#stack)*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:975*
