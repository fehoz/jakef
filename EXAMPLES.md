# gavam examples

Worked examples for gavam: each one shows a small input with a blake fix problem and the exact report it produces.

## Example 1

```
$ gavam sample1.txt
gavam: digest 1: ok (blake fix)
```

Exit status: 0.

## Example 2

```
$ gavam sample2.txt
gavam: digest 2: warn (blake fix)
```

Exit status: 1.

## Example 3

```
$ gavam sample3.txt
gavam: digest 3: fix (blake fix)
```

Exit status: 1.

