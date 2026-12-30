# cuvaj examples

Worked examples for cuvaj: each one shows a small input with a pbkdf audit problem and the exact report it produces.

## Example 1

```
$ cuvaj sample1.txt
cuvaj: digest 1: ok (pbkdf audit)
```

Exit status: 0.

## Example 2

```
$ cuvaj sample2.txt
cuvaj: digest 2: warn (pbkdf audit)
```

Exit status: 1.

## Example 3

```
$ cuvaj sample3.txt
cuvaj: digest 3: ok (pbkdf audit)
```

Exit status: 0.

