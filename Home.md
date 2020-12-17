# Welcome to the Gauss-Legendre-C wiki!
## How to use it

Run in Linux.

`gcc -o "name" "name.c"`

`./"name" N B`

***

## What is [Gauss-Legendre](https://en.wikipedia.org/wiki/Gauss%E2%80%93Legendre_algorithm) algorithm?

The Gauss–Legendre algorithm is an algorithm to compute the digits of π. It is notable for being rapidly convergent, with only 25 iterations producing 45 million correct digits of π. However, the drawback is that it is computer memory-intensive and therefore sometimes Machin-like formulas are used instead. 

The method is based on the individual work of Carl Friedrich Gauss (1777–1855) and Adrien-Marie Legendre (1752–1833) combined with modern algorithms for multiplication and square roots. It repeatedly replaces two numbers by their arithmetic and geometric mean, in order to approximate their arithmetic-geometric mean.

The version presented below is also known as the Gauss–Euler, Brent–Salamin (or Salamin–Brent) algorithm;[1] it was independently discovered in 1975 by Richard Brent and Eugene Salamin. It was used to compute the first 206,158,430,000 decimal digits of π on September 18 to 20, 1999, and the results were checked with Borwein's algorithm. 

***

## What we have to do:

It is about making a program to calculate π by the Gauss-Legendre algorithm: Algorithm
To do this, the program will be passed on the command line the number of decimal places of π
wanted, N, and you must calculate the necessary number of terms of said sequence to guarantee that we obtain N decimals
of π.
The program will use fixed-point numbers, representing the numbers as integers in a given base (10, 100, 1000, etc.),
in which the least significant figure is the first, and the last is the integer.
It asks:
1. Carry out algorithms using divide and conquer to calculate the inverse and inverse of the square root, using the
following sequences:
* inverse of:

![IMG](https://i.ibb.co/tY6QFmD/Screenshot-2020-12-17-trabajo2021-pdf.png)


2. How that these two sequences converge quadratically, that is, if in the
first 1 - ax n = ε n then 1 - ax n + 1 = ε 2 1 - ax 2n, and for the second if 1 - ax 2 n = ε n so n + 1 ≤ ε 2 n yes | ε n | ≤ 1, and that, consequently, each iteration we do we
provides approximately twice the exact decimal places of the solution, so you only need to start from a solution with
exactly 1 decimal place (using floating point arithmetic), to ensure that the algorithm converges.

3. Calculate the time required by the previous algorithms based on N, giving for
Known assumption the Karatsuba time, which will be the algorithm used in the products.

4. Translate the previous algorithms to C, including the functions to perform addition, subtraction, products (using
Karatsuba), etc., so that the main program allows us to calculate N exact decimals of π, being N passed by
keyboard.


***

## Time

