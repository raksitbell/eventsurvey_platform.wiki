# LCD

ผู้จัดเปิด `/participant/display?layout=landscape` เพื่อตรวจการจัดหน้าด้วยข้อมูลตัวอย่างจากชุดคำแปล `participantDisplay` ใน `main@efdb0e5` ส่วนหน้าอีเวนต์ตาม slug ใช้คอมโพเนนต์แสดงผลชุดเดียวกันพร้อมรายละเอียด Branding และลิงก์จากเซิร์ฟเวอร์ งานเชื่อม route LCD แยกกับข้อมูลจริงและการตรวจ QR ทั้งสามรูปแบบติดตามใน [#62](https://github.com/raksitbell/eventsurvey_platform/issues/62) · [ข้อมูลตัวอย่างประจำ route](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L9-L27) · [ข้อมูลจากหน้าอีเวนต์จริง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L239-L252)

## Logic

หน้าจอเลือก `square` หรือ `landscape` จากพารามิเตอร์ `layout` ค่าอื่นและกรณีไม่ระบุจะใช้ `portrait` ตารางนี้เป็นขนาดผืนจอที่ใช้คำนวณสเกล ส่วนแบนเนอร์มีสัดส่วน 3:4, 1:1 หรือ 16:9 สำหรับ Portrait, Square และ Landscape ตามลำดับ [การอ่าน layout](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L9-L15) · [สัดส่วนแบนเนอร์และขนาดผืนจอ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/banner-layout.ts#L1-L16)

| Layout | ผืนงานกว้าง × สูง |
| --- | --- |
| Portrait | 1080 × 1920 |
| Square | 1080 × 1920 |
| Landscape | 1920 × 1080 |

## Flow

```mermaid
flowchart TD
    Route["อ่าน layout และข้อความแปล"] --> Canvas["เลือกขนาดผืนงาน"]
    Frame["ResizeObserver วัดพื้นที่ที่มี"] --> Measure{"มีความกว้างและความสูงแล้ว?"}
    Canvas --> Measure
    Measure -->|มี| Fit["ใช้สัดส่วนที่น้อยกว่าเป็นสเกล"]
    Measure -->|ยังไม่มี| Zero["ใช้สเกล 0"]
    Fit --> Screen["แสดงผืนงานด้วย CSS scale"]
    Zero --> Screen
```

คอมโพเนนต์ฝั่งเบราว์เซอร์ใช้ `ResizeObserver` รับขนาดพื้นที่เมื่อเริ่มแสดงและเมื่อกรอบเปลี่ยน จากนั้นส่งค่าที่คำนวณเป็น CSS custom property `--display-scale` ส่วนการจัดเนื้อหาภายในเป็นหน้าที่ของ `EventDisplay` ซึ่งเลือกการวาง Banner, ข้อมูลงาน และช่องตัวอย่าง QR ตาม layout [วัดขนาดและส่งค่าให้ CSS](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/participant/EventDisplayViewport.tsx#L12-L29) · [การเลือก QR ของจอ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/participant/EventDisplayQr.tsx#L25-L55)

## Data Structure

`layout` เป็นหนึ่งในสามค่าจากตาราง `data` เก็บข้อความที่เป็นข้อมูลงาน เช่น ชื่อ ผู้จัด เวลา สถานที่ และคำอธิบาย ส่วน `labels` เก็บป้ายกำกับที่ส่งให้ส่วนต่าง ๆ ของจอ สถานะ `available` ฝั่งเบราว์เซอร์เก็บความกว้างและความสูงของกรอบแสดงผลที่วัดได้ [ข้อมูลและป้ายกำกับ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L14-L27) · [สถานะขนาดกรอบ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/participant/EventDisplayViewport.tsx#L7-L23)

## Algorithm

```ts
const scale = available.width && available.height
  ? Math.min(available.width / size.width, available.height / size.height)
  : 0;
```

ถ้าผืนงาน Landscape มีขนาด `1920 × 1080` และกรอบมีพื้นที่ `960 × 600` อัตราส่วนตามกว้างคือ `960 / 1920 = 0.5` อัตราส่วนตามสูงคือ `600 / 1080 ≈ 0.556` การเลือกค่าต่ำสุด `0.5` แล้วคูณทั้งสองด้านทำให้ได้ `960 × 540` จึงกว้างพอดีและยังเหลือพื้นที่แนวตั้ง 60 พิกเซล การใช้สเกลเดียวทั้งสองด้านรักษาสัดส่วนของผืนงาน [สูตรสเกลในโค้ด](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/participant/EventDisplayViewport.tsx#L21-L29)

ดูต่อ [QR Code](QR-Code) · [Participant](Participant)
