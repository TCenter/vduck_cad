# Victory Duck (VDuck)  Open 3D Printable CAD Models
威德机器鸭（VDuck）开源可打印外观件与扩展接口模型库（CC BY-NC-SA 4.0，严禁未授权商业售卖打印件或套件）。

# vduck_cad

**vduck_cad** 是双足机器人 **vduck**（兼容 MicroDuck / XGO `model.xml` 仿真架构）的官方**成品 3D 模型发布仓库**。本仓库同时提供**仿真专用网格**与**3D 打印优化网格**，下载即可直接使用。

---

## 一、目录结构

```text
vduck_cad/
├── README.md                       # 打印参数建议与仿真替换说明
├── sim/                            # 仿真专用网格（标准机器人坐标系: +X前, +Y左, +Z上）
│   └── head/
│       └── head_servo_bracket.stl  # 头部三轴舵机主支架
└── print/                          # 3D 打印专用网格（已自动放平，大平面贴齐 Z=0 热床）
    └── head/
        └── head_servo_bracket_print.stl
```

---

## 二、使用说明

### 1. 3D 打印指南（使用 `print/` 目录）
`print/` 目录下的所有模型均已预先旋转至最佳受力与无支撑打印姿态（底面严格贴齐 `Z = 0`），直接拖入切片软件（Bambu Studio / OrcaSlicer / PrusaSlicer）即可切片，**无需手动调整朝向**：
* **推荐耗材**：PETG / PLA+ / ABS（唇部缓冲件建议使用 TPU 95A）
* **推荐层高**：`0.20 mm`（高精度轴承沉孔配合建议 `0.16 mm`）
* **壁厚与填充**：`3–4 层墙`，`20%–30% 陀螺仪（Gyroid）填充`
* **支撑设置**：大部分零件已针对倒扣贴床优化，仅需开启**局部普通支撑**（悬空耳片处）

### 2. 物理仿真替换（使用 `sim/` 目录）
`sim/` 目录下的所有模型均采用**标准右手机器人坐标系**（`+X` 正前方、`+Y` 正左方、`+Z` 垂直向上，单位 `mm`），并与既有 `model.xml` 局部原点 1:1 对齐，直接替换对应网格文件即可，无需修改 `model.xml` 位姿参数。
