# sukav examples

Worked examples for sukav: each one shows a small input with a bool lint problem and the exact report it produces.

## Example 1

```
$ sukav sample1.txt
sukav: variable 1: ok (bool lint)
```

Exit status: 0.

## Example 2

```
$ sukav sample2.txt
sukav: variable 2: warn (bool lint)
```

Exit status: 1.

## Example 3

```
$ sukav sample3.txt
sukav: variable 3: warn (bool lint)
```

Exit status: 1.

