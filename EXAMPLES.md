# xikuz examples

Worked examples for xikuz: each one shows a small input with a nonce stats problem and the exact report it produces.

## Example 1

```
$ xikuz sample1.txt
xikuz: digest 1: ok (nonce stats)
```

Exit status: 0.

## Example 2

```
$ xikuz sample2.txt
xikuz: digest 2: warn (nonce stats)
```

Exit status: 1.

## Example 3

```
$ xikuz sample3.txt
xikuz: digest 3: fix (nonce stats)
```

Exit status: 1.

