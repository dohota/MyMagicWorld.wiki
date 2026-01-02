## mw1分支:

有了vcpkg.json：vcpkg 自动进入 manifest 模式, VS Code + CMake Tools 会自动配合：
✅ 不用手动执行 vcpkg install xxx
✅ 只改 vcpkg.json
✅ CMake / VS Code 会自动下载、自动删除

***

vcpkg 所管理的库叫 ports
每个库都有一个目录和配置文件（portfile.cmake），指定：
源码 URL（通常是 GitHub、官方 release 压缩包）
依赖的其他库
构建选项（CMake、编译宏、patch 等）


***

该项目配置：目前用的是m4系列的macos，ide用vscode（装了clangd和cmake的插件）
brew下载了cmake，ninja，vcpkg，然后项目好像就能自动识别了
点击左下角的启动按钮，就能自动启动项目了


***

先用sdl2+opengl，然后可以试试加上openal和raknet/boost.asio,ui就使用imgui，物理引擎也可以抄开源的
再试试换用sdl3/glfw是什么效果（可以仿照minetest的代码）
接下来再试试用bgfx/filament换掉opengl，然后用the forge来写（性能很好），最后全都自己手写，可以参考sokol库
构建方面暂定：cmake+ninja+vcpkg，等项目超过十万行再考虑别的

底层和操作系统/硬件打交道的代码用c语言，上层用c++ ecs架构，其中chunk会特殊一点，一堆方块视为一个entity

## v1.x:
src/main.cpp：用于创建窗口，开始游戏（world）

    /world：
    world.cpp：管理system，entity，component，管理chunk
    chunk.c：管理chunk（一大组方块），block（单个方块）

    /system：
    input.c：输入系统
    render.c：渲染系统 （含ui绘制）
    system.cpp: 移动系统，战斗系统
    camera.c：
    
    /game_object：
    entity.cpp：允许增加删除组件，查找组件。用于创造实体（如玩家，掉落物等小东西，不适合创造百万个方块）
    component.c：实体的组件(一般都是结构体)

    /util：
        ├── math.c 有关数学类的
        ├── aabb.c
        ├── raycast.c
        ├── timer.c
        ├── config.c 各种全局配置

    /core：
    shader.xx：OpenGL着色器等配置
    # 有关窗口，输入，声音，渲染的底层库，之后这里可以放sokol文件


## 大项目可以写成这样：
src/main.cpp：用于创建窗口，开始游戏（world）

    /world：
 ├── world.py        
 ├── ecs.py          # entity / component / system 管理
 ├── chunk_manager.py
 ├── event_bus.py    #事件总线让system之间只通过“事件”通信

一个chunk是一个实体，包含很多block。特殊block可被当作实体
#### Job Graph： 把各种system的update方法拆成很多极小的任务（Job），用“依赖关系图”而不是“调用顺序”来驱动执行。如：更新 128 个 Transform
#### 传统模型（单线程思维）：函数调用 + Tick：顺序是“人为规定的”，大量时间在 等，很难自动并行改一个模块就可能破全局顺序
Scheduler（调度器）负责：找到“没有依赖”的 Job，分配到线程池，动态负载均衡，尽量减少线程空转。即job graph基于线程池之上，线程池又基于os给的线程/进程

***

 /world：
 ├── world.py  # 生命周期 & 总调度
 ├── chunk.py
 ├── chunk_manager.py
 ├── block.py
 ├── block_registry.py
 ├── world_gen.py
 ├── save_load.py

/ecs：
 ├── entity.py
 ├── component.py
 ├── system.py
 ├── ecs_world.py

/gameobject：
 ├── player.py
 ├── item_entity.py
 ├── components/
 │   ├── transform.py
 │   ├── velocity.py
 │   ├── collider.py
 │   ├── health.py
 │   ├── inventory.py
 │   └── camera.py

/systems：
    render_system/
        ├── renderer.py
        ├── camera.py
        ├── chunk_renderer.py
        ├── mesh_builder.py
        ├── block_texture_atlas.py
        ├── entity_renderer.py
        ├── ui_renderer.py
        └── debug_draw.py
    ├── input_system.py
    ├── movement_system.py
    ├── collision_system.py
    ├── gravity_system.py
    ├── combat_system.py
    ├── pickup_system.py

/core：
 ├── input.py
 ├── keybinds.py
 ├── ui/
 │   ├── inventory_ui.py
 │   ├── hotbar.py
 │   └── crosshair.py