# nihuh examples

Worked examples for nihuh: each one shows a small input with a secret lint problem and the exact report it produces.

## Example 1

```
$ nihuh sample1.txt
nihuh: variable 1: fix (secret lint)
```

Exit status: 1.

## Example 2

```
$ nihuh sample2.txt
nihuh: variable 2: warn (secret lint)
```

Exit status: 1.

## Example 3

```
$ nihuh sample3.txt
nihuh: variable 3: warn (secret lint)
```

Exit status: 1.

