# fanak examples

Worked examples for fanak: each one shows a small input with a cors audit problem and the exact report it produces.

## Example 1

```
$ fanak sample1.txt
fanak: request 1: ok (cors audit)
```

Exit status: 0.

## Example 2

```
$ fanak sample2.txt
fanak: request 2: ok (cors audit)
```

Exit status: 0.

## Example 3

```
$ fanak sample3.txt
fanak: request 3: warn (cors audit)
```

Exit status: 1.

