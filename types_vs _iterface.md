# 1. What are the core differences between type aliases and interface in TypeScript? When should you choose one over the other?

## Ans

In TypeScript there are two fundamental and most commonly used keywords or features: `type` and `interface`. Almost all kinds of tech around us use these two features when using TypeScript. The purpose of these two features is to analyze code during development and catch bugs before the code goes live.

---

### Types

In regular JavaScript we face a lot of problems during development or in production because of inefficient type declarations. Because JavaScript is a dynamically typed language, it accepts any kind of input, whether it's a string or boolean, at any stage of production. So it's a nightmare for developers to find bugs because of the dynamic behavior of JavaScript, which is very inefficient when it comes to type declaration. So in this dire situation TypeScript comes with a life-saving feature like `type`. Now we can specify a certain type for any variable in a TypeScript file, which comes out clean in the actual JavaScript file.

### Interface

In TypeScript we get another fantastic feature like `interface`. It functions like `type` but it provides much more flexibility and readability of code during development. `interface` mainly shapes an object structurally. It specifies what behavior and properties an object should have.

---

### Summary

For actual implementation in a project, `interface` should be used for defining an object and `type` for unifying several types of variables or for complex type logic.