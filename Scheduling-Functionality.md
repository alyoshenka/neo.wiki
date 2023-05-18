As a user, I want to be able to select an operation, then select a time, then have that operation be performed at that time. For example, I could schedule the LED board to print a message saying "Welcome home from school roommates, there is food on the stove please help yourself" at 3pm tomorrow. From a technical perspective, how is this achieved?

1. Operation and schedule data are input via the Dibiasky web application
1. This data is formatted into a topic:
```js
const publishTopic = 'cmd/neo/schedule/req' // The topic to send this request to
const scheduledOperation = { // The payload to send
    responseTopic: 'cmd/neo/schedule/res', // The topic to send a success/failure message of the scheduling process to
    executeAt: '', // The time for the operation to run
    operationTopic: 'cmd/neo/hubble/req', // The topic to publish the operation to
    operation: { // The operation to run; This is what `neo` will interpret
        responseTopic: 'cmd/neo/hubble/res', // The topic to send a success/failure message of the operation itself
        module: 'neopolitan', // The module operation
        subCommand: 'update', // Additional (optional) data the operation needs
        friendlyName: 'Run Neopolitan Update with Options', // Optional display name
        options: [ say: 'hello world', speed: 'fast', 'wrap': True ], // Additional options, if required by the operation
    }
};
```
3. The operation is published to the topic: `publish(publishTopic, scheduledOperation);`
1. An IoT Topic Rule receives the payload: `Manage` -> `Message routing` -> `Rules`, selects from it, then invokes a lambda using the payload selected using SQL
    - `TimeDataToLambda`: `SELECT * FROM '/cmd/neo/schedule/req` -> `ReceiveScheduleFunction`