Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Flyweight pattern?

Simply definition in here:

- By using this class design pattern, user can reuse a same instance if it satisfy the equivalent condition.

## How to show by C?

- Create FlyweightFactory class instance by using new API with constructor/equal operand etc.
- To use equal operand method, this library decide this constructor's class is already created or not at get API.

Please see [here](https://qiita.com/developer-kikikaikai/items/3e4e950dd1ebd20508d7) (Japanese website) more detail.

## design

### Class

<img width="1312" alt="flyweight_jp.png" src="https://github.com/developer-kikikaikai/design_pattern_for_c_doc/blob/master/base_classdesign/flyweight.png">

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/flyweight_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/flyweight/include/flyweight.h)

### How to use:

1. Register class and create `FlyweightFactory` class instance to call `flyweight_factory_new`.(`equall_operand` use an equivalence decision. If `equall_operand` always return 1, this is Singleton).
2. Get instance of class by using `flyweight_get`. Library compare a request class instance (related to constructor parameter) and created instance by using `equall_operand`. If there are same, library return same instance. Otherwise library create, store and return new instance.
3. After using instances, please call `flyweight_factory_free` to free instance.
4. You can set instance data by using `flyweight_set` if you want.

#### sample

Please see [test_methodsclass.c](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/flyweight/test/test_methodsclass.c).

class member is id and name.

```C:test_methodsclass.c
struct testclass1_input {
	int id;
	char *name;
};
```

And there are two equall operand. `equall_operand_onlyid` and `equall_operand_member`.

- `FlyweightFactory` with `equall_operand_member` => same instance means "all member is same".
- `FlyweightFactory` with `equall_operand_onlyid` => same instance means "only id is same".

test_methodsclass.c is test code for checking those two cases.

### Other: Singleton

You can use `Singleton` to call `flyweight_factory_new` with `equall_operand` which always return 1.

### Operating environment

Support Linux

I check:
- Ubuntu 18.04 Desktop
- Ubuntu 14.04 Desktop
- Cent OS 7.5.1804