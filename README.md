<div align="center">

# Hi, I'm Zhijie Tan

本科在读，课余时间专注打磨 **Apple Silicon 本地 AI 与影像工具**。<br />
所有项目都跑在你自己的设备上，**纯离线运行，数据不过我的服务器**。

<br />

<a href="https://tameipala.pages.dev/"><img src="https://img.shields.io/badge/Website-tameipala.pages.dev-161b22?style=flat-square&logo=safari&logoColor=white" alt="Website" /></a>
&nbsp;
<a href="https://weibo.com/u/6320044567"><img src="https://img.shields.io/badge/%E5%BE%AE%E5%8D%9A-zhijiegoat-161b22?style=flat-square&logo=sinaweibo&logoColor=e6162d" alt="微博" /></a>
&nbsp;
<a href="https://ifdian.net/a/tanz666/plan"><img src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%AF%B7%E6%88%91%E5%96%9D%E6%9D%AF%E5%92%96%E5%95%A1-161b22?style=flat-square&logo=ko-fi&logoColor=fd7e14" alt="爱发电" /></a>
&nbsp;
<img src="https://komarev.com/ghpvc/?username=tanzhijir-04&label=Views&color=30363d&labelColor=161b22&style=flat-square" alt="Profile Views" />

</div>

---

<div align="center">

<br />

<a href="https://tanzhijir-04.github.io/cine-mlx/">
  <img src="https://raw.githubusercontent.com/tanzhijir-04/cine-mlx/main/docs/assets/icon.png" width="68" height="68" alt="Cine-MLX" />
</a>

## Cine-MLX (Cine-Upscale)

**把普通 8-bit Rec.709，在本地转成能进达芬奇精调的 10-bit Log / HDR**

<sub>Rust · Tauri v2 · Objective-C++20 · Metal · Apple MLX C++ · 专为 Apple Silicon 打造</sub>

<br /><br />

<a href="https://tanzhijir-04.github.io/cine-mlx/">
  <img src="https://raw.githubusercontent.com/tanzhijir-04/cine-mlx/main/docs/assets/cine-mlx-app.jpg" width="100%" alt="Cine-MLX 界面实拍：Rec.709 转 4K 60fps Apple Log 实时分屏对比" />
</a>

<br /><br />

<a href="https://github.com/tanzhijir-04/cine-mlx/releases/latest">
  <img src="https://raw.githubusercontent.com/tanzhijir-04/cine-mlx/main/docs/assets/download-macos-btn.svg" width="256" alt="下载 macOS 安装包" />
</a>

<br />

<sub>
  <a href="https://tanzhijir-04.github.io/cine-mlx/"><strong>访问产品官网 &amp; 互动实测</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/tanzhijir-04/cine-mlx">查看源码仓库</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/tanzhijir-04/cine-mlx/releases">全部版本与 CLI</a>
  &nbsp;·&nbsp;
  开源免费 · 禁代码二次商用
</sub>

</div>

<br />

| 核心能力 | 说明 |
| :--- | :--- |
| **GMNet 神经高光重建** | 原生 MLX C++ (`bfloat16`) 运行开源 GMNet (ICLR 2025)，语义识别真实光源并重建物理线性高光，直出 **Apple Log / DWG / HDR10 / HLG**，不是暴力拉灰。 |
| **体积仅 ProRes 约 1/30** | 默认硬件 HEVC Main10，保留 10-bit 调色空间与标准 NCLC 标签，同时大幅节省硬盘与剪辑回放开销。 |
| **单进程零拷贝 + 独立开关** | 甩掉 FFmpeg 管道，VideoToolbox / Metal / MLX 全链路统一内存零拷贝；**转 Log / AI 超分 / 4 层光流补帧** 均可独立开关，内置 5 套达芬奇风格交付预设，免装 Python 开箱即用。 |

---

<div align="center">

<sub>如果你喜欢 Cine-MLX，欢迎点个 ⭐ Star，或在 <a href="https://ifdian.net/a/tanz666/plan"><strong>爱发电</strong></a> 请我喝杯咖啡 ☕</sub>

</div>
