This is a generic component that can be tailored for various log shippers via fluentd plugins. Each plugin has separate requirements. They all will forward our main fluentd container running as part of OakOS. Only the logs from the installed services will be sent.

* GCP Stackdriver
* Logz.io
* Loggly
* Splunk
