# samum examples

Worked examples for samum: each one shows a small input with a pragma guard problem and the exact report it produces.

## Example 1

```
$ samum sample1.txt
samum: statement 1: warn (pragma guard)
```

Exit status: 1.

## Example 2

```
$ samum sample2.txt
samum: statement 2: warn (pragma guard)
```

Exit status: 1.

## Example 3

```
$ samum sample3.txt
samum: statement 3: ok (pragma guard)
```

Exit status: 0.

