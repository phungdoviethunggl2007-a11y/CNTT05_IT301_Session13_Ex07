# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Do `dict.fromkeys(districts, [])` tạo các khóa cùng tham chiếu đến một list nên khi thêm chuyến vào một quận, các quận khác cũng thay đổi.

| Chuyến | groups sau chuyến |
|---|---|
| CX101 - Ba Đình | Ba Đình: [CX101], Cầu Giấy: [CX101], Hai Bà Trưng: [CX101] |
| CX102 - Cầu Giấy | Ba Đình: [CX101, CX102], Cầu Giấy: [CX101, CX102], Hai Bà Trưng: [CX101, CX102] |
| CX103 - Ba Đình | Ba Đình: [CX101, CX102, CX103], Cầu Giấy: [CX101, CX102, CX103], Hai Bà Trưng: [CX101, CX102, CX103] |
| CX104 - Long Biên | Ba Đình: [CX101, CX102, CX103], Cầu Giấy: [CX101, CX102, CX103], Hai Bà Trưng: [CX101, CX102, CX103], Khác: [CX104] |
| CX105 - Cầu Giấy | Ba Đình: [CX101, CX102, CX103, CX105], Cầu Giấy: [CX101, CX102, CX103, CX105], Hai Bà Trưng: [CX101, CX102, CX103, CX105], Khác: [CX104] |
| CX106 - Ba Đình | Ba Đình: [CX101, CX102, CX103, CX105, CX106], Cầu Giấy: [CX101, CX102, CX103, CX105, CX106], Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106], Khác: [CX104] |
| CX107 - Gia Lâm | Ba Đình: [CX101, CX102, CX103, CX105, CX106], Cầu Giấy: [CX101, CX102, CX103, CX105, CX106], Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106], Khác: [CX107] |

Có 2 đối tượng list khác nhau trong groups: một list dùng chung cho ba quận và một list của khóa Khác.

Có thể kiểm tra bằng:

```python
for district in groups:
    print(district, id(groups[district]))
```

Ba quận được theo dõi có cùng `id`, chứng tỏ chúng dùng chung một list.

## 2. Vì sao các quận dùng chung list

Lệnh:

```python
groups = dict.fromkeys(districts, [])
```

Sử dụng cùng một đối tượng list cho tất cả các khóa trong dict. Khi thêm phần tử vào list của một quận thì các quận khác cũng thay đổi.

Sửa bằng:

```python
groups = {district: [] for district in districts}
```

Cách này tạo một list riêng cho từng quận.

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi:

```python
groups["Khác"] = [code]
```

Mỗi lần gặp chuyến ngoài danh sách, chương trình tạo list mới và ghi đè list cũ. Vì vậy chỉ còn chuyến cuối cùng.

Sửa bằng `setdefault`:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc dùng `if`:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách có độ phức tạp trung bình O(1) cho mỗi lần xử lý.

## 4. max(groups, key=len) so sánh gì

Lệnh:

```python
max(groups, key=len)
```

So sánh độ dài tên các khóa trong dict, không so sánh số chuyến của từng quận.

Trong kịch bản, `Hai Bà Trưng` có tên dài nhất nên chương trình trả về `Hai Bà Trưng`, mặc dù quận này không có chuyến nào.

Sửa bằng vòng lặp:

```python
def busiest(groups):
    if not groups:
        return None

    max_district = None
    max_count = -1

    for district in groups:
        if len(groups[district]) > max_count:
            max_count = len(groups[district])
            max_district = district

    return max_district
```

## 5. Quy tắc khi bằng nhau

Sử dụng toán tử `>` để giữ lại quận xuất hiện trước khi hai quận có số chuyến bằng nhau.

Nếu đổi `>` thành `>=`, quận xuất hiện sau sẽ được chọn vì giá trị được cập nhật khi số chuyến bằng nhau.

Cần có quy tắc khi bằng nhau để kết quả luôn thống nhất và tránh điều xe dự phòng sai quận.

## 6. Độ phức tạp

Gọi n là số chuyến và k là số quận theo dõi.

| Thao tác | Độ phức tạp |
|---|---|
| Khởi tạo dict | O(k) |
| Duyệt danh sách chuyến | O(n) |
| Kiểm tra `district in groups` | O(1) trung bình |
| Thêm chuyến bằng append | O(1) trung bình |
| Tìm quận đông nhất | O(k) |

Tổng độ phức tạp của `group_by_district` là O(n + k) trung bình.

Kiểm tra `district in groups` là kiểm tra khóa của dict nên có độ phức tạp O(1) trung bình.

Không kiểm tra `district in districts` vì tìm kiếm trong list có độ phức tạp O(k), chậm hơn kiểm tra trong dict.

## 7. Thứ tự khóa

Dict giữ nguyên thứ tự thêm khóa.

- Các quận trong `districts` xuất hiện theo đúng thứ tự ban đầu.
- Quận chưa có chuyến vẫn xuất hiện với list rỗng.
- Khóa `"Khác"` chỉ xuất hiện khi có chuyến ngoài danh sách.
- `"Khác"` luôn đứng cuối vì được thêm sau các khóa quận đã khởi tạo.

Không cần sắp xếp lại dict.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `trips = []`, `districts = ["Ba Đình", "Cầu Giấy"]` | Ba Đình: [], Cầu Giấy: []; đông nhất: Ba Đình | Đúng |
| Mọi chuyến ngoài danh sách: CX101 - Long Biên, CX102 - Gia Lâm; districts = ["Ba Đình"] | Ba Đình: [], Khác: [CX101, CX102]; đông nhất: Khác | Đúng |
| Danh sách quận rỗng: CX101 - Long Biên, CX102 - Gia Lâm; districts = [] | Khác: [CX101, CX102]; đông nhất: Khác | Đúng |
| Hai quận bằng số chuyến: CX101 - Ba Đình, CX102 - Cầu Giấy; districts = ["Ba Đình", "Cầu Giấy"] | Mỗi quận có 1 chuyến; đông nhất: Ba Đình | Đúng |
| Quận tên dài nhất nhưng ít chuyến nhất: Ba Đình có 2 chuyến, Cầu Giấy có 3 chuyến, Hai Bà Trưng có 0 chuyến | Đông nhất: Cầu Giấy | Đúng |

