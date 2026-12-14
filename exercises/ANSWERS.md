# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Ngọc Bách  
Mã sinh viên: 2A202604108


## Bài 1 · Unit economics

1. A (Sonnet) tốn $0.0100/call, B (Haiku) $0.0005/call: B rẻ hơn **20 lần**. Tuy nhiên A tốn $15.20/92 = **$0.165217/resolved**, B tốn $45.40/70 = **$0.648571/resolved**, tức B đắt gấp **3.926 lần**. Ledger cho 100 ticket: A gồm model $3.00 + tool $0.20 + human $12.00; B gồm model $0.20 + tool $0.20 + human $45.00. Human escalation chiếm **99.12%** tổng cost của B, là thành phần quyết định.
2. Gọi h là chi phí human escalation mỗi ticket, giữ nguyên số call và resolution: A = (3.2 + 8h)/92; B = (0.4 + 30h)/70. Hoà vốn khi h = **187.2/2200 ≈ $0.085091/ticket**. h lớn hơn mức này thì A có cost per resolved thấp hơn; h nhỏ hơn thì B rẻ hơn.
3. Request/token chỉ đo hoạt động, không đo hoàn thành công việc. Retry, agent loop dài và câu trả lời sai vẫn sinh request; escalation tăng chi phí ngoài token. Phải lấy tổng chi phí của cả ticket thành công lẫn thất bại chia số ticket agent giải quyết đúng, đồng thời theo dõi chất lượng và latency.

## Bài 2 · Visibility & attribution

1. Trong mẫu prod được cung cấp, **acme** lớn nhất: **$0.1320 (40.8%)**, kế tiếp lawfirm $0.1160 (35.8%). Tổng prod thực là $0.32375; bảng hiển thị 4 chữ số thập phân. Thiếu tenant là $0.0270 (8.34%), không đủ làm lawfirm vượt acme ngay cả khi toàn bộ khoản này thuộc lawfirm; vẫn cần truy nguồn trước khi phân bổ chính thức. Đây chỉ là log mẫu, chưa đại diện cả tháng. Phân biệt thiếu tenant với thiếu tag bắt buộc: req-007 thiếu user_id, req-008 thiếu feature, chiếm **$0.01875/0.32375 = 5.79%** spend prod.
2. Trước khi gọi provider, gateway lấy user_id từ danh tính đã xác thực (service dùng service principal), feature từ route/registry và model từ kết quả routing; kiểm đủ ba giá trị không rỗng rồi ghi vào cùng trace với spend. Bổ sung thông tin từ nguồn tin cậy cho request hợp lệ; chỉ trả lỗi có hướng dẫn khi không thể xác định tag. Không dùng nhãn giả để che phần không phân bổ được. Backfill log lịch sử riêng vì luật mới không sửa được dữ liệu cũ.
3. Bắt đầu bằng **showback**, đối soát tag và bill trước khi chargeback. Rủi ro là tenant thấy chi phí nhưng chưa có động lực giảm dùng; giao budget owner, đặt ngân sách/cảnh báo và lịch chuyển sang chargeback sau khi dữ liệu đã được xác nhận.

## Bài 3 · Routing & cascade theo Pareto

1. Trong lưới ngưỡng 0.0–1.0, bước 0.1, gate 90% chọn **0.6**: resolution **90.5%**, escalation **17.4%**, tổng cost $1.8048437, **$0.00199430/resolved**. Sonnet-only đạt 98.3%, $0.00818514/resolved. Tiết kiệm **75.63%** cost per resolved, đổi lại resolution thấp hơn 7.8 điểm phần trăm; chỉ phù hợp nếu mức chất lượng này được chấp nhận.
2. Thêm human_cost_usd=1.5 làm ngưỡng tốt nhất trong các cấu hình cascade thành **1.0**: 98.3% resolved, **$0.03453646/resolved**. Ở 0.6, con số là $0.15945287/resolved vì còn 95 ticket sai, phát sinh $142.50 chi phí human. Ngưỡng 1.0 chỉ còn 17 ticket sai. Tuy nhiên Sonnet-only cùng human cost là **$0.03412716/resolved**, vẫn rẻ hơn cascade tốt nhất khoảng 1.20%; nếu được chọn cả baseline thì nên giữ Sonnet-only trong kịch bản này. Kết quả nằm trong `pareto_with_human.csv`.
3. Không tính human, **1.0** là ngưỡng duy nhất trong lưới có cost per resolved cao hơn Sonnet-only ($0.00859547 so với $0.00818514). Tất cả ticket trả cả Haiku lẫn Sonnet nhưng kết quả đúng vẫn như Sonnet-only. Nếu tính human $1.50, **mọi ngưỡng trong lưới** đều đắt hơn baseline Sonnet-only vì tiết kiệm model không bù được human escalation hoặc call Haiku dư.
4. Cần eval trên ticket thật được gắn nhãn, phân tầng tenant/feature/độ khó và dữ liệu giữ riêng; kiểm độ hiệu chỉnh confidence, lỗi nghiêm trọng, tool failure/retry và drift. Đo cả p95 latency/TTFT, chi phí human, cache và tải thực; canary có budget, giám sát và rollback. Không suy ra ngưỡng production chỉ từ dữ liệu giả lập.

## Bài 4 · Prompt caching

1. Sonnet: hoà vốn TTL 5 phút = 0.25/1.20 = **20.83%**, TTL 1 giờ = 1/1.95 = **51.28%**. TTL 1 giờ chỉ đáng trả thêm khi tái dùng prefix sau 5 phút đủ nhiều để giảm tổng cost. So trực tiếp hai TTL: 2 − 1.95h_1h < 1.25 − 1.20h_5m; chẳng hạn h_5m=80% cần h_1h>87.69%. Cần đo hit rate theo khoảng cách giữa các request và prefix thay đổi.
2. Cache dùng toàn bộ prefix trước breakpoint. Order ID thay đổi ở đầu khiến khoá khác dù system/policy/tools giống nhau; mỗi mã mới vẫn ghi lại cả prefix và trả write premium. Mẫu 10 đơn: prefix ổn định trước **9 hit/1 miss**, order ID trước **2 hit/8 miss** (hai mã lặp lại). Với mã luôn mới thì layout sau có 0 hit.
3. Cache hit 80% giảm cost từ **$0.02140 xuống $0.01004/request**, hay **$64,200 xuống $30,120/tháng** ở 100.000 request/ngày × 30 ngày, tiết kiệm $34,080 (53.08%). Output $0.005 chiếm **49.80%** cost sau cache. Tiếp theo giới hạn độ dài trả lời, dùng output có cấu trúc ngắn và routing model phù hợp; kiểm eval gate để tránh giảm chất lượng.


## Bài 5 · Semantic-cache trap

1. Ngưỡng **0.85** có **8 hit**, gồm 1 true hit và **7 false hit**, false-hit rate **87.5%**, hit rate 50%. Entity guard còn **1 hit, 0 false hit** trên tập này. Ví dụ mã đơn khác có thể nhận trạng thái hoặc thông tin của đơn cũ, gây hiểu nhầm và có thể lộ dữ liệu. Cache thực tế còn cần cô lập theo tenant/quyền truy cập.
2. Ở **0.95** có **0 hit**: false-hit rate quy ước bằng 0 nhưng cache không tiết kiệm được call nào; cả 8 paraphrase hợp lệ đều không được hit. Ngưỡng 0.90 vẫn có 6 false hit/7 hit (85.71%). Tăng ngưỡng đơn thuần không xác định được entity quyết định đáp án.
3. Guard chỉ so tập từ chứa số: bỏ sót phủ định “có/không”, ngày viết bằng chữ, tên người/địa chỉ không có số, trạng thái đổi theo thời gian; cũng mất vai trò/thứ tự của entity khi dùng tập hợp. Cần thêm intent, entity có kiểu/vai trò, TTL hoặc invalidation và policy quyền truy cập; nghiệp vụ nhạy cảm nên lookup nguồn thật.

## Bài 6 · Log sampling

1. **50.000 → 8.538 log**, giảm **5.856 lần** (82.924% volume), giữ đủ **98/98 ERROR**. Mức giảm thấp hơn 10–100× vì mọi log trong trace lỗi/WARN, chậm hoặc đắt đều được giữ; trace bình thường còn giữ 10% INFO và 1% DEBUG. Với 1M log/ngày, 4 KB/log: **$2.10 → $0.358596/ngày**, theo bảng giá giả định trong đề và giả sử mẫu đại diện tải thật.
2. Bucket cố định theo trace_id tạo lựa chọn nhất quán, tái lập được và giữ các bước cùng mức log để debug chuỗi sự kiện. Nhóm 1% DEBUG nằm trong nhóm 10% INFO nên có cả hai mức; nhóm 1–10% chỉ giữ INFO. Tung đồng xu từng log dễ tạo trace thiếu các bước liên quan.
3. Head sampling quyết định trước khi biết latency/cost cuối cùng, nên có thể bỏ trace sau đó mới vượt 10s hoặc $1, cũng như lỗi xuất hiện ở cuối loop. Tail sampling cần đệm và quyết định sau khi trace kết thúc để giữ đầy đủ ngữ cảnh.
4. Tăng tạm thời mẫu DEBUG cho một tenant/feature/phiên bản hoặc cửa sổ thời gian cần điều tra, giữ hạn mức event/byte và thời điểm hết hiệu lực. Giữ mẫu ngẫu nhiên nền để xem hành vi bình thường, giữ 100% outlier; giảm payload, rút retention DEBUG và theo dõi ngân sách. Nếu tăng INFO/DEBUG toàn cục thì phải tính lại tổng cost trước.

## Bài 7 · Cut-validation gate

1. **Haiku-only** rẻ nhất: **$0.00049/resolved**, giảm 94.02% so với baseline $0.00819. Vẫn FAIL vì eval **0.818 < 0.90**, giảm **0.102 > 0.02**. Chỉ cascade 0.6 PASS: eval 0.905 (giảm 0.015), p95 latency 3.900 ms ≤ 4.000 ms, TTFT 700 ms ≤ 800 ms, giảm khoảng 76% cost. Baseline eval bài 7 là **0.920 theo JSON**, khác baseline giả lập 0.983 của bài 3; không trộn hai tập eval.
2. Scale-to-zero giữ eval 0.920 nhưng p95 latency **9.400 ms** và TTFT **8.900 ms** vượt SLO. Giữ một replica nhỏ/model đã nạp sẵn, pre-warm trước giờ cao điểm hoặc dùng fallback khi cold start; giảm phần công suất dư còn lại ban đêm. Đo lại chi phí và tail latency trong cửa sổ có cold start, chỉ triển khai nếu vẫn giảm cost và qua gate.
3. Order ID lên đầu giữ eval nhưng cost tăng khoảng **11%**, nên FAIL `no_savings`. Một thay đổi được đề xuất để cắt cost phải thực sự giảm cost per resolved; cache miss vẫn trả write premium khiến chỉ bật cache chưa bảo đảm tiết kiệm. Cost bằng baseline cũng phải FAIL theo tiêu chí giảm nghiêm ngặt.
4. Gắn gate trong CI sau eval/benchmark trên cùng workload và trước khi đổi cấu hình router, cache hoặc autoscaling. CLI exit 0 mới cho đi tiếp; exit 1 chặn triển khai và lưu lý do. Override chỉ bởi service owner cùng người chịu trách nhiệm chất lượng/SLO, có lý do, thời hạn, audit và kế hoạch rollback; CI không tự bỏ qua thất bại.
