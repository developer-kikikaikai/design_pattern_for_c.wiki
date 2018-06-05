Here, only show simply explain **what is this pattern**.
Base of this page is **How to use library?** and **When it can help you?**.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Threadpool pattern?

Simply definition in here:

- To use this class design pattern, user can reuse some threads smoothly.

## How to show by C?

For C, it's not better to use thread only as commands, it's better to wait event to use something.
And C have good function "File desctipror" to catch event.

So this library show Threadpool pattern as "File desctipror" event thread Load Balancer.
You can create base thread, and add many FD's in those threads.
You only have to create callback API related to FD.

Please see [here](https://qiita.com/developer-kikikaikai/items/3b9c3e8a89906e428d5a) (Japanese website) more detail.

## design

### Class

I will update as [Builder](https://github.com/developer-kikikaikai/design_pattern_for_c/wiki/Builder)