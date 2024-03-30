# Intro
A static analyzer can find bugs in c++ code, but it cannot analyze arbitrary c++ code. For code which cannot be proven right, the analyzer can either:

+ ignore it to avoid false positives
+ reject it to avoid true negatives

According to BS's opinion, the second way is preferred to make c++ really safe.

# Related
New languages just somehow build the analyzer rules inside the compiler. As a concrete example, [Jakt](https://github.com/SerenityOS/jakt) is a memory-safe systems programming language which transpiles to C++.

The rules are:

+ Automatic reference counting
+ Strong typing
+ Bounds checking
+ No raw pointers in safe mode

For pointers and references, jakt defines the following rules:

+ Classes in Jakt have reference semantics
+ Strings are builtin and ref-counted
+ StringView are allowed, but can only bind to static strings
+ Arrays are builtin and ref-counted
+ Slices of an Array keep the underlying data alive via automatic reference counting.
+ Reference types
    + Allowed in function parameters
    + Allowed in local scope
    + No references in structs
    + No references in return types

Jakt is safe, but somehow too strict. Compared to Rust, jakt adds more limitations to achieve safety. For c++, we can use the same way:

+ Define a simple subset of C++ which can be proven right by analyzer
+ Gradually improve the analyzer to allow more code patterns

# Memory-safe C++
For simplicity, we will use cppsafe to refer to Memory-safe C++ subset and the analyzer.

The definition is based on [C++ lifetime profile](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#SS-lifetime) but add more restrictions.

## Disallowed features
+ No bare new/delete
+ No owning pointers
+ No casts
+ No pointer arithmetics

Currently null and move are not considered.

## Types
We divide all types into the following categories as building blocks of cppsafe's type system.

+ Owner: owns some T, T should not be Pointer or Aggregate
+ Pointer: points to some T
+ Aggregate: as C++20's definition
+ Value: everything else, for class fields, Pointers are not allowed, either directly or indirectly(as a field of an aggregate)

## Local scopes
Types are allowed as local variables. Cppsafe will track points-to-sets to achieve memory-safety. Specially, aggregates will be exploded into the scope.

See C++ lifetime profile for details.

## Non-member functions

## Constructors

## Member functions

## Annotation

# TBD
+ Owners of Pointers
+ Containers
+ Use after move
+ Nullness
