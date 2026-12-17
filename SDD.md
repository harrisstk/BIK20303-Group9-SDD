# Software Design Document (SDD)
## Project Title: UTHM Student Health Centre Appointment & e-Prescription System (e-Klinik)
## Group 9
## Chapter 9: Software Design Documentation
### 9.1 Process Design Language (PDL)


### 5.4 Prescription Check Allergy and Validate

```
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

### 5.5 Pharmacist Dispense

```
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

### 5.6 Medical Certificate Generate

```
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

### 5.7 Medical Certificate Verify

```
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


main
### 9.2 Design Document Structure

The original Software Design Document is stored in the archive folder.

### 9.3 Version Control and SQA

The documentation is maintained collaboratively using Git branches, pull requests and SQA peer reviews.

