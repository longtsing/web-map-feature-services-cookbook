# Web 地图与要素服务教程

<img src="thumbnail.png" alt="thumbnail" width="300"/>

[![nightly-build](https://github.com/ProjectPythia/web-map-feature-services-cookbook/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/web-map-feature-services-cookbook/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/cookbook-template/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/653301659.svg)](https://zenodo.org/badge/latestdoi/653301659)

> **译者的话**
>
> 本仓库是 [Project Pythia / web-map-feature-services-cookbook](https://github.com/ProjectPythia/web-map-feature-services-cookbook) 的中文翻译版。原项目由 [Pythia](https://projectpythia.org/) 社区维护，是一套面向地球科学与地理信息领域的 Python 实战教程。
>
> 翻译的目标是让国内的气象、地理信息、地球科学领域的同学和研究者能够更方便地学习和使用 Web 地图与要素服务。教程中涉及的技术术语尽量保留英文原文，以方便与原始文档和代码对照。代码部分保持不变，仅对 Markdown 文本和注释进行了翻译。
>
> 本翻译基于 LLM 自动翻译 + 人工校对完成，如有不当之处欢迎提 Issue 或 PR。
>
> —— [longtsing](https://github.com/longtsing)

---

## 关于本教程

本教程涵盖了检索和使用 Web Map / Feature Services，以帮助你为数据提供必要的空间上下文。

### 学习动机

通过利用 Web Map / Feature Services，用户可以轻松访问预处理的数据层、使用现成的瓦片，并受益于持续更新的生产级数据。这简化了数据获取流程，使用户能够专注于分析任务而非数据处理。

- **预处理数据**：Web map services 提供对各类预处理地理空间数据层的访问。这消除了用户自行执行数据处理任务的需求，从而节省时间和人力。
- **现成瓦片**：用户可以简单地从 Web Map Services 获取瓦片，并将其用作分析中的参考或叠加层。这使得将数据集成到他们自己的应用程序中变得非常方便，而无需处理复杂的数据处理工作流。
- **生产级数据**：Web map services 通常在生产环境中部署，确保数据是最新的且接近实时。这对于需要最新信息的应用特别有利，例如天气监测或实时资产跟踪。

## 原作者

Andrew Huang

### 贡献者

<a href="https://github.com/ProjectPythia/web-map-feature-services-cookbook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/web-map-feature-services-cookbook" />
</a>

## 教程结构

### 基础教程

- **Web Map Services** — 介绍 Web 地图服务的基本概念和使用方法
- **Web Feature Services** — 介绍 Web 要素服务的基本概念和使用方法

### 实战案例

- **NASA Earthdata GIBS Explorer** — 探索 NASA 地球数据 GIBS 服务
- **卫星数据可视化** — 使用 Web 服务可视化卫星遥感数据

## 如何运行

### 方式一：在线运行（推荐新手）

最简单的方式是通过 Binder 直接在浏览器中运行，无需安装任何软件：

1. 打开你感兴趣的 Notebook 页面
2. 点击页面右上角的 🚀 火箭图标
3. 选择 **"launch Binder"**
4. 等待环境加载完成后即可交互

> 如果你不熟悉 Jupyter Notebook 的操作，可以参考 [Jupyter 入门指南](https://foundations.projectpythia.org/foundations/getting-started-jupyter)。

### 方式二：本地运行

如果你想在本地机器上运行，请按以下步骤操作：

1. 克隆仓库

   ```bash
   git clone https://github.com/ProjectPythia/web-map-feature-services-cookbook.git
   cd web-map-feature-services-cookbook
   ```

2. 创建并激活 conda 环境

   ```bash
   conda env create -f environment.yml
   conda activate web-map-feature-services-cookbook
   ```

3. 启动 JupyterLab

   ```bash
   cd notebooks/
   jupyter lab
   ```

首次运行建议先浏览 [Pythia Foundations](https://foundations.projectpythia.org) 中的 Python 和 Jupyter 基础内容。
