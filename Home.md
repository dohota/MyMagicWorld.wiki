## Welcome to the MyMagicWorld wiki!
#### MyMagicWorld游戏本体：（branch：mw）
<!-- world/

 ├── world.py   
 
 ├── ecs.py          # entity / component / system 管理
 
 ├── chunk_manager.py
 
 ├── event_bus.py    #事件系统，job system什么的 --> 事件总线让系统间只通过“事件”通信，降低依赖
 
一个chunk是一个实体，包含很多block。特殊block可被当作实体

 world/
 
 ├── world.py  # 生命周期 & 总调度
 
 ├── chunk.py
 
 ├── chunk_manager.py
 
 ├── block.py
 
 ├── block_registry.py
 
 ├── world_gen.py
 
 ├── save_load.py

ecs/
 ├── entity.py
 
 ├── component.py
 
 ├── system.py
 
 ├── ecs_world.py

gameobject/
 ├── player.py
 
 ├── item_entity.py
 
 ├── components/
 
 │   ├── transform.py
 
 │   ├── velocity.py
 
 │   ├── collider.py
 
 │   ├── health.py
 
 │   ├── inventory.py
 
 │   └── camera.py

systems/

 ├── input_system.py
 
 ├── movement_system.py
 
 ├── collision_system.py
 
 ├── gravity_system.py
 
 ├── combat_system.py
 
 ├── pickup_system.py

render/
 ├── renderer.py
 
 ├── camera.py
 
 ├── chunk_renderer.py
 
 ├── mesh_builder.py
 
 ├── block_texture_atlas.py
 
 ├── entity_renderer.py
 
 ├── ui_renderer.py
 
 └── debug_draw.py

utils/

 ├── math.py
 
 ├── aabb.py
 
 ├── raycast.py
 
 ├── timer.py
 
 ├── config.py //各种全局配置

core/

 ├── input.py
 
 ├── keybinds.py
 
 ├── ui/