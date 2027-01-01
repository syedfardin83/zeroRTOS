

## How creating tasks and context switching works in zeroRTOS

There are two linked lists for the tasks:
`zrtos_ready` - these are the tasks that are ready and are waiting to be executed.
`zrtos_delayed` - these are the tasks that are delayed either explicitly by the application using the `zrtos_delay` function .......

**Task creation**
1. A new TCB is allocated for the task using `zrtos_malloc()`.
2. Stack is allocated for the task as specified by the user, using `zrtos_stack_malloc()`
3. A complete set of dummy registers are pushed on top of this stack. Only the value of `xPSR` which has the thumb bit, and the value of `PC` is pushed, leaving the rest of the register values as zero.
4. This TCB is then added in the `zrtos_ready` linked list. The position of this TCB in that linked list is determined by the priority of the task. The task with the higher priority lives near to the head.


zeroRTOS uses Systick timer for task scheduling. It is configured to fire the ISR every 1ms. 

**How the next task to be executed is determined**
The earlier versions (before v1.1.2) used a round robin scheduler, where all the created tasks had their TCBs in an array, and the next task to be executed would be the one after 
the current task.

The latest version of zeroRTOS is a priority based task scheduler. The next task to be executed is always the one with the highest priority. If there are multiple tasks with priority same as that of the highest task, they execute in a round-robin order.


**Why dummy values are pushed to the task stack when the task is created**
When a context switch happens in the `pendsv_handler`, the task which is going to be paused execution will have all the register values pushed to its stack in a specific order.
Essentially, we are pushing a *snapshot* of all the register values during the execution of a task onto its stack, before we exit it, so that they can be retreived back when we want to resume execution of it later. By doing this, we are recreating the exact environment we had when we paused execution of that task.

Following the same logic, once we pushed the register values of the *exiting task*, we load the register values of the *new task*.
Since this mechanism is fixed for a context switch, i.e. every time we want to switch to a new task, the OS automatically loads the *snapshot* of regsiters, not caring if that task has the *snaphot* of registers or not, we have to add a set of dummy regsiters on top of newly created task.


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
- The `SPSEL` bit in `CONTROL` register is set.
- As the high regsiters (from `r8` to `r11` ) cannot be accessed directly, their values are first loaded into the low registers, and then copied to the high registers.
- Values of regsiters from `r4` to `r7` are loaded normally from the top of stack of the first task. As this is the first task being started, all the regsiter values in this stack are dummy values initially.
- The next 6 values sitting on top of the stack are corresponding to the regsiters `r0` to `r3` , `r12` and `lr`. The values of these are not loaded.
- The next register value is of the `pc` (program counter). This is the address of the task entry function. We copy this value into `r1` first. Then again skip the next 2 regsiter values from the stack.
- We copy this new stack pointer to `PSP`.
- We then branch to the address that we just copied in `r1` by doing
  ```asm
  bx r1
  ```

