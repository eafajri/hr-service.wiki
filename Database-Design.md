<img width="1261" alt="database_scheme" src="https://github.com/user-attachments/assets/e922bf92-5cc8-4fb2-947b-7cf6d87b6d40" />

# Overview

This schema supports an HR and payroll system. It manages:
- Users (employees & admins)
- Salary history
- Attendance, overtime, reimbursements
- Payroll periods and payslips
- Audit logs

# Entity Descriptions

## users

Stores user credentials and role.

Fields:
* id: Unique user ID
* username, password: Login credentials
* role: employee or admin

## user_salaries
Maintains the history of each user’s base salary over time.

Foreign key: user_id → users.id

Fields:
* amount: Salary amount
* effective_from: When this salary becomes effective
* created_at: Audit timestamp

## employee_attendances
Records daily attendance including check-in/out times.

Unique per user/date.

Foreign key: user_id → users.id

Fields:
* check_in_time, check_out_time
* created_by, updated_by: Audit trail

## employee_overtimes
Tracks extra working hours beyond normal office hours.

One entry per user/date.

Foreign key: user_id → users.id

* Fields: durations: Duration in minutes or hours
* Audit fields for creation and updates

## employee_reimbursements
Captures claimable expenses by employees.

One entry per user/date.

Foreign key: user_id → users.id

Fields:
* amount: Amount of reimbursement
* description: Explanation of claim
* Audit fields

## payroll_periods
Defines time periods (typically monthly) for salary calculation.

Used to group payslips.

Fields:
* period_start, period_end
* working_days: Total working days in period
* status: Enum-like string (open / closed)
* Audit fields

## payroll_payslips
Final calculation result per user for a payroll period.

Foreign keys:
* user_id → users.id
* payroll_period_id → payroll_periods.id

Fields:
- base_salary, attendance_pay, overtime_pay, reimbursement_total, total_take_home
- Breakdown of attendance/overtime
- Audit fields

## audit_logs

<img width="836" alt="image" src="https://github.com/user-attachments/assets/7696bac5-6293-4f60-b132-2f5abdfd22c1" />
