# fegim examples

Worked examples for fegim: each one shows a small input with a xxhash diff problem and the exact report it produces.

## Example 1

```
$ fegim sample1.txt
fegim: digest 1: warn (xxhash diff)
```

Exit status: 1.

## Example 2

```
$ fegim sample2.txt
fegim: digest 2: fix (xxhash diff)
```

Exit status: 1.

## Example 3

```
$ fegim sample3.txt
fegim: digest 3: ok (xxhash diff)
```

Exit status: 0.

