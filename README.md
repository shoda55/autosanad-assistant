<div align="center">

# AutoSanad | أتو سند

**Smart Car Maintenance Assistant**  
مساعد ذكي لصيانة السيارات وقطع الغيار

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20AutoSanad-0B796F?style=for-the-badge)](https://shoda55.github.io/autosanad-assistant/?v=2)

[**جرّب المشروع مباشرة | Try the live demo**](https://shoda55.github.io/autosanad-assistant/?v=2)

</div>

## About the project | نبذة عن المشروع

AutoSanad is an Arabic-first interactive prototype that helps customers book car maintenance appointments, check spare-part availability and prices, and track service requests through a conversational interface.

أتو سند هو نموذج أولي تفاعلي يسهّل على العميل الوصول إلى خدمات صيانة السيارات، من الاستعلام عن توفر قطع الغيار وأسعارها إلى اختيار الخدمة والموعد وتأكيد الحجز، ضمن واجهة محادثة باللغة العربية.

## Features | أبرز المميزات

| Feature | Description |
| --- | --- |
| 💬 Conversational interface | Ask questions in Arabic using natural phrasing or quick actions. |
| 📅 Maintenance booking | Select a vehicle, service, date and time; confirm via a button or conversation. |
| 🔧 Spare-part availability | Check stock and sample prices by vehicle and part. |
| 🧾 Booking management | Receive a unique reference, view reservations, and cancel demo bookings. |
| 🛠 Service status | Simulate service lookup, invalid codes and tool timeouts. |
| ✅ Quality trace | Inspect the simulated tool calls and response payloads. |

## Screenshots | صور من المشروع

### 1. Home & assistant | الواجهة الرئيسية

![AutoSanad home and assistant](home.jpg)

### 2. Spare parts & prices | الاستعلام عن القطع والأسعار

![Spare-parts availability and price result](parts.jpg)

### 3. Booking confirmation | تأكيد حجز الصيانة

![Confirmed maintenance booking and booking reference](booking.jpg)

## Try it | طريقة التجربة

1. Open the [live demo](https://shoda55.github.io/autosanad-assistant/?v=2).
2. Select **حجز موعد صيانة** or type a question in the chat.
3. Choose the vehicle, service, date and an available time.
4. Press **تأكيد الحجز التجريبي** or type **تأكيد الحجز**.
5. Check the generated reference in **حجوزاتي** and try cancelling the booking.

### Example prompts | أمثلة للاختبار

| Scenario | Example |
| --- | --- |
| Book maintenance | أبي أحجز موعد صيانة |
| Find a spare part | هل تتوفر فحمات الفرامل لسيارة كامري 2022؟ |
| Check a price | كم تكلفة تغيير الزيت؟ |
| Follow up on maintenance | S21 |
| Simulate a timeout | S33 |
| Confirm a selected appointment | تأكيد الحجز |

## Technical overview

- **Frontend:** HTML5, CSS3 and vanilla JavaScript.
- **Hosting:** GitHub Pages, deployed from the `main` branch.
- **Demo data:** Built-in vehicle, service and inventory examples.
- **State:** Browser local storage for demo reservations; no server database.
- **QA:** Service-code validation, unavailable/past appointment slots, duplicate bookings, confirmation via chat or button, simulated timeout and cancellation.

The website is informed by the AutoSanad Google Colab experiments on tool-calling, structured validation, retrieval and citation checking. The current website uses deterministic demo logic; it does not call a live LLM or real maintenance APIs.

### Run locally

Clone the repository and open `index.html` in your browser:

```bash
git clone https://github.com/shoda55/autosanad-assistant.git
cd autosanad-assistant
```

No package installation or API key is required for this prototype.

## Project status

**Interactive prototype / نسخة تجريبية.** All prices, inventory levels, maintenance statuses and appointments are sample data. No actual workshop booking, payment, or inventory request is made.

---
Developed by **Shahad Abdulaziz · شهد عبدالعزيز**
