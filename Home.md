Welcome to the libarccos wiki!

==Getting started==

libarccos provide various compile-time tools. The most interesting (I think!) is the typelist.

Typelist is a list witch is not containing objects or variables but types.
This concept whas created by Andrei Alexandrescu and described in "modern c++ design".

The concept of a typelist is to handle a list of types, for example :

`Typelist<float, int, short>`

Declare a tyelist, this is a list of types where all types opérations can be applieds.

Why provide another typelist? Because C++11 provide very interesting features : variadic templates and type dependant type alises.

Now, it is possible to provide a typelist with an object-like syntax, for example:  

`Typelist<float, int>::AddHead<int> // daclare an <int, float, int> typelist`

`Typelist<float, int>::Contains<int>::value // true`

`Typelist<float, int, double>::Erase<int, short> // declare an <float, short, double typelist`

`Typelist<float, int, double>::equal<int, short>::value // false`

`Typelist<float, int, double>::equal<float, int, double>::value // true`

`Typelist<float, int, double, float>::RemoveDuplicates // <float, int, double>`





