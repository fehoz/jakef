# fofog examples

Worked examples for fofog: each one shows a small input with a quiet lint problem and the exact report it produces.

## Example 1

```
$ fofog sample1.txt
fofog: expression 1: warn (quiet lint)
```

Exit status: 1.

## Example 2

```
$ fofog sample2.txt
fofog: expression 2: ok (quiet lint)
```

Exit status: 0.

## Example 3

```
$ fofog sample3.txt
fofog: expression 3: fix (quiet lint)
```

Exit status: 1.

