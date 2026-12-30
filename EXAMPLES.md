# vopik examples

Worked examples for vopik: each one shows a small input with a srv count problem and the exact report it produces.

## Example 1

```
$ vopik sample1.txt
vopik: record 1: ok (srv count)
```

Exit status: 0.

## Example 2

```
$ vopik sample2.txt
vopik: record 2: fix (srv count)
```

Exit status: 1.

## Example 3

```
$ vopik sample3.txt
vopik: record 3: warn (srv count)
```

Exit status: 1.

