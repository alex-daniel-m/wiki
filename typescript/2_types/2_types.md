---
title: "TypeScript - Types"
author: "AlexD_"
toc: true
toc-depth: 3
numbersections: true
geometry:
    - left=2cm
    - right=2cm
    - top=2cm
    - bottom=2cm
---

\newpage

# Introduction







\newpage
# Record<string, never>
\vspace{0.5cm}

- In TypeScript, **Record<string, never>** is a type that represents an object where the keys are of type "K" and the values are of type "V".

- **Record<string, never>** means: An Object that has keys of type string, but whose value can **never** exist.

\vspace{0.5cm}

What kind of object fulfills the condition of havind no assignable properties? An entirely empty object: **{}**. Therefore, TypeScript accepts that you return **{}** because it maps directly to **Record<string, never>**.

\vspace{0.5cm}

Meaning, in TypeScript, this data type **Record<string, never>**, will always be a **{}** ?

- The short answer is: Yes, in practice and for TypeScript's type system, it represents and empty object **{}**.

- However, there is a small technical nuance that is fascinating and explains why **Record<string, never>** is used instead of simply writing **{}**.

\vspace{0.5cm}
## The problem with using {} in TypeScript

In TypeScript, the **{}** symbol doesn't exactly mean empty object. It means any value that is not **null** or **undefined**.

TypeScript allows this:

```ts
const myObject: {} = { name: "Carlos", age: 30 }; 
const someText: {} = "Hello world";               
```

\vspace{0.5cm}

If I had defined my object like this: **{}**, I could do this without TypeScript complaining, get headers from any function:

```ts
const headers = await getAuthHeaders();
```

\vspace{0.5cm}

TypeScript thinks this is valid because headers can be anything (thanks to **{}**).

```ts
console.log(headers.authorization);
```

\vspace{0.5cm}
## The magic of Record<string, never>

By using **Record<string, never>**, you are telling TypeScript: "I want an object, but it you try to access any property (of type **string**), its value must be **never** (meaning, it cannot exist)."

\vspace{0.5cm}

This forces the only real value that satisfies the rule to be an object with zero properities: **{}**.

\vspace{0.5cm}

This trips a TypeScript error:

```ts
const test: Record<string, never> = { name: "Carlos" };
```

\vspace{0.5cm}

And this is valid:

```ts
const ok: Record<string, never> = {};
```

\vspace{0.5cm}
## How to Use

Because I used **Record<string, never>**, TypeScript will protect the developer consuming the functions using autocomplete and type-checking.

\vspace{0.5cm}

E.g., here TypeScript knows that **headers** has the authorization property and **headers** is a **Record<string, never>** type.

```ts
const headers = await getAuthHeaders();

if ('authorization' in headers){
    console.log(headers.authorization);
}
else{
    // an empty object
}
```