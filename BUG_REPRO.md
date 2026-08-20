# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

审批活动时系统保存的是固件版本号而不是已审核的摘要；同版本文件被替换后，活动仍显示已批准，实际字节却不再对应审批内容。请修复审批快照，使活动固定不可变的 digest。固件审批测试代码须原样保留，改动只进入必要生产实现，不得跳过摘要比较或放宽固定值断言。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-07
- 仓库地址：https://github.com/vance1028/firmwareguard-07.git
- parent SHA：b6a22981ccfeb544992ab6e270cc7fb1da60470b

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-07.git bug-repro
cd bug-repro
git checkout --detach b6a22981ccfeb544992ab6e270cc7fb1da60470b
go test ./internal/service -run ^TestApprovalPinsArtifactDigest$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestApprovalPinsArtifactDigest$ -count=1
--- FAIL: TestApprovalPinsArtifactDigest (0.00s)
    firmware_control_contract_test.go:111: approved digest="2.4.0" ok=true
FAIL
FAIL	firmware-rollout-control/internal/service	0.005s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestApprovalPinsArtifactDigest$ -count=1
--- FAIL: TestApprovalPinsArtifactDigest (0.00s)
    firmware_control_contract_test.go:111: approved digest="2.4.0" ok=true
FAIL
FAIL	firmware-rollout-control/internal/service	0.192s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

TestApprovalPinsArtifactDigest 所覆盖的场景应恢复为以下行为：同版本文件被替换后，活动仍显示已批准，实际字节却不再对应审批内容。固定 main 的 red 证据与独立 post_fix 的 green 证据都使用原定向命令，且同包既有行为保持稳定；任何跳过用例、改断言或绕过目标逻辑的做法都不算修复。
