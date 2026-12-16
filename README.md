# Apollo Hospitals — Appointment No-Show Analysis

Python EDA project analysing 75,000 appointments (2022–2024) to understand no-shows, patient engagement, revenue loss, and doctor utilisation across 15 cities.

## Key findings

- **Outcome split:** 55,275 Completed (73.7%), 11,584 No-Show (15.9% of eligible), 5,793 Cancelled, 2,348 Scheduled.
- **Revenue at risk:** ₹1,97,25,460 lost to no-shows (~21.1% of potential revenue).
- **Reminders work:** No reminder 30.2% no-show → SMS+WhatsApp+Call 11.4%.
- **Risk drivers:** higher with 8–30 day lead time, evening/weekend slots, Home Visit (26.2%), Walk-In (20.9%), Psychiatry (24.5%), prior no-show history (21.1%).
- **Good signals:** Apollo App lowest no-show (14.2%); members 12.7% vs 16.9%; repeat patients 8.6% vs first-time 66.8%.

## Recommendations

- Make SMS + WhatsApp + Call reminders standard; confirm long-lead bookings.
- Add extra confirmation for evening/weekend and Home Visit slots.
- Target prior no-show patients and high-risk specialties/cities.
- Promote Apollo App bookings.

## Tools

- Python, pandas, matplotlib, Jupyter
- EDA, data cleaning, fact–dimension join, groupby/rate analysis, visualisation

## Files

- Notebook: [`notebooks/Apollo_NoShow_Analysis_Final.ipynb`](notebooks/Apollo_NoShow_Analysis_Final.ipynb)
- HTML report: [`reports/Apollo_NoShow_Analysis_Final.html`](reports/Apollo_NoShow_Analysis_Final.html)
- Details: [`docs/key-findings.md`](docs/key-findings.md) · [`docs/business-questions.md`](docs/business-questions.md)

## Notes

- No-show rate denominator = Completed + No-Show + Cancelled (Scheduled excluded).
- Quality/revenue metrics analysed on Completed appointments only.
- Raw CSVs not included (place `apollo_appointments_fact.csv` and `apollo_doctors_dim.csv` in project root to reproduce).

## Author

**Arohi Sharma**
