The system ensures fairness and automation in payroll processing and enables employees to transparently track their monthly earnings. Main features:
Allow employees to submit attendance, overtime, and reimbursement requests securely and reliably.
Enable admins to generate accurate payslips for all employees based on locked attendance and claims.

# 1. Key Business Rules

## 1. Attendance

- Only one entry per weekday is allowed.
- No entries allowed on weekends.
- Late or early check-in rules are ignored.

## 2. Overtime

- Maximum of 3 hours per day.
- Can be logged for weekends.
- Cannot be future-dated.

## 3. Reimbursement
- Must include both amount and description.
- Will be included only if submitted before payroll is run.

## 4. Payroll

- Can only be triggered once per payroll period.
- Once payroll is generated, all related data is frozen.

# 2. System Roles

1. Employee

- Submits attendance.
- Logs overtime hours (up to 3/day).
- Submits reimbursements.
- Views their payslip.

2. Admin

- Defines payroll periods.
- Triggers payroll generation.
- Views all employee payslip summaries.


# 3. Payroll Calculation Rules

<img width="692" alt="image" src="https://github.com/user-attachments/assets/d905c340-8be9-470c-8f29-e80af30ebc4a" />

Formula:
```
Per Day Salary = Monthly Salary / Working Days  
Per Hour Salary = Per Day Salary / 8  
Paid Salary = Attendance Days * Per Day Salary  
Overtime Pay = Total OT Hours * Per Hour Salary * 2  
Total Reimbursement = Sum of all reimbursement amounts  
Take-Home Pay = Paid Salary + Overtime Pay + Total Reimbursement
```

# 4. Data Flow

- [Employee] → Submit Attendance/Ontime/Reimbursement → [Database]
- [Admin] → Define Payroll Period → Run Payroll (Locks Data)
- [Admin] → Calculates Take-Home Pay → Generates Payslip
- [Employee/Admin] → View Payslip

# 5. Audit logs

- Any modified actions on DB, will creating logs on table audit_logs