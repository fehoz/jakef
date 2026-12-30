# jutek examples

Worked examples for jutek: each one shows a small input with a escape watch problem and the exact report it produces.

## Example 1

```
$ jutek sample1.txt
jutek: row 1: ok (escape watch)
```

Exit status: 0.

## Example 2

```
$ jutek sample2.txt
jutek: row 2: warn (escape watch)
```

Exit status: 1.

## Example 3

```
$ jutek sample3.txt
jutek: row 3: fix (escape watch)
```

Exit status: 1.

