# Shoe Ground Fix v2.3.0

Project Zomboid B42 模组，为 Frockin Splendor! Vol.3 / Vol.5 的 16 个鞋类 `clothingItem` 类型抬升鞋底，修复可变身形环境下鞋底陷地。目标版本 42.22.2（revision `3d39148846`）。

## 为什么 2.3.0 改了实现方式

2.2.x 通过 clothingItem 的 `m_Shader` 在顶点着色器里抬升。原版渲染器会使用它，但 **OldPoint 的 Overhead 模式经 Viewpoint 渲染，Viewpoint 的模型绘制流程不读取每个模型的 shader**，因此在 OldPoint 下抬升完全不生效。

2.3.0 把抬升直接烘焙进网格顶点：每款鞋使用一份抬升后的 FBX 副本，XML 的 `m_MaleModel` / `m_FemaleModel` 指向该副本。这样无论原版还是 OldPoint/Viewpoint 渲染，位移都在网格里，效果一致。

## 当前内容

- 覆盖 **16 款**：Vol.5 的 9 款与 Vol.3 的 7 款，共 **16 个 XML**。
- **15 款抬升 30 mm**；`KIU_THBoots` 抬升 **40 mm**。
- 共 **21 个抬升网格 FBX**（男女模型相同的款式共用一份）。
- 不含着色器文件，也不含 `<m_Shader>` 声明。
- 位移按每个 Model 的 `Lcl Scaling` 换算：`本地位移 = mm / 1000 / scaleY`，因此不同导出单位的模型在游戏内都抬升相同高度。

## 覆盖名单

**Vol.5（9 款）**：`FF_Boots_HF_New`、`FF_Boots_HF_New_Long`、`FF_Boots_HF_New_Longer`、`FF_Boots_HF_New_Longest`、`FF_Boots_HighHeels`、`FF_Boots_UGG_DwarfHeel`、`FF_Boots_UGG_Heel`、`FF_Boots_UGG_KneehighHeel`、`FF_Boots_UGG_ThighhighHeel`。

**Vol.3（7 款）**：`KIU_Heels`、`KIU_Heels_High`、`KIU_Heels_Low`、`KIU_Boots`、`KIU_LongBoots`、`KIU_THBoots`、`KIUx_Woman_Shoe`。

其中只有 `KIU_THBoots` 使用 40 mm；其余 15 款使用 30 mm。

## 来源与安装

XML 来源于 Frockin Splendor! Vol.3 / Vol.5，网格是基于来源 FBX 的抬升副本（只改顶点 Y，蒙皮数据不变）。将仓库内容放入 `Zomboid/mods/ShoeGroundFix/` 并启用本模组。

模组加载顺序应排在 Frockin Splendor! Vol.3 / Vol.5 之后，使同名 XML 覆盖生效。两份 `mod.info` 以 `loadModAfter` 声明这两个来源 ID；它不自动安装来源模组，来源模组本身所需的 Frockin Backstage 仍需安装。

## 验证状态

- 静态/几何校验 261/261 通过：16 个 XML、21 个 FBX；每个网格相对来源只改 Y，位移量与 `Lcl Scaling` 一致，XZ 和蒙皮簇不变；XML 可解析、无 `m_Shader`、路径引用完整。
- 21 个输出 FBX 全部通过游戏同款 jassimp/Assimp 加载检查。
- **真实客户端显示尚未验证**：需分别检查原版视角与 OldPoint Overhead 下的鞋底高度、着地表现、模型渲染，以及掉落物外观。由于位移在网格里，掉落的鞋也会比原版高约 3 cm，这是该实现方式的已知外观变化。

## 历史

- v2.2.x：16 个 XML + 2 个着色器变体（6 个 shader 文件），OldPoint 下无效。
- 更早的静态网格版本：17 个网格 / 12 个 XML / 0.02 m。
- 历史数据不代表 v2.3.0 的资源数量或实现方式。
