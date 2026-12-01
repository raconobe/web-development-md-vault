Index_js.md

<p align="center">
  <a href="https://github.com/raconobe/web-development-md-vault" target="_blank" rel="noopener noreferrer">
<p align="center">
  <a href="https://github.com/raconobe/web-development-md-vault" target="_blank" rel="noopener noreferrer">
    <img alt="JavaScript Logo" src="img/JavaScript_logo.svg" width="120" style="max-width: 100%; height: auto; border-radius: 0 22px 22px 22px;">
  </a>
</p>
  </a>
</p>

<p align="center">
  <strong>JavaScript — Tool &amp; Reference Index</strong>
</p>

<p align="center">
  Quick-reference guides for JavaScript runtimes, build tools, and core language patterns.
</p>

<p align="center">
  <a href="https://github.com/raconobe/web-development-md-vault/commits/main"><img src="https://img.shields.io/github/last-commit/raconobe/web-development-md-vault" alt="Last Commit"></a>
  <a href="https://github.com/raconobe/web-development-md-vault"><img src="https://img.shields.io/github/repo-size/raconobe/web-development-md-vault" alt="Repository Size"></a>
  <a href="https://github.com/raconobe/web-development-md-vault"><img src="https://img.shields.io/github/directory-file-count/raconobe/web-development-md-vault" alt="File Count"></a>
  <a href="https://github.com/raconobe/web-development-md-vault/blob/main/LICENSE"><img src="https://img.shields.io/github/license/raconobe/web-development-md-vault" alt="License"></a>
</p>

---

## Overview

TypeScript playground is Opensource and free resource to learn and practice **TypeScript** skills. :rocket:. This learning resource combines markdown tutorials and actual source files with comments to help you learn and refresh TypeScript.

You get to learn and practice, debug TypeScript right in your code editor.

Clone the repo

`git clone git@github.com:shashankkatte/ts-playground.git`

- If you are a beginner start with the tutorial [here](#sparkling_heart--what-is-typescript)

- Want to jump into sample Apps? check them [here](#roller_coaster-sample-applications)

- Learn how to contribute to this repo [here](./CONTRIBUTING.md)

## 📜 Table of Contents

* [Oficial Dcoumentation](#typescript-playground)
  * [Executing TypeScript code](#gear-executing-typescript-code)
  * [A quick look at How TypeScript helps with Interfaces and Annotations](#eyeglasses-a-quick-look-at-how-typescript-helps-with-interfaces-and-annotations)
  * [Types in TypeScript](#sparkles-types-in-typescript)
    * [Some basic Types in TypeScript](#some-basic-types-in-typescript)
    * [Categories of types](#categories-of-types)
    * [Why do we care about Types at all?](#why-do-we-care-about-types-at-all)
    * [Code examples on Types](#code-examples-on-types)
    * [So where do we use types?](#so-where-do-we-use-types)
  * [Type Annotations and Type Inference](#type-annotations-and-type-inference)
    * [What is type Annotation and Type Inference?](#what-is-type-annotation-and-type-inference)
    * [Understanding Type annotations](#dizzy-understanding-type-annotations)
    * [Credits and Acknowledgements](#pray-credits-and-acknowledgements)

## :gear: Executing TypeScript code

We cannot directly execute TypeScript files, we need to first compile TypeScript to JavaScript and then execute the resulting JavaScript file

`tsc <filename.ts>`

This command compiles the Ts code to JS code

use the usal means to run the resulting JavaScript file

`node <filename.js>`

This compilation gets tedious pretty soon, w can save one step by using ts node

`ts-node <filename.ts>`

This command compiles the TS files to JS files and executes the JS file, all in one command.

[Back to Top](#typescript-playground)

## :sparkles: Types in TypeScript

In simple terms, a Type in TypeScript is an easy way to refer to the different properties and functions that a value.

A value is anything that we can assign to a variables like strings, numbers, booleans, arrays, undefined etc.

Here's a example:

If we imagine a variable as a bucket and it has a string inside it say "blue". How would you answer the question - Whats in the bucket?

Either you'd say

- Its a string

- OR we can say - It is a value that has all the properties and methods that we assume that a string has.

So instead, as a short cut so humans undertand. We just say... **It's a string**.

Sometimes these types are pretty obvious like strings, but in real world of programming we come across situations where its not so obvious. In a previous example we saw that we defined Todo as an interface type.

So Type in TypeScript is nothing but a short cut, a label or nomenclature of sorts to help us describe what kind of value it is and what can it do.

> Every single value in TypeScript has a Type
>
> [Back to Top](#typescript-playground)

### v](#typescript-playground)

### Why do we care about Types at all?

1. :point_right: Types are used by the TypeScript Compiler to analyse our code for errors. Remember? like that good friend to help find errors while develping.

2. :point_right: Types allow other developers to understand what values are flowing around in the codebase. It makes your code more readable, maintainable and collaboration is easy.

[Back to Top](#typescript-playground)

### Code examples on Types

> Refer to [`02_ts_features/01-types.ts`](./02_ts_features/01-types.ts) for some code snippet examples and inline explanations.

[Back to Top](#typescript-playground)

### So where do we use types?

:earth_americas: **EVERYWHERE**, well thats the simple answer. You like it or not you will be surrounded by types. every value has a type associated with it.

[Back to Top](#typescript-playground)

## Type Annotations and Type Inference

In this section we will try to digest two different systems in TypeScript, by looking at the in parallel so that we can grasp it better.

### What is type Annotation and Type Inference?

1. **Type Annotation** - Code we add to tell TypeScript what type of value a variable will refer to

2. **Type Inference** - When TypeScript tries to figure out what type of value a variable refers to on its own!

So you'll see that both refer to finding type of variable.

But, the interesting thing here is they both are kind of at odds with each other. With the former (Type annotation) we are adding some code to tell TypeScript what type a variable is and with latter(type inference) we let TypeScript do the guess work on what type a variable is.

> :question: The big question is doing it manually ( you and I) vs letting TypeScript do the guessing.

First lets understand annotations in next section

[Back to Top](#typescript-playground)

### :dizzy: Understanding Type annotations

We annotate the type of a variable using `:` followed by the type name.

Let's look at annotation for basic and object types. Refer to the code snippets and examples at [`02_ts_features/02-variables.ts`](./02_ts_features/02-variables.ts)

But do we need to annotate every variable? Read on to Type Inference to find out...

[Back to Top](#typescript-playground)

### :mag_right: Understanding Type Inference

Everytime we create a variable inside our code:

```javascript
const color = 'red';
```

we are essentially doing 2 steps

1. Here the left hand side of `=` is the Variable declaration

2. right hand side is the variable initialization.

> :white_check_mark: If we do our declaration and initialization on the same line, TypeScript will figure out the type for us.

So in this example even though we do not annotate color like `color: string` TypeScript gets that color is of type string.

To make this even clear if we do the same in two lines, Type script cant figure out anymore

```javascript
const color;
color = 'red';
```

If you hover over color after initialization it would say type as `any`. (We will look at any shortly)

> :thumbsup: Rule of thumb: if we do the declarationa nd initialization in the same line TypeScript will do the TYpe inference for us.

[Back to Top](#typescript-playground)

### So then when should we use what?

- **Type Inference** : **ALWAYS!** When ever we can we use type infrerence by default. We will let TypeScript figure out the type for us as much as possible

- **Type Annotations** - There are 3 Scenarios where we might have to add annotations to help TypeScript find the type

  1. :ballot_box_with_check: Whenever a function returns a `any` type and we need to clarify the value

  2. :ballot_box_with_check: When we declare a variable on one line but initialize on another

  3. :ballot_box_with_check: When we want the variable to have a type that can't be inferred.

> checkout examples on when to use typeannotations at the bottom section of [`02_ts_features/02-variables.ts`](./02_ts_features/02-variables.ts)

 

## :books: Arrays in TypeScript

When working with Arrays in TypeScript, we are essentially working with plain JavaScript Arrays. You'll still have access to all the familiar Array behaviour as in JavaScript e.g push into an array, for loop etc. All the good stuff!

> Typed Array = Arrays where each element is some consistant type of value

In Typescript we generally have similar kind of values in an array. Like an array of strings, an array of numbers. We do not mix them as we could with plain JavaScript.

_We can technically have different types in an array, we will look at it in a bit._

Lets head back into code and explore more [`02_ts_features/05-arrays.ts`](./02_ts_features/05-arrays.ts)

[Back to Top](#typescript-playground)

### Why do we need Typed Arrays?

TypeScript can help us in different ways with typed Arrays

1. :point_right: TypeScript can do Type inference when extracting values from an array

2. :point_right: It can prevent us from adding incompatible values to the array

3. :point_right: We can get help with `map`, `foreach`, `reduce` functions

4. :point_right: Flexible arrays can still contain multiple different types.

Time to head back into code and explore more [`02_ts_features/05-arrays.ts`](./02_ts_features/05-arrays.ts)

[Back to Top](#typescript-playground)

### :question: When to use Typed Arrays?

We use typed arrays anytime we want to represent a collection of records with some arbitary sord order usually of the same type.

[Back to Top](#typescript-playground)

 ](#typescript-playground)

### :zap: Intefaces in Action

Understanding Interfaces is a lot easier with code, so lets jump back into code at [`02_ts_features/07-interfaces.ts`](02_ts_features/07-interfaces.ts)

[Back to Top](#typescript-playground)

### :recycle: Interface and code reuse

General strategy for reusable code in TypeScript (Mostly if not always)

1. :point_right: Create functions that accept arguments that are typed with interfaces

2. :point_right: Objects/classes can decide to 'implement' a given interface to work with a fuction

:closed_lock_with_key: Interfaces are used as **gate-keepers**. If certain object likes to access some functionality it has to impliment the interface.

:snowflake: Imagine this real world scenario: Its a cold winter morning and its also raining outside. :umbrella:

You have two woolen jackets a red one that keeps you warm but is not water proof. It easily gets wets in the rain.

You also have a Blue woolen jacket that gets wet in the rain too, but it came with an additional Yellow rain overcoat.

So to stay toasty and dry you use the blue woolen jacket with the yellow rain overcoat over it.

Lets break it down:

- :pushpin: Both the red and blue woolen jackets are the objects.

- :pushpin: Yellow rain jacket is like an interface

- :pushpin: In order to provide you the _funtionality of rain protection_ the blue jacket _implements the yellow rain overcoat_

- :pushpin: If the red jacket also had to provide you the funtionality of protection from rain. it has to impliment the interface - Yello rain overcoat. i.e You have to wear the yello rain over coat.

[Back to Top](#typescript-playground)

## :triangular_ruler: Classes in TypeScript

A class is a blueprint of sorts to create objects with fields(variables) and methods(functions) to represent a thing.

Think of Classes as cookie cutter and objects as actual cookie. :cookie: Or think of classes as stensils :triangular_ruler: to draw shapes and objects as actual shapes drawn.:black_medium_small_square:

[Back to Top [Back to Top](#typescript-playground)

### :paperclip: Class - Modifiers in TypeScript

_Modifiers_ are different keywords that we can place in front of different methods and properties/fields in class.They help us control how can when a method or property can be accessed.

> The goal of the modifiers is to restrict access to diffent functions and variables.

There are 3 types of modifiers available

- **Public** : This method/property can be called anywhere at anytime

- **Private** : This method/property can only be called by other methods in this class.

- **Protected** : This method/property can be called by other methods in this class or by other methods in child classes.

> By default every method and property that we create in a class will have public modifier attached to it automatically internally.

**The most important concept to grap with TypeScript is the interpay of Interfaces and Classes, the design patterns that pake it so powerful. Have a look at the sample app [`01_sample_apps/02_maps`](./01_sample_apps/02_maps) to understand how they all play together**

 ](#typescript-playground)
