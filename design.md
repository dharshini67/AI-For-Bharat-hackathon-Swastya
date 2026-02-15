# Design Document: Hospital Triage Hub

## Overview

The Hospital Triage Hub is a distributed, cloud-native system that connects multiple hospitals to provide intelligent patient management through ML-powered risk classification, real-time queue optimization, and seamless EHR integration. The system follows a microservices architecture deployed on AWS, with a Flutter mobile application as the primary user interface.

The design emphasizes:
- Real-time data synchronization across hospital networks
- Explainable AI for medical decision support
- HIPAA-compliant data handling and encryption
- Scalable ML model training and deployment pipeline
- Multi-language support for diverse patient populations
- Offline-capable mobile application with sync-on-reconnect

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Flutter[Flutter Mobile App]
    end
    
    subgraph "API Gateway Layer"
        Amplify[AWS Amplify]
        AppRunner[AWS App Runner]
    end
    
    subgraph "Application Layer"
        FastAPI[FastAPI Services]
        AppSync[AWS AppSync GraphQL]
    end
    
    subgraph "ML/AI Layer"
        Bedrock[Amazon Bedrock]
        CustomML[Custom ML Models]
        Textract[Amazon Textract Medical]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        Firebase[(Firebase)]
        S3[(S3 Storage)]
        HealthImaging[(AWS HealthImaging)]
    end
    
    Flutter --> Amplify
    Flutter --> AppSync
    Amplify --> FastAPI
    FastAPI --> Bedrock
    FastAPI --> CustomML
    FastAPI --> Textract
    FastAPI --> DynamoDB
    AppSync --> DynamoDB
    AppSync --> Firebase
    FastAPI --> S3
    FastAPI --> HealthImaging
```

### Microservices Architecture

The system is decomposed into the following microservices:

1. **Triage Service**: Risk classification and department recommendation
2. **Queue Management Service**: Dynamic patient prioritization and wait time calculation
3. **EHR Integration Service**: Cross-hospital medical record retrieval
4. **OCR Service**: Medical document processing and entity extraction
5. **Navigation Service**: Indoor mapping and route calculation
6. **Vacancy Tracking Service**: Real-time doctor availability monitoring
7. **ML Training Service**: Automated model retraining and deployment
8. **Notification Service**: Real-time alerts and updates
9. **Authentication Service**: User management and access control

### Data Flow

**Patient Registration Flow:**
1. Patient enters symptoms via Flutter app (voice or text)
2. Data sent to Triage Service via FastAPI
3. Triage Service queries EHR Integration Service for medical history
4. ML model (via Bedrock or Custom ML) calculates risk score and recommends departments
5. Patient added to Queue Management Service
6. Real-time updates pushed via AppSync to all connected clients
7. Navigation Service generates route to assigned department

**Queue Update Flow:**
1. Queue Management Service monitors patient status changes
2. Priority scores recalculated based on wait time and condition changes
3. Updates propagated to DynamoDB and Firebase
4. AppSync pushes real-time updates to Flutter clients
5. Waiting timers updated on all affected patient displays

## Components and Interfaces

### 1. Triage Service

**Responsibilities:**
- Calculate patient risk scores
- Assign risk classifications
- Recommend medical departments
- Provide explainable AI insights

**Interfaces:**

```python
class TriageService:
    def classify_patient_risk(
        self,
        patient_id: str,
        symptoms: List[str],
        vital_signs: VitalSigns,
        medical_history: Optional[MedicalHistory]
    ) -> RiskClassification:
        """
        Classifies patient risk level based on symptoms and vital signs.
        
        Returns:
            RiskClassification with score (0-100), level (Critical/High/Moderate/Low),
            confidence score, and contributing factors
        """
        pass
    
    def recommend_departments(
        self,
        patient_id: str,
        symptoms: List[str],
        medical_history: Optional[MedicalHistory],
        risk_classification: RiskClassification
    ) -> List[DepartmentRecommendation]:
        """
        Recommends up to 3 suitable medical departments.
        
        Returns:
            List of DepartmentRecommendation sorted by relevance,
            each with confidence score and reasoning
        """
        pass
    
    def explain_classification(
        self,
        risk_classification: RiskClassification
    ) -> ExplanationInsights:
        """
        Provides explainable AI insights for the risk classification.
        
        Returns:
            ExplanationInsights with top contributing factors,
            confidence indicators, and missing data points
        """
        pass
```

### 2. Queue Management Service

**Responsibilities:**
- Maintain patient queues per department
- Calculate dynamic priority scores
- Compute estimated wait times
- Reorder queues based on priority changes

**Interfaces:**

```python
class QueueManagementService:
    def add_patient_to_queue(
        self,
        patient_id: str,
        department_id: str,
        risk_score: int,
        arrival_time: datetime
    ) -> QueuePosition:
        """
        Adds patient to department queue with calculated priority.
        
        Returns:
            QueuePosition with position number and estimated wait time
        """
        pass
    
    def calculate_priority_score(
        self,
        risk_score: int,
        wait_time_minutes: int,
        patient_age: int
    ) -> int:
        """
        Calculates priority score using formula:
        priority = risk_score + (wait_time_minutes / 30) * 5 + age_factor
        
        Returns:
            Priority score (0-200 range)
        """
        pass
    
    def reorder_queue(
        self,
        department_id: str,
        updated_patient_id: str,
        new_priority_score: int
    ) -> List[QueuePosition]:
        """
        Reorders queue when patient priority changes.
        
        Returns:
            Updated list of all queue positions
        """
        pass
    
    def calculate_wait_time(
        self,
        department_id: str,
        queue_position: int
    ) -> int:
        """
        Calculates estimated wait time in minutes.
        Uses average consultation time from past 30 days.
        
        Returns:
            Estimated wait time in minutes
        """
        pass
```

### 3. EHR Integration Service

**Responsibilities:**
- Query multiple hospitals for patient records
- Aggregate EHR data into unified timeline
- Handle partial failures gracefully
- Log all access for audit compliance

**Interfaces:**

```python
class EHRIntegrationService:
    def retrieve_patient_history(
        self,
        patient_id: str,
        hospital_network: List[str]
    ) -> AggregatedEHR:
        """
        Queries all hospitals in network for patient EHR records.
        
        Returns:
            AggregatedEHR with unified timeline and source attribution.
            Includes partial results if some hospitals fail to respond.
        """
        pass
    
    def query_single_hospital(
        self,
        patient_id: str,
        hospital_id: str,
        timeout_seconds: int = 10
    ) -> Optional[EHRRecord]:
        """
        Queries a single hospital for patient records with timeout.
        
        Returns:
            EHRRecord if found, None if not found or timeout
        """
        pass
    
    def aggregate_records(
        self,
        records: List[EHRRecord]
    ) -> AggregatedEHR:
        """
        Aggregates multiple EHR records into unified patient timeline.
        Sorts by timestamp and merges duplicate entries.
        
        Returns:
            AggregatedEHR with chronologically ordered medical events
        """
        pass
```

### 4. OCR Service

**Responsibilities:**
- Extract text from medical documents
- Identify and structure medical entities
- Validate extraction confidence
- Flag low-confidence fields for review

**Interfaces:**

```python
class OCRService:
    def extract_medical_document(
        self,
        document_image: bytes,
        document_format: str
    ) -> MedicalDocumentExtraction:
        """
        Extracts text and medical entities from document image.
        Uses Amazon Textract Medical for entity recognition.
        
        Returns:
            MedicalDocumentExtraction with structured entities
            and confidence scores per field
        """
        pass
    
    def identify_medical_entities(
        self,
        extracted_text: str
    ) -> List[MedicalEntity]:
        """
        Identifies medical entities (medications, diagnoses, vital signs).
        
        Returns:
            List of MedicalEntity with type, value, and confidence
        """
        pass
    
    def validate_extraction_confidence(
        self,
        extraction: MedicalDocumentExtraction,
        threshold: float = 0.8
    ) -> ValidationResult:
        """
        Validates extraction confidence and flags low-confidence fields.
        
        Returns:
            ValidationResult with flagged fields requiring manual review
        """
        pass
```

### 5. ML Training Service

**Responsibilities:**
- Manage training datasets (real + synthetic)
- Trigger automatic model retraining
- Evaluate model performance
- Deploy improved models to production

**Interfaces:**

```python
class MLTrainingService:
    def prepare_training_dataset(
        self,
        real_data_ratio: float = 0.7,
        synthetic_data_ratio: float = 0.3
    ) -> TrainingDataset:
        """
        Prepares mixed dataset of real and synthetic patient data.
        Anonymizes PII from real data.
        
        Returns:
            TrainingDataset with labeled examples
        """
        pass
    
    def train_model(
        self,
        dataset: TrainingDataset,
        model_type: str
    ) -> MLModel:
        """
        Trains new ML model version on provided dataset.
        
        Returns:
            MLModel with version ID and training metrics
        """
        pass
    
    def evaluate_model(
        self,
        model: MLModel,
        test_dataset: TrainingDataset
    ) -> ModelEvaluation:
        """
        Evaluates model on held-out test set.
        
        Returns:
            ModelEvaluation with accuracy, precision, recall metrics
        """
        pass
    
    def deploy_model(
        self,
        model: MLModel,
        current_model: MLModel
    ) -> DeploymentResult:
        """
        Deploys new model if it achieves 2% improvement over current.
        
        Returns:
            DeploymentResult indicating success/failure and reason
        """
        pass
```

### 6. Navigation Service

**Responsibilities:**
- Generate indoor navigation routes
- Provide turn-by-turn directions
- Recalculate routes on deviation
- Support accessible route options

**Interfaces:**

```python
class NavigationService:
    def generate_route(
        self,
        from_location: Location,
        to_department: str,
        accessibility_required: bool = False
    ) -> NavigationRoute:
        """
        Generates navigation route from current location to department.
        
        Returns:
            NavigationRoute with turn-by-turn directions and estimated time
        """
        pass
    
    def recalculate_route(
        self,
        current_location: Location,
        original_route: NavigationRoute
    ) -> NavigationRoute:
        """
        Recalculates route when patient deviates from path.
        
        Returns:
            Updated NavigationRoute from current location
        """
        pass
    
    def calculate_walking_time(
        self,
        route: NavigationRoute,
        walking_speed_mps: float = 1.4
    ) -> int:
        """
        Calculates estimated walking time in minutes.
        
        Returns:
            Estimated time in minutes
        """
        pass
```

### 7. Vacancy Tracking Service

**Responsibilities:**
- Track real-time doctor availability
- Update vacancy status on check-in/out
- Calculate average consultation times
- Alert on zero availability

**Interfaces:**

```python
class VacancyTrackingService:
    def update_doctor_status(
        self,
        doctor_id: str,
        department_id: str,
        status: DoctorStatus
    ) -> VacancyStatus:
        """
        Updates doctor availability status (available/busy/offline).
        
        Returns:
            Updated VacancyStatus for the department
        """
        pass
    
    def get_department_vacancy(
        self,
        department_id: str
    ) -> VacancyStatus:
        """
        Retrieves current vacancy status for department.
        
        Returns:
            VacancyStatus with available doctor count
        """
        pass
    
    def calculate_average_consultation_time(
        self,
        department_id: str,
        days_lookback: int = 30
    ) -> int:
        """
        Calculates average consultation time from historical data.
        
        Returns:
            Average time in minutes
        """
        pass
    
    def redistribute_queue(
        self,
        department_id: str,
        available_doctors: List[str]
    ) -> List[DoctorAssignment]:
        """
        Redistributes patients across available doctors to balance load.
        
        Returns:
            List of DoctorAssignment mapping patients to doctors
        """
        pass
```

## Data Models

### Core Data Structures

```python
@dataclass
class VitalSigns:
    heart_rate: int  # beats per minute
    blood_pressure_systolic: int  # mmHg
    blood_pressure_diastolic: int  # mmHg
    oxygen_saturation: int  # percentage (0-100)
    temperature: float  # Celsius
    respiratory_rate: int  # breaths per minute
    timestamp: datetime

@dataclass
class RiskClassification:
    patient_id: str
    risk_score: int  # 0-100
    risk_level: str  # Critical/High/Moderate/Low
    confidence_score: float  # 0.0-1.0
    contributing_factors: List[str]
    timestamp: datetime
    model_version: str

@dataclass
class DepartmentRecommendation:
    department_id: str
    department_name: str
    confidence_score: float  # 0.0-1.0
    reasoning: str
    vacancy_status: VacancyStatus
    estimated_wait_time: int  # minutes

@dataclass
class QueuePosition:
    patient_id: str
    department_id: str
    position: int
    priority_score: int
    estimated_wait_time: int  # minutes
    arrival_time: datetime
    last_updated: datetime

@dataclass
class MedicalHistory:
    patient_id: str
    diagnoses: List[Diagnosis]
    medications: List[Medication]
    allergies: List[str]
    past_procedures: List[Procedure]
    last_updated: datetime

@dataclass
class EHRRecord:
    patient_id: str
    hospital_id: str
    medical_events: List[MedicalEvent]
    retrieved_at: datetime

@dataclass
class AggregatedEHR:
    patient_id: str
    unified_timeline: List[MedicalEvent]
    source_hospitals: List[str]
    failed_hospitals: List[str]
    aggregated_at: datetime

@dataclass
class MedicalDocumentExtraction:
    document_id: str
    extracted_text: str
    medical_entities: List[MedicalEntity]
    confidence_scores: Dict[str, float]
    flagged_fields: List[str]
    extraction_timestamp: datetime

@dataclass
class MedicalEntity:
    entity_type: str  # medication/diagnosis/vital_sign
    value: str
    confidence: float
    position: int  # character position in text

@dataclass
class NavigationRoute:
    from_location: Location
    to_location: Location
    waypoints: List[Location]
    directions: List[str]
    total_distance_meters: float
    estimated_time_minutes: int
    is_accessible: bool

@dataclass
class VacancyStatus:
    department_id: str
    available_doctors: int
    total_doctors: int
    average_consultation_time: int  # minutes
    last_updated: datetime

@dataclass
class TrainingDataset:
    examples: List[TrainingExample]
    real_data_count: int
    synthetic_data_count: int
    created_at: datetime

@dataclass
class MLModel:
    model_id: str
    version: str
    model_type: str  # risk_classification/department_recommendation
    training_metrics: Dict[str, float]
    deployed_at: Optional[datetime]
```

### Database Schema

**DynamoDB Tables:**

1. **Patients Table**
   - Partition Key: patient_id
   - Attributes: name, age, contact, language_preference, medical_history_summary
   - GSI: hospital_id-index for hospital-specific queries

2. **Queue Table**
   - Partition Key: department_id
   - Sort Key: priority_score (descending)
   - Attributes: patient_id, position, arrival_time, estimated_wait_time
   - TTL: auto-expire after 24 hours

3. **Doctors Table**
   - Partition Key: doctor_id
   - Attributes: name, department_id, status, average_consultation_time
   - GSI: department_id-status-index for vacancy queries

4. **EHR Records Table**
   - Partition Key: patient_id
   - Sort Key: hospital_id
   - Attributes: medical_events (JSON), last_updated
   - Encryption: AES-256 at rest

5. **ML Models Table**
   - Partition Key: model_type
   - Sort Key: version (descending)
   - Attributes: model_s3_path, metrics, deployed, created_at

**Firebase Collections:**

1. **real_time_queues**: Live queue updates with WebSocket support
2. **waiting_timers**: Patient-specific countdown timers
3. **notifications**: Real-time alerts and messages
4. **doctor_status**: Live doctor availability updates

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

