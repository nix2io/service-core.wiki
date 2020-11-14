**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/ServicePlugin"](../modules/_classes_serviceplugin_.md) / ServicePlugin

# Class: ServicePlugin

Class to represent a plugin.

## Hierarchy

* **ServicePlugin**

## Index

### Properties

* [LABEL](_classes_serviceplugin_.serviceplugin.md#label)
* [NAME](_classes_serviceplugin_.serviceplugin.md#name)

### Methods

* [getMakeFiles](_classes_serviceplugin_.serviceplugin.md#getmakefiles)
* [getServices](_classes_serviceplugin_.serviceplugin.md#getservices)

## Properties

### LABEL

▪ `Static` **LABEL**: string = ""

*Defined in [src/classes/ServicePlugin.ts:9](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServicePlugin.ts#L9)*

___

### NAME

▪ `Static` **NAME**: string = ""

*Defined in [src/classes/ServicePlugin.ts:8](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServicePlugin.ts#L8)*

## Methods

### getMakeFiles

▸ `Static`**getMakeFiles**(): [MakeFileType](../modules/_types_index_.md#makefiletype)[]

*Defined in [src/classes/ServicePlugin.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServicePlugin.ts#L29)*

Return the files that can be created with the `make` command in the CLI.

**`function`** getMakeFiles

**`memberof`** ServicePlugin

**`static`** 

**Returns:** [MakeFileType](../modules/_types_index_.md#makefiletype)[]

List of make files.

___

### getServices

▸ `Static`**getServices**(): *typeof* Service[]

*Defined in [src/classes/ServicePlugin.ts:18](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/ServicePlugin.ts#L18)*

Return the services for the plugin.

**`function`** getServices

**`memberof`** ServicePlugin

**`static`** 

**Returns:** *typeof* Service[]

List of services.
