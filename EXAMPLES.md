# xilup examples

Worked examples for xilup: each one shows a small input with a range lint problem and the exact report it produces.

## Example 1

```
$ xilup sample1.txt
xilup: expression 1: ok (range lint)
```

Exit status: 0.

## Example 2

```
$ xilup sample2.txt
xilup: expression 2: warn (range lint)
```

Exit status: 1.

## Example 3

```
$ xilup sample3.txt
xilup: expression 3: fix (range lint)
```

Exit status: 1.

