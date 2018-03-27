## Agenda

You'll spot what was built in between by looking at 2 pictures of a building under construction.

Same story here - 2 memory snapshots collected within a few minutes interval will explain why memory usage climbed.

## Action plan

We'll launch the sample code that increases RAM consumption every few seconds - the pattern will be observed from Task Manager.

We'll collect a few memory snapshots, and will compare them to find what objects were allocated in between.

### Steps

* Launch the [Console App](https://github.com/mitikov/MemoryAnalysis/files/1851190/Program.cs.txt) [**WITHOUT** Prefer 32 bit](https://www.codeofclimber.ru/2015/make-sure-prefer-32-bit-option-is-turned-off-for-net-4-5-executables/) - it will start allocating large blocks of RAM every few seconds:

![ram_consuming_app](https://user-images.githubusercontent.com/14172414/37957530-c6a8a95e-31e0-11e8-9057-db69fddec164.PNG)

* Open Task Manager, right click on the process -> `create dump file`

![collect_via_task_manager](https://user-images.githubusercontent.com/14172414/37957882-9f0f2142-31e1-11e8-8ec6-7d97e4fd57a8.png)

Do this step one more time in a minute to have a snapshot with the enlarged heap

### Investigation plan

* Load each snapshot into own instance of WinDBG and execute `!dumpheap -stat` command to group types in heap:

![dump_heap_compare](https://user-images.githubusercontent.com/14172414/37958539-659db8ea-31e3-11e8-8e80-0cfdfa907293.jpg)

* The first column is **internal CLR type ID** (aka descriptor)
* The second column is number of objects for given type
* The third column is total size consumed by all objects of this type
* The fourth column is the name of the type

An array of integers (`System.Int32[]`) grew most of all the types. The next step would be to find the roots keeping these arrays in memory via `!gcroot` command:

`.foreach (t {!DumpHeap -mt 00007ffb421192a8 -short}) {!gcroot t}`

The `.foreach` part will bubble an address of each `int[]` (`00007ffb421192a8` - is **the value from first column**), while the `!gcroot` command will show who keeps object in memory:

![who_holds_objects](https://user-images.githubusercontent.com/14172414/37959011-96c08546-31e4-11e8-9f11-4869f53b914c.PNG)

**WARN**: this will take a while for large snapshots, so I'd recommend pressing `CTRL+BREAK` hotkey after a root pattern is identified.

### Investigation results

`SomeCache` object was initialized as a local variable while **Thread 43e8** running the `Main` method.

The object has inner reference to a List<Int[]> that aggregates arrays.

The solutions here:
* Ensure object will be removed after no longer used (to avoid leaks)
* Do we need to keep the large portion in memory? Can we switch to data streaming patters? (to reduce memory pressure)
* Do we have duplicates of the data we work with? Example: if we expect a lot of string duplicates, [interning can be applied](https://msdn.microsoft.com/en-us/library/system.string.intern(v=vs.110).aspx)
* If that is cache, does it have end size? Are there any scavenge mechanisms?

### Real-life wins

* Sitecore 8.1+ uses `interning` logic that is configured in `Sitecore.Interning.Config` that allows re-using immutable objects (like strings, IDs) instead of producing new ones.

* Content Search received OnPublishEndAsyncSingleInstance strategy to avoid same data read multiple times in memory 
* Event Queue data size is reduced, and some text properties are interned starting from Sitecore 9
* Sitecore cache size detection mechanisms were polished

## Alternative approach

[dotMemory can do simple tricks](https://blog.jetbrains.com/dotnet/2017/08/29/importing-raw-memory-dumps-dotmemory-2017-2/) within a few clicks:

![dot_memory](https://user-images.githubusercontent.com/14172414/37959559-faf01512-31e5-11e8-8915-0a8c05b5d8f3.PNG)

Click on `largest size ` Int32[] type -> explore the retention tab:

![dot_memory_retention](https://user-images.githubusercontent.com/14172414/37959694-44368bf2-31e6-11e8-95de-618606b90596.PNG)