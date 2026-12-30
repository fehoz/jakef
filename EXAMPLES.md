# gasag examples

Worked examples for gasag: each one shows a small input with a crc32 audit problem and the exact report it produces.

## Example 1

```
$ gasag sample1.txt
gasag: digest 1: fix (crc32 audit)
```

Exit status: 1.

## Example 2

```
$ gasag sample2.txt
gasag: digest 2: fix (crc32 audit)
```

Exit status: 1.

## Example 3

```
$ gasag sample3.txt
gasag: digest 3: warn (crc32 audit)
```

Exit status: 1.

