# LCD

ผู้จัดสามารถเปิด `/participant/display?layout=landscape` เพื่อดูตัวอย่างหน้าจอแสดงข้อมูลงาน หน้านี้อ้างอิง `dev` ที่ commit `b0e0296` เนื้อหาที่เห็นโหลดจากข้อความแปล `participantDisplay` และพื้นที่ Registration กับ Survey แสดงกล่องตัวอย่างที่มีข้อความ QR [เส้นทาง Participant Display](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L9-L28) · [ส่วนแสดงช่อง QR ตัวอย่าง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplayQr.tsx#L8-L17)

## Logic

หน้าจอเลือก `square` หรือ `landscape` จากพารามิเตอร์ `layout` ค่าอื่นและกรณีไม่ระบุจะใช้ `portrait` ตารางนี้แสดงขนาดผืนงานที่ใช้คำนวณสเกลใน commit ที่อ้างอิง [เงื่อนไขเลือก layout](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L5-L16) · [ขนาดผืนงานใน viewport](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplayViewport.tsx#L6-L15)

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

คอมโพเนนต์ฝั่งเบราว์เซอร์ใช้ `ResizeObserver` รับขนาดพื้นที่เมื่อเริ่มแสดงและเมื่อกรอบเปลี่ยน จากนั้นส่งค่าที่คำนวณเป็น CSS custom property `--display-scale` ส่วนการจัดเนื้อหาภายในเป็นหน้าที่ของ `EventDisplay` ซึ่งเลือกการวาง Banner, ข้อมูลงาน และช่องตัวอย่าง QR ตาม layout [วัดขนาดและส่งค่าให้ CSS](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplayViewport.tsx#L12-L35) · [CSS ของผืนงาน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/event-display.css#L9-L16) · [องค์ประกอบ EventDisplay](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplay.tsx#L25-L37)

## Data Structure

`layout` เป็นหนึ่งในสามค่าจากตาราง `data` เก็บข้อความที่เป็นข้อมูลงาน เช่น ชื่อ ผู้จัด เวลา สถานที่ และคำอธิบาย ส่วน `labels` เก็บป้ายกำกับที่ส่งให้ส่วนต่าง ๆ ของจอ สถานะ `available` ฝั่งเบราว์เซอร์เก็บความกว้างและความสูงของกรอบแสดงผลที่วัดได้ [ข้อมูลและป้ายกำกับที่ส่งให้ viewport](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28participant%29/participant/display/page.tsx#L14-L26) · [สถานะขนาดกรอบ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplayViewport.tsx#L12-L24)

## Algorithm

```ts
const scale = available.width && available.height
  ? Math.min(available.width / size.width, available.height / size.height)
  : 0;
```

ถ้าผืนงาน Landscape มีขนาด `1920 × 1080` และกรอบมีพื้นที่ `960 × 600` อัตราส่วนตามกว้างคือ `960 / 1920 = 0.5` อัตราส่วนตามสูงคือ `600 / 1080 ≈ 0.556` การเลือกค่าต่ำสุด `0.5` แล้วคูณทั้งสองด้านทำให้ได้ `960 × 540` จึงกว้างพอดีและยังเหลือพื้นที่แนวตั้ง 60 พิกเซล การใช้สเกลเดียวทั้งสองด้านรักษาสัดส่วนของผืนงาน [สูตรสเกลในโค้ด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/participant/EventDisplayViewport.tsx#L26-L33)

ดูต่อ [QR Code](QR-Code) · [Participant](Participant)
