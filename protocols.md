## Protocols

every protocol inherit from protocol
and must have tow arguments
1. name (protocol name)
2. functions (protocols functions, dict object in this format {'function_name': callable_object})  

```python
class Protocol:
    def __init__(self, name, functions):
        self.name = name
        self.functions = functions

    def handle(self, query):
        function_name = query["function"]
        if function_name not in self.functions:
            query.add_error(
                "function {} not found".format(function_name), code=arg_not_found
            )
            return
        func = self.functions[function_name]
        func(query)

    def get_name(self):
        return self.name
```

every function gets one argument query  
query is an object that contain request values + state object

state object is object that contain the connection state like protocol group and any value  
that the protocol insert to it

protocol group is argument in the state object that save the current protocol group that the user can access

every protocol can edit the query object and the state object inside it.


### Example of protocol
```python
from ..protocol import Protocol
from ...Exceptions.CloseConnection import CloseConnection
from ...Exceptions.TestException import TestException


class TestProtocol(Protocol):
    def __init__(self):
        self.name = "TestProtocol"
        self.function = {"test": self.test}
        super().__init__(self.name, self.function)

    def test(self, query):
        if query["message"] == "block":
            query.change_settings("block socket", True)
        elif query["message"] == "close":
            raise CloseConnection("client request to close socket")
        elif query["message"] == "error":
            raise TestException("Error by request")
        else:
            all_query = query.get_response(all=True)
            all_query.pop("Response")
            query.add_response(all_query)
```

after you create the protocol you need to store it in MultiServer\protocols\protocols_objects
to register the protocols to the protocol factory edit the protocols\protocols_groups\groups.py file
and add it to group or create a new group

```python
#  base group of protocols
base_group = Group("base_group", 0)
base_group.add_protocol("UserProtocol", UserProtocol())
base_group.add_protocol("CompanyProtocol", CompanyProtocol())
# new protocol -> base_group.add_protocol("<protocol name>", protocol_object)
```