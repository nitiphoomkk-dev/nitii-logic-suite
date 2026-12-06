**ขอ BE: Insert Card รับและส่ง** `**image_path**` **เป็นรูปต่อภาษา** `**{ th, en, zh }**`

FE (Backoffice) ทำ EP-01.1 เสร็จแล้ว: การ์ด Insert Card ที่เป็นรูปมีรูปแยกภาษา TH / EN / ZH ใน Slot A และ B (spec: Backoffice มือ 1 EP-01.1 และ insert card 3 ภาษา) ตอนนี้ FE ส่ง `image_path` เป็น object แล้ว ขอให้ BE รองรับทั้งตอนรับและตอนตอบ

branch: `feature/insert-card-image-3-languages` (commit `6eda5c1d`) ยังไม่ merge

## สิ่งที่ขอ

| endpoint | JSON path | ตอนนี้ | ต้องรับ / ส่งเป็น |
|----------|-----------|--------|-------------------|
| `POST /api/listing/insert-card` (request) | `slot_a.image_path`, `slot_b.image_path` | string (path ของรูปเดียว) | `{ "th": "<path>", "en": "<path>", "zh": "<path>" }` |
| `GET /api/listing/insert-card/{id}` (response) | `data.slot_a.image_path`, `data.slot_b.image_path` | string | `{ th, en, zh }` ตามที่บันทึกไว้ |

ตัวอย่าง request (Slot ที่เป็นรูป)

```json
{
  "slot_a": {
    "card_type": "free_text",
    "image_path": {
      "th": "uploads/posts/a-th.jpg",
      "en": "uploads/posts/a-en.jpg"
    }
  }
}
```

## กติกาของค่า

* `th` บังคับเมื่อ Slot เปิดแสดง (`is_show: true`) และเป็นการ์ดรูป FE ตรวจก่อนส่งแล้ว แต่ขอให้ BE ตรวจซ้ำ
* `en` และ `zh` ไม่บังคับ ถ้าไม่มีรูปภาษานั้น FE **ไม่ส่ง key นั้นมา** (ไม่ส่ง `null` หรือ `""`) เพื่อให้ฝั่งแสดงผลใช้รูปไทยแทน (รูปไทยของ Slot เดียวกัน ไม่ใช้รูปจาก Slot อื่น ไม่ใช้ en แทน zh)
* Slot ที่ปิดแสดง (`is_show: false`) และไม่มีรูป FE ส่ง `image_path: {}` (object ว่าง) **ขอให้ BE ยืนยันว่ารับ** `**{}**` **ได้** ถ้าไม่รับ บอก FE ว่าจะให้ส่งเป็นอะไร
* การ์ด `video` ยังส่ง `image_path` เป็น string (path ของปกวิดีโอ) เหมือนเดิม ไม่เปลี่ยน
* รูปเดียวต่อภาษา ใช้ร่วมกันทั้ง Desktop และ Mobile ไม่มีรูปแยกอุปกรณ์
* ค่าแต่ละภาษาเป็น storage key เหมือนที่ `image_path` เดิมเก็บ (ได้จาก presigned upload) ไม่ใช่ URL เต็ม

## ข้อมูลเดิม (backward compatible)

* ข้อมูลที่บันทึกไว้ก่อนหน้า (`image_path` เป็น string) ให้ `GET` ส่งกลับเป็น `{ "th": "<path เดิม>" }` ถ้าทำได้ จะได้ไม่ต้องย้ายข้อมูล
* ถ้า BE ยังส่ง string มาในช่วงเปลี่ยนผ่าน FE รับได้: อ่าน string เป็นรูปไทย (`imagesFromPath`) และไม่พัง
* ถ้า BE ไม่รับ object ใน `POST` FE จะบันทึกการ์ดรูปไม่ได้ ต้อง merge BE ก่อน หรือแจ้งว่าอยากให้ใช้ field ใหม่แทน

## สิ่งที่ขอเพิ่ม (ตาม spec insert card 3 ภาษา)

* ฝั่งแสดงผลเลือกรูปตามภาษาของผู้ใช้ ถ้าไม่มีให้ใช้ `th` ของ Slot เดียวกัน (IC-L09, IC-L19)
* สถิติ Click / Impression เก็บแยกตามรูป (graphic) ของแต่ละภาษา และเมื่อเปลี่ยนรูปให้เป็น record / version ใหม่ ไม่เขียนทับของเดิม (EP-07 IC-STAT01 ถึง 03 ใน spec Backoffice, IC-L15 ถึง L17 ใน spec insert card 3 ภาษา) FE ยังไม่ได้ทำส่วนนี้ ขอให้ BE ดูว่าจะเก็บอย่างไรแล้วแจ้ง contract

## ที่ FE ใช้ค่านี้

| ตำแหน่ง | พฤติกรรม |
|---------|----------|
| หน้าเพิ่ม / แก้ไข Insert Card | แท็บ TH / EN / ZH ใน Slot A และ B อ่านรูปจาก `image_path` ตอนเปิดหน้าแก้ไข |
| ตัวอย่างการแสดงผล (preview) | แสดงรูปตามแท็บภาษาที่เปิด ไม่มีรูปภาษานั้นใช้รูปไทย |
| modal ดูตัวอย่างจากหน้ารายการ | อ่านรูปไทยจาก `image_path` (ใช้ `getI18nImage`) |

ถ้า BE ส่ง `image_path` กลับเป็น string ล้วน หน้าแก้ไขยังเปิดได้ รูปเดิมขึ้นที่แท็บ TH และแท็บ EN / ZH ว่าง