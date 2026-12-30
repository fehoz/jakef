# sigov examples

Worked examples for sigov: each one shows a small input with a sort score problem and the exact report it produces.

## Example 1

```
$ sigov sample1.txt
sigov: document 1: warn (sort score)
```

Exit status: 1.

## Example 2

```
$ sigov sample2.txt
sigov: document 2: ok (sort score)
```

Exit status: 0.

## Example 3

```
$ sigov sample3.txt
sigov: document 3: fix (sort score)
```

Exit status: 1.

