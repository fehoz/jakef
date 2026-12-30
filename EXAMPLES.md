# sixux examples

Worked examples for sixux: each one shows a small input with a smart lint problem and the exact report it produces.

## Example 1

```
$ sixux sample1.txt
sixux: string 1: ok (smart lint)
```

Exit status: 0.

## Example 2

```
$ sixux sample2.txt
sixux: string 2: ok (smart lint)
```

Exit status: 0.

## Example 3

```
$ sixux sample3.txt
sixux: string 3: warn (smart lint)
```

Exit status: 1.

