# Apollo Hospitals — Appointment No-Show & Patient Engagement Analysis

A Python exploratory data analysis (EDA) project for Apollo Hospitals to understand appointment no-shows, patient engagement, booking behaviour, revenue loss, and doctor/service quality across 15 cities in India.

## Business problem

Apollo Hospitals operates through in-clinic consultations, video consults, and home visits. Patients book via the Apollo App, website, call centre, walk-in, and partner apps. A significant share of booked appointments result in no-shows, hurting doctor utilisation, revenue, and patient health outcomes.

The objective of this analysis is to surface actionable insights across:

- Appointment volume trends (2022–2024)
- Outcome split: Completed, No-Show, Cancelled, Scheduled
- No-show rates by specialty, city, lead time, slot timing, appointment type, and booking channel
- Reminder effectiveness and repeat/member behaviour
- Patient demographics and visit reasons
- Revenue lost to no-shows and specialty/city revenue patterns
- Doctor utilisation, wait time, satisfaction, and experience-fee relationship

## Dataset

- `apollo_appointments_fact.csv`: 75,000 appointment rows, 52 columns
- `apollo_doctors_dim.csv`: 320 doctor rows, 15 columns
- Join key: `doctor_id`

The raw datasets are **not included** in this repository. To reproduce the analysis, place the two CSV files in the project root before running the notebook.

## Methodology

- Loaded and validated both datasets (shape, dtypes, duplicates, null checks)
- Converted date columns to datetime and joined the doctor dimension on `doctor_id`
- Treated `None` values in chronic condition, membership type, insurance provider, and cancellation reason as valid “not applicable” categories, not missing data
- Calculated no-show rate using `Completed + No-Show + Cancelled` appointments only; `Scheduled` appointments were excluded because they had not happened yet
- Filtered quality metrics (wait time, satisfaction, consultation duration, utilisation) and revenue analysis to `Completed` appointments only
- Used groupby summaries, rates, correlations, and visualisations with pandas and matplotlib

## Key findings

### Outcome split

- **75,000** total appointments across 2022–2024
- **55,275** Completed (73.7%)
- **11,584** No-Show (15.4% of all appointments; **15.9%** on the eligible base excluding Scheduled)
- **5,793** Cancelled (7.7%)
- **2,348** Scheduled (3.1%)

### Booking channels

- Apollo App drives the highest volume: **34,042** bookings
- Website: **18,545**, Call Centre: **11,201**, Walk-In: **7,501**, Partner App: **3,711**
- Apollo App also has the lowest no-show rate (**14.2%**), while Walk-In has the highest (**20.9%**)

### No-show drivers

- Highest no-show specialty: **Psychiatry (24.5%)**; lowest: **Neurology (10.7%)**
- Highest no-show city: **Lucknow (17.2%)**; lowest: **Pune (13.3%)**
- Longer lead time increases no-show risk: **14.3%** for 1–3 days vs **19.1%** for 8–30 days
- Evening slots: **18.4%** no-show vs morning **13.7%**
- Weekends: **18.7%** no-show vs weekdays **14.8%**
- Home Visits: **26.2%** no-show; Video Consults **21.1%**; In-Clinic **12.2%**

### Reminder and engagement effectiveness

- No reminder: **30.2%** no-show
- SMS only: **16.3%**
- SMS + WhatsApp: **13.5%**
- SMS + WhatsApp + Call: **11.4%** — the strongest reduction
- Patients with a prior no-show are more likely to skip again: **21.1%** vs **15.2%**
- Apollo members attend more reliably: **12.7%** no-show vs **16.9%** for non-members
- Repeat patients: **8.6%** no-show vs first-time patients: **66.8%**

### Financial impact

- Revenue lost to no-shows: **₹1,97,25,460** (~₹1.97 crore)
- This equals about **21.1%** of revenue realized plus lost consultation fees
- Highest average revenue by specialty: Psychiatry (₹2,640), Neurology (₹2,076), Urology (₹1,989)
- Highest total revenue by city: Bengaluru (₹9,990,616), Delhi (₹9,958,247), Mumbai (₹8,989,613)
- Insurance patients pay lower out-of-pocket amounts on average (₹859 vs ₹1,563 without insurance)

### Doctor utilisation and service quality

- Highest utilisation specialties: Gastroenterology (77.3%), Endocrinology (77.1%), Cardiology (76.8%)
- Average wait time is about **11.6 minutes**, with little variation by time of day
- Correlation between consultation duration and satisfaction is nearly zero (**-0.0035**)
- Doctor experience has a weak positive correlation with consultation fee (**0.276**)

## Recommendations

1. Make the full reminder bundle (SMS + WhatsApp + Call) standard for every booking.
2. Add confirmation calls for bookings made 8+ days in advance.
3. Add extra confirmation or deposits for evening, weekend, and Home Visit slots.
4. Prioritise reminder programmes for patients with prior no-show history.
5. Promote the Apollo App because it has the highest volume and lowest no-show rate.
6. Target high-risk specialties/cities such as Psychiatry, Dermatology, Lucknow, and Mumbai with tailored engagement.

## Tools & skills

- Python (pandas, matplotlib)
- Exploratory Data Analysis (EDA)
- Data cleaning and validation
- Joining fact and dimension tables
- Groupby aggregation and rate calculation
- Data visualisation
- Business reporting and recommendation writing

## Repository contents

```text
.
├── notebooks/
│   └── Apollo_NoShow_Analysis_Final.ipynb
├── reports/
│   └── Apollo_NoShow_Analysis_Final.html
├── docs/
│   ├── business-questions.md
│   └── key-findings.md
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## How to view

- Open the HTML report: [`reports/Apollo_NoShow_Analysis_Final.html`](reports/Apollo_NoShow_Analysis_Final.html)
- Open the notebook: [`notebooks/Apollo_NoShow_Analysis_Final.ipynb`](notebooks/Apollo_NoShow_Analysis_Final.ipynb)

## Author

**Arohi Sharma**  
Data Analyst
