# vuxuh examples

Worked examples for vuxuh: each one shows a small input with a secret trace problem and the exact report it produces.

## Example 1

```
$ vuxuh sample1.txt
vuxuh: variable 1: warn (secret trace)
```

Exit status: 1.

## Example 2

```
$ vuxuh sample2.txt
vuxuh: variable 2: ok (secret trace)
```

Exit status: 0.

## Example 3

```
$ vuxuh sample3.txt
vuxuh: variable 3: fix (secret trace)
```

Exit status: 1.

