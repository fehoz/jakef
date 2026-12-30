# nenic examples

Worked examples for nenic: each one shows a small input with a dotenv report problem and the exact report it produces.

## Example 1

```
$ nenic sample1.txt
nenic: variable 1: ok (dotenv report)
```

Exit status: 0.

## Example 2

```
$ nenic sample2.txt
nenic: variable 2: warn (dotenv report)
```

Exit status: 1.

## Example 3

```
$ nenic sample3.txt
nenic: variable 3: fix (dotenv report)
```

Exit status: 1.

