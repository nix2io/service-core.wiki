**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/ServiceCore"](../modules/_classes_servicecore_.md) / ServiceCore

# Class: ServiceCore

Class for represent a service core.

## Hierarchy

* **ServiceCore**

## Index

### Constructors

* [constructor](_classes_servicecore_.servicecore.md#constructor)

### Properties

* [config](_classes_servicecore_.servicecore.md#config)
* [plugins](_classes_servicecore_.servicecore.md#plugins)
* [serviceTypes](_classes_servicecore_.servicecore.md#servicetypes)

### Methods

* [deserializeServiceObject](_classes_servicecore_.servicecore.md#deserializeserviceobject)
* [getService](_classes_servicecore_.servicecore.md#getservice)
* [getServiceClassFromType](_classes_servicecore_.servicecore.md#getserviceclassfromtype)
* [refreshPlugins](_classes_servicecore_.servicecore.md#refreshplugins)
* [refreshServiceTypes](_classes_servicecore_.servicecore.md#refreshservicetypes)

## Constructors

### constructor

\+ **new ServiceCore**(`config`: [ConfigType](../interfaces/_types_configtype_.configtype.md)): [ServiceCore](_classes_servicecore_.servicecore.md)

*Defined in [src/classes/ServiceCore.ts:30](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L30)*

Constructor for the service core.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`config` | [ConfigType](../interfaces/_types_configtype_.configtype.md) | Service core configuration.  |

**Returns:** [ServiceCore](_classes_servicecore_.servicecore.md)

## Properties

### config

•  **config**: [ConfigType](../interfaces/_types_configtype_.configtype.md)

*Defined in [src/classes/ServiceCore.ts:36](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L36)*

Service core configuration.

___

### plugins

•  **plugins**: *typeof* ServicePlugin[] = []

*Defined in [src/classes/ServiceCore.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L29)*

___

### serviceTypes

•  **serviceTypes**: *typeof* Service[] = []

*Defined in [src/classes/ServiceCore.ts:30](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L30)*

## Methods

### deserializeServiceObject

▸ **deserializeServiceObject**(`executionContext`: [ExecutionContext](_classes_executioncontext_.executioncontext.md), `serviceObject`: [ServiceType](../interfaces/_types_servicetype_.servicetype.md)): [Service](_classes_service_.service.md)

*Defined in [src/classes/ServiceCore.ts:100](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L100)*

Parse a Javascript object to return a `Service` instance.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`executionContext` | [ExecutionContext](_classes_executioncontext_.executioncontext.md) | Execution context. |
`serviceObject` | [ServiceType](../interfaces/_types_servicetype_.servicetype.md) | Javascript object of the service object. |

**Returns:** [Service](_classes_service_.service.md)

New `Service` instance.

___

### getService

▸ **getService**(`executionContext`: [ExecutionContext](_classes_executioncontext_.executioncontext.md)): [Service](_classes_service_.service.md) \| null

*Defined in [src/classes/ServiceCore.ts:117](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L117)*

Return the service object in the users current directory.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`executionContext` | [ExecutionContext](_classes_executioncontext_.executioncontext.md) | Execution context. |

**Returns:** [Service](_classes_service_.service.md) \| null

New `Service` instance.

___

### getServiceClassFromType

▸ **getServiceClassFromType**(`type`: string): *typeof* Service \| null

*Defined in [src/classes/ServiceCore.ts:87](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L87)*

Returns the service class from its type.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`type` | string | Service type name. |

**Returns:** *typeof* Service \| null

The service class, or null if it doesn't exist.

___

### refreshPlugins

▸ `Private`**refreshPlugins**(): void

*Defined in [src/classes/ServiceCore.ts:48](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L48)*

Refresh the plugins from the plugin names in the config.

**`function`** refreshPlugins

**`memberof`** ServiceCore

**`throws`** {PluginNotFoundError}

**Returns:** void

___

### refreshServiceTypes

▸ `Private`**refreshServiceTypes**(): void

*Defined in [src/classes/ServiceCore.ts:75](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServiceCore.ts#L75)*

Refresh the service types.

**`function`** refreshServiceTypes

**`memberof`** ServiceCore

**Returns:** void
