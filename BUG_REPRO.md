# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

鉴定机构那边接口变慢之后，我们设的超时完全不起作用，前端一直转圈。

```
$ time ./ecoctl claim assess --id HJ-2026-001 --timeout 150ms --gateway-latency 5s
{
  "claim_id": "HJ-2026-001",
  "timeout_ms": 150,
  "elapsed_ms": 5001,
  "ok": true,
  ...
}
$ echo $?
0

real  0m5.1s
```

设的是 150ms 超时，实际等了 5 秒才回来，还报成功、退出码 0。按 README，外部调用被取消或超时应该立刻返回、退出码 4，HTTP 侧对应 503。

`GET /api/gateway/probe?timeout_ms=60` 也是一样，一直等到外部机构响应才返回。

有个对照现象：如果在发起调用之前 context 就已经取消了，那能立刻正确返回；只有「调用发出之后才超时」这种情况不行。

帮我修好，让调用方的超时和取消能真正中断在途请求。已有测试跑一遍不要有回归。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-12
- 仓库地址：https://github.com/VanceMichael/go-annotation-12.git
- parent SHA：3762eabdab792845bfbda9bc2341ef3b6dadb045

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-12.git bug-repro
cd bug-repro
git checkout --detach 3762eabdab792845bfbda9bc2341ef3b6dadb045
go test ./internal/gateway/ ./internal/claim/ -run "TestRequestQuoteHonoursTimeout|TestRequestQuoteHonoursCancel|TestFetchReportHonoursTimeout|TestProbeHonoursTimeout|TestAssessHonoursContextTimeout|TestAssessHonoursContextCancel" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/gateway/ ./internal/claim/ -run "TestRequestQuoteHonoursTimeout|TestRequestQuoteHonoursCancel|TestFetchReportHonoursTimeout|TestProbeHonoursTimeout|TestAssessHonoursContextTimeout|TestAssessHonoursContextCancel" -count=1
--- FAIL: TestRequestQuoteHonoursTimeout (5.02s)
    gateway_test.go:37: errors.Is(err, context.DeadlineExceeded) = false, 错误为 <nil>
--- FAIL: TestRequestQuoteHonoursCancel (5.01s)
    gateway_test.go:57: errors.Is(err, context.Canceled) = false, 错误为 <nil>
--- FAIL: TestFetchReportHonoursTimeout (5.01s)
    gateway_test.go:82: errors.Is(err, context.DeadlineExceeded) = false, 错误为 <nil>
--- FAIL: TestProbeHonoursTimeout (5.01s)
    gateway_test.go:109: 超时应返回错误
FAIL
FAIL	ecoclaim/internal/gateway	20.081s
--- FAIL: TestAssessHonoursContextTimeout (5.01s)
    claim_test.go:262: 超时后 Assess 应返回错误
--- FAIL: TestAssessHonoursContextCancel (5.01s)
    claim_test.go:287: errors.Is(err, context.Canceled) = false, 错误为 <nil>
FAIL
FAIL	ecoclaim/internal/claim	10.049s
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
$ go test ./internal/gateway/ ./internal/claim/ -run "TestRequestQuoteHonoursTimeout|TestRequestQuoteHonoursCancel|TestFetchReportHonoursTimeout|TestProbeHonoursTimeout|TestAssessHonoursContextTimeout|TestAssessHonoursContextCancel" -count=1
--- FAIL: TestRequestQuoteHonoursTimeout (5.01s)
    gateway_test.go:37: errors.Is(err, context.DeadlineExceeded) = false, 错误为 <nil>
--- FAIL: TestRequestQuoteHonoursCancel (5.01s)
    gateway_test.go:57: errors.Is(err, context.Canceled) = false, 错误为 <nil>
--- FAIL: TestFetchReportHonoursTimeout (5.01s)
    gateway_test.go:82: errors.Is(err, context.DeadlineExceeded) = false, 错误为 <nil>
--- FAIL: TestProbeHonoursTimeout (5.01s)
    gateway_test.go:109: 超时应返回错误
FAIL
FAIL	ecoclaim/internal/gateway	20.031s
--- FAIL: TestAssessHonoursContextTimeout (5.00s)
    claim_test.go:262: 超时后 Assess 应返回错误
--- FAIL: TestAssessHonoursContextCancel (5.00s)
    claim_test.go:287: errors.Is(err, context.Canceled) = false, 错误为 <nil>
FAIL
FAIL	ecoclaim/internal/claim	10.012s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
调用方设置的超时或取消能立即终止在途外部调用，返回的错误可通过 errors.Is 判定为 context.DeadlineExceeded 或 context.Canceled。
CLI 退出码为 4；网关探测失败可判定为 model.ErrGatewayUnavailable；HTTP 侧返回 503。
外部响应足够快时调用仍正常成功，并把核定金额写回案件。
