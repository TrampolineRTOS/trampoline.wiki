# Interrupts

Interrupts sources on the STM32F407VGT6 are listed below.

## SysTick

The SysTick used for the SystemCounter. The SystemCounter is a default counter on which alarms are connected. The SysTick is programmed within the StartOS service so that an interrupt is triggered every millisecond. Currently it is not possible to change the period but it is considered in the future.

## External interrupts

The STM32F407VGT6 has 23 external interrupt line but only lines 0 et 15 correspond to a pin of the micro-controller.

7 vectors are provided : EXTI0_IRQ, EXTI1_IRQ, EXTI2_IRQ, EXTI3_IRQ, EXTI4_IRQ, EXTI9_5_IRQ and EXTI15_10_IRQ. So the last 2 are shared by lines 5 to 9 and 10 to 15 respectively.
