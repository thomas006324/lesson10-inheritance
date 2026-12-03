# Lesson 10 – Inheritance

CS50x 2026 problem set solved in C for IT 145-5. The program simulates how blood types are inherited across three generations of a family.

## How it works

- `create_family(n)` is recursive. It allocates one person with `malloc`, then calls `create_family(n - 1)` twice to build that person's two parents and gives the person one random allele from each parent. The **base case** is `n == 1` (the oldest generation): both parent pointers are set to `NULL` and the person gets two random alleles.
- `free_family(p)` is recursive too. The **base case** is `p == NULL`. It frees both parents first and the person last, because once a person is freed their parent pointers can no longer be read.

## Results

- check50: all checks pass (`check50 cs50/problems/2026/x/inheritance`)
- valgrind: 7 allocs, 7 frees, *All heap blocks were freed – no leaks are possible*, 0 errors

## Example run

```
$ ./inheritance
Child (Generation 0): blood type OB
    Parent (Generation 1): blood type AO
        Grandparent (Generation 2): blood type AA
        Grandparent (Generation 2): blood type OO
    Parent (Generation 1): blood type BB
        Grandparent (Generation 2): blood type BB
        Grandparent (Generation 2): blood type BB
```

## Run it

```
make inheritance
./inheritance
valgrind ./inheritance
```
