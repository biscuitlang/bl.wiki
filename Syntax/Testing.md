## #test
#### since 0.3.2

Unit testing is directly supported by Biscuit compiler. Unit test case can be declared with `#test` keyword
and all tests in assembly can be executed with `-run-tests` compiler option. Unit tests are not included in
runtime application.


```rust
#test "this is my amazing test" {
  a := 0;
  assert(a == 0);
};
```

```bash
$ blc -no-bin -run-tests test.bl
compiler version: 0.3.2
compile assembly: test

running test cases:
[  OK  ] test.bl:3 this is my amazing test
testing done

compiled 222 lines in 0.014481 seconds
done
```
