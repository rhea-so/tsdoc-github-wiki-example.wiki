# Class: Calculator

[calculator](../wiki/calculator).Calculator

## Table of contents

### Constructors

- [constructor](../wiki/calculator.Calculator#constructor)

### Properties

- [value](../wiki/calculator.Calculator#value)

### Methods

- [add](../wiki/calculator.Calculator#add)
- [div](../wiki/calculator.Calculator#div)
- [mul](../wiki/calculator.Calculator#mul)
- [sub](../wiki/calculator.Calculator#sub)

## Constructors

### constructor

• **new Calculator**(`value?`): [`Calculator`](../wiki/calculator.Calculator)

Creates a new calculator.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `number` | `0` | The initial value of the calculator. |

#### Returns

[`Calculator`](../wiki/calculator.Calculator)

**`Example`**

```typescript
const calc = new Calculator();
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator/calculator.ts:37](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L37)

## Properties

### value

• **value**: `number`

The current value of the calculator.

**`Default`**

```ts
0
```

**`Example`**

```typescript
const calc = new Calculator();
console.log(calc.value); // 0
```

#### Defined in

[calculator/calculator.ts:20](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L20)

## Methods

### add

▸ **add**(`x`): `void`

Adds a number to the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to add. |

#### Returns

`void`

**`Method`**

add

**`Example`**

```typescript
const calc = new Calculator();
calc.add(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator/calculator.ts:53](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L53)

___

### div

▸ **div**(`x`): `void`

Divides the calculator by a number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to divide by. |

#### Returns

`void`

**`Method`**

div

**`Example`**

```typescript
const calc = new Calculator();
calc.div(2);
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
calc.div(2);
console.log(calc.value); // 0.5
```

#### Defined in

[calculator/calculator.ts:113](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L113)

___

### mul

▸ **mul**(`x`): `void`

Multiplies the calculator by a number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to multiply by. |

#### Returns

`void`

**`Method`**

mul

**`Example`**

```typescript
const calc = new Calculator();
calc.mul(2);
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
calc.mul(2);
console.log(calc.value); // 2
```

#### Defined in

[calculator/calculator.ts:91](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L91)

___

### sub

▸ **sub**(`x`): `void`

Subtracts a number from the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to subtract. |

#### Returns

`void`

**`Method`**

sub

**`Example`**

```typescript
const calc = new Calculator();
calc.sub(1);
console.log(calc.value); // -1
```

#### Defined in

[calculator/calculator.ts:69](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4d41838/src/calculator/calculator.ts#L69)
