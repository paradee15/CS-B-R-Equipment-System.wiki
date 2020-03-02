# User Story ใบที่ 1
## As an admin, I want to maintain the list of equipments and tools in the department. So that, I can keep the information up-to-date.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่ออินเตอร์เน็ตของมหาวิทยาลัยขอนแก่น (กรณีที่จะเข้าใช้งานจากภายนอกมหาวิทยาลัย จะต้องทำการเชื่อมต่อ VPN ของมหาวิทยาลัยก่อน)
2. เข้าไปยังหน้าแสดงรายการอุปกรณ์ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments(refine)/admin-home.php
3. สามารถดูรายละเอียดรายการอุปกรณ์ เพิ่ม และจัดการอุปกรณ์ต่าง ๆ เช่น Change, Delete เป็นต้น 
![EquipmentsList(New)_2](https://user-images.githubusercontent.com/56042624/75702236-b01b4780-5ce7-11ea-8fa0-84b21ab69594.png)

3.1 การเพิ่มรายการอุปกรณ์
ให้กดปุ่ม + Add New Equipment ![EquipmentsListAdd(New)](https://user-images.githubusercontent.com/56042624/75702411-07211c80-5ce8-11ea-9327-5a56e4465b72.png)


ระบบจะพามายังหน้าสำหรับการเพิ่มอุปกรณ์ ให้ทำการกรอกข้อมูลรายละเอียดต่าง ๆ ให้ครบ แล้วกดปุ่ม Add
![AddNew_2](https://user-images.githubusercontent.com/56042624/75703382-f2458880-5ce9-11ea-8ff3-20d3e0b1b0cb.png)

อุปกรณ์จะถูกเพิ่มเข้ามาในฐานข้อมูล


3.2 การ Lock อุปกรณ์
ให้ทำการกดปุ่ม Lock หรือ Unlock เพื่อเปลี่ยนแปลงสถานะการล็อค
![](https://scontent.fbkk5-7.fna.fbcdn.net/v/t1.15752-9/86467228_1522464621254888_911018398056448_n.png?_nc_cat=107&_nc_ohc=dNs854Z64F4AX8K_lqF&_nc_ht=scontent.fbkk5-7.fna&oh=79650729b504c7a79d973990e3c60f58&oe=5EFCF451)


3.3 การลบรายการอุปกรณ์
ให้ทำการกดปุ่ม Delete เพื่อลบอุปกรณ์ที่ต้องการจะลบ
![](https://scontent.fbkk5-7.fna.fbcdn.net/v/t1.15752-9/86757080_2559751234279628_3586599344893067264_n.png?_nc_cat=107&_nc_ohc=TugODVWt5m4AX9JWy0T&_nc_ht=scontent.fbkk5-7.fna&oh=d46286f5e5922e4524c1bdf1da88dee3&oe=5EC1225E)


ระบบจะทำการลบข้อมูลอุปกรณ์ออกจากฐานข้อมูล

# User Story ใบที่ 2
## As an admin, I want to change the status of each equipment/tool. So that, I can keep track on my to do list.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่อ VPN ของมหาวิทยาลัยขอนแก่น
2. เข้าไปยังหน้าแสดงรายการอุปกรณ์ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments/ 
3. สามารถจัดการเปลี่ยนแปลง (Update) สถานะของอุปกรณ์ได้ เช่น Available, Unavailable เป็นต้น
ซึ่งสามารถเปลี่ยนแปลงสถานะของอุปกรณ์ได้ โดยการกดปุ่ม Change ที่อุปกรณ์ที่ต้องการจะเปลี่ยนสถานะ
![EquipmentsListChange](https://user-images.githubusercontent.com/56042624/75705586-405c8b00-5cee-11ea-801f-a64482fdd950.png)


ระบบจะพามายังหน้าสำหรับเปลี่ยนสถานะ ให้ทำการเลือกสถานะที่ต้องการเปลี่ยนแปลง แล้วกดปุ่ม Change
![](https://scontent.fbkk5-6.fna.fbcdn.net/v/t1.15752-9/87039371_2679182255513504_1951601751681400832_n.png?_nc_cat=101&_nc_ohc=sSCpprDdZSEAX-OUhnk&_nc_ht=scontent.fbkk5-6.fna&oh=e607086d133fe714bb089b96f0277b35&oe=5EBE5691)

เมื่อกดปุ่ม Change สถานะก็จะเปลี่ยน

# Data Dictionary
![](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.15752-9/84397511_125818532145623_3962083270153207808_n.png?_nc_cat=103&_nc_ohc=MnTEZnVJmWoAX9m-YXs&_nc_ht=scontent.fbkk5-4.fna&oh=54cfa90e47d159b69447f86bd0e15784&oe=5EBE38C8)
