# wumih examples

Worked examples for wumih: each one shows a small input with a missed fix problem and the exact report it produces.

## Example 1

```
$ wumih sample1.txt
wumih: expression 1: fix (missed fix)
```

Exit status: 1.

## Example 2

```
$ wumih sample2.txt
wumih: expression 2: ok (missed fix)
```

Exit status: 0.

## Example 3

```
$ wumih sample3.txt
wumih: expression 3: warn (missed fix)
```

Exit status: 1.

