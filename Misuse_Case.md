# Misuse Case — Online Banking System

## ภาพรวมแนวคิด Misuse Case และระบบที่เลือก

**Misuse Case Diagram** (ตามแนวคิดของ Sindre & Opdahl) คือการขยายแผนภาพ Use Case ปกติของ UML เพื่อให้เห็นทั้ง **ฟังก์ชันที่ระบบต้องรองรับ** และ **ภัยคุกคามที่อาจเกิดขึ้น** ภายในมุมมองเดียวกัน โดยแบ่งออกเป็น 3 ชั้น:

1. **Normal Actors & Use Cases** — ผู้ใช้งานปกติและฟังก์ชันหลักที่ระบบให้บริการ
2. **Misactors & Misuse Cases** — ผู้ไม่หวังดีและการกระทำที่เป็นอันตรายซึ่งคุกคาม (`«threatens»`) Use Case ปกติ
3. **Security Use Cases** — มาตรการรักษาความปลอดภัยที่ออกแบบมาเพื่อรับมือและลดความเสี่ยง (`«mitigates»`) ของแต่ละ Misuse Case

ในงานนี้เลือกจำลองกับ **ระบบธนาคารออนไลน์ (Online Banking System)** ซึ่งเป็นระบบที่มีข้อมูลอ่อนไหวและการทำธุรกรรมทางการเงิน จึงเหมาะกับการวิเคราะห์ภัยคุกคามและมาตรการป้องกันอย่างเป็นขั้นตอน

---

## Shot 1: Actors และ Use Cases (การทำงานปกติ)

แผนภาพขั้นแรกแสดงขอบเขตของระบบ (`Online Banking System`) ผู้ใช้งานที่ได้รับอนุญาต และฟังก์ชันหลักที่ระบบต้องทำงานได้ตามปกติ

![Shot 1: Normal Use Case Diagram](img/misuse-case-shot1.png)

### Actors (ผู้ใช้งานปกติ)

| Actor | บทบาทหน้าที่ |
| :--- | :--- |
| **Customer** | ลูกค้าธนาคารที่ใช้งานระบบผ่านเว็บหรือแอป เพื่อดูข้อมูลบัญชีและทำธุรกรรมของตนเอง |
| **Bank Admin** | เจ้าหน้าที่ดูแลระบบธนาคารที่มีสิทธิ์จัดการข้อมูลบัญชี สถานะผู้ใช้ และการตั้งค่าระบบ |

### Use Cases (ฟังก์ชันหลักของระบบ)

| Use Case | คำอธิบายการทำงาน | Actor ที่เกี่ยวข้อง |
| :--- | :--- | :--- |
| **Login** | ยืนยันตัวตนเข้าสู่ระบบด้วยชื่อผู้ใช้/รหัสผ่านหรือวิธีที่กำหนด | `Customer` |
| **View Account Balance** | ดูยอดเงินคงเหลือและประวัติรายการเคลื่อนไหวบัญชีของตนเอง | `Customer` |
| **Transfer Funds** | ทำรายการโอนเงินไปยังบัญชีปลายทางตามจำนวนที่ระบุ | `Customer` |
| **Manage Account** | จัดการข้อมูลบัญชี เช่น แก้ไขข้อมูลติดต่อ ตั้งค่าความปลอดภัย หรือระงับ/เปิดบัญชี | `Customer`, `Bank Admin` |

---

## Shot 2: เพิ่ม Misactors และ Misuse Cases (ภัยคุกคามต่อระบบ)

แผนภาพขั้นที่สองเพิ่ม **Misactor** (รูปคนหัวทึบสีดำ) และ **Misuse Case** (วงรีทึบสีดำ) พร้อมลูกศรประสีแดง `«threatens»` ชี้จาก Misuse Case ไปยัง Use Case ที่ถูกคุกคาม

![Shot 2: Adding Misactors and Misuse Cases](img/misuse-case-shot2.png)

### Misactors (ผู้คุกคาม)

| Misactor | ลักษณะภัยคุกคาม |
| :--- | :--- |
| **External Attacker** | ผู้โจมตีจากภายนอกที่ไม่มีสิทธิ์เข้าถึงระบบ พยายามยึดบัญชี ดักจับข้อมูล หรือสั่งโอนเงินโดยไม่ได้รับอนุญาต |
| **Malicious Insider** | บุคคลภายในที่มีสิทธิ์ระดับสูง (เช่น เจ้าหน้าที่ที่ใช้อำนาจเกินขอบเขต) หรือบัญชีแอดมินที่ถูกใช้ในทางที่ผิด |

### Misuse Cases (กรณีการใช้งานในทางที่ผิด)

| Misuse Case | Misactor | คุกคาม Use Case (`«threatens»`) | กลไกการโจมตีและผลกระทบ |
| :--- | :--- | :--- | :--- |
| **Credential Stuffing / Brute Force** | `External Attacker` | `Login` | ยิงสุ่มรหัสผ่านหรือนำชุดบัญชี/รหัสผ่านที่รั่วไหลจากเว็บอื่นมาลองเข้าสู่ระบบ ทำให้บัญชีลูกค้าถูกยึด (Account Takeover) |
| **Session Hijacking / IDOR** | `External Attacker` | `View Account Balance` | ขโมย Session Token หรือเปลี่ยนเลขรหัสบัญชีในคำขอ API (`IDOR`) เพื่อแอบดูยอดเงินและข้อมูลส่วนตัวของลูกค้ารายอื่น |
| **Unauthorized Fund Transfer** | `External Attacker` | `Transfer Funds` | อาศัยบัญชีที่ถูกยึดหรือคำขอที่ถูกปลอมแปลงเพื่อสั่งโอนเงินออกจากบัญชีเหยื่อ ส่งผลให้เกิดความเสียหายทางการเงินโดยตรง |
| **Privilege Abuse / Unauthorized Edit** | `Malicious Insider` | `Manage Account` | ใช้อำนาจแอดมินเกินความจำเป็นแก้ไขข้อมูลลูกค้า ปลดล็อกบัญชี หรือเปลี่ยนแปลงสิทธิ์โดยไม่มีการตรวจสอบย้อนหลัง |

---

## Shot 3: เพิ่ม Security Use Cases (มาตรการรับมือภัยคุกคาม)

แผนภาพขั้นที่สามเพิ่ม **Security Use Case** (วงรีสีเขียว) พร้อมลูกศรประสีเขียว `«mitigates»` ชี้ไปยัง Misuse Case ที่มาตรการนั้นช่วยป้องกันหรือลดผลกระทบ

![Shot 3: Adding Security Use Cases](img/misuse-case-shot3.png)

### ตารางเชื่อมโยงภัยคุกคามกับมาตรการรับมือ

| Misuse Case | Use Case ที่ได้รับผลกระทบ | Security Use Case | กลไกการป้องกัน (`«mitigates»`) |
| :--- | :--- | :--- | :--- |
| **Credential Stuffing / Brute Force** | `Login` | **Rate Limiting & MFA** | จำกัดจำนวนครั้งการลองรหัสผ่านผิดต่อ IP/บัญชี ใช้การหน่วงเวลา (Backoff) ควบคู่กับการยืนยันตัวตนหลายปัจจัย (MFA) เช่น TOTP หรือ Passkey |
| **Session Hijacking / IDOR** | `View Account Balance` | **TLS Encryption & Object-Level AuthZ** | เข้ารหัสการส่งข้อมูลด้วย HTTPS/TLS ตั้งค่า Cookie แบบ `HttpOnly`/`Secure` และตรวจสอบสิทธิ์เจ้าของบัญชีบนฝั่ง Server ทุกครั้งที่เรียกข้อมูล |
| **Unauthorized Fund Transfer** | `Transfer Funds` | **Transaction OTP & Transfer Limit** | บังคับยืนยันด้วยรหัส OTP/การอนุมัติรายการสำหรับธุรกรรมโอนเงิน และกำหนดวงเงินสูงสุดต่อครั้ง/ต่อวัน พร้อมแจ้งเตือนทันทีเมื่อมีความเคลื่อนไหว |
| **Privilege Abuse / Unauthorized Edit** | `Manage Account` | **RBAC, Audit Logging & Re-Authentication** | จำกัดสิทธิ์ตามบทบาท (RBAC / Least Privilege) บังคับยืนยันตัวตนซ้ำก่อนแก้ไขข้อมูลสำคัญ และบันทึก Audit Log ที่แก้ไขย้อนหลังไม่ได้เพื่อตรวจสอบผู้ดำเนินการ |

### สรุป

การไล่เขียน Misuse Case เป็น 3 ระยะช่วยให้ทีมพัฒนาเห็นภาพชัดเจนตั้งแต่ **ฟังก์ชันปกติของระบบ** → **จุดเสี่ยงและผู้โจมตีที่เกี่ยวข้อง** → **มาตรการความปลอดภัยที่ต้องออกแบบใส่ลงในระบบตั้งแต่ต้น** ช่วยลดโอกาสเกิดช่องโหว่สำคัญอย่าง Account Takeover, IDOR, การโอนเงินโดยไม่ได้รับอนุญาต และการใช้สิทธิ์เกินขอบเขต

---

## สมาชิกกลุ่ม ซอลคลองหลวง

- [Jakkapat Srimek 6730200031 (`jakkapat`)](https://jakkapat1513123.github.io/Misuse-Case)
- [Matnalin Chotwattanasakul 6730200685 (`matnalin`)](https://matnalinc-dotcom.github.io/Misuse-Case)
- [Piyongkul Tongrujiroj 6730200618 (`piyongkul`)](https://kluaykai.github.io/Misuse-Case)
- [Nathawat Thalanggan 6730200138 (`nathawat`)](https://nathawat138.github.io/Misuse-Case)
