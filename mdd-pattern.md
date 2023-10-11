# Log Pattern
* DiagnosticLogger: create a singleton through which all diagnostic messages are reported. The singleton is used to configure the destination of the messages.
* DiagnosticContexts - add contextual information to diagnostic messages. See [MDC](https://logback.qos.ch/manual/mdc.html).
* TypedDiagnostics - implement a hierarchy of types of diagnostic messages.
