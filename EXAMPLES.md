# gubaz examples

Worked examples for gubaz: each one shows a small input with a seq audit problem and the exact report it produces.

## Example 1

```
$ gubaz sample1.txt
gubaz: statement 1: ok (seq audit)
```

Exit status: 0.

## Example 2

```
$ gubaz sample2.txt
gubaz: statement 2: warn (seq audit)
```

Exit status: 1.

## Example 3

```
$ gubaz sample3.txt
gubaz: statement 3: ok (seq audit)
```

Exit status: 0.

