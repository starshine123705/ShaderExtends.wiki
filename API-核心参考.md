# API 核心参考

### `FNARenderContext`
这是开发者交互最多的类 - 管理着渲染批处理的状态机。

| 方法 | 说明 |
| :--- | :--- |
| `Begin(...)` | 开始批处理。支持设置 `BlendState`, `Material` 等。 |
| `Draw(...)` | 提交一个绘制项。内部会自动计算顶点缓冲区偏移。 |
| `End()` | 结束当前批处理并执行所有累积的渲染操作。 |

### `IFCSMaterial`
代表一个具体的材质实例。

*   **`Parameters`**: 一个 `Dictionary<string, FCSParameter>`，用于访问着色器中的常量缓冲变量。
*   **`SourceTexture`**: 纹理数组，对应着色器中的 `t0`, `t1` 等槽位。
*   **`SyncToDevice()`**: 强制将本地修改的参数同步到 GPU。

### `FCSParameter`
提供类型安全的参数设置。

*   `SetValue(float)`
*   `SetValue(Vector2/3/4)`
*   `SetValue(Matrix)`
*   `SetValue(Color)`：自动处理为 `Vector4`。

### 生命周期管理
由于涉及大量的非托管资源（D3D11 资源/GL 句柄），请务必在不再使用时调用 `Dispose()`。