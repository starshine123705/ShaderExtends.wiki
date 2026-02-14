# 欢迎来到 ShaderExtends Wiki

`ShaderExtends` 是一个专为 **tModLoader (FNA)** 开发的底层增强库。它为 Terraria 模组开发者提供了使用 **Shader Model 5.0**（包括顶点、像素和计算着色器）的能力，并完美解决了跨平台（D3D11 与 OpenGL）的兼容性痛点。

### 核心特性
*   **Shader Model 5.0 支持**：突破原生系统的限制，支持现代着色器特性。
*   **计算着色器 (Compute Shader)**：允许在 GPU 上进行高性能通用计算。
*   **统一后端架构**：自动适配 DirectX 11 和 OpenGL，编写一次，到处运行。
*   **高效内存管理**：内置原生内存池 (`NativeMemoryPool`)，降低托管堆 GC 压力。
*   **简化的工作流**：提供类似 `SpriteBatch` 的 `Begin/Draw/End` 渲染上下文。

### 快速导航
1.  [[快速开始]] - 环境搭建与基础加载
2.  [[API 核心参考]] - 深入了解接口定义
3.  [[FCS 编译体系]] - 关于自定义着色器格式
4.  [[已知问题与常见问答]] - 避坑指南

---
> **项目状态**：当前处于早期开发阶段。如果您发现任何 Bug，欢迎在 [Steam 评论区](https://steamcommunity.com/sharedfiles/filedetails/?id=3149806495) 或 GitHub Issue 提交。