# 北宋东京·汴京 — v2 版目录

本目录是第 42 轮全方位优化后的单文件 3D 场景，与原仓库根目录的**原版 `index.html` 并存**，原版未作任何修改。

- 本版场景：https://chaojibai.github.io/gewu-song-capital/v2/index.html
- 新旧对比：https://chaojibai.github.io/gewu-song-capital/v2/compare.html
- 旧链接（镜像，仍可用）：https://chaojibai.github.io/gewu-song-capital-v2/

## 改动摘要
- 修复全场无阴影：关闭 `scene.environment`（three r147 纹理单元缓存会让环境贴图顶掉阴影贴图），阴影相机改为非对称覆盖东南郊。
- 地面重做：去掉 CAD 网格线，改 1024² 多倍频土地贴图 + 近景细节层，接收阴影。
- 配光重平衡、天空渐变 + 淡云 + 暖色轻雾、全局设色 `GRADE` 单一入口。
- 新增炊烟、飞鸟、题字幌子、遮阳棚货摊；水面去掉条纹高光带。
- 新增宋式 HUD：8 章导览、10 热点、键盘操作、响应式与 reduced-motion 降级。
- 性能：三角形 448 万 → 234 万（−47.8%），加载 24.2s → 8.8s（−63.6%）。

史料依据：《东京梦华录》《宋史》《清明上河图》。画面为示意复原，比例非实测。
