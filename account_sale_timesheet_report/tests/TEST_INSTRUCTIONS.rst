Setup:

- Install account_sale_timesheet_report
- Open Sales App
- Create service product "Test Support" with "Invoicing Policy" set to "Based on Timesheets" and "Create on Order" set to "Task"
- Open Project App
- Create project "Test Project" and enable "Billable" in the settings

Create Order and Timesheets:

- Open Sales App
- Create new quotation with arbitrary customer
- In tab "Other Info" set "Project" to "Test Project"
- Add a line with "Test Support" and quantity 10
- Confirm the order
- Open Timesheets App
- Log 2 hours on the task of the order with description "First line", press Enter and enter "Second line"
- Log 3 hours on the same task on another day

Check Sale Order Report:

- Open the sales order
- Print "Timesheet Report"
- Check if the report shows project and period
- Check if the timesheets are grouped under the order line with subtotal "05:00"
- Check if the description is shown on two lines
- Check if "Order Summary" shows ordered "10:00", invoiced "00:00" and remaining "10:00"

Check Invoice Reports:

- On the sales order click "Create Invoice" and create a regular invoice
- Confirm the invoice
- Print "Timesheet Report"
- Check if the report shows the two timesheets and total "05:00"
- Check if "Order Summary" shows invoiced "05:00" and remaining "05:00"
- Print "Invoices with Timesheet"
- Check if the invoice is followed by the section "Timesheet Report" with the same timesheets
