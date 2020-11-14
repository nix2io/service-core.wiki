**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / "util"

# Module: "util"

## Index

### Variables

* [breakPattern](_util_.md#breakpattern)
* [breakReplacement](_util_.md#breakreplacement)
* [flags](_util_.md#flags)
* [groupPattern](_util_.md#grouppattern)
* [groupReplacement](_util_.md#groupreplacement)
* [h](_util_.md#h)
* [returnPattern](_util_.md#returnpattern)
* [returnReplacement](_util_.md#returnreplacement)

### Functions

* [editDotEnv](_util_.md#editdotenv)
* [titleCase](_util_.md#titlecase)

## Variables

### breakPattern

• `Const` **breakPattern**: RegExp = /\n/g

*Defined in [src/util.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L10)*

___

### breakReplacement

• `Const` **breakReplacement**: \"\n\" = "\n"

*Defined in [src/util.ts:11](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L11)*

___

### flags

• `Const` **flags**: \"gm\" = "gm"

*Defined in [src/util.ts:12](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L12)*

___

### groupPattern

• `Const` **groupPattern**: RegExp = /\$/g

*Defined in [src/util.ts:13](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L13)*

___

### groupReplacement

• `Const` **groupReplacement**: \"$$$\" = "$$$"

*Defined in [src/util.ts:14](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L14)*

___

### h

• `Const` **h**: \"[^\S\r\n]\" = "[^\S\r\n]"

*Defined in [src/util.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L15)*

___

### returnPattern

• `Const` **returnPattern**: RegExp = /\r/g

*Defined in [src/util.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L16)*

___

### returnReplacement

• `Const` **returnReplacement**: \"\r\" = "\r"

*Defined in [src/util.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L17)*

## Functions

### editDotEnv

▸ `Const`**editDotEnv**(`environmentContent`: string, `changes`: Record\<string, string>): string

*Defined in [src/util.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L28)*

Edit a .env file.
This code was taken from https://github.com/stevenvachon/edit-dotenv
and converted to Typescript by myself.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`environmentContent` | string | Content of the .env file. |
`changes` | Record\<string, string> | An object of changes to the file. |

**Returns:** string

New .env file.

___

### titleCase

▸ `Const`**titleCase**(`str`: string): string

*Defined in [src/util.ts:5](https://github.com/nix2io/service-core/blob/6e58c26/src/util.ts#L5)*

#### Parameters:

Name | Type |
------ | ------ |
`str` | string |

**Returns:** string
