# FCS 编译体系

### 什么是 .fcs？
`.fcs` (Flexible Compiled Shader) 是本项目的专有着色器容器格式。

**为什么不使用原生 XNB？**
1.  **多后端支持**：一个 `.fcs` 文件同时包含了 DXBC (D3D11), SPIR-V/GLSL (OpenGL) 的二进制数据。
2.  **元数据绑定**：内部自动存储了常量缓冲区偏移、顶点布局（Input Elements）以及线程组大小（用于 Compute Shader）。

### 编译流程
1.  编写标准的 HLSL（Shader Model 5.0 及其以下特性） 代码。
2.  将hlsl着色器文件放到Input文件夹内
3.  运行 `FCSCompiler.exe `。
4.  编译器会分析着色器签名，并打包成压缩的二进制文件（基于 Brotli 压缩），输出至Output文件夹内。

### 顶点布局映射
如果你在 HLSL 中定义了自定义顶点结构：
```hlsl
struct VS_INPUT {
    float3 pos : POSITION;
    float4 col : COLOR;
    float2 uv  : TEXCOORD;
};
```
`ShaderExtends` 会自动解析并生成 `ShaderVertexLayout`，确保 CPU 端传入的数据能正确对齐到 GPU。