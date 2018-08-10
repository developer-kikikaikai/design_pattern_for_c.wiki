Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Threadpool pattern?

Simply definition in here:

- By using this class design pattern, user can reuse some threads smoothly.

## How to show by C?

For C, it's not better to use thread only as commands, it's better to wait event to use something.
And C have good function "File desctipror" to catch event.

So this library show Threadpool pattern as "File descriptor" event thread Load Balancer.
You can create base thread, and add many FD's in those threads.
You only have to create callback API related to FD.

Please see [here](https://qiita.com/developer-kikikaikai/items/3b9c3e8a89906e428d5a) (Japanese website) more detail.

## design

### Class

<img width="1000" alt="threadpool_v100.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/18efcfb8-e338-0397-d33b-4db4e30f0dff.png">

About TpoolEventIF, user a choose what plugin library do you want to use.
Current support:

- select
- epoll
- libevent
- libev

*Default:* order of libevent->epoll->select if exist libraries.

*Note:* libev plugin is GPL, so if you use libev plugin clearly, threadpool library's license changes GPL too.

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/event__threadpool_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/threadpool/include/event_threadpool.h)

### How to use:

1. Create `EventTPoolManager` class instance to call `event_tpool_manager_new`. This library create `thread_num` threads.
2. Add FD and callback API to call `event_tpool_add` or `event_tpool_add_thread`.
3. If you want to update callback API or other information, please use `event_tpool_update`.
4. After using FD, please call `event_tpool_del` before close it.
5. After using all, please call `event_tpool_manager_free`.

#### sample

Please see [test code](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/threadpool/test/main.c).
This sample use `socketpair` and `eventfd` to check FD event in `test_tpoll_standard` and `test_tpoll_fo_ownthread`.


At first, please create EventTPoolManager .

```C:main.c
	EventTPoolManager tpool = event_tpool_manager_new(3, 0, NULL);
```

After that, create fd and add event. eventflag can set or value of `EV_TPOOL_READ`, `EV_TPOOL_WRITE` and `EV_TPOOL_HUNGUP `.

```C:main.c
	for(int i=0;i<TESTDATA;i++) {
		socketpair(AF_UNIX, SOCK_DGRAM, 0, testdata[i].sockpair);
	}

...

	event_subscriber_t subscriber[TESTDATA]={
		{.fd = testdata[0].sockpair[SUBSCRIBER_FD], .eventflag=EV_TPOOL_READ, .event_callback = test_1},
		{.fd = testdata[1].sockpair[SUBSCRIBER_FD], .eventflag=EV_TPOOL_READ, .event_callback = test_2},
		{.fd = testdata[2].sockpair[SUBSCRIBER_FD], .eventflag=EV_TPOOL_READ, .event_callback = test_3},
		{.fd = testdata[3].sockpair[SUBSCRIBER_FD], .eventflag=EV_TPOOL_READ, .event_callback = test_4},
	};

	event_tpool_add_result_t tid[TESTDATA];
	for(int i=0; i<TESTDATA-1; i++) {
		printf("add[%d] fd:%d\n", i, subscriber[i].fd);
		tid[i] = event_tpool_add(tpool, &subscriber[i], &testdata[i]);
		if(tid[i].result < 0) {
			DEBUG_ERRPRINT("####Failed to call event_tpool_add[%d]\n", i);
			return -1;
		
		}
	}
```

Library will call `event_callback` if there is an event for FD.

```C:main.c
	//wait to add event
	//call write
	for(int i=0;i<TESTDATA;i++) {
		int tmp=0;
		tmp=write(testdata[i].sockpair[TEST_FD], &tmp, sizeof(tmp));
	}
	//called event_callback  on threads.
```

Note that you have to call `event_tpool_del` before close FD.

```C:main.c
	event_tpool_del(tpool, subscriber[0].fd);
	event_tpool_del(tpool, subscriber[2].fd);
	event_tpool_del(tpool, subscriber[3].fd);

	for(int i=0;i<TESTDATA;i++) {
		close(testdata[i].sockpair[0]);
		close(testdata[i].sockpair[1]);
	}
```

### Other:event algorithm 

You can choose event algorithm at new API.
Now support select, epoll, libevent and libev API.

If you use libevent, you have to install libevent (event2). 
apt install libevent-dev or compile by github code
https://github.com/libevent/libevent/tree/master/

If you use libev, you have to install libev4 (event2). 
apt install libev4

If you want to disable some plugins, please set `./configure --disable-threadpool-XXX`.

### Other:FD

- Currently, this library support under 4096 number FD.
- If you want to use many FDs, please change value of ulimits (default: 1024)

To use max num of fd, please update /etc/sysctl.conf

```
net.ipv4.tcp_max_syn_backlog = 8192
net.core.somaxconn=8192
```

and update /etc/security/limits.conf like

```
*    soft nofile 8192
*    hard nofile 8192
root soft nofile 8192
root hard nofile 8192
```

### Operating environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)