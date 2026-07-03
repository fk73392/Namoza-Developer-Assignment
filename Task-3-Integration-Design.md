# Task 3 – Integration Design

## Integration Architecture

When a patient submits the consultation form, the frontend first validates the **Name**, **Phone Number**, and **Clinic Preference** fields. Once validation is successful, the page triggers a GTM event using:

```javascript
window.dataLayer.push({
    event: "consultation_form_submitted"
});
```

Google Tag Manager forwards this event to **Google Analytics 4 (GA4)**, where it is configured as a conversion event and imported into **Google Ads** to optimize campaigns for consultation bookings.

Simultaneously, the frontend sends the form data through a secure **HTTPS POST** request to a **Backend REST API**.

I would use a **Direct API Call to the HubSpot CRM API** instead of HubSpot Forms, Zapier, or Make because it provides complete control over validation, business logic, phone-number deduplication, error handling, and future scalability while reducing dependency on third-party automation tools.

The backend first searches HubSpot using the submitted **phone number**.

> **Important:** HubSpot's default deduplication works on **email**, not **phone number**. Since this landing page only collects the patient's phone number, the backend must explicitly search for an existing contact before creating a new one.

If a matching phone number exists and the patient information matches, the contact is updated.

If no matching phone number exists, a new contact is created with:

- Name
- Phone Number
- Clinic Preference
- Source = **Google Ads – Consultation Landing Page**
- Lead Status = **New Enquiry**

If the same phone number is submitted with a different patient name, I would **not overwrite** the existing patient record. Instead, I would create a new enquiry activity linked to that contact and flag it for manual review because family members often share the same phone number in healthcare scenarios.

After HubSpot confirms the contact creation or update, the backend immediately calls the **Karix WhatsApp Business API** to send an automated confirmation message.

Finally, the **consultation_form_submitted** conversion is recorded through the GTM–GA4 integration so Google Ads can optimize future campaigns.

---

# Biggest Failure Point & Fallback Strategy

The biggest failure point is the period between the patient submitting the form and HubSpot successfully saving the contact. Network interruptions, HubSpot API downtime, or rate limiting could prevent the enquiry from being stored.

To avoid losing leads, every submission should first be stored in a temporary database or message queue before calling the HubSpot API.

If the API request fails, the system should retry automatically using exponential backoff (30 seconds, 60 seconds, and 120 seconds). Every failed request should be logged with timestamps, request IDs, and error messages. If all retries fail, an alert should notify the operations team while the enquiry remains safely stored for later processing.

---

# WhatsApp SLA (Within 2 Minutes)

The WhatsApp confirmation message should only be triggered after HubSpot confirms that the contact has been successfully created or updated.

A background worker immediately processes the Karix API request so the user's browser is not blocked.

The application continuously monitors:

- API response time
- Queue length
- Retry count
- Message delivery status

If message delivery exceeds **2 minutes**, or if the Karix API returns an error, the monitoring system generates an automated alert for the support team. This ensures compliance with the required SLA while minimizing delayed patient communication.

---

# Architecture Diagram

```text
                         Patient
                            │
                            ▼
             Landing Page (HTML/CSS/JavaScript)
                            │
                            ▼
              Client-side Validation
                            │
                            ├────────────► window.dataLayer.push()
                            │                     │
                            │                     ▼
                            │              Google Tag Manager
                            │                     │
                            │                     ▼
                            │              Google Analytics 4
                            │                     │
                            │                     ▼
                            │             Google Ads Conversion
                            │
                            ▼
                 Backend REST API (HTTPS)
                            │
                            ▼
              Search HubSpot by Phone Number
                            │
             ┌──────────────┴──────────────┐
             │                             │
             ▼                             ▼
      Update Contact                Create Contact
             │
             ▼
     Karix WhatsApp API
             │
             ▼
   WhatsApp Confirmation Sent
```