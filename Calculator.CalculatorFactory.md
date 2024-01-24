# Class: CalculatorFactory

[Calculator](../wiki/Calculator).CalculatorFactory

A factory for creating calculators.

## Table of contents

### Constructors

- [constructor](../wiki/Calculator.CalculatorFactory#constructor)

### Methods

- [create](../wiki/Calculator.CalculatorFactory#create)

## Constructors

### constructor

• **new CalculatorFactory**(): [`CalculatorFactory`](../wiki/Calculator.CalculatorFactory)

#### Returns

[`CalculatorFactory`](../wiki/Calculator.CalculatorFactory)

## Methods

### create

▸ **create**(`value?`): [`Calculator`](../wiki/Calculator.Calculator)

Creates a new calculator.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `number` | `0` | The initial value of the calculator. |

#### Returns

[`Calculator`](../wiki/Calculator.Calculator)

A new calculator.

**`Static`**

**`Example`**

```typescript
const calc = CalculatorFactory.create();
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = CalculatorFactory.create(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator/factory/calculator-factory.ts:25](https://github.com/rhea-so/tsdoc-github-wiki-example/blob/4b60308/src/calculator/factory/calculator-factory.ts#L25)
