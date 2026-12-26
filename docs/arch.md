## Architecture
<p align="center">
    <img src="scheduler_workflow.svg" alt="zeroRTOS Workflow" width="600">
</p>

### The SysTick Timer
zeroRTOS v1.2.0 is a priority based preemptive scheduler. The SysTick timer is configured by default under `zrtos_init()` function with SysTick frequency of **1kHz**. 
So, every 1ms, the SysTick exception is taken. The next task to be executed is determined in this handler, and the `PENDSVSET` bit in the ICSR (Interrupt Control and State Register) is set, signalling the NVIC(Nested Vectored Interrupt Controller) that the PendSV exception must be executed.

### The PendSV Handler
This is the exception where the actual context switching takes place. This is an exception configured with the lowest priority, so that context switching does not take place when there is an important exception handler is already being executed. 

### The Context Switching Mechanism
**ARM Cortex-M0+ processors:**
When any exception is taken by the processor, an in-built mechanism pushes the `xPSR`, `PC`, `LR`, `R12`, `R3`,`R2`,`R1` and `R0` register (in the same order) to the running task's stack automatically.
The PendSV handler pushes the rest of the general purpose registers - `R4` to `R11` to the current task's stack, and loads the register values (`r4-r11`) from the next task's stack into the processor's general purpose registers. Because the ARMv6-M architecture cannot push high registers (r8-r11) in a single instruction, the handler stages them through r4-r7 before pushing. The PSP value is then changed to the new task's `topOfStack` value, which is taken from the new task's TCB, effectively changing the running task.

**ARM Cortex-M3 processors:**
The exception entry mechanism is the same as on Cortex-M0+: the processor automatically pushes `xPSR`, `PC`, `LR`, `R12`, `R3`, `R2`, `R1` and `R0` onto the running task's stack.
The PendSV handler saves the remaining registers, `R4` to `R11`, onto the current task's stack and restores `R4` to `R11` from the next task's stack. Unlike ARMv6-M, the Thumb-2 instruction set of ARMv7-M can store and load the high registers directly,  with no staging through low registers.
The handler reads the current task's stack pointer from `PSP`, pushes the registers, and saves the updated stack pointer into the current TCB's `topOfStack`. It then loads the next task's `topOfStack` from its TCB, pops `R4`-`R11` from that stack, writes the new value back to `PSP`, and returns using the `EXC_RETURN` value that selects thread mode with the process stack. The hardware then pops the remaining registers from the new task's stack, and the new task resumes exactly where it was interrupted.
