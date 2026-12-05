---
name: dxrmc-terrain-validation
description: 核验 DXRMC 重建树的地形命令范围、分页资源退休与 GPU 性能，复跑固定场景 baseline 并比较真实帧时间。适用于地形生产、Work Graph、meshlet 和 OIT 相关的回归与性能评估。
---

# DXRMC 地形验证

按[地形验证工作流](../../../rebuild/Illusion/src/probes/terrain_validation/README.md)选与改动有关的检查。命令以重建树的 Illusion 工程为根。任务涉及 JVM 命令分段或描述符退休时运行对应 host 脚本；涉及 shader、GPU 工作分发或回收时补实机检查。报告标明哪些用了模拟 fence，哪些来自真实 GPU。

性能对照保留原始 capture、每轮 CSV 和两份清单，使用工作流中的 compare.py。发现 P99 回退时，按场景分开核对 JFR 的锁、分配和区块构建，以及 GPU 时间线上的 WG、mesh、OIT。显存峰值与搬迁量用各自单位记录。没有采到的计数标为缺测；光栅、重建和呈现的时间分别归属。

对闪烁、残影、透明边缘或缺面，给出存档、路线、配置和观察位置，让用户在动态场景确认。把可重复的操作更新在工作流，把渲染契约更新在[地形计划](../../../docs/jvm_terrain_geometry_plan.md)。
