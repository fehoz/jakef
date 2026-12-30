# fofih examples

Worked examples for fofih: each one shows a small input with a anchor lint problem and the exact report it produces.

## Example 1

```
$ fofih sample1.txt
fofih: file 1: warn (anchor lint)
```

Exit status: 1.

## Example 2

```
$ fofih sample2.txt
fofih: file 2: fix (anchor lint)
```

Exit status: 1.

## Example 3

```
$ fofih sample3.txt
fofih: file 3: ok (anchor lint)
```

Exit status: 0.

