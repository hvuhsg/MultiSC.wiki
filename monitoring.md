## monitoring

#### how to create monitor?
every monitor must inherit from Monitor Class

**Monitor Class:**
```python
class Monitor:
    def __init__(self, name, logger):
        self.logger = logger
        self.name = name

        self.db = temp_db

    def is_active(self):
        return True

    def run_on(self, query):
        if self.is_active():
            try:
                self.setup(query)
                self.handle(query)
                self.finish(query)
            except SkipException as skip:
                self.logger.info("skip {} monitor: {}".format(self.name, skip))

    def setup(self, query):
        pass

    def handle(self, query):
        pass

    def finish(self, query):
        pass

    def log_error(self, error, name=None):
        if name is None:
            name = self.name
        error_msg = "{} {}: {}".format(name, type(error), error)
        self.logger.info(error_msg)
```


### Example for monitor:
```python
from ..monitor import Monitor, SkipException
from ...Exceptions.CloseConnection import CloseConnection
from ...__config__.monitors_config import BlockPentestActive, BlockPentestMaxErrors


class BlockPentest(Monitor):
    def __init__(self):
        self.logger = logging.getLogger("SecurityHandler")
        self.name = "SecurityMonitor"
        self.max_count_errors = BlockPentestMaxErrors
        super().__init__(self.name, self.logger)

    def is_active(self):
        return BlockPentestActive

    def setup(self, query):
        if "client_address" not in query.other:
            raise SkipException("client dose not have ip address")
        if (
            query.other["client_address"][0] not in self.db
        ):  # self.db is from Monitor class
            self.db[query.other["client_address"][0]] = dict()

    def handle(self, query):
        if "error_count" not in self.db:
            self.db["error_count"] = 0
        if query.error:
            self.db["error_count"] += 1
        if self.db["error_count"] == self.max_count_errors:
            self.db["error_count"] = 0
            raise CloseConnection("{}: too many errors".format(self.name))

    def finish(self, query):
        pass
```

create your monitor and restore it in monitors/monitor_classs dictionary

next open the monitorfactory.py file  
import your monitor  
and add it to the self.monitors list  
**good luck!**  