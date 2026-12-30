# pojon examples

Worked examples for pojon: each one shows a small input with a salt audit problem and the exact report it produces.

## Example 1

```
$ pojon sample1.txt
pojon: digest 1: fix (salt audit)
```

Exit status: 1.

## Example 2

```
$ pojon sample2.txt
pojon: digest 2: ok (salt audit)
```

Exit status: 0.

## Example 3

```
$ pojon sample3.txt
pojon: digest 3: warn (salt audit)
```

Exit status: 1.

