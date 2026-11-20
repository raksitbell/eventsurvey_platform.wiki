# Participant

เมื่อผู้จัดงานเปิด Full Preview และผู้เข้าร่วมสแกน QR ทั้งคู่เห็นรูปแบบหน้าของอีเวนต์ แต่คำตอบของผู้เข้าร่วมจะบันทึกผ่าน Server Action ของฟอร์มสาธารณะ หน้านี้อ้างอิง `main@efdb0e5` หลัง [PR #77](https://github.com/raksitbell/eventsurvey_platform/pull/77) และ [release #80](https://github.com/raksitbell/eventsurvey_platform/pull/80)

| เส้นทาง | ข้อมูลและผลที่เกิดขึ้น |
| --- | --- |
| `/preview/event` | ตรวจสิทธิ์พื้นที่ Event แล้วโหลด workspace และ Branding ผู้จัดสลับ Event Display หรือแบบฟอร์ม ดูตัวอย่างมือถือหรือเดสก์ท็อปและภาษาคอนเทนต์ได้ ตัวควบคุมใช้สำหรับ Preview |
| `/event/[eventSlug]` | เซิร์ฟเวอร์ค้น slug ที่มีอีเวนต์ใช้งานอยู่เพียงรายการเดียวและสถานะเป็น scheduled, open หรือ closed แล้วแสดงรายละเอียดและลิงก์ที่แชร์ได้ ถ้าไม่พบอีเวนต์ที่เข้าเกณฑ์จะได้หน้า 404 |
| `/event/[eventSlug]/register` และ `/survey` ภายใต้ slug เดียวกัน | โหลดข้อมูลหน้าฟอร์มและสถานะล่าสุด ตรวจเงื่อนไขการเข้าถึงตามประเภทงาน แล้วให้ส่งคำตอบของฟอร์มที่เปิดรับ |

[สิทธิ์ Full Preview](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/%5Blocale%5D/%28participant%29/preview/event/page.tsx#L9-L20) · [การแสดง Preview](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/participant/ParticipantEventPreviewPanel.tsx#L77-L101) · [เงื่อนไข slug](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L53-L67) · [หน้าเหตุการณ์สาธารณะ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/%5Blocale%5D/%28participant%29/event/%5BeventSlug%5D/page.tsx#L11-L28) · [โหลดฟอร์มและตรวจสิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/participant/forms/PublicParticipantFormPage.tsx#L39-L53)

## สแกน QR แล้วจะเห็นอะไร

งานที่มี snapshot ใช้รายละเอียดและ Branding จากข้อมูลที่บันทึกตอน Publish ส่วนงานเก่าใช้รายละเอียดจาก event และคำแปล ลิงก์บนหน้าอีเวนต์บอกว่าฟอร์มแชร์ได้ การเปิดฟอร์มจะตรวจการรับคำตอบแยกอีกครั้ง เช่น Registration ปิดเมื่อสิ้นสุดอีเวนต์ ขณะที่ Post-Survey ที่ตั้งเวลาปิดช้ากว่ายังเปิดรับได้ [ข้อมูลหน้าอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L214-L249) · [เงื่อนไขปิดฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L454-L469) · [เทสต์ Post-Survey](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/tests/event-share-links.cjs#L203-L245)

ในงาน Private ที่มี Whitelist ผูกกับฟอร์ม เซิร์ฟเวอร์ตรวจ identifier กับรายการที่เผยแพร่ก่อนส่งคำถาม ส่วน Survey แบบ Registration Required ต้องมีหลักฐานว่าลงทะเบียนสำเร็จ การส่ง Survey ประเภทนี้ใช้ที่นั่งเดิมจาก Registration [ตรวจหลักฐานลงทะเบียนและความจุ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L471-L491) · [ตรวจ Whitelist และเวลาเปิด](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/public-event.ts#L493-L521)

## เมื่อกดส่ง

```mermaid
sequenceDiagram
    participant P as ผู้เข้าร่วม
    participant S as Server Action
    participant M as Mock API
    P->>S: ส่งคำตอบพร้อมรหัสคำขอ
    S->>M: อ่านอีเวนต์และค้นคำขอเดิม
    alt เคยรับคำขอนี้แล้ว
        S-->>P: คืนผลเดิมหรือแจ้งว่าข้อมูลเปลี่ยน
    else คำขอใหม่
        S->>S: ตรวจสิทธิ์ สถานะ คำตอบ และเงื่อนไขรับข้อมูล
        alt ผ่าน
            S->>M: บันทึกรายการและคำตอบให้ครบ
            S-->>P: ยืนยันสำเร็จ
        else ไม่ผ่าน
            S-->>P: ส่งสถานะหรือข้อผิดพลาดให้แก้
        end
    end
```

เบราว์เซอร์เก็บรหัสคำขอไว้ใน `sessionStorage` เพื่อกู้ผลหลังการเชื่อมต่อขาด รหัสนี้ผูกกับการส่งหนึ่งครั้ง ส่วนการกู้คำตอบร่างแยกตามอีเวนต์และฟอร์มยังติดตามใน [#57](https://github.com/raksitbell/eventsurvey_platform/issues/57) เมื่อคำขอใหม่ผ่านเงื่อนไข ระบบสร้าง `form_submissions` แบบ pending บันทึกคำตอบและตัวเลือก แล้วเปลี่ยนเป็น submitted หากเป็น Registration ที่สำเร็จ Server Action ออกคุกกี้หลักฐานให้เบราว์เซอร์ใช้กับ Survey ที่กำหนดให้ลงทะเบียนก่อน [รหัสคำขอ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/participant/forms/PublicParticipantForm.tsx#L35-L54) · [ตรวจการลองส่งซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/participant-submissions.ts#L214-L238) · [บันทึกคำตอบ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/participant-submissions.ts#L107-L138) · [การออกคุกกี้](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/participant/forms/PublicParticipantFormPage.tsx#L25-L36) · [เทสต์การลงทะเบียนจริงผ่าน service](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/tests/participant-submissions.test.cjs#L40-L82)

อ่านต่อ [Event Setup](Event-Setup) · [QR Code](QR-Code) · [LCD](LCD) · [Submission Data](Submission-Data)
