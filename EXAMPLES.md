# zavov examples

Worked examples for zavov: each one shows a small input with a token scan problem and the exact report it produces.

## Example 1

```
$ zavov sample1.txt
zavov: digest 1: fix (token scan)
```

Exit status: 1.

## Example 2

```
$ zavov sample2.txt
zavov: digest 2: warn (token scan)
```

Exit status: 1.

## Example 3

```
$ zavov sample3.txt
zavov: digest 3: ok (token scan)
```

Exit status: 0.

