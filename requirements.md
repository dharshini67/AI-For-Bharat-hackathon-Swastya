# Requirements Document: Hospital Triage Hub

## Introduction

The Hospital Triage Hub is an intelligent patient management system that connects multiple hospitals to optimize patient flow, reduce wait times, and improve emergency response. The system uses machine learning for risk classification, provides real-time tracking of patient queues and doctor availability, and integrates with Electronic Health Records (EHR) across linked hospitals. It supports multiple languages and provides indoor navigation to help patients find their way to appropriate departments.

## Glossary

- **Triage_System**: The complete hospital triage hub application including mobile app, backend services, and ML models
- **Patient**: An individual seeking medical care at a connected hospital
- **Risk_Score**: A numerical value (0-100) indicating the urgency of a patient's medical condition
- **Risk_Classification**: The categorization of patients into risk levels (Critical, High, Moderate, Low)
- **Department**: A specialized medical unit within a hospital (e.g., Emergency, Cardiology, Orthopedics)
- **Queue**: An ordered list of patients waiting for medical attention in a specific department
- **Priority_Score**: A calculated value combining risk score, wait time, and other factors to determine patient order
- **EHR**: Electronic Health Record containing patient medical history
- **Confidence_Score**: A percentage (0-100%) indicating the ML model's certainty in its predictions
- **Vacancy_Status**: Real-time information about doctor availability in each department
- **Indoor_Navigation**: Digital mapping system providing directions within hospital facilities
- **Synthetic_Dataset**: Artificially generated medical data used for model training
- **ML_Model**: Machine learning model used for risk classification and department recommendation
- **OCR_Service**: Optical Character Recognition service for extracting text from medical documents
- **Waiting_Timer**: Real-time countdown display showing estimated wait time for each patient
- **Hospital_Network**: The collection of hospitals connected through the triage hub

## Requirements

### Requirement 1: Patient Risk Classification

**User Story:** As a triage nurse, I want the system to automatically classify patient risk levels, so that critical cases receive immediate attention.

#### Acceptance Criteria

1. WHEN a patient's symptoms and vital signs are entered, THE Triage_System SHALL calculate a Risk_Score between 0 and 100
2. WHEN a Risk_Score is calculated, THE Triage_System SHALL assign a Risk_Classification (Critical: 80-100, High: 60-79, Moderate: 40-59, Low: 0-39)
3. WHEN a Risk_Classification is assigned, THE Triage_System SHALL provide a Confidence_Score indicating prediction certainty
4. WHEN the Confidence_Score is below 70%, THE Triage_System SHALL flag the case for manual review
5. IF a patient's vital signs indicate life-threatening conditions (heart rate >120 or <40, blood pressure systolic >180 or <90, oxygen saturation <90%), THEN THE Triage_System SHALL automatically assign Critical classification

### Requirement 2: Medical Department Recommendation

**User Story:** As a triage nurse, I want the system to recommend appropriate medical departments, so that patients are directed to the right specialists.

#### Acceptance Criteria

1. WHEN patient symptoms and medical history are analyzed, THE Triage_System SHALL recommend up to 3 suitable departments ranked by relevance
2. WHEN department recommendations are generated, THE Triage_System SHALL provide a Confidence_Score for each recommendation
3. WHEN multiple departments have similar confidence scores (within 10% difference), THE Triage_System SHALL display all equally suitable options
4. WHEN a recommended department has no available doctors, THE Triage_System SHALL indicate the Vacancy_Status and suggest alternative departments
5. THE Triage_System SHALL consider patient medical history from EHR when generating department recommendations

### Requirement 3: Explainable AI Insights

**User Story:** As a medical professional, I want to understand why the system made specific recommendations, so that I can validate and trust the AI decisions.

#### Acceptance Criteria

1. WHEN a Risk_Classification is assigned, THE Triage_System SHALL display the top 3 contributing factors (symptoms, vital signs, or medical history)
2. WHEN a department recommendation is made, THE Triage_System SHALL explain the reasoning using patient-specific factors
3. THE Triage_System SHALL display Confidence_Score for all ML predictions with visual indicators (color-coded: green >80%, yellow 70-80%, red <70%)
4. WHEN a prediction has low confidence, THE Triage_System SHALL highlight which data points are missing or uncertain
5. THE Triage_System SHALL provide a dashboard showing model performance metrics (accuracy, precision, recall) updated daily

### Requirement 4: Dynamic Patient Queue Management

**User Story:** As a hospital administrator, I want patients to be dynamically prioritized in queues, so that emergency cases are never delayed.

#### Acceptance Criteria

1. WHEN a patient is added to a queue, THE Triage_System SHALL calculate a Priority_Score based on Risk_Score, wait time, and age
2. WHEN a patient's condition changes, THE Triage_System SHALL recalculate the Priority_Score and reorder the queue immediately
3. WHEN a Critical patient arrives, THE Triage_System SHALL place them at the front of the queue regardless of current wait times
4. WHEN two patients have identical Priority_Score values, THE Triage_System SHALL order them by arrival time (first-in-first-out)
5. THE Triage_System SHALL increase Priority_Score by 5 points for every 30 minutes a patient waits

### Requirement 5: Dataset Management for ML Training

**User Story:** As a data scientist, I want to train models on both real and synthetic datasets, so that the system can handle diverse medical scenarios.

#### Acceptance Criteria

1. THE Triage_System SHALL store real patient data in encrypted format compliant with HIPAA regulations
2. THE Triage_System SHALL generate Synthetic_Dataset entries that match the statistical distribution of real data
3. WHEN training ML_Model instances, THE Triage_System SHALL use a configurable ratio of real to synthetic data (default 70% real, 30% synthetic)
4. THE Triage_System SHALL label all synthetic data records to distinguish them from real patient data
5. WHEN storing patient data, THE Triage_System SHALL anonymize personally identifiable information before using it for model training

### Requirement 6: Self-Learning ML Models

**User Story:** As a system administrator, I want ML models to continuously improve from new data, so that prediction accuracy increases over time.

#### Acceptance Criteria

1. WHEN 1000 new validated patient cases are collected, THE Triage_System SHALL trigger automatic model retraining
2. WHEN a new ML_Model version is trained, THE Triage_System SHALL evaluate it against a held-out test set before deployment
3. IF a new ML_Model version achieves at least 2% improvement in accuracy, THEN THE Triage_System SHALL deploy it to production
4. IF a new ML_Model version performs worse than the current model, THEN THE Triage_System SHALL retain the existing model and log the failure
5. THE Triage_System SHALL maintain version history of all ML_Model instances with performance metrics for each version

### Requirement 7: Live Waiting Timer Display

**User Story:** As a patient, I want to see my estimated wait time, so that I can plan accordingly and feel informed about my status.

#### Acceptance Criteria

1. WHEN a patient is added to a queue, THE Triage_System SHALL calculate and display an estimated Waiting_Timer in minutes
2. WHEN the queue order changes, THE Triage_System SHALL update all affected Waiting_Timer values within 5 seconds
3. WHEN a patient's Waiting_Timer reaches zero, THE Triage_System SHALL send a notification to the patient and the assigned department
4. THE Triage_System SHALL display Waiting_Timer values in the patient's preferred language
5. WHEN calculating Waiting_Timer values, THE Triage_System SHALL consider average consultation time for the specific department (historical data from past 30 days)

### Requirement 8: Indoor Navigation System

**User Story:** As a patient, I want digital maps with directions to my assigned department, so that I can easily navigate the hospital.

#### Acceptance Criteria

1. WHEN a patient is assigned to a department, THE Triage_System SHALL generate a navigation route from the current location to the destination
2. THE Triage_System SHALL display Indoor_Navigation maps with turn-by-turn directions
3. WHEN a patient deviates from the suggested route, THE Triage_System SHALL recalculate the navigation path within 3 seconds
4. THE Triage_System SHALL highlight accessible routes (wheelchair-friendly, elevator access) when requested by the patient
5. THE Triage_System SHALL display estimated walking time to the destination based on average walking speed (1.4 meters per second)

### Requirement 9: Doctor Vacancy Tracking

**User Story:** As a hospital administrator, I want real-time tracking of doctor availability, so that staff can be allocated efficiently.

#### Acceptance Criteria

1. THE Triage_System SHALL display current Vacancy_Status for each department showing number of available doctors
2. WHEN a doctor checks in or out, THE Triage_System SHALL update the Vacancy_Status within 2 seconds
3. WHEN a department has zero available doctors, THE Triage_System SHALL alert the hospital administrator
4. THE Triage_System SHALL track average consultation time per doctor and use it for queue time estimation
5. WHEN Vacancy_Status changes, THE Triage_System SHALL automatically redistribute patients in the queue to balance load across available doctors

### Requirement 10: EHR Integration Across Hospital Network

**User Story:** As a doctor, I want to access patient medical history from any hospital in the network, so that I can make informed treatment decisions.

#### Acceptance Criteria

1. WHEN a patient is registered, THE Triage_System SHALL query all hospitals in the Hospital_Network for existing EHR records
2. WHEN EHR records are found, THE Triage_System SHALL retrieve and display patient medical history within 10 seconds
3. THE Triage_System SHALL aggregate EHR data from multiple hospitals into a unified patient timeline
4. WHEN EHR data is accessed, THE Triage_System SHALL log the access for audit compliance
5. IF EHR retrieval fails for any hospital, THEN THE Triage_System SHALL display partial results and indicate which hospitals could not be reached

### Requirement 11: OCR for Medical Document Processing

**User Story:** As a triage nurse, I want to scan and extract information from medical documents, so that patient data entry is faster and more accurate.

#### Acceptance Criteria

1. WHEN a medical document image is uploaded, THE OCR_Service SHALL extract text content within 5 seconds
2. WHEN medical text is extracted, THE OCR_Service SHALL identify and structure key medical entities (medications, diagnoses, vital signs)
3. THE OCR_Service SHALL achieve at least 95% accuracy on printed medical documents
4. WHEN OCR confidence for any field is below 80%, THE Triage_System SHALL flag the field for manual verification
5. THE Triage_System SHALL support document formats including PDF, JPEG, and PNG with maximum file size of 10MB

### Requirement 12: Multi-Language Support

**User Story:** As a patient who speaks a different language, I want to interact with the system in my preferred language, so that I can communicate my symptoms accurately.

#### Acceptance Criteria

1. THE Triage_System SHALL support at least 5 languages (English, Spanish, Mandarin, Hindi, Arabic)
2. WHEN a patient selects a language preference, THE Triage_System SHALL display all interface text in that language
3. THE Triage_System SHALL provide voice input for symptom description in all supported languages
4. WHEN voice input is received, THE Triage_System SHALL transcribe it to text with at least 90% accuracy
5. THE Triage_System SHALL translate medical terminology consistently across all supported languages using a standardized medical dictionary

### Requirement 13: Real-Time Data Synchronization

**User Story:** As a system administrator, I want data to sync in real-time across all connected hospitals, so that all locations have current information.

#### Acceptance Criteria

1. WHEN patient data is updated at any hospital, THE Triage_System SHALL propagate changes to all connected hospitals within 3 seconds
2. WHEN network connectivity is lost, THE Triage_System SHALL queue updates locally and sync when connection is restored
3. IF conflicting updates occur simultaneously at different hospitals, THEN THE Triage_System SHALL resolve conflicts using timestamp-based last-write-wins strategy
4. THE Triage_System SHALL maintain data consistency across Firebase and DynamoDB datastores
5. WHEN real-time sync fails after 3 retry attempts, THE Triage_System SHALL alert the system administrator

### Requirement 14: Medical Image Storage and Retrieval

**User Story:** As a radiologist, I want to store and retrieve medical images efficiently, so that I can review patient scans quickly.

#### Acceptance Criteria

1. WHEN a medical image is uploaded, THE Triage_System SHALL store it in DICOM format using AWS HealthImaging
2. THE Triage_System SHALL compress medical images without losing diagnostic quality (lossless compression)
3. WHEN a medical image is requested, THE Triage_System SHALL retrieve and display it within 5 seconds
4. THE Triage_System SHALL support medical image formats including DICOM, JPEG, and PNG
5. WHEN storing medical images, THE Triage_System SHALL associate them with the correct patient EHR record using unique patient identifiers

### Requirement 15: Security and Compliance

**User Story:** As a compliance officer, I want the system to meet healthcare data protection standards, so that patient privacy is maintained.

#### Acceptance Criteria

1. THE Triage_System SHALL encrypt all patient data at rest using AES-256 encryption
2. THE Triage_System SHALL encrypt all data in transit using TLS 1.3 or higher
3. THE Triage_System SHALL implement role-based access control with at least 4 roles (Patient, Nurse, Doctor, Administrator)
4. WHEN a user attempts unauthorized access, THE Triage_System SHALL deny access and log the attempt
5. THE Triage_System SHALL maintain audit logs of all data access and modifications for at least 7 years
