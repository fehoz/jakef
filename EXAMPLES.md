# pugug examples

Worked examples for pugug: each one shows a small input with a header map problem and the exact report it produces.

## Example 1

```
$ pugug sample1.txt
pugug: row 1: warn (header map)
```

Exit status: 1.

## Example 2

```
$ pugug sample2.txt
pugug: row 2: ok (header map)
```

Exit status: 0.

## Example 3

```
$ pugug sample3.txt
pugug: row 3: fix (header map)
```

Exit status: 1.

