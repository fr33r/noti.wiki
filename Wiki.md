## Mission

`noti` strives to [Do One Thing and Do It Well](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well) (DOTADIW):

>to provide a standardized interface for sending notifications across multiple mediums at scale.

Modern software applications are likely to have some aspect that issues notifications via some delivery medium, such as SMS, email, etc. Companies that rely on software, or sell software as service, typically have to take on the burden of constructing, testing, and maintaining their own notification infrastructure. Instead of having countless APIs all with similar goals but varying implementations, `noti` has been created to serve as the standardized abstraction for notification operations. With `noti`, you receive a highly-scalable application to handle your notification needs.

## Contents

1. [Up & Running]()
2. [Development]()
    - [Code Formatting]()
    - [Testing]()
3.  [Code Documentation]()
4. [Design & Architecture]()
    - [Content Negotiation]()
    - [Conditional Requests]()
    - [Cross Origin Resource Sharing (CORS)]()
    - [Database Entity Relationship Diagram]()
    - [Ubiquitous Language]()
    - [Domain Model]()
    - [System Sequence Diagram]()
    - [Jaeger Tracing & OpenTracing]()
    - [HTTP & REST]()
    - [Applied Design Patterns]()
    - [Use Case Diagram]()
5. [Major System Dependencies]()
    - [Jaeger Tracing]()
    - [MySQL]()
    - [Apache Kafka]()
    - [Schema Registry]()
6. [Metrics]()
    - [Graphite & Grafana]()