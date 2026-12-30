# giqor examples

Worked examples for giqor: each one shows a small input with a retry lint problem and the exact report it produces.

## Example 1

```
$ giqor sample1.txt
giqor: request 1: ok (retry lint)
```

Exit status: 0.

## Example 2

```
$ giqor sample2.txt
giqor: request 2: fix (retry lint)
```

Exit status: 1.

## Example 3

```
$ giqor sample3.txt
giqor: request 3: warn (retry lint)
```

Exit status: 1.

