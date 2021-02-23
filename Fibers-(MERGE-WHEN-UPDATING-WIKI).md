# Fiber module
Fibers are primitives for implementing lightweight cooperative concurrency in ruby. They are mainly useful for executing scripts while keeping the event interpreter running.
In order to properly implement Fibers, you will need to merge the changes to Interpreter 1 and 7 present in /Scripts/ to your xScripts.rxdata. 

Fibers are **NOT** threads and do not function as you would expect.

You can define Fibers as you would creating an instance of any other class.

`<name> = Fiber.new`

Essentially, Fibers are a block of code that can be paused and resumed. 

 * A Fiber will take priority over other code execution until finished, or paused. 
 * Fibers can be paused using `<Fiber>.yield.` 
 * Fibers can also be resumed on demand by using `<Fiber>.resume. `
 * Only one Fiber can execute at a time, but this can be circumnavigated with some clever trickery and the usage of `<Fiber>.transfer.`

A Fiber will stop execution once it runs out of code to run. When this happens, the Fiber "dies" and can no longer be resumed or called. You will get an error such as "FiberError: dead fiber called" when trying to resume a dead fiber.

As the Interpreter is set up currently it will try and resume a Fiber every frame. You are free to modify this if you please, however.

You can get more detailed information on fibers [here](https://ruby-doc.org/core-2.5.0/Fiber.html).

## Examples:

