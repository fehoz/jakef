# daqew examples

Worked examples for daqew: each one shows a small input with a header lint problem and the exact report it produces.

## Example 1

```
$ daqew sample1.txt
daqew: row 1: warn (header lint)
```

Exit status: 1.

## Example 2

```
$ daqew sample2.txt
daqew: row 2: warn (header lint)
```

Exit status: 1.

## Example 3

```
$ daqew sample3.txt
daqew: row 3: fix (header lint)
```

Exit status: 1.

