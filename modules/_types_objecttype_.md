**[@nix2/service-core](../README.md)**

> [Globals](../globals.md) / "types/ObjectType"

# Module: "types/ObjectType"

## Index

### Type aliases

* [Any](_types_objecttype_.md#any)
* [Func](_types_objecttype_.md#func)
* [Obj](_types_objecttype_.md#obj)
* [Primative](_types_objecttype_.md#primative)

## Type aliases

### Any

Ƭ  **Any**: [Obj](_types_objecttype_.md#obj) \| [Primative](_types_objecttype_.md#primative) \| [Any](_types_objecttype_.md#any)[]

*Defined in [src/types/ObjectType.ts:14](https://github.com/nix2io/service-core/blob/6e58c26/src/types/ObjectType.ts#L14)*

___

### Func

Ƭ  **Func**: (...args: [Any](_types_objecttype_.md#any)[]) => [Any](_types_objecttype_.md#any)

*Defined in [src/types/ObjectType.ts:16](https://github.com/nix2io/service-core/blob/6e58c26/src/types/ObjectType.ts#L16)*

___

### Obj

Ƭ  **Obj**: { [name:string]: [Primative](_types_objecttype_.md#primative)\<[Obj](_types_objecttype_.md#obj)> \| [Primative](_types_objecttype_.md#primative)\<[Obj](_types_objecttype_.md#obj)>[];  }

*Defined in [src/types/ObjectType.ts:10](https://github.com/nix2io/service-core/blob/6e58c26/src/types/ObjectType.ts#L10)*

___

### Primative

Ƭ  **Primative**\<T>: T \| string \| number \| boolean \| null \| Set\<string> \| [Func](_types_objecttype_.md#func)

*Defined in [src/types/ObjectType.ts:1](https://github.com/nix2io/service-core/blob/6e58c26/src/types/ObjectType.ts#L1)*

#### Type parameters:

Name | Default |
------ | ------ |
`T` | null |
