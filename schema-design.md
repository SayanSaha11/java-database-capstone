## MySQL Database :-

-- =====================================================================
-- ADMIN ACCOUNTS
-- =====================================================================
CREATE TABLE admins (
  admin_id         BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  full_name        VARCHAR(100)      NOT NULL,
  email            VARCHAR(255)      NOT NULL,
  password_hash    CHAR(60)          NOT NULL,  -- e.g., bcrypt/argon2
  role             ENUM('SUPER_ADMIN','ADMIN') NOT NULL DEFAULT 'ADMIN',
  is_active        TINYINT(1)        NOT NULL DEFAULT 1,
  created_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_admin_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- =====================================================================
-- PATIENTS
-- =====================================================================
CREATE TABLE patients (
  patient_id       BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  first_name       VARCHAR(80)       NOT NULL,
  last_name        VARCHAR(80)       NOT NULL,
  email            VARCHAR(255)      NOT NULL,
  phone            VARCHAR(32)       NOT NULL,
  dob              DATE              NULL,
  gender           ENUM('MALE','FEMALE','OTHER','PREFER_NOT_TO_SAY') NULL,
  address_json     JSON              NULL,      -- flexible address structure
  is_active        TINYINT(1)        NOT NULL DEFAULT 1, -- soft delete / deactivate
  created_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_patient_email (email),
  UNIQUE KEY uk_patient_phone (phone),
  KEY idx_patient_last_name (last_name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- =====================================================================
-- DOCTORS
-- =====================================================================
CREATE TABLE doctors (
  doctor_id        BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  first_name       VARCHAR(80)       NOT NULL,
  last_name        VARCHAR(80)       NOT NULL,
  email            VARCHAR(255)      NOT NULL,
  phone            VARCHAR(32)       NOT NULL,
  specialization   VARCHAR(120)      NOT NULL,  -- could be normalized later
  license_number   VARCHAR(64)       NOT NULL,
  years_experience SMALLINT UNSIGNED NOT NULL DEFAULT 0,
  timezone         VARCHAR(64)       NOT NULL DEFAULT 'Asia/Kolkata',
  bio              TEXT              NULL,
  avg_rating       DECIMAL(3,2)      NULL CHECK (avg_rating BETWEEN 0.00 AND 5.00),
  is_active        TINYINT(1)        NOT NULL DEFAULT 1,
  created_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY uk_doctor_email (email),
  UNIQUE KEY uk_doctor_phone (phone),
  UNIQUE KEY uk_doctor_license (license_number),
  KEY idx_doctor_last_name (last_name),
  KEY idx_doctor_specialization (specialization)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- =====================================================================
-- DOCTOR UNAVAILABILITY (prevents booking into blocked windows)
-- =====================================================================
CREATE TABLE doctor_unavailability (
  unavail_id       BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  doctor_id        BIGINT UNSIGNED   NOT NULL,
  start_time_utc   DATETIME          NOT NULL,  -- store UTC
  end_time_utc     DATETIME          NOT NULL,
  reason           VARCHAR(255)      NULL,
  recurrence_rule  VARCHAR(255)      NULL,      -- e.g., 'RRULE:FREQ=WEEKLY;BYDAY=SU'
  created_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_unavail_doctor
    FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
    ON DELETE CASCADE ON UPDATE CASCADE,
  CHECK (end_time_utc > start_time_utc),
  KEY idx_unavail_doctor_time (doctor_id, start_time_utc)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- =====================================================================
-- APPOINTMENTS
-- =====================================================================
CREATE TABLE appointments (
  appointment_id   BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  patient_id       BIGINT UNSIGNED   NOT NULL,
  doctor_id        BIGINT UNSIGNED   NOT NULL,
  start_time_utc   DATETIME          NOT NULL,
  end_time_utc     DATETIME          NOT NULL,
  duration_minutes SMALLINT UNSIGNED NOT NULL DEFAULT 60
                   CHECK (duration_minutes IN (30,45,60,90,120)),
  status           ENUM('BOOKED','CANCELLED','COMPLETED','NO_SHOW','RESCHEDULED')
                   NOT NULL DEFAULT 'BOOKED',
  visit_reason     VARCHAR(255)      NULL,
  notes            TEXT              NULL,
  created_by_admin BIGINT UNSIGNED   NULL,   -- nullable: patients can self-book
  created_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_appt_patient
    FOREIGN KEY (patient_id) REFERENCES patients(patient_id)
    ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_appt_doctor
    FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
    ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_appt_admin
    FOREIGN KEY (created_by_admin) REFERENCES admins(admin_id)
    ON DELETE SET NULL ON UPDATE CASCADE,
  CHECK (end_time_utc > start_time_utc),
  UNIQUE KEY uk_doctor_slot (doctor_id, start_time_utc),  -- prevent double-booking doctor
  UNIQUE KEY uk_patient_slot (patient_id, start_time_utc), -- prevent parallel start duplicates
  KEY idx_appt_status_time (status, start_time_utc),
  KEY idx_appt_doctor_time (doctor_id, start_time_utc),
  KEY idx_appt_patient_time (patient_id, start_time_utc)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- =====================================================================
-- OPTIONAL: Stored procedure for monthly appointment counts
-- =====================================================================
DELIMITER //
CREATE PROCEDURE sp_appointments_per_month (IN p_year INT)
BEGIN
  /*
    Returns counts grouped by month for the given year in UTC.
    Use: CALL sp_appointments_per_month(2025);
  */
  SELECT
    MONTH(start_time_utc) AS month_num,
    DATE_FORMAT(start_time_utc, '%b') AS month_name,
    COUNT(*) AS total_appointments
  FROM appointments
  WHERE YEAR(start_time_utc) = p_year
  GROUP BY MONTH(start_time_utc), DATE_FORMAT(start_time_utc, '%b')
  ORDER BY month_num;


## MongoDB :-

prescriptions :-

{
  "_id": { "$oid": "665fa7c2e6b2f1a9bd123456" },
  "appointmentId": 98273,                // MySQL appointments.appointment_id
  "patient": {
    "id": 1245,                          // MySQL patients.patient_id
    "fullName": "Rita Sengupta",
    "allergies": ["Penicillin", "Peanuts"]
  },
  "doctor": {
    "id": 77,                            // MySQL doctors.doctor_id
    "fullName": "Dr. Anirban Chatterjee",
    "specialization": "Internal Medicine"
  },
  "medications": [
    {
      "drugCode": "RX-AMOX-500",
      "name": "Amoxicillin",
      "dosage": { "amount": 500, "unit": "mg" },
      "route": "oral",
      "frequency": "twice daily",
      "durationDays": 5,
      "instructions": "Take after meals with water"
    },
    {
      "drugCode": "RX-IBU-400",
      "name": "Ibuprofen",
      "dosage": { "amount": 400, "unit": "mg" },
      "route": "oral",
      "frequency": "as needed",
      "maxPerDay": 3,
      "warnings": ["May cause stomach upset"]
    }
  ],
  "issuedAt": { "$date": "2025-08-15T10:30:00Z" },
  "validTill": { "$date": "2025-09-15T23:59:59Z" },
  "notes": "Hydrate well. Return if fever persists beyond 48 hours.",
  "status": "ACTIVE",                     // enum: ACTIVE, REVOKED, EXPIRED
  "attachments": [
    { "type": "pdf", "name": "lab-report.pdf", "url": "s3://clinic/labs/1245/2025-08/report.pdf" }
  ],
  "audit": {
    "createdBy": { "type": "doctor", "id": 77 },
    "createdAt": { "$date": "2025-08-15T10:32:00Z" },
    "updatedAt": { "$date": "2025-08-15T10:32:00Z" },
    "source": "portal"
  }
}

FEEDBACK :-

{
  "_id": { "$oid": "665fa812e6b2f1a9bd654321" },
  "appointmentId": 98273,
  "patientId": 1245,
  "doctorId": 77,
  "rating": 5,                               // 1–5
  "tags": ["friendly", "on-time"],
  "comment": "Very clear explanations. Minimal wait.",
  "createdAt": { "$date": "2025-08-15T12:00:00Z" }
}

ACTIVITY LOGS :-

{
  "_id": { "$oid": "665fab12e6b2f1a9bd000111" },
  "actor": { "type": "admin", "id": 3 },
  "action": "APPOINTMENT_CANCELLED",
  "target": { "type": "appointment", "id": 98273 },
  "metadata": { "reason": "doctor_unavailable" },  // flexible
  "ip": "203.0.113.10",
  "at": { "$date": "2025-08-16T09:05:33Z" }
}



END //
DELIMITER ;
