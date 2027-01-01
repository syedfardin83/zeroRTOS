
## How the first task is started

When the processor is not executing any exceptions or ISRs, it is considered to be in thread mode, and the stack point used is decided by the `SPSEL` bit in the `CONTROL` register. (`1` for `PSP` and `0` for `MSP`).

**v1.0.0**
In the earlier version of zeroRTOS, the first task was started unlike normal context switching, in the following way:
- The first task to be started is the one which was added first, and so on.
- The value of `PSP` is set as the *topOfStack* of the first task.
- The `SPSEL` bit in `CONTROL` register is set.
- The first function is called normally.

**v1.1.1**
In this version, the first task is started in the same way that the other tasked are started in case of a context switch.
The current task i.e. the task which is running is known to the OS via the global variable:
```c
TCB* ct_TCB;
TCB* nt_TCB;
```
Similarly, the next task to be excecuted is also known.

The OS is started when the function `zrtos_tasks_start` is run.
- `ct_TCB` value is set to the TCB of the first task which was created.
- The Systick interrupt is enabled.
- 