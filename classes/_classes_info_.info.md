**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / ["classes/Info"](../modules/_classes_info_.md) / Info

# Class: Info

Class to represent info for a service.

## Hierarchy

* **Info**

## Index

### Constructors

* [constructor](_classes_info_.info.md#constructor)

### Properties

* [authors](_classes_info_.info.md#authors)
* [createdTimestamp](_classes_info_.info.md#createdtimestamp)
* [description](_classes_info_.info.md#description)
* [identifier](_classes_info_.info.md#identifier)
* [label](_classes_info_.info.md#label)
* [license](_classes_info_.info.md#license)
* [modifiedTimestamp](_classes_info_.info.md#modifiedtimestamp)
* [service](_classes_info_.info.md#service)
* [termsOfServiceURL](_classes_info_.info.md#termsofserviceurl)
* [version](_classes_info_.info.md#version)
* [versionManager](_classes_info_.info.md#versionmanager)

### Accessors

* [created](_classes_info_.info.md#created)
* [modified](_classes_info_.info.md#modified)

### Methods

* [addAuthor](_classes_info_.info.md#addauthor)
* [createAndAddAuthor](_classes_info_.info.md#createandaddauthor)
* [getAuthor](_classes_info_.info.md#getauthor)
* [getAuthorsByFlags](_classes_info_.info.md#getauthorsbyflags)
* [getContributers](_classes_info_.info.md#getcontributers)
* [getDevs](_classes_info_.info.md#getdevs)
* [getLeadDevs](_classes_info_.info.md#getleaddevs)
* [removeAuthor](_classes_info_.info.md#removeauthor)
* [serialize](_classes_info_.info.md#serialize)
* [deserialize](_classes_info_.info.md#deserialize)

## Constructors

### constructor

\+ **new Info**(`identifier`: string, `label`: string \| null, `description`: string \| null, `version`: string, `authors`: [Author](_classes_author_.author.md)[], `createdTimestamp`: number, `modifiedTimestamp`: number, `license`: string \| null, `termsOfServiceURL`: string \| null): [Info](_classes_info_.info.md)

*Defined in [src/classes/Info.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L17)*

Constructor for Info.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`identifier` | string | Service identifier *see spec for format*. |
`label` | string \| null | Service label. |
`description` | string \| null | Description of the service. |
`version` | string | Semantic Version. |
`authors` | [Author](_classes_author_.author.md)[] | List of Authors. |
`createdTimestamp` | number | Timestamp of service creation. |
`modifiedTimestamp` | number | Timestamp of service last modified. |
`license` | string \| null | Valid SPDX license expression. |
`termsOfServiceURL` | string \| null | Url for terms of service.  |

**Returns:** [Info](_classes_info_.info.md)

## Properties

### authors

•  **authors**: [Author](_classes_author_.author.md)[]

*Defined in [src/classes/Info.ts:35](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L35)*

List of Authors.

___

### createdTimestamp

• `Private` **createdTimestamp**: number

*Defined in [src/classes/Info.ts:36](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L36)*

Timestamp of service creation.

___

### description

•  **description**: string \| null

*Defined in [src/classes/Info.ts:33](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L33)*

Description of the service.

___

### identifier

•  **identifier**: string

*Defined in [src/classes/Info.ts:31](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L31)*

Service identifier *see spec for format*.

___

### label

•  **label**: string \| null

*Defined in [src/classes/Info.ts:32](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L32)*

Service label.

___

### license

•  **license**: string \| null

*Defined in [src/classes/Info.ts:38](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L38)*

Valid SPDX license expression.

___

### modifiedTimestamp

• `Private` **modifiedTimestamp**: number

*Defined in [src/classes/Info.ts:37](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L37)*

Timestamp of service last modified.

___

### service

•  **service**: [Service](_classes_service_.service.md) \| null = null

*Defined in [src/classes/Info.ts:17](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L17)*

___

### termsOfServiceURL

•  **termsOfServiceURL**: string \| null

*Defined in [src/classes/Info.ts:39](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L39)*

Url for terms of service.

___

### version

•  **version**: string

*Defined in [src/classes/Info.ts:34](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L34)*

Semantic Version.

___

### versionManager

•  **versionManager**: [VersionManager](_classes_versionmanager_.versionmanager.md)

*Defined in [src/classes/Info.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L16)*

## Accessors

### created

• get **created**(): Date

*Defined in [src/classes/Info.ts:49](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L49)*

Date object from the created timestamp.

**`memberof`** Info

**Returns:** Date

Date object.

___

### modified

• get **modified**(): Date

*Defined in [src/classes/Info.ts:58](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L58)*

Date object from the modified timestamp.

**`memberof`** Info

**Returns:** Date

Date object.

## Methods

### addAuthor

▸ **addAuthor**(`author`: [Author](_classes_author_.author.md)): [Author](_classes_author_.author.md)

*Defined in [src/classes/Info.ts:233](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L233)*

Add an author to the service info.

**`function`** addAuthor

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`author` | [Author](_classes_author_.author.md) | Author object to be added. |

**Returns:** [Author](_classes_author_.author.md)

Same author given.

___

### createAndAddAuthor

▸ **createAndAddAuthor**(`email`: string, `name`: string \| null, `publicEmail`: string \| null, `url`: string \| null, `alert`: string, `flags`: Set\<string>): [Author](_classes_author_.author.md)

*Defined in [src/classes/Info.ts:213](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L213)*

Create and add an author to the service info.

**`function`** createAndAddAuthor

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`email` | string | Email of the author (used as an identifier). |
`name` | string \| null | Full name of the author. |
`publicEmail` | string \| null | Email to display for public use. |
`url` | string \| null | URL of the author. |
`alert` | string | String for alert options. |
`flags` | Set\<string> | Set of flags for the author. |

**Returns:** [Author](_classes_author_.author.md)

Created author.

___

### getAuthor

▸ **getAuthor**(`email`: string): [Author](_classes_author_.author.md) \| null

*Defined in [src/classes/Info.ts:195](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L195)*

Returns an author with a given email address.

**`function`** getAuthor

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`email` | string | Authors email address. |

**Returns:** [Author](_classes_author_.author.md) \| null

Results of authors with the `leadDev` flag.

___

### getAuthorsByFlags

▸ **getAuthorsByFlags**(...`flags`: string[]): [Author](_classes_author_.author.md)[]

*Defined in [src/classes/Info.ts:152](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L152)*

Returns a list of authors if they have all given flags.

**`function`** getAuthorsByFlags

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`...flags` | string[] | List of flags. |

**Returns:** [Author](_classes_author_.author.md)[]

Results of authors with the given flags.

___

### getContributers

▸ **getContributers**(): [Author](_classes_author_.author.md)[]

*Defined in [src/classes/Info.ts:164](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L164)*

Returns a list of authors with the `contributer` flag.

**`function`** getContributers

**`memberof`** Info

**Returns:** [Author](_classes_author_.author.md)[]

Results of authors with the `contributer` flag.

___

### getDevs

▸ **getDevs**(): [Author](_classes_author_.author.md)[]

*Defined in [src/classes/Info.ts:174](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L174)*

Returns a list of authors with the `dev` flag.

**`function`** getDevs

**`memberof`** Info

**Returns:** [Author](_classes_author_.author.md)[]

Results of authors with the `dev` flag.

___

### getLeadDevs

▸ **getLeadDevs**(): [Author](_classes_author_.author.md)[]

*Defined in [src/classes/Info.ts:184](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L184)*

Returns a list of authors with the `leadDev` flag.

**`function`** getLeadDevs

**`memberof`** Info

**Returns:** [Author](_classes_author_.author.md)[]

Results of authors with the `leadDev` flag.

___

### removeAuthor

▸ **removeAuthor**(`email`: string): boolean

*Defined in [src/classes/Info.ts:248](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L248)*

Remove an author with a given email address.

**`function`** removeAuthor

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`email` | string | Author's email address. |

**Returns:** boolean

`true` if successfully removed.

___

### serialize

▸ **serialize**(): [InfoType](../interfaces/_types_infotype_.infotype.md)

*Defined in [src/classes/Info.ts:131](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L131)*

Serialize an Author instance into an object.

**`function`** serialize

**`memberof`** Author

**Returns:** [InfoType](../interfaces/_types_infotype_.infotype.md)

Javascript object.

___

### deserialize

▸ `Static`**deserialize**(`data`: [InfoType](../interfaces/_types_infotype_.infotype.md)): [Info](_classes_info_.info.md)

*Defined in [src/classes/Info.ts:70](https://github.com/nix2io/service-core/blob/6e58c26/src/classes/Info.ts#L70)*

Deserialize an object into an `Info` instance.

**`function`** deserialize

**`static`** 

**`memberof`** Info

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`data` | [InfoType](../interfaces/_types_infotype_.infotype.md) | Javascript object of the `Info`. |

**Returns:** [Info](_classes_info_.info.md)

`Info` instance.
