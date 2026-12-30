# butej examples

Worked examples for butej: each one shows a small input with a cidr fix problem and the exact report it produces.

## Example 1

```
$ butej sample1.txt
butej: record 1: fix (cidr fix)
```

Exit status: 1.

## Example 2

```
$ butej sample2.txt
butej: record 2: warn (cidr fix)
```

Exit status: 1.

## Example 3

```
$ butej sample3.txt
butej: record 3: ok (cidr fix)
```

Exit status: 0.

