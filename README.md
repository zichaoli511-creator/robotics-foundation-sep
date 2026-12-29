# 机器人软件基础学习记录

这里记录 Linux、Git、C++、CMake、Eigen 和 Python 的基础练习、六关节轨迹分析，以及单关节控制、ROS 2 轨迹执行和 MoveIt 2 仿真实验。

![六关节角度随时间变化](trajectory_project/plots/all_joints.png)

## 现在能看到什么

- **C++ 工程化**：将 `TrajectoryAnalyzer` 拆成头文件、实现文件和主程序，用 CMake 构建静态库与可执行程序。
- **Eigen 坐标变换**：从二维旋转走到三维位姿、逆变换与“底座 → 末端 → 工具”的变换组合。
- **六关节轨迹数据**：C++ 生成五个时刻的示例 CSV；Python 读取并整理为 `5 × 6` 的 NumPy 数组。
- **轨迹分析与可视化**：绘制关节角度和四段平均角速度，导出速度 CSV，并用练习阈值标出超限区间。

| 结果 | 示例 |
| --- | --- |
| 六关节角度曲线 | [查看图片](trajectory_project/plots/all_joints.png) |
| 六关节平均角速度 | [查看图片](trajectory_project/plots/all_joint_velocities.png) |
| 速度阈值标记 | [查看图片](trajectory_project/plots/velocity_limit_check.png) |
| 示例数据 | [轨迹 CSV](trajectory_project/joint_trajectory.csv) · [速度 CSV](trajectory_project/joint_velocity.csv) |

![平均角速度与练习阈值](trajectory_project/plots/velocity_limit_check.png)

> 六关节数据为手工构造的学习样例。图中的速度是相邻采样点之间的平均角速度，`0.16 rad/s` 用于演示阈值检查。

## 已完成的学习与实验

| 主题 | 实践内容 |
| --- | --- |
| Linux 与 Git | 在 WSL/Ubuntu 中搭建开发环境，练习路径、权限、进程和 Git 提交与远程同步 |
| C++ 与 STL | 用引用、指针、容器、标准算法和 Lambda 处理关节数据 |
| CMake 与 Eigen | 构建多文件静态库，验证二维与三维坐标变换、逆变换和位姿组合 |
| Python 轨迹分析 | 从六关节 CSV 读取角度，计算相邻采样区间的平均角速度并绘图 |
| 轨迹生成与单关节控制 | 练习轨迹时间缩放、两连杆运动学与五次插值，比较纯 PD 和加入力矩前馈的跟踪结果 |
| ROS 2 轨迹执行 | 用 `JointTrajectory` 和 `JointState` 对齐关节参考和状态，验证 `FollowJointTrajectory` 的执行与取消 |
| MoveIt 2 单关节仿真 | 对照只规划和规划后执行两组实验，核对控制器接收记录与读回角度 |

单关节实验的条件与结果见[单关节仿真记录](docs/learning-journey.md#单关节仿真记录)。

## 仓库导航

```text
robotics-foundation-sep/
├── c++/                  # C++ 核心与 STL 的逐步练习
├── trajectory_project/   # CMake + Eigen + CSV + NumPy + Matplotlib
├── docs/                 # 学习复盘与真实踩坑记录
└── scripts/              # 环境检查脚本
```

- [C++ 练习索引](c++/README.md)
- [轨迹项目与结果说明](trajectory_project/README.md)
- [学习复盘与仿真结果](docs/learning-journey.md)
- [环境与工具学习记录](docs/environment-setup.md)


## 简短运行方式

在 Ubuntu 22.04 或 WSL 中安装 C++ 编译器、CMake、Eigen 3 与 Python 3 后，从 `trajectory_project` 目录运行。

```bash
cmake -S . -B build
cmake --build build
./build/trajectory_app
./build/eigen_demo
./build/export_trajectory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p plots
python scripts/plot_trajectory.py
```
