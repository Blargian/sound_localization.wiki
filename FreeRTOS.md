# FreeRTOS

Some nice resources for learning how FreeRTOS (and RTOS in general) work:

- [RTOS Fundamentals](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)

# Setup

- Set the Timebase Source for HAL library to a basic timer such as TIM6/TIM7 (no input or output channels). Found under `SYS`.
- Select `FreeRTOS` under `Middleware and Software Packs` and select either `CMSIS_V1` or `CMSIS_V2`.

# Tasks

“task” in FreeRTOS is a piece of a program that can run concurrently with other pieces in the same program.

We can make tasks either from CubeMX under the FreeRTOS tab (middleware and software packs -> FreeRTOS) and you'll notice this get generated:

```c
osThreadDef(blink01, StartBlink01, osPriorityNormal, 0, 4096);
blink01Handle = osThreadCreate(osThread(blink01), NULL);
```

We can also use `osThreadNew` (CMSIS-RTOS2 call):

```c
```