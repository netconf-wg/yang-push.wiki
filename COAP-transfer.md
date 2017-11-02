# Problem statement for COAP transfer

This probelem statement derives an initial gap analysis and illustrates a first set of solution approaches in regard to augmenting YANG data stores based on the CoAP Management Interface with YANG Push capabilities.

A binary transfer mechanism for YANG Subscribed Notifications addresses both the requirements of constrained-node networks and the need for semantic interoperability via self-descriptiveness of the corresponding data in motion.

The current problem statement can be found here:

https://datatracker.ietf.org/doc/draft-birkholz-yang-push-coap-problemstatement/

# Graveyard

These are the items and notes that lead to the composition of the current problem-statement:

There are several extensions on COAP:
* RFC 7641
  * Extends options for block message fragmentation
* draft-ietf-core-coap-pubsub-02
  * Proposes a broker role and new APIs, for topic registration, message distribution. So that nodes from different domains can communicate.
* draft-ietf-core-yang-cbor-05
  * Mapping YANG schema to cbor encoding
  * Encoding XPATH 
* draft-ietf-core-comi-01
  * Similar to RESTCONF
  * use COAP to access datastore and data node resources specified in YANG

However, no YANG Push capabilities mentioned, i.e., stream both event and yang datastore with conditions. It’s reasonable to address COAP transfer for streaming notifications.

At least two options to start building the solution seem to be viable:

* Two Interactions
  * a post of a filter expression to a collection ressource, which returns an URI that will be the URI to do a get with observe option on
  * a get get with observe option on that new ressource

* One Interaction
  * a fetch with a body content that is the expression filter on a specfifc ressource

Some exploration has to go into the pros and cons of both approaches. It is already clear that the use of UDP based CoAP is targeted at 1000Hz and below, higher than that the use of TCP is recommended if you require strict ordering of messages.

Detection of loss and resend capabilities are covered in the main CoAP RFC.

In general, the solution could include the following items:
* Describe interactions when subscription is COMI and notification is COAP
  * Set COAP observer mode
  * Set COAP URI, token
  * Message interactions
  * Consider both dynamic and configured subscriptions. How COAP as a transport can fit the two modes?
* Give examples on interactions encoded by COAP/CBOR. 
