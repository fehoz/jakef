# durec examples

Worked examples for durec: each one shows a small input with a trace stats problem and the exact report it produces.

## Example 1

```
$ durec sample1.txt
durec: line 1: fix (trace stats)
```

Exit status: 1.

## Example 2

```
$ durec sample2.txt
durec: line 2: ok (trace stats)
```

Exit status: 0.

## Example 3

```
$ durec sample3.txt
durec: line 3: warn (trace stats)
```

Exit status: 1.

