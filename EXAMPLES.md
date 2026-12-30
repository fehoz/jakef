# pelur examples

Worked examples for pelur: each one shows a small input with a vacuum lint problem and the exact report it produces.

## Example 1

```
$ pelur sample1.txt
pelur: statement 1: warn (vacuum lint)
```

Exit status: 1.

## Example 2

```
$ pelur sample2.txt
pelur: statement 2: fix (vacuum lint)
```

Exit status: 1.

## Example 3

```
$ pelur sample3.txt
pelur: statement 3: ok (vacuum lint)
```

Exit status: 0.

