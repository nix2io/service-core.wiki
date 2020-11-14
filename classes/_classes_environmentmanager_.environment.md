**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/EnvironmentManager"](../modules/_classes_environmentmanager_.md) / Environment

# Class: Environment

Class for managing service environments.

## Hierarchy

* **Environment**

## Index

### Constructors

* [constructor](_classes_environmentmanager_.environment.md#constructor)

### Properties

* [service](_classes_environmentmanager_.environment.md#service)

### Accessors

* [path](_classes_environmentmanager_.environment.md#path)

### Methods

* [create](_classes_environmentmanager_.environment.md#create)
* [createDotEnv](_classes_environmentmanager_.environment.md#createdotenv)
* [get](_classes_environmentmanager_.environment.md#get)
* [read](_classes_environmentmanager_.environment.md#read)
* [set](_classes_environmentmanager_.environment.md#set)
* [write](_classes_environmentmanager_.environment.md#write)

## Constructors

### constructor

\+ **new Environment**(`service`: [Service](_classes_service_.service.md)): [Environment](_classes_environmentmanager_.environment.md)

*Defined in [src/classes/EnvironmentManager.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L12)*

Constructor for Environment.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`service` | [Service](_classes_service_.service.md) | Service instance.  |

**Returns:** [Environment](_classes_environmentmanager_.environment.md)

## Properties

### service

• `Private` **service**: [Service](_classes_service_.service.md)

*Defined in [src/classes/EnvironmentManager.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L17)*

Service instance.

## Accessors

### path

• get **path**(): string

*Defined in [src/classes/EnvironmentManager.ts:25](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L25)*

Getter for the selected environment file path.

**`function`** path

**`memberof`** Environment

**Returns:** string

Path to the environment specific .env file.

## Methods

### create

▸ `Private`**create**(): void

*Defined in [src/classes/EnvironmentManager.ts:39](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L39)*

Creates a new environment .env file.

**`function`** create

**`memberof`** Environment

**Returns:** void

___

### createDotEnv

▸ **createDotEnv**(): void

*Defined in [src/classes/EnvironmentManager.ts:99](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L99)*

Create the `.env` file from the selected environment file.

**`function`** createDotEnv

**`memberof`** Environment

**Returns:** void

___

### get

▸ **get**(`name`: string): string \| null

*Defined in [src/classes/EnvironmentManager.ts:89](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L89)*

Gets an environment variable value.

**`function`** get

**`memberof`** Environment

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | Name of the environment variable. |

**Returns:** string \| null

Value of the env var or null if it doesn't exist.

___

### read

▸ `Private`**read**(): string

*Defined in [src/classes/EnvironmentManager.ts:64](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L64)*

Reads the environment .env file.

**`function`** read

**`memberof`** Environment

**Returns:** string

Content of the .env file.

___

### set

▸ **set**(`name`: string, `value`: string): void

*Defined in [src/classes/EnvironmentManager.ts:77](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L77)*

Sets an environment variable.

**`function`** set

**`memberof`** Environment

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | Name of the environment variable. |
`value` | string | Value of the environment variable. |

**Returns:** void

___

### write

▸ `Private`**write**(`content`: string): void

*Defined in [src/classes/EnvironmentManager.ts:52](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/EnvironmentManager.ts#L52)*

Writes content to the environment .env file.

**`function`** write

**`memberof`** Environment

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`content` | string | Content to write to the environment file. |

**Returns:** void
