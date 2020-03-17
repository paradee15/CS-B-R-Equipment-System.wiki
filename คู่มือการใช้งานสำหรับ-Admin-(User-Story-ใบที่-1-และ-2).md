# User Story ใบที่ 1
## As an admin, I want to maintain the list of equipments and tools in the department. So that, I can keep the information up-to-date.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่ออินเตอร์เน็ตของมหาวิทยาลัยขอนแก่น (กรณีที่จะเข้าใช้งานจากภายนอกมหาวิทยาลัย จะต้องทำการเชื่อมต่อ VPN ของมหาวิทยาลัยก่อน)
2. เข้าไปยังหน้าแสดงรายการอุปกรณ์ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments(refine)/admin-home.php
3. สามารถดูรายละเอียดรายการอุปกรณ์ เพิ่ม และจัดการอุปกรณ์ต่าง ๆ เช่น Edit, Delete เป็นต้น 
![EquipmentsList](https://user-images.githubusercontent.com/56042624/76873075-df14ea00-689f-11ea-8968-e2e88bf72180.png)

เมื่อเลื่อน scroll bar ที่อยู่ด้านล่างของตารางไปทางขวาก็จะเจอปุ่ม Chang, Edit และ Delete
![EquipmentsList_3](https://user-images.githubusercontent.com/56042624/76874637-0b316a80-68a2-11ea-9b4d-ea0b83e9f601.png)

3.1 การเพิ่มรายการอุปกรณ์
ให้กดปุ่ม + Add New Equipment ![EquipmentsListAdd(New)_2](https://user-images.githubusercontent.com/56042624/75773217-076cf680-5d80-11ea-86a4-747f7978dcd5.png)


ระบบจะพามายังหน้าสำหรับการเพิ่มอุปกรณ์ ให้ทำการกรอกข้อมูลรายละเอียดต่าง ๆ ให้ครบ แล้วกดปุ่ม Add
![AddNewEquipment](https://user-images.githubusercontent.com/56042624/75786794-650d3d00-5d98-11ea-8088-cf3cf3465435.png)

อุปกรณ์จะถูกเพิ่มเข้ามาในฐานข้อมูล


3.2 การเพิ่มประเภทอุปกรณ์
ให้กดปุ่ม + Add New Equipment Type
![EquipmentsListAddType](https://user-images.githubusercontent.com/56042624/75773860-4cddf380-5d81-11ea-84f1-3e42d9fc348c.png)

ระบบจะพามายังหน้าสำหรับการเพิ่มประเภทอุปกรณ์ ให้ทำการกรอกชื่อประเภทอุปกรณ์ให้เรียบร้อย แล้วกดปุ่ม Add

![AddNewEquipmentType3](https://user-images.githubusercontent.com/56042624/75772503-a85ab200-5d7e-11ea-8817-25bcb82c425a.png)

ประเภทอุปกรณ์จะถูกเพิ่มเข้ามาในฐานข้อมูล

3.3 การแก้ไขประเภทอุปกรณ์
ให้กดปุ่ม + Edit Equipment Type
![EquipmentsListEditType](https://user-images.githubusercontent.com/56042624/75773553-b9a4be00-5d80-11ea-8174-143fe490cbb0.png)

ระบบจะพามายังหน้าสำหรับแสดงรายละเอียดของประเภทอุปกรณ์ ได้แก่ รหัสประเภทอุปกรณ์ ชื่อประเภทอุปกรณ์ และการจัดการอุปกรณ์(ปุ่ม Edit, ปุ่ม Delete)

![EditEquipmentType2](https://user-images.githubusercontent.com/56042624/75712102-01343700-5cfa-11ea-8ea4-066bccbf4f88.png)

 3.3.1 การแก้ไขประเภทอุปกรณ์ เมื่อกดปุ่ม Edit

![EditEquipmentTypeEdit](https://user-images.githubusercontent.com/56042624/75710323-f3c97d80-5cf6-11ea-9590-708bd6fe4de2.png)

ระบบจะพาไปยังหน้าสำหรับแก้ไขประเภทอุปกรณ์ ให้ทำแก้ไขข้อมูลให้เรียบร้อย แล้วกดปุ่ม Edit
![EditEquipmentTypeEdit2](https://user-images.githubusercontent.com/56042624/75710616-781c0080-5cf7-11ea-910d-18e570363e08.png)

ประเภทอุปกรณ์จะถูกแก้ไขเข้ามาในฐานข้อมูล

 3.3.2 การลบประเภทอุปกรณ์ เมื่อกดปุ่ม Delete

![EditEquipmentTypeDelete](https://user-images.githubusercontent.com/56042624/75710963-22942380-5cf8-11ea-863f-affe6ac67747.png)

ระบบจะทำการลบข้อมูลอุปกรณ์ออกจากฐานข้อมูล



3.4 การแก้ไขรายละเอียดอุปกรณ์
ให้กดปุ่ม Edit ![EquipmentsListEdit_2](https://user-images.githubusercontent.com/56042624/75774316-5156dc00-5d82-11ea-82f7-a697c219b994.png)

ระบบจะพาไปยังหน้าสำหรับแก้ไขรายละเอียดอุปกรณ์ ให้ทำแก้ไขรายละเอียดข้อมูลให้เรียบร้อย แล้วกดปุ่ม Edit
![EditEquipment2](https://user-images.githubusercontent.com/56042624/75787518-6b4fe900-5d99-11ea-828e-9ed9e75d99f9.png)

ระบบจะทำการแก้ไขรายละเอียดข้อมูลอุปกรณ์ในฐานข้อมูล

3.5 การลบรายการอุปกรณ์
ให้ทำการกดปุ่ม Delete เพื่อลบอุปกรณ์ที่ต้องการจะลบ
![EquipmentsListDelete_2](https://user-images.githubusercontent.com/56042624/75774320-5451cc80-5d82-11ea-98c1-4a011cbc9feb.png)


ระบบจะทำการลบข้อมูลอุปกรณ์ออกจากฐานข้อมูล

# User Story ใบที่ 2
## As an admin, I want to change the status of each equipment/tool. So that, I can keep track on my to do list.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่อ VPN ของมหาวิทยาลัยขอนแก่น
2. เข้าไปยังหน้าแสดงรายการอุปกรณ์ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments(refine)/admin-home.php
3. สามารถจัดการเปลี่ยนแปลง (Update) สถานะของอุปกรณ์ได้ ดังนี้ Available, Unavailable, Identifying, Fixing, Borrowed, Overdue, Locked (Locked คือการล็อคอุปกรณ์ไว้ไม่ให้ใครสามารถยืมได้ ในกรณีที่สาขาต้องใช้)

ซึ่งสามารถเปลี่ยนแปลงสถานะของอุปกรณ์ได้ โดยการกดปุ่ม Change ที่อุปกรณ์ที่ต้องการจะเปลี่ยนสถานะ
![EquipmentsListChange_2](https://user-images.githubusercontent.com/56042624/75774332-59168080-5d82-11ea-830f-329b8d9b588b.png)


ระบบจะพามายังหน้าสำหรับเปลี่ยนสถานะ ให้ทำการเลือกสถานะที่ต้องการเปลี่ยนแปลง แล้วกดปุ่ม Change
![StatusChange3](https://user-images.githubusercontent.com/56042624/75774820-56685b00-5d83-11ea-9422-504ad316b703.png)

![StatusChangeChange2](https://user-images.githubusercontent.com/56042624/75774824-59634b80-5d83-11ea-9d9f-70e3506ce8b7.png)

เมื่อกดปุ่ม Change สถานะก็จะเปลี่ยน

# Data Dictionary

![equipmentdata](https://user-images.githubusercontent.com/56042624/76871103-3796b800-689d-11ea-9b00-51019a5bd958.png)

![2](https://user-images.githubusercontent.com/56042624/76871949-521d6100-689e-11ea-9b2f-da1d423bdf96.png)

![3](https://user-images.githubusercontent.com/56042624/76871959-56e21500-689e-11ea-8da7-b346f556ee22.png)
