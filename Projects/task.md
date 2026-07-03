# Task 01: OrthoNow - GTM Event Schema & Funnel Tracking

**Client:** OrthoNow (9 clinics: Bengaluru, Hyderabad, Chennai)
**Objective:** Full event tracking implementation before paid campaigns go live.

## 1. Complete GTM Event Schema

| Event Name | Trigger Type | Key Parameters (Min 3) | GA4 Report / Audience |
|---|---|---|---|
| `booking_step_complete` | Custom DataLayer Push (Front-end JS on step submit) | `step_number` (int), `step_name` (string), `clinic_location` (string), `specialty` (string) | Funnel Exploration (Step-level drop-off)<br>Audience: "Booking Started", "Booking Completed" |
| `call_now_clicked` | Click Trigger (CSS Class: `.cta-call-btn`) | `button_location` (homepage/clinicpage/landing), `clinic_name` (string), `phone_number` (string) | Events Report<br>Audience: "High Intent Callers" |
| `whatsapp_chat_opened` | Click Trigger (ID: `wa-widget-btn`) | `widget_location` (fixed-bottom-right), `page_url` (string), `wa_phone_number` (string) | Events Report<br>Audience: "WhatsApp Enquirers" |
| `patient_guide_downloaded` | Form Submit Trigger (ID: `guide-form`) | `guide_name` (string), `lead_phone` (string, redacted from DL), `form_completion_time` (int) | Conversions Report<br>Audience: "Guide Downloaders" (Remarketing) |
| `clinic_page_viewed` | Pageview Trigger (URL contains `/clinic/`) | `clinic_name` (string), `clinic_city` (string), `page_url` (string) | Pages & Screens Report<br>Audience: "Clinic Page Visitors" |
| `blog_article_read` | Scroll Depth Trigger (75% threshold) | `article_title` (string), `article_category` (string), `time_on_page` (int) | Engagement Report<br>Audience: "Blog Engagers" (Retargeting) |
| `consultation_form_submitted` | Custom DataLayer Push (Landing page form submit) | `form_type` ("consultation"), `lead_phone` (string), `lead_name` (string), `source_campaign` ("Google Ads") | Conversions Report, Google Ads Import<br>Audience: "Consultation Leads" |

## 2. Three-Step Booking Form - Funnel Implementation

### Critical Implementation Note (Interviewer's Trap)

GTM cannot natively detect multi-step form transitions because the page doesn't reload and DOM changes dynamically. The Front-end Developer must explicitly push `dataLayer` events on each step's "Continue" click. GTM will only listen to these pushes.

### A. GTM Trigger Configuration

- **Step 1 Fires:** `event` equals `booking_step_complete` AND `step_number` equals `1`
- **Step 2 Fires:** `event` equals `booking_step_complete` AND `step_number` equals `2`
- **Step 3 Fires:** `event` equals `booking_step_complete` AND `step_number` equals `3`

### B. DataLayer Push JSON (Actual Code)

**Step 1 - Location & Specialty** (User clicks "Continue" after selection)

```json
window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement"
});
```

**Step 2 - Patient Details** (User clicks "Continue" after filling Name/Phone/Date)

```json
window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement",
  "preferred_date": "2026-07-10"
});
```

*(Phone intentionally omitted from DL to avoid PII exposure in analytics.)*

**Step 3 - Booking Confirmed** (User clicks "Confirm Booking" and API returns success)

```json
window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement",
  "booking_reference": "BK-20260702-0042"
});
```

### C. How to Surface Drop-off in GA4 Funnel Exploration

1. In GA4, create a new Funnel Exploration.
2. Set Step 1 = event: `booking_step_complete` with `step_number = 1`.
3. Set Step 2 = event: `booking_step_complete` with `step_number = 2` (Condition: Must follow Step 1).
4. Set Step 3 = event: `booking_step_complete` with `step_number = 3` (Condition: Must follow Step 2).
5. GA4 will automatically show the drop-off percentages between Step 1→2 and Step 2→3, allowing us to pinpoint exactly where users abandon the booking process.

### D. Briefing the Front-end Dev Team

> Please add the exact `window.dataLayer.push()` JSON snippets on the success callback of each step's "Continue" button. Step 1 fires after location selection, Step 2 after details entry, Step 3 after the final API confirmation. Do not push phone numbers. We'll test in GTM Preview mode.

## 3. Google Ads Conversion Action Recommendation

**Chosen Conversion:** `consultation_form_submitted`

### Reason

1. **Highest Intent:** This is a qualified lead actively requesting a doctor's appointment. It sits much closer to revenue than a PDF download or a call click.
2. **Volume Balance:** It has sufficient volume (improving it from 2.1%) for Google's automated bidding (Target CPA/Max Conversions) without being too rare (unlike final booking confirmations, which have more friction).
3. **Signal Quality:** Unlike "Call Now" clicks (which could be accidental) or WhatsApp opens (which could be spam), a form submit requires deliberate effort (typing name and phone). This gives Google Ads a cleaner conversion signal to optimize toward.

### Why not others?

- **`booking_step_complete` (Step 3):** Too low volume currently; will delay algorithm learning.
- **`patient_guide_downloaded`:** Low intent; users just want free content, not a visit.
- **`call_now_clicked`:** High noise; inconsistent quality.
