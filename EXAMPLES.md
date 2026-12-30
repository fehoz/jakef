# bexud examples

Worked examples for bexud: each one shows a small input with a type diff problem and the exact report it produces.

## Example 1

```
$ bexud sample1.txt
bexud: row 1: ok (type diff)
```

Exit status: 0.

## Example 2

```
$ bexud sample2.txt
bexud: row 2: warn (type diff)
```

Exit status: 1.

## Example 3

```
$ bexud sample3.txt
bexud: row 3: fix (type diff)
```

Exit status: 1.

