A list of issues encountered using CLion as the IDE.

# Build error related to FPU

**Issue**

On building the following error occurs:

```
FAILED: CMakeFiles/sound_localizer.elf.dir/Middlewares/Third_Party/FreeRTOS/Source/portable/GCC/ARM_CM7/r0p1/port.c.obj 
...
...
...
/tmp/ccHhVNQP.s:541: Error: selected FPU does not support instruction -- `vstmdbeq r0!,{s16-s31}'
/tmp/ccHhVNQP.s:565: Error: selected FPU does not support instruction -- `vldmiaeq r0!,{s16-s31}'
[75/79] Building C object CMakeFiles/sound_localizer.elf.dir/Middlewares/Third_Party/FatFs/src/ff.c.obj
ninja: build stopped: subcommand failed.
``` 

**Solution**

As per discussion [here](https://intellij-support.jetbrains.com/hc/en-us/community/posts/360003561380-selected-processor-does-not-support-vstmdbeq-r0-s16-s31-in-Thumb-mode) the solution is to enable the hardware FPU in CubeMX under FreeRTOS:

![image](https://github.com/user-attachments/assets/1ab24ee4-2edf-4168-9186-92b1cb4f8591)

and uncomment the following lines for hardware FPU in the `CMakeLists_template.txt` as per the comment:

```
#Uncomment for hardware floating point
#add_compile_definitions(ARM_MATH_CM4;ARM_MATH_MATRIX_CHECK;ARM_MATH_ROUNDING)
#add_compile_options(-mfloat-abi=hard -mfpu=fpv4-sp-d16)
#add_link_options(-mfloat-abi=hard -mfpu=fpv4-sp-d16)
```

Then run `tools -> cmake -> update CMake project with STM32CubeMX`
After this builds fine. 

Note: We make the change in the `_template` file and not the `CMakeLists.txt` file itself because otherwise the change will be reverted each time we regenerate the project configuration from CubeMX.

# Running under debug with OpenOCD triggers HAL RCC error handler

When running under debug using OpenOCD we get stuck in the Error_Handler:

```c
if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
{
    Error_Handler();
}
```

This [comment](https://github.com/STMicroelectronics/STM32CubeF4/issues/69#issuecomment-1466808735) explains the issue and also [this comment](https://www.eevblog.com/forum/microcontrollers/stm32-clock-gets-modified-when-debugger-is-connected/).

[This post provides a solution and explanation](https://community.st.com/t5/stm32-mcus-touchgfx-and-gui/clock-config-fails-if-using-debug-and-external-loader-hal-rcc/td-p/96894)

**Solution**

It is necessary to edit the `.cfg` file to correctly set the clock settings that OpenOCD uses.
This config file can be found here: `/usr/share/openocd/scripts/board/stm32f746g-disco.cfg`

# Debug constantly jumps to ISR handler of system tick (Timer 6)

Kind of a hack but you can look at the [`DBGMCU_APB1_FZ` registers](https://www.st.com/resource/en/reference_manual/rm0385-stm32f75xxx-and-stm32f74xxx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) page 1695, specifically the lower bits of the register:

![image](https://github.com/user-attachments/assets/77644c66-233e-4beb-a9b1-e6f3b93bcc89)
![image](https://github.com/user-attachments/assets/dd7afec5-59bc-4c26-bcba-6b19a2bdddef)





