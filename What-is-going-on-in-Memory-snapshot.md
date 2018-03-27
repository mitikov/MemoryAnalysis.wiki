## Intro

Once [memory snapshot is loaded into debugger](https://github.com/mitikov/KeepSitecoreSimple/wiki/Opening-Memory-Snapshots-generated-on-other-machines-locally) we can start analysis itself. We will check following in the demo:

* Last recorded CPU usage %
* Threads we have, and call stack for each managed thread.
* If we find any thread working with database, we will try to see what SQL command is being processed and for how long.

We will use the commands from [sosex](http://www.stevestechspot.com/MajorSOSEXUpdate.aspx) extension mentioned in prev. posts.

### Checking CPU usage 

The `!theadpool` command will show us last CPU usage, number of active threads, and callbacks ( if any ) :

![threadpool](https://cloud.githubusercontent.com/assets/14172414/16712305/027470e8-46b6-11e6-9360-dc7a1fada955.jpg)

### Finding system threads and CPU time taken by each thread

`!Threads -special` command will show us all threads, their statuses, and if any exceptions or locks they have.

![threads_special](https://cloud.githubusercontent.com/assets/14172414/16712337/f3e696ea-46b6-11e6-9450-cbaca28f8cec.jpg)

The `-special` will output the thread role:

![threads_special_names](https://cloud.githubusercontent.com/assets/14172414/16712338/f3eb0c2a-46b6-11e6-8f64-c688229da452.jpg)

Executing the `!runaway` command will show how much CPU time taken by each thread ( useful for high CPU usage analysis ):

![runaway_time](https://cloud.githubusercontent.com/assets/14172414/16712346/44cbf834-46b7-11e6-8c53-554117239aa9.jpg)

We can find candidates that are not system threads ( like **GC** ) that took tons of CPU time, and check their call stacks. 

**NOTE** The time taken is aggregated by all the thread activity performed, thus to have an accurate measure it is better to compare the `!runaway` output from 2 consecutive memory snapshots collected in ~2 minutes interval, and find maximum growth. This is mentioned in my [prev post](https://github.com/mitikov/KeepSitecoreSimple/wiki/Myth-busting-Memory-Dumps.).

### Getting threads callstacks

`!eestack -ee` command will loop through all the threads printing their callstacks ( what are they doing when a snapshot was taken) :

[![eestack](https://cloud.githubusercontent.com/assets/14172414/16712362/de3c6652-46b7-11e6-84bd-2dc63dbbc08a.jpg)](https://cloud.githubusercontent.com/assets/14172414/16712362/de3c6652-46b7-11e6-84bd-2dc63dbbc08a.jpg)

And in tons of thread callstacks, we have found SQL-related activity:

[![sqlrelatedactivity](https://cloud.githubusercontent.com/assets/14172414/16712371/161d2e26-46b8-11e6-9d9f-9291fa22314f.jpg)](https://cloud.githubusercontent.com/assets/14172414/16712371/161d2e26-46b8-11e6-9d9f-9291fa22314f.jpg)

### Switching to target thread and examine internals 

Let's switch to **57s** thread via `~57s` from previous picture, and examine its stack via `!mdso` command:

![mdso](https://cloud.githubusercontent.com/assets/14172414/16712396/bd17cc0e-46b8-11e6-8004-3e8bbe21e141.png)

We can see 2 main entities:

* [SqlCommand](http://referencesource.microsoft.com/#System.Data/System/Data/SqlClient/SqlCommand.cs) processed now, the SQL query text will be in **_commandText** object field ( `!mdt 0000006041932830` )
* [TdsParser](http://referencesource.microsoft.com/#System.Data/System/Data/SqlClient/TdsParser.cs) -  (`!mdt 000000633eaab3d0`) has `_connHandler` field which holds [internal connection information](http://referencesource.microsoft.com/#System.Data/System/Data/SqlClient/SqlInternalConnectionTds.cs) (`!mdt 000000633eaab128`). It has `_createTime` property that would show when connection was created, and many other useful information.

### Results

By combining an output of `SQL Command` and `TdsInternalConnection` we get an understanding which command & for how long is being executed by the time snapshot was generated.

We can optimize our code (if possible) to avoid calling DB thanks to callstack seen. 

Same approach is valid for different database engines, however actual objects to inspect should be picked up via analysis of database provider code internals via [reverse-engineering tools](ilspy.net).