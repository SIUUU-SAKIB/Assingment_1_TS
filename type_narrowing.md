# Q: What is Type Narrowing in TypeScript?

## Ans

Type narrowing is an important feature of TypeScript. It makes TypeScript more flexible and helps us work with variables more safely. By narrowing types, we can perform more specific and predictable operations. For example, when using a union type like `string | number`, TypeScript allows us to identify the actual type before performing an operation.

There are several ways to narrow types in TypeScript. Some common methods are `typeof`, `instanceof`, and the `in` operator.

### 1. `typeof` Operator

The `typeof` operator helps us check the type of a variable at runtime. It is commonly used with primitive types like string, number, and boolean.

```ts
function roleNumber(role: number | string) {
  if (typeof role === "string") {
    console.log(role.toUpperCase());
  } else {
    console.log(role.toFixed(2));
  }
}
```

### 2. `instanceof` Operator

The `instanceof` operator helps us identify whether an object belongs to a particular class.

```ts
if (animal instanceof Wolf) {
  animal.howl();
}
```

### 3. `in` Operator

The `in` operator checks whether a particular property exists inside an object. It is useful when working with different interfaces or object types.

```ts
if ("manageUsers" in account) {
  account.manageUsers();
} else {
  account.login();
}
```

**In conclusion**, type narrowing helps us write safer, cleaner, and more predictable TypeScript code.