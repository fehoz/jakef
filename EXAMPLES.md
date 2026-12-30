# feqer examples

Worked examples for feqer: each one shows a small input with a multiline guard problem and the exact report it produces.

## Example 1

```
$ feqer sample1.txt
feqer: variable 1: ok (multiline guard)
```

Exit status: 0.

## Example 2

```
$ feqer sample2.txt
feqer: variable 2: warn (multiline guard)
```

Exit status: 1.

## Example 3

```
$ feqer sample3.txt
feqer: variable 3: ok (multiline guard)
```

Exit status: 0.

