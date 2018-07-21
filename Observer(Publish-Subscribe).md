Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Observer(Publish Subscribe) pattern?

Simply definition in here:

- By using this class design pattern, user can notify from the Publisher to Subscribers easily.

## How to show by C?

- Create API for `Publisher` and `Subscriber`.
- `Publisher` create publish instance into this library
- `Subscriber` subscribe information to publisher throw this library.
- `Publisher` publish event notification and `Subscriber`s receive it.

Please see [here](https://qiita.com/developer-kikikaikai/items/3dc3be0e09da449df7fd) (Japanese website) more detail.

## design

### Class

<img width="1000" alt="Subscribe.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/08c6d4cd-8abc-42b2-8fde-f55ef7c29c5e.png">

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/publisher_8h.html).Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/publisher/include/publisher.h)

### How to use:

1. Publisher call `publisher_new` with number of publish instance (instance is into library).
2. Subscriber subscribe notify API and type by `publisher_subscribe`. (Choose publish instance by content_id)
3. Publisher publish event by `publisher_publish`. This library calls notify APIs which has same type.
4. Finally, remove all instance by `publisher_free`.

### sample:

Please see [testcode](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/publisher/test/main.c).

At first, create publish instance.

```C
publisher_new(MAX_PUBLISHERTE)
```

Next, subscribe API. In this case, subscriber subscribe PULISH_CONTENT_FOR_NORMAL with test_notifyX and type NTYPE (You can use OR type).

```C
#define NTYPE(slide) (0x01)<<(slide)
...

	if(publisher_subscribe(PULISH_CONTENT_FOR_NORMAL, NTYPE(1), test_notify1, NULL) == NULL) {
		printf("####failed to add test_notify1 subscribe\n");
		return -1;
	}

	if(publisher_subscribe(PULISH_CONTENT_FOR_NORMAL, NTYPE(2), test_notify2, NULL) == NULL) {
		printf("####failed to add test_notify2 subscribe\n");
		return -1;
	}

	if(publisher_subscribe(PULISH_CONTENT_FOR_NORMAL, NTYPE(3), test_notify3, NULL) == NULL) {
		printf("####failed to add test_notify3 subscribe\n");
		return -1;
	}
```

After that, notify event by `publisher_publish`.

```C
	int i=0;
	for(i=0;i<CHECK_TYPE_MAX;i++) {
		publisher_publish(PULISH_CONTENT_FOR_NORMAL, i, &current_data);
	}
```

### Operationg environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)