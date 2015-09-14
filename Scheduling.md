In Trampoline schedulable objects are tasks and Interrupt Service Routines (ISR). ISRs are activated by an IRQ while tasks may be activated by another task, a message arrival or an alarm.

OSEK/VDX OS defined two kinds of task: basic tasks and extended tasks.

# Basic tasks

A basic tasks is a sequential computing that must finish in a finite time. So no infinite loop may take place in a basic task. A basic task my be in 3 states (see picture below):
* SUSPENDED: the task is not activated and is not known to the scheduler
* READY: the task is ready to execute and wait to be started by the scheduler
* RUNNING: the task is executing
Once activated, a task is managed by the scheduler until its termination.

The following picture show how a task goes from one state to another. Dashed transitions are done by the scheduler. Solid transitions are done by the application.

![Basic Task transitions](https://github.com/TrampolineRTOS/trampoline/blob/master/documentation/wiki-media/img/basic.png)
