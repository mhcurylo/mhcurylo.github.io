+++
title = "Heavy are the types"
template = "page.html"
date = 2024-08-21
[taxonomies]
tags = ["development", "software", "design"]
[extra]
summary = "big O for the silicon multiprocessor, weight of types for the carbon witch"
mathjax = "tex-mml"
+++

## A Big O notation

Every software witch keeps a pouch of Big O notation in the pocket of her skirt, just in case their microprocessor overheats or a db stalls.

The pouch of Big O at hand can assist her in estimating the time complexity of her hand-woven text files.
It tells a witch how much the toil on the silicon increases with the growth of the input, a toil which translates into latency, a latency which causes attention loss and boredom in humans.

A witch cares about humans as much as some humans care about their pets and thus tries not to cause harm of boredom by neglect. 

## the weight of types

Witches do not get ramped up by Big O as much as the silicon though. We know when O(n) causes no harm.

Our blood - filled lunch - stained carbon selves live, thrive, suffer and die of domain complexity. 

Domain complexity can be loosely defined as the maximum number of pattern matches which have to be done before deciding on how to calculate the output.

I propose weighing types as a way of estimating the number of branches you have to cover and thus the complexity of domains.

It is based on a basic idea of measuring the **shape cardinality** of types—their weight—by assigning a shape weight of one to any container or primitive we do not inspect, since we cannot branch on what we do not affirm with our gaze.
All that is left is counting the weight of complex Algebraic Data Types algebraically, just as it is done for true Cardinality.

## Cardinality

Cardinality is the number of possible instances a type can take. 

For a singleton type, as in typescript `type One = 'OneOfOne'`, it is a one. For a void type, as in `never`, it is zero. A boolean Cardinality is two, as in `OneOfTwo | TwoOfTwo`  or one bit of complexity. A sixty-four-bit `integer` has two to the power of sixty-four instances, as does a sixty-four-bit `float`. A `string` contains all the books and blog posts and fake news that have and will ever be, which must not be true and surely bifurcates into pure nonsense, a dada of Lady Gaga.

## shape cardinality

To manage this madness a witch does not tell a number from another number or a string from a string. 
All `numbers` and `strings` have a shape weight of one to her, a bazillion of instances mushed under a lack of comprehension. Why? Because if we do not inspect a container, the weight of its shape is one—we cannot branch on what we do not inspect.

## some types

To assign a weight to a basic type write the number of its instances, or one if it is an uninspected container.
Thus the weight is one for basic language types except a boolean and a never. Never is never, zero not null. A boolean gets a cute little two. 

```ts
// the types
never     // weight of zero
null      // weight of one
undefined // weight of one
number    // weight of one
string    // weight of one
boolean   // weight of two
```

## the enums

The weight of an enum is the number of instances of an enum.
Why? Because it is a sum type of unit types! So we treat it as a sum of some ones.

```ts
// the enums
type Zero = never; // no instance, weight of zero
type One = 'OneOfOne'; // one instance, weight of one
type Two = 'OneOfTwo' | 'TwoOfTwo'; // two instances, weight of two
type Three = 'OneOfThree' | 'TwoOfThree' | 'ThreeOfThree'; // three instances, weight of three
type Four = 'OneOfFour' | 'TwoOfFour' | 'ThreeOfFour' | 'FourOfFour'; // four instances, weight of four
```

## the algebra

The algebra of data types consists of addition and multiplication, a sum and a product, as all nice algebras do. 

It also has a cherry on the top of the algebra - the power of our domain functions.


## the sum

To count the weight of a union we add up the weights of its constituents.


Let us look at a few types.

```ts
// the sums
type SumWithOne = One | Two // weight of three
type SumWithZero = Three | Zero // weight of three
type SumOfThreeAndFourAndOne = Three | Four | One // weight of eight
```

The union type written using `|` constitutes a sum in our algebra.
The first thing to notice is that the shape cardinality for each of the types is the number of singleton types constituting the union.
The second thing is that adding a `Zero` does not change the weight - we never a never.
The third thing is that if `number` is a One and `null` is a One `number | null` makes Two.

## the product

To count the weight of a product we multiply the weights of the fields of the record.


Let us look at a few types.

```ts
// The products
type ProductWithOne = { two: Two, one: One } // weight of two
type ProductWithZero = { two: Two, zero: Zero } // no instances, weight of zero!
type ProductOfThreeAndTwo = { three: Three, two: Two } // weight of six 
type ProductOfFourAndThreeAndTwo = { four: Four, three: Three, two: Two } // weight of twenty-four
type ProductOfFourAndThreeAndNumber = { four: Four, three: Three, number: number } // weight of twelve 
type ProductOfFourAndThreeAndNumberOrNull = { four: Four, three: Three, number: number | null } // weight of twenty-four
```

The record type written in typescript using `{}` constitutes a product in our algebra.
The first thing to notice is that if we add an element with weight one to a record it does not change the weight - we multiply by one.
The second thing is that multiplying by a zero gives zero - we can never a record with never.
The third thing is that changing a number field to nullable doubles the weight.
Check this out - an array of sixty-four `boolean`s has two to the power of sixty-four instances and you can store it in a sixty-four bit non-signed integer.

## a trick

Knowing the tricks of the trade, let's count the weight of a bunch of types to explain to ourselves why we enjoy parsing:

```ts
// Example
type NullableUndefinedPerson = { age?: number | null, name?: string | null, surname?: string | null, gender?: 'M' | 'F' | 'NB' | null } // weight of hundred thirty five 
type NullablePerson = { age: number | null, name: string | null, surname: string | null, gender: 'M' | 'F' | 'NB' | null } // weight of thirty two
type ParsedPerson = { age: number, name: string, surname: string, gender: 'M' | 'F' | 'NB' } | null // weight of four 
```

Yep, a messy type has a weight of hundred and thirty-five, a nullable one a weight of thirty-two and a parsed one a weight of four.
Hurray for the parsers, `yarn install zod`. 

## the power of a function

To count the weight of a function we calculate the power of the weight of its output as the base and the weight of its input as the exponent.

```ts
// Exponents
type OneToThePowerOfTwo = (two: Two) => One // weight of one! - one possible shape.
type OneToThePowerOfThree = (three: Three) => One // weight of one! - one possible shape.
type TwoToThePowerOfOne = (one: One) => Two // weight of two (two constant functions)
type ThreeToThePowerOfOne = (one: One) => Three // weight of three (three constant functions)
type ZeroToThePowerOfThree = (three: Three) => never // weight of zero! - zero possible implementations.
type TwoToThePowerOfTwo = (two: Two) => Two // weight of four 
type TwoAndTwoToThePowerOfTwo = (arg: { two: Two, two2: Two }) => Two // weight of sixteen
type TwoAndTwoToNullableTwo = (arg: { two: Two, two2: Two }) => Two | null // weight of eighty one
type NullableTwoAndNullableTwoToTwo = (arg: { two: Two | null, two2: Two | null }) => Two // weight of five hundred twelve
type NullableTwoAndNullableTwoToNullableTwo = (arg: { two: Two | null, two2: Two | null }) => Two | null // weight of nineteen thousand six hundred eighty three
```

A function written either using the `function` keyword or a cute fat `=>` is the exponent of our algebra and makes a mess pretty fast.
Functional programming techniques like abstracting away optionality allow your domain functions to stay at weight of sixteen even if due to noise they are operating in incomprehensible complexity (weight of 1k or larger?),
but this article is not a lecture on functional programming (or is it?). 

## closures

When counting the weight of a function, do include all the possible inputs and outputs, including immutable variables as input and mutable as output and input! It is revealing.

```ts
// Closures
let c: boolean = true;

const f: (a: boolean) => boolean = // implementation
```

The weight should be not four (2^2) but `(a: boolean, c: boolean) => [boolean, boolean]`, two hundred fifty-six (4^4). 
This is yet another reason not to inline your functions. Let the compilers do it.


## type weight and code branching

On a basic level, the weight of your function input sets the ceiling on useful branching—the maximum number of pattern matches on enums, data constructors, and discriminated unions a pure function has to cover when it does not inspect primitives. Any branching above the weight of the input is accidental complexity you can simplify away. Branching in code stems from branching in data types.

## our domains 

Software witches die by their domains, their database schemas and their domain functions.
Whenever you wonder if `{ streamingURL?: string, streamingTYPE?: 'A' | 'B', streamingTOKEN?: string }` is better than `{ streaming?: { url: string, type: 'A' | 'B', token: string } }` remember that the weight is twelve to three and shift the nulls left to the parent function, the parent product datatype etc.
All domain complexity should always be shifted left up to the entry point of the program and then ruthlessly parsed out of existence.

## some fun edge cases 

The proposed approximation of domain complexity has some funky edge cases which make sense.

```ts
// Some edge cases
type LessNumbers = (a: number, b: number) => number // weight of one
type MoreNumbers = (a: number, b: number, c: number, d: number) => number // weight of one
type ANumber = (a: number) => number // weight of one
type LessBools = (a: boolean, b: boolean) => boolean // weight of sixteen
type MoreBools = (a: boolean, b: boolean, c: boolean) => boolean // weight of two hundred fifty-six
type ANumberAndTwoBooleans = (a: number, b: boolean, c: boolean) => boolean // weight of sixteen
type ANullableNumberAndTwoBooleans = (a: number | null, b: boolean, c: boolean) => boolean // weight of two hundred fifty-six
```

The assumption here is that some of the code does something with numbers — we do not inspect them and we do not branch on them, so there is only one structural shape. Let it go — weight of one.
Once you put a number and two booleans we can expect that the code will choose what to do with a number. This is a scary thought.
Once you put a nullable number and two booleans we can expect that the code will choose what to do with a number it can choose to create out of nothing in different ways. This is a very, very scary thought indeed.
Chaos magic.

## why one for the complex stuff?

In type theory, plugging `1` into every opaque payload of a container gives you its **shape cardinality**—the count of its structural shapes, ignoring what sits inside.
If we do not inspect a container (a `string`, a `number`, or any opaque blob), the weight of its shape is one because we cannot branch on what we do not perceive.
And if you *do* need to inspect a `string` or `number` and branch on its contents, that is a parser's job. Parse it into a lightweight enum at the boundary once, and keep the rest of your domain light!

## thanks!

Thanks for weighing your types with me. I hope it will make you wonder whether that null in your product type would not look better as a non-nullable field in a freshly spun discriminated union. Enjoi your brew, witch!
