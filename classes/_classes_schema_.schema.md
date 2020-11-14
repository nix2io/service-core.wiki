**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/Schema"](../modules/_classes_schema_.md) / Schema

# Class: Schema

Class to represent the a service Schema.

## Hierarchy

* **Schema**

## Index

### Constructors

* [constructor](_classes_schema_.schema.md#constructor)

### Properties

* [\_fields](_classes_schema_.schema.md#_fields)
* [description](_classes_schema_.schema.md#description)
* [id](_classes_schema_.schema.md#id)
* [identifier](_classes_schema_.schema.md#identifier)
* [label](_classes_schema_.schema.md#label)
* [pluralName](_classes_schema_.schema.md#pluralname)

### Accessors

* [fields](_classes_schema_.schema.md#fields)
* [pascalCase](_classes_schema_.schema.md#pascalcase)

### Methods

* [serialize](_classes_schema_.schema.md#serialize)
* [deserialize](_classes_schema_.schema.md#deserialize)

## Constructors

### constructor

\+ **new Schema**(`identifier`: string, `label`: string, `description`: string \| null, `pluralName`: string, `_fields`: { [id:string]: [Field](_classes_field_.field.md);  }): [Schema](_classes_schema_.schema.md)

*Defined in [src/classes/Schema.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L17)*

Constructor for a `Schema`.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Schema identifier (see docs for format). |
`label` | string | Label of the schema. |
`description` | string \| null | Description of the schema. |
`pluralName` | string | Plural name of the schema. |
`_fields` | { [id:string]: [Field](_classes_field_.field.md);  } | Object of the fields.  |

**Returns:** [Schema](_classes_schema_.schema.md)

## Properties

### \_fields

•  **\_fields**: { [id:string]: [Field](_classes_field_.field.md);  }

*Defined in [src/classes/Schema.ts:32](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L32)*

Object of the fields.

___

### description

•  **description**: string \| null

*Defined in [src/classes/Schema.ts:30](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L30)*

Description of the schema.

___

### id

• `Private` **id**: [Field](_classes_field_.field.md)

*Defined in [src/classes/Schema.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L17)*

___

### identifier

•  **identifier**: string

*Defined in [src/classes/Schema.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L28)*

Schema identifier (see docs for format).

___

### label

•  **label**: string

*Defined in [src/classes/Schema.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L29)*

Label of the schema.

___

### pluralName

•  **pluralName**: string

*Defined in [src/classes/Schema.ts:31](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L31)*

Plural name of the schema.

## Accessors

### fields

• get **fields**(): object

*Defined in [src/classes/Schema.ts:116](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L116)*

Get all fields including the identifier.

**`function`** fields

**`memberof`** Schema

**Returns:** object

Object of all fields.

___

### pascalCase

• get **pascalCase**(): string

*Defined in [src/classes/Schema.ts:131](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L131)*

Returns the name of the schema in PascaleCase.

**`function`** pascalCase

**`memberof`** Schema

**Returns:** string

Formatted schema name.

## Methods

### serialize

▸ **serialize**(): [SchemaType](../interfaces/_types_schematype_.schematype.md)

*Defined in [src/classes/Schema.ts:94](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L94)*

Serialize an Schema instance into an object.

**`function`** serialize

**`memberof`** Schema

**Returns:** [SchemaType](../interfaces/_types_schematype_.schematype.md)

Javascript object.

___

### deserialize

▸ `Static`**deserialize**(`data`: [SchemaType](../interfaces/_types_schematype_.schematype.md)): [Schema](_classes_schema_.schema.md)

*Defined in [src/classes/Schema.ts:53](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Schema.ts#L53)*

Deserialize an object into an `Schema` instance.

**`function`** deserialize

**`static`** 

**`memberof`** Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`data` | [SchemaType](../interfaces/_types_schematype_.schematype.md) | Javascript object of the Schema. |

**Returns:** [Schema](_classes_schema_.schema.md)

`Schema` instance.
