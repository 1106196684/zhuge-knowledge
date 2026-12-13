# Sculta — 给 AI agent 的 3D 建模引擎

> ⭐ 20,540 | Rust | 2026-12 发现
> 仓库：https://github.com/wrong-nebula/sculta

## 核心亮点

- **超轻量**：二进制 ~1.7MB（Blender 是 953MB），启动快 77–89 倍
- **纯 Rust**：无需 GPU，自带渲染器出 4 视图 PNG 和工程蓝图 SVG
- **自研语言 Sculta-Pipe**：`box(4,2,0.4) | cut(cyl(0.5)) | bevel` — 声明式管道，不用记顶点索引
- **AI 原生**：自带 MCP 服务器（4 工具 / 900 token）、GBNF 约束解码、Agent Skill
- **多格式支持**：.glb / .obj / .stl / .step 导入导出
- **跨平台**：CLI、WASM（浏览器/Edge）、npm 包

## 为什么值得关注

传统 3D 工具（Blender）太重太复杂，AI agent 调用成本极高。sculta 把 3D 建模压缩到 MB 级，agent 几秒内就能完成布尔运算、倒角、抽壳等操作。未来做 3D 内容的产品展示、模型生成、工程制图时，这是比 Blender 更现实的 AI 方案。

## 快速体验

```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
EOF
```
