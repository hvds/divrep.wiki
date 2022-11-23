Searching for chains of 11 or more consecutive integers all with 12 divisors, we rely on certain elementary mathematical proofs:

1) $\tau(32p) = 12$ implies $p$ is prime
* the only other possibility is $p=64$, we show manually that this is not part of a chain.
2) $n \equiv 16 \pmod{32} \implies \tau(n) \ne 12$
* $\tau(n)$ must be divisible by 5.
3) $n \equiv 24 \pmod{32} \implies \tau(n) \ne 12$
* $n = 8m: m \equiv 3 \pmod{4}$, but then we must have $\tau(m) = 3$, so $m$ is the square of a prime, which contradicts $m \equiv 3 \pmod{4}$.
4) We cannot have both of $\tau(32p) = 12, \tau(32p + 8) = 12$.
* $\tau(32p + 8) = 12 \implies \tau(4p+1) = 3$. So $4p+1$ is the square of a prime, implying $4p \equiv 0 \pmod{24}$ which contradicts $p$ prime.
* the only other possibilities are when $p=2$ or $p=3$, we show manually that they are not parts of a chain.

(1) to (4) above are all understood by the logic built into pcoul. So any pattern it attempts will include one of $32p$ and $8p^2$ but not both. Let us call those class A and class B patterns, respectively.

There is a proposed proof that no class B pattern can provide a complete chain; however since these patterns fix a square they can be run very quickly, so it is easier just to run them. I have done this for all class B patterns for $D(12,11)$ in 153.16s and for $D(12,12)$ in 271.93s.

For class A patterns, we refine things further following a scheme proposed by Dmitry Petukhov. Each element of a chain must have a factor of the form $p^2$, $p^5$ or $p^{11}$. Given a best known upper limit $n_x$, we select a threshold $Z > \sqrt[5]{n_x/2}$. Primes $p > Z$ we handle globally using the program `sq12`, to show that no element in a chain up to $n_x$ can be divisible by $p^2. For the individual class A patterns we then run `pcoul` with the option `-p<Z>`, to have it try all combinations within the given pattern of qualifying prime powers $p^2, $p^5, $p^{11}: p \le Z$.

For $p > Z$, the logic of `sq12` is to generate all $q, r: q < r, p^2qr < n_x$ and in each case select the pivot $h=32s$ as the nearest multiple of 32 to $p^2qr$. For every choice of $q$ and $r$, we then print $p^2qr$ if all of $(h-3, h-2, ..., h+3)$ have 12 divisors; if any cases are printed, they must be fully checked manually.