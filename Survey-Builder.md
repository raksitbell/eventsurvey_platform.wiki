# Survey Builder

ผู้จัดงานอาจต้องการให้ผู้เข้าร่วมตอบแบบสอบถามเฉพาะช่วง 10:00–12:00 เปิด `/form/survey` เพื่อกำหนดคำถามและช่วงเวลา หน้านี้ใช้ Builder ตัวเดียวกับ Registration โดยส่งชนิด `survey` กติกาหลักด้านล่างยึด `dev` ที่ `b0e0296` ส่วนข้อยกเว้นหลังงานจบระบุสาขาไว้ตรงกรณี [จุดเปิด Survey Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/form/survey/page.tsx#L1-L7) · [จุดเปิด Builder จาก Event Setup บนสาขาฟีเจอร์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/forms/SetupFormBuilder.tsx#L12-L28)

## กติกาและลำดับงาน

ผู้ที่มีสิทธิ์จัดการฟอร์มของอีเวนต์แก้เนื้อหาใน Draft ได้ เมื่อกดตั้งเวลา Builder บันทึก Draft ล่าสุดก่อนส่ง `PATCH /api/event/forms/[id]/status` ฟอร์มต้องมีเวลาเปิดหรือเวลาปิดอย่างน้อยหนึ่งค่า มีอย่างน้อยหนึ่งคำถาม มีชื่อทั้งไทยและอังกฤษ และมีตัวเลือกสำหรับคำถามแบบเลือก เมื่ออยู่ใน `scheduled` ผู้ดูแลย้อนไป Draft เพื่อแก้เนื้อหาได้ ส่วนการเปลี่ยนเป็น `open` หรือ `closed` เป็นหน้าที่ของงานตามเวลา หรือ cron [ลำดับบันทึกและตั้งเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L613-L648) · [การตรวจสิทธิ์ใน Status API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/forms/%5Bid%5D/status/route.ts#L40-L61) · [เงื่อนไขก่อนตั้งเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1535-L1552) · [การตรวจเนื้อหาฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/forms.ts#L230-L253) · [กติกาสถานะ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L5-L51)

กติกาชื่อสองภาษาใช้กับข้อมูลที่บันทึกแล้ว ถ้าผู้ดูแลใช้ภาษาไทยอย่างเดียว Builder จะส่งชื่อไทยให้ทั้งสองฟิลด์ ตัวตรวจคำถามแบบเลือกนับตัวเลือกจากชุด `label.en[0].choices.en` [การเตรียมชื่อและตัวเลือกตามภาษา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L446-L489) · [ฟิลด์ที่ตัวตรวจความพร้อมใช้](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/forms.ts#L230-L253)

```mermaid
stateDiagram-v2
    state "Draft" as Draft
    state "Scheduled" as Scheduled
    state "Open" as Open
    state "Closed" as Closed
    Draft --> Scheduled: ผู้ดูแลตั้งเวลาและผ่านการตรวจ
    Scheduled --> Draft: ผู้ดูแลยกเลิกการตั้งเวลา
    Scheduled --> Open: cron พบว่าถึงเวลาเปิดและยังไม่เข้าเงื่อนไขปิด
    Scheduled --> Closed: cron พบว่าถึงเวลาปิดหรืออีเวนต์ปิด
    Open --> Closed: cron พบว่าถึงเวลาปิดหรืออีเวนต์ปิด
```

Status API รับ `scheduled → scheduled` เพื่อปรับเวลาได้เมื่อผ่านการตรวจ ส่วนปุ่มใน Builder ของฟอร์มที่ตั้งเวลาแล้วจะส่งกลับไป `draft` [กติกาแก้เวลาโดยคงสถานะเดิม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L13-L30) · [สถานะปลายทางที่ปุ่มใน Builder เลือก](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L628-L646)

## โครงสร้างข้อมูล

`FormRecord` มี `id`, `eventId`, `status`, `opensAt`, `closesAt` และเนื้อหาสองภาษา Mock API เก็บสถานะและเวลาในฟิลด์ `status`, `opens_at`, `closes_at` การอ่านฟอร์มใช้สถานะที่บันทึกไว้ งาน cron จึงเป็นขั้นที่เขียนสถานะใหม่เมื่อถึงเงื่อนไข หากฟอร์มมีเวลาอย่างน้อยหนึ่งฝั่ง ตัวคำนวณใช้คู่เวลาของฟอร์มนั้น ถ้าฟอร์มไม่มีเวลาทั้งคู่จึงย้อนไปอ่านช่วงเวลาของอีเวนต์ [ข้อมูลที่ Builder รับ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/form.ts#L101-L114) · [การบันทึกสถานะ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1554-L1569) · [การอ่านสถานะและเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L60-L88)

## อัลกอริทึมเปลี่ยนสถานะตามเวลา

สำหรับฟอร์ม `scheduled` บน `dev` cron ตรวจการปิดอีเวนต์และเวลาปิดฟอร์มก่อนตรวจเวลาเปิด เช่น ฟอร์มกำหนด 10:00–12:00 หากรอบแรกที่ cron ทำงานคือ 12:00 ฟอร์มจะเข้าสู่ `closed` ได้เลย หาก cron ทำงานตอน 10:00 ขณะที่อีเวนต์ยังเปิด ฟอร์มจะเข้าสู่ `open` จากนั้นรอบที่ถึงเวลาปิดจะเปลี่ยนเป็น `closed` งานเดียวกันจำอีเวนต์ที่โหลดแล้วใน `Map` ตาม Event ID เพื่อให้ฟอร์มของอีเวนต์เดียวกันใช้ข้อมูลชุดเดียวกันในรอบนั้น [ลำดับตรวจขอบเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L95-L118) · [การไล่ฟอร์มและเขียนสถานะ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1577-L1618)

บน `feature/event-setup` ที่ `e38704a` หาก Survey มีเวลาปิดของตัวเองและยังไม่ถึงเวลานั้น การปิดอีเวนต์อย่างเดียวจะยังไม่ทำให้ cron ปิด Survey สมมติอีเวนต์ปิด 11:00 แต่ Survey ปิด 12:00 สาขานี้ให้ Survey ที่เปิดอยู่คงสถานะ `open` ในช่วงที่เหลือ ส่วน `dev` ที่อ้างข้างต้นให้ cron ปิดเมื่อพบว่าอีเวนต์ปิดแล้ว [ข้อยกเว้นบนสาขาฟีเจอร์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/forms/lifecycle.ts#L100-L133)

ถ้า Survey ที่ตั้งเวลาแล้วมีเฉพาะเวลาปิด ตัวคำนวณจะได้ `opensAt = null` และ cron ไม่มีเงื่อนไขเปลี่ยนเป็น `open` เมื่อถึงเวลาปิดจึงเปลี่ยนจาก `scheduled` เป็น `closed` ได้โดยตรง [การเลือกช่วงเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L70-L88) · [เงื่อนไขเปิดและปิด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L103-L112)

อ่านต่อ [Registration Builder](Registration-Builder) · [Form Preview](Form-Preview) · [Event Setup](Event-Setup)
