Solid arrows are actual dependencies, dotted arrows are dependencies for tests only.

`dependency of project 1` --> `project 1` Read as "dependency goes into project".
```mermaid
flowchart LR
  clj-http-client
  clj-i18n
  clj-kitchensink
  clj-rbac-client
  clj-shell-utils
  clj-typesafe-config
  comidi
  dujour-version-check
  jruby-deps
  jruby-utils
  jvm-ssl-utils
  ring-middleware
  stockpile
  structured-logging
  trapperkeeper
  trapperkeeper-authorization
  trapperkeeper-comidi-metrics
  trapperkeeper-filesystem-watcher
  trapperkeeper-metrics
  trapperkeeper-scheduler
  trapperkeeper-status
  trapperkeeper-webserver-jetty10
  openvox-server
  openvoxdb

  clj-i18n ==> clj-http-client
  jvm-ssl-utils ==> clj-http-client
  clj-kitchensink -.-> clj-http-client
  trapperkeeper -.-> clj-http-client
  trapperkeeper-webserver-jetty10 -.-> clj-http-client

  clj-kitchensink ==> clj-i18n
  
  clj-http-client ==> clj-rbac-client
  clj-i18n ==> clj-rbac-client
  clj-kitchensink ==> clj-rbac-client
  ring-middleware ==> clj-rbac-client
  trapperkeeper ==> clj-rbac-client
  trapperkeeper-webserver-jetty10 -.-> clj-rbac-client

  clj-i18n ==> clj-shell-utils
  clj-kitchensink ==> clj-shell-utils
  trapperkeeper ==> clj-shell-utils

  clj-kitchensink ==> comidi

  clj-http-client ==> dujour-version-check
  clj-kitchensink -.-> dujour-version-check
  trapperkeeper -.-> dujour-version-check
  trapperkeeper-webserver-jetty10 -.-> dujour-version-check

  clj-i18n ==> jruby-utils
  jruby-deps ==> jruby-utils
  clj-kitchensink ==> jruby-utils
  ring-middleware ==> jruby-utils
  trapperkeeper ==> jruby-utils

  clj-i18n ==> jvm-ssl-utils
  
  clj-http-client ==> ring-middleware
  clj-kitchensink -.-> ring-middleware
  trapperkeeper -.-> ring-middleware
  trapperkeeper-webserver-jetty10 -.-> ring-middleware

  clj-i18n ==> stockpile

  clj-i18n ==> trapperkeeper
  clj-kitchensink ==> trapperkeeper
  clj-typesafe-config ==> trapperkeeper
  
  clj-i18n ==> trapperkeeper-authorization
  clj-kitchensink ==> trapperkeeper-authorization
  clj-rbac-client ==> trapperkeeper-authorization
  ring-middleware ==> trapperkeeper-authorization
  jvm-ssl-utils ==> trapperkeeper-authorization
  trapperkeeper ==> trapperkeeper-authorization
  trapperkeeper-webserver-jetty10 -.-> trapperkeeper-authorization
  
  comidi ==> trapperkeeper-comidi-metrics
  trapperkeeper-metrics ==> trapperkeeper-comidi-metrics
  clj-kitchensink -.-> trapperkeeper-comidi-metrics
  trapperkeeper -.-> trapperkeeper-comidi-metrics
  trapperkeeper-status -.-> trapperkeeper-comidi-metrics
  trapperkeeper-webserver-jetty10 -.-> trapperkeeper-comidi-metrics

  trapperkeeper ==> trapperkeeper-filesystem-watcher
  clj-kitchensink ==> trapperkeeper-filesystem-watcher
  clj-i18n ==> trapperkeeper-filesystem-watcher

  comidi ==> trapperkeeper-metrics
  clj-i18n ==> trapperkeeper-metrics
  clj-kitchensink ==> trapperkeeper-metrics
  ring-middleware ==> trapperkeeper-metrics
  trapperkeeper ==> trapperkeeper-metrics
  trapperkeeper-authorization ==> trapperkeeper-metrics
  clj-http-client -.-> trapperkeeper-metrics
  
  clj-i18n ==> trapperkeeper-scheduler
  clj-kitchensink ==> trapperkeeper-scheduler
  trapperkeeper ==> trapperkeeper-scheduler
  
  clj-kitchensink ==> trapperkeeper-status
  trapperkeeper ==> trapperkeeper-status
  trapperkeeper-scheduler ==> trapperkeeper-status
  ring-middleware ==> trapperkeeper-status
  comidi ==> trapperkeeper-status
  clj-i18n ==> trapperkeeper-status
  trapperkeeper-authorization ==> trapperkeeper-status

  clj-i18n ==> trapperkeeper-webserver-jetty10
  clj-kitchensink ==> trapperkeeper-webserver-jetty10
  jvm-ssl-utils ==> trapperkeeper-webserver-jetty10
  trapperkeeper ==> trapperkeeper-webserver-jetty10
  trapperkeeper-filesystem-watcher ==> trapperkeeper-webserver-jetty10
  clj-http-client -.-> trapperkeeper-webserver-jetty10
  
  clj-shell-utils ==> openvox-server
  comidi ==> openvox-server
  dujour-version-check ==> openvox-server
  clj-http-client ==> openvox-server
  jruby-utils ==> openvox-server
  clj-i18n ==> openvox-server
  clj-kitchensink ==> openvox-server
  clj-rbac-client ==> openvox-server
  ring-middleware ==> openvox-server
  jvm-ssl-utils ==> openvox-server
  trapperkeeper ==> openvox-server
  trapperkeeper-authorization ==> openvox-server
  trapperkeeper-comidi-metrics ==> openvox-server
  trapperkeeper-filesystem-watcher ==> openvox-server
  trapperkeeper-metrics ==> openvox-server
  trapperkeeper-scheduler ==> openvox-server
  trapperkeeper-status ==> openvox-server
  trapperkeeper-webserver-jetty10 ==> openvox-server
  openvox-server ==> openvox-server

  comidi ==> openvoxdb
  clj-i18n ==> openvoxdb
  clj-kitchensink ==> openvoxdb
  jvm-ssl-utils ==> openvoxdb
  stockpile ==> openvoxdb
  structured-logging ==> openvoxdb
  trapperkeeper ==> openvoxdb
  trapperkeeper-authorization ==> openvoxdb
  trapperkeeper-metrics ==> openvoxdb
  trapperkeeper-status ==> openvoxdb
  trapperkeeper-webserver-jetty10 ==> openvoxdb
```

Without openvox-server/openvoxdb
```mermaid
flowchart LR
  clj-http-client
  clj-i18n
  clj-kitchensink
  clj-rbac-client
  clj-shell-utils
  clj-typesafe-config
  comidi
  dujour-version-check
  jruby-deps
  jruby-utils
  jvm-ssl-utils
  ring-middleware
  stockpile
  structured-logging
  trapperkeeper
  trapperkeeper-authorization
  trapperkeeper-comidi-metrics
  trapperkeeper-filesystem-watcher
  trapperkeeper-metrics
  trapperkeeper-scheduler
  trapperkeeper-status
  trapperkeeper-webserver-jetty10

  clj-i18n ==> clj-http-client
  jvm-ssl-utils ==> clj-http-client
  clj-kitchensink -.-> clj-http-client
  trapperkeeper -.-> clj-http-client
  trapperkeeper-webserver-jetty10 -.-> clj-http-client

  clj-kitchensink ==> clj-i18n
  
  clj-http-client ==> clj-rbac-client
  clj-i18n ==> clj-rbac-client
  clj-kitchensink ==> clj-rbac-client
  ring-middleware ==> clj-rbac-client
  trapperkeeper ==> clj-rbac-client
  trapperkeeper-webserver-jetty10 -.-> clj-rbac-client

  clj-i18n ==> clj-shell-utils
  clj-kitchensink ==> clj-shell-utils
  trapperkeeper ==> clj-shell-utils

  clj-kitchensink ==> comidi

  clj-http-client ==> dujour-version-check
  clj-kitchensink -.-> dujour-version-check
  trapperkeeper -.-> dujour-version-check
  trapperkeeper-webserver-jetty10 -.-> dujour-version-check

  clj-i18n ==> jruby-utils
  jruby-deps ==> jruby-utils
  clj-kitchensink ==> jruby-utils
  ring-middleware ==> jruby-utils
  trapperkeeper ==> jruby-utils

  clj-i18n ==> jvm-ssl-utils
  
  clj-http-client ==> ring-middleware
  clj-kitchensink -.-> ring-middleware
  trapperkeeper -.-> ring-middleware
  trapperkeeper-webserver-jetty10 -.-> ring-middleware

  clj-i18n ==> stockpile

  clj-i18n ==> trapperkeeper
  clj-kitchensink ==> trapperkeeper
  clj-typesafe-config ==> trapperkeeper
  
  clj-i18n ==> trapperkeeper-authorization
  clj-kitchensink ==> trapperkeeper-authorization
  clj-rbac-client ==> trapperkeeper-authorization
  ring-middleware ==> trapperkeeper-authorization
  jvm-ssl-utils ==> trapperkeeper-authorization
  trapperkeeper ==> trapperkeeper-authorization
  trapperkeeper-webserver-jetty10 -.-> trapperkeeper-authorization
  
  comidi ==> trapperkeeper-comidi-metrics
  trapperkeeper-metrics ==> trapperkeeper-comidi-metrics
  clj-kitchensink -.-> trapperkeeper-comidi-metrics
  trapperkeeper -.-> trapperkeeper-comidi-metrics
  trapperkeeper-status -.-> trapperkeeper-comidi-metrics
  trapperkeeper-webserver-jetty10 -.-> trapperkeeper-comidi-metrics

  trapperkeeper ==> trapperkeeper-filesystem-watcher
  clj-kitchensink ==> trapperkeeper-filesystem-watcher
  clj-i18n ==> trapperkeeper-filesystem-watcher

  comidi ==> trapperkeeper-metrics
  clj-i18n ==> trapperkeeper-metrics
  clj-kitchensink ==> trapperkeeper-metrics
  ring-middleware ==> trapperkeeper-metrics
  trapperkeeper ==> trapperkeeper-metrics
  trapperkeeper-authorization ==> trapperkeeper-metrics
  clj-http-client -.-> trapperkeeper-metrics
  
  clj-i18n ==> trapperkeeper-scheduler
  clj-kitchensink ==> trapperkeeper-scheduler
  trapperkeeper ==> trapperkeeper-scheduler
  
  clj-kitchensink ==> trapperkeeper-status
  trapperkeeper ==> trapperkeeper-status
  trapperkeeper-scheduler ==> trapperkeeper-status
  ring-middleware ==> trapperkeeper-status
  comidi ==> trapperkeeper-status
  clj-i18n ==> trapperkeeper-status
  trapperkeeper-authorization ==> trapperkeeper-status

  clj-i18n ==> trapperkeeper-webserver-jetty10
  clj-kitchensink ==> trapperkeeper-webserver-jetty10
  jvm-ssl-utils ==> trapperkeeper-webserver-jetty10
  trapperkeeper ==> trapperkeeper-webserver-jetty10
  trapperkeeper-filesystem-watcher ==> trapperkeeper-webserver-jetty10
  clj-http-client -.-> trapperkeeper-webserver-jetty10
```