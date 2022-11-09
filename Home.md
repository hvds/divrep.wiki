The C code in this repository is primarily aimed at finding values of the [OEIS](https://oeis.org) sequence [A292580](https://oeis.org/A292580), the values $D(n,k)$ representing the smallest chain of exactly $k$ consecutive integers that each have $n$ divisors. I.e. $D(n,k) = \min(x: \forall i: 0 <= i < k \implies \tau(x + i) = n, i \in \\{ -1, k \\} \implies \tau(x + i) \ne n$. (Note that in the sequence page it refers to $T(n,k) = D(2n,k)$, since when $n$ is odd only $D(n,1)$ exists.)

For the distributed effort to establish and prove $D(12,11)$ see [D(12,11)](https://github.com/hvds/divrep/wiki/D%2812%2C11%29).

The Perl code (which also includes some inline C) searches for values of this sequence and several similar sequences of arithmetic progressions ("AP") of numbers sharing divisor-related characteristics. Most of the Perl programs accept a "type" option (**-y\<type\>**) that specifies which sequence type to consider:
- option **-yo**, module `Type::OneSeq`, AP with minimum start point, difference 1, same number of divisors
- option **-yt**, module `Type::TauSeq`, AP with fixed start point, minimum difference, same number of divisors
- option **-ya**, module `Type::AddSeq`, AP with minimum start point, difference $d$, same number of divisors $= d$
- option **-ys**, module `Type::Semip`, AP with minimum start point, fixed difference, semiprime
- option **-yd**, module `Type::AscDPrime`, AP with minimum start point, fixed difference, $i$th element has $i$ distinct prime factors
- option **-yn**, module `Type::AscNPrime`, AP with minimum start point, fixed difference, $i$th element has $i$ prime factors with multiplicity