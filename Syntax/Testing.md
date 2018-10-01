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

main : fn () s32 {
  // unit test can be nested into other functions
  #test "this is my amazing nested test" {
    a := 0;
    assert(a != 0);
  };

  return 0;
};
```

```console
$ blc -no-bin -run-tests test.bl
compiler version: 0.3.2
compile assembly: test

running test cases:
[  OK  ] test.bl:1 this is my amazing test
error: assertion failed in /home/travis/Develop/bl/tests/test.bl:10
[ FAIL ] test.bl:8 this is my amazing nested test
testing done

compiled 230 lines in 0.020836 seconds
done
```
