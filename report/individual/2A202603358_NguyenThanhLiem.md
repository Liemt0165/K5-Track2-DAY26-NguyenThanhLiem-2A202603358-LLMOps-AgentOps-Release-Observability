# Báo cáo cá nhân · Day26 Release gate — NguyenThanhLiem-2A202603358

## 1. Thông tin

- Họ tên: Nguyen Thanh Liem
- MSSV: 2A202603358
- Email: Chưa điền
- Link repository: https://github.com/Liemt0165/K5-Track2-DAY26-NguyenThanhLiem-2A202603358-LLMOps-AgentOps-Release-Observability
- Dataset version: `ds-4af0f4c554`
- Hệ điều hành / Python: Windows / Python 3.12.2

## 2. CP1 — Trace agent ADK

- Example 1 (tool call): trace `b4c90943adf9acc2a4ff8d3bb14a212d` — session `demo-session`, có span `say_hello`.
- Example 2 (tên/tag/metadata): trace `fe838556556b2d61b1d0ca2900a675d5` — `hello-agent-request`, tags `google-adk`, `cookbook`, metadata `example=named-trace`.
- Example 3 (pipeline): trace `fbaa4a43928f4d50afecc11951213876` — `research-pipeline`, có span `researcher` rồi `writer`.
- Example 4 (score): trace `df9192abe21864a0b6201a9df032e62e` — `adk-request`, score `user-feedback=1` (NUMERIC).
- Ảnh bằng chứng: [Example 1](../../submission/evidence/cp1-trace-example1.png), [Example 2](../../submission/evidence/cp1-trace-named.png), [Example 3](../../submission/evidence/cp1-trace-pipeline.png), và [Example 4 (score)](../../submission/evidence/cp1-trace-score.png). Example 2 đã mở Metadata để thấy `example=named-trace`; tên trace `hello-agent-request` nằm sát mép dưới ảnh nhưng vẫn đọc được. Example 3 cho thấy hai agent theo thứ tự và token usage. Example 4 hiển thị score `user-feedback=1.00` trên trace `adk-request`.

- Example 2 dùng `run_async()` vì `runner.run()` thực thi trên worker thread nền, làm mất OTel context đang chứa trace name/tags/metadata. `run_async()` chạy trong context hiện tại.

## 3. CP2 — Release unit và baseline

- Digest v1: `sha256:417e8368e80dc27a`.
- Digest gồm `model`, `params`, `prompt`, `tools`; bỏ qua trường mô tả như `name`, `description`, `commit_message`. Các trường pinned quyết định hành vi nên thay đổi chúng phải tạo digest mới.
- Baseline v1 (20 mẫu): score **71.7%**; category **90%**; priority **75%**; escalate **50%**; JSON hợp lệ **95%**; tool error **0%**; p95 **1070.8 ms**; cost **$0.000064/item**.
- Field yếu nhất là `escalate`. Hai trace sai:
  - T004 `595bd39537550f0c4a5395258df73482`: ticket hàng hỏng, output `escalate=true` trong khi nhãn đúng là `false`.
  - T006 `1da65daaf49fd3d4a7469fae73c1d33c`: ticket hoàn tiền, output `escalate=true` trong khi nhãn đúng là `false`.
- Theo guard trong CLI, nếu nội dung pinned của `v1.yaml` đổi sau đăng ký, digest file sẽ lệch registry và eval production bị dừng. Mình không sửa file v1 vì RULES cấm sửa bundle gốc; kết luận này dựa trên bước kiểm tra digest của CLI. Version bất biến giúp xác định chính xác cấu hình đã chạy.
- Ảnh Langfuse lọc theo Version `v1-417e8368`: [cp2-langfuse-filter-v1.png](../../submission/evidence/cp2-langfuse-filter-v1.png). Ảnh hiển thị bộ lọc Version và các trace baseline v1; hai trace lỗi T004/T006 được đối chiếu riêng ở phần trên.

## 4. CP3 — Eval gate

- INCONCLUSIVE: `eval --bundle release/bundles/v1.yaml --limit 10` rồi gate với baseline 20 mẫu. Kết quả INCONCLUSIVE vì candidate chỉ có 10 mẫu, thấp hơn `min_samples=15`. Log: `submission/evidence/cp3-gate-inconclusive.json`.
- Thử nghiệm `scratch/v1-temp.yaml` với temperature 1.0: **FAIL**. `score_drop=0.166667` vượt `0.02`; các check JSON, tool error, latency và cost đạt. Log: `submission/evidence/cp3-gate-temp.json`.
- INCONCLUSIVE nghĩa là chưa đủ bằng chứng để quyết định, còn FAIL là đủ mẫu nhưng có check không đạt. INCONCLUSIVE không thể coi là PASS vì chưa chứng minh candidate an toàn.
- `score_drop` đo phần giảm so với baseline đang chạy để bắt regression so với chính chất lượng hiện tại, kể cả khi điểm tuyệt đối vẫn có vẻ cao.

## 5. CP4 — Candidate và phát hành

- Trong `v2.yaml`, mình thêm quy tắc priority và escalation cụ thể để cải thiện hai field yếu ở v1.
- Metric v1 → v2:

| Metric | v1 | v2 |
|---|---:|---:|
| score | 71.7% | 90.0% |
| category | 90% | 90% |
| priority | 75% | 90% |
| escalate | 50% | 90% |
| JSON hợp lệ | 95% | 95% |
| p95 latency | 1070.8 ms | 1118.4 ms |
| cost / item | $0.000064 | $0.000082 |

- Score tăng 18.3 điểm phần trăm; latency tăng 4.45%, cost tăng 28.12%. Tỷ lệ latency `1.0445` thấp hơn giới hạn `1.3`; cost `1.2812` thấp hơn giới hạn `2.0`.
- Release PAUSED do judge timeout: `rel-5aa68895e7`, coverage 55% < 90%. Release PROMOTED: `rel-fe67227741`, gate PASS, production v2.
- PR v2 xanh: https://github.com/Liemt0165/K5-Track2-DAY26-NguyenThanhLiem-2A202603358-LLMOps-AgentOps-Release-Observability/pull/1 — workflow run `48970949594`.
- Cùng ticket T002: v1 trace `1f94c0f0a8b707fa32cb6677cf2207bd` dự đoán priority P3 (sai); v2 trace `49efae83872caf1baff5ec94fddeb7e1` dự đoán P2 (đúng).
- Ảnh bằng chứng: [PR xanh](../../submission/evidence/cp4-pr-green.png), [trace v1 T002](../../submission/evidence/cp4-trace-v1.png) và [trace v2 T002](../../submission/evidence/cp4-trace-v2.png). Cùng ticket T002, v1 trả priority P3 còn v2 trả P2.

## 6. CP5 — Báo cáo sự cố hotfix

- Timeline (UTC, 2026-12-12): 11:53:36 `rel-5aa68895e7` paused; 11:53:40 `rel-fe67227741` promoted; 11:53:52 `rel-bd5c484c8b` blocked; 11:53:56 `rel-9ff830f656` override-promoted; 11:54:01 `rel-2aa78e33ac` rolled-back về v2.
- Diff với v2: trường `params` đổi `max_tokens` từ 384 xuống 40.
- Nguyên nhân gốc: output JSON bị cắt do giới hạn token quá thấp. Hai trace lỗi: T002 `ac173086eef72c8afbcf702d23e49f1f`, T004 `88f2eab790780ec06d956f9e3fca9464`; cả hai output đều bị cắt giữa JSON. Candidate có JSON hợp lệ **0%** so với baseline **95%**, score **0%** so với **90%**. Gate fail `json_valid_rate` (0 < 0.95) và `score_drop` (0.90 > 0.02).
- Nếu chỉ có ngưỡng tuyệt đối, lỗi này vẫn bị bắt bởi `json_valid_rate_min=0.95`, vì candidate đạt 0%. Check tương đối `score_drop` cũng bắt được mức giảm 90 điểm phần trăm.
- Override dùng `emergency-promotion-v1`, reason khẩn cấp có giám sát và ticket `INC-2601`. Override nên giới hạn theo người có thẩm quyền, bắt buộc reason/ticket, cảnh báo và có kế hoạch rollback.
- Rollback: `python src/run.py rollback --to-version 2 --reason "Hotfix làm JSON không hợp lệ; khôi phục v2 đã qua gate." --ticket INC-2601`. Audit ghi rollback 5 giây sau override; thao tác chỉ dời nhãn production về version đã đăng ký nên không cần build/deploy lại code.
- Phòng ngừa: giữ ngưỡng JSON validity và score-drop, yêu cầu eval đầy đủ trước promote, và chỉ override khi có ticket, người phê duyệt và theo dõi sau phát hành.
- PR check đỏ: https://github.com/Liemt0165/K5-Track2-DAY26-NguyenThanhLiem-2A202603358-LLMOps-AgentOps-Release-Observability/pull/2 — workflow run `48971452509` (gate fail).
- Ảnh bằng chứng: [PR đỏ](../../submission/evidence/cp5-pr-red.png), [trace hotfix T002](../../submission/evidence/cp5-trace-hotfix-1.png) và [trace hotfix T004](../../submission/evidence/cp5-trace-hotfix-2.png). Cả hai trace hiển thị cảnh báo JSON không hợp lệ (`finish_reason=length`).

## 7. Bonus

Chưa làm B1 Canary hoặc B2 Drift.

## 8. Khó khăn và cách xử lý

Gemini ADK mất khoảng một phút mỗi lượt gọi nhưng hoàn thành đủ ví dụ. Langfuse trace API cũ trả HTTP 410; trace ID được tra lại bằng Observations API v2. Key nằm trong `.env` và file này bị Git ignore.

## 9. Tự đánh giá

- CP1–CP5 đã hoàn thành, có report, audit và ảnh bằng chứng trong repo. Điểm cần cải thiện là chi phí mỗi mẫu tăng 28.12% ở v2; nếu tiếp tục phát triển, mình sẽ tối ưu chi phí nhưng giữ score 90% và các ngưỡng latency/cost trong policy.
- Học được rằng đủ điểm tuyệt đối không thay thế việc so với baseline; gate cần trả INCONCLUSIVE khi thiếu bằng chứng. Digest bất biến giúp rollback tới đúng bundle, còn audit cho biết ai phát hành và vì sao. Chưa làm bonus B1/B2.

## 10. Tài liệu tham khảo

- Langfuse Google ADK integration guide: https://langfuse.com/integrations/frameworks/google-adk
- Langfuse Observations API v2: https://langfuse.com/docs/api-and-data-platform/features/public-api
- ChatGPT được dùng để giải thích lab, hoàn thiện code được phép sửa, chạy các checkpoint và tổng hợp số liệu/trace thực tế.
