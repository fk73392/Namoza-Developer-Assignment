# Namoza Developer Assignment

**Candidate:** Faiz Khan

This repository contains my submission for the **Namoza Developer Assignment**. The assignment consists of three tasks focused on Google Tag Manager (GTM) event tracking, a responsive landing page, and CRM integration architecture for OrthoNow.

---

# Repository Structure

```
Namoza-Developer-Assignment
│
├── README.md
│
├── Task-1-GTM-Schema.md
│
├── Task-3-Integration-Design.md
│
└── LandingPage
    ├── index.html
    └── screenshots
        └── PageSpeed-Mobile.png
```

---

# Task 1 – GTM Event Schema

Designed a Google Tag Manager event tracking plan for the OrthoNow website.

### Deliverables

- GTM Event Schema
- Booking Funnel Events
- dataLayer JSON Examples
- Google Ads Conversion Strategy

**Events Covered**

- Clinic Page View
- Call Now Click
- WhatsApp Click
- Patient Guide Download
- Booking Funnel (Step 1 & Step 2)
- Booking Completed
- Blog Scroll Tracking

---

# Task 2 – Landing Page

Developed a responsive healthcare landing page using **HTML, CSS, and Vanilla JavaScript**.

### Features

- Responsive mobile-first layout
- Healthcare-focused landing page
- Name & Phone consultation form
- Trust section (ratings, clinics, specialists)
- Thank-you message without page reload
- Google Tag Manager `dataLayer.push()` implementation
- Single self-contained HTML file
- Lighthouse Performance Score: **100**

### Technologies

- HTML5
- CSS3
- Vanilla JavaScript

---

# Task 3 – Integration Design

Designed an end-to-end CRM integration architecture.

### Integration Flow

Landing Page

↓

Google Tag Manager (GTM)

↓

Google Analytics 4 (GA4)

↓

Backend REST API

↓

HubSpot CRM API

↓

Karix WhatsApp Business API

↓

Google Ads Conversion

### Key Design Decisions

- Direct HubSpot CRM API integration
- Phone-number-based contact lookup
- Manual review for same phone number with different patient names
- Retry mechanism using exponential backoff
- Queue-based fallback for API failures
- SLA monitoring for WhatsApp delivery

---

# Lighthouse Result

| Metric | Score |
|--------|------:|
| Performance | **100** |
| Accessibility | **88** |
| Best Practices | **100** |
| SEO | **90** |

PageSpeed screenshot is available in:

```
LandingPage/screenshots/PageSpeed-Mobile.png
```

---

# Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Google Tag Manager (GTM)
- Google Analytics 4 (GA4)
- HubSpot CRM API
- Karix WhatsApp Business API
- Google Ads
- Git & GitHub

---

# Submission Checklist

- ✅ Task 1 – GTM Event Schema
- ✅ Task 2 – Responsive Landing Page
- ✅ GTM dataLayer Push Demonstration
- ✅ Lighthouse Performance Screenshot
- ✅ Task 3 – Integration Design
- ✅ GitHub Repository

---

## Candidate

**Faiz Khan**

Thank you for reviewing my submission. I look forward to discussing my implementation during the interview.