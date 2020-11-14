**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["parsers/relationship/classes/CommandContext"](../modules/_parsers_relationship_classes_commandcontext_.md) / LinkedSchemas

# Class: LinkedSchemas

Class for representing a linked Schema.

## Hierarchy

* **LinkedSchemas**

## Index

### Properties

* [schemas](_parsers_relationship_classes_commandcontext_.linkedschemas.md#schemas)

### Methods

* [add](_parsers_relationship_classes_commandcontext_.linkedschemas.md#add)
* [getParents](_parsers_relationship_classes_commandcontext_.linkedschemas.md#getparents)
* [hasParents](_parsers_relationship_classes_commandcontext_.linkedschemas.md#hasparents)

## Properties

### schemas

•  **schemas**: { [key:string]: Set\<string>;  }

*Defined in [src/parsers/relationship/classes/CommandContext.ts:13](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/CommandContext.ts#L13)*

## Methods

### add

▸ **add**(`schema`: string, `parent`: string): void

*Defined in [src/parsers/relationship/classes/CommandContext.ts:23](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/CommandContext.ts#L23)*

Add a schema and its parent to the schemas.

**`function`** add

**`memberof`** LinkedSchemas

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`schema` | string | Schema name. |
`parent` | string | Parent name. |

**Returns:** void

___

### getParents

▸ **getParents**(`identifier`: string): Set\<string>

*Defined in [src/parsers/relationship/classes/CommandContext.ts:44](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/CommandContext.ts#L44)*

Return the parents for a schema.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Schema identifier. |

**Returns:** Set\<string>

Set of parents.

___

### hasParents

▸ **hasParents**(`identifier`: string): boolean

*Defined in [src/parsers/relationship/classes/CommandContext.ts:35](https://github.com/nix2io/service-core/blob/6e58c26/src/parsers/relationship/classes/CommandContext.ts#L35)*

Test if the schema has a parent.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Identifier of the parent. |

**Returns:** boolean

`true` if the schema has the parent, `false` if not.
