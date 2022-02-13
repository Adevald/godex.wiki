Welcome to the godex wiki!

### About API organization
Generally, there is no internal API. You can use anything you need. Said that, everything that is marked with unsafe it means that you must be 100% sure about what  you are telling the API to do, otherwise it may crash. Those APIs, are generally used by GDScript, where the check is done ahead those API calls, so it would be redundant to check for the same thing twice.

And the reason why you don't use the unsafe API in C++ is because you don't need to.
Indeed, in C++ you can just use the Query to fetch the data from the component, and set it directly.
To make it more clear:
In GDScript, when you write a component, under the hood it uses `ECS::unsafe_component_set_by_name()`. While in C++, you can just assign the data directly:

`component.variable_name = 10.0;`
