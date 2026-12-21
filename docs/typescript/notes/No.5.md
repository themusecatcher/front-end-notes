# Note 5

<va-back-top />

## 泛型（Generics）

泛型是**类型参数化**：把类型当作参数传入，让同一个函数 / 接口 / 类可以适配多种类型，同时保留类型之间的关联关系（而不是退化成 `any`）。

```ts
// 不用泛型：丢失入参与返回值的类型关联
function identityAny(arg: any): any {
  return arg
}

// 使用泛型：T 由调用时推断
function identity<T>(arg: T): T {
  return arg
}

const a = identity('hello') // a: string
const b = identity(123)     // b: number
identity<string>('hi')      // 也可以显式指定
```

### 泛型函数

箭头函数写法（`.ts` 文件）：

```ts
const toArray = <T>(value: T): T[] => [value]
```

在 `.tsx` 文件中，`<T>` 会被解析为 JSX 标签的开始，需要写成 `<T,>` 或 `<T extends unknown>`：

```tsx
const toArray = <T,>(value: T): T[] => [value]
```

### 泛型接口与类型别名

```ts
interface Box<T> {
  value: T
}

type Result<T, E = Error> =
  | { success: true, data: T }
  | { success: false, error: E }

const numBox: Box<number> = { value: 1 }
const ok: Result<string> = { success: true, data: 'ok' }
```

### 泛型约束 `extends`

`extends` 在泛型中表示「约束」，不是继承：

```ts
// 约束 T 必须有 length 属性
function logLength<T extends { length: number }>(arg: T): number {
  return arg.length
}

logLength('abc')     // ✅ string 有 length
logLength([1, 2, 3]) // ✅ 数组有 length
// logLength(123)    // ❌ number 没有 length
```

用 `keyof` 约束键名，让返回值与传入的键关联：

```ts
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key]
}

const user = { name: 'Curry', age: 34 }
const name = getValue(user, 'name') // string
const age = getValue(user, 'age')   // number
// getValue(user, 'gender')         // ❌ 'gender' 不在 keyof typeof user 中
```

多重约束用交叉类型：

```ts
function copy<T extends { id: string } & { createdAt: Date }>(item: T): T {
  return { ...item }
}
```

### 泛型参数默认值

```ts
interface Pagination<T = unknown> {
  list: T[]
  total: number
}

const plain: Pagination = { list: [], total: 0 }        // T 为 unknown
const users: Pagination<{ name: string }> = { list: [], total: 0 }
```

泛型默认值必须放在必填类型参数之后，规则与函数默认参数一致。

### 常见误区

1. **泛型只在编译期存在**：编译产物中没有任何泛型，运行时无法判断 `T` 是什么，因此不能用 `T` 做 `instanceof` 判断或取值。
2. **`T` 不是「任意类型」**：未加约束时只能使用所有类型共有的能力（如赋值给变量），访问 `arg.length` 这类属性必须先加约束。
3. **不要用泛型替代 `any`**：若一个类型参数只出现一次，且与其它参数没有关联，泛型通常没有意义，直接用具体类型即可。
4. **推断优先于显式指定**：大多数场景让 TS 自行推断 `T`，仅在推断结果不满足预期时才显式写出类型参数（如 `ref<number[]>([])`）。
