# Archimesh 安装步骤（Windows）

## 前置
- 电脑：Windows（Alex 的电脑）
- 先装 Blender，建议 4.5 LTS，从 blender.org 下载安装

## 方法 A：Blender 4.2 及以上（推荐）
1. 打开 Blender
2. 点顶部菜单 Edit > Preferences
3. 左边点 Get Extensions
4. 如果提示，先点 Allow Online Access
5. 顶部搜索框输入 Archimesh
6. 点 Install，等安装完成
7. 关掉 Preferences

## 方法 B：Blender 4.1 及以前
1. 打开 Blender
2. Edit > Preferences > Add-ons
3. 搜索框输入 Archimesh
4. 在 Add Mesh: Archimesh 前打勾启用
5. 关掉 Preferences

## 方法 C：Blender 5.x，扩展库里装不上时
1. 打开 https://github.com/voxel-wiz/Archimesh_Blender_Addon
2. 点 Code > Download ZIP，下载到本地并解压
3. 打开 Blender，Edit > Preferences > Get Extensions（或 Add-ons）
4. 点 Install from Disk，选择解压后的文件夹 / `blender_manifest.toml` 所在目录
5. 启用后检查 Shift + A > Mesh 里有没有 Archimesh

## 验证
- 在 3D 视图按 Shift + A > Mesh > Archimesh，能看到 Room、Door、Window、Stairs、Roof 等
- 或按 N 打开右侧栏，Create 标签里有 Archimesh 面板
- 试做一个 Room：放好 3D 游标，点 Room，改长宽高，墙和门窗能出来就是装好了

## 常见问题
- 搜不到 Archimesh：先确认 Blender 版本是 4.2+，并且点了 Allow Online Access；老版本用方法 B
- 装完找不到入口：重启一次 Blender，再看 Shift + A > Mesh
- 不要用 pip 安装，Archimesh 不是 pip 包
