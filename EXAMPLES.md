# viquq examples

Worked examples for viquq: each one shows a small input with a subnet lint problem and the exact report it produces.

## Example 1

```
$ viquq sample1.txt
viquq: record 1: ok (subnet lint)
```

Exit status: 0.

## Example 2

```
$ viquq sample2.txt
viquq: record 2: warn (subnet lint)
```

Exit status: 1.

## Example 3

```
$ viquq sample3.txt
viquq: record 3: fix (subnet lint)
```

Exit status: 1.

