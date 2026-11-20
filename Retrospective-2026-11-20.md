# Retrospective · 20 พฤศจิกายน 2026

รอบนี้ทีมรวม Event Setup, ฟอร์มผู้เข้าร่วม และ User Activity เข้า `main` แล้ว ส่วนการอัปโหลดรูป Branding ไปยัง Private Vercel Blob ผ่านการทดสอบบน `dev` ตัวอย่างที่ใช้ตรวจรับคือผู้จัดงานอัปโหลดแบนเนอร์ 8 MiB แล้วกด Publish จากนั้นผู้ชมเปิดรูปเดิมได้ หน้านี้บันทึกว่าแต่ละขั้นมีหลักฐานอะไร และงานใดต้องทำต่อก่อนใช้บน Production [Release #80](https://github.com/raksitbell/eventsurvey_platform/pull/80) · [Release #82](https://github.com/raksitbell/eventsurvey_platform/pull/82) · [การทดสอบบน Preview](https://github.com/raksitbell/eventsurvey_platform/pull/83)

## ขอบเขตที่ทบทวน

ข้อมูล ณ วันที่ 20 พฤศจิกายน 2026 ครอบคลุมประวัติที่ตรวจพบตั้งแต่ 12 ตุลาคมถึง 20 พฤศจิกายน

| หลักฐาน | ผลตรวจ |
| --- | --- |
| Pull Request | ตรวจ 51 รายการ รวมเข้าฐานเป้าหมาย 44 รายการ ปิดโดยไม่รวม 7 รายการ และไม่มี PR เปิดค้าง [ประวัติ PR](https://github.com/raksitbell/eventsurvey_platform/pulls?q=is%3Apr+created%3A2026-10-12..2026-11-20) |
| Commit | นับ SHA ไม่ซ้ำได้ 502 รายการ ในจำนวนนี้ 292 รายการตรวจย้อนกลับถึง GitHub ได้ แบ่งเป็น 220 จากประวัติ branch, 66 เพิ่มจากประวัติหัว PR และอีก 6 จากประวัติ PR ย้อนหลัง ส่วนอีก 210 รายการพบเฉพาะในการตรวจ Git บนเครื่อง |
| สาขาส่งมอบ | `main@efdb0e5` เป็นฐานหลัง #82 ขณะที่ `dev@08885a8` นำอยู่ 6 commits ซึ่งมาจาก #83 และ #84 [เปรียบเทียบสอง revision](https://github.com/raksitbell/eventsurvey_platform/compare/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b...08885a89c89675fac7e5a2bc08b7d9d5a1428ed6) |
| Issue | ตรวจ 19 รายการ ปิดแล้ว 11 รายการ ยังเปิด 8 รายการ งาน User Activity ปิดเมื่อยืนยันโค้ดบน `main` และเทสต์เฉพาะด้านผ่าน 11/11 การทดสอบผ่านเบราว์เซอร์ตามบทบาทเป็นขั้นรับมอบถัดไป [Issue #61](https://github.com/raksitbell/eventsurvey_platform/issues/61) |

ดาวน์โหลดทะเบียนย้อนหลังเพื่อเทียบหมายเลข PR, SHA และลิงก์ต้นทางบน GitHub ได้ทั้งสองชุด [51 Pull Requests (CSV)](https://raw.githubusercontent.com/wiki/raksitbell/eventsurvey_platform/assets/retrospective-2026-11-20/pull-requests.csv) · [292 commits ที่ตรวจย้อนได้บน GitHub (CSV)](https://raw.githubusercontent.com/wiki/raksitbell/eventsurvey_platform/assets/retrospective-2026-11-20/commits.csv)

## สิ่งที่เรียนรู้จากการส่งมอบ

**ตรวจผลที่รอยต่อระหว่างทีม** Dashboard, Event Setup และ Form Builder ใช้ข้อมูลสิทธิ์ สถานะอีเวนต์ และสถานะฟอร์มร่วมกัน ในประวัติ Dashboard มีการ revert ใน #24 ก่อนงานเข้าผ่าน #27 ซึ่งครอบคลุม 70 ไฟล์และแก้ข้อสังเกตจากรีวิว 10 จุด รอบถัดไปควรจด SHA ของต้นทางและปลายทางที่ซ้อมรวม แล้วตรวจเส้นทางข้ามโมดูล เช่น เปิด Dashboard ด้วยบัญชีที่ดูได้อย่างเดียว หรือเปิดฟอร์มที่หมดเวลา เมื่อฐานเปลี่ยนให้รันกรณีที่เกี่ยวข้องซ้ำ [#24](https://github.com/raksitbell/eventsurvey_platform/pull/24) · [#27](https://github.com/raksitbell/eventsurvey_platform/pull/27) · [#37](https://github.com/raksitbell/eventsurvey_platform/pull/37) · [#43](https://github.com/raksitbell/eventsurvey_platform/pull/43)

**ตรวจประวัติผู้ร่วมพัฒนาควบคู่กับผลลัพธ์ในไฟล์** งาน Team Permissions เข้า `dev` แล้ว แต่ SHA ต้นฉบับของผู้ร่วมพัฒนาอยู่นอกประวัติของสาขา ทีมจึงใช้ PR #69 นำ commit นั้นกลับเข้าประวัติ โดยมีไฟล์เปลี่ยน 0 ไฟล์ เมื่อต้องรักษา attribution ให้ตรวจว่า commit ต้นฉบับเป็นบรรพบุรุษของปลายทาง และตรวจว่าเนื้อหาไฟล์หลังรวมตรงตามที่ตั้งใจ [#39](https://github.com/raksitbell/eventsurvey_platform/pull/39) · [#69](https://github.com/raksitbell/eventsurvey_platform/pull/69)

**เก็บผลตรวจบน commit ที่ใช้ส่งมอบ** ทีมเริ่มจาก route guards และการขยาย CodeQL ไปยังสาขารวมงาน ต่อมาจึงเพิ่มการตรวจสิทธิ์ฝั่ง API และ CI สำหรับสิทธิ์และข้อมูลส่วนบุคคล เมื่อ #84 เข้า `dev` ทีมตามผลบน merge commit เดียวกันจนชุดทดสอบผ่าน 261/261, CodeQL ผ่าน และ Vercel Preview พร้อมใช้งาน ผู้ดูแลรุ่นจึงย้อนตรวจผลของโค้ดที่จะส่งต่อได้ [#10](https://github.com/raksitbell/eventsurvey_platform/pull/10) · [#11](https://github.com/raksitbell/eventsurvey_platform/pull/11) · [#67](https://github.com/raksitbell/eventsurvey_platform/pull/67) · [ชุดทดสอบบน dev](https://github.com/raksitbell/eventsurvey_platform/actions/runs/44690458139) · [CodeQL บน dev](https://github.com/raksitbell/eventsurvey_platform/actions/runs/44690458238)

**บันทึกสถานะโค้ดกับการรับงานของผู้ใช้แยกกัน** #73 นำ User Activity จากหน้าตัวอย่างไปสู่การอ่าน audit log จริง งานโค้ดตรวจรับบน `main` ได้แล้ว ขณะที่ QA ยังต้องเปิดหน้าจอตามบทบาทและตรวจผลผ่านเบราว์เซอร์ สำหรับ #83 ทีมกลับมาเติม assignee, labels, milestone และ Project หลังเปิด PR รอบถัดไปจึงควรอ่านฟิลด์เหล่านี้กลับเมื่อเปิด PR และอัปเดตสถานะบนบอร์ดหลัง merge จากนั้นตรวจเกณฑ์ของ Issue และ UAT ทีละรายการ [#68](https://github.com/raksitbell/eventsurvey_platform/pull/68) · [#73](https://github.com/raksitbell/eventsurvey_platform/pull/73) · [#61](https://github.com/raksitbell/eventsurvey_platform/issues/61) · [#83](https://github.com/raksitbell/eventsurvey_platform/pull/83)

## กรณีแบนเนอร์ 8 MiB

| จุดตรวจ | ผลที่พบ | สิ่งที่นำไปใช้ต่อ |
| --- | --- | --- |
| อัปโหลดและเผยแพร่ | Chrome บน Preview ส่ง BMP 8,388,608 ไบต์ตรงเข้า Blob สำเร็จ ผู้ชมเปิดรูปก่อน Publish ได้ `404` หลัง Publish ได้ `200` และ SHA-256 ตรงกับต้นฉบับ | เก็บหลักฐานจากทั้งบัญชีผู้จัดและเบราว์เซอร์ของผู้ชม พร้อมขนาดไฟล์และ revision ที่เผยแพร่ [#83](https://github.com/raksitbell/eventsurvey_platform/pull/83) |
| ยืนยันไฟล์ล้มเหลว | ลำดับเดิมยกเลิกวันหมดอายุของรูปก่อนเขียน manifest ซึ่งเป็นระเบียนที่ผูกรูปกับอีเวนต์ หากเขียนระเบียนล้มเหลว รูปอาจค้างถาวร | #84 ยืนยัน manifest ก่อนยกเลิกวันหมดอายุ และเพิ่มเทสต์จำลองให้การเขียน manifest หรือการยกเลิกวันหมดอายุล้มเหลว ตลอดจนลองซ้ำพร้อมกันด้วย UUID เดิม [โค้ดที่แก้](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L102-L136) · [เทสต์](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/tests/event-setup-blob.cjs#L128-L164) |
| ยังไม่ได้ตั้งค่า storage | เดิมขั้นเตรียมอัปโหลดเสนอให้ส่งไฟล์ลงดิสก์แม้ deployment จะรับไฟล์ด้วยวิธีนั้นไม่ได้ | #84 ให้ขั้นเตรียมและขั้นบันทึกใช้การตรวจเดียวกัน ถ้าไม่มี storage ที่ตั้งค่าไว้ ระบบตอบ `503` ก่อนเบราว์เซอร์ส่งไฟล์ [เทสต์การตั้งค่า](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/tests/event-setup-media.cjs#L77-L123) |

**ก่อนขึ้น Production** ให้เชื่อม private store ของ Production ตรวจว่ามีรูปเดิมบน volume หรือไม่ หากมี ให้ย้ายโดยคง UUID และเทียบ SHA-256 แล้วทดสอบการเปิดรูปจาก draft และหลัง Publish บน deployment ที่สลับระบบ [ขั้นตอนย้ายรูป](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/README.md#L101-L109) · [Branding](Branding)

## งานรับช่วง

| หัวข้อ | เกณฑ์ที่ยังต้องตัดสินใจหรือทดสอบ | ติดตาม |
| --- | --- | --- |
| สิทธิ์ดูคำตอบและส่งออก | กำหนดผลที่คาดหวังสำหรับบัญชี export-only แล้วทดสอบสิทธิ์ทั้งสี่ชุด รวมกรณีข้ามอีเวนต์และการปกปิดข้อมูลส่วนบุคคล | [#15](https://github.com/raksitbell/eventsurvey_platform/issues/15) · [#56](https://github.com/raksitbell/eventsurvey_platform/issues/56) · [#60](https://github.com/raksitbell/eventsurvey_platform/issues/60) |
| ฟอร์มและไฟล์ XLSX | กู้ร่างคำตอบแยกตามอีเวนต์และฟอร์ม นำเข้า Whitelist และส่งออกรายงานแบบ XLSX | [#57](https://github.com/raksitbell/eventsurvey_platform/issues/57) · [#58](https://github.com/raksitbell/eventsurvey_platform/issues/58) · [#60](https://github.com/raksitbell/eventsurvey_platform/issues/60) |
| การยกเลิกอีเวนต์ | ทดสอบการยกเลิกขณะ Post-Survey ยังเปิด และตรวจว่า Event URL, QR และฟอร์มให้ผลสอดคล้องกัน | [#59](https://github.com/raksitbell/eventsurvey_platform/issues/59) |
| LCD และภาษา | เชื่อมจอ LCD แบบ standalone กับข้อมูลจริง ตรวจ 3 สัดส่วนและการเปิด/ซ่อน QR จากนั้นตกลงกติกาเลือกคำแปลสำรองของแต่ละหน้า เพราะ Issue ระบุ fallback รายช่อง ส่วน Preview ใช้ทั้งชุดคำแปล | [#62](https://github.com/raksitbell/eventsurvey_platform/issues/62) · [#63](https://github.com/raksitbell/eventsurvey_platform/issues/63) · [กติกา Preview](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/AGENTS.md#L101) |

ทีมปิดรอบด้วยการตรวจ branch ที่รวมแล้วและถอด detached worktree ทั้ง 8 แห่ง ใน worktree หนึ่งยังมีการแก้ conflict ด้วยมือ ทีมจึงทดลองกู้ไฟล์และสถานะ merge ให้ตรงกับต้นฉบับก่อนถอด ข้อปฏิบัติสำหรับรอบถัดไปคือให้ตรวจทั้งประวัติ commit, index และไฟล์บนดิสก์ก่อนตัดสินใจลบ worktree

[กลับสารบัญ Code Wiki](Home)
