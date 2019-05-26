## Quick setup (mode)

Quick setup is an option to create a simple server vary quickly.

**For example (server code):**
```python
from MultiSC.MultiServer.quick_setup.manager import (
    ProtocolsManager,
    Runner,
)
@ProtocolsManager.add("math", "sum")
def func2(query):
    return query["a"] + query["b"]


Server = Runner()
Server.run()
```

and that it, you have server that can sum 2 numbers.

there is an option to add monitor to your server.
monitor is an object that get every request after it processed by the protocol object,
monitor can save data and make analyses it can even black list user or close the connection

**Monitor example:**
```python
@MonitorManager.add("client_info_printer")
def monitor(self, query):
    self.logger.info(query.other)
    # if you want to close the connection -> self.monitor_actions["CloseConnection"].start_action()
```

monitor gets 2 arguments (self, query):  
1. **self**: its the monitor object, and its contain logger, db, monitor_actions
2. **query**: its the response+request object that contain response and request values
