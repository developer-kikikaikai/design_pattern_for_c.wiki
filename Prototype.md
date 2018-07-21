Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Prototype?

Simply definition in here:

- By using this class design pattern, user can register prototype data and clone this data easy.

## How to show by C?

- Register base class instance and clone method to this library.
- When call clone, clone pointer by using the method.

Please see [here](https://qiita.com/developer-kikikaikai/items/be5539157f0dcd104ee9) (Japanese website) more detail.

## design

### Class

<img width="897" alt="prototype.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/917043d9-352b-bef5-577e-14ed1462e27c.png">

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/prototype_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/prototype/include/prototype.h)

### How to use:

1. Create `PrototypeManager` by `prototype_manager_new`.
2. Register prototype by `prototype_register` with methods(function pointer for clone/free/free_base(for free prototype at last).
3. Clone prototype by `prototype_clone`, and free it by `prototype_free`
4. Unregister `prototype_unregister` or free all by `prototype_manager_free`.

### sample

Please see [testcode](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/prototype/test/main.c).

At first, please `PrototypeManager`. The value 0 means thread unsafe, 1 is threadsafe.

```C
PrototypeManager manager = prototype_manager_new(0);
```

After that, register prototype. And call `prototype_clone` to clone data.

```C
	/**deep copy test **/
	test_msgdata_int_init(&basedata_int, 10);
	prototype_factory_method_t deep_method ={test_msgdata_deep_copy, test_msgdata_deep_free, test_msgdata_deep_free};
	PrototypeFactory deep_int_factory = prototype_register(manager, basedata_int, sizeof(test_msgdata), &deep_method);
	if(!deep_int_factory) {
		ERRORCASE
	}

	test_msgdata * clone_data = (test_msgdata *)prototype_clone(deep_int_factory);

```

This case, clone method is deep copy. So it is no care to relationship of master data.

```C
typedef struct test_msgdata{
	int type;
	union {
		char * string;
		int * value;
	} data;
}test_msgdata;

//deep copy. allocate new all data, and copy input parameter.
static void * test_msgdata_deep_copy(void * base, size_t base_length) {
	test_msgdata * msgdata = (test_msgdata *) base;
	void * clone_data = calloc(1, base_length);
	test_msgdata * clone_msg = (test_msgdata *)clone_data;

	clone_msg->type = msgdata->type;
	/*deep copy data*/
	if(clone_msg->type == TYPE_STRING) {
		clone_msg->data.string = calloc(1, strlen(msgdata->data.string) + 1);
		sprintf(clone_msg->data.string, "%s", msgdata->data.string);
	} else {
		clone_msg->data.value = calloc(1, sizeof(int));
		*clone_msg->data.value = *msgdata->data.value;
	}

	return clone_data;
}
```

### Operationg environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)