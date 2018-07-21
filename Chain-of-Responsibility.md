Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Chain of Responsibility pattern?

Simply definition in here:

- By using this class design pattern, user can create a chain of classes which continue to call next class's method to an end condition.

## How to show by C?

Only create list of function pointer data. This data contains userdata ctx, so user can set user data.

Please see here (Japanese website) more detail.

Please see [here](https://qiita.com/developer-kikikaikai/items/8a954edd6d446737bbc9) (Japanese website) more detail.

## design

### Class

Base image:
<img width="1325" alt="chain_of_responsibility.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/26debf0f-cf9e-d93d-5080-574a3845a4e8.png">

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/chain__of__responsibility_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/chain_of_responsibility/include/chain_of_responsibility.h)

### How to use:

1. `cor_add_function` to add a function pointer. The function definition is a `chain_func`.
2. When call `cor_call`, this library call registered functions from head(first add). At that time, if function response `CoR_RETURN`, it doesn't finish to call chain-functions.
3. You can remove function(which is not used now) by using `cor_remove_function` or `cor_remove_chain_element_part`.
4. To stop using all, call `cor_clear` to clear all.

A chain is managed by id at `cor_add_function`.

### sample:

Please see [test code](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/chain_of_responsibility/test/main.c) to use it.

Ex:

In this case, the `ID_TEST1` id's chain has function_1st-function_4th in this order.
(To call cor_add_function).
After that, you can call chain functions by calling cor_call with `ID_TEST1`.

Calling cor_call with `ID_TEST1` is same to call 
function_1st->function_2nd->function_3rd->function_4th.

```C
int test_add_call_onename() {
	int values[MAX];
	int name =ID_TEST1;
	chain_func funcs[MAX]={function_1st, function_2nd, function_3rd, function_4th};

	int i=0;
	ctx_g=0;
	for(i=0;i<MAX;i++) {
		if(!cor_add_function(name, funcs[i], &ctx_g)) {
			ERRLOG("add %d func failed\n", i);
			return -1;
		}
	}

	memset(values, 0, sizeof(values));

	//try call!
	cor_call(name, values);
}
```

# Operating environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)