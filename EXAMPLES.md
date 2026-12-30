# jusoq examples

Worked examples for jusoq: each one shows a small input with a spf scan problem and the exact report it produces.

## Example 1

```
$ jusoq sample1.txt
jusoq: record 1: ok (spf scan)
```

Exit status: 0.

## Example 2

```
$ jusoq sample2.txt
jusoq: record 2: warn (spf scan)
```

Exit status: 1.

## Example 3

```
$ jusoq sample3.txt
jusoq: record 3: fix (spf scan)
```

Exit status: 1.

