# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Cao Minh
Mã sinh viên: 2A202604099

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Một request RAG dùng Sonnet tốn $0.0214. Kết quả của hai cấu hình trên 100 ticket mỗi bên

   | Cấu hình | USD/call | Phí model | Phí tool | Phí chuyển cho người | Tổng phí | Agent giải quyết | USD/ticket agent giải quyết |
   |---|---:|---:|---:|---:|---:|---:|---:|
   | A · Sonnet | $0.0100 | $3.00 | $0.20 | $12.00 | $15.20 | 92 | $0.1652 |
   | B · Haiku | $0.0005 | $0.20 | $0.20 | $45.00 | $45.40 | 70 | $0.6486 |

   B có chi phí mỗi call bằng 1/20 của A, nhưng chi phí mỗi ticket agent giải quyết được cao gấp khoảng 3,93 lần. Chi phí chuyển 30 ticket cho người xử lý là $45.00, chiếm khoảng 99,1% tổng phí của B.

2. Gọi `h` là chi phí chuyển một ticket cho người xử lý. Chi phí trên mỗi ticket agent giải quyết được lần lượt là `(3.20 + 8h) / 92` và `(0.40 + 30h) / 70`. Cho hai biểu thức bằng nhau, ta được `h = 187.20 / 2200 ≈ 0.08509 USD` mỗi ticket chuyển cho người.

3. Số request đo lượng hoạt động và có thể tăng vì retry. Chi phí mỗi token phản ánh giá xử lý một phần công việc. Cả hai chỉ số đều bỏ qua số ticket được giải quyết, và giá mỗi token cũng bỏ qua phí tool và phí chuyển cho người. Trong demo, B gọi model nhiều hơn, giải quyết ít ticket hơn và phải chuyển nhiều ticket hơn. Chi phí trên mỗi ticket agent giải quyết được phản ánh cả tổng tiền đã bỏ ra và số kết quả thành công.

## Bài 2 · Visibility & attribution

1. Trong log prod mẫu, `acme` đứng đầu các tenant đã xác định với $0.1320 (40,8%). Nhóm tenant `(untagged)` còn $0.0270 (8,3%). Nếu toàn bộ khoản đó thuộc về `lawfirm`, chi phí của `lawfirm` sẽ lên $0.1430 và vượt `acme`. Vì vậy, thứ hạng hiện tại dựa trên phần chi phí đã xác định được tenant.
2. Gateway tự điền `user_id` từ danh tính đã xác thực của người dùng hoặc tài khoản dịch vụ, `feature` từ cấu hình route và `model` từ quyết định routing thực tế. Kiểm tra đủ cả ba trước khi gọi provider, đồng thời kiểm tra cấu hình route lúc triển khai để phát hiện thiếu metadata sớm. Cách này cho phép request hợp lệ đi qua dù client không tự gửi tag, và đưa `untagged_share` của lưu lượng mới qua gateway về 0.
3. Bắt đầu bằng showback để các tenant đối soát chi phí và sửa phần còn thiếu thông tin phân bổ trước khi tính tiền. Rủi ro là tenant có ít động lực giảm sử dụng nếu báo cáo chưa tác động đến ngân sách của họ.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90% và chi phí chuyển cho người bằng $0, ngưỡng `0.6` đạt tỷ lệ giải quyết 90,5%. Chi phí là $0.001994/ticket giải quyết được, so với $0.008186 khi gọi thẳng Sonnet, tiết kiệm khoảng 75,6%.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu trong các cấu hình cascade tăng từ `0.6` lên `1.0`. Số ticket cần người xử lý giảm từ 95 xuống 17, nên phần phí chuyển cho người tiết kiệm được lớn hơn phí Sonnet gọi thêm. Ở ngưỡng mới, cascade tốn $0.03454/ticket giải quyết được, còn gọi thẳng Sonnet tốn $0.03413 với cùng tỷ lệ giải quyết 98,3%.
3. Trong dãy ngưỡng mặc định từ `0.0` đến `1.0` với phí chuyển cho người bằng $0, cascade đắt hơn gọi thẳng Sonnet tại `1.0`. Mọi ticket đều chạy Haiku rồi Sonnet, nên tổng phí là $8.4493 thay vì $8.0470 dù cả hai cấu hình giải quyết cùng 983 ticket.
4. Trước khi đưa vào production, tôi sẽ dùng ticket thật đã gán nhãn và tách tập giữ lại để kiểm tra độ tin cậy của confidence. Tôi sẽ đo tỷ lệ giải quyết, chi phí/ticket giải quyết được và p95 latency theo từng nhóm ticket, đồng thời đối chiếu tỷ lệ và chi phí chuyển cho người với dữ liệu vận hành. Sau đó có thể thử trên một phần nhỏ lưu lượng để xem kết quả có giữ được trên traffic thực tế hay không.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,8% ở TTL 5 phút và 51,3% ở TTL 1 giờ. TTL 1 giờ đáng dùng khi phần hit tăng thêm nhờ giữ cache lâu hơn đủ bù phí ghi cao hơn. Cần so chi phí kỳ vọng của hai TTL bằng hit rate đo được cho từng TTL. Ví dụ, nếu TTL 5 phút có hit rate 80%, TTL 1 giờ phải vượt khoảng 87,7% mới rẻ hơn.
2. Khi order ID đứng đầu prefix, mỗi ID mới tạo khóa mới cho toàn bộ phần cacheable. Dù các segment chính sách và tool phía sau giống nhau, lần đầu gặp ID đó vẫn miss và ghi cache với write premium. Demo có 2 hit và 8 miss do có hai lượt lặp ID. Với phần ổn định đứng đầu và ID sau breakpoint, demo có 9 hit và 1 miss.
3. Với hit rate 80%, output tốn $0.005 trên tổng $0.01004/request, tức khoảng 49,8%. Có thể giảm output bằng cách giới hạn độ dài và yêu cầu định dạng súc tích, rồi dùng eval để kiểm tra câu trả lời vẫn đủ thông tin. Ở 100.000 request/ngày trong 30 ngày, demo ước tính chi phí giảm từ $64.200 xuống $30.120/tháng.
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0,85, có 8 hit trên 16 cặp, gồm 7 false hit. False-hit rate là 7/8 = 87,5%. Khách có thể nhận trạng thái giao hàng hoặc hoàn tiền của một đơn khác. Khi bật entity guard ở cùng ngưỡng, còn 1 hit đúng và 0 false hit trên tập mẫu.
2. Ở ngưỡng 0,95, cả 16 cặp đều miss. False-hit rate được quy ước là 0% vì mẫu số bằng 0, và cache cũng bỏ lỡ mọi cơ hội tái sử dụng câu trả lời. Trong tập này, cặp khác đáp án có điểm cao nhất (khoảng 0,930) còn cao hơn cặp cùng đáp án có điểm tốt nhất (khoảng 0,924).
3. Guard có thể bỏ sót phủ định, ngày tháng viết bằng chữ hoặc vai trò của từng thực thể. Ví dụ, “chuyển tiền từ TK1 sang TK2” và “chuyển tiền từ TK2 sang TK1” có cùng tập mã dù hướng giao dịch khác nhau.
4. Nếu paraphrase tăng điểm còn near-miss giữ nguyên, một ngưỡng có thể giữ được nhiều hit đúng hơn, hoặc có thể nâng ngưỡng để lọc bớt hit sai. Nếu near-miss cũng tăng điểm, chỉ biết điểm của paraphrase tăng thì chưa đủ để kết luận. Cần đo cả hai nhóm và so tỷ lệ hit đúng, hit sai ở từng ngưỡng. Phần đo với Gemini là tùy chọn và chưa chạy.

## Bài 6 · Log sampling

1. Từ 50.000 log còn 8.538 log, giảm khoảng 5,86 lần và giữ đủ 98/98 log ERROR. Tập giả lập có 567/5.000 trace thuộc nhóm bắt buộc giữ, đã chiếm 5.670 log. Riêng phần này đã đặt trần giảm khoảng 8,82 lần, trước khi cộng log lấy mẫu của các trace bình thường. Với 1 triệu log/ngày và 4 KB/log, chi phí theo giả định của bài giảm từ $2.10 xuống khoảng $0.36/ngày.
2. Một bucket theo trace ID cho quyết định nhất quán giữa các log cùng mức và qua các lần chạy lại policy. Chẳng hạn, bucket dưới 1% giữ cả INFO và DEBUG của trace bình thường. Lấy mẫu độc lập từng log dễ làm rơi mất bước giữa chừng và khó lần lại luồng xử lý.
3. Head sampling chọn khi request vừa bắt đầu, lúc chưa biết tổng latency, chi phí cuối cùng hoặc lỗi xuất hiện ở bước sau. Nếu trace bị bỏ ở đầu, phần log của một trace về sau vượt 10 giây hoặc $1 đã mất. Tail sampling quyết định sau khi có các số liệu của cả trace.
4. Tôi sẽ tăng tỷ lệ giữ trọn trace bình thường trong một cửa sổ ngắn, giới hạn theo feature cần debug và đặt ngân sách theo số event hoặc dung lượng. Có thể giảm tỷ lệ lấy mẫu ở các nhóm bình thường khác để giữ tổng ngân sách, đồng thời vẫn giữ trọn các trace lỗi, chậm hoặc đắt.

## Bài 7 · Cut-validation gate

Baseline Sonnet có eval 0,920 và chi phí $0.00819/ticket giải quyết được. Kết quả chạy CLI với cả bốn ứng viên nằm trong bảng sau.

| Ứng viên | Eval | p95 latency (ms) | p95 TTFT (ms) | USD/ticket giải quyết được | Exit | Kết quả |
|---|---:|---:|---:|---:|---:|---|
| Cascade, ngưỡng 0,6 | 0,905 | 3.900 | 700 | $0.00199 | 0 | PASS |
| 100% Haiku | 0,818 | 1.900 | 300 | $0.00049 | 1 | FAIL · `eval_below_min`, `eval_regression` |
| Scale-to-zero ban đêm | 0,920 | 9.400 | 8.900 | $0.00680 | 1 | FAIL · `latency_p95`, `ttft_p95` |
| Order ID đứng đầu prefix | 0,920 | 3.350 | 560 | $0.00910 | 1 | FAIL · `no_savings` |

1. Haiku rẻ nhất ở mức $0.00049/ticket giải quyết được. Nó bị loại vì eval 0,818 thấp hơn sàn 0,90 và giảm 0,102 so với baseline, vượt mức giảm cho phép 0,02.
2. Vẫn scale-to-zero ban đêm và chuyển request sang endpoint dự phòng đã warm trong lúc replica tự host đang khởi động. Khi replica sẵn sàng, đưa traffic trở lại. Cách này giữ được lợi ích khi không có traffic và tránh để request đầu tiên chờ cold start. Cần đo lại p95 TTFT so với SLO 800 ms, p95 latency và chi phí dự phòng để kiểm tra khoản tiết kiệm thực tế.
3. Một phương án cắt chi phí cần giảm chi phí trên mỗi ticket giải quyết được. Đặt order ID ở đầu làm nhiều prefix trở thành duy nhất, dẫn tới cache miss và phí ghi cache. Ứng viên này tăng chi phí từ $0.00819 lên $0.00910 dù các chỉ số chất lượng và tốc độ đều đạt. Chi phí bằng baseline cũng không đạt mục tiêu cắt giảm.
4. Gắn gate vào CI sau khi tạo bộ số liệu eval, latency và cost, trước khi triển khai thay đổi router hoặc cấu hình model. Exit 1 chặn bước triển khai. Tôi sẽ chỉ cho phép override khi người chịu trách nhiệm dịch vụ và người phụ trách SLO cùng phê duyệt, ghi lý do, giới hạn thời gian và chuẩn bị rollback.
