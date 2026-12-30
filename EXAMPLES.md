# fiwiv examples

Worked examples for fiwiv: each one shows a small input with a indent lint problem and the exact report it produces.

## Example 1

```
$ fiwiv sample1.txt
fiwiv: string 1: ok (indent lint)
```

Exit status: 0.

## Example 2

```
$ fiwiv sample2.txt
fiwiv: string 2: fix (indent lint)
```

Exit status: 1.

## Example 3

```
$ fiwiv sample3.txt
fiwiv: string 3: ok (indent lint)
```

Exit status: 0.

