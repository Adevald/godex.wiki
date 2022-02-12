### ECS

- Its like a service class that makes all work with Godex more simple and convenient
- It works like a glue for World and Pipeline, it can set one active `World` and one active `Pipeline`
Core singleton of Godex, it uses for registering components, databags, systems, events, access to it, activating pipelines and other stuff.

### World
Imagine it like a big container for all informante
- How to register any stuff for it?
- You can think at the World like a container, that contains all the Component/Event storages, DataBags and etc.

### Pipeline
- Pipeline is just able to execute some systems on the world.
- Some systems that divided in stages, inside stages all systems executes in parallel.
- Can be built through Editor or manually (currently only through C++)

### PipelineBuilder
- Uses for building and baking pipelines from itself.
- You can add system to pipeline builder
- Then it will take into account all components, databags, events and other things allowed in systems, to build a Pipeline.
- Also you can specify execute order (before/after some system) of systems explicitly, to manage system execution order.

### Components
- Can be as usual struct or C++ class, can use _bind_methods, _set and _get for using in godot.

### Databag
- Global piece of data, can store any possible data as struct or class, uses for parallel dependency resolution in Pipelines

TODO: 
- 1. Non-obvious way to connect (and any relations between it) godex entites with godotNode3D/2D Entity in C++. Strange situation when you init ecs but it doesnt linked to NodeEntity, but also can contain TransformComponent. Currently its a really important proble with smooth integration and intercation ecs entities with NodeEntities. Here always be some issues because of different nature of OOP and ECS in Godot, but it can be reduced to a minimum using some QoL stuff