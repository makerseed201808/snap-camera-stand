# 模型源文件

这些是 Claude 3D Builds 的参数化模型文件（Partdown 格式，单位 mm，Z 轴向上）。

| 文件 | 零件 |
|---|---|
| `main.asm.txt` | 总装配，可以选挂点、臂长和俯仰角 |
| `base.part.txt` | 底座 |
| `tower_low.part.txt` | 立柱第 1 段，立柱共用的尺寸也在这里 |
| `tower_mid.part.txt` | 立柱第 2、3 段 |
| `tower_top.part.txt` | 立柱第 4 段 |
| `mount.part.txt` | 插入式铰链座 |
| `neck.part.txt` | 关节头 |
| `pin.part.txt` | 锁角插销 |
| `arm.part.txt` | 臂，短、中、长共用一个文件 |
| `head_module.part.txt` | 相机头 A，小摄像头模组用 |
| `head_c920.part.txt` | 相机头 B，C920 用 |
| `bezel.part.txt`、`bezel_auto.part.txt` | 镜头压框，定焦和自动对焦 |
| `pad.part.txt`、`uvc_module.part.txt`、`uvc_auto.part.txt` | 外购件的参考模型 |
| `*.test.txt` | 受力测试的设置，不包括结果 |
| `build_it.tab.txt`、`try_it.tab.txt` | 装配步骤和使用场景 |

## 常改的参数

| 参数 | 文件 | 现在的值 |
|---|---|---|
| 滑动间隙（单边） | `mount.part.txt`，`slide_gap` | 0.2 mm |
| 齿加厚 | `pin.part.txt`，`fit` | 0.04 mm |
| 压紧筋高 | `tower_low.part.txt`，`rib_out` | 0.25 mm |

改了参数以后，要重新导出 `print/` 里对应的 3MF，不然两边会不一致。
