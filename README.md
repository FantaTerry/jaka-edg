# 节卡 S5 双臂 EDG

本仓保存 XYZ 导纳控制、双臂发令流程、关节运动学与离线测试。项目目录沿用 `jaka_force_edg_continuous/`。原始代码直接来自本轮 `JAKA_S5_XYZ_EDG_Continuous.zip`。厂商 SDK、控制柜与主机配置、现场锁检查及历史数据均保留在组内。

## 只用仓库做离线开发

以下五项只需要 C++17 编译器，覆盖数学、限速、控制器、连续响应及双臂虚拟时序。Linux 或 macOS 可从仓库根目录用 Bash 执行。

```bash
set -e
cd jaka_force_edg_continuous
mkdir -p build
for test in numerics limits controller_test continuous dual; do
    c++ -std=c++17 -O2 -fno-fast-math -ffp-contract=off -Isrc "tests/$test.cpp" -o "build/$test"
    "build/$test"
done
```

控制逻辑从 `src/controller.hpp`、`src/kinematics.hpp` 和 `src/tcp_limits.hpp` 看起。控制柜调用在 `src/field.cpp` 和 `src/field_arm.inc`。测试用的 `tests/stub/JAKAZuRobot.h` 只用于离线替身，不能作为原厂头文件。

## 恢复组内开发版

1. 在干净检出根目录解压组内的 `JAKA_EDG_site_private.zip`，使其内部的 `jaka_force_edg_continuous/` 与同名项目目录合并。补件包含原 README、环境检查、运行设置、Python 客户端、现场测试和源文件指纹。
2. 在项目目录中用 `sha256sum -c SOURCE_SHA256` 检查初始快照。已有代码改动时用另一份干净副本核验。组合后原始 45 条摘要均应匹配。完整的 `bash check.sh` 依赖 POSIX 环境、C++17、Python 3.9 以上，不能用纯仓库的五项测试替代完整集成验证。
3. 设备侧编译另需单独授权的 `jaka_edg_aarch64_min.zip`。其 3 个 C++ 头文件与 1 个动态库的摘要和原构建脚本一致，解压目录层级与原机不同。保留主机、路径和互斥检查。使用原机环境前需由现场确认。历史回放脚本还需指定采样文件，仓库和本轮补件都不含这些实测记录。

`SOURCE_SHA256` 对应交接基线。提交前用 `git status` 确认未混入补件，保留本仓的忽略规则。

## 已知边界

历史实测分别覆盖腕力读取和 EDG 运动。双臂各自响应的仿真尚未验证实机导纳闭环、协同搬箱或外部 Quest 目标接入。五项测试不接触机器人。

配套项目有 [固定工位仿真](https://github.com/FantaTerry/jaka-sim) 和 [WebXR 遥操](https://github.com/FantaTerry/s5-quest-webxr)。
