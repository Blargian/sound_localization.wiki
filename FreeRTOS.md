# FreeRTOS

Some nice resources for learning how FreeRTOS (and RTOS in general) work:

- [RTOS Fundamentals](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)

# Tasks

“task” in FreeRTOS is a piece of a program that can run concurrently with other pieces in the same program.

We can make tasks either from CubeMX under the FreeRTOS tab (middleware and software packs -> FreeRTOS) or through code which you'll find in main:

```c
osThreadDef(blink01, StartBlink01, osPriorityNormal, 0, 4096);
blink01Handle = osThreadCreate(osThread(blink01), NULL);
```