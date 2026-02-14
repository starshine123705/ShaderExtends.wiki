# 快速开始

### 1. 引用库文件
将 `ShaderExtends.dll` 添加到你的模组项目引用中。如果是发布到 tModLoader，请确保在 `build.txt` 中添加：
```text
modReferences = ShaderExtends
```

### 2. 准备着色器文件
本库不直接读取 `.fx` 或 `.hlsl`。你需要使用配套的 **FCSCompiler**（位于仓库根目录的 `FCSCompiler.zip`）将 HLSL 代码编译为 `.fcs` 格式。

### 3. 基础代码实现

在你的 Mod 代码中，按照以下步骤初始化并绘制：

#### 初始化上下文
```csharp
using ShaderExtends.Base;

// 建议在 Mod.Load 或特定渲染器中初始化
private FNARenderContext _renderContext;
private IFCSMaterial _myMaterial;

public void Init() {
    _renderContext = new FNARenderContext(Main.instance.GraphicsDevice);
    // 加载编译好的 fcs 文件
    _myMaterial = FCSShaderFactory.CreateMaterial(Main.instance.GraphicsDevice, "Assets/MyShader.fcs");
}
```

#### 执行渲染
```csharp
public void Draw() {
    // 1. 开始批处理
    _renderContext.Begin(material: _myMaterial);
    
    // 2. 更新参数
    _myMaterial.Parameters["uTime"].SetValue((float)Main.time);
    _myMaterial.Parameters["uColor"].SetValue(Color.AliceBlue);
    
    // 3. 提交绘制
    _renderContext.Draw(myTexture, new Vector2(100, 100), Color.White);
    
    // 4. 结束并刷新到 GPU
    _renderContext.End();
}
```