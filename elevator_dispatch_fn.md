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

### **elevator_dispatch_fn**,  invoked at two places. 
*  [___elv_next_request_()](http://lxr.free-electrons.com/source/block/blk.h#L123)
which it is actually invoked by [blk_fetch_request](http://lxr.free-electrons.com/source/block/blk-core.c#L2433) which by  [blk_fetch_request](http://lxr.free-electrons.com/source/block/blk-core.c#L2278)
Since requests are pulled by the  driver, it knows when to stop asking for more work. 
*  [_elv_drain_elevator_()](http://lxr.free-electrons.com/source/block/elevator.c#L578) which called by [__blk_drain_queue](http://lxr.free-electrons.com/source/block/blk-core.c#L2278) for cleanup queue

[from](http://www.gossamer-threads.com/lists/linux/kernel/1324367)