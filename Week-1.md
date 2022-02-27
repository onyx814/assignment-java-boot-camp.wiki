# E-commerce System Flow

![e-commerce system flow](https://github.com/onyx814/assignment-java-boot-camp/blob/week1/e-commerce%20system%20flow.jpg)# 

## อธิบาย flow การทำงาน
 1. เมื่อเข้าระบบมา (Load) จะเห็นสินค้าที่มีอยู่ในระบบทั้งหมด 5 รายการ ได้แก่ ตุ๊กตาน้องหมาบลูด๊อก, เสื้อตุ๊กตาน้องหมาบลูด๊อก, หมอนพิงหลัง แก้ออฟฟิตซินโดรม, หมอนข้างนุ่มนิ่ม และ ผ้าปูที่นอนเก็บความเย็น 5 ฟุต
2. เมื่อทำการค้นหา (search) สินค้า จากชื่อ เช่น คำว่า "ตุ๊กตา" จะเห็นสินค้าสองรายการ ได้แก่ ตุ๊กตาน้องหมาบลูด๊อกและเสื้อตุ๊กตาน้องหมาบลูด๊อก
3. กดเลือก (choose) ตุ๊กตาน้องหมาบลูด๊อก จะเห็นหน้าที่แสดงรายละเอียดของสินค้าตุ๊กตา ได้แก่ ชื่อ รายละเอียด และราคา
4. กดปุ่ม "ใส่ตะกร้า" (pick) เพื่อหยิบ ตุ๊กตาน้องหมาบลูด๊อก ที่ต้องการ ใส่ตะกร้าสินค้า
5. เมื่อได้สินค้าที่ต้องการในตะกร้า (basket) แล้ว จะเห็นรายละเอียดของสินค้า ที่เราเลือกไว้ในตะกร้า รวมทั้งราคาของตุ๊กตาน้องหมาบลูด๊อก 
6. เมื่อตกลงที่จะซื้อ ตุ๊กตาน้องหมาบลูด๊อก นี้แล้ว กดปุ่ม "ชำระค่าสินค้า" (checkout)
7. ใช้ที่อยู่หลักเป็นที่อยู่ในการจัดส่งสินค้า แล้วกดปุ่ม "ดำเนินการต่อ" (shipping)
8. หลังจากกดปุ่ม "ดำเนินการต่อ" แล้ว ก็จะมาเลือกวิธีการชำระเงิน (payment) ในที่นี้ มีอยู่ 3 อย่าง คือ เคาน์เตอร์เซอร์วิส, เก็บเงินปลายทาง, บัตรเครดิตหรือบัตรเดบิต 
9. หลังจากเลือกวิธีชำระเงิน คือ เก็บเงินปลายทาง จึง กดปุ่ม "สั่งซื้อสินค้า" ในขั้นตอนสุดท้าย (payment transaction)
10. หลังจากกดปุ่มจะได้ "ใบแจ้งการชำระเงิน"(order) แสดงว่า คำสั่งซื้อนี้ได้ถูกสร้างขึ้นแล้วแต่ยังไม่สำเร็จ เพราะยังไม่ได้ชำระเงิน จากการจ่ายเงินปลายทางเมื่อสินค้าไปถึงยังที่อยู่ที่ได้ระบุไว้ 
11. การทำงานของ flow ได้จบถึงตรงนี้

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
