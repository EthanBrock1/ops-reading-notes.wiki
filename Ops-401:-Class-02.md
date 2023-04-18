**Ops Reading Class 02**

# AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story

1. Explain the levels of abstraction in AWS to someone without a technical background.
    - essentually it would be like saying someone has a phone, they don't need/want to know how the phone is actually sending the message they just want it to send the message
2. What are the control plane and data plane responsible for in container abstraction?
    - Control Plane:  responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
    - Data Plane:  that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.
3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
- The Function Abstraction:  its event-driven model. Not only can you invoke Lambda directly (for example, via the Amazon API Gateway), but you can trigger a Lambda function upon an event in another AWS service (for example, an upload to Amazon S3 or a change in an Amazon DynamoDB table).

### Things I want to know more about.