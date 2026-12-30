# faqod examples

Worked examples for faqod: each one shows a small input with a err stats problem and the exact report it produces.

## Example 1

```
$ faqod sample1.txt
faqod: line 1: warn (err stats)
```

Exit status: 1.

## Example 2

```
$ faqod sample2.txt
faqod: line 2: ok (err stats)
```

Exit status: 0.

## Example 3

```
$ faqod sample3.txt
faqod: line 3: fix (err stats)
```

Exit status: 1.

