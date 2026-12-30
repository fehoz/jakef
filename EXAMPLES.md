# wavit examples

Worked examples for wavit: each one shows a small input with a auth audit problem and the exact report it produces.

## Example 1

```
$ wavit sample1.txt
wavit: request 1: ok (auth audit)
```

Exit status: 0.

## Example 2

```
$ wavit sample2.txt
wavit: request 2: fix (auth audit)
```

Exit status: 1.

## Example 3

```
$ wavit sample3.txt
wavit: request 3: warn (auth audit)
```

Exit status: 1.

