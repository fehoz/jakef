# xumen examples

Worked examples for xumen: each one shows a small input with a nonce summary problem and the exact report it produces.

## Example 1

```
$ xumen sample1.txt
xumen: digest 1: warn (nonce summary)
```

Exit status: 1.

## Example 2

```
$ xumen sample2.txt
xumen: digest 2: ok (nonce summary)
```

Exit status: 0.

## Example 3

```
$ xumen sample3.txt
xumen: digest 3: fix (nonce summary)
```

Exit status: 1.

