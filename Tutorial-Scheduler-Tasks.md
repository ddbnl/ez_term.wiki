Tasks are closures or functions that are executed right away or according to time parameters (as opposed to callbacks,
which are triggered by an event). There are three types of tasks:

- Scheduled single execution
- Scheduled recurring execution
- Threaded execution

**Important:** Single- and recurring tasks should only be used to manipulate the UI; this is
because these tasks are expected to return immediately. If they do not, the UI will hang.

Therefore, in order to execute (parts of) your personal app code, always use 'schedule_threaded',
which will be explained below in this tutorial section.

# Continue

The general tutorial continues with: [[Scheduled Single Exectution Tasks|Tutorial-Scheduler-Single-Execution-Task]].