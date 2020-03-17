# User Story ใบที่ 1
## As an admin, I want to maintain the list of equipments and tools in the department. So that, I can keep the information up-to-date.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่ออินเตอร์เน็ตของมหาวิทยาลัยขอนแก่น (กรณีที่จะเข้าใช้งานจากภายนอกมหาวิทยาลัย จะต้องทำการเชื่อมต่อ VPN ของมหาวิทยาลัยก่อน)
2. เข้าไปยังหน้า Login ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments(refine)/index.php
จะปรากฏหน้า Login ขึ้นมา
![Login](https://user-images.githubusercontent.com/56042624/76878411-57cb7480-68a7-11ea-90c6-7421665a1437.png)
3. ให้ทำการ Login โดยใส่ Username และ Password ดังนี้ Username: admin@kku.ac.th  และ Password: admin แล้วกดปุ่ม Login เพื่อเข้าสู่บทบาทของ Admin
4. เมื่อ Login เข้ามาแล้วจะสามารถดูรายละเอียดรายการอุปกรณ์ เพิ่ม และจัดการอุปกรณ์ต่าง ๆ เช่น Edit, Delete เป็นต้น 
![EquipmentsList](https://user-images.githubusercontent.com/56042624/76873075-df14ea00-689f-11ea-8968-e2e88bf72180.png)

เมื่อเลื่อน scroll bar ที่อยู่ด้านล่างของตารางไปทางขวาก็จะเจอปุ่ม Chang, Edit และ Delete
![EquipmentsList_3](https://user-images.githubusercontent.com/56042624/76874637-0b316a80-68a2-11ea-9b4d-ea0b83e9f601.png)

4.1 การเพิ่มรายการอุปกรณ์
ให้กดปุ่ม + Add New Equipment ![AddNewEquipment](https://user-images.githubusercontent.com/56042624/76875459-2781d700-68a3-11ea-8f1a-e61628e08de7.png)


ระบบจะพามายังหน้าสำหรับการเพิ่มอุปกรณ์ ให้ทำการกรอกข้อมูลรายละเอียดต่าง ๆ ให้ครบ แล้วกดปุ่ม Add
![AddNewEquipment](https://user-images.githubusercontent.com/56042624/75786794-650d3d00-5d98-11ea-8088-cf3cf3465435.png)

อุปกรณ์จะถูกเพิ่มเข้ามาในฐานข้อมูล


4.2 การเพิ่มประเภทอุปกรณ์
ให้กดปุ่ม + Add New Equipment Type
![AddEditEquipmentType](https://user-images.githubusercontent.com/56042624/76876071-fb1a8a80-68a3-11ea-84ec-d5380ebb59ba.png)

ระบบจะพามายังหน้าสำหรับการเพิ่มประเภทอุปกรณ์ ให้ทำการกรอกชื่อประเภทอุปกรณ์ให้เรียบร้อย แล้วกดปุ่ม Add

![AddNewEquipmentType3](https://user-images.githubusercontent.com/56042624/75772503-a85ab200-5d7e-11ea-8817-25bcb82c425a.png)

ประเภทอุปกรณ์จะถูกเพิ่มเข้ามาในฐานข้อมูล

4.3 การแก้ไขประเภทอุปกรณ์
ให้กดปุ่ม + Edit Equipment Type
![EditEquipmentType_2](https://user-images.githubusercontent.com/56042624/76875950-d1f9fa00-68a3-11ea-9109-f95ee56bd79a.png)

ระบบจะพามายังหน้าสำหรับแสดงรายละเอียดของประเภทอุปกรณ์ ได้แก่ รหัสประเภทอุปกรณ์ ชื่อประเภทอุปกรณ์ และการจัดการอุปกรณ์(ปุ่ม Edit, ปุ่ม Delete)

![EditEquipmentType2](https://user-images.githubusercontent.com/56042624/75712102-01343700-5cfa-11ea-8ea4-066bccbf4f88.png)

 4.3.1 การแก้ไขประเภทอุปกรณ์ เมื่อกดปุ่ม Edit

![EditEquipmentTypeEdit](https://user-images.githubusercontent.com/56042624/75710323-f3c97d80-5cf6-11ea-9590-708bd6fe4de2.png)

ระบบจะพาไปยังหน้าสำหรับแก้ไขประเภทอุปกรณ์ ให้ทำแก้ไขข้อมูลให้เรียบร้อย แล้วกดปุ่ม Edit
![EditEquipmentTypeEdit2](https://user-images.githubusercontent.com/56042624/75710616-781c0080-5cf7-11ea-910d-18e570363e08.png)

ประเภทอุปกรณ์จะถูกแก้ไขเข้ามาในฐานข้อมูล

 4.3.2 การลบประเภทอุปกรณ์ เมื่อกดปุ่ม Delete

![EditEquipmentTypeDelete](https://user-images.githubusercontent.com/56042624/75710963-22942380-5cf8-11ea-863f-affe6ac67747.png)

ระบบจะทำการลบข้อมูลอุปกรณ์ออกจากฐานข้อมูล



4.4 การแก้ไขรายละเอียดอุปกรณ์
ให้กดปุ่ม Edit ![edit](https://user-images.githubusercontent.com/56042624/76876331-5cdaf480-68a4-11ea-8899-b9a82600254f.png)

ระบบจะพาไปยังหน้าสำหรับแก้ไขรายละเอียดอุปกรณ์ ให้ทำแก้ไขรายละเอียดข้อมูลให้เรียบร้อย แล้วกดปุ่ม Edit
![EditEquipment2](https://user-images.githubusercontent.com/56042624/75787518-6b4fe900-5d99-11ea-828e-9ed9e75d99f9.png)

ระบบจะทำการแก้ไขรายละเอียดข้อมูลอุปกรณ์ในฐานข้อมูล

4.5 การลบรายการอุปกรณ์
ให้ทำการกดปุ่ม Delete เพื่อลบอุปกรณ์ที่ต้องการจะลบ
![delete](https://user-images.githubusercontent.com/56042624/76876334-5ea4b800-68a4-11ea-8b18-c3a4d35e7a92.png)


ระบบจะทำการลบข้อมูลอุปกรณ์ออกจากฐานข้อมูล

# User Story ใบที่ 2
## As an admin, I want to change the status of each equipment/tool. So that, I can keep track on my to do list.
คู่มือผู้ใช้สำหรับ Admin
1. ทำการเชื่อมต่อ VPN ของมหาวิทยาลัยขอนแก่น
2. เข้าไปยังหน้า Login ที่ URL: http://10.199.66.227/SoftEn2020/Sec02/2nd%20Group/cs-equipments(refine)/index.php
จะปรากฏหน้า Login ขึ้นมา
![Login](https://user-images.githubusercontent.com/56042624/76878411-57cb7480-68a7-11ea-90c6-7421665a1437.png)
3. ให้ทำการ Login โดยใส่ Username และ Password ดังนี้ Username: admin@kku.ac.th  และ Password: admin แล้วกดปุ่ม Login เพื่อเข้าสู่บทบาทของ Admin
4. สามารถจัดการเปลี่ยนแปลง (Update) สถานะของอุปกรณ์ได้ ดังนี้ Available, Unavailable, Identifying, Fixing, Borrowed, Overdue, Locked (Locked คือการล็อคอุปกรณ์ไว้ไม่ให้ใครสามารถยืมได้ ในกรณีที่สาขาต้องใช้)

ซึ่งสามารถเปลี่ยนแปลงสถานะของอุปกรณ์ได้ โดยการกดปุ่ม Change ที่อุปกรณ์ที่ต้องการจะเปลี่ยนสถานะ
![Chang](https://user-images.githubusercontent.com/56042624/76876325-5a789a80-68a4-11ea-8fdf-a84351d58c48.png)

ระบบจะพามายังหน้าสำหรับเปลี่ยนสถานะ ให้ทำการเลือกสถานะที่ต้องการเปลี่ยนแปลง แล้วกดปุ่ม Change
![StatusChange3](https://user-images.githubusercontent.com/56042624/75774820-56685b00-5d83-11ea-9422-504ad316b703.png)

![StatusChangeChange2](https://user-images.githubusercontent.com/56042624/75774824-59634b80-5d83-11ea-9d9f-70e3506ce8b7.png)

เมื่อกดปุ่ม Change สถานะก็จะเปลี่ยน

# Data Dictionary

![equipmentdata](https://user-images.githubusercontent.com/56042624/76871103-3796b800-689d-11ea-9b00-51019a5bd958.png)

![2](https://user-images.githubusercontent.com/56042624/76871949-521d6100-689e-11ea-9b2f-da1d423bdf96.png)

![3](https://user-images.githubusercontent.com/56042624/76871959-56e21500-689e-11ea-8da7-b346f556ee22.png)
