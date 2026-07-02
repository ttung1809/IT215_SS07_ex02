
---

# main.py (Legacy Code)

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

orders_db = [
    {"id": 1, "customer_name": "Nguyen Van A", "status": "PENDING"},
    {"id": 2, "customer_name": "Tran Thi B", "status": "SHIPPING"}
]

class StatusUpdate(BaseModel):
    status: str

@app.get("/orders/{order_id}")
def get_order(order_id: int):
    return next((o for o in orders_db if o["id"] == order_id), None)

@app.put("/orders/{order_id}/status")
def update_order_status(order_id: int, data: StatusUpdate):

    order = next((o for o in orders_db if o["id"] == order_id), None)

    if not order:
        print("Order not found!")

    if data.status not in ["PENDING", "SHIPPING", "DELIVERED"]:
        return {"error": "Trạng thái không hợp lệ"}

    if order:
        order["status"] = data.status

    return {
        "statusCode": 200,
        "message": "Cập nhật thành công",
        "data": order
    }
```

---

# Test Case 1

## Request

```http
PUT /orders/999/status
```

Body

```json
{
    "status":"SHIPPING"
}
```

---

## Trace chương trình

### Bước 1

```python
order = next(...)
```

Không tìm thấy

↓

```python
order = None
```

---

### Bước 2

Chạy

```python
if not order:
    print("Order not found!")
```

Console

```
Order not found!
```

❌ Nhưng chương trình **không dừng**.

---

### Bước 3

```python
if data.status not in ...
```

`SHIPPING`

↓

Hợp lệ

↓

Bỏ qua.

---

### Bước 4

```python
if order:
```

order = None

↓

Không chạy.

---

### Bước 5

Vẫn chạy

```python
return {
    "statusCode":200,
    "message":"Cập nhật thành công",
    "data":None
}
```

---

## Kết quả hiện tại

HTTP

```http
200 OK
```

Body

```json
{
    "statusCode":200,
    "message":"Cập nhật thành công",
    "data":null
}
```

---

## Kết quả đúng

HTTP

```http
404 Not Found
```

Body

```json
{
    "detail":"Order not found"
}
```

---

## Sai ở đâu?

Đoạn

```python
print("Order not found!")
```

chỉ in ra terminal.

Không dừng chương trình.

Đúng phải là

```python
raise HTTPException(
    status_code=404,
    detail="Order not found"
)
```

---

# Test Case 2

Request

```http
PUT /orders/1/status
```

Body

```json
{
    "status":"TRONG_SANG"
}
```

---

## Trace chương trình

Tìm được order

↓

```python
order =
{
    "id":1,
    "status":"PENDING"
}
```

---

Kiểm tra

```python
if data.status not in ...
```

↓

Đúng

↓

Return

```python
{"error":"Trạng thái không hợp lệ"}
```

---

## Kết quả hiện tại

HTTP

```http
200 OK
```

Body

```json
{
    "error":"Trạng thái không hợp lệ"
}
```

---

## Sai ở đâu?

API báo lỗi nhưng vẫn trả

```http
200 OK
```

Đây là sai chuẩn REST.

Đúng phải là

```http
400 Bad Request
```

hoặc

```http
422 Unprocessable Entity
```

Ở bài này thường dùng

```http
400 Bad Request
```

---

Đúng phải

```python
raise HTTPException(
    status_code=400,
    detail="Trạng thái không hợp lệ"
)
```

---

# Lỗi thứ 3 (đề cũng nhắc)

Đề ghi

> Magic Number

Trong code

```python
if data.status not in [
    "PENDING",
    "SHIPPING",
    "DELIVERED"
]:
```

Đây là hard-code.

Mai thêm

```text
CANCELLED
```

phải sửa khắp nơi.

Nên tách

```python
VALID_STATUS = (
    "PENDING",
    "SHIPPING",
    "DELIVERED"
)
```

hoặc

```python
from enum import Enum

class OrderStatus(str, Enum):
    PENDING = "PENDING"
    SHIPPING = "SHIPPING"
    DELIVERED = "DELIVERED"
```

Đây mới là cách chuyên nghiệp.

---

# main.py sau khi sửa

```python
from enum import Enum

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

orders_db = [
    {"id": 1, "customer_name": "Nguyen Van A", "status": "PENDING"},
    {"id": 2, "customer_name": "Tran Thi B", "status": "SHIPPING"}
]


class OrderStatus(str, Enum):
    PENDING = "PENDING"
    SHIPPING = "SHIPPING"
    DELIVERED = "DELIVERED"


class StatusUpdate(BaseModel):
    status: OrderStatus


@app.put("/orders/{order_id}/status")
def update_order_status(order_id: int, data: StatusUpdate):

    order = next((o for o in orders_db if o["id"] == order_id), None)

    if order is None:
        raise HTTPException(
            status_code=404,
            detail="Order not found"
        )

    order["status"] = data.status

    return {
        "message": "Cập nhật thành công",
        "data": order
    }
```

---

# Bảng đáp án

| STT | Dữ liệu gửi lên                                      | Kết quả hiện tại                                                              | Kết quả đúng mong muốn                                                                   | Lỗi phát hiện                                                                                                                     |
| --- | ---------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `PUT /orders/999/status` với `{"status":"SHIPPING"}` | **200 OK** + `{"statusCode":200,"message":"Cập nhật thành công","data":null}` | **404 Not Found** + `{"detail":"Order not found"}`                                       | Chỉ `print()` khi không tìm thấy đơn hàng, không `raise HTTPException`, nên luồng chương trình vẫn tiếp tục                       |
| 2   | `PUT /orders/1/status` với `{"status":"TRONG_SANG"}` | **200 OK** + `{"error":"Trạng thái không hợp lệ"}`                            | **400 Bad Request** (hoặc `422` nếu dùng validation bằng `Enum`) + thông báo lỗi phù hợp | Trả lỗi bằng `return` thay vì `raise HTTPException`; dùng chuỗi hard-code (Magic Number/Magic String) thay vì `Enum` hoặc hằng số |
