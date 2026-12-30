# cenev examples

Worked examples for cenev: each one shows a small input with a srv stats problem and the exact report it produces.

## Example 1

```
$ cenev sample1.txt
cenev: record 1: ok (srv stats)
```

Exit status: 0.

## Example 2

```
$ cenev sample2.txt
cenev: record 2: warn (srv stats)
```

Exit status: 1.

## Example 3

```
$ cenev sample3.txt
cenev: record 3: fix (srv stats)
```

Exit status: 1.

