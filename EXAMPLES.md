# higir examples

Worked examples for higir: each one shows a small input with a lease watch problem and the exact report it produces.

## Example 1

```
$ higir sample1.txt
higir: expression 1: ok (lease watch)
```

Exit status: 0.

## Example 2

```
$ higir sample2.txt
higir: expression 2: fix (lease watch)
```

Exit status: 1.

## Example 3

```
$ higir sample3.txt
higir: expression 3: warn (lease watch)
```

Exit status: 1.

