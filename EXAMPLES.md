# tacej examples

Worked examples for tacej: each one shows a small input with a bogon fix problem and the exact report it produces.

## Example 1

```
$ tacej sample1.txt
tacej: record 1: fix (bogon fix)
```

Exit status: 1.

## Example 2

```
$ tacej sample2.txt
tacej: record 2: warn (bogon fix)
```

Exit status: 1.

## Example 3

```
$ tacej sample3.txt
tacej: record 3: ok (bogon fix)
```

Exit status: 0.

