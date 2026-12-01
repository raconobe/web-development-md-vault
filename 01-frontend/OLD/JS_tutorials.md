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

Javascript playground is Opensource and free resource to learn and practice **Javascript** skills. :rocket:. This learning resource combines markdown tutorials and actual source files with comments to help you learn and refresh TypeScript.

## 📜 Table of Contents

* [Javascrip Tutorias](#javascript-tutorials)
  * [Oficial Documentation](#gear-executing-typescript-code)
  * [Types in TypeScript](#sparkles-types-in-typescript)
    * [Some basic Types in TypeScript](#some-basic-types-in-typescript)
    *  [So where do we use types?](#so-where-do-we-use-types)
  * [Type Annotations and Type Inference](#type-annotations-and-type-inference)
    * [What is type Annotation and Type Inference?](#what-is-type-annotation-and-type-inference)
    *  ](#pray-credits-and-acknowledgements)

## :gear: Oficial Documentation

We cannot directly execute TypeScript files, we need to first compile TypeScript to JavaScript and then execute the resulting JavaScript file



1. right hand side is the variable initialization.

> :white_check_mark: If we do our declaration and initialization on the same line, TypeScript will figure out the type for us.

So in this example even though we do not annotate color like `color: string` TypeScript gets that color is of type string.







 [Back to Top](#javascript-tutorials)









## :books: Methodology

When working with Arrays in TypeScript, we are essentially working with plain JavaScript Arrays. You'll still have access to all the familiar Array behaviour as in JavaScript e.g push into an array, for loop etc. All the good stuff!

> Typed Array = Arrays where each element is some consistant type of value

In Typescript we generally have similar kind of values in an array. Like an array of strings, an array of numbers. We do not mix them as we could with plain JavaScript.

_We can technically have different types in an array, we will look at it in a bit._

Lets head back into code and explore more [`02_ts_features/05-arrays.ts`](./02_ts_features/05-arrays.ts)

[Back to Top](#typescript-playground)









### :recycle: Tutorials 1

General strategy for reusable code in TypeScript (Mostly if not always)

1. :point_right: Create functions that accept arguments that are typed with interfaces

2. :point_right: Objects/classes can decide to 'implement' a given interface to work with a fuction

 





[Back to Top](#typescript-playground)



### :paperclip: Tutoriasl 2

_Modifiers_ are different keywords that we can place in front of different methods and properties/fields in class. 

> The goal of the modifiers is to restrict access to diffent functions and variables.

There are 3 types of modifiers available

- **Public** : This method/property can be called anywhere at anytime

> By default every method and property that we create in a class will have public modifier attached to it automatically internally.

**The most important concept to grap with TypeScript is the interpay of Interfaces and Classes, the design patterns that pake it so powerful. Have a look at the sample app `01_sample_apps/02_maps` to understand how they all play together**

[Back to Top](#typescript-playground)
