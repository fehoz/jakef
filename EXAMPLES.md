# mecum examples

Worked examples for mecum: each one shows a small input with a crc32 diff problem and the exact report it produces.

## Example 1

```
$ mecum sample1.txt
mecum: digest 1: ok (crc32 diff)
```

Exit status: 0.

## Example 2

```
$ mecum sample2.txt
mecum: digest 2: fix (crc32 diff)
```

Exit status: 1.

## Example 3

```
$ mecum sample3.txt
mecum: digest 3: warn (crc32 diff)
```

Exit status: 1.

