# kakow examples

Worked examples for kakow: each one shows a small input with a crc32 fix problem and the exact report it produces.

## Example 1

```
$ kakow sample1.txt
kakow: digest 1: fix (crc32 fix)
```

Exit status: 1.

## Example 2

```
$ kakow sample2.txt
kakow: digest 2: ok (crc32 fix)
```

Exit status: 0.

## Example 3

```
$ kakow sample3.txt
kakow: digest 3: fix (crc32 fix)
```

Exit status: 1.

