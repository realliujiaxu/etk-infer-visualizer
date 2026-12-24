# ETK Infer Visualizer

面向昇腾 NPU / GPU 推理系统的交互式可视化导航站，整合了高性能融合算子流水线、KV Cache 物理显存布局以及 KV Pool 调度与复用等可视化工具。

- **在线预览（GitHub Pages）**：https://realliujiaxu.github.io/etk-infer-visualizer/

## 包含模块

| 模块 | 页面 | 说明 |
| :--- | :--- | :--- |
| **算子流水线** | [`operators/v41f_wv_o_proj_pipeline.html`](./operators/v41f_wv_o_proj_pipeline.html) | Ascend 950 `v41f_wv_o_proj` 融合算子可视化：Wv 分组投影 + 在线 MX32 FP8 量化 + O-proj，涵盖 10 管线因果排程甘特图、UB→AIC 硬件直通步进演示、32 核环形调度与 L1/UB 内存分区（整合自 `operator-visualizer`）。 |
| **KV Cache 布局** | [`kv_cache/step5_kv_cache_layout.html`](./kv_cache/step5_kv_cache_layout.html) | Step-5-Preview 真实规模（92 层及 +3 MTP 层）在 `LBNHC (Ascend)`、`BLNHC (vLLM)` 与 `LBNHC (ROCm)` 下的物理显存排布与 Padding 对比，支持 `1× ~ 32×` 缩放平移、全景 Minimap 与精确字节检查（整合自 `kv-cache-layout-visualizer`）。 |
| **KV Cache 布局** | [`kv_cache/hybrid_prefix_cache.html`](./kv_cache/hybrid_prefix_cache.html) | 在 `prefix_cache_retention_interval=0` 下交互查看 Full Attention、KDA 和 SWA 的写入、快照、联合命中、释放与淘汰，并计算不同 Block Size 的命中粒度。 |
| **KV Pool 调度** | [`kv_pool/ascend_store_mooncake_layerwise_restore.html`](./kv_pool/ascend_store_mooncake_layerwise_restore.html) | AscendStore + Mooncake 外部共享池逐层回填（Layerwise Restore）交互图解，覆盖 6 步端到端流程动画、边算边搬错层流水线、地址预建优化对比与可点击术语词典。 |
| **KV Pool 调度** | [`kv_pool/ascend_store_hybrid_kv_pool.html`](./kv_pool/ascend_store_hybrid_kv_pool.html) | 通过三个共享前缀的请求演示接收、查询、判断、计算与写回。点击组件了解分工，切换分叉点缓存策略比较复用量。 |

## 目录结构

```text
etk-infer-visualizer/
├── .github/
│   └── workflows/
│       └── pages.yml                                    # GitHub Actions 自动部署到 GitHub Pages
├── .gitignore
├── .nojekyll
├── index.html                                           # 统一导航首页（支持模块筛选、搜索与亮/暗色主题）
├── manifest.json                                        # 可视化页面注册清单
├── README.md
├── operators/
│   └── v41f_wv_o_proj_pipeline.html                     # 算子流水与片上内存可视化
├── kv_cache/
│   ├── hybrid_prefix_cache.html                       # Hybrid 模型的前缀缓存管理
│   └── step5_kv_cache_layout.html                       # KV Cache 物理布局对比可视化
└── kv_pool/
    ├── ascend_store_hybrid_kv_pool.html                # Hybrid 模型的 KV Pool 执行流程
    └── ascend_store_mooncake_layerwise_restore.html     # KV Pool 逐层回填与流水线图解
```

## 本地预览

所有页面均为纯静态 HTML，支持直接双击打开或使用本地静态服务器预览：

```bash
python3 -m http.server 8000
```

在浏览器访问 `http://localhost:8000` 即可进入导航首页。

## 新增可视化页面

1. 将新的独立可视化 `.html` 文件放入对应模块目录（如 `operators/`、`kv_cache/`、`kv_pool/` 或新增子目录），并可在页头添加 `<a href="../index.html">← 返回首页</a>`；
2. 在 [`manifest.json`](./manifest.json) 的 `visualizers` 数组中注册页面元数据（如需离线 `file://` 直接打开，同步更新 `index.html` 中的 `FALLBACK_VISUALIZERS`）；
3. 推送到 `main` 分支后，GitHub Actions（`.github/workflows/pages.yml`）会自动重新构建并部署 GitHub Pages。
