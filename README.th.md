[English](README.md) · **ภาษาไทย**

# claude-skills

ชุด checklist ที่ AI agent เดินตามได้ สำหรับ**งานความรู้ที่ทำซ้ำเป็นรอบ** คืองานที่สลับลำดับขั้นไม่ได้
ข้ามขั้นแล้วพังโดยไม่มีอะไรเตือน และจบลงด้วยเอกสารที่ต้องไปอยู่ให้ถูกที่
ทุก skill อ่านกติกาของโปรเจกต์ที่มันไปทำงานด้วย จึงย้ายไปวางที่ไหนก็ใช้ได้โดยไม่ต้องแก้ไฟล์

แจกจ่ายในรูปปลั๊กอิน Claude Code ชื่อ **`knowledge-keeper`** สัญญาอนุญาต MIT

> ฉบับนี้แปลจาก [`README.md`](README.md) ซึ่งเป็นต้นฉบับ ถ้าสองฉบับขัดกัน ให้ถือฉบับภาษาอังกฤษ

## ติดตั้ง

**Claude Code (ปลั๊กอิน)** ติดตั้งทั้งชุด และอัปเดตได้ในคำสั่งเดียว

```
/plugin marketplace add seraght/claude-skills
/plugin install knowledge-keeper@seraght
```

**ใช้กับ agent ตัวอื่น หรืออยากได้ทีละตัว** ให้คัดลอกโฟลเดอร์ที่ต้องการจาก [`skills/`](skills/) ไปไว้ที่
`<โปรเจกต์>/.claude/skills/<ชื่อ>/` (หรือที่ที่ agent ของคุณอ่าน skill) และคัดลอกทุกโฟลเดอร์ที่อยู่ในแถวเดียวกัน
ในตาราง [ต้องพาอะไรไปด้วย](#ต้องพาอะไรไปด้วย) ด้านล่างไปด้วย ไม่ต้องแก้ path

## เริ่มใช้ครั้งแรก

1. ถ้าโปรเจกต์ยังไม่มีคลังความรู้ ให้รัน `init-brain` หนึ่งครั้ง ใน Claude Code ให้พิมพ์:

   ```
   /knowledge-keeper:init-brain
   ```

   มันจะสัมภาษณ์คุณ แล้วเขียน `AGENTS.md`, index, templates และสคริปต์ตรวจ
   ซึ่งเป็นไฟล์ที่ skill ตัวอื่นทุกตัวไปอ่านตอนรัน
2. ถ้ามีคลังอยู่แล้ว ให้ขอตรวจสุขภาพ (*"ตรวจสุขภาพคลัง"*) แล้ว `audit-brain` จะให้คะแนน และแก้เฉพาะจุดที่คุณตัดสินแล้ว
3. หลังจากนั้นพิมพ์ขอได้ตามปกติ จะเป็นภาษาไทยหรืออังกฤษก็ได้ agent จะเลือก skill จาก description ของมันเอง
   คอลัมน์ "พิมพ์ขอว่า" ในตารางด้านล่างคือตัวอย่างประโยค

ข้ามข้อ 1 ได้ skill ที่หาไฟล์กติกาไม่เจอจะถามข้อมูลที่ต้องใช้ระหว่างทาง ข้อเสียคือต้องตอบคำถามชุดเดิมทุกครั้งที่รัน

## หนึ่งรอบการทำงานเป็นอย่างไร

- **สำรวจก่อน** skill อ่าน `AGENTS.md` หรือ `CLAUDE.md` และโครงโฟลเดอร์ของโปรเจกต์
  กติกาของโปรเจกต์ override ค่า default ของ skill เสมอ
- **แสดงแผน แล้วรอ** มันแสดงแผนให้ดู แล้วรอให้คุณสั่งเริ่ม
- **grill point** ขั้นที่เขียนเอกสารซึ่งงานอื่นจะสร้างต่อ มันจะหยุดซักทีละรอบจนการตัดสินใจเป็นของคุณและเข้าใจตรงกัน
  แล้วบันทึกคำตอบที่ยังใช้ต่อได้หลังรอบนี้จบ
- **งานยาวรับช่วงต่อได้** ทุกจุด 🛑 ของ checklist สายยาวจะเขียน `HANDOFF-<skill>.md` ไว้ในโฟลเดอร์งาน
  เปิด session ใหม่แล้วสั่งให้ทำต่อได้เลย
- **ตรวจแบบมีหลักฐาน** ทุกรอบจบด้วยขั้นตรวจที่ทิ้งตัวเลขและตารางไว้ ไม่ใช้ "รู้สึกว่าเสร็จ" เป็นเกณฑ์

## รายการ skill

### งานกับคลังความรู้

ผลลัพธ์คือ*เนื้อหาในคลัง* ได้แก่ โครงสร้าง digest index และ roll-up

| skill | ทำอะไร | พิมพ์ขอว่า |
|---|---|---|
| [`init-brain`](skills/init-brain/) | สร้างคลังใหม่ สัมภาษณ์เฉพาะส่วนที่ต่างกันในแต่ละคลัง แล้ว scaffold ครบ 12 องค์ประกอบ | พิมพ์ `/knowledge-keeper:init-brain` (เรียกด้วยชื่อเท่านั้น) |
| [`audit-brain`](skills/audit-brain/) | ให้คะแนนคลังเดิมด้วยเกณฑ์ 12 องค์ประกอบ ซักคุณทีละช่องว่าง แล้วแก้เฉพาะจุดที่ตัดสินแล้ว ใช้อัปเดตคลังหลังอัปเดต skill ด้วย | "ตรวจสุขภาพคลัง", "หลังอัปเดต skill" |
| [`digest`](skills/digest/) | นำเข้าเอกสารดิบจากโฟลเดอร์พัก อ่านเนื้อหาจริง ผ่านด่านความเป็นส่วนตัวและลิขสิทธิ์ เขียน digest แล้วลงทะเบียน | "นำเข้าเอกสาร", "ย่อยเอกสาร" |
| [`new-subject`](skills/new-subject/) | เปิดหัวข้อใหม่ในคลัง ได้แก่ skeleton, digest ของเอกสารตั้งต้น, ไฟล์ภาพรวม และแถวใน index | "เปิดวิชาใหม่" |
| [`update-portfolio`](skills/update-portfolio/) | ซิงก์เอกสารสรุปกับแหล่งต้นทางทีละหัวข้อ แล้วบันทึกการตัดสินใจ | พิมพ์ `/knowledge-keeper:update-portfolio` (เรียกด้วยชื่อเท่านั้น) |

### งานสอนและวัดผล

ผลลัพธ์คือ*เอกสารที่คนอื่นเอาไปเรียนหรือใช้ประเมิน*

| skill | ทำอะไร | พิมพ์ขอว่า |
|---|---|---|
| [`design-course`](skills/design-course/) | ออกแบบรายวิชาย้อนจากผลลัพธ์ ตรวจว่าหลักสูตรต้องการอะไรจากวิชานี้ เขียน CLO ตัดสินวิธีวัดของแต่ละข้อ แล้วจึงวางแผนการสอน | "ออกแบบรายวิชา", "เขียน CLO" |
| [`make-exam`](skills/make-exam/) | ออกข้อสอบข้อเขียนตามลำดับที่สลับไม่ได้ ได้แก่ ผลลัพธ์การเรียนรู้, blueprint, แนวคิดรายข้อให้คุณเลือก, ตัวข้อสอบ, การวัดข้อบกพร่อง, เฉลย, rubric แล้วส่งวิพากษ์ในบริบทใหม่ | "ออกข้อสอบกลางภาค" |
| [`make-practical`](skills/make-practical/) | ออกข้อสอบปฏิบัติ ได้แก่ ตาราง alignment, ภารกิจและเงื่อนไข, checklist หรือ rating scale, เกณฑ์ผ่าน และคู่มือผู้ตรวจ | "ออกข้อสอบปฏิบัติ" |
| [`adopt-pool`](skills/adopt-pool/) | รับข้อสอบที่อาจารย์ท่านอื่นเขียน เก็บต้นฉบับไว้ไม่แตะ ทำ blueprint ก่อน วางข้อลงช่อง เขียนข้อเติมช่องที่ว่าง แล้วปรับถ้อยคำตามแบบของคลังโดยไม่เปลี่ยนสิ่งที่วัด | "ข้อสอบจากอาจารย์ท่านอื่น" |
| [`critique-mcq`](skills/critique-mcq/) | วิพากษ์ข้อสอบปรนัยก่อนนำไปใช้ วัดตัวเลือก รายงานทั้งรายข้อและทั้งฉบับพร้อมฉบับแก้ แล้วรออนุมัติ รับคำวิพากษ์จากผู้วิพากษ์ภายนอกได้ด้วย | "วิพากษ์ข้อสอบ" |
| [`critique-thesis`](skills/critique-thesis/) | วิพากษ์ปริญญานิพนธ์หรือเค้าโครงก่อนสอบ หรือตรวจฉบับแก้หลังสอบ อ่านทีละหน้า คำนวณตัวเลขซ้ำ ตรวจอ้างอิง แล้วส่งเป็นไฟล์ Word | "วิพากษ์ปริญญานิพนธ์", "ตรวจเล่ม" |
| [`critique-ec`](skills/critique-ec/) | ตรวจโครงร่างวิจัยในฐานะกรรมการจริยธรรมการวิจัย (EC/IRB) ประเมินความเสี่ยงและประเภทการพิจารณาก่อน ทุกข้อค้นพบมีป้ายระดับ แล้วส่งเป็นไฟล์ Word | "ตรวจ EC", "พิจารณาจริยธรรมการวิจัย" |
| [`analyze-results`](skills/analyze-results/) | วิเคราะห์ข้อสอบหลังสอบ ผ่านด่านข้อมูลส่วนบุคคล หาความยาก อำนาจจำแนก ตัวลวง ความเชื่อมั่น ตีความตามขนาดกลุ่ม แล้วเก็บเข้าคลังข้อสอบ | "วิเคราะห์ผลสอบ" |

### reference skill และ primitive

กลุ่มนี้ไม่มีขั้นตอนที่ผู้ใช้สั่งเริ่มเอง checklist ด้านบนเรียกมันด้วยชื่อ ความรู้แต่ละก้อนจึงอยู่ที่เดียว

| skill | ชนิด | เก็บอะไร | ใครอ่าน |
|---|---|---|---|
| [`brain-anatomy`](skills/brain-anatomy/) | reference | 12 องค์ประกอบของคลัง | `init-brain`, `audit-brain` |
| [`assessment-layout`](skills/assessment-layout/) | reference | ที่อยู่ของชุดสอบ ความหมายของเลขหน้าไฟล์ รูปร่างของ blueprint และตารางอนุมัติ | `make-exam`, `make-practical`, `critique-mcq`, `adopt-pool`, `analyze-results`, `init-brain` |
| [`item-defects`](skills/item-defects/) | reference | ข้อบกพร่องของข้อสอบ แยกตามชนิดข้อสอบ พร้อมวิธีแก้ | `make-exam`, `make-practical`, `critique-mcq`, `analyze-results`, `adopt-pool` |
| [`learning-outcomes`](skills/learning-outcomes/) | reference | อะไรทำให้ผลลัพธ์การเรียนรู้วัดได้ และการตรวจ alignment สองทิศทาง | `design-course`, `make-exam`, `make-practical`, `adopt-pool`, `assessment-layout`, `grill-point` |
| [`thai-office-files`](skills/thai-office-files/) | reference | สิ่งที่ไฟล์ Word, PowerPoint, Excel ภาษาไทยต้องมี และ rendered check | `make-exam`, `make-practical`, `critique-thesis`, `critique-ec`, `assessment-layout` และงานใดก็ตามที่ส่งไฟล์ Office ภาษาไทย |
| [`grill-point`](skills/grill-point/) | primitive | หน้าตาของรอบคำถาม และ decision record | ทุก checklist |

## ต้องพาอะไรไปด้วย

ถ้าคัดลอกโฟลเดอร์เองแทนการติดตั้งปลั๊กอิน ให้คัดลอกแต่ละ skill พร้อมทุกโฟลเดอร์ในแถวของมัน

| skill | คัดลอกไปพร้อมกับ | ถ้าไม่พาไป |
|---|---|---|
| `init-brain` | `brain-anatomy`, `grill-point` และ `assessment-layout` ถ้าคลังจะเก็บข้อสอบ | รันไม่ได้ |
| `audit-brain` | `brain-anatomy`, `grill-point` | รันไม่ได้ |
| `design-course` | `learning-outcomes`, `grill-point` | รันไม่ได้ |
| `make-exam`, `make-practical` | `assessment-layout`, `item-defects`, `learning-outcomes`, `grill-point`, `thai-office-files` | รันไม่ได้ |
| `adopt-pool`, `analyze-results` | `assessment-layout`, `item-defects`, `learning-outcomes`, `grill-point` | รันไม่ได้ |
| `critique-mcq` | `assessment-layout`, `item-defects`, `grill-point` | รันไม่ได้ |
| `critique-thesis`, `critique-ec` | `grill-point`, `thai-office-files` | รันไม่ได้ |
| `digest`, `new-subject`, `update-portfolio` | `grill-point` | รันได้ แต่รอบคำถามจะไม่มีหน้าตาที่กำหนดไว้ ([ADR 0019](docs/adr/0019-every-stop-takes-its-shape-from-one-place.md)) |

## สำหรับ AI agent

ถ้าคุณเป็น agent ที่ได้รับคำสั่งให้ติดตั้งหรือใช้ skill ชุดนี้:

1. ติดตั้งด้วยคำสั่งปลั๊กอินสองบรรทัดในหัวข้อ [ติดตั้ง](#ติดตั้ง) ถ้าไม่มีระบบปลั๊กอิน ให้คัดลอกโฟลเดอร์ skill
   ที่ถูกขอ พร้อมทุกโฟลเดอร์ในแถวของมันในตาราง [ต้องพาอะไรไปด้วย](#ต้องพาอะไรไปด้วย) ห้ามแก้ path ในโฟลเดอร์
2. README นี้เขียนให้คนอ่าน ไม่ใช่ไฟล์กติกา และไม่มี skill ตัวไหนถือมันเป็นกติกา
   ตอนรัน skill แต่ละตัวอ่าน `AGENTS.md` หรือ `CLAUDE.md` ของ host project แล้วถามผู้ใช้ในส่วนที่ขาด
   ([ADR 0005](docs/adr/0005-duplication-buys-portability.md))
3. skill แบบ model-invoked ถูกจับคู่จาก `description` ใน `SKILL.md` แต่ละตัว ซึ่งมีวลี trigger ภาษาไทยอยู่
   `init-brain` และ `update-portfolio` รันเฉพาะเมื่อผู้ใช้พิมพ์ชื่อเอง
4. ศัพท์ที่ใช้ร่วมกัน (vault, host project, grill point ฯลฯ) นิยามไว้ใน [`CONTEXT.md`](CONTEXT.md) ซึ่งตอนนี้เป็นภาษาไทย

## สำหรับผู้ร่วมพัฒนา

- [`docs/design-principles.md`](docs/design-principles.md): แพทเทิร์นที่ทุก skill ทำตาม และเกณฑ์ว่า skill ใหม่อยู่กลุ่มไหน
- [`docs/adr/`](docs/adr/): เหตุผลของการตัดสินใจแต่ละครั้ง
- [`CONTEXT.md`](CONTEXT.md): glossary
- [Issues](https://github.com/Seraght/claude-skills/issues): รายงานปัญหาและข้อเสนอ

การตรวจของ repo นี้ ทุก PR ที่เข้า `main` ต้องผ่าน:

```
python _scripts/check.py
```

README นี้กับ [`README.md`](README.md) ต้องแก้คู่กันใน PR เดียว ฉบับอังกฤษเป็นต้นฉบับ
([ADR 0031](docs/adr/0031-the-manual-is-english-first-and-its-thai-twin-is-checked.md))
