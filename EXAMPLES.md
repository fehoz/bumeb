# bumeb examples

Worked examples for bumeb: each one shows a small input with a ts parse problem and the exact report it produces.

## Example 1

```
$ bumeb sample1.txt
bumeb: line 1: ok (ts parse)
```

Exit status: 0.

## Example 2

```
$ bumeb sample2.txt
bumeb: line 2: fix (ts parse)
```

Exit status: 1.

## Example 3

```
$ bumeb sample3.txt
bumeb: line 3: warn (ts parse)
```

Exit status: 1.

