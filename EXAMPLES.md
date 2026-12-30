# rudez examples

Worked examples for rudez: each one shows a small input with a field audit problem and the exact report it produces.

## Example 1

```
$ rudez sample1.txt
rudez: line 1: fix (field audit)
```

Exit status: 1.

## Example 2

```
$ rudez sample2.txt
rudez: line 2: ok (field audit)
```

Exit status: 0.

## Example 3

```
$ rudez sample3.txt
rudez: line 3: warn (field audit)
```

Exit status: 1.

