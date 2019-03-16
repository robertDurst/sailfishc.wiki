Welcome to the sailfish wiki!

# Table of Contents
1. [Overview](#overview)
2. [The Basics](#the-basics)
 * [Primitives](#primitives)
 * [Variable Declarations](#variable-declarations)
 * [Functions](#functions)
 * [Control Flow](#control-flow)
 * [User Defined Types (UDTs)](#user-defined-types)
 * [Initial Execution Body](#initial-execution-body)
3. [Language Internals](#language-internals)
 * [Grammar](#grammar)
 * [Design Decisions](#design-decisions)

## Overview

## The Basics

### Primitives

There are four built in primitives:
* integer (int)
* float (flt)
* string (str)
* boolean (bool)

### Variable Declarations

To declare a variable, follow this structure:
```
dec TYPE VAR_NAME = VALUE
``` 

**NOTE:** For structures, this is a bit different. Keep reading to learn how!

### Functions

Functions in sailfish are basically what you'd expect with some syntactic ~frosting~ sugar. There are a few rules you must follow when defining a function:
* include a name
* at least one input and output
* only one `void` per input/output
* only one output

Here is the structure of a function definition:
```
fun foo
<- int input_one, flt input_two // inputs
-> void // output
{
    // do something coold
}
```
Since there are no loops (**yet?!?**) in sailfish, you must use functions and recursion quite frequently. How functional!

### Control Flow

The basis of control flow in sailfish is the if statement. These are as one may expect in C, with multiple branches being designated with if - else if - else. One oddity is the way of expressing conditionals. Conditionals rely on something named a **grouping expression**. Grouping expressions are sort of like parenthesis, but only can contain a single expression that must result in a boolean. Otherwise everything is left associative. How ~annoying~ cool, am i rite?

Example:
```
if | true == false == | 1 < 2 | | {}
else {}
``` 

### User Defined types

These are the core parts of the sailfish language. UDT's in sailfish are based on the structures of rust. If you are coming from a more OOD type of programming style, think of these like structures with methods and no inheritance. 

UDT's have two parts. The first part is where attributes are defined, sort of like a normal struct, and the second part is where the methods are defined. Here is the basic structure:
```
Cat NAME {
   int attribute_one
   flt attribute_two
}

Cfn NAME {
   fun Foo
   <- int i
   -> void
   { }
}
```

### Initial Execution Body

Since this is a C-like language (sorry to all my LISP loving friends!), there must be a *main* function of sorts. Instead of a function named main, there is a start keyword followed by a block. An example for hello world looks a bit like this:

```
start {
    display_str("Hello World!\n")
}
```

## Language Internals

Since this repo is for the sailfishc compiler, this wiki will also cover certain aspects of the design of the language and compiler. That information may be found in this section.

### Grammar

Currently there are two versions of the grammar, the grammar of which was originally aimed for in 0.0.1 and the actual grammar for 0.0.1. Since I will likely build from the original grammar, I did not delete it. However, this grammar is not current, instead refer to the *Mini Grammar*. Both of these links can be found on the side.

### Design Decisions (aka some random truths that may be surprising)

This is a list of certain design decisions that might be lost or forgotten:
* No byte literals
* Expressions are left associated with no user controlled ordering
* No negations in groupings (even though this make sense)
* Cannot have a return statement in a block expected to return void aka no empty returns
* Can only assign to identifiers and attribute accessors
* Even if nested returns in if statement or nested bodies, still need one at the end

