# toyRenderer

> [!NOTE]
> 本仓库是早期参考 [tinyrenderer](https://github.com/ssloy/tinyrenderer) 实现的 **C++ 版本**。
> 现在已经用 **TypeScript + Canvas** 完整重写了一版，所有章节的代码都放在 [skychx/toy-renderer-ts](https://github.com/skychx/toy-renderer-ts)，并提供了[在线演示](https://toy-renderer.supercodepower.com/)；配套博客专栏《十天自制软渲染器》也已在 [supercodepower.com](https://supercodepower.com/docs/toy-renderer/index) 同步更新。

## 项目与教程一览

| 名称 | 链接 | 说明 |
| --- | --- | --- |
| **博客专栏** | [十天自制软渲染器](https://supercodepower.com/docs/toy-renderer/index) | 配套中文教程，已更新全部 10 天主线 + 4 篇番外，内嵌可交互 Canvas 演示 |
| **TypeScript + Canvas 版（推荐）** | [skychx/toy-renderer-ts](https://github.com/skychx/toy-renderer-ts)（[在线演示](https://toy-renderer.supercodepower.com/)） | 零第三方依赖重写版，按章节独立组织，可在浏览器直接运行，包含 WebGPU 与性能优化番外 |
| **C++ 版（本仓库）** | [skychx/toyRenderer](https://github.com/skychx/toyRenderer) | 早期 C++ 实现，比原版 tinyrenderer 多了一些实现思路注释（历史版本，不再继续更新） |

## 章节目录

本项目参考经典图形学教程 [tinyrenderer](https://github.com/ssloy/tinyrenderer) 的代码实现。以下是博客教程、TypeScript + Canvas 版代码与本仓库 C++ 分支的对应关系：

| 章节（博客教程） | TypeScript + Canvas 版 | C++ 版（本仓库） |
| --- | --- | --- |
| [〇、前言](https://supercodepower.com/docs/toy-renderer/index) | [toy-renderer-ts](https://github.com/skychx/toy-renderer-ts) | [main](https://github.com/skychx/toyRenderer/tree/main) |
| [day1：环境搭建](https://supercodepower.com/docs/toy-renderer/day1-env-setup) | [days/day01](https://github.com/skychx/toy-renderer-ts/tree/main/days/day01) | — |
| [day2：画一条线](https://supercodepower.com/docs/toy-renderer/day2-draw-line) | [days/day02](https://github.com/skychx/toy-renderer-ts/tree/main/days/day02) | [day02-line-drawing-algorithm](https://github.com/skychx/toyRenderer/tree/day02-line-drawing-algorithm) |
| [day3：画一个三角形](https://supercodepower.com/docs/toy-renderer/day3-draw-triangle) | [days/day03](https://github.com/skychx/toy-renderer-ts/tree/main/days/day03) | [day03-triangle-drawing-algorithm](https://github.com/skychx/toyRenderer/tree/day03-triangle-drawing-algorithm) |
| [day4：Z-buffering](https://supercodepower.com/docs/toy-renderer/day4-Z-buffering) | [days/day04](https://github.com/skychx/toy-renderer-ts/tree/main/days/day04) | [day04-z-buffer](https://github.com/skychx/toyRenderer/tree/day04-z-buffer) |
| [day5：透视投影](https://supercodepower.com/docs/toy-renderer/day5-Perspective-projection) | [days/day05](https://github.com/skychx/toy-renderer-ts/tree/main/days/day05) | — |
| [day6：移动相机](https://supercodepower.com/docs/toy-renderer/day6-Moving-the-camera) | [days/day06](https://github.com/skychx/toy-renderer-ts/tree/main/days/day06) | — |
| [day7：着色器](https://supercodepower.com/docs/toy-renderer/day7-Shaders) | [days/day07](https://github.com/skychx/toy-renderer-ts/tree/main/days/day07) | — |
| [day8：Phong 光照与法线贴图](https://supercodepower.com/docs/toy-renderer/day8-Normal-mapping) | [days/day08](https://github.com/skychx/toy-renderer-ts/tree/main/days/day08) | [lesson_06_tangent_space](https://github.com/skychx/toyRenderer/tree/lesson_06_tangent_space) |
| [day9：阴影](https://supercodepower.com/docs/toy-renderer/day9-Shadow-mapping) | [days/day09](https://github.com/skychx/toy-renderer-ts/tree/main/days/day09) | — |
| [day10：环境光遮蔽](https://supercodepower.com/docs/toy-renderer/day10-Ambient-occlusion) | [days/day10](https://github.com/skychx/toy-renderer-ts/tree/main/days/day10) | — |
| [番外：透视校正插值](https://supercodepower.com/docs/toy-renderer/extra1-Perspective-correct-interpolation) | [days/extra-perspective](https://github.com/skychx/toy-renderer-ts/tree/main/days/extra-perspective) | — |
| [番外：卡通渲染](https://supercodepower.com/docs/toy-renderer/extra2-Toon-shading) | [days/extra-toon](https://github.com/skychx/toy-renderer-ts/tree/main/days/extra-toon) | — |
| [番外：用 WebGPU 重写一遍](https://supercodepower.com/docs/toy-renderer/extra3-WebGL) | [days/extra-webgpu](https://github.com/skychx/toy-renderer-ts/tree/main/days/extra-webgpu) | — |
| [番外：软渲染器性能优化](https://supercodepower.com/docs/toy-renderer/extra4-Software-optimization) | [days/extra-webgpu-optimized](https://github.com/skychx/toy-renderer-ts/tree/main/days/extra-webgpu-optimized) | — |
