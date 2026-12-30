# duhub examples

Worked examples for duhub: each one shows a small input with a ansi count problem and the exact report it produces.

## Example 1

```
$ duhub sample1.txt
duhub: line 1: warn (ansi count)
```

Exit status: 1.

## Example 2

```
$ duhub sample2.txt
duhub: line 2: warn (ansi count)
```

Exit status: 1.

## Example 3

```
$ duhub sample3.txt
duhub: line 3: ok (ansi count)
```

Exit status: 0.

