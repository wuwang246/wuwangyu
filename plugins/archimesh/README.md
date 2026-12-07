# Archimesh — Blender 建筑插件（已选）

免费，一键生成房间、门、窗、楼梯、屋顶等建筑构件，适合先搭大学教学楼、图书馆、宿舍这些单体建筑。

## 来源
- 首选：Blender 官方扩展库，Blender 4.2+：Edit > Preferences > Get Extensions，搜 Archimesh，点 Install
- Blender 5.x 兼容版（公开 GitHub 项目）：
  - https://github.com/voxel-wiz/Archimesh_Blender_Addon — Archimesh Blender 5.0 Addon，含完整的 `__init__.py` 和 `achm_*.py`
  - https://github.com/Odhexe/archimesh-1.2.5-blender5-fix — Archimesh 1.2.5 在 Blender 5.x 的兼容补丁
  - https://github.com/Zenkaikazuha/Fix-Archimesh-for-Blender-5.1 — Blender 5.1 修复版
- 官方手册：https://docs.blender.org/manual/en/latest/addons/add_mesh/archimesh.html

本仓库只存安装说明和来源链接，不复制第三方插件代码，安装时从上面官方/公开来源取最新版。

## 快速安装（Windows，见 INSTALL-Windows.md）
1. 装 Blender，建议 4.5 LTS
2. Blender 4.2+：Edit > Preferences > Get Extensions，Allow Online Access，搜 Archimesh，Install
3. Blender 4.1 及以前：Edit > Preferences > Add-ons，搜 Archimesh，打勾启用
4. 使用：Shift + A > Mesh > Archimesh，或按 N 打开右侧栏 Create 标签
5. 先试一个 Room：把 3D 游标放到位置，点 Room，在侧栏改长宽高
