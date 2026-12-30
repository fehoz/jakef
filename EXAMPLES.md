# zocuw examples

Worked examples for zocuw: each one shows a small input with a unicode lint problem and the exact report it produces.

## Example 1

```
$ zocuw sample1.txt
zocuw: string 1: warn (unicode lint)
```

Exit status: 1.

## Example 2

```
$ zocuw sample2.txt
zocuw: string 2: warn (unicode lint)
```

Exit status: 1.

## Example 3

```
$ zocuw sample3.txt
zocuw: string 3: fix (unicode lint)
```

Exit status: 1.

