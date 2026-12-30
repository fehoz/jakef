# voher examples

Worked examples for voher: each one shows a small input with a export lint problem and the exact report it produces.

## Example 1

```
$ voher sample1.txt
voher: variable 1: fix (export lint)
```

Exit status: 1.

## Example 2

```
$ voher sample2.txt
voher: variable 2: ok (export lint)
```

Exit status: 0.

## Example 3

```
$ voher sample3.txt
voher: variable 3: fix (export lint)
```

Exit status: 1.

