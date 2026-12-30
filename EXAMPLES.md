# wasut examples

Worked examples for wasut: each one shows a small input with a crc stats problem and the exact report it produces.

## Example 1

```
$ wasut sample1.txt
wasut: digest 1: warn (crc stats)
```

Exit status: 1.

## Example 2

```
$ wasut sample2.txt
wasut: digest 2: ok (crc stats)
```

Exit status: 0.

## Example 3

```
$ wasut sample3.txt
wasut: digest 3: fix (crc stats)
```

Exit status: 1.

