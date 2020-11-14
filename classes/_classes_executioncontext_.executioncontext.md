**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/ExecutionContext"](../modules/_classes_executioncontext_.md) / ExecutionContext

# Class: ExecutionContext

Class for representing an execution context.

This means where the service file is located, and which user is executing the code.

## Hierarchy

* **ExecutionContext**

## Index

### Constructors

* [constructor](_classes_executioncontext_.executioncontext.md#constructor)

### Properties

* [serviceFilePath](_classes_executioncontext_.executioncontext.md#servicefilepath)
* [user](_classes_executioncontext_.executioncontext.md#user)

## Constructors

### constructor

\+ **new ExecutionContext**(`serviceFilePath`: string, `user`: [User](_classes_user_.user.md)): [ExecutionContext](_classes_executioncontext_.executioncontext.md)

*Defined in [src/classes/ExecutionContext.ts:9](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ExecutionContext.ts#L9)*

Constructor for the execution context.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`serviceFilePath` | string | Path to the service file. |
`user` | [User](_classes_user_.user.md) | The user executing the code, can be a bot.  |

**Returns:** [ExecutionContext](_classes_executioncontext_.executioncontext.md)

## Properties

### serviceFilePath

•  **serviceFilePath**: string

*Defined in [src/classes/ExecutionContext.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ExecutionContext.ts#L15)*

Path to the service file.

___

### user

•  **user**: [User](_classes_user_.user.md)

*Defined in [src/classes/ExecutionContext.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ExecutionContext.ts#L15)*

The user executing the code, can be a bot.
