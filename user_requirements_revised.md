# User requirements

## Terms

1. **The treasurer** is the person operating the application on behalf of the building committee.
2. **Resident** is a person responsible for paying building committee dues for exactly one apartment. Each apartment is associated with exactly one resident for the applicable year.
3. A **monetary amount** is a sum of money expressed in New Israeli Shekels (NIS).
4. **Payment** is a monetary amount paid by a resident toward monthly building committee dues.
5. **Annual receipt** is a document acknowledging a resident's payments for a specified year.
6. A **monthly payment record** indicates whether a resident paid the dues for a particular month. A payment date indicates payment, and an empty cell indicates nonpayment.
7. A **session** is the period during which the uploaded CSV file remains available to the system for generating annual receipts.
8. **Required CSV information** is the information needed to calculate residents’ annual payments and generate their annual receipts.

## Enumerations

### Required CSV information

1. Building address
2. Applicable year
3. Fixed monthly dues, expressed as a positive monetary amount
4. A table containing the following information for each resident:
   1. Resident’s name
   2. Apartment number
   3. Monthly payment records covering all 12 months of the applicable year

## Flow

1. The treasurer opens the web application using a browser.
2. The treasurer starts a session by uploading a CSV file containing the required CSV information in any structure.
3. The system performs **Validating the CSV file** after each upload.
4. The system calculates each resident’s annual payment total by multiplying the fixed monthly dues by the number of months in the applicable year for which the resident paid.
5. The treasurer can perform **Requesting an annual receipt** repeatedly during the same session.

## Validating the CSV file

### Terms

1. **CSV issues** are conditions that prevent the system from processing the uploaded CSV file.

### Enumerations

#### CSV issues

1. Missing required CSV information
2. Invalid values
3. Ambiguous information

### Flow

1. The system checks the uploaded CSV file for CSV issues.
2. If the system identifies any CSV issues:
   1. The system informs the treasurer of all identified CSV issues together as soon as possible after the upload.
   2. The treasurer corrects the CSV file.
   3. The treasurer uploads the corrected CSV file.

## Requesting an annual receipt

### Terms

1. **Annual receipt details** are the information documenting a resident’s payments for the applicable year.

### Enumerations

#### Annual receipt details

1. Resident’s name
2. Apartment number
3. Building address
4. Applicable year
5. Annual payment total

### Flow

1. The treasurer requests an annual receipt by specifying an apartment number listed in the uploaded CSV file.
2. The system immediately generates an annual receipt in PDF format containing the annual receipt details for the resident associated with the specified apartment number.
3. The system automatically downloads the annual receipt to the treasurer’s device immediately.