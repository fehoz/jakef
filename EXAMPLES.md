# doqaf examples

Worked examples for doqaf: each one shows a small input with a escape audit problem and the exact report it produces.

## Example 1

```
$ doqaf sample1.txt
doqaf: row 1: warn (escape audit)
```

Exit status: 1.

## Example 2

```
$ doqaf sample2.txt
doqaf: row 2: warn (escape audit)
```

Exit status: 1.

## Example 3

```
$ doqaf sample3.txt
doqaf: row 3: ok (escape audit)
```

Exit status: 0.

