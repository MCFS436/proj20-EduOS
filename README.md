# EduOS · RISC-V 操作系统内核实验

本仓库基于 [TanGram-rCore-Tutorial](https://github.com/rcore-os/tg-rcore-tutorial) 开展内核练习。基础练习保留在各章目录中，五个自主设计的实验放在 [EduOS](EduOS/Readme.md) 下。每个实验从对应章节复制内核，在副本上应用补丁，方便与原实现对照。

[练习实现总结报告](练习实现总结报告.md) · [教学设计总结报告](EduOS/教学设计总结报告.md) · [知识点地图](EduOS/docs/知识点地图.md)

## 自主设计实验

| 实验指导书 | 基于 | 观察内容 | 参考答案 |
| --- | --- | --- | --- |
| [Lab01 安全系统调用与内核事件环](EduOS/lab01/README.md) | Ch4 | 内核怎样检查用户指针？不同进程能读到彼此的事件吗？ | [Lab01](EduOS/lab01/solution.md) |
| [Lab02 按需分页](EduOS/lab02/README.md) | Ch4 | 预约 100 MiB 地址空间，只访问其中两页，会分配多少物理页？ | [Lab02](EduOS/lab02/solution.md) |
| [Lab03 进程调度与回放](EduOS/lab03/README.md) | Ch5 | 同一组进程在 FIFO 和 Stride 下各被选中多少次？ | [Lab03](EduOS/lab03/solution.md) |
| [Lab04 文件生命周期与延迟回收](EduOS/lab04/README.md) | Ch6 | 删掉最后一个硬链接后，已打开的文件还能读写吗？ | [Lab04](EduOS/lab04/solution.md) |
| [Lab05 资源管理与死锁检测](EduOS/lab05/README.md) | Ch8 | 怎样检测互斥锁与信号量之间的循环等待？线程退出时如何归还资源？ | [Lab05](EduOS/lab05/solution.md) |

## 运行实验

在 Linux 下准备好 Git、Bash、Rust stable（通过 rustup 安装）和 `qemu-system-riscv64`。各章的 `rust-toolchain.toml` 指定了 `riscv64gc-unknown-none-elf` 目标和 Rust 组件。以下命令均从仓库根目录执行。

```bash
# 首次使用时安装 rust-objcopy 和仓库自带的章节测试工具
cargo install cargo-binutils
cargo install --path tg-rcore-tutorial-checker
```

### 以 Lab02 为例

```bash
bash EduOS/lab02/apply.sh     # 从 Ch4 生成实验副本并应用补丁
bash EduOS/lab02/run.sh demo  # 在 QEMU 中运行按需分页演示
```

对比日志中 `after mmap` 和 `after 2 touches` 两行。前者的驻留页数为 0，后者应显示 `resident=2 faults=2`。演示结束时应看到 `Lab02 OK`。

运行 `bash EduOS/lab02/check.sh all` 可依次检查演示和回归测试，日志保存在实验目录的 `last-demo.log` 和 `last-regression.log`。Lab01、Lab04、Lab05 的步骤相同，替换目录名即可。

### Lab03 调度回放

```bash
bash EduOS/lab03/apply.sh
bash EduOS/lab03/run.sh fifo   > fifo.log
bash EduOS/lab03/run.sh stride > stride.log
```

用浏览器打开本地的 `EduOS/lab03/kernel/stride.html`，点击「导入日志」，先后选择两个日志，比较各进程的调度次数。页面上的占比按调度次数计算。指导书和参考答案中引用的 `kernel/src/` 文件也由 `apply.sh` 在本地生成。

<a id="chapters-source-nav-map"></a>

## 基础章节与练习

点击章节名可查看源码导航。[GitHub Actions](https://github.com/MCFS436/tg-rcore-tutorial-1/actions/workflows/ci.yml) 运行八章基础测试。表中的五项练习和上面的 EduOS 实验需另行验证。

| 章节 | 主要内容 | 练习要求 |
| --- | --- | --- |
| [Ch1 裸机启动](tg-rcore-tutorial-ch1/README.md#source-nav) | 从内核入口到第一行输出 | — |
| [Ch2 批处理系统](tg-rcore-tutorial-ch2/README.md#source-nav) | 特权级切换、异常与系统调用 | — |
| [Ch3 多道程序](tg-rcore-tutorial-ch3/README.md#source-nav) | 任务切换与分时调度 | [用 trace 访问用户内存、统计系统调用次数](tg-rcore-tutorial-ch3/exercise.md) |
| [Ch4 地址空间](tg-rcore-tutorial-ch4/README.md#source-nav) | 页表与地址翻译 | [重写 trace，实现 mmap 与 munmap](tg-rcore-tutorial-ch4/exercise.md) |
| [Ch5 进程管理](tg-rcore-tutorial-ch5/README.md#source-nav) | 进程创建、执行与回收 | [spawn 与 Stride 调度](tg-rcore-tutorial-ch5/exercise.md) |
| [Ch6 文件系统](tg-rcore-tutorial-ch6/README.md#source-nav) | 块设备、文件与文件描述符 | [硬链接、取消链接与文件状态查询](tg-rcore-tutorial-ch6/exercise.md) |
| [Ch7 进程通信](tg-rcore-tutorial-ch7/README.md#source-nav) | 管道与信号 | — |
| [Ch8 线程与同步](tg-rcore-tutorial-ch8/README.md#source-nav) | 线程调度与同步原语 | [互斥锁与信号量的死锁检测](tg-rcore-tutorial-ch8/exercise.md) |

以 Ch5 为例，`TG_USER_DIR` 指向仓库内的用户程序，`base` 和 `exercise` 分别选择基础测试和练习测试。

```bash
(
  export TG_USER_DIR="$PWD/tg-rcore-tutorial-user"
  cd tg-rcore-tutorial-ch5 || exit 1
  bash test.sh base && bash test.sh exercise
)
```

如需核对基础章节是否被改动，运行 `bash EduOS/check_base.sh`。它按清单校验 Ch3 至 Ch8 的文件内容，不会启动 QEMU。

## 相关资料

- [上游版本与兼容性说明](EduOS/UPSTREAM.md) · [原教程与章节导航](https://github.com/MCFS436/tg-rcore-tutorial-1/blob/dd2fc532a2f55f83bf3abacc7e1ddc12ee02dbe0/README.md)
- 组件依赖图有 [Mermaid 版](docs/deps-mermaid.md) 和 [纯文本版](docs/deps-ascii.md)。
- [学习效率评估方案](EduOS/docs/学习效率评估方案.md) · [AI 协作记录模板](EduOS/docs/AI协作记录模板.md)
- 本项目沿用上游的 [GPL-3.0 许可证](LICENSE)。
