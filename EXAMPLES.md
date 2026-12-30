# piqub examples

Worked examples for piqub: each one shows a small input with a range audit problem and the exact report it produces.

## Example 1

```
$ piqub sample1.txt
piqub: expression 1: fix (range audit)
```

Exit status: 1.

## Example 2

```
$ piqub sample2.txt
piqub: expression 2: ok (range audit)
```

Exit status: 0.

## Example 3

```
$ piqub sample3.txt
piqub: expression 3: warn (range audit)
```

Exit status: 1.

