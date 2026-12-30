# corov examples

Worked examples for corov: each one shows a small input with a width count problem and the exact report it produces.

## Example 1

```
$ corov sample1.txt
corov: row 1: fix (width count)
```

Exit status: 1.

## Example 2

```
$ corov sample2.txt
corov: row 2: ok (width count)
```

Exit status: 0.

## Example 3

```
$ corov sample3.txt
corov: row 3: warn (width count)
```

Exit status: 1.

