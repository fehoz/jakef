# wakiq examples

Worked examples for wakiq: each one shows a small input with a unicode audit problem and the exact report it produces.

## Example 1

```
$ wakiq sample1.txt
wakiq: string 1: warn (unicode audit)
```

Exit status: 1.

## Example 2

```
$ wakiq sample2.txt
wakiq: string 2: warn (unicode audit)
```

Exit status: 1.

## Example 3

```
$ wakiq sample3.txt
wakiq: string 3: fix (unicode audit)
```

Exit status: 1.

