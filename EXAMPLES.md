# rexak examples

Worked examples for rexak: each one shows a small input with a json scan problem and the exact report it produces.

## Example 1

```
$ rexak sample1.txt
rexak: line 1: ok (json scan)
```

Exit status: 0.

## Example 2

```
$ rexak sample2.txt
rexak: line 2: ok (json scan)
```

Exit status: 0.

## Example 3

```
$ rexak sample3.txt
rexak: line 3: fix (json scan)
```

Exit status: 1.

