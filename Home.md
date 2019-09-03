This repository have some examples code to have understanding for writing applications on freertos kernel.

* FreeRTOS kernel code is taken from amazon freertos github repository.
* Windows port is taken to understand the application on freertos kernel.
* The project can be directly open in Visual Studio and run under windows.
* Demos code can be found in freertos-demos directory
* All freertos kernel configuration can be seen in FreeRTOSConfig.h in freertos-demos directory.
* All these examples use fixed priority preemptive time slice scheduling

# Example1
This example creates a FreeRTOS task of priority 1 which simply print **HelloWorld** on console.
This task will always be in running state because there is no block API used in task.
So scheduler will always be running this task only and printing HelloWorld on screen.
Idle task which runs at priority 0 will not get a change to come in running state because Created task 
never goes to block state.
