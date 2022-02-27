# E-commerce System Flow

![e-commerce system flow](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/e-commerce%20system%20flow.jpg)# 

## อธิบาย flow การทำงาน

## Table Design
![ER-Diagram](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/Table%20of%20e-commerce%20system.jpg)

รายละเอียดของตารางต่างๆ ดังนี้
[คำอธิบายตาราง](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/%E0%B8%84%E0%B8%B3%E0%B8%AD%E0%B8%98%E0%B8%B4%E0%B8%9A%E0%B8%B2%E0%B8%A2%E0%B8%95%E0%B8%B2%E0%B8%A3%E0%B8%B2%E0%B8%87.pdf)

***
# APIs Design
หมายเหตุ : port สำหรับใช้ทดสอบ คือ 9090
| Method | Url | Description | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | --- | ---------- | --------------------------- | --------------------------- |
| GET| /week1/products | หาข้อมูลสินค้าทั้งหมด | - | [response_find_product_all](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_product_find_all.json)
| GET   | /week1/products/catalog/{name} | หาข้อมูลของสินค้าด้วย ชื่อสินค้า | - | [response_find_product_by_name](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_product_find_by_name.json)
| GET   | /week1/products/{id} | หาข้อมูลสินค้าที่เลือกด้วย id | - | [response_find_product_by_id](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_product_find_by_id.json)
| POST | /week1/baskets | add สินค้าที่เลือกลงตะกร้าสินค้า | [request_create_basket](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/req/request_create_basket.json) | [response_create_basket](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_create_basket.json)
| GET   | /week1/baskets/{id} | ค้นหาข้อมูลตะกร้าสินค้าด้วย id ของตะกร้า | - | [response_find_basket_by_id](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_basket_find_by_id.json)
| PUT   | /week1/baskets/1?status={status} | update สถานะ ตะกร้าสินค้า, "CO" = Checkout สถานะนี้จะได้มาเมื่อ กดปุ่ม "ชำระค่าสินค้า" ( เรียก api นี้), "CF" = Confirm สถานะนี้จะได้มาเมื่อ กดปุ่ม "สั่งซื้อสินค้า" (เรียก api confirm order)  | - | [response_update_basket_status](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_update_basket_status.json)
| GET   | /week1/addresses/default/user/{id} | หาข้อมูลที่อยู่ที่เป็น ที่อยู่หลักของ user นั้นๆ | - | [response_find_default_address_by_user_id](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_find_default_address_by_user_id.json)
| POST| /week1/shipping-address| บันทึกข้อมูลที่อยู่ลง ที่อยู่สำหรับจัดส่ง | [request_create_shipping_address](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/req/request_create_shipping_address.json) | [response_create_shipping_address](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_create_shipping_address.json)
| GET   | /week1/payments | หาวิธีการชำระเงินทั้งหมดที่ระบบมี | - | [response_find_payment_all](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_payment_find_all.json)
| POST   | /week1/orders/confirm| ทำการสร้างรายการ order (สั่งซื้อสินค้า) | [request_confirm_order](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/req/request_confirm_order.json) | [response_confirm_order](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_confirm_order.json)
| GET   | /week1/orders/{id} | get ข้อมูลรายการคำสั่งซื้อสินค้าจาก order id (summary) | - | [response_find_order_by_id](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/resp/response_order_find_by_id.json)


### อธิบายลำดับการเรียกใช้ APIs 