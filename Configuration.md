## Location
By default, you can find the configuration file to etc folder, the filename is defined by the daemon which use this library.

The configuration file can be specify in the command line.

## Sample of configuration file
```
[mqtt]
server=tcp://127.0.0.1:1883
keepalive=300
topic=main_topic_of_daemon

[log]
level=1
destination=cerr
module=
function=

[mqttlog]
enable=true
topic=logger/main_topic_of_daemon
level=1
module=
function=

```

## mqtt section
Specify the mqtt provider.
 - `server` to define mqtt server url (default tcp://127.0.0.1:1883)
 - `topic` specify the topic (default value is defined by the daemon which use this library)
 - `keepalive` specify keepalive, in second (default 300)
 - `timeout` specify the timeout, in second (default 5)
 - `user` specify a user for mqtt authentication
 - `password` specify a password for mqtt authentication, not use if user is empty

## log section
Describe the log file.
 - `level` to define log level, 1 to 7 or FATAL|ERROR|WARNING|INFO|VERBOSE|DEBUG|TRACE (default 1)
 - `destination` to specify log destination cout, cerr, clog or a file (default cerr)
 - `module` to limit log on a source file
 - `function` to limit log on a single function

## mqttlog section
Define
 - `enable` to specify log destination cout, cerr, clog or a file (default cerr)
 - `topic` to specify log destination cout, cerr, clog or a file (default cerr)
 - `level` to define log level, 1 to 7 or FATAL|ERROR|WARNING|INFO|VERBOSE|DEBUG|TRACE (default 1)
 - `module` to limit log on a source file
 - `function` to limit log on a single function

## Comments
To comment a line don't use character # but character ;
