## Overview
AWS IoT communicates via [MQTT](https://aws.amazon.com/what-is/mqtt/) using [topics](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html) to send [payloads](https://docs.aws.amazon.com/iot/latest/developerguide/topicdata.html). This document explains the topic and payload structure. See [this](https://docs.aws.amazon.com/pdfs/whitepapers/latest/designing-mqtt-topics-aws-iot-core/designing-mqtt-topics-aws-iot-core.pdf#designing-mqtt-topics-aws-iot-core) paper for a good example of topic design.

## Topic Tree
### Project-Defined Topics
- `dt/`: used for telemetry (data)
    - `neo/`: Commands relating to this project. Kind of redundant here, but encapsulates so that other (future) projects won't interfere
        - `operations/`: Available operations; actions that an IoT device can perform
            - `hubble/`: Specific to Alexi's Pi
                - `req/`: Request that data be queried/retrieved
                - `res/`: Location to send this data; included in the request payload
- `cmd/`: used to send commands
    - `neo/`: Commands relating to this project. Kind of redundant here, but encapsulates so that other (future) projects won't interfere
        - `hubble/`: Specific to Alexi's Pi
            - `req/`: Request that a command be performed
            - `res/`: Send a result of the performed command (success/failure); included in the request payload
### AWS-Defined Topics
- `$aws/events/presence/connected/{deviceId}`: Fires when the device connects
- `$aws/events/presence/disconnected/{deviceId}`: Fires when the device disconnects

## Circular Message Passing
todo: talk about how the operation-sending flow works

## Events
AWS IoT also publishes to some of its own events that can be used for IoT device status, job status, etc. More information [here](https://docs.aws.amazon.com/iot/latest/developerguide/iot-events.html).