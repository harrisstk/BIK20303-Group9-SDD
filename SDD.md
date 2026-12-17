# Software Design Document (SDD)

## Project Title: UTHM Student Health Centre Appointment & e-Prescription System (e-Klinik)

## Group 9

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL)

#### 5.12 User Authentication Module (Student and Staff sign-in)

```
PROCEDURE authenticate(username, password, loginPortal)   // "Student" or "Staff"
  user = FIND user WHERE username
  IF user does not exist OR HASH(password) is not user.passwordHash THEN
    DISPLAY "Incorrect username or password. Please try again."
    RETURN
  END IF
  IF (loginPortal = "Student" AND user.role is not "Student")
     OR (loginPortal = "Staff" AND user.role = "Student") THEN
    DISPLAY "Incorrect username or password. Please try again."
    RETURN
  END IF
  START session for user with user.role
  OPEN the home screen for user.role
END PROCEDURE
```

#### 5.13 Generate Report Module

```
PROCEDURE generate(reportType, startDate, endDate)
  IF startDate or endDate is empty OR endDate < startDate THEN
    DISPLAY "Invalid report period"
    RETURN
  END IF
  IF reportType is "Patients and Appointments" THEN
    COUNT appointments and completed appointments per day in the period
  ELSE IF reportType is "Medicine Stock" THEN
    FOR EACH medicine
      used = SUM of item.quantity of prescriptions dispensed between startDate and endDate
      status = "Low stock" IF medicine.stock <= medicine.minThreshold, ELSE "OK"
    END FOR
  ELSE IF reportType is "Follow-Up" THEN
    COUNT responses, flagged responses and callbacks
    CALCULATE the share of responses with medicationTaken = TRUE
  ELSE IF reportType is "Monthly" THEN
    COUNT appointments, unique patients, MCs issued,
          flagged follow-ups and low-stock medicines
    COUNT appointments per week
    LIST the most dispensed medicines
  END IF
  DISPLAY the report
  IF the Admin selects "Download report" THEN
    CREATE a PDF from the report
    DISPLAY "Report downloaded"
  END IF
END PROCEDURE
```

#### 5.14 System Parameter Module

```
PROCEDURE update(paramName, newValue, adminId)
  param = FIND system parameter WHERE paramName
  IF newValue is not valid for paramName THEN
    HIGHLIGHT the field and DISPLAY "Invalid value for " + paramName
    RETURN
  END IF
  SET param.paramValue = newValue
  SAVE param
  DISPLAY "Parameters saved"
END PROCEDURE
```

#### 5.15 Student Medical History

```
PROCEDURE saveMedicalHistory(studentId, allergies, pastConditions, currentMedication)
  FOR EACH allergen IN allergies
    IF the student has no Allergy record for allergen THEN
      SAVE Allergy record (studentId, allergen, severity)
    END IF
  END FOR
  DELETE the student's Allergy records that are no longer in allergies
  SET student.pastConditions = pastConditions
  SET student.currentMedication = currentMedication
  SET student.historyUpdatedAt = currentTime
  SAVE student
  DISPLAY "Saved"
END PROCEDURE
```

### 9.2 Design Document Structure

The original Software Design Document is stored in the archive folder.

### 9.3 Version Control and SQA

The documentation is maintained collaboratively using Git branches, pull requests and SQA peer reviews.

