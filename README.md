# Victory Duck (VDuck) CAD 模型库

威德机器鸭（VDuck）开源 3D 可打印结构件与物理仿真网格仓库（兼容 MicroDuck / XGO 架构）。

---

## 一、在线装配与工具下载

1. **🚀 在线 3D 装配台（免安装）**：👉 点击 **[启动 VDuck Studio](https://tcenter.github.io/vduck_cad/)**，直接在浏览器中拼装测试并导出 `model.xml`。
2. **📦 离线桌面版（Windows）**：如需完全断网使用，请前往本仓库 **Releases** 页面下载 `VDuck_Studio.exe`。

---

## 二、目录结构与使用指南

```text
vduck_cad/
├── README.md                       # 打印参数建议与仿真替换说明
├── sim/                            # 仿真专用网格（标准机器人坐标系: +X前, +Y左, +Z上）
│   ├── head_servo_bracket.stl      # 头部三轴舵机主支架
│   └── ...
└── print/                          # 3D 打印专用网格（已自动放平，大平面贴齐 Z=0 热床）
    ├── head_servo_bracket_print.stl
    └── ...
```

* **`print/`（3D 打印网格）**：底面已自动贴平 `Z=0` 热床，直接导入切片软件即可。推荐 PETG/PLA+（足底用 TPU 95A），`0.20mm` 层高，`3-4层墙`，`25%` 陀螺仪填充，仅需在悬空耳片处加局部支撑。
* **`sim/`（物理仿真网格）**：采用右手标准坐标系（`+X` 前、`+Y` 左、`+Z` 上，单位 `mm`），原点与 `model.xml` 关节轴心 1:1 对齐。

---

## 三、版权与商用声明 / License

本项目所有 3D 模型均采用 **[CC BY-NC-SA 4.0](https://creativecommons.org)** 协议发布：
* **允许**：个人学习、非商业 3D 打印制作、基于接口尺寸的开源二创（需保留署名并以相同协议分享）。
* **严禁**：未经作者书面授权，打印售卖本模型零件、整机套件或修改后的衍生商业产品。

官方标准英文协议页：**[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** 
官方简体中文协议页：**[署名—非商业性使用—相同方式共享 4.0 协议国际版 Deed](https://creativecommons.org//licenses/by-nc-sa/4.0/deed.zh-hans)**
