## ADDED Requirements

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception

### Requirement: Configuration approval authority
A vision rider configuration MUST be reviewed and approved by a second configuration analyst, never the analyst who built it. (Answer 1)

#### Scenario: Configuration approved by second analyst
- **GIVEN** a configuration analyst created a vision rider configuration
- **WHEN** a different configuration analyst reviews and approves it
- **THEN** the configuration is eligible for setup

#### Scenario: Configuration rejected—same analyst reviewed
- **GIVEN** a configuration analyst created a vision rider configuration
- **WHEN** the same analyst attempts to approve it
- **THEN** the approval is rejected and must be performed by a different analyst

### Requirement: Dependent eligibility
A vision rider MUST cover dependents when the group's medical plan covers dependents, with the same age limit as the medical plan. (Answer 2)

#### Scenario: Dependents covered up to medical plan age limit
- **GIVEN** a group's medical plan covers dependents up to age 26
- **WHEN** the vision rider is activated for that group
- **THEN** dependents are covered up to age 26 on the vision rider

#### Scenario: Dependents exceed medical plan age limit
- **GIVEN** a dependent is age 27, beyond the group's medical plan limit of age 26
- **WHEN** the vision rider goes live for the group
- **THEN** that dependent is not covered by the vision rider

### Requirement: Waiting period riders
A member with medical coverage in a waiting period MUST receive the vision rider when their medical coverage starts. (Answer 3)

#### Scenario: Rider begins at medical coverage start
- **GIVEN** a new hire is in a waiting period for medical coverage
- **WHEN** the new hire's medical coverage becomes effective
- **THEN** the vision rider becomes effective for that member on the same date

#### Scenario: Rider does not start during waiting period
- **GIVEN** a new hire is in a waiting period for medical coverage
- **WHEN** the vision rider is active for the group but the new hire's medical coverage has not started
- **THEN** the vision rider is not effective for that member

### Requirement: Go-live acceptance gates
A vision rider MUST NOT go live unless Fabrikam Vision Services accepts a synthetic test eligibility file and the eight standard test claims pay as expected. (Answer 5)

#### Scenario: Go-live when test eligibility and claims pass
- **GIVEN** Fabrikam Vision Services has accepted a synthetic test eligibility file
- **WHEN** the eight standard test claims all pay as expected
- **THEN** the vision rider is eligible to go live

#### Scenario: Go-live blocked when test eligibility rejected
- **GIVEN** the eight standard test claims pay as expected
- **WHEN** Fabrikam Vision Services rejects the synthetic test eligibility file
- **THEN** go-live is blocked until a new eligibility file is accepted

### Requirement: Cancellation before go-live
A vision rider request MUST be cancelled and Fabrikam Vision Services MUST be notified to drop the group if the group's coverage ends before go-live. (Answer 6)

#### Scenario: Coverage ends before go-live
- **GIVEN** a vision rider is configured and in setup
- **WHEN** the group's coverage ends before the rider's go-live date
- **THEN** the request is cancelled and Fabrikam Vision Services is told to drop the group

#### Scenario: Coverage ends after go-live
- **GIVEN** a vision rider is live for a group
- **WHEN** the group's coverage ends after go-live
- **THEN** normal group termination procedures apply

### Requirement: Non-prorated allowances and frequency limits
A vision rider's allowances and frequency limits MUST NOT be prorated when the rider starts mid-year; they MUST start fresh on the rider's effective date. (Answer 7)

#### Scenario: Fresh allowances on mid-year start
- **GIVEN** a vision rider effective date of 2025-06-15
- **WHEN** a member uses an exam benefit in June after the rider starts
- **THEN** the full annual allowance for exams is available, not prorated to July–December

#### Scenario: No carryover of prior-year limits
- **GIVEN** a member's prior medical plan vision benefit had used allowances in January–May
- **WHEN** the new vision rider becomes effective on 2025-06-15
- **THEN** those prior-year limits do not carry over and the member's allowances start fresh

### Requirement: Eligibility file format for Fabrikam
The weekly eligibility file sent to Fabrikam Vision Services MUST include group identifier, member identifiers, coverage effective dates, and dependent indicators. The file layout SHALL be mutually agreed between the vision rider program and Fabrikam Vision Services.

#### Scenario: File includes required member data
- **GIVEN** a weekly eligibility file is ready for Fabrikam Vision Services
- **WHEN** the file is built with group ID, member ID, effective date, and dependent indicator
- **THEN** the file format matches the agreed layout and can be transmitted

#### Scenario: File layout mismatch
- **GIVEN** the file was built to a previous layout version
- **WHEN** Fabrikam Vision Services receives and processes the file
- **THEN** the file is rejected due to format mismatch and must be rebuilt to the agreed layout