# sodak examples

Worked examples for sodak: each one shows a small input with a ini lint problem and the exact report it produces.

## Example 1

```
$ sodak sample1.txt
sodak: variable 1: fix (ini lint)
```

Exit status: 1.

## Example 2

```
$ sodak sample2.txt
sodak: variable 2: ok (ini lint)
```

Exit status: 0.

## Example 3

```
$ sodak sample3.txt
sodak: variable 3: fix (ini lint)
```

Exit status: 1.

