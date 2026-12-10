# Foreign Staff Payroll

Home of the foreign-worker payroll system for the Thong Kee outlets. It will pull staff clock-ins from Hik-Connect, then turn them into salary, payment vouchers, and the Public Bank, EPF and SOCSO files.

The system itself is still being planned. This repo starts with the tool finance already uses.

## tools/pv_generator.html

The **Payment Voucher Generator** (version 09 from finance). Open it in a browser; nothing needs installing.

1. **Outlet Setup** (PIN-protected): each company's name, PV code, address and outlet manager. There are 14 companies; Botanic (`BOT`) was added in v09.
2. **Generate PVs:** upload one monthly salary Excel per outlet. The tool matches each file to its company by a keyword in the file name, then builds one voucher per staff member:
   - PV number: `<CODE>PV<YY>-<MM>-<seq>`
   - Salary by daily rate × days, meal allowance, OT, deduction, bonus, EPF, SOCSO, borrowings, return of borrowings
   - Grand total
3. Print one voucher, one outlet's vouchers, or all of them.

The vouchers left over from finance's last preview, which held staff names, passport numbers and pay, were removed before this file was committed. The tool code and outlet setup are unchanged from v09.

## Keep out of this repo

Salary sheets, Hik exports, staff lists and the planning questionnaire all hold staff personal data, so `.gitignore` blocks Excel and CSV files. Keep them on the office PC or in the finance Drive.
