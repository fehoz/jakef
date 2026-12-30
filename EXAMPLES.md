# vajeh examples

Worked examples for vajeh: each one shows a small input with a mime diff problem and the exact report it produces.

## Example 1

```
$ vajeh sample1.txt
vajeh: request 1: fix (mime diff)
```

Exit status: 1.

## Example 2

```
$ vajeh sample2.txt
vajeh: request 2: ok (mime diff)
```

Exit status: 0.

## Example 3

```
$ vajeh sample3.txt
vajeh: request 3: warn (mime diff)
```

Exit status: 1.

