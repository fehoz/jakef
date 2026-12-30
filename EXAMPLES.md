# kusij examples

Worked examples for kusij: each one shows a small input with a rate diff problem and the exact report it produces.

## Example 1

```
$ kusij sample1.txt
kusij: request 1: ok (rate diff)
```

Exit status: 0.

## Example 2

```
$ kusij sample2.txt
kusij: request 2: warn (rate diff)
```

Exit status: 1.

## Example 3

```
$ kusij sample3.txt
kusij: request 3: fix (rate diff)
```

Exit status: 1.

