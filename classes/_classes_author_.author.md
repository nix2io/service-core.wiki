**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/Author"](../modules/_classes_author_.md) / Author

# Class: Author

Class to represent the a service Author.

## Hierarchy

* **Author**

## Index

### Constructors

* [constructor](_classes_author_.author.md#constructor)

### Properties

* [alert](_classes_author_.author.md#alert)
* [alertRule](_classes_author_.author.md#alertrule)
* [email](_classes_author_.author.md#email)
* [flags](_classes_author_.author.md#flags)
* [inherited\_flags](_classes_author_.author.md#inherited_flags)
* [name](_classes_author_.author.md#name)
* [publicEmail](_classes_author_.author.md#publicemail)
* [url](_classes_author_.author.md#url)

### Methods

* [serialize](_classes_author_.author.md#serialize)
* [updateFlags](_classes_author_.author.md#updateflags)
* [deserialize](_classes_author_.author.md#deserialize)

## Constructors

### constructor

\+ **new Author**(`email`: string, `name`: string \| null, `publicEmail`: string \| null, `url`: string \| null, `alert`: string, `flags`: Set\<string>): [Author](_classes_author_.author.md)

*Defined in [src/classes/Author.ts:22](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L22)*

Constructor for Author.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`email` | string | Email of the author (used as an identifier). |
`name` | string \| null | Full name of the author. |
`publicEmail` | string \| null | Email to display for public use. |
`url` | string \| null | URL of the author. |
`alert` | string | String for alert options. |
`flags` | Set\<string> | Set of flags for the author.  |

**Returns:** [Author](_classes_author_.author.md)

## Properties

### alert

•  **alert**: string

*Defined in [src/classes/Author.ts:38](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L38)*

String for alert options.

___

### alertRule

•  **alertRule**: [AlertRule](_parsers_alert_classes_alertrule_.alertrule.md)

*Defined in [src/classes/Author.ts:22](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L22)*

___

### email

•  **email**: string

*Defined in [src/classes/Author.ts:34](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L34)*

Email of the author (used as an identifier).

___

### flags

•  **flags**: Set\<string>

*Defined in [src/classes/Author.ts:39](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L39)*

Set of flags for the author.

___

### inherited\_flags

•  **inherited\_flags**: Set\<string>

*Defined in [src/classes/Author.ts:21](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L21)*

___

### name

•  **name**: string \| null

*Defined in [src/classes/Author.ts:35](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L35)*

Full name of the author.

___

### publicEmail

•  **publicEmail**: string \| null

*Defined in [src/classes/Author.ts:36](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L36)*

Email to display for public use.

___

### url

•  **url**: string \| null

*Defined in [src/classes/Author.ts:37](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L37)*

URL of the author.

## Methods

### serialize

▸ **serialize**(): [AuthorType](../interfaces/_types_authortype_.authortype.md)

*Defined in [src/classes/Author.ts:92](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L92)*

Serialize an Author instance into an object.

**`function`** serialize

**`memberof`** Author

**Returns:** [AuthorType](../interfaces/_types_authortype_.authortype.md)

Javascript object.

___

### updateFlags

▸ `Private`**updateFlags**(): void

*Defined in [src/classes/Author.ts:110](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L110)*

Convert the given flags into flags that include all the inherited flags.

**`function`** updateFlags

**`memberof`** Author

**Returns:** void

___

### deserialize

▸ `Static`**deserialize**(`data`: [AuthorType](../interfaces/_types_authortype_.authortype.md)): [Author](_classes_author_.author.md)

*Defined in [src/classes/Author.ts:54](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Author.ts#L54)*

Deserialize an object into an `Author` instance.

**`function`** deserialize

**`static`** 

**`memberof`** Author

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`data` | [AuthorType](../interfaces/_types_authortype_.authortype.md) | Javascript object of the Author. |

**Returns:** [Author](_classes_author_.author.md)

`Author` instance.
