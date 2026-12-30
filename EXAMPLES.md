# hebow examples

Worked examples for hebow: each one shows a small input with a etag stats problem and the exact report it produces.

## Example 1

```
$ hebow sample1.txt
hebow: digest 1: ok (etag stats)
```

Exit status: 0.

## Example 2

```
$ hebow sample2.txt
hebow: digest 2: ok (etag stats)
```

Exit status: 0.

## Example 3

```
$ hebow sample3.txt
hebow: digest 3: warn (etag stats)
```

Exit status: 1.

