# rodum examples

Worked examples for rodum: each one shows a small input with a bogon count problem and the exact report it produces.

## Example 1

```
$ rodum sample1.txt
rodum: record 1: fix (bogon count)
```

Exit status: 1.

## Example 2

```
$ rodum sample2.txt
rodum: record 2: warn (bogon count)
```

Exit status: 1.

## Example 3

```
$ rodum sample3.txt
rodum: record 3: ok (bogon count)
```

Exit status: 0.

