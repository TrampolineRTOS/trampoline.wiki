# Measures of time taken by Trampoline Services

Time is measured with a scope between two GPIO output changes.

* Target: STM32F4 Discovery board from ST, STM32F407VG running at 168MHz
* Compiler: GCC 4.9.3
* Optimization: -O3
* Scope: RIGOL MSO1104Z 100MHz 4 channels oscilloscope.

## StartOS

From StartOS to AUTOSTART task: A GPIO output is switched on just before StartOS, A second GPIO output is switched on at start of the AUTOSTART task

* EXTENDED: **5.8µs**
* STANDARD: **5.6µs**

## ActivateTask

### Lower or equal priority task

An autostart task activates a lower or equal priority task. No preemption occurs. A GPIO output is switched on just before ActivateTask, A second GPIO output is switched on just after ActivateTask.

* EXTENDED: **2.77µs**
* STANDARD: **2.72µs**

