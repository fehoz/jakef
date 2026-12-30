# xaluh examples

Worked examples for xaluh: each one shows a small input with a jitter fix problem and the exact report it produces.

## Example 1

```
$ xaluh sample1.txt
xaluh: expression 1: ok (jitter fix)
```

Exit status: 0.

## Example 2

```
$ xaluh sample2.txt
xaluh: expression 2: fix (jitter fix)
```

Exit status: 1.

## Example 3

```
$ xaluh sample3.txt
xaluh: expression 3: warn (jitter fix)
```

Exit status: 1.

