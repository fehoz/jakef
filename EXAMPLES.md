# rorid examples

Worked examples for rorid: each one shows a small input with a blake audit problem and the exact report it produces.

## Example 1

```
$ rorid sample1.txt
rorid: digest 1: warn (blake audit)
```

Exit status: 1.

## Example 2

```
$ rorid sample2.txt
rorid: digest 2: warn (blake audit)
```

Exit status: 1.

## Example 3

```
$ rorid sample3.txt
rorid: digest 3: fix (blake audit)
```

Exit status: 1.

