# demov examples

Worked examples for demov: each one shows a small input with a time lint problem and the exact report it produces.

## Example 1

```
$ demov sample1.txt
demov: line 1: fix (time lint)
```

Exit status: 1.

## Example 2

```
$ demov sample2.txt
demov: line 2: fix (time lint)
```

Exit status: 1.

## Example 3

```
$ demov sample3.txt
demov: line 3: ok (time lint)
```

Exit status: 0.

