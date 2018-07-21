Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is State and StateMachine?

Simply definition in here:

*State*
- By using this class design pattern, user always can use methods related to a state only change the state. (Don't need to care a relationship of states and methods after an initialization).

*StateMachine*
- By using this class design pattern, if user notify an event, an StateMachine calls methods related to a state only change the state of the StateMachine. (Don't need to care a relationship of states, methods and events after an initialization).

## How to show by C?

*State*

- Register function pointers related to state, and switch it to change state.
- To call `call` API,  call the function pointer related to current state.

*StateMachine*
- Register a table of events and list of {state and function pointer} related to event, and switch all events of them to change state.
- To call `call_event ` API with event,  call the function pointer related to the event and the current state.

*Both*
- To call show API, show registered API's. It helps to know what function pointers is registered.

Please see [here](https://qiita.com/developer-kikikaikai/items/65b22bbbfacce53f03df) (Japanese website) more detail.

## design

### Class

<img width="1482" alt="statemachine_API.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/a4ce7145-4b15-eff0-c60e-e1f83a26684d.png">

### API definition

*State*

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/state__manager_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/state/include/state_manager.h)

*StateMachine*

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/state__machine_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/state/include/state_machine.h)

### How to use:

*State*

1. Register function pointers to call `state_manager_new`. Or update them to call `state_manager_update_method`.
2. Change state to call `state_manager_set_state`.
3. Call the state function to call `state_manager_call`.
4. Show functions to call `state_manager_show`.

*StateMachine*

1. Register a table of events and list of {state and function pointer} related to event to call `state_machine_new`. Or update them to call `state_manager_update_method`.
2. Change state by using `state_machine_set_state`.
3. Call the state function related to event by using `state_machine_call_event`.
4. Show functions by using `state_machine_show`.
5. State machine can run on thread by using threadpool (`EventTPoolManager`, see detail in [here](https://github.com/developer-kikikaikai/design_pattern_for_c/wiki/Threadpool-(with-FD))). 

#### sample

*State*
Please see [test_state_manager.c](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/state/test/test_state_manager.c).

There are 3 states:

```C:test_state_manager.c
enum {
	STATE_BEGIN,
	STATE_TESTING,
	STATE_END,
};
```

And set functions related to state (`state_info`) as following.
`STATE_MNG_SET_INFO_INIT` is macro to set `state_info_t` member.
If you want to set member after initialize, please use `STATE_MNG_SET_INFO`

```C:test_state_manager.c
	state_info_t state_info[] = {
		//set state and function by using Macro
		STATE_MNG_SET_INFO_INIT(STATE_BEGIN, test_state_begin),
		STATE_MNG_SET_INFO_INIT(STATE_TESTING, test_state_testing),
		STATE_MNG_SET_INFO_INIT(STATE_END, test_state_end),
	};
```

After that, you can manage state tables to call `state_manager_new`, `state_manager_set_state` and `state_manager_call`.

```C:test_state_manager.c
	StateManager manager = state_manager_new(sizeof(state_info)/sizeof(state_info[0]), state_info);
	if(!manager) {
		printf("####Failed to call state_manager_new\n");
		return -1;
	}
...
	int response=0;
	state_manager_set_state(manager, STATE_BEGIN);
	//call test_state_begin
	if(state_manager_call(manager,&response) != (0x01)<<STATE_BEGIN || response != ((0x01)<<STATE_BEGIN)) {
		printf("####Failed to call STATE_BEGIN state method\n");
		return -1;
	}

	state_manager_set_state(manager, STATE_TESTING);
	//call test_state_testing
	if(state_manager_call(manager,&response) != (0x01)<<STATE_TESTING || response != ((0x01)<<STATE_BEGIN) + ((0x01)<<STATE_TESTING)) {
		printf("####Failed to call STATE_TESTING state method\n");
		return -1;
	}

	state_manager_set_state(manager, STATE_END);
	//call test_state_end
	if(state_manager_call(manager,&response) != (0x01)<<STATE_END || response != ((0x01)<<STATE_BEGIN) + ((0x01)<<STATE_TESTING) + ((0x01)<<STATE_END)) {
		printf("####Failed to call STATE_END state method\n");
		return -1;
	}
```

If you want to show functions, please call `state_manager_show`.

```C:test_state_manager.c
	state_manager_show(manager);
```

If you finish to use manager, please call `state_manager_free`.

```C:test_state_manager.c
	state_manager_free(manager);
```

*StateMachine*
[test_state_machine.c](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/state/test/test_state_machine.c).

Usage of state and functions are same as State, so I only explain about events.

Define events.

```C:test_state_machine.c
enum {
	EVENT_BEGIN,
	EVENT_END,
	EVENT_MAX,
};
```

And set functions related to state as State (`state_for_beginevent` and `state_for_endevent`), and set them and events ( `event_info`).

```C:test_state_machine.c
	state_info_t state_for_beginevent[] = {
		STATE_MNG_SET_INFO_INIT(STATE_BEGIN, test_state_begin_event_begin),
		STATE_MNG_SET_INFO_INIT(STATE_END, test_state_end_event_begin),
	};

	state_info_t state_for_endevent[] = {
		STATE_MNG_SET_INFO_INIT(STATE_BEGIN, test_state_begin_event_end),
		STATE_MNG_SET_INFO_INIT(STATE_END, test_state_end_event_end),
	};

	state_event_info_t event_info[] = {
		{EVENT_BEGIN, sizeof(state_for_beginevent)/sizeof(state_for_beginevent[0]), state_for_beginevent},
		{EVENT_END, sizeof(state_for_endevent)/sizeof(state_for_endevent[0]), state_for_endevent},
	};
```

After that, call `state_machine_new`/`state_machine_set_state`/`state_machine_call_event` as State.

```C:test_state_machine.c
	StateMachineInfo state_machine = state_machine_new(sizeof(event_info)/sizeof(event_info[0]), event_info, NULL);
	if(!state_machine) {
		printf("####Failed to call state_machine_new\n");
		return -1;
	}

...
	//state begin
	int state, event;
	for(state = STATE_BEGIN; state < STATE_MAX; state++) {
		state_machine_set_state(state_machine, state);

		for(event = EVENT_BEGIN; event < EVENT_MAX; event++ ) {
...
			if(state_machine_call_event(state_machine, event, &(res_p), sizeof(res_p), NULL) != expected_value || response != expected_value) {
				printf("####Failed to call event %d: state %d method(response=%d. expected_value=%d)\n", event, state, response, expected_value);
				return -1;
			}
		}
	}
```

If you want to use it on thread, please set `EventTPoolManager` in input value of `state_machine_new`.
API `state_machine_new` register StateMachine on thread managed by `EventTPoolManager`.

```C:test_state_machine.c
	//run by multi thread
	EventTPoolManager threadpool = event_tpool_manager_new(1, 0);
	StateMachineInfo state_machine = state_machine_new(sizeof(event_info)/sizeof(event_info[0]), event_info, threadpool);
```

### Operating environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)