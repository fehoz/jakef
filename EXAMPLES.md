# nimib examples

Worked examples for nimib: each one shows a small input with a unicode trace problem and the exact report it produces.

## Example 1

```
$ nimib sample1.txt
nimib: string 1: fix (unicode trace)
```

Exit status: 1.

## Example 2

```
$ nimib sample2.txt
nimib: string 2: ok (unicode trace)
```

Exit status: 0.

## Example 3

```
$ nimib sample3.txt
nimib: string 3: warn (unicode trace)
```

Exit status: 1.

