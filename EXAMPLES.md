# nitij examples

Worked examples for nitij: each one shows a small input with a ndjson scan problem and the exact report it produces.

## Example 1

```
$ nitij sample1.txt
nitij: document 1: ok (ndjson scan)
```

Exit status: 0.

## Example 2

```
$ nitij sample2.txt
nitij: document 2: warn (ndjson scan)
```

Exit status: 1.

## Example 3

```
$ nitij sample3.txt
nitij: document 3: fix (ndjson scan)
```

Exit status: 1.

