**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/Service"](../modules/_classes_service_.md) / Service

# Class: Service

Abstract class to represent a service.

**`abstract`** 

## Hierarchy

* **Service**

## Index

### Constructors

* [constructor](_classes_service_.service.md#constructor)

### Properties

* [context](_classes_service_.service.md#context)
* [environmentManager](_classes_service_.service.md#environmentmanager)
* [info](_classes_service_.service.md#info)
* [schemas](_classes_service_.service.md#schemas)
* [selectedEnvironmentName](_classes_service_.service.md#selectedenvironmentname)
* [type](_classes_service_.service.md#type)
* [DIRNAME](_classes_service_.service.md#dirname)
* [NAME](_classes_service_.service.md#name)

### Accessors

* [serviceDirectory](_classes_service_.service.md#servicedirectory)

### Methods

* [addSchema](_classes_service_.service.md#addschema)
* [createGitIgnore](_classes_service_.service.md#creategitignore)
* [createIgnoreFiles](_classes_service_.service.md#createignorefiles)
* [createREADME](_classes_service_.service.md#createreadme)
* [getSchema](_classes_service_.service.md#getschema)
* [makeFileHeaderLines](_classes_service_.service.md#makefileheaderlines)
* [makeIgnoreComponents](_classes_service_.service.md#makeignorecomponents)
* [makeREADMELines](_classes_service_.service.md#makereadmelines)
* [postInit](_classes_service_.service.md#postinit)
* [postVersionBump](_classes_service_.service.md#postversionbump)
* [readTemplate](_classes_service_.service.md#readtemplate)
* [removeSchema](_classes_service_.service.md#removeschema)
* [serialize](_classes_service_.service.md#serialize)
* [write](_classes_service_.service.md#write)
* [deserialize](_classes_service_.service.md#deserialize)
* [makeInitialData](_classes_service_.service.md#makeinitialdata)
* [makeObject](_classes_service_.service.md#makeobject)

## Constructors

### constructor

\+ **new Service**(`context`: [ExecutionContext](_classes_executioncontext_.executioncontext.md), `info`: [Info](_classes_info_.info.md), `type`: string, `schemas`: [Schema](_classes_schema_.schema.md)[]): [Service](_classes_service_.service.md)

*Defined in [src/classes/Service.ts:37](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L37)*

Constructor for the `Service`.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`context` | [ExecutionContext](_classes_executioncontext_.executioncontext.md) | Context of the code execution. |
`info` | [Info](_classes_info_.info.md) | Info of the service. |
`type` | string | Type of service. |
`schemas` | [Schema](_classes_schema_.schema.md)[] | List of service schemas.  |

**Returns:** [Service](_classes_service_.service.md)

## Properties

### context

• `Protected` **context**: [ExecutionContext](_classes_executioncontext_.executioncontext.md)

*Defined in [src/classes/Service.ts:47](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L47)*

Context of the code execution.

___

### environmentManager

•  **environmentManager**: [EnvironmentManager](../modules/_classes_index_.md#environmentmanager)

*Defined in [src/classes/Service.ts:37](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L37)*

___

### info

•  **info**: [Info](_classes_info_.info.md)

*Defined in [src/classes/Service.ts:48](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L48)*

Info of the service.

___

### schemas

•  **schemas**: [Schema](_classes_schema_.schema.md)[]

*Defined in [src/classes/Service.ts:50](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L50)*

List of service schemas.

___

### selectedEnvironmentName

•  **selectedEnvironmentName**: string

*Defined in [src/classes/Service.ts:36](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L36)*

___

### type

•  **type**: string

*Defined in [src/classes/Service.ts:49](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L49)*

Type of service.

___

### DIRNAME

▪ `Static` **DIRNAME**: string = \_\_dirname

*Defined in [src/classes/Service.ts:35](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L35)*

___

### NAME

▪ `Static` **NAME**: string

*Defined in [src/classes/Service.ts:34](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L34)*

## Accessors

### serviceDirectory

• `Protected`get **serviceDirectory**(): string

*Defined in [src/classes/Service.ts:62](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L62)*

Returns the service directory.

**`memberof`** Service

**Returns:** string

Path to the directory.

## Methods

### addSchema

▸ **addSchema**(`schema`: [Schema](_classes_schema_.schema.md)): [Schema](_classes_schema_.schema.md)

*Defined in [src/classes/Service.ts:188](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L188)*

Adds a `Schema` based off a `Schema` object.

**`function`** addSchema

**`memberof`** Service

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`schema` | [Schema](_classes_schema_.schema.md) | `Schema` to add. |

**Returns:** [Schema](_classes_schema_.schema.md)

The given `Schema`.

___

### createGitIgnore

▸ **createGitIgnore**(): Promise\<void>

*Defined in [src/classes/Service.ts:294](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L294)*

Create the .gitignore file.

**`function`** createGitIgnore

**`memberof`** Service

**Returns:** Promise\<void>

___

### createIgnoreFiles

▸ **createIgnoreFiles**(): void

*Defined in [src/classes/Service.ts:317](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L317)*

Creates ignore files.

**`function`** createIgnoreFiles

**`memberof`** Service

**Returns:** void

___

### createREADME

▸ **createREADME**(): void

*Defined in [src/classes/Service.ts:248](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L248)*

Create the README.md file.

**`function`** createREADME

**`memberof`** Service

**Returns:** void

___

### getSchema

▸ **getSchema**(`identifier`: string): [Schema](_classes_schema_.schema.md) \| null

*Defined in [src/classes/Service.ts:175](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L175)*

Get a schema based on the `identifier`.

**`function`** getSchema

**`memberof`** Service

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Identifier of the `Schema` to get. |

**Returns:** [Schema](_classes_schema_.schema.md) \| null

`Schema` to return.

___

### makeFileHeaderLines

▸ **makeFileHeaderLines**(`fileName`: string): string[]

*Defined in [src/classes/Service.ts:263](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L263)*

Makes the lines for file headers.

**`function`** getFileHeaderLines

**`memberof`** Service

**`example`** 
// Example: returns file header for main.py
serviceContext.getFileHeaderLines('main.py') // ['File: main.py', ...]

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`fileName` | string | Name of the file. |

**Returns:** string[]

Lines for file headers.

___

### makeIgnoreComponents

▸ **makeIgnoreComponents**(): string[]

*Defined in [src/classes/Service.ts:284](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L284)*

Make the ingore components to get sent to the ignore generation service.

**`function`** makeIgnoreComponents

**`memberof`** Service

**Returns:** string[]

Ignore components.

___

### makeREADMELines

▸ **makeREADMELines**(): string[]

*Defined in [src/classes/Service.ts:235](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L235)*

Make the lines for the README file.

**`function`** getREADMELines

**`memberof`** Service

**Returns:** string[]

Array of lines for the README.

___

### postInit

▸ **postInit**(): void

*Defined in [src/classes/Service.ts:327](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L327)*

Event listener for after an initialization.

**`function`** postInit

**`memberof`** Service

**Returns:** void

___

### postVersionBump

▸ **postVersionBump**(): void

*Defined in [src/classes/Service.ts:338](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L338)*

Event listener for after a version bump.

**`function`** postVersionBump

**`memberof`** Service

**Returns:** void

___

### readTemplate

▸ **readTemplate**(`scope`: string, `fileName`: string): string

*Defined in [src/classes/Service.ts:220](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L220)*

Read the contents of the template file.

**`function`** readTemplate

**`memberof`** Service

**`example`** 
// Returns the file content for main.py
serviceContext.getTemplate('ServiceType', 'main.py') // app.run('0.0.0.0', port=80)

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`scope` | string | Scope of the service. |
`fileName` | string | Template name. |

**Returns:** string

Template contents.

___

### removeSchema

▸ **removeSchema**(`identifier`: string): boolean

*Defined in [src/classes/Service.ts:202](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L202)*

Removes a `Schema` from it's `identifier`.

**`function`** removeSchema

**`memberof`** Service

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | `identifier` of the `Schema` to remove. |

**Returns:** boolean

`true` if the `Schema` was removed.

___

### serialize

▸ **serialize**(): [ServiceType](../interfaces/_types_servicetype_.servicetype.md)

*Defined in [src/classes/Service.ts:146](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L146)*

Serialize a Service instance into an object.

**`function`** serialize

**`memberof`** Service

**Returns:** [ServiceType](../interfaces/_types_servicetype_.servicetype.md)

Javascript object.

___

### write

▸ **write**(): boolean

*Defined in [src/classes/Service.ts:160](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L160)*

Writes the current Service from memory to disk.

**`function`** write

**`memberof`** Service

**Returns:** boolean

`true` if successfull.

___

### deserialize

▸ `Static`**deserialize**(`_`: [ExecutionContext](_classes_executioncontext_.executioncontext.md), `__`: [ServiceType](../interfaces/_types_servicetype_.servicetype.md)): [Service](_classes_service_.service.md)

*Defined in [src/classes/Service.ts:136](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L136)*

Deserialize an object into an `Service` instance.

**`function`** deserialize

**`static`** 

**`abstract`** 

**`memberof`** Service

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`_` | [ExecutionContext](_classes_executioncontext_.executioncontext.md) | Use: `executionContext`: Path to the service.yaml. |
`__` | [ServiceType](../interfaces/_types_servicetype_.servicetype.md) | Use: `data`: Javascript object of the `Info`. |

**Returns:** [Service](_classes_service_.service.md)

Service context object.

___

### makeInitialData

▸ `Static`**makeInitialData**(`identifier`: string, `user`: [User](_classes_user_.user.md) \| null): [InitializeServiceDataType](../interfaces/_types_initializeservicedatatype_.initializeservicedatatype.md)

*Defined in [src/classes/Service.ts:72](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L72)*

Return the inital data for the base Service Context.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Service identifier. |
`user` | [User](_classes_user_.user.md) \| null | User using the service. |

**Returns:** [InitializeServiceDataType](../interfaces/_types_initializeservicedatatype_.initializeservicedatatype.md)

Initialize data.

___

### makeObject

▸ `Static`**makeObject**(`data`: [InitializeServiceDataType](../interfaces/_types_initializeservicedatatype_.initializeservicedatatype.md), `user`: [User](_classes_user_.user.md) \| null): [ServiceType](../interfaces/_types_servicetype_.servicetype.md)

*Defined in [src/classes/Service.ts:93](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Service.ts#L93)*

Make a `Service` object.

**`static`** 

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`data` | [InitializeServiceDataType](../interfaces/_types_initializeservicedatatype_.initializeservicedatatype.md) | Data for the `Service` object. |
`user` | [User](_classes_user_.user.md) \| null | User instance. |

**Returns:** [ServiceType](../interfaces/_types_servicetype_.servicetype.md)

New `Service` object.
