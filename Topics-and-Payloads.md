## Overview
AWS IoT communicates via [MQTT](https://aws.amazon.com/what-is/mqtt/) using [topics](https://docs.aws.amazon.com/iot/latest/developerguide/topics.html) to send [payloads](https://docs.aws.amazon.com/iot/latest/developerguide/topicdata.html). This document explains the topic and payload structure. See [this](https://docs.aws.amazon.com/pdfs/whitepapers/latest/designing-mqtt-topics-aws-iot-core/designing-mqtt-topics-aws-iot-core.pdf#designing-mqtt-topics-aws-iot-core) paper for a good example of topic design.

## Topic Tree

## Circular Message Passing
todo: talk about how the operation-sending flow works

## Events
AWS IoT also publishes to some of its own events that can be used for IoT device status, job status, etc. More information [here](https://docs.aws.amazon.com/iot/latest/developerguide/iot-events.html).