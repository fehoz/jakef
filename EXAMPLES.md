# nupor examples

Worked examples for nupor: each one shows a small input with a b64url audit problem and the exact report it produces.

## Example 1

```
$ nupor sample1.txt
nupor: digest 1: ok (b64url audit)
```

Exit status: 0.

## Example 2

```
$ nupor sample2.txt
nupor: digest 2: warn (b64url audit)
```

Exit status: 1.

## Example 3

```
$ nupor sample3.txt
nupor: digest 3: warn (b64url audit)
```

Exit status: 1.

