# Step 1
Download 'simpletest'. Include "simpletest.h" into you project.
# Step 2
Create cpp-file with test. You need using macros from "simpletest.h":
* S_NEW_TEST(name, descr) - create new test
* S_CHECK(expression) - check the expression, if is false then print warning
* S_REQUIRE(expression) - check the expression, if is false then exit from current test

``` cpp
S_NEW_TEST(MyTest, "first test")
{
    S_SECTION("testing equal (fail)") {
        S_CHECK(1 == 1);
        S_CHECK(1 == 2);
    }
    S_SECTION("testing equal")
    {
        int a = 11;
        S_CHECK(a == 11);
    }
}
```
