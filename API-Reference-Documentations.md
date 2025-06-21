# 1. Auth

- Basic Authentication is used for both employee and admin routes.
- Admin routes are protected with an additional AdminPrivilegeMiddleware.
- Passwords are stored hashed (bcrypt).
- API tokens and sessions can be extended in future with JWT for stateless auth.
- Auth Format (Header): `Authorization: Basic base64(username:password)`


# 2. Employee Endpoints
All endpoints under /private/employee use Basic Auth.

## 2.1 Submit Attendance
`POST /private/employee/attendance/submit`

Description: 
Submit attendance for a specific date. One submission per weekday is allowed. Any request for same day will replacing the saved records.

Request Body:
```
{
  "user_id": 1,
  "date": "2025-06-12",
  "check_in_time": "2025-06-12T08:30:00Z",
  "check_out_time": "2025-06-12T18:00:00Z"
}
```

## 2.2 Submit Overtime
`POST /private/employee/overtime/submit`

Description: 
- Submit overtime (maximum 3 hours/day). Can be submitted for any day.

Request Body:
```
{
  "user_id": 1,
  "date": "2025-06-20",
  "durations": 3
}
```

## 2.3 Submit Reimbursement

`POST /private/employee/reimbursement/submit`

Description: 
- Submit a reimbursement request that will be added to the payslip.

Request Body
```
{
  "user_id": 1,
  "date": "2025-04-20",
  "amount": 251000,
  "description": "team dinner"
}
```

## 2.4 Get Employee Payslip

`GET /private/employee/payslips/:period_id`

Description: 
- Retrieve payslip breakdown for a specific payroll period.

Path Parameters:
- period_id: ID of the payroll period.

Example:
 - GET `/private/employee/payslips/23`

Response:
```
{
  "base_salary": 6000000,
  "attendance_days": 20,
  "attendance_deduction": 600000,
  "overtime_hours": 8,
  "overtime_amount": 480000,
  "reimbursements": [
    { "amount": 150000, "description": "Team dinner" }
  ],
  "take_home_pay": 5880000
}
```

# 3. Admin Endpoints

All endpoints under /private/admin require Basic Auth and Admin Privileges.

## 3.1 Run Payroll

`POST /private/admin/generate-payroll/:period_id`

Description: 
- Generate payroll for the given period. This operation locks data for the period.

Path Parameter:
- period_id: Payroll period ID

Request Example:
- `POST /private/admin/generate-payroll/22`

Request Body (ignored):  
- Can be empty or omitted.

## 3.2 Get All Payslips Summary

`GET /private/admin/payslips/:period_id`

Description: 
- View a summary of all employee payslips for a given period.

Example:
- GET /private/admin/payslips/22
Response:
```
{
  "summary": [
    {
      "user_id": 1,
      "username": "johndoe",
      "take_home_pay": 5400000
    },
    ...
  ],
  "total_payout": 154000000
}
```

## 3.3 Get Specific Employee Payslip

`GET /private/admin/payslips/:period_id/:user_id`

Description: 
- Get full payslip breakdown for one employee.

Example:
- `GET /private/admin/payslips/23/1`
Response: 
- (Same as employee payslip response)

# 4. Postman collections

Download, and try it!.

[hris_system.postman_collection.json](https://github.com/user-attachments/files/20846385/hris_system.postman_collection.json)

