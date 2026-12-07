# wuwangyu — 大学 3D 建模插件库

目标：做一所真实大学的 3D 建筑模型（大学级别，具体学校/校区待定）。

## 已装插件

### 1. Archimesh（首选，已装）
- 用途：房间、墙、门、窗、楼梯、屋顶等建筑构件，一键生成
- 费用：免费
- 来源：Blender 官方扩展库（Blender 4.2+ 从 Get Extensions 安装）；Blender 5.x 兼容版见 `plugins/archimesh/README.md`
- 安装步骤：见 `plugins/archimesh/README.md` 和 `plugins/archimesh/INSTALL-Windows.md`

### 2. Bonsai（备选，未装，先了解）
- 原名 BlenderBIM，免费开源 IFC / BIM 工具
- 用途：需要出正式 IFC 数据、图纸、构件信息时再用
- 安装：Blender 里 Edit > Preferences > Get Extensions，搜 Bonsai，点 Install（约 150MB，需 Blender 4.2+）
- 注意：不要用 `pip install bonsai`，那是另一个不相关的东西

## 不首选
- Archipack 2.x：参数化墙门窗好用，但约 €49 + VAT，低预算先不用

## 目录
- `plugins/archimesh/` — Archimesh 安装说明
- `plugins/bonsai/` — Bonsai 说明
- `university-model/` — 大学模型后续放这里（学校名待定）
