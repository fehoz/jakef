# wovor examples

Worked examples for wovor: each one shows a small input with a json lint problem and the exact report it produces.

## Example 1

```
$ wovor sample1.txt
wovor: line 1: warn (json lint)
```

Exit status: 1.

## Example 2

```
$ wovor sample2.txt
wovor: line 2: warn (json lint)
```

Exit status: 1.

## Example 3

```
$ wovor sample3.txt
wovor: line 3: fix (json lint)
```

Exit status: 1.

