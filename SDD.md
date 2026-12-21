# Software Design Document (SDD)

## Project Title: UTHM Student Health Centre Appointment & e-Prescription System (e-Klinik)

## Group 9

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL)

#### Module: Appointment and Queue Management (PDL)

**Prepared by:** Muhammad Akmal Harris (CI250071)

##### 5.1 Appointment Booking

```text
PROCEDURE selectSlot(slotId)
    IF slot(slotId) is already booked or disabled THEN
        DISPLAY "Time slot unavailable. Please choose another time."
        RETURN
    END IF

    MARK slot as selected
END PROCEDURE

PROCEDURE book(studentId, doctorId, slotId, symptoms)
    INPUT: studentId, doctorId, slotId, symptoms
    OUTPUT: Booking confirmation OR ErrorMessage

    IF symptoms is empty THEN
        DISPLAY "Please select at least one symptom"
        RETURN
    END IF

    triageLevel = assignTriageLevel(symptoms)

    IF slot(slotId) is already booked or disabled THEN
        DISPLAY "Time slot unavailable. Please choose another time."
        RETURN
    END IF

    SAVE appointment with status = "Booked" and triageLevel

    IF the save is rejected because slotId is already used THEN
        DISPLAY "Time slot unavailable. Please choose another time."
        RETURN
    END IF

    SET slot.isAvailable = FALSE
    DISPLAY confirmation with doctor, date, time and triageLevel
END PROCEDURE
```

##### 5.2 Triage Level Assignment

```text
PROCEDURE assignTriageLevel(symptoms)
    INPUT: symptoms
    OUTPUT: triageLevel

    score = 0

    FOR EACH symptom IN symptoms
        IF symptom is "Fever" or "Other" THEN
            score = score + 2
        ELSE
            score = score + 1
        END IF
    END FOR

    IF score >= 3 THEN
        triageLevel = "High"
    ELSE IF score = 2 THEN
        triageLevel = "Medium"
    ELSE
        triageLevel = "Low"
    END IF

    RETURN triageLevel
END PROCEDURE
```

##### 5.3 Appointment Queue Status Update

```text
PROCEDURE updateStatus(appointmentId, newStatus)
    INPUT: appointmentId, newStatus
    OUTPUT: Updated queue status OR ErrorMessage

    appointment = FIND appointment WHERE appointmentId

    IF appointment does not exist THEN
        DISPLAY "Appointment not found"
        RETURN
    END IF

    currentStatus = appointment.queueStatus

    IF currentStatus is "Completed" or "Cancelled" THEN
        DISPLAY "Invalid status change"
        RETURN
    END IF

    // Order: Booked -> Waiting -> In Consultation -> Completed

    IF newStatus is the next status after currentStatus THEN
        SET appointment.queueStatus = newStatus
        SET appointment.updatedAt = currentTime
        SAVE appointment

        DISPLAY "Queue status updated: " + student name
                + " is now " + newStatus
    ELSE
        DISPLAY "Invalid status change: " + student name
                + " must be marked " + next status + " first"
    END IF
END PROCEDURE
```

#### Module: Prescription and Medical Certificate Management (PDL)

**Source branch:** MIHANZ14-pdl

##### 5.4 Prescription Check Allergy and Validate

```text
PROCEDURE validate(prescription)
  		valid = TRUE
  		FOR EACH item IN prescription.items
			IF item.medicine, item.dosage or item.instructions is empty
   			OR item.quantity <= 0 OR prescription.date is empty THEN
  				HIGHLIGHT the invalid field and DISPLAY "<field> is required"
  				valid = FALSE
			END IF
			allergen = checkAllergy(prescription.studentId, item.medicineId)
			IF allergen exists THEN
  				HIGHLIGHT item.medicine
  				DISPLAY "Allergy warning: the patient is allergic to " + allergen
          				+ ". " + item.medicine + " is not safe to prescribe."
  				valid = FALSE
			END IF
 		 END FOR
  		IF valid = TRUE THEN
			SAVE prescription with status = "Pending"
			SEND prescription to the dispensary
			DISPLAY "Prescription sent to the pharmacist"
  		END IF
  		RETURN valid
END PROCEDURE
```

##### 5.5 Pharmacist Dispense

```text
PROCEDURE dispense(prescriptionId, pharmacistId)
  prescription = FIND prescription WHERE prescriptionId
  IF prescription.status is not "Pending" THEN
    DISPLAY "Prescription already dispensed"
    RETURN
  END IF
  FOR EACH item IN prescription.items
    medicine = FIND medicine WHERE medicineId = item.medicineId
    IF medicine.stock < item.quantity THEN
      DISPLAY "Insufficient stock for " + medicine.name + ": "
              + item.quantity + " needed, " + medicine.stock + " in stock"
      RETURN
    END IF
  END FOR
  lowStock = empty list
  FOR EACH item IN prescription.items
    medicine = FIND medicine WHERE medicineId = item.medicineId
    medicine.stock = medicine.stock - item.quantity
    SAVE medicine
    IF medicine.stock <= medicine.minThreshold THEN
      ADD medicine to lowStock
      SEND low-stock alert for medicine.name
    END IF
  END FOR
  SET prescription.status = "Dispensed"
  SET prescription.dispensedBy = pharmacistId
  SET prescription.dispensedAt = currentTime
  SAVE prescription
  DISPLAY "Prescription dispensed"
  FOR EACH medicine IN lowStock
    DISPLAY "Low-stock alert: " + medicine.name + " has " + medicine.stock
            + " left (minimum " + medicine.minThreshold + "). Please reorder."
  END FOR
END PROCEDURE
```

##### 5.6 Medical Certificate Generate

```text
PROCEDURE generate(consultationId, startDate, endDate, doctorId)
  consultation = FIND consultation WHERE consultationId
  IF consultation does not exist THEN
    DISPLAY "Consultation not found"
    RETURN
  END IF
  IF startDate or endDate is empty OR endDate < startDate THEN
    DISPLAY "Invalid MC dates: the end date cannot be before the start date"
    RETURN
  END IF
  days = (endDate - startDate) + 1
  REPEAT
    hash = CREATE SHA-256 verification hash
           FROM (consultationId, startDate, endDate, currentTime)
    code = "MC-" + first 6 characters of hash in capitals
  UNTIL no medical certificate already has this code
  qrImage = ENCODE code AS QR code
  SAVE qrImage to file storage
  SAVE medical certificate with startDate, endDate, hash, code, qrPath and issuedAt
  DISPLAY MC with patient, period (days), doctor, code and hash
  DISPLAY the QR code with a download option
END PROCEDURE
```

##### 5.7 Medical Certificate Verify

```text
PROCEDURE verify(token)
  token = TRIM(token)
  IF token is empty THEN
    DISPLAY "Please scan or enter the MC code"
    RETURN
  END IF
  mc = FIND medical certificate WHERE verificationCode = token
  IF mc does not exist THEN
    DISPLAY "INVALID: no matching clinic record"
    RETURN
  END IF
  student = student linked to mc through its consultation and appointment
  DISPLAY "VALID"
  DISPLAY student name, matric number, start date, end date and clinic name
END PROCEDURE
```

#### Module: Follow-Up and Appointment Management (PDL)

**Prepared by:** Nur Hafdzan Ekhsan (CI250038)

##### 5.8 Follow-Up Submission

```text
PROCEDURE submit(followUpId, rating, symptoms, medicationTaken)
    INPUT: followUpId, rating, symptoms, medicationTaken
    OUTPUT: Submission confirmation OR ErrorMessage

    IF rating is empty THEN
        DISPLAY "Please select a recovery rating"
        RETURN
    END IF

    threshold = GET flag_rating_threshold FROM system parameters

    flagged = (rating <= threshold) OR (symptoms are serious)
        OR (medicationTaken = FALSE)

    SAVE follow-up response with isFlagged = flagged

    IF flagged = TRUE THEN
        CREATE callback request with status = "Pending"
        SEND callback notification to clinic staff
    END IF

    DISPLAY "Follow-up submitted. Thank you! Your clinic will review your response."
END PROCEDURE
```

##### 5.9 Appointment Rescheduling

```text
PROCEDURE reschedule(appointmentId, newSlotId)
    INPUT: appointmentId, newSlotId
    OUTPUT: Rescheduling confirmation OR ErrorMessage

    appointment = FIND appointment WHERE appointmentId

    IF appointment does not exist THEN
        DISPLAY "Appointment not found"
        RETURN
    END IF

    IF appointment.queueStatus is not "Booked" THEN
        DISPLAY "Only a booked appointment can be rescheduled"
        RETURN
    END IF

    IF slot(newSlotId) is already booked or disabled THEN
        DISPLAY "Time slot unavailable. Please choose another time."
        RETURN
    END IF

    // In one database transaction
    oldSlot = appointment.slot
    SET newSlot.isAvailable = FALSE
    SET appointment.slotId = newSlotId
    SET appointment.doctorId = newSlot.doctorId
    SET appointment.updatedAt = currentTime
    SAVE appointment
    SET oldSlot.isAvailable = TRUE

    DISPLAY "Appointment rescheduled to " + new date and time
END PROCEDURE
```

##### 5.10 Appointment Cancellation

```text
PROCEDURE cancel(appointmentId)
    INPUT: appointmentId
    OUTPUT: Cancellation confirmation OR ErrorMessage

    appointment = FIND appointment WHERE appointmentId

    IF appointment does not exist THEN
        DISPLAY "Appointment not found"
        RETURN
    END IF

    IF appointment.queueStatus is not "Booked" THEN
        DISPLAY "Only a booked appointment can be cancelled"
        RETURN
    END IF

    SET appointment.slot.isAvailable = TRUE
    SET appointment.slotId = NULL
    SET appointment.queueStatus = "Cancelled"
    SET appointment.updatedAt = currentTime
    SAVE appointment

    DISPLAY "Appointment cancelled"
END PROCEDURE
```

##### 5.11 Callback Request Status Update

```text
PROCEDURE updateStatus(callbackId, staffId, newStatus)
    INPUT: callbackId, staffId, newStatus
    OUTPUT: Callback status confirmation OR ErrorMessage

    callback = FIND callback request WHERE callbackId

    IF callback does not exist THEN
        DISPLAY "Callback request not found"
        RETURN
    END IF

    IF callback.status is "Done" THEN
        DISPLAY "Callback already completed"
        RETURN
    END IF

    SET callback.handledBy = staffId
    SET callback.status = newStatus

    IF newStatus is "Done" THEN
        SET callback.completedAt = currentTime
    END IF

    SAVE callback


    DISPLAY "Callback updated"
END PROCEDURE
```

#### Module: Authentication, Reporting and Administration (PDL)

**Source branch:** Kurou04

##### 5.12 User Authentication Module (Student and Staff sign-in)

```text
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

##### 5.13 Generate Report Module

```text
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

##### 5.14 System Parameter Module

```text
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

##### 5.15 Student Medical History

```text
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
