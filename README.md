# Foreign Staff Payroll

Home of the foreign-worker payroll system for the Thong Kee outlets. It will pull staff clock-ins from Hik-Connect, then turn them into salary, payment vouchers, and the Public Bank, EPF and SOCSO files.

The system itself is still being planned. This repo starts with the tool finance already uses.

## tools/pv_generator.html

The **Payment Voucher Generator** (version 09 from finance). Open it at **https://converter-csv.github.io/foreign-payroll/** in Chrome; nothing needs installing, and no login is needed.

The page is public. Outlet changes made in Outlet Setup save only in that browser on that computer; nobody else's copy changes. To change the starting setup for everyone, use Save to File and commit the new file here.

1. **Outlet Setup** (PIN-protected): each company's name, PV code, address and outlet manager. There are 14 companies; Botanic (`BOT`) was added in v09.
2. **Generate PVs:** upload one monthly salary Excel per outlet. The tool matches each file to its company by a keyword in the file name, then builds one voucher per staff member:
   - PV number: `<CODE>PV<YY>-<MM>-<seq>`
   - Salary by daily rate × days, meal allowance, OT, deduction, bonus, EPF, SOCSO, borrowings, return of borrowings
   - Grand total
3. Print one voucher, one outlet's vouchers, or all of them.

The vouchers left over from finance's last preview, which held staff names, passport numbers and pay, were removed before this file was committed. The tool code and outlet setup are unchanged from v09.

## Keep out of this repo

Salary sheets, Hik exports, staff lists and the planning questionnaire all hold staff personal data, so `.gitignore` blocks Excel and CSV files. Keep them on the office PC or in the finance Drive.
