# wakov examples

Worked examples for wakov: each one shows a small input with a salt count problem and the exact report it produces.

## Example 1

```
$ wakov sample1.txt
wakov: digest 1: ok (salt count)
```

Exit status: 0.

## Example 2

```
$ wakov sample2.txt
wakov: digest 2: fix (salt count)
```

Exit status: 1.

## Example 3

```
$ wakov sample3.txt
wakov: digest 3: fix (salt count)
```

Exit status: 1.

