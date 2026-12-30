# nifin examples

Worked examples for nifin: each one shows a small input with a status audit problem and the exact report it produces.

## Example 1

```
$ nifin sample1.txt
nifin: line 1: fix (status audit)
```

Exit status: 1.

## Example 2

```
$ nifin sample2.txt
nifin: line 2: ok (status audit)
```

Exit status: 0.

## Example 3

```
$ nifin sample3.txt
nifin: line 3: fix (status audit)
```

Exit status: 1.

