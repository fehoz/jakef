# vucuj examples

Worked examples for vucuj: each one shows a small input with a time fix problem and the exact report it produces.

## Example 1

```
$ vucuj sample1.txt
vucuj: line 1: fix (time fix)
```

Exit status: 1.

## Example 2

```
$ vucuj sample2.txt
vucuj: line 2: ok (time fix)
```

Exit status: 0.

## Example 3

```
$ vucuj sample3.txt
vucuj: line 3: warn (time fix)
```

Exit status: 1.

