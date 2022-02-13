Yes, that's the idea, but if you don't need a Node, there is no reason to really use an EntityNode. The Entity is already enough to use the physics or render a mesh with a material, etc..
So, really the EntityNode exist only for the cases where you need the node, few cases:
- You want to compose a scene using the editor
- You need a node to interact with other nodes
But if you can avoid create the node, it's even better.
For example, is possible to spawn an entity using another one as template, create_entity_from_prefab: 
https://github.com/GodotECS/godex/blob/8e1c35c5b975f2ef8c53dfb26683fa87eba7e358/modules/godot/nodes/ecs_world.h#L160
You could just create a new EntityNode to spawn another instance of such Entity,  but you can avoid to create a new EntityNode by using the above method --^