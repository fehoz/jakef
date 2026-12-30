# xelug examples

Worked examples for xelug: each one shows a small input with a crc32 summary problem and the exact report it produces.

## Example 1

```
$ xelug sample1.txt
xelug: digest 1: ok (crc32 summary)
```

Exit status: 0.

## Example 2

```
$ xelug sample2.txt
xelug: digest 2: ok (crc32 summary)
```

Exit status: 0.

## Example 3

```
$ xelug sample3.txt
xelug: digest 3: warn (crc32 summary)
```

Exit status: 1.

