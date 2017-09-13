Yang notifications & headers + bundled messages

This document defines a new notification message format, using yang-data.  Included are:

* a new notification mechanism and encoding to replace the one way operation of RFC-5277

* a set of common, transport agnostic message header objects to support functionality such as multiple subscriptions for single notification record, event severity, message signing, message loss discovery, message de-duplication, originating process identification.

* how to bundle multiple event records into a single notification message.

* how to ensure these new capabilities are only used with capable receivers.