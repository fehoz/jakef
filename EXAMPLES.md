# ritig examples

Worked examples for ritig: each one shows a small input with a schema lint problem and the exact report it produces.

## Example 1

```
$ ritig sample1.txt
ritig: document 1: ok (schema lint)
```

Exit status: 0.

## Example 2

```
$ ritig sample2.txt
ritig: document 2: warn (schema lint)
```

Exit status: 1.

## Example 3

```
$ ritig sample3.txt
ritig: document 3: ok (schema lint)
```

Exit status: 0.

