# YANG PUSH Based Generalized Network Control Automation  

The scope of the YANG PUSH Based Generalized Network Control Automation framework includes:

a) Generalize the target-trigger-notify construct defined in the draft-ietf-netconf-subscribed-notifications and draft-ietf-netconf-yang-push into event-condition-action construct described in draft-ietf-supa-generic-policy-info-model and  draft-ietf-supa-generic-policy-data-model.

b) Define a network control event class as a sub-class of SUPAPolicyEvent from the SUPA data model. 

c) Reuse the conditions that trigger YANG push notification to trigger the SUPA events.

d) Define a network control condition class as a sub-class of SUPAPolicyCondition from the SUPA data model.

e) The SUPA condition will reference the “periodic” and “on-change” conditions defined in draft-ietf-netconf-yang-push and the filters defined in the Smart Filter draft.

f) Define a network control action class as a sub-class of SUPAPolicyAction from the SUPA data model.

g) Describe the information flow between the instances of event, condition, and action defined in b), d), and f).

h) Augment SUPAPolicyClause from the SUPA data model to evaluate the datastore states, including the network control event states, operational states, and outputs of RPCs.

i) Augment SUPAPolicyAction from the SUPA data model to have the capabilities to perform the following actions, to compliment the YANG notifications:

1. Immediate network re-configuration

2. Scheduling one time or periodic such reconfigurations in the future

3. Calling an RPC defined by one of the YANG models supported by the network

4. Dynamic linking/unlinking parent and child data stores supported by the network

j) Identify the notifications, RPCs, and configured subscription provisioning invokable from SUPA.

k) Describe the binding of the high level SUPA definition to the YANG RPCs and Notifications which comprise our set of external actions. This includes: 

1. Automated provisioning toolkit for subscriptions, event streams, and driving one way notifications.

2. Need to define the universe of actions to bind to existing work: 

   I. One time push of push-update,

   II. Set up of a subscription,

   III.	Issue another existing notification

Network Working Group                                         I. Bryskin
Internet-Draft                                       Huawei Technologies
Intended status: Informational                                    X. Liu
Expires: April 4, 2018                                             Jabil
                                                                 E. Voit
                                                           Cisco Systems
                                                                A. Clemm
                                                                  Huawei
                                                             H. Birkholz
                                                          Fraunhofer SIT
                                                                 T. Zhou
                                                                  Huawei
                                                         October 1, 2017

