# Business Questions

## Business overview
- How is appointment volume trending across months and quarters from 2022 to 2024?
- What is the split of outcomes across completed, no-show, cancelled, and scheduled appointments?
- Which booking channels drive the highest volume and how does the channel mix look?

## No-show analysis
- Which specialties and cities have the highest and lowest no-show rates?
- How does booking lead time affect the probability of a no-show?
- Do evening slots, weekends, and longer-lead bookings see higher dropout?
- Which appointment types and booking channels carry the most no-show risk?

## Reminder and engagement effectiveness
- How much does reminder type reduce no-show rates compared to no-reminder patients?
- Does prior no-show history predict future no-show behaviour?
- Do Apollo members and repeat patients show better attendance than non-members and first-time patients?

## Patient and demographic segmentation
- How do age group, gender, and chronic condition status influence no-show likelihood?
- Which visit reasons are most common and are some associated with higher dropout?
- What does the patient age distribution look like within specialties like Paediatrics, Gynaecology, and Psychiatry?

## Financial performance
- How much revenue is being lost to no-shows?
- How does average revenue vary across specialties and appointment types?
- Which cities generate the most revenue and what is the payment mode mix?
- How does insurance coverage affect what patients pay out of pocket?

## Doctor utilisation and service quality
- Which specialties have the highest and lowest doctor utilisation rates?
- How long are patients waiting and does it vary by specialty or time of day?
- Is there a relationship between consultation duration and patient satisfaction?
- How does doctor experience relate to the fee charged?

## Important analysis notes
- Quality metric columns are null for all non-Completed rows; filter to Completed before analysing wait time, satisfaction, consultation duration, and utilisation.
- Revenue columns are zero for non-Completed rows; scope revenue analysis to Completed appointments.
- For no-show rate, divide no-show count by the total of Completed + No-Show + Cancelled, excluding Scheduled.
- `None` in chronic condition, membership type, insurance provider, and cancellation reason means “not applicable”, not missing.
