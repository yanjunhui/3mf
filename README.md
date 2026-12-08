<!-- Created by Yanjunhui -->

# 3MF

[English](#english) · [简体中文](#简体中文)

[Chen Bookmark /「辰」书签](Twelve-Hours-Bookmarks/Chen/)

## English

This repository contains only 3D print models for public release. It is not a design workspace or a place to store intermediate files.

### What belongs here

- Organize designs by model or series. Model folders may contain only **3MF and STL files** plus renders for the same version (PNG, JPG, or WebP).
- **Every multicolor model must include renders showing the full color scheme.** Base the renders on the actual release files and match the colors and regions in the 3MF. Show each color variant, both sides of a two-sided model, and the complete assembly when applicable. Do not present renders as photos of a physical print.
- Do not upload source files, drafts, test candidates, duplicate archives, standalone G-code, slicer logs, cached settings, or unrelated files. This README documents the release rules.

### Pre-release checks

1. **Slice the same release geometry in both Bambu Studio and Creality Print.** Use a compatible printer, nozzle, material, and color mapping in each slicer. Do not reuse K3 print settings in Bambu Studio or vice versa. Open and re-slice each native 3MF in its intended slicer.
2. Check part count, geometry, orientation, build-plate contact, colors, material assignments, and any applicable critical layers, fine lettering, channels, overhangs, supports, and wipe towers. Opening a file, viewing a preview, or seeing a time estimate does not count as a slicing check.
3. Publish only after both checks pass and no slicer warnings remain unresolved. Fix model or settings issues and re-slice the affected output before release. Do not add files that have not been fully checked. Digital validation does not prove a physical print has been made.

## 简体中文

本仓库只存放准备公开发布的 3D 打印模型。它不是设计工作仓，也不存放中间产物。

### 入库范围

- 按作品或系列建目录。模型目录只允许 **3MF、STL** 和与该版本配套的**渲染图**（PNG、JPG 或 WebP）。
- **多色模型必须附完整配色渲染图。** 图应基于实际交付模型，颜色和分区与 3MF 对应；有不同配色版本时逐一对应，双面作品展示正反面，有装配关系时展示完整装配。渲染图不得冒充实物照片。
- 不上传源码、草稿、测试候选、重复压缩包、独立 G-code、切片日志、配置缓存或无关文件。本页仅用于维护仓库规则。

### 发布前验收

1. **分别用 Bambu Studio 和 Creality Print 实际切片。** 两边从同一份待发布几何出发，各自选择兼容的打印机、喷嘴、材料及分色配置；不要把 K3 工程的打印参数直接套进 Bambu Studio，反之亦然。要发布的原生 3MF 必须在对应切片器中重新打开并复切。
2. 校对零件数、几何、朝向、贴床、配色及材料映射，检查关键层、细笔画、孔道、悬垂／支撑和擦料塔（适用时）。仅能打开文件、看到预览或预估耗时，不算切片验证。
3. 两边都通过且没有未处理的切片警告，才可发布。发现问题先修正模型或对应工艺，再重新切片验证受影响的输出。验证未完成的文件不入库；数字验证不等于已实物打印。
