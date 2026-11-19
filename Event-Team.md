# Event Team

ผู้ดูแลอีเวนต์เปิด `/event/team` เพื่อดูสมาชิก เชิญผู้ช่วย ปรับสิทธิ์ หรือนำสมาชิกออก หน้านี้อ้างสาขา `feature/event-setup` commit `e38704a` หน้าเว็บโหลดรายการผ่าน BFF และอ่านใหม่หลังเชิญ แก้สิทธิ์ หรือนำสมาชิกออกสำเร็จ [หน้า Event Team](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/%5Blocale%5D/%28event%29/event/team/page.tsx#L46-L92)

## กติกา

- การอ่านรายการใช้ Event ID จาก workspace ของบัญชีใน session ถ้าไม่มี workspace จะตอบ `404` ส่วนรายการที่อ่านได้มีเฉพาะบัญชีประเภท `event_user` ในอีเวนต์นั้นที่ยังไม่ถูกนำออก จึงรวมทั้ง Event Admin และผู้ช่วยที่รอรับคำเชิญ
- การเปลี่ยนทีมต้องมี `manage_sub_user` ภายในอีเวนต์เดียวกัน หาก Platform Admin เข้ามาในฐานะบัญชีอื่นผ่าน impersonation จะเห็นทีมในโหมดอ่าน
- การแก้สิทธิ์ต้องเลือกสมาชิกในอีเวนต์เดียวกันที่ยังไม่ถูกนำออกและไม่มี `manage_sub_user` สำหรับการนำออก API ตรวจขอบเขตของบัญชีและปฏิเสธการนำตัวเองออก ส่วนหน้าทีมซ่อนปุ่มแก้สิทธิ์และปุ่มนำออกสำหรับรายการของ Event Admin

[อ่านและเชิญสมาชิก](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/sub-users/route.ts#L13-L57) · [กฎแก้สิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L172-L200) · [กฎนำสมาชิกออก](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L462-L489) · [ปุ่มจัดการในตาราง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/team/SubUsersTable.tsx#L208-L230)

## ลำดับงาน

```mermaid
flowchart TD
    A["เปิด Event Team"] --> B{"ผ่านการตรวจ session และมี workspace?"}
    B -->|ไม่ผ่านหรือไม่มี workspace| X["ตอบข้อผิดพลาด"]
    B -->|ผ่าน| C["โหลดสมาชิก Role และรายการสิทธิ์"]
    C --> D["จับคู่ข้อมูลด้วย Role ID"]
    D --> E["ส่งรายชื่อและตัวบอกสิทธิ์จัดการ"]
    E --> F{"คำขอเปลี่ยนทีมผ่านการตรวจสิทธิ์?"}
    F -->|ผ่าน| G["ตรวจข้อมูลและดำเนินการ"]
    F -->|สิทธิ์ไม่พอหรือ impersonate| H["ปฏิเสธคำขอ"]
    G -->|สำเร็จ| I["หน้าเว็บโหลดรายชื่อใหม่"]
    G -->|ข้อมูลหรือการบันทึกมีปัญหา| H
```

ระบบจัดกลุ่มรายการสิทธิ์ก่อนประกอบข้อมูลสมาชิก จึงใช้ข้อมูล Role ชุดเดียวกันได้ทั้งตารางและหน้าต่างแก้สิทธิ์ เมื่อเชิญผู้ช่วยสำเร็จแต่ส่งอีเมลไม่ได้ หน้าทีมใช้ค่า `inviteSent` เพื่อแสดงสถานะการส่งแยกจากการบันทึกคำเชิญ [การทำรายการสมาชิก](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L85-L145) · [สถานะหลังเชิญ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/%5Blocale%5D/%28event%29/event/team/page.tsx#L71-L92)

## โครงสร้างข้อมูลและวิธีประกอบรายชื่อ

สมาชิกเชื่อมกับอีเวนต์ผ่าน `event_id` และอาจมี `role_id` ชี้ไปยัง Role บริการสร้าง `rolesById` สำหรับ Role ของงานและ `permsByRole` สำหรับกลุ่ม permission codes โดยเก็บไว้ใน `Map` คนละตัว จากนั้นเดินรายชื่อสมาชิกหนึ่งรอบเพื่อเติมชื่อ Role, เมทริกซ์สิทธิ์ และสถานะลงใน `EventSubUserItem` ที่ส่งให้หน้าเว็บ [การจัดกลุ่มสิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L29-L39) · [การจับคู่สมาชิกกับ Role](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L97-L145) · [ชนิดข้อมูล](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/types/event/permissions.ts#L28-L46)

ตัวอย่างสมมติ สมาชิก `U2` มี Role `R3` ของอีเวนต์ `E1` บริการใช้ `R3` ดึงชื่อบทบาทและสิทธิ์ของสมาชิก ถ้าเจ้าของงานที่ผ่านการตรวจสิทธิ์ส่งคำขอนำ `U2` ออก ระบบเปลี่ยนสถานะเป็น `removed` และเก็บเวลาใน `removed_at` คำขอซ้ำจากเจ้าของอีเวนต์เดิมจะสำเร็จโดยข้ามการเขียนครั้งที่สอง เพราะพบว่าบัญชีถูกนำออกแล้ว คุณสมบัตินี้เรียกว่า **idempotency** สำหรับการเปลี่ยนสถานะรายการเดิม [การนำสมาชิกออก](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/sub-users.ts#L462-L489) · [เทสต์การนำออกซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/tests/event-sub-users.cjs#L90-L104)

อ่านต่อ [Add Event Admin](Add-Event-Admin) · [Role Permissions](Role-Permissions) · [User Activity](User-Activity)
