**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/VersionManager"](../modules/_classes_versionmanager_.md) / VersionManager

# Class: VersionManager

Class for managing the service version.

## Hierarchy

* **VersionManager**

## Index

### Constructors

* [constructor](_classes_versionmanager_.versionmanager.md#constructor)

### Properties

* [info](_classes_versionmanager_.versionmanager.md#info)

### Accessors

* [version](_classes_versionmanager_.versionmanager.md#version)

### Methods

* [inc](_classes_versionmanager_.versionmanager.md#inc)
* [major](_classes_versionmanager_.versionmanager.md#major)
* [minor](_classes_versionmanager_.versionmanager.md#minor)
* [patch](_classes_versionmanager_.versionmanager.md#patch)
* [set](_classes_versionmanager_.versionmanager.md#set)

## Constructors

### constructor

\+ **new VersionManager**(`info`: [Info](_classes_info_.info.md)): [VersionManager](_classes_versionmanager_.versionmanager.md)

*Defined in [src/classes/VersionManager.ts:14](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L14)*

Constructor for the `VersionManager` class.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`info` | [Info](_classes_info_.info.md) | Info object for the service.  |

**Returns:** [VersionManager](_classes_versionmanager_.versionmanager.md)

## Properties

### info

• `Private` **info**: [Info](_classes_info_.info.md)

*Defined in [src/classes/VersionManager.ts:19](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L19)*

Info object for the service.

## Accessors

### version

• `Private`get **version**(): string

*Defined in [src/classes/VersionManager.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L28)*

Get the version from the info.

**`function`** version

**`memberof`** VersionManager

**Returns:** string

Version.

## Methods

### inc

▸ `Private`**inc**(`release`: \"patch\" \| \"minor\" \| \"major\"): string

*Defined in [src/classes/VersionManager.ts:45](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L45)*

Increment the version of the service by a release type.

**`function`** inc

**`memberof`** VersionManager

**`example`** 
// 'minor' upgrade
this.inc('minor'); // '1.0.2'
// 'major' upgrade
this.inc('major'); // '2.0.0'

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`release` | \"patch\" \| \"minor\" \| \"major\" | Semver upgrade type. |

**Returns:** string

The new version set.

___

### major

▸ **major**(): string

*Defined in [src/classes/VersionManager.ts:73](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L73)*

Major upgrade.

**`function`** patch

**`memberof`** VersionManager

**Returns:** string

New version.

___

### minor

▸ **minor**(): string

*Defined in [src/classes/VersionManager.ts:65](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L65)*

Minor upgrade.

**`function`** patch

**`memberof`** VersionManager

**Returns:** string

New version.

___

### patch

▸ **patch**(): string

*Defined in [src/classes/VersionManager.ts:57](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L57)*

Patch upgrade.

**`function`** patch

**`memberof`** VersionManager

**Returns:** string

New version.

___

### set

▸ **set**(`version`: string): string

*Defined in [src/classes/VersionManager.ts:82](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/VersionManager.ts#L82)*

Set the version to a specific version.

**`function`** set

**`memberof`** VersionManager

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`version` | string | New version. |

**Returns:** string

New version.
