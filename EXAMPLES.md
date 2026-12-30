# reref examples

Worked examples for reref: each one shows a small input with a zero diff problem and the exact report it produces.

## Example 1

```
$ reref sample1.txt
reref: string 1: fix (zero diff)
```

Exit status: 1.

## Example 2

```
$ reref sample2.txt
reref: string 2: ok (zero diff)
```

Exit status: 0.

## Example 3

```
$ reref sample3.txt
reref: string 3: warn (zero diff)
```

Exit status: 1.

