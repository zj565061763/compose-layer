# Changelog

## 2.0.0

### ⚠️ Breaking Changes

- **提升运行与编译基线**：`minSdk` 由 21 提升至 24，Java 字节码目标由 Java 8 提升至 Java 11。
- **移除 `LayerLifecycleState` 与 `LayerState.lifecycleState`**：`LayerState` 仅保留 `isVisibleState` 可见状态。
- **调整 `SmartAliment.transition` 与 `TargetLayer` `transition` 的优先级**：命中智能对齐候选位置时，不再无条件忽略 `TargetLayer` 的 `transition`，改为 `SmartAliment.transition` 非 `null` 时优先，为 `null`（如 `SmartAliments.Default`）时回退使用 `TargetLayer` 的 `transition`，两者均为 `null` 时才使用命中位置的默认动画。
- **退场时默认立即移除内容组合**：`Layer` 与 `TargetLayer` 默认改为在退场开始时捕获最后一帧并立即移除内容组合，如需在退场动画期间保留内容组合可将新增的 `captureOnDetach` 设为 `false`。

### ✨ Improvements

- **新增 `captureOnDetach` 参数**：`Layer` / `layer` 与 `TargetLayer` / `targetLayer` 新增 `captureOnDetach: Boolean = true`，控制退场开始时是立即移除内容组合并播放捕获帧动画，还是在退场动画期间保留内容组合。
- **`smartAlignments` 与 `clipBackgroundDirection` 支持响应式更新**：运行期修改参数后立即生效，不再局限于首次挂载时的配置。
- **支持 Compose Preview 预览**：预览模式下未包裹 `LayerContainer` 时 `Modifier.layerTag`、`Layer` 与 `TargetLayer` 不会报错，包裹 `LayerContainer` 且 `attach = true` 时可直接预览浮层定位与背景裁切效果。
- **优化无动画与透明背景的退场卸载时机**：动画为 `LayerTransition.None` 或 `backgroundColor` 完全透明时，背景遮罩跳过淡入淡出等待，退场可立即完成卸载。
- **支持通过 JitPack 引入**：使用 `com.github.zj565061763:compose-layer` 坐标，版本号填写 Git 标签。

### 🐛 Bug Fixes

- **修复多浮层与内部 `BackHandler` 的返回键优先级**：多个 `Layer` 同时挂载时按 `zIndex`（相同 `zIndex` 后挂载者优先）由最顶层需拦截返回键的浮层处理，且浮层内容内部的 `BackHandler` 优先于 `detachOnBackPress` 响应。
- **修复 `Modifier.layerTag` 动态切换与同帧更新异常**：仅校验同一 `LayerContainer` 内已放置节点的非空 `tag` 唯一性，组件切换显隐或同帧更新 `tag` 时不再误抛重复异常或丢失目标绑定。
- **修复目标位于容器外时的溢出裁剪缩零问题**：目标固定锚定边超出容器边界时不再将浮层宽高误缩减为零。
- **修复智能选位下的尺寸裁剪截断与过渡偏移问题**：单轴溢出裁剪时保留另一轴可用空间，且尺寸过渡动画期间持续贴合目标对齐位置。
- **修复开启 `clipBackgroundDirection` 时未就绪帧误绘全屏背景**：内容尚未产出有效尺寸时不绘制未裁切的全屏背景遮罩。
- **修复 `LayerTarget.Offset` 在侧边角落对齐时的默认缩放锚点**：`StartTop`、`StartBottom`、`EndTop`、`EndBottom` 的默认缩放锚点改为贴近目标坐标的一角。
- **修复 `Directions` 组合方向的值相等性**：相同方向集合通过 `+` 以不同顺序组合时 `equals` 与 `hashCode` 一致。
- **修复 `kotlin_module` 文件名冲突**：AAR 中的 `META-INF/lib_release.kotlin_module` 改为 `META-INF/com.sd.lib.compose.layer_release.kotlin_module`，避免与其他库重名。
- **修正 POM 中的许可证**：POM 许可证声明由 Apache 2.0 改为与仓库 `LICENSE` 一致的 MIT。

### Migration

```kotlin
// 1.6.2
val state = layer(
  attach = attach,
  onDetachRequest = { attach = false },
) { /* 退场动画期间仍保留组合 */ }
val lifecycle = state.lifecycleState

// 2.0.0
val state = layer(
  attach = attach,
  onDetachRequest = { attach = false },
  captureOnDetach = false, // 默认为 true（退场开始时立即移除组合），如需保留旧行为传 false
) { /* ... */ }
val isVisible = state.isVisibleState
```
