# Object

## **Object** là kiểu dữ liệu dùng để lưu trữ cặp key-value

## Cách khai báo:

- Cách khai báo 1: Object literal

  let car = {brand: "Toyata",

  color: "White"}

- Cách khai báo 2:new Object()

  let car = new Object();

  car.brand = "Toyota",

  car.color = "Red"

## Quy tắc đặt tên **_key_**:

- Key thường là string, không cần đặt trong ngoặc kép nếu không có dấu cách, ký tự đặc biệt
- Nếu key có dấu cách hoặc ký tự đặc biệt => **bắt buộc đặt trong ngoặc kép**

## Truy xuất dữ liệu trong Object:

- Cách 1: Dot notation

  car.brand

-Cách 2: Bracket notation (Bắt buộc dùng khi key có dấu cách hoặc ký tự đặc biệt hoặc key là biến)

car.["color"]

## Gán giá trị:

- Sửa giá trị: car.color = "Blue"
- Thêm key: car.age = 18
- Xóa: delete car.age

## Nested Object:

obj.x.y.z

# Array

## Khai báo:

- Cách 1: Array literal

  let arr = [1, 2, 3]

- Cách 2: new Array()

  let arr = new Array (1, 2, 3)

## Truy xuất dữ liệu:

- Theo index: arr[0]

## Thêm, xóa phần tử:

- Thêm vào cuối: push()
- Xóa cuối: pop()
- Thêm vào đầu: unshift()
- Xóa đầu: shift()

## Vòng lặp:

- let traiCay = ["Táo", "Cam", "Xoài"];

  for (let qua of traiCay)

  {
  console.log(qua);
  }

- const array = ["a", "b", "c"];

array.forEach((element) => console.log(element));
