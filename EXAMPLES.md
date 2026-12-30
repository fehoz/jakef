# hoqev examples

Worked examples for hoqev: each one shows a small input with a slot audit problem and the exact report it produces.

## Example 1

```
$ hoqev sample1.txt
hoqev: expression 1: warn (slot audit)
```

Exit status: 1.

## Example 2

```
$ hoqev sample2.txt
hoqev: expression 2: fix (slot audit)
```

Exit status: 1.

## Example 3

```
$ hoqev sample3.txt
hoqev: expression 3: ok (slot audit)
```

Exit status: 0.

