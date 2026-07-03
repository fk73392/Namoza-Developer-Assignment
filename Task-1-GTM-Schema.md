# Task 1 – Google Tag Manager (GTM) Event Schema

**Candidate:** Faiz Khan

**Client:** OrthoNow

**Assignment:** Namoza Developer Assignment

---

## GTM Event Schema

| Event Name | Trigger Type | Key Parameters (Minimum 3) | Purpose |
|------------|-------------|----------------------------|---------|
| `clinic_page_view` | Page View | `clinic_name`, `city`, `page_url` | Track visits to clinic pages |
| `call_now_click` | Button Click | `clinic_name`, `page_name`, `phone_number` | Measure phone call enquiries |
| `whatsapp_click` | Link Click | `clinic_name`, `page_name`, `device_type` | Measure WhatsApp enquiries |
| `patient_guide_download` | Form Submit + File Download | `patient_name`, `phone_number`, `guide_name` | Lead generation tracking |
| `booking_step_1_complete` | Custom Event (dataLayer) | `clinic_name`, `specialty`, `step_number` | Booking funnel step 1 |
| `booking_step_2_complete` | Custom Event (dataLayer) | `patient_name`, `phone_number`, `preferred_date` | Booking funnel step 2 |
| `booking_completed` | Form Submit | `booking_id`, `clinic_name`, `specialty` | Primary conversion tracking |
| `blog_scroll` | Scroll Depth (75% / 90%) | `article_title`, `scroll_percentage`, `page_url` | Content engagement |

---

# Booking Form dataLayer JSON Examples

## Step 1

```javascript
window.dataLayer = window.dataLayer || [];

window.dataLayer.push({
    event: "booking_step_1_complete",
    step_number: 1,
    clinic_name: "Bengaluru",
    specialty: "Orthopaedics"
});
```

---

## Step 2

```javascript
window.dataLayer.push({
    event: "booking_step_2_complete",
    step_number: 2,
    patient_name: "Rahul Sharma",
    phone_number: "9876543210",
    preferred_date: "2026-07-05"
});
```

---

## Step 3

```javascript
window.dataLayer.push({
    event: "booking_completed",
    step_number: 3,
    booking_id: "BK1001",
    clinic_name: "Bengaluru",
    specialty: "Orthopaedics"
});
```

---

# Google Ads Conversion

The **`booking_completed`** event should be imported into **Google Ads** because it represents a successfully completed consultation booking. Using this event as the primary conversion helps Google Ads optimize campaigns toward users who are more likely to complete a consultation booking rather than only visiting the landing page.