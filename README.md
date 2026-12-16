
# Apollo Hospitals – Appointment No-Show & Patient Engagement Analysis

## Project Overview

Apollo Hospitals operates across multiple cities in India, offering in-clinic consultations, video consultations, and home visits. Appointment no-shows create operational inefficiencies, affect doctor utilization, and result in potential revenue loss.

This project focuses on analysing appointment patterns, identifying factors contributing to patient no-shows, evaluating reminder effectiveness, and understanding revenue and doctor performance.

The objective is to generate actionable insights that can help Apollo Hospitals improve appointment attendance, strengthen patient engagement, optimize resource utilization, and minimize potential revenue loss.

## Business Objectives

- Analyse appointment trends and booking patterns from 2022 to 2024.
- Identify specialties, cities, appointment types, and time slots with higher no-show rates.
- Evaluate the effectiveness of patient reminders and engagement strategies.
- Understand how patient demographics and previous appointment behaviour influence attendance.
- Analyse revenue performance across specialties and consultation types.
- Evaluate doctor utilization, waiting time, and patient satisfaction.
- Recommend strategies to reduce no-shows and improve operational efficiency.

## Dataset Overview

The analysis uses two datasets:

| Dataset | Description |
|---|---|
| Appointments Fact | 75,000 appointment records containing patient, doctor, booking, appointment status, revenue, and engagement information. |
| Doctors Dimension | 320 doctor records containing specialty, experience, consultation fees, ratings, and hospital details. |

The datasets were joined using `doctor_id` to create an enriched analytical dataset.

## Tools & Technologies

- **Python:** Data analysis and exploratory data analysis.
- **Pandas & NumPy:** Data cleaning, transformation, feature engineering, and aggregation.
- **Matplotlib & Seaborn:** Data visualization.
- **Jupyter Notebook:** Analysis and documentation.

## Key Analysis & Business Insights

### 1. Appointment and Booking Analysis
- Analysed 75,000 appointments across 2022–2024.
- Evaluated monthly and quarterly appointment trends.
- Identified Apollo App as the highest-volume booking channel.
- Examined appointment outcomes across Completed, No-Show, and Cancelled categories.

### 2. No-Show Analysis
- Psychiatry recorded the highest no-show rate at **24.52%**, followed by Dermatology at **21.25%**.
- Lucknow recorded the highest city-level no-show rate at **17.19%**, followed by Mumbai at **17.04%**.
- Home Visits had the highest no-show rate at **26.25%**, followed by Video Consultations at **21.06%**.
- Weekend appointments recorded an **18.68%** no-show rate compared with **14.84%** on weekdays.
- Appointments booked 15–30 days in advance had a **20.03%** no-show rate, indicating higher attendance risk for longer booking lead times.

### 3. Patient Engagement & Reminder Effectiveness
- Appointments without reminders had a **30.16%** no-show rate.
- SMS reminders reduced the observed no-show rate to **16.27%**.
- SMS + WhatsApp reminders recorded a **13.51%** no-show rate.
- SMS + WhatsApp + Call recorded the lowest no-show rate at **11.41%**.
- The combined reminder strategy showed a **62.17% lower no-show rate** compared with appointments without reminders.

### 4. Patient Demographics & Behaviour
- Patients aged 31–45 recorded the highest no-show rate at **18.05%**.
- Female and male patients showed relatively similar no-show rates.
- Repeat patients demonstrated substantially lower observed no-show rates than first-time patients.
- Chronic conditions such as Asthma and Heart Disease showed comparatively higher no-show rates among the analysed patient groups.

### 5. Financial Performance
- Estimated potential revenue loss from no-show appointments was approximately **₹1.62 crore** (₹16.21 million).
- Revenue analysis was restricted to completed appointments.
- Psychiatry recorded the highest average revenue per completed appointment at approximately ₹2,640.
- Home Visits generated the highest average revenue per completed appointment at approximately ₹1,960, compared with In-Clinic and Video Consultations.
- Insurance providers were compared based on average revenue, out-of-pocket payments, and total realized revenue.

### 6. Doctor Utilization & Service Quality
- Gastroenterology recorded the highest average doctor utilization at **77.26%**.
- Psychiatry recorded the lowest average utilization at **76.18%**.
- Average waiting times across specialties were relatively consistent.
- Ophthalmology recorded the highest average waiting time at approximately 12 minutes.
- Consultation duration showed almost no linear correlation with patient satisfaction (correlation coefficient: **-0.0035**).

## Key Business Recommendations

1. **Strengthen reminder strategies:** Expand multi-channel reminders using SMS, WhatsApp, and follow-up calls, particularly for high-risk appointments.
2. **Prioritize high-risk specialties:** Investigate appointment barriers in Psychiatry and Dermatology to improve attendance.
3. **Improve weekend attendance:** Introduce targeted engagement campaigns and appointment confirmation procedures for weekend bookings.
4. **Optimize booking lead time:** Use additional confirmation reminders for appointments scheduled several weeks in advance.
5. **Reduce potential revenue loss:** Introduce appointment reconfirmation, cancellation tracking, and waitlist-based slot replacement.
6. **Improve resource planning:** Monitor doctor utilization and waiting times to identify opportunities for better scheduling.
7. **Strengthen first-visit engagement:** Develop personalized communication and follow-up strategies for new patients.

## Project Outcome

The analysis highlights that appointment no-shows are influenced by several operational and behavioural factors, including appointment type, specialty, booking lead time, and patient engagement.

The findings indicate that structured multi-channel reminders, targeted interventions for high-risk appointment categories, and improved scheduling practices can help healthcare providers improve attendance and operational efficiency.

The estimated potential revenue loss also highlights the financial importance of addressing missed appointments.

## Conclusion

This project demonstrates how data analytics can transform healthcare appointment data into actionable business insights. By combining patient behaviour analysis, operational performance, engagement effectiveness, and financial analysis, the project provides a data-driven foundation for improving patient attendance and healthcare resource utilization.

---

*Note: This project uses an analytical dataset. Revenue loss is an estimate based on average revenue from comparable completed appointments, not an actual recorded financial loss. Observed differences in no-show rates do not establish causation.*

 
