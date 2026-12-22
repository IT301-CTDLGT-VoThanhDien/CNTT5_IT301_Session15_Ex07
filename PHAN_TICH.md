# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay mã cũ khi thêm 89

Ban đầu `[49, 79, 99, 99, 149]`. Sau `append(89)`, bảng là `[49, 79, 99, 99, 149, 89]`, `j = 4`. Chỉ số tính từ 0.

| j | Kiểm tra điều kiện cũ | Ô bị dịch | board sau bước này |
|---|---|---|---|
| 4 | `4 > 0` đúng, `149 >= 89` đúng | 4 → 5 | `[49, 79, 99, 99, 149, 149]` |
| 3 | `3 > 0` đúng, `99 >= 89` đúng | 3 → 4 | `[49, 79, 99, 99, 99, 149]` |
| 2 | `2 > 0` đúng, `99 >= 89` đúng | 2 → 3 | `[49, 79, 99, 99, 99, 149]` |
| 1 | `1 > 0` đúng, `79 >= 89` sai | Không dịch; dừng | `[49, 79, 99, 99, 99, 149]` |

Đặt 89 vào ô `j + 1 = 2`, được `[49, 79, 89, 99, 99, 149]`. Mã cũ trả về `j = 1`, trong khi vị trí đúng là 2.

## 2. Chạy tay mã cũ khi thêm 29

Theo kịch bản liên tiếp, sau khi thêm 89 và 99, bảng là `[49, 79, 89, 99, 99, 99, 149]`. Thêm tạm 29 vào cuối, `j = 6`.

| j | So sánh giá | Ô bị dịch |
|---|---|---|
| 6 | `149 >= 29` đúng | 6 → 7 |
| 5 | `99 >= 29` đúng | 5 → 6 |
| 4 | `99 >= 29` đúng | 4 → 5 |
| 3 | `99 >= 29` đúng | 3 → 4 |
| 2 | `89 >= 29` đúng | 2 → 3 |
| 1 | `79 >= 29` đúng | 1 → 2 |
| 0 | `j > 0` sai; không so sánh 49 với 29 | Dừng |

Đặt 29 vào ô 1, được `[49, 29, 79, 89, 99, 99, 99, 149]`, trả về 0. Điều kiện `j > 0` không cho xét và dịch ô 0, nên 29 không lên đầu.
Nếu thử riêng trên bảng ban đầu, kết quả là `[49, 29, 79, 99, 99, 149]`, cũng đặt vào ô 1 và trả về 0.

## 3. Thêm 99 khi đã có hai món 99

Theo kịch bản, bảng trước khi thêm là `[49, 79, 89, 99, 99, 149]`. Mã cũ dịch 149 và cả hai món 99, dừng tại `j = 2` vì `89 >= 99` sai. Món mới nằm ở ô 3, trước hai món 99 cũ; hàm lại trả về 2. Theo đặc tả, món mới phải nằm ở ô 5, sau hai món 99 cũ.

Nguyên nhân mất thứ tự là `board[j] >= price` trong dòng 6; phải dùng `>`. Các giá trị số bằng nhau không thể hiện danh tính món, nhưng trình tự dịch cho thấy món mới đứng trước món cũ.

Nếu thử riêng trên `[49, 79, 99, 99, 149]`, mã cũ đặt món mới ở ô 2, trả về 1; vị trí đúng là 4.

## 4. Lỗi vị trí trả về

Dòng 10 `return j` sai vì ô vừa đặt giá là `j + 1` (dòng 9). Phải trả về `j + 1`.
Với bảng rỗng, sau `append`, độ dài là 1 nên `j = 1 - 2 = -1`. Vòng lặp không chạy, giá được đặt đúng vào ô 0 nhưng mã cũ trả về -1. Đây là biểu hiện của cùng lỗi trả về, không phải lỗi thứ tư.

## 5. Ba lỗi và dữ liệu nhỏ nhất làm lộ lỗi

Số dòng tính theo tệp mã nguồn ban đầu.

| Lỗi | Dòng và cách sửa | Dữ liệu nhỏ nhất làm lộ lỗi |
|---|---|---|
| Bỏ qua ô 0 | Dòng 6: `j > 0` → `j >= 0` | `[2]`, thêm 1: mã cũ cho `[2, 1]`, đúng là `[1, 2]` |
| Dịch cả món cùng giá | Dòng 6: `board[j] >= price` → `board[j] > price` | `[1, 2]`, thêm 2: món mới vào ô 1 trước món 2 cũ; đúng là ô 2 |
| Trả về lệch một ô | Dòng 10: `return j` → `return j + 1` | `[]`, thêm 1: bảng `[1]` nhưng trả về -1 thay vì 0 |

Với mã cũ nguyên trạng, cần ít nhất hai phần tử để bộc lộ lỗi `>=`, vì `j > 0` ngăn xét phần tử duy nhất của bảng một phần tử. Nếu đã sửa lỗi biên, chỉ cần `[2]`, thêm 2 để bộc lộ lỗi dịch món cùng giá.

## 6. Số phép so sánh sau khi sửa

Đếm phép so sánh giá `board[j] > price`, với n là số món trước khi thêm:

- Bảng rỗng: 0 phép so sánh giá.
- Với n ≥ 1, ít nhất 1 phép: giá mới lớn hơn hoặc bằng giá cuối bảng; không dịch phần tử nào.
- Nhiều nhất n phép: giá mới nhỏ hơn mọi giá cũ, phải dịch cả n món. Mức n cũng đạt khi dịch n − 1 món rồi dừng tại ô 0.

Nếu dịch k món rồi dừng vì gặp giá không lớn hơn, có k + 1 phép so sánh giá; nếu dịch hết n món thì có n phép vì điều kiện biên chặn truy cập ô -1.
Điều kiện `j >= 0` được kiểm tra k + 1 lần, kể cả lần dừng. Nếu tính riêng cả kiểm tra biên và so sánh giá, tổng ít nhất là 2 và nhiều nhất là 2n + 1 với n ≥ 1; bảng rỗng có 1 lần kiểm tra biên.

Thời gian tốt nhất O(1), xấu nhất O(n), bộ nhớ phụ O(1), không kể phần dung lượng list tăng để chứa món mới. Chi phí `append` là O(1) khấu hao.

## 7. So với xếp lại cả bảng

Với Insertion sort chuẩn chạy từ chỉ số 1, phần n món cũ đã tăng dần vẫn tốn n − 1 phép so sánh giá để kiểm tra lại (n ≥ 1). Lượt cuối xử lý món mới có cùng số phép so sánh với hàm chèn một lượt. Vì thế chèn một lượt tiết kiệm n − 1 phép so sánh giá.

Khi giá mới lớn nhất, chèn một lượt so sánh 1 lần, còn xếp lại cả bảng so sánh n lần. Khi giá mới nhỏ nhất, hai cách lần lượt dùng n và 2n − 1 phép so sánh. Cả hai có trường hợp xấu O(n) trên đầu vào này; không phải O(n²), vì phần cũ đã xếp sẵn. Với n = 0, cả hai không cần so sánh giá.

## 8. Bộ dữ liệu thử và kết quả thực tế

Mỗi dòng được chạy độc lập bằng hàm sau khi sửa.

| Trường hợp | board ban đầu; price | board và vị trí mong đợi | Kết quả chạy thực tế |
|---|---|---|---|
| Bảng rỗng | `[]`; 59 | `[59]`, vị trí 0 | `[59]`, vị trí 0 — đạt |
| Rẻ nhất | `[49, 79]`; 29 | `[29, 49, 79]`, vị trí 0 | `[29, 49, 79]`, vị trí 0 — đạt |
| Đắt nhất | `[49, 79]`; 199 | `[49, 79, 199]`, vị trí 2 | `[49, 79, 199]`, vị trí 2 — đạt |
| Trùng giá | `[49, 99, 99, 149]`; 99 | `[49, 99, 99, 99, 149]`, vị trí 3 | `[49, 99, 99, 99, 149]`, vị trí 3 — đạt |
| Ở giữa | `[49, 79, 99, 149]`; 89 | `[49, 79, 89, 99, 149]`, vị trí 2 | `[49, 79, 89, 99, 149]`, vị trí 2 — đạt |

Chạy `pytest -q`: **5 passed**, bao gồm test 300 trường hợp ngẫu nhiên.
Chạy kịch bản gốc với console UTF-8 cho kết quả:

```text
Thêm  89 -> vị trí 2: [49, 79, 89, 99, 99, 149]
Thêm  99 -> vị trí 5: [49, 79, 89, 99, 99, 99, 149]
Thêm  29 -> vị trí 0: [29, 49, 79, 89, 99, 99, 99, 149]
Thêm 199 -> vị trí 8: [29, 49, 79, 89, 99, 99, 99, 149, 199]
Bảng trống, thêm 59 -> vị trí 0 [59]
```

Trong PowerShell của phiên làm việc này, đặt `$env:PYTHONIOENCODING='utf-8'` trước `python flash_sale.py` để console in được tiếng Việt. Không thay đổi đoạn chạy thử trong mã nguồn.
