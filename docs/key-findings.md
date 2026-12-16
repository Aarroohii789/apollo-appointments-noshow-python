# Key Findings

## Dataset and scope

- Appointments analysed: 75,000 (2022–2024)
- Appointment fact table: 52 columns; doctor dimension: 15 columns; joined on `doctor_id`
- No-show rate denominator excludes Scheduled appointments

## Outcome split

| Status | Count | Share |
|---|---:|---:|
| Completed | 55,275 | 73.7% |
| No-Show | 11,584 | 15.4% |
| Cancelled | 5,793 | 7.7% |
| Scheduled | 2,348 | 3.1% |

## Highest and lowest no-show rates

### By specialty
- Highest: Psychiatry 24.5%, Dermatology 21.3%, ENT 19.0%
- Lowest: Neurology 10.7%, Paediatrics 12.2%, Cardiology 14.0%

### By city
- Highest: Lucknow 17.2%, Mumbai 17.0%, Delhi 16.9%
- Lowest: Pune 13.3%, Indore/Coimbatore 14.1%, Chennai 15.0%

## Behavioural findings

- 8–30 day lead bookings: 19.1% no-show vs 1–3 day bookings: 14.3%
- Evening: 18.4% vs Morning: 13.7%
- Weekend: 18.7% vs Weekday: 14.8%
- Home Visit: 26.2%, Video Consult: 21.1%, In-Clinic: 12.2%
- Walk-In: 20.9% no-show; Apollo App: 14.2%

## Reminder effectiveness

| Reminder type | No-show rate |
|---|---:|
| No Reminder | 30.2% |
| SMS Only | 16.3% |
| SMS + WhatsApp | 13.5% |
| SMS + WhatsApp + Call | 11.4% |

- Prior no-show history: 21.1% vs no prior history: 15.2%
- Apollo members: 12.7% vs non-members: 16.9%
- Repeat patients: 8.6% vs first-time patients: 66.8%

## Financial impact

- Revenue lost to no-shows: ₹1,97,25,460 (~₹1.97 crore), about 21.1% of potential revenue
- Highest average revenue per completed appointment: Psychiatry ₹2,640, Neurology ₹2,076, Urology ₹1,989
- Highest total completed revenue by city: Bengaluru ₹9.99M, Delhi ₹9.96M, Mumbai ₹8.99M
- Insurance patients pay lower out-of-pocket amounts on average (₹859 vs ₹1,563)

## Doctor quality findings

- Highest utilisation: Gastroenterology 77.3%, Endocrinology 77.1%, Cardiology 76.8%
- Average wait time: ~11.6 minutes, nearly flat across morning/afternoon/evening
- Consultation duration vs satisfaction correlation: -0.0035 (virtually none)
- Doctor experience vs consultation fee correlation: 0.276 (weak positive)

## Recommendations

1. Standardise full reminders (SMS + WhatsApp + Call).
2. Confirm long-lead bookings with a call.
3. Add extra confirmation for evening/weekend and Home Visit slots.
4. Target patients with prior no-show history.
5. Encourage Apollo App bookings.
6. Focus interventions on high no-show specialties/cities.
