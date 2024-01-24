# Namespace: Arithmetic

Arithmetic module for basic arithmetic operations.

## Table of contents

### Functions

- [add](../wiki/Arithmetic#add)
- [div](../wiki/Arithmetic#div)
- [mul](../wiki/Arithmetic#mul)
- [sub](../wiki/Arithmetic#sub)

## Functions

### add

▸ **add**(`x`, `y`): `number`

Adds two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The sum of the two numbers.

**`Example`**

```typescript
// Return 2:
add(1, 1);
```

**`Example`**

```typescript
// Return 4:
add(3, 1);
```

#### Defined in

[arithmetic.ts:22](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/353899b/src/arithmetic.ts#L22)

___

### div

▸ **div**(`x`, `y`): `number`

Divides two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The quotient of the two numbers.

**`Example`**

```typescript
// Return 1:
div(1, 1);
```

**`Example`**

```typescript
// Return 3:
div(3, 1);
```

**`Example`**

```typescript
// Return -0.3333333333333333:
div(1, -3);
```

#### Defined in

[arithmetic.ts:97](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/353899b/src/arithmetic.ts#L97)

___

### mul

▸ **mul**(`x`, `y`): `number`

Multiplies two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The product of the two numbers.

**`Example`**

```typescript
// Return 1:
mul(1, 1);
```

**`Example`**

```typescript
// Return 3:
mul(3, 1);
```

**`Example`**

```typescript
// Return -3:
mul(1, -3);
```

#### Defined in

[arithmetic.ts:72](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/353899b/src/arithmetic.ts#L72)

___

### sub

▸ **sub**(`x`, `y`): `number`

Subtracts two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The difference of the two numbers.

**`Example`**

```typescript
// Return 0:
sub(1, 1);
```

**`Example`**

```typescript
// Return 2:
sub(3, 1);
```

**`Example`**

```typescript
// Return -2:
sub(1, 3);
```

#### Defined in

[arithmetic.ts:47](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/353899b/src/arithmetic.ts#L47)
