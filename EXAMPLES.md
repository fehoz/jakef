# dazaz examples

Worked examples for dazaz: each one shows a small input with a crc scan problem and the exact report it produces.

## Example 1

```
$ dazaz sample1.txt
dazaz: digest 1: ok (crc scan)
```

Exit status: 0.

## Example 2

```
$ dazaz sample2.txt
dazaz: digest 2: fix (crc scan)
```

Exit status: 1.

## Example 3

```
$ dazaz sample3.txt
dazaz: digest 3: ok (crc scan)
```

Exit status: 0.

