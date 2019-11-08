# Introduction into functional programming
Functional Programming is a programming paradigm. It's a way to structure and think about code. Object oriented programming is another example of a programming paradigm. 

from Wikipedia:
> Programming paradigms are a way to classify programming languages based on their features. Languages can be classified into multiple paradigms.

This subject is about learning functional programming. This page will dive into what exactly functional programming is and what my thoughts are about it.

# Imperative vs Declarative
There are, generally speaking, 2 major paradigms: **Imperative and Declarative** (other paradigms are generally considered subtypes of these two, but this is a bit of a misleading oversimplification) [Jing Chen](#sources)

*Imperative: structured, procedural*
Focuses on how a program operates. It describes a sequence of steps that explicitly instructs a computer how to change its state. **Object-oriented Programming is a imperative paradigm** 

*Declarative: functional, logic*
Focuses on the result of a program (not how it operates). It defines the desired result, but not how to compute it. **Functional programming is a declarative paradigm**

Here's a nice metaphor from [Ian Mundy](#sources) on codeburst.io

> Declarative Programming is like asking your friend to draw a landscape. You don’t care how they draw it, that’s up to them.
>
> Imperative Programming is like your friend listening to Bob Ross tell them how to paint a landscape. While good ole Bob Ross isn’t exactly commanding, he is giving them step by step directions to get the desired result.

# What about JavaScript
JavaScript is a multi-paradigm language, which means it can be used to writ both imperative(thus object oriented) as well as declarative(thus functional) and also to use both concurrently. 

# Functional Programming
These are some core principles I want to highlight, because these define functional programming for me!

## Pure Functions
One of the core principles is **pure** functions. You put something in(arguments) and something comes out(`return`). They don't have 'side effects': 
> I like to think of functions as machines — they take an input, or arguments, and then output something, the return value. Pure functions don’t have ‘side effects’ or actions that don’t relate to the output of the function. Some potential side effects would be printing a value or logging it out with console.log, or manipulating variables outside the function. - [Ali Spittel](#sources)

## Immutability 
Means not directly modifying data, but copying or returning it into a new variable. Some array methods directly modify the array instead of returning a copy of it. 

> Immutability leads to predictability — you know the values of your data, and they aren’t changing. -  [Ali Spittel](#sources)

## Function Composition
> Function composition is when you combine multiple simple functions in order to create more complex ones. [Ali Spittel](#sources)

Using all the smaller pure functions allows you to create new functions that use the smaller ones. The small pieces can be reused multiple times.

## My thoughts about Functional Programming
There is a use case for everything and for functional programming this isn't any different. I've already done lots of stuff in functional programming and object-oriented alike. I like both and also do not see a problem with combining them. The core principles highlighted above is something I can relate to: keeping functions pure and immutable keeps them predictable. This makes sure you don't pollute the global space or have unwanted side effects. 

Thinking about composition is key here. What is it that you want to achieve? Is it better to use functional programming or an object-oriented one? or both? In the case of cleaning data fetched from the NMVW dataset, functional programming is the way to go, because passing in the same data as arguments always gives back the same result, regardless of the sate the program is in.


# Sources
* Jing Chen - A Brief Survey of “Programming Paradigms” 
  * https://medium.com/@jingchenjc2019/a-brief-survey-of-programming-paradigms-207543a84e2b
* Ian Mundy - Declarative vs Imperative Programming
  * https://codeburst.io/declarative-vs-imperative-programming-a8a7c93d9ad2
* Ali Spittel - What Is Functional Programming?
  * https://www.sitepoint.com/what-is-functional-programming/