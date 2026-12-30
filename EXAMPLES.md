# qotev examples

Worked examples for qotev: each one shows a small input with a unused lint problem and the exact report it produces.

## Example 1

```
$ qotev sample1.txt
qotev: variable 1: ok (unused lint)
```

Exit status: 0.

## Example 2

```
$ qotev sample2.txt
qotev: variable 2: ok (unused lint)
```

Exit status: 0.

## Example 3

```
$ qotev sample3.txt
qotev: variable 3: warn (unused lint)
```

Exit status: 1.

