The action system is the system used to queue up actions and later call them once v-blank occurs. An action is a collection of two words: a pointer to a procedure which should be called when the action is processed, and an associated value which should be passed to that procedure as a parameter. The procedure is expected to return a word which then becomes the new associated value for the respective action. When the associated value for an action is zero, this indicates that that action should no longer be processed - it is finished.

The action system allows for two types of actions: periodic and continuous. Periodic actions are meant to be processed for a number of frames before finishing; continuous actions are meant to be processed indefinitely with no particular ends in mind - they may be finished when certain conditions are met, but not based on an explicit timeframe. The action system can be decomposed into subsystems for periodic actions - the periodic action system - and for continuous actions - the continuous actions system. The design of these subsystems is discussed further below in their respective sections.

The reasons for having actions and an action system are that it allows for the encapsulation, organization, and timing of procedures. Actions can be conceptualized as packets consisting of a procedure and an associated value; actions can take place over a finite period of time and be organized into sets, or they can work continuously; and actions have predictable timing: they are triggered by v-blank and can be called at most once per frame (1/60th of a second for NTSC).

# Table of Contents
1. [Periodic Action System](#periodic-action-system)
2. [Continuous Action System](#continuous-action-system)

# Periodic Action System
**Periodic Action Packet**

| Data | Size (bytes) |
| :--- | :---: |
| Procedure Pointer | 2 |
| Associated Value | 2 |

Periodic actions are composed into packets. Each packet has a procedure pointer and an associated value. Both the pointer and value are a single word, or two bytes. It is assumed that all procedures are in the same code bank and so a single word for the procedure pointer is enough. The associated value can be used to hold a pointer as well as a direct value - this can be useful in circumstances where there is more data relevant to a periodic action than could be contained in a single word. The associated value is also used to indicate whether or not a periodic action is finished. A non-zero associated value indicated an unfinished periodic action while a zero value indicates a finshed periodic action.

The packet for periodic actions does not include information about how packets should be arranged together - this is handled by the periodic action buffer.

![Periodic Action Buffer Diagram](images/periodic_action_buffer_diagram.png)

The periodic action system uses a circular buffer of packets to store a sequence or sequences of actions. There are pointers to start of the circular buffer's contents, the end of the circular buffer's contents, the first action set marker (if any), the last action set marker (if any), and a count of the number of elements currently in the circular buffer.

The periodic action system, unlike the continuous action system, allows for actions to be grouped into sets - a collection of actions which will all be processed together. Only the first action set in the circular buffer will be processed at a time such that no two actions from different actions sets will be processed together. This means that multiple periodic actions can be processed during the processing for the Periodic Action System. This is useful, for example, for allowing multiple entities to move across the screen at the same time. Actions will be executed in the same order that they were added to their respective set.

These action sets are denoted using action set markers. These markers are placed at the end of a set of actions to indicate that every element from the marker to either the previous action set marker (if there are multiple action sets in the circular buffer) or the start of the circular buffer (if there is only a single action set) belongs to a distinct set. If there are actions which are not followed at some point by an action set marker, then these actions cannot belong to a set; such actions will not be processed by the periodic action system. Periodic actions must be organized into a set in order to be processed. The reason for this requirement is that it prevents the premature processing of actions if a set is being built up. Otherwise, there could be a scenario in which the program is adding actions to build a set, v-blank occurs in the middle of this - triggering processeing for the periodic action system - and some actions are processed before others which have yet to be added, and so these actions would not be processed together as might have been intended.

Action set markers are not actions themselves, but they use the periodic action packet structure. Packets for action set markers contain a null pointer for the procedure pointer and a pointer to the next action set marker for the associated value. If the action set marker is the last in the buffer (there is no next marker), then the associated value will hold a null pointer too.

As a result of this design, action set markers form a linked list within the circular buffer. While the circular buffer was used to allow for the rapid insertion and deletion of elements in a first-in-first-out fashion, the linked list of markers allows for the locations of the next marker to be found quickly. This is useful, for example, when an action set has been completed and the pointer to the next marker needs to be set.

Note that the periodic action system must be set up by calling the ```resetActionSystem``` procedure in ```actions.s```. This will also set up the continuous action system.

Relevant procedures for the periodic action system include the following:
* ```resetActionSystem``` to initialize or reset the periodic action system.
* ```addPeriodicAction``` to add a periodic action.
* ```markPeriodicActionSet``` to add an action set marker, thus marking a periodic action set.
* ```processPeriodicActions``` to process the periodic actions in the first non-empty action set.

These procedures are in ```actions.s```. More details on these procedures can be found in the respective header comments in this file.

# Continuous Action System
**Continuous Action Packet**

| Data | Size (bytes) |
| :--- | :---: |
| Procedure Pointer | 2 |
| Associated Value | 2 |
| Next Packet Pointer | 2 |
| Last Packet Pointer | 2 |

Continuous actions are composed into packets. Packets for continuous actions, like periodic action packets, have a procedure pointer and an associated value. However, they also have a pointer to the next and last continuous action packets. It is assumed that all procedures are in the same code bank and so a single word for the procedure pointer is enough. The associated value can be used to hold a pointer as well as a direct value - this can be useful in circumstances where there is more data relevant to a periodic action than could be contained in a single word. Since the continuous action buffer, and by extension all continuous action packets, are located in the same bank a couple of words are enough for the pointers to the next and previous continuous action packet pointers.

The continuous action system uses a pair of doubly linked lists. One list contains packets which are active. That is, packets which being used for continuous actions. The other list contains inactive packets. That is, packets which are not being used for continuous actions. The use of two doubly linked list allows active and inactive packs to be added and removed arbitrarily.

Note that the continuous action system must be set up by calling the ```resetActionSystem``` procedure from ```actions.s```. This will also set up the periodic action system.

Relevant procedures for the continuous action system include the following:
* ```addContinuousAction``` to add a continuous action.
* ```removeContinuousAction``` to remove a continuous action.
* ```processContinuousActions``` to process all continuous actions.

These procedures are in ```actions.s```. More details on these procedures can be found in the respective header comments in this file.