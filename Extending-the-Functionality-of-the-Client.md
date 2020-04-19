The simulator has been implemented using the strategy and state design patterns - as a result, it is easy for users to add a new state or strategy to the Client.

### Adding a New State
1. Create a new Python file in /states, naming it {{state}}.py, where {{state}} is the name of your state.
2. Modify the `/states/__init__.py` file, adding `from states import {{state}}`
3. Set up your new state by adding the following code to your {{state}}.py file:
```
from states import state

class {{state}}State(state.State):

	def __init__(self, client):
		super().__init__(client)
```
4. You can now override the methods contained within `/states/state.py` with functionality specific to your new state. Define the method(s) you wish to override within your class. Any methods not overridden will have the default implementation of raising the exception "Not implemented".
5. You now need to modify your Client to integrate your new state. Modify `client.py` (contained within /src), adding the following code:  
* `self.{{state}}State = {{state}}.{{state}}State(self)` within the `__init__(self)` method
* ``` 
  def get{{state}}State(self):
      return self.{{state}}State
  ```
6. You can now add your new, custom code to `client.py` to alter it's state!  

### 
### Adding a New Strategy
1. Create a new Python file in /strategies, naming it {{strategy}}.py, where {{strategy}} is the name of your strategy.
2. Modify the `/strategies/__init__.py` file, adding `from strategies import {{strategy}}`
3. Set up your new strategy by adding the following code to your {{strategy}}.py file:
```
from strategies import strategy

class {{strategy}}Strategy(strategy.Strategy):

	def calculate_(self):
```
It is within this `calculate_(self)` method that you should write the logic for your strategy.  

4. You now need to modify your Client to integrate your new strategy.
   * To replace the default server strategy (BiggestServer), modify `client.py` (contained within /src), replacing `self.serverStrategy = biggestserver.BiggestServer()` with `self.serverStrategy = {{strategy}}.{{strategy}}Strategy()` within the `__init__(self)` method.
   * Otherwise, define a new strategy variable within the `__init__(self)` which can then be used by the Client.
5. You can now add your new, custom code to `client.py` to make it use a new strategy!  