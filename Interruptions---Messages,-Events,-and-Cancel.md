It is possible to create and catch exceptions in the normal flow of a workflow.

There are 3 steps:
- Add Cancel Boundary Event
- Add Script Task
- Add something to the script

Here is an example workflow. The HowMany activity has a Cancel Boundary event. The Cancel Boundary event has a Script Activity.
![](https://github.com/sartography/cr-connect-bpmn/blob/dev/src/assets/images/cancel_event_workflow.png)

The Cancel Boudary Event can have any name you want. In this example, we use the name TokenReset.

![](https://github.com/sartography/cr-connect-bpmn/blob/dev/src/assets/images/cancel_event_task.png)

The Script Event is where you put the code you want to execute as part of the Cancel. In our example, we update a study and print "New Title".

![](https://github.com/sartography/cr-connect-bpmn/blob/dev/src/assets/images/cancel_event_script.png)