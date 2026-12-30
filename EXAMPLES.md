# qumiw examples

Worked examples for qumiw: each one shows a small input with a xxhash lint problem and the exact report it produces.

## Example 1

```
$ qumiw sample1.txt
qumiw: digest 1: ok (xxhash lint)
```

Exit status: 0.

## Example 2

```
$ qumiw sample2.txt
qumiw: digest 2: warn (xxhash lint)
```

Exit status: 1.

## Example 3

```
$ qumiw sample3.txt
qumiw: digest 3: warn (xxhash lint)
```

Exit status: 1.

