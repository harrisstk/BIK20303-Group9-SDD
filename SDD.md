# Software Design Document (SDD)

## Project Title: UTHM Student Health Centre Appointment & e-Prescription System (e-Klinik)

## Group 9

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL)Kurou04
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

=======
ekhsan-pdl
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
main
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


main
### 9.2 Design Document Structure

The original Software Design Document is stored in the archive folder.

### 9.3 Version Control and SQA

The documentation is maintained collaboratively using Git branches, pull requests and SQA peer reviews.

