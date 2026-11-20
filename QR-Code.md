# QR Code

เจ้าของอีเวนต์เปิด `/event/qr` เพื่อคัดลอกลิงก์ของงานและดาวน์โหลด QR ของแต่ละฟอร์ม เช่น ภาพสำหรับ Registration อาจพาไปยัง `https://events.example/event/data-workshop/register` เมื่อสแกน ผู้เข้าร่วมจะได้รับผลตามกติกาของฟอร์มในเวลาที่เปิดลิงก์ หน้านี้อ้างอิง `main@efdb0e5` [หน้าแชร์ลิงก์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/qr/PublishedQrPanel.tsx#L251-L276) · [สถานะเมื่อเปิดปลายทาง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L454-L478)

## ลิงก์ใดแชร์ได้

| ขั้น | กติกา |
| --- | --- |
| เปิดหน้าสรุป | หน้าจอแสดงสรุปเมื่อพบ publication ใน workspace, พบ receipt เก่าตามเงื่อนไขของเบราว์เซอร์ หรืออีเวนต์มีสถานะ open หรือ closed จากนั้นหน้าจอของ event owner จะเรียก API ขอ URL |
| สร้างลิงก์งาน | บริการตรวจว่าเป็นบัญชี event owner ที่ยังใช้งานและได้รับมอบหมายงาน ตรวจ origin และ slug ที่ชี้ไปยังงานเดียว อีเวนต์ต้องอยู่ในสถานะ scheduled, open หรือ closed สำหรับงาน scheduled ที่ยังไม่มี snapshot ต้องมีอย่างน้อยหนึ่งฟอร์มที่แชร์ได้ |
| สร้างลิงก์ฟอร์ม | ฟอร์มต้องเปิดใช้ มีชื่อและคำถาม ถ้างานมี snapshot บริการจับคู่ ID ใน snapshot กับชนิดฟอร์มและแถวที่ยังใช้งานได้ งาน Private ต้องมีข้อมูลสิทธิ์ที่เผยแพร่ครบ เจ้าของสามารถแจก QR ล่วงหน้าได้ การตรวจ Whitelist หลักฐานลงทะเบียน และสถานะรับคำตอบเกิดที่ปลายทาง |

[เงื่อนไขแสดงหน้าสรุป](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/qr/PublishedQrPanel.tsx#L282-L316) · [บัญชีที่แชร์ได้](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L255-L277) · [การตรวจอีเวนต์และผลลัพธ์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L288-L316) · [กติกา snapshot และฟอร์มเดิม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L94-L129) · [เงื่อนไข Private และตารางเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L135-L165)

## ตั้งแต่เปิดหน้าแชร์ถึงดาวน์โหลด

```mermaid
sequenceDiagram
    participant P as หน้า QR ของเจ้าของอีเวนต์
    participant B as Next.js BFF
    participant M as Mock API
    P->>B: ขอ share-links
    B->>M: ตรวจบัญชี อีเวนต์ และฟอร์ม
    B-->>P: ส่งผลตามสิทธิ์และข้อมูลที่แชร์ได้
    opt มีลิงก์ของฟอร์ม
        P->>B: ขอ QR เพื่อแสดงหรือดาวน์โหลด
        B->>M: ตรวจสิทธิ์และลิงก์อีกครั้ง
        B-->>P: ส่ง PNG หรือแจ้งข้อผิดพลาด
    end
```

ผลจาก `share-links` มี `links.event`, `links.registration`, `links.survey` และ `windows` ของแต่ละฟอร์ม ถ้าลิงก์ฟอร์มเป็น `null` หน้าจอข้ามการ์ดนั้น หากมีลิงก์ หน้า QR ขอภาพผ่าน `GET /api/event/share-links/qr?kind=registration` หรือ `kind=survey` โดยตรวจ session และ role ก่อนตรวจชนิดฟอร์ม ชนิดที่ไม่รองรับได้ `400` และฟอร์มที่ไม่มี URL ให้แชร์ได้ `404` คำขอ `download=1` เพิ่ม header สำหรับดาวน์โหลด PNG [การเลือกการ์ด](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/qr/PublishedQrPanel.tsx#L251-L276) · [Route สร้าง QR](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/api/event/share-links/qr/route.ts#L10-L43)

ระบบสร้าง URL จาก slug และ origin ที่ตั้งค่าด้วย `APP_URL` หรือ `NEXT_PUBLIC_APP_URL` ใน development รองรับ HTTP แบบ loopback ส่วนโดเมนสำหรับแชร์ใช้ HTTPS QR ใช้ error correction ระดับ M ขอบ 4 หน่วย สเกล 12 สำหรับไฟล์ PNG และ 6 สำหรับ Data URL บนหน้าผู้เข้าร่วม [การเลือก origin](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/share-links.ts#L6-L43) · [ตัวเลือกสร้าง QR](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/share-qr.ts#L3-L14)

อ่านต่อ [Participant](Participant) · [Event Setup](Event-Setup) · [LCD](LCD)
