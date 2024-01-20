This project is a .NET 8 console application demonstrating async programming in C#.  It's loosely based on MS article "Asynchronous programming with async and await", https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/

The project includes a synchronous version of the code, plus several different asynchronous versions.  The different versions of the code are accessed from a simple menu.

# Scenario
The application emulates making breakfast.  The tasks involved are:

1. Heat a frying pan.
1. Fry two eggs.
1. Fry three slices of bacon.
1. Make coffee.
1. Toast two pieces of bread.
1. Spread butter and jam on the toast.
1. Pour a glass of orange juice.

In addition to executing the breakfast tasks, the calling code also has other work to perform.

# Speeding up the Application
If all the tasks are performed in order the total execution time is the sum of the times for each task:

[[/Images/SynchronousProcess.png|Diagram of the steps executed by the synchronous version of the application]]

This is very inefficient.

To speed up the application, several of the long-running tasks can be executed in parallel, although some must still be executed in sequence:

* Heating the frying pan, frying the eggs and frying the bacon must be done sequentially, since there is only one frying pan.  
* The other long-running tasks can be done in parallel with the frying, however, to reduce the overall cooking time.  

Ideally, we would want the various frying tasks, making the coffee and making the toast to complete at about the same time, so food or drink doesn't get cold.

Note that spreading the butter and jam on the toast and pouring the juice are quick tasks, so there would be little benefit in running them in parallel with the other tasks.

Pouring the juice can be left until last, as it's almost instantaneous.  It should wait until everything else is ready, however.

Based on the requirements above the most efficient way of executing the process would be:

[[/Images/FinalProcess.png|The steps in cooking breakfast the most efficient way, performing long-running tasks asynchronously]]

This can be achieve by performing the long-running tasks asynchronously.

# Demo Application Task Durations
The various tasks in the demo project have the following durations:

[[/Images/IndividualTaskDurations.png|A screenshot from the demo application, displaying the durations of each individual task]]

# Application Versions
The different versions of the application are accessed from a menu.  The different versions are:

[[1. Synchronous Version]]

[[2. Asynchronous Versions]]

&nbsp;&nbsp;&nbsp;[[2.1. With Immediate await]]

&nbsp;&nbsp;&nbsp;[[2.2. With Deferred await]]

&nbsp;&nbsp;&nbsp;[[2.3. Adding Task Composition]]

&nbsp;&nbsp;&nbsp;[[2.4. Mixing Immediate And Deferred awaits]]
