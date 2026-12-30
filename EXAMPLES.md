# jomor examples

Worked examples for jomor: each one shows a small input with a fnv1a audit problem and the exact report it produces.

## Example 1

```
$ jomor sample1.txt
jomor: digest 1: fix (fnv1a audit)
```

Exit status: 1.

## Example 2

```
$ jomor sample2.txt
jomor: digest 2: fix (fnv1a audit)
```

Exit status: 1.

## Example 3

```
$ jomor sample3.txt
jomor: digest 3: warn (fnv1a audit)
```

Exit status: 1.

