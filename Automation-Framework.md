# YANG PUSH Based Generalized Network Control Automation  

The scope of the YANG PUSH Based Generalized Network Control Automation framework includes:

a) Generalize the target-trigger-notify construct defined in the draft-ietf-netconf-subscribed-notifications and draft-ietf-netconf-yang-push into event-condition-action construct described in draft-ietf-supa-generic-policy-info-model and  draft-ietf-supa-generic-policy-data-model.

b) Define a network control event class as a sub-class of SUPAPolicyEvent from the SUPA data model. 

c) Reuse the conditions that trigger YANG push notification to trigger the SUPA events.

d) Define a network control condition class as a sub-class of SUPAPolicyCondition from the SUPA data model.

e) The SUPA condition will reference the “periodic” and “on-change” conditions defined in draft-ietf-netconf-yang-push and the filters defined in the Smart Filter draft.

f) Define a network control action class as a sub-class of SUPAPolicyAction from the SUPA data model.

g) Describe the information flow between the instances of event, condition, and action defined in b), d), and f).
