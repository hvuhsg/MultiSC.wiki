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

