# Data Message Generation and Logging

This directory contains the scripts-typr behaviours developed in Visual Components to emulate the generation, exchange, and logging of data messages within the industrial plant scenario. These scripts overcome the limitation of Visual Components, which does not natively simulate data message exchanges between industrial assets, by introducing custom communication-related behaviours and a dedicated logging component.

The goal of these implementations is not to model the payload of messages, but to capture their **traffic patterns, timing, size, and communication requirements**, enabling the generation of realistic datasets representative of industrial communication systems.

---

## Overview of Implemented Components and Behaviours

The following elements are introduced and used throughout the scenario:

- **CommunicationModule** (signal-type behaviour): signal through which generated message information is exposed.
- **ComTriggerSignal** (signal-type behaviour): event trigger for aperiodic message generation.
- **ComInfoSignal** (signal-type behaviour): auxiliary signal used to dynamically update message parameters.
- **CommunicationModuleScript** (script-type behaviour): core logic for message generation.
- **MessageLogger** (custom component): collects and logs all generated messages, positions, and states.

These elements interact with existing component behaviours to generate both periodic and aperiodic (event-driven) data messages and to store them in structured datasets.

To incorporate the new data message generation functionality into a component, the following steps must be followed:

1. Create and add the **CommunicationModule**, **ComTriggerSignal**, and **ComInfoSignal** signals to the component.
2. Create a new script-type behaviour for the component and copy the code in the **CommunicationModuleScript** file provided in this repository.
3. Edit the list of messages in the CommunicationModuleScript for the particular component. 

Finally, add the MessageLogger component to the scenario.

## CommunicationModuleScript

The CommunicationModuleScript handles the generation of data messages within the scenario. It encapsulates all the logic required to define, generate, and expose communication messages (periodic and aperiodic) associated with a given component. The script operates according to the following three main steps.

**1. Message Definition**

Each instance of the CommunicationModuleScript defines a list of the messages that the corresponding component is able to transmit. For each message, a set of parameters is configured:

- Message identifier
- Origin and destination components
- Message size
- Generation type (periodic or aperiodic)
- Periodicity (for periodic messages)
- Latency and reliability requirements
- Acknowledgement (ACK) requirement

The values of these parameters are derived from industrial traffic models specified by 3GPP. 

**2. Generation of Periodic Messages**

Periodic messages are generated within the OnRun() method of the CommunicationModuleScript, which is executed continuously during the simulation runtime. For each periodic message, the script keeps track of its next generation time.

The sendMsg() method writes the message metadata into the CommunicationModule signal of the component. Any other component connected to this signal can access the message information whenever the signal value is updated. This mechanism is used by the MessageLogger to collect and store all periodic messages generated in the scenario.

<p align="center">
  <img src="../figures/CommModuleScript_PeriodicMessages.png" width="300">
</p>

<p align="center">
  <em>Figure 1. Diagram flow of the generation of periodic messages in the OnRun() method of the CommunicationModuleScript.</em>
</p>

**3. Generation of Aperiodic Messages**

Aperiodic messages are generated in response to events occurring during the simulation, such as sensor activations, state transitions, or requests received from other components.

When such an event occurs, the component updates the ComTriggerSignal with a value identifying the event type. Any CommunicationModuleScript connected to this signal automatically executes its OnSignal() method upon detecting the change.

Inside the OnSignal() method, the script determines which message should be generated based on the received event identifier and then invokes the sendMsg() method. As in the periodic case, the message metadata is written to the CommunicationModule signal, making it available to all connected components.

<p align="center">
  <img src="../figures/CommModuleScript_AperiodicMessages.png" width="400">
</p>

<p align="center">
  <em>Figure 2. Diagram flow of the generation of aperiodic messages in the OnSignal() method of the CommunicationModuleScript.</em>
</p>

While most message parameters are statically defined, some messages require parameters that vary at runtime. A representative example is the AGV controller, which sends task assignment messages to different AGVs. Although these messages share identical characteristics, their destination changes depending on the assigned AGV.

The ComInfoSignal is used to dynamically update the varying parameter (e.g., the destination AGV identifier). The value of ComInfoSignal is passed to the sendMsg() method and incorporated into the generated message. The CommunicationModuleScript interprets the meaning of ComInfoSignal according to the specific message being generated.

---

## Message Logging and Dataset Generation

The `MessageLogger` is a dedicated component developed to collect and store all relevant information generated during the simulation. It includes several script-based behaviours responsible for logging different types of data into CSV files. 
To create and add the MessageLogger to the layout, a basic component (for example, a cube) must first be inserted into the scenario. This basic component is then extended by adding the following behaviours in order to transform it into the MessageLogger component:

### `Get&ConnectCommunicationModules` and `CommCollector` behaviours

The `Get&ConnectCommunicationModules` behaviour establishes connections between the `CommunicationModule` signal of every component in the scenario and the `CommCollector` behaviour within the `MessageLogger`. These connections are created at the start of the simulation through the `OnStart()` method.

Each time a component generates a new message and updates its `CommunicationModule` signal, the `OnSignal()` method of the `CommCollector` behaviour is triggered. The message metadata is then read and logged into the `data_communications.csv` file following a predefined format.

### `PositionCollector` behaviour

The `PositionCollector` behaviour tracks the position and orientation of all components in the scenario. At the start of the simulation, the initial position and orientation of every component are logged to the `data_positions.csv` file. During execution, the behaviour periodically checks the current position and orientation of all components. If the position of a component changes by more than a configurable threshold, a new entry is logged. In the provided datasets, positions are checked every 0.5 seconds and logged when the displacement exceeds 1 mm.

### `StateCollector` behaviour

Operational states of components are logged by the `StateCollector` behaviour. Components that may transition between different states include a statistics-type behaviour that updates their operational state during execution. The `StateCollector` periodically monitors these state variables and logs a new entry in the `data_states.csv` file whenever a change is detected.

### AGV Malfunctions Events

In addition to the centralized logging, each AGV independently logs malfunction and repair events. These events are generated by the `FailureScript` behaviour of each AGV and detected by the corresponding `ResourceScript` behaviour. Whenever a malfunction occurs or is resolved, the event is recorded in a dedicated file named `data_Failures_AGV#Y.csv`, where `#Y` identifies the AGV. The logged data follow the same format conventions used for the rest of the dataset. More information on the implementation of AGV malfunctions is provided in: [Visual-Components_Industrial-Plant-Layout repository](https://github.com/uwicore/Visual-Components_Industrial-Plant-Layout).

---

## Output Files

The scripts in this directory generate the following CSV files:

- `data_communications.csv`: logged communication messages
- `data_positions.csv`: component positions and orientations
- `data_states.csv`: component operational states
- `data_Failures_AGV#Y.csv`: AGV-specific failure and repair events



