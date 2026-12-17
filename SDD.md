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


### 9.2 Design Document Structure

The original Software Design Document is stored in the archive folder.

### 9.3 Version Control and SQA

The documentation is maintained collaboratively using Git branches, pull requests and SQA peer reviews.
