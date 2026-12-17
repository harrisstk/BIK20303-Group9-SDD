# Software Design Document (SDD)

## Project Title: UTHM Student Health Centre Appointment & e-Prescription System (e-Klinik)

## Group 9

## Chapter 9: Software Design Documentation

### 9.1 Process Design Language (PDL)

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



### 9.2 Design Document Structure

The original Software Design Document is stored in the archive folder.

### 9.3 Version Control and SQA

The documentation is maintained collaboratively using Git branches, pull requests and SQA peer reviews.
