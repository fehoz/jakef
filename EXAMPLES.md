# hofom examples

Worked examples for hofom: each one shows a small input with a crc guard problem and the exact report it produces.

## Example 1

```
$ hofom sample1.txt
hofom: digest 1: fix (crc guard)
```

Exit status: 1.

## Example 2

```
$ hofom sample2.txt
hofom: digest 2: warn (crc guard)
```

Exit status: 1.

## Example 3

```
$ hofom sample3.txt
hofom: digest 3: ok (crc guard)
```

Exit status: 0.

