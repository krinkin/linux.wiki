**elevator_dispatch_fn()** is in charge of putting request on the dispatch
list. So it'll be called, if **q->queue_head** is empty to refill that. The
core is **__elv_next_request()**, which is called when a block driver wants
to queue more IO. The logic is essentially:
```
elv_next_request()
{
        while (1) {
                if (!list_empty(&q->queue_head))
                        return first rq of list
                if (!elevator_dispatch_fn())
                        return NULL;
        }
}
```
[source code](http://lxr.free-electrons.com/source/block/blk.h#L123)

So if you queue_head is empty AND elevator_dispatch_fn returns 0, then
no request is given to the driver. IF elevator_dispatch_fn returns
non-zero, then it MUST have put request on the queue_head list.

[from](https://lkml.org/lkml/2007/10/31/144)

**elevator_dispatch_fn**, which are invoked at two places. 
One is in ___elv_next_request_(), the other is _elv_drain_elevator_(). I 
fail to figure out the exact condition to trigger the routine of 
elv_drain_elevator(), from the source code, I know that it should 
dispatch all the requests in pending queue to "request_queue", from 
which the request is selected to dispatch into device driver. 

[from](http://www.gossamer-threads.com/lists/linux/kernel/1324367)