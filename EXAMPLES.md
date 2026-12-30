# jimus examples

Worked examples for jimus: each one shows a small input with a xxhash watch problem and the exact report it produces.

## Example 1

```
$ jimus sample1.txt
jimus: digest 1: ok (xxhash watch)
```

Exit status: 0.

## Example 2

```
$ jimus sample2.txt
jimus: digest 2: fix (xxhash watch)
```

Exit status: 1.

## Example 3

```
$ jimus sample3.txt
jimus: digest 3: ok (xxhash watch)
```

Exit status: 0.

