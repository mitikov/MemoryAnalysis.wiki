## Process memory snapshot, what is that?

The easiest analogy - a breakpoint hit in Visual Studio while attached to the process.

You can see the process state with all its internals:
* Data - all objects with their content
* Threads - all threads that belong to an application and their states (alive/suspended)
* Call stacks - what does each thread do
* Stack parameters (method call arguments and local variables for each thread)

### How does the machine see the process?

![terminator_robot](https://user-images.githubusercontent.com/14172414/37943487-5bb2b5c6-31aa-11e8-8324-8db83c43753b.jpg)
 ------->
![memory_snapshot_content](https://user-images.githubusercontent.com/14172414/37943655-01a6add4-31ab-11e8-93a3-3590841ca187.PNG)

Plain bits are not human-friendly as they are designed to be consumed by machines.

Humans need an interpreter from 'machine' view into high-level abstractions we operate with (threads/objects/stacks/method names).

### Data Access Component

[Data Access Component](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/debugging-managed-code) together with [Son-of-Strike](https://docs.microsoft.com/en-us/dotnet/framework/tools/sos-dll-sos-debugging-extension) (aka SOS) translates raw data into more human-understandable form:

![sos_translates](https://user-images.githubusercontent.com/14172414/37945423-b749dfc4-31b2-11e8-8494-f629d9ac1423.PNG)

There is an extended [SOS**ex**](http://www.stevestechspot.com/downloads/sosex_64.zip) that makes output much more friendly and will be used every time: 

![translated](https://user-images.githubusercontent.com/14172414/37945232-cdff739c-31b1-11e8-814e-9c6022123412.PNG)

## Never trust anybody until you try on your own

I've prepared a code sample for you as well as a set of steps with explanations.

The steps will cover basic operations with memory snapshots.

### Action plan

* Launch the [code sample](https://github.com/mitikov/KeepSitecoreSimple/files/1850346/Program.cs.txt) as [Console app](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/hello-world-your-first-program) 
**WITHOUT** [Prefer 32 bit](https://www.codeofclimber.ru/2015/make-sure-prefer-32-bit-option-is-turned-off-for-net-4-5-executables/) flag: ![launch_console_app](https://user-images.githubusercontent.com/14172414/37946328-6a8f66b8-31b7-11e8-9842-964bfaf3f71c.PNG) and input some text
* Attach to the running console app with [WinDBG](https://www.microsoft.com/en-us/store/p/windbg-preview/9pgjgd53tn86) (running under admin): ![windbg_view](https://user-images.githubusercontent.com/14172414/37946405-bf019612-31b7-11e8-8fd2-3e19c32b182f.PNG)
* Load data access assemblies (as well as symbols) into the debugger: 

`.loadby sos clr` - load CLR and SOS assemblies from local machine

`.sympath "c:\symbols\"; .symfix+;.reload;` - force symbols load to see method names instead of pointers

`.load c:\sosex` - load the extended 'sos'
* Find the thread call stacks (one might need to invoke first command 2 times as I did): `!eestack -ee` 

![my_callstacks](https://user-images.githubusercontent.com/14172414/37946579-bacce9ec-31b8-11e8-837e-40a378c5dd0d.PNG)

In my case thread #0 is the one executing the program. Let's switch to the thread via `~0s` command

* Output all the objects that are currently used by thread: `!mdso`:

![stack_objects](https://user-images.githubusercontent.com/14172414/37946700-5e31d4da-31b9-11e8-90ea-0364fac15ae8.PNG)

I've input the 'Cat dogdsfdsf' text and it is visible in the thread stack.

Check how an object instance looks like - click on `JustAttachToMe.Program+HowILook` type in memory & open used source code with class definition ([Program.cs](https://github.com/mitikov/KeepSitecoreSimple/files/1850346/Program.cs.txt)):

![typedef_vs_in_memory](https://user-images.githubusercontent.com/14172414/37946850-40d9c0fe-31ba-11e8-8075-769414bddab9.png)

This is how the raw memory looks (without an interpreter):

![raw_memory](https://user-images.githubusercontent.com/14172414/37946906-c233a354-31ba-11e8-8353-1c351e440b3f.PNG)

I would not even ask which view would you prefer ;)

### Practical task

You must feel comfortable navigating via objects in memory snapshot, thus I'd suggest modifying the source code to include various types, and nest types one in another:

1. Create GUID field
1. Create Dictionary<> field
1. Create List<> field
1. Create Array field

Fill those fields with data and inspect how do they look via WinDBG.

## Summary

We have managed to take a first look at the running process memory and know:
* It has non-friendly bits inside human unlikely can understand without the interpreter
* Snapshot is an equivalent of the `breakpoint` in VS
* You can inspect what are threads doing and the data they operate
