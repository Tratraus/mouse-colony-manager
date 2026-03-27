# 🐭 小鼠管理系统 Mouse Colony Manager

![Alpha](https://img.shields.io/badge/version-v0.1.0--alpha-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)
![HTML](https://img.shields.io/badge/built%20with-HTML%2FJS-orange)

> 一款运行于浏览器的轻量级实验小鼠种群管理工具，无需安装、无需服务器，打开即用。

![示意图](示意图.png)

---

## ✨ 功能概览

| 模块 | 功能描述 |
|------|---------|
| 🏠 **笼位管理** | 新增、编辑、删除笼位，支持多视图切换与排序筛选 |
| 🐭 **小鼠档案** | 记录每只小鼠的基本信息、品系、基因型与状态 |
| 🧬 **繁育记录** | 追踪配对与繁殖历史 |
| 🌳 **家族树** | 可视化亲缘关系谱系图，支持多代展开 |
| 🔔 **提醒中心** | 待处理事项提醒 |
| 📤 **导出数据** | 数据导出功能 |

---

## 🚀 快速开始

本项目为纯前端单文件应用，无需任何安装或服务器环境。

```bash
# 克隆仓库
git clone https://github.com/Tratraus/mouse-colony-manager.git

# 直接用浏览器打开
open index.html
```

或直接 [下载 ZIP](../../archive/refs/heads/main.zip) 解压后打开 `index.html`。

---

## 🖥️ 界面预览

- 左侧导航栏：快速切换各功能模块
- 笼位列表支持按编号、位置、品系、类型、日期、数量排序
- 每个笼位展示笼号、位置、品系标签及小鼠列表
- 右上角实时显示当前笼位数与小鼠总数

---

## 📦 技术栈

- 纯 HTML + Vanilla JavaScript
- Tailwind CSS（样式）
- 无任何后端依赖，数据存储于浏览器 `localStorage`

---

## ⚠️ Alpha 版本声明

当前版本为 **Alpha v0.1.0**，属于早期开发阶段：

- 部分功能尚在完善中
- 数据仅存储于本地浏览器，清除缓存将导致数据丢失
- 不建议用于生产环境的正式数据管理
- 欢迎通过 [Issues](../../issues) 反馈 Bug 或提出建议

---

## 🗺️ 开发计划

- [ ] 数据云端同步 / 导入导出备份
- [ ] 更完善的繁育统计图表
- [ ] 多用户协作支持
- [ ] 移动端适配优化

---

## 📄 License

[MIT](LICENSE) © 2025 冥矢幻吾智
