# pexud examples

Worked examples for pexud: each one shows a small input with a zero lint problem and the exact report it produces.

## Example 1

```
$ pexud sample1.txt
pexud: string 1: fix (zero lint)
```

Exit status: 1.

## Example 2

```
$ pexud sample2.txt
pexud: string 2: ok (zero lint)
```

Exit status: 0.

## Example 3

```
$ pexud sample3.txt
pexud: string 3: warn (zero lint)
```

Exit status: 1.

