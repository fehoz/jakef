# zezow examples

Worked examples for zezow: each one shows a small input with a crc report problem and the exact report it produces.

## Example 1

```
$ zezow sample1.txt
zezow: digest 1: ok (crc report)
```

Exit status: 0.

## Example 2

```
$ zezow sample2.txt
zezow: digest 2: fix (crc report)
```

Exit status: 1.

## Example 3

```
$ zezow sample3.txt
zezow: digest 3: fix (crc report)
```

Exit status: 1.

