**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/Field"](../modules/_classes_field_.md) / Field

# Class: Field

Class to represent the a schema Field.

## Hierarchy

* **Field**

## Index

### Constructors

* [constructor](_classes_field_.field.md#constructor)

### Properties

* [defaultValue](_classes_field_.field.md#defaultvalue)
* [description](_classes_field_.field.md#description)
* [flags](_classes_field_.field.md#flags)
* [label](_classes_field_.field.md#label)
* [name](_classes_field_.field.md#name)
* [required](_classes_field_.field.md#required)
* [type](_classes_field_.field.md#type)

### Methods

* [serialize](_classes_field_.field.md#serialize)
* [deserialize](_classes_field_.field.md#deserialize)

## Constructors

### constructor

\+ **new Field**(`name`: string, `label`: string \| null, `description`: string \| null, `type`: string, `required`: boolean, `defaultValue`: unknown, `flags`: Set\<string>): [Field](_classes_field_.field.md)

*Defined in [src/classes/Field.ts:15](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L15)*

Constructor for the Field class.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | Field name. |
`label` | string \| null | Field label (human format). |
`description` | string \| null | Field description. |
`type` | string | Datatype of the field. |
`required` | boolean | `true` if the field is required. |
`defaultValue` | unknown | Default value of the field. |
`flags` | Set\<string> | Field flags.  |

**Returns:** [Field](_classes_field_.field.md)

## Properties

### defaultValue

•  **defaultValue**: unknown

*Defined in [src/classes/Field.ts:32](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L32)*

Default value of the field.

___

### description

•  **description**: string \| null

*Defined in [src/classes/Field.ts:29](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L29)*

Field description.

___

### flags

•  **flags**: Set\<string>

*Defined in [src/classes/Field.ts:33](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L33)*

Field flags.

___

### label

•  **label**: string \| null

*Defined in [src/classes/Field.ts:28](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L28)*

Field label (human format).

___

### name

•  **name**: string

*Defined in [src/classes/Field.ts:27](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L27)*

Field name.

___

### required

•  **required**: boolean

*Defined in [src/classes/Field.ts:31](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L31)*

`true` if the field is required.

___

### type

•  **type**: string

*Defined in [src/classes/Field.ts:30](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L30)*

Datatype of the field.

## Methods

### serialize

▸ **serialize**(): [FieldType](../interfaces/_types_fieldtype_.fieldtype.md)

*Defined in [src/classes/Field.ts:92](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L92)*

Serialize an Field instance into an object.

**`function`** serialize

**`memberof`** Field

**Returns:** [FieldType](../interfaces/_types_fieldtype_.fieldtype.md)

Javascript object.

___

### deserialize

▸ `Static`**deserialize**(`name`: string, `data`: [FieldType](../interfaces/_types_fieldtype_.fieldtype.md)): [Field](_classes_field_.field.md)

*Defined in [src/classes/Field.ts:45](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Field.ts#L45)*

Deserialize an object into an `Field` instance.

**`function`** deserialize

**`static`** 

**`memberof`** Field

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | Name of the field. |
`data` | [FieldType](../interfaces/_types_fieldtype_.fieldtype.md) | Javascript object of the Field. |

**Returns:** [Field](_classes_field_.field.md)

`Field` instance.
