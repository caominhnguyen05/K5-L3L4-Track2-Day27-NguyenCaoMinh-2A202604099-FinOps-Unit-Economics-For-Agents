# Bài làm Ngày 27 · FinOps

Họ tên:
Mã sinh viên:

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

1. 
2. 
3. 

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
