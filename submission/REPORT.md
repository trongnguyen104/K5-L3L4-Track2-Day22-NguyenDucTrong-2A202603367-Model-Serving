# LAB 22 · Báo cáo: Engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

**Họ và tên:** Nguyễn Đức Trọng  
**MSSV:** 2A202603367  
**Máy:** Intel Core i5-1035G4, 4 nhân / 8 luồng, Windows 10. RAM: 8GB. GPU: Không có.  
**Engine + phiên bản:** llama.cpp 1.1.1-dev (build 12977, commit 1579b0254), Windows x86_64  
**Model:** Qwen3-1.7B  
**Ngày đo:** 08/12/2026

## Khuyến nghị

Khuyến nghị sử dụng llama.cpp với Qwen3-1.7B-Q8_0 nếu ưu tiên độ trung thực và chất lượng đầu ra theo quality gate. Model Q8_0 có kích thước 1.71 GiB, mean KLD 0.001624, same-top 97.255% và đạt 22/30 tác vụ tiếng Việt; quality gate tổng thể báo QUA. Sweep hiện tại cho thấy `-np 1` có throughput cao nhất trong ba cấu hình đã thử, nhưng cả ba đều không đạt SLO nên chưa thể xác định knee hoặc đưa ra throughput phục vụ đạt chuẩn. Vì vậy, đây là lựa chọn theo chất lượng model, chưa phải cấu hình triển khai đáp ứng SLO.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | `Qwen3-1.7B-Q8_0.gguf` | `results/quant.json` |
| Số slot đề xuất thử nghiệm | 1 | `results/sweep.json` |
| Knee dưới SLO | Chưa xác định | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | Tham số chạy Task 4 |

## 1 · KV calculator

Công thức tính dung lượng KV cache cho mỗi token:

`KV bytes/token = 2 × số layer × số KV head × head_dim × bytes/element`

Hệ số 2 đại diện cho hai thành phần Key và Value. Với Qwen3-1.7B, sử dụng 28 layer, 8 KV head, head dimension 128 và kiểu lưu F16 (2 bytes/element):

`2 × 28 × 8 × 128 × 2 = 114,688 bytes/token`

Dung lượng KV cache tại context 4096:

`114,688 × 4096 = 469,762,048 bytes = 448 MiB`

| Thông số | Giá trị |
|---|---:|
| Số layer | 28 |
| Số KV head | 8 |
| Head dimension | 128 |
| Bytes/element | 2 |
| KV bytes/token | 114,688 bytes |
| KV cache tại context 4096 | 448 MiB |
| llama-server báo | 448.00 MiB |
| Sai lệch | 0 MiB |

Kết quả tính toán lý thuyết khớp với thông tin llama-server báo ở cấu hình F16 và context 4096. Điều này xác nhận công thức và các thông số kiến trúc đã sử dụng là phù hợp với model Qwen3-1.7B.

## 2 · Thứ tự prompt

Thực nghiệm sử dụng 20 lượt cho mỗi trường hợp. Các giá trị TTFT dưới đây là trung vị (median).

| Trường hợp | Reuse | TTFT trung vị | prompt_n | cache_n |
|---|---:|---:|---:|---:|
| A | 0 | 3,492 ms | 42 | 2,990 |
| B | 0 | 56,255 ms | 3,018 | 14 |
| B | 256 | 57,498 ms | 3,018 | 14 |

Kết quả cho thấy trường hợp A có TTFT thấp hơn đáng kể so với B. Nguyên nhân chính có thể liên quan đến lượng prompt cần xử lý: A có prompt_n khoảng 42 token, trong khi B có khoảng 3,018 token.

Trước khi đo, có thể dự đoán rằng trường hợp B với reuse 256 sẽ có TTFT thấp hơn B với reuse 0 nhờ tái sử dụng prefix đã xử lý. Tuy nhiên, kết quả thực tế không thể hiện lợi ích này: TTFT của B reuse 256 là 57,498 ms, cao hơn nhẹ so với 56,255 ms của B reuse 0. Cả hai đều có cache_n bằng 14 trong kết quả ghi nhận.

Điều này cho thấy trong lần đo này chưa có bằng chứng rõ ràng rằng thao tác reuse 256 đã giúp giảm TTFT. Kết quả có thể chịu ảnh hưởng bởi cách tạo prompt, cơ chế cache và trạng thái cache tại thời điểm thực thi.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

### Ngưỡng quality gate

Các ngưỡng được ghi trong `submission/gate.json`:

| Điều kiện | Ngưỡng |
|---|---:|
| max_mean_kld | 0.05 |
| min_same_top_pct | 90% |
| max_vi_drop_pts | 5 điểm |

Lý do: thiết lập ngưỡng nhằm giới hạn sai khác phân phối đầu ra so với model F16, duy trì mức độ nhất quán của token dự đoán hàng đầu và hạn chế suy giảm chất lượng trên các tác vụ tiếng Việt.

Model F16 được sử dụng làm cơ sở tạo KLD reference. File tham chiếu là `results/Qwen3-1.7B-f16.kld`.

### Kết quả thực nghiệm

| Chỉ số | Q4_K_M | Q8_0 |
|---|---:|---:|
| Dung lượng | 1.03 GiB | 1.71 GiB |
| TG (token/s) | 15.8 ± 1.3 | 12.0 ± 0.4 |
| PP (token/s) | 84 | 40 |
| Mean KLD | 0.020893 | 0.001624 |
| KLD p99 | 0.279668 | 0.011139 |
| Same-top | 89.314% | 97.255% |
| PPL ratio | 1.015340 | 1.002726 |
| Tác vụ tiếng Việt | 21/30 | 22/30 |
| Điểm tiếng Việt | 70.00% | 73.33% |
| Quality gate | TRƯỢT | QUA |

### Phân tích

Q4_K_M có dung lượng nhỏ hơn và tốc độ giải mã cao hơn Q8_0 trong phép đo này. Cụ thể, Q4_K_M đạt 15.8 token/s ở pha generation, trong khi Q8_0 đạt 12.0 token/s. Pha prefill cũng có kết quả 84 token/s đối với Q4_K_M và 40 token/s đối với Q8_0.

Tuy nhiên, Q4_K_M không đạt điều kiện same-top: 89.314%, thấp hơn ngưỡng 90%. Mean KLD và mức suy giảm điểm tiếng Việt vẫn nằm trong giới hạn cho phép.

Q8_0 có chất lượng gần với F16 hơn, với mean KLD 0.001624 và same-top 97.255%. Model đạt 22/30 tác vụ tiếng Việt và quality gate tổng thể báo QUA.

Kết quả cho thấy sự đánh đổi giữa dung lượng, tốc độ và chất lượng. Q4_K_M phù hợp hơn khi ưu tiên kích thước và tốc độ giải mã; Q8_0 phù hợp hơn khi ưu tiên chất lượng và độ trung thực so với F16.

Lưu ý: chưa có số liệu benchmark F16 tương ứng trong bảng này để kết luận định lượng mức tăng tốc của quantization so với F16. Kết luận về tốc độ ở đây chỉ là so sánh trực tiếp Q4_K_M và Q8_0.

`door2_long_context` trong JSON đang là null, do đó chưa có kết quả đánh giá long-context. Trạng thái QUA của Q8_0 là kết quả tổng hợp theo những cửa kiểm tra đã thực hiện, không có nghĩa là đã kiểm chứng long-context.

![Quant ladder](../results/quant.svg)

## 4 · Knee

### Cấu hình thực nghiệm

- Model: Qwen3-1.7B-Q4_K_M.gguf
- Load pattern: open-loop Poisson
- Prefix: shared
- Số request mỗi mức: 20
- Số token sinh mỗi request: 32
- SLO TTFT p95 ≤ 2 giây
- SLO ITL ≤ 100 ms
- Offered rate đã khai báo: 0.1, 0.2, 0.3, 0.5 req/s

Do p95 TTFT đã vượt ngưỡng dừng mặc định ngay ở mức tải 0.1 req/s, script chỉ thu được dữ liệu ở mức này cho cả ba cấu hình.

### Kết quả

| Chỉ số | np=1 | np=2 | np=4 |
|---|---:|---:|---:|
| Offered rate | 0.1 | 0.1 | 0.1 |
| Request thành công | 20/20 | 15/20 | 7/20 |
| Request lỗi | 0 | 5 | 13 |
| TTFT p50 | 14.97 s | 8.34 s | 10.06 s |
| TTFT p95 | 21.38 s | 24.03 s | 14.13 s |
| ITL p50 | 153 ms | 374 ms | 457 ms |
| ITL p95 | 193 ms | 555 ms | 797 ms |
| Throughput | 2.85 token/s | 2.10 token/s | 1.01 token/s |
| Achieved RPS | 0.089 | 0.066 | 0.032 |
| Goodput | 0 | 0 | 0 |
| Knee rate | Chưa xác định | Chưa xác định | Chưa xác định |

### Phân tích

Cấu hình np=1 có throughput cao nhất, tỷ lệ request thành công tốt nhất và ITL thấp nhất trong ba cấu hình. Tuy nhiên, TTFT p95 đạt 21.38 giây và ITL p50 đạt 153 ms, đều vượt SLO.

Khi tăng lên np=2, throughput giảm còn 2.10 token/s, ITL p50 tăng lên 374 ms và có 5 request timeout.

Khi tăng lên np=4, throughput tiếp tục giảm còn 1.01 token/s, ITL p50 tăng lên 457 ms và có 13 request timeout.

Kết quả cho thấy tăng số slot không giúp tăng năng lực phục vụ trên máy thử nghiệm. Ngược lại, các slot đồng thời có thể tranh chấp tài nguyên CPU, khiến tốc độ xử lý mỗi request giảm và số request timeout tăng.

Không thể xác định knee rate cho bất kỳ cấu hình nào vì ngay mức offered rate thấp nhất đã thử (0.1 req/s), cả ba cấu hình đều không đáp ứng SLO. Goodput bằng 0 ở cả ba trường hợp.

Do đó, np=1 chỉ là cấu hình có kết quả tốt nhất trong phạm vi phép đo hiện tại, không phải cấu hình đã chứng minh đáp ứng SLO.

![Knee](../results/sweep.svg)

## Giới hạn

1. **Phần cứng:** Thực nghiệm được thực hiện trên Windows 10 với Intel Core i5-1035G4, 4 nhân và 8 luồng, 8GB RAM và không có GPU. Kết quả có thể thay đổi đáng kể trên máy có CPU, RAM hoặc GPU khác.

2. **Số lần đo:** Task 3 sử dụng 5 lần benchmark cho mỗi model. Task 4 chỉ có 20 request ở mỗi mức rate, và mỗi cấu hình chỉ thu được dữ liệu ở mức 0.1 req/s. Số lượng mẫu này chưa đủ để xác định chính xác knee.

3. **Model:** Thực nghiệm sử dụng Qwen3-1.7B, nhỏ hơn model Qwen3-8B được sử dụng trong ví dụ hướng dẫn. Vì vậy, không thể so sánh trực tiếp tốc độ với kết quả trên MacBook Air M4 của giảng viên.

4. **KLD corpus:** KLD được tính trên tập văn bản `data/logix/kld_text.txt`, có quy mô giới hạn. Kết quả có thể không đại diện cho mọi loại dữ liệu vận hành thực tế.

5. **Tác vụ tiếng Việt:** Bộ đánh giá chỉ có 30 tác vụ. Điểm số 21/30 và 22/30 chưa đủ để đại diện cho toàn bộ năng lực xử lý tiếng Việt của model.

6. **Prompt cache:** Thực nghiệm prompt order chưa cho thấy lợi ích rõ ràng từ reuse 256. Các giá trị cache_n được ghi nhận cho hai trường hợp B đều bằng 14.

7. **Open-loop sweep:** Các mức tải 0.2, 0.3 và 0.5 req/s không được thực hiện do điều kiện dừng ladder sau khi p95 TTFT vượt ngưỡng. Do đó, chưa xác định được đường cong tải đầy đủ và knee rate.
