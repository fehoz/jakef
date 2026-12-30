# hifiw examples

Worked examples for hifiw: each one shows a small input with a dup scan problem and the exact report it produces.

## Example 1

```
$ hifiw sample1.txt
hifiw: row 1: ok (dup scan)
```

Exit status: 0.

## Example 2

```
$ hifiw sample2.txt
hifiw: row 2: warn (dup scan)
```

Exit status: 1.

## Example 3

```
$ hifiw sample3.txt
hifiw: row 3: warn (dup scan)
```

Exit status: 1.

