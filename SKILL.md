---
name: form-8621-filler
description: Fill IRS Form 8621 (PFIC reporting) given user-provided tax data. 
  Use this skill whenever a user wants to fill out, complete, or populate Form 8621 
  or any IRS PFIC-related form. Triggers on: "fill form 8621", "complete my PFIC form", 
  "IRS 8621 with my data".
---

# Form 8621 Filler

## Workflow

1. Ask user for their Form 8621 data (name, TIN, PFIC name, elections, income amounts)
2. Check if the PDF has fillable fields:
   `python scripts/check_fillable_fields.py form_8621.pdf`
3. If fillable: extract fields, map to user data, fill with fill_fillable_fields.py
4. If not fillable: use structure extraction or visual approach (see FORMS.md)
5. Output filled PDF to /mnt/user-data/outputs/

## Field Mapping Reference

| User Data         | Field Purpose              |
|-------------------|---------------------------|
| Taxpayer name     | Name fields, top of form  |
| TIN               | SSN/EIN field             |
| PFIC fund name    | Part I, Line 1b           |
| Tax year          | Header                    |
| Elections (MTM/QEF/§1291) | Part II checkboxes |
