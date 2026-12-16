**Volume 06. AI Systems and Infrastructure**

# 20. Federated Learning

## 20.00 Federated Learning Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

연합 학습(Federated Learning)은 여러 참여자가 원시 데이터(Raw Data)를 중앙 집중식 저장소(Centralized Repository)로 전송하지 않고 협력하여 인공지능(Artificial Intelligence) 모델을 학습할 수 있도록 하는 분산 기계 학습(Distributed Machine Learning) 패러다임이다. 단일 데이터 센터(Data Center)에 정보를 수집하는 대신, 데이터가 생성되고 저장되는 위치에서 연산 프로세스(Computational Process)를 수행한다. 이러한 접근 방식은 탈중앙화(Decentralization) 및 개인정보 보호(Privacy)를 고려한 AI 인프라(AI Infrastructure)의 기반을 확립한다.

전통적인 기계 학습(Machine Learning) 아키텍처는 중앙 집중식 데이터 수집(Centralized Data Collection), 저장(Storage), 전처리(Preprocessing) 및 연산 자원(Computational Resources)에 크게 의존한다. 중앙 집중식 학습(Centralized Training)은 운영상의 단순성을 제공하지만, 데이터 소유권(Data Ownership), 개인정보 보호(Privacy), 규제 준수(Regulatory Compliance) 및 통신 오버헤드(Communication Overhead)와 관련된 문제를 발생시킨다. 연합 학습은 모델 개발(Model Development)을 중앙 집중식 원시 데이터 관리로부터 분리함으로써 이러한 한계를 해결한다.

연합 학습의 기본 아키텍처(Fundamental Architecture)는 참여 클라이언트(Participating Client), 조정 서버(Coordination Server), 로컬 연산 자원(Local Computational Resources) 및 통신 인프라(Communication Infrastructure)로 구성된다. 각 클라이언트는 자체 데이터 세트(Dataset)를 유지하고 공유 모델 아키텍처(Shared Model Architecture)를 사용하여 로컬 학습(Local Training)을 수행한다. 조정 서버는 참여자 선택(Participant Selection), 모델 배포(Model Distribution), 업데이트 집계(Update Aggregation) 및 협력 학습 라운드(Collaborative Training Round)의 진행을 관리한다.

일반적인 연합 학습 프로세스(Federated Learning Process)는 조정 서버에서 전역 모델(Global Model)을 초기화하는 것으로 시작된다. 초기 모델 매개변수(Initial Model Parameters)는 선택된 참여 클라이언트에 배포되며, 각 클라이언트는 로컬에서 사용 가능한 데이터 세트를 활용하여 독립적으로 학습을 수행한다. 사전에 정의된 최적화 단계(Optimization Step)를 완료한 후, 클라이언트는 업데이트된 모델 매개변수 또는 매개변수 변화량(Parameter Difference)을 조정 서버로 전송하여 집계를 수행한다.

연합 평균화(Federated Averaging)는 일반적으로 FedAvg라고 불리며, 연합 학습의 대표적인 기본 집계 알고리즘(Aggregation Algorithm)이다. 조정 서버는 가중 평균(Weighted Averaging)을 통해 로컬에서 학습된 모델 매개변수를 결합하며, 일반적으로 각 참여 클라이언트가 보유한 학습 샘플(Training Sample)의 수를 가중치(Weighting Factor)로 사용한다. 생성된 전역 모델은 참여자에게 다시 배포되며, 이를 통해 반복적인 협력 학습 주기(Iterative Collaborative Learning Cycle)가 형성된다.

기존의 분산 학습(Distributed Training)과 달리 연합 학습은 상당한 통계적 이질성(Statistical Heterogeneity)을 특징으로 하는 환경에서 작동한다. 로컬 데이터 세트는 독립적이고 동일한 분포(Independent and Identically Distributed)를 따르지 않는 비독립·비동일 분포(Non-IID Data) 특성을 나타내는 경우가 많다. 클래스 분포(Class Distribution), 환경 조건(Environmental Conditions), 사용자 행동(User Behavior) 및 샘플 가용성(Sample Availability)의 차이는 전역 모델의 수렴(Convergence)과 일반화(Generalization)에 상당한 영향을 미칠 수 있다.

시스템 이질성(System Heterogeneity)은 참여 클라이언트가 서로 다른 연산 성능(Computational Capability), 메모리 용량(Memory Capacity), 에너지 예산(Energy Budget) 및 네트워크 조건(Network Conditions)을 가질 수 있다는 점에서 또 다른 근본적인 과제이다. 스마트폰(Smartphone), 임베디드 장치(Embedded Device), 산업용 컴퓨터(Industrial Computer), 자율 로봇(Autonomous Robot) 및 기업용 서버(Enterprise Server)는 서로 다른 자원 제약(Resource Constraints)하에서 작동한다. 연합 학습 인프라는 전체 시스템 안정성(System Stability)을 저하시키지 않으면서 이러한 차이를 수용해야 한다.

연합 학습 아키텍처는 일반적으로 장치 간 연합 학습(Cross-Device Federated Learning)과 사일로 간 연합 학습(Cross-Silo Federated Learning) 환경으로 분류된다. 장치 간 연합 학습은 간헐적으로 참여할 수 있는 대규모 분산 장치 집단을 대상으로 한다. 사일로 간 연합 학습은 일반적으로 상대적으로 적은 수의 안정적인 기업, 기관 또는 연산 환경(Computational Environment)이 각자의 데이터 세트에 대한 독립적인 제어권을 유지하면서 협력하는 방식이다.

데이터 분할(Data Partitioning)은 연합 학습 시스템을 분류하는 또 다른 중요한 기준이다. 수평적 연합 학습(Horizontal Federated Learning)은 유사한 특징 공간(Feature Space)을 가지면서 서로 다른 데이터 샘플(Data Sample)을 보유한 참여자 간의 학습을 의미한다. 수직적 연합 학습(Vertical Federated Learning)은 중복되는 개체(Entity)에 대해 서로 다른 특징(Feature)을 보유한 참여자 간의 학습을 다룬다. 연합 전이 학습(Federated Transfer Learning)은 샘플과 특징 모두에서 중복이 제한적인 상황으로 협력 범위를 확장한다.

개인정보 보호(Privacy Preservation)는 연합 학습의 핵심적인 도입 동기이지만, 원시 데이터를 로컬에 유지하는 것만으로 정보 기밀성(Confidentiality)이 자동으로 보장되는 것은 아니다. 모델 매개변수(Model Parameters)와 기울기 업데이트(Gradient Update)에는 기반 학습 샘플에 관한 정보가 포함될 수 있다. 보안 집계(Secure Aggregation), 차등 개인정보 보호(Differential Privacy), 암호화(Encryption) 및 접근 제어 메커니즘(Access Control Mechanism)은 협력 학습 과정에서 무단 정보 공개(Unauthorized Information Disclosure)를 방지하기 위한 추가적인 보호 기능을 제공할 수 있다.

통신 효율성(Communication Efficiency)은 연합 학습이 분산 네트워크(Distributed Network)를 통해 모델 정보를 반복적으로 교환해야 한다는 점에서 필수적이다. 대규모 신경망(Large Neural Network)은 상당한 통신 오버헤드를 발생시킬 수 있으며, 특히 참여자가 대역폭이 제한된 무선 연결(Bandwidth-Constrained Wireless Connection)을 통해 작동하는 경우 이러한 문제가 더욱 심화된다. 매개변수 압축(Parameter Compression), 양자화(Quantization), 선택적 업데이트(Selective Update) 및 적응형 통신 일정(Adaptive Communication Schedule)은 허용 가능한 학습 성능을 유지하면서 전송 비용(Transmission Cost)을 절감할 수 있다.

연합 최적화(Federated Optimization)는 일관되지 않은 로컬 목적함수(Local Objective)와 분산된 참여 환경을 처리함으로써 기존 기계 학습 최적화(Machine Learning Optimization)의 범위를 확장한다. 과도한 로컬 학습은 클라이언트 모델이 전역 최적화 방향(Global Optimization Direction)에서 벗어나게 할 수 있으며, 이러한 현상을 클라이언트 드리프트(Client Drift)라고 한다. 적절한 집계 전략(Aggregation Strategy), 학습률 조정(Learning Rate Adjustment), 정규화(Regularization) 및 적응형 최적화 메커니즘(Adaptive Optimization Mechanism)은 이질적인 조건에서 수렴 성능을 향상시키는 데 기여한다.

신뢰성 높은 연합 학습 인프라는 클라이언트 연결 해제(Client Disconnection), 불완전한 학습 작업(Incomplete Training Operation), 응답 지연(Delayed Response) 및 불규칙한 참여(Inconsistent Participation)를 허용할 수 있어야 한다. 동기식 집계(Synchronous Aggregation)는 사전에 정의된 학습 라운드 내에서 업데이트를 조정하는 반면, 비동기식 집계(Asynchronous Aggregation)는 업데이트가 도착하는 시점에 이를 처리한다. 각각의 접근 방식은 모델 일관성(Model Consistency), 학습 지연시간(Training Latency), 자원 활용률(Resource Utilization) 및 최적화 안정성(Optimization Stability)과 관련된 서로 다른 상충관계(Trade-off)를 발생시킨다.

연합 학습은 센서(Sensor), 자율주행 차량(Autonomous Vehicle), 산업용 로봇(Industrial Robot) 및 지능형 기계(Intelligent Machine)가 지속적으로 운영 데이터(Operational Data)를 생성하는 엣지 AI(Edge AI) 및 물리적 AI(Physical AI) 시스템에서 특히 중요하다. 협력 학습(Collaborative Learning)은 지리적으로 분산된 시스템이 대량의 원시 센서 기록(Raw Sensor Recording)을 중앙 집중식 클라우드 인프라(Cloud Infrastructure)로 반드시 전송하지 않고도 다양한 환경에서 획득한 지식을 공동으로 활용할 수 있도록 한다.

상용 연합 학습(Production Federated Learning)은 기계 학습 운영(MLOps), 모델 모니터링(Model Monitoring), 보안 관리(Security Management) 및 배포 인프라(Deployment Infrastructure)와의 통합을 요구한다. 모델 버전 관리(Model Versioning), 참여자 인증(Participant Authentication), 업데이트 검증(Update Validation), 성능 평가(Performance Evaluation) 및 롤백 메커니즘(Rollback Mechanism)은 운영 신뢰성(Operational Reliability)을 유지하는 데 필수적이다. 평가 과정에서는 전역 정확도(Global Accuracy), 개별 클라이언트 성능(Individual Client Performance), 통신 비용(Communication Cost), 개인정보 보호 보장(Privacy Guarantee) 및 협력 학습 결과의 공정성(Fairness)을 고려해야 한다.

연합 학습은 상호 연결된 AI 환경 전반에서 분산 지능(Distributed Intelligence)을 구현하기 위한 아키텍처 기반(Architectural Foundation)을 확립한다. 실제 적용 효과는 모델 품질(Model Quality), 연산 효율성(Computational Efficiency), 통신 오버헤드(Communication Overhead), 개인정보 보호(Privacy Protection) 및 운영 신뢰성(Operational Reliability) 사이의 균형에 따라 결정된다. 이러한 기초 개념은 분산 데이터 학습(Distributed Data Training), 개인정보 보호 학습(Privacy-Preserving Learning), 연합 최적화(Federated Optimization), 장치 간 학습(Cross-Device Learning) 및 기업형 연합 AI(Enterprise Federated AI)에 대한 심층적인 탐구를 지원한다.

## 20.01 Distributed Data Training

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

분산 데이터 학습(Distributed Data Training)은 독립적으로 관리되는 데이터 세트(Dataset)를 보유한 여러 환경에서 연산 프로세스(Computational Process)를 수행하는 기계 학습(Machine Learning)의 기본적인 접근 방식이다. 연합 학습(Federated Learning)에서 분산 데이터 학습은 원시 데이터(Raw Data)의 물리적 통합 없이 협력적인 모델 개발(Collaborative Model Development)을 가능하게 한다. 이러한 아키텍처는 정보와 연산 자원(Computational Resources)에 대한 로컬 제어권(Local Control)을 유지하면서 탈중앙화 지능(Decentralized Intelligence)을 지원한다.

기존의 중앙 집중식 기계 학습(Centralized Machine Learning)은 학습을 시작하기 전에 데이터 세트를 공통 연산 환경(Computational Environment)으로 수집, 전송 및 저장해야 한다. 분산 데이터 학습은 이러한 중앙 집중식 의존성(Centralized Dependency)을 개별 데이터 위치에서 실행되는 조정된 학습 프로세스(Coordinated Learning Process)로 대체한다. 이러한 아키텍처는 원시 데이터의 이동을 줄이고 서로 다른 조직적, 지리적 및 규제적 제약(Regulatory Constraints)하에서 운영되는 참여자 간의 협력을 가능하게 한다.

분산 데이터 학습 아키텍처(Distributed Data Training Architecture)는 일반적으로 로컬 데이터 저장소(Local Data Repository), 연산 노드(Computational Node), 조정 메커니즘(Coordination Mechanism), 통신 네트워크(Communication Network) 및 모델 집계 서비스(Model Aggregation Service)로 구성된다. 각 참여 노드는 로컬에서 접근할 수 있는 정보를 활용하여 학습 작업을 수행한다. 조정 메커니즘은 공통 학습 목표(Common Training Objective)를 설정하고 모델 버전(Model Version)을 동기화하며, 독립적으로 생성된 학습 결과를 공유 전역 모델(Shared Global Model)로 통합한다.

데이터 분포(Data Distribution)는 연합 학습을 기존의 데이터 병렬 학습(Data-Parallel Training)과 구분하는 핵심적인 특성이다. 전통적인 데이터 병렬 시스템(Data-Parallel System)은 일반적으로 중앙에서 관리되는 데이터 세트를 여러 연산 작업자(Computational Worker)에게 분할하는 반면, 연합 학습 환경은 독립적인 참여자에 의해 생성되어 자연스럽게 분산된 데이터 세트를 포함한다. 따라서 데이터 세트 구성(Dataset Composition), 샘플 수량(Sample Quantity), 레이블링 품질(Labeling Quality) 및 통계적 특성(Statistical Characteristics)은 참여 노드마다 상당한 차이를 나타낼 수 있다.

로컬 학습(Local Training)은 분산 데이터 학습 시스템의 핵심적인 연산 작업이다. 각 참여자는 모델 또는 초기 매개변수 구성(Initial Parameter Configuration)을 전달받고 로컬에서 사용 가능한 학습 샘플(Training Sample)을 활용하여 최적화(Optimization)를 수행한다. 순전파(Forward Propagation), 손실 계산(Loss Calculation), 역전파(Backpropagation) 및 매개변수 업데이트(Parameter Update)는 로컬 환경에서 실행되며, 이를 통해 참여자는 원본 데이터 세트를 직접 노출하지 않고 학습 결과를 제공할 수 있다.

전역 학습 목적함수(Global Learning Objective)는 일반적으로 개별 로컬 최적화 목적함수(Local Optimization Objective)의 가중 결합(Weighted Combination)으로 정의된다. 각 참여자는 데이터 세트 크기(Dataset Size) 또는 조직적 요구사항(Organizational Requirements)과 같이 사전에 정의된 가중치 기준(Weighting Criteria)에 따라 전체 목적함수에 기여한다. 조정 시스템(Coordination System)은 분산 데이터 세트의 결합된 통계적 특성 전반에서 만족스러운 성능을 제공하는 모델 매개변수(Model Parameters)를 식별하고자 한다.

통계적 이질성(Statistical Heterogeneity)은 독립적으로 생성된 데이터 세트가 비독립·비동일 분포(Non-IID) 특성을 나타내는 경우가 많기 때문에 중요한 과제를 발생시킨다. 클래스 빈도(Class Frequency), 센서 구성(Sensor Configuration), 운영 환경(Operational Environment) 및 인구통계학적 분포(Demographic Distribution)의 차이는 일관되지 않은 로컬 최적화 방향(Local Optimization Direction)을 형성할 수 있다. 이러한 차이를 적절하게 처리하지 않으면 수렴 시간(Convergence Time)이 증가하고 전역 모델 성능(Global Model Performance)이 저하될 수 있다.

데이터 품질 관리(Data Quality Management)는 학습 정보가 독립적인 환경에 분산되어 있을 때 특히 중요해진다. 일관되지 않은 레이블링 규칙(Labeling Convention), 결측값(Missing Value), 측정 오류(Measurement Error), 중복 샘플(Duplicated Sample) 및 호환되지 않는 전처리 절차(Preprocessing Procedure)는 협력 학습(Collaborative Learning)에 부정적인 영향을 미칠 수 있다. 표준화된 데이터 스키마(Data Schema), 검증 절차(Validation Procedure), 전처리 요구사항(Preprocessing Requirements) 및 메타데이터 정의(Metadata Definition)는 일관된 분산 모델 개발 기반을 확립하는 데 기여한다.

참여 노드와 조정 서비스(Coordination Service) 간의 통신(Communication)은 주요 인프라 요구사항(Infrastructure Requirements)에 해당한다. 모델 매개변수(Model Parameters), 기울기 정보(Gradient Information), 최적화 상태(Optimization State) 및 평가 통계(Evaluation Statistics)는 전체 학습 수명주기(Training Lifecycle)에 걸쳐 반복적으로 교환되어야 할 수 있다. 네트워크 대역폭(Network Bandwidth), 전송 지연시간(Transmission Latency), 연결 신뢰성(Connection Reliability) 및 통신 빈도(Communication Frequency)는 분산 학습 작업의 전체 효율성(Efficiency)과 확장성(Scalability)에 직접적인 영향을 미친다.

동기식 분산 학습(Synchronous Distributed Training)은 집계(Aggregation)가 수행되기 전에 모델 업데이트를 수집하도록 참여 노드를 조정된 학습 라운드(Training Round)로 구성한다. 비동기식 분산 학습(Asynchronous Distributed Training)은 업데이트가 도착하는 시점에 조정 시스템이 이를 독립적으로 처리할 수 있도록 한다. 동기식 접근 방식은 모델 일관성 관리(Model Consistency Management)를 단순화하는 반면, 비동기식 접근 방식은 자원 활용률(Resource Utilization)을 향상시킬 수 있지만 오래된 모델 업데이트(Outdated Model Update)를 처리해야 한다.

연산 자원 이질성(Computational Resource Heterogeneity)은 분산 학습 시스템이 서로 다른 처리 성능(Processing Capability), 메모리 용량(Memory Capacity), 저장 자원(Storage Resources) 및 에너지 제약(Energy Limitations)을 가진 참여자를 수용하도록 요구한다. 자원 인식형 스케줄링(Resource-Aware Scheduling)은 개별 노드의 성능에 따라 로컬 배치 크기(Local Batch Size), 학습 반복 횟수(Training Iteration) 및 참여 빈도(Participation Frequency)를 조정할 수 있다. 이러한 메커니즘은 처리 속도가 느리거나 자원이 제한된 참여자로 인해 협력 학습이 과도하게 지연되는 것을 방지하는 데 기여한다.

분산 데이터 학습은 기존의 중앙 집중식 환경에서 발생하는 문제를 넘어 추가적인 보안(Security) 및 개인정보 보호(Privacy) 요구사항을 발생시킨다. 원시 정보(Raw Information)가 로컬 저장소에 유지되더라도 교환되는 모델 업데이트를 통해 민감한 통계적 특성(Sensitive Statistical Characteristics)이 노출될 수 있다. 참여자 인증(Participant Authentication), 암호화 통신(Encrypted Communication), 보안 집계(Secure Aggregation), 업데이트 검증(Update Validation) 및 개인정보 보호 최적화(Privacy-Preserving Optimization)는 무단 접근(Unauthorized Access)과 조작(Manipulation)을 방지하기 위한 상호 보완적인 보호 기능을 제공한다.

내결함성(Fault Tolerance)은 분산된 참여자가 네트워크 중단(Network Interruption), 하드웨어 장애(Hardware Failure), 소프트웨어 오류(Software Error) 또는 예기치 않은 자원 부족(Resource Shortage)을 경험할 수 있기 때문에 필수적이다. 학습 인프라(Training Infrastructure)는 체크포인트 관리(Checkpoint Management), 참여자 복구(Participant Recovery), 불완전한 업데이트 처리(Incomplete Update Handling) 및 부분 참여(Partial Participation) 환경에서의 제어된 집계(Controlled Aggregation)를 지원해야 한다. 이러한 기능은 모든 연산 노드가 지속적으로 사용 가능한 상태를 유지하지 않아도 협력 학습을 계속할 수 있도록 한다.

분산 데이터 학습은 물리적 AI(Physical AI), 자율주행 차량(Autonomous Vehicle), 산업용 로봇(Industrial Robotics), 의료(Healthcare) 및 지리적으로 분산된 제조 환경(Manufacturing Environment)에서 특히 높은 가치를 제공한다. 독립적인 시스템은 로컬에서 생성된 정보를 유지하면서 서로 다른 운영 조건(Operational Conditions)에서 획득한 지식(Knowledge)을 공동 학습에 제공할 수 있다. 이러한 접근 방식은 대규모 중앙 집중식 센서 데이터 수집(Centralized Sensor Data Collection)의 필요성을 줄이면서 모델 적응성(Model Adaptability)과 환경 일반화(Environmental Generalization) 성능을 향상시킬 수 있다.

상용 환경 구현(Production Implementation)은 모델 레지스트리(Model Registry), 분산 모니터링(Distributed Monitoring), 구성 관리(Configuration Management), 실험 추적(Experiment Tracking) 및 자동화된 배포 파이프라인(Automated Deployment Pipeline)을 포함하는 기계 학습 운영(MLOps) 인프라와의 통합을 요구한다. 성능 평가(Performance Evaluation)는 집계된 모델 정확도(Aggregated Model Accuracy)와 개별 참여자의 학습 결과를 모두 고려해야 한다. 궁극적으로 분산 학습의 효과는 통계적 일관성(Statistical Consistency), 연산 효율성(Computational Efficiency), 통신 오버헤드(Communication Overhead), 개인정보 보호(Privacy Protection) 및 운영 신뢰성(Operational Reliability) 사이의 균형에 의해 결정된다.

## 20.02 Privacy Preserving Learning

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

개인정보 보호 학습(Privacy-Preserving Learning)은 모델 개발(Model Development), 학습(Training), 평가(Evaluation) 및 배포(Deployment)의 전체 수명주기(Lifecycle)에 걸쳐 민감한 정보(Sensitive Information)를 보호하도록 설계된 기계 학습(Machine Learning) 접근 방식이다. 연합 학습(Federated Learning)에서 개인정보 보호는 여러 참여자가 로컬에 저장된 데이터 세트(Dataset)에 대한 제어권을 유지하면서 협력적으로 인공지능 모델을 개발할 수 있도록 한다. 근본적인 목적은 집단 지능(Collective Intelligence)과 정보 기밀성(Information Confidentiality) 사이의 균형을 확보하는 것이다.

기존의 중앙 집중식 기계 학습(Centralized Machine Learning)은 조직이 잠재적으로 민감한 정보를 공유 연산 환경(Shared Computational Environment)으로 전송하도록 요구하며, 이로 인해 무단 접근(Unauthorized Access), 데이터 유출(Data Breach) 및 규제 위반(Regulatory Violation)의 위험이 증가한다. 개인정보 보호 학습은 불필요한 데이터 이동(Data Movement)을 제한하고 분산 학습 아키텍처(Distributed Training Architecture)와 모델 최적화 프로세스(Model Optimization Process)에 보호 메커니즘(Protection Mechanism)을 직접 통합함으로써 이러한 위험을 감소시킨다.

연합 학습은 참여자가 로컬 연산 환경(Local Computational Environment)에서 학습 작업을 수행할 수 있도록 함으로써 개인정보 보호를 위한 구조적 기반(Structural Foundation)을 제공한다. 참여 클라이언트(Participating Client)는 원본 학습 샘플(Original Training Sample)을 전송하는 대신 모델 매개변수(Model Parameters), 기울기 업데이트(Gradient Update) 또는 기타 학습 관련 정보를 교환한다. 그러나 교환되는 정보가 민감한 특성(Sensitive Characteristics)을 노출할 수 있으므로 로컬 데이터 소유권(Local Data Ownership)을 유지하는 것만으로 완전한 개인정보 보호가 보장되는 것은 아니다.

기울기 정보 유출(Gradient Leakage)은 분산 기계 학습(Distributed Machine Learning) 환경에서 중요한 개인정보 보호 문제이다. 모델 기울기(Model Gradient)는 개별 학습 샘플에 관한 통계적 정보(Statistical Information)를 포함할 수 있으며, 이로 인해 권한이 없는 주체가 원본 데이터의 일부를 복원할 가능성이 존재한다. 기울기 역산 공격(Gradient Inversion Attack), 멤버십 추론 공격(Membership Inference Attack) 및 모델 역산 공격(Model Inversion Attack)은 개인정보 보호 학습이 탈중앙화 데이터 저장(Decentralized Data Storage) 이상의 추가적인 보호 기능을 필요로 하는 이유를 보여준다.

차등 개인정보 보호(Differential Privacy)는 개별 데이터 레코드(Data Record)가 기계 학습 출력(Machine Learning Output)에 미치는 영향을 제한하기 위한 수학적 프레임워크(Mathematical Framework)를 제공한다. 기울기, 모델 업데이트(Model Update) 또는 집계 결과(Aggregated Result)에 정교하게 조정된 통계적 잡음(Statistical Noise)을 추가함으로써 특정 정보가 모델 학습에 기여했는지를 권한이 없는 관찰자가 판단할 수 있는 능력을 감소시킨다. 개인정보 보호 보장(Privacy Guarantee)의 수준은 정의된 개인정보 보호 매개변수(Privacy Parameters)와 기반 가정(Underlying Assumptions)에 따라 결정된다.

개인정보 보호 예산(Privacy Budget)은 차등 개인정보 보호의 핵심 개념으로, 연산 작업(Computational Operation) 중 허용되는 정보 공개(Information Disclosure)의 수준을 결정한다. 일반적으로 더 작은 개인정보 보호 예산은 강력한 개인정보 보호를 제공하지만, 더 많은 통계적 잡음을 발생시키고 모델 정확도(Model Accuracy)를 저하시킬 수 있다. 개인정보 보호 회계 메커니즘(Privacy Accounting Mechanism)은 반복적인 학습 라운드(Training Round)에서 누적되는 개인정보 보호 손실(Cumulative Privacy Loss)을 추적하고 사전에 정의된 기밀성 요구사항(Confidentiality Requirements)을 유지하는 데 기여한다.

보안 집계(Secure Aggregation)는 조정 서버(Coordination Server)가 개별 참여자의 기여 정보(Individual Contribution)에 직접 접근하지 않고 여러 참여자의 모델 업데이트를 결합할 수 있도록 한다. 암호화 프로토콜(Cryptographic Protocol)은 참여 클라이언트가 집계에 필요한 수학적 연산(Mathematical Operation)을 유지하면서 로컬 업데이트(Local Update)를 은닉할 수 있도록 한다. 결과적으로 조정 서버는 각 참여자가 제출한 개별 매개변수 값(Individual Parameter Value)을 직접 확인하지 않고도 집단 학습 결과(Collective Learning Result)를 획득할 수 있다.

동형 암호화(Homomorphic Encryption)는 암호화된 정보(Encrypted Information)에 대해 직접 수학적 연산을 수행할 수 있도록 함으로써 개인정보 보호 연산(Privacy-Preserving Computation)의 범위를 확장한다. 연합 학습 환경에서는 암호화된 모델 매개변수(Encrypted Model Parameters) 또는 기울기 업데이트를 원래의 수치 값(Original Numerical Value)에 대한 노출 없이 처리할 수 있다. 동형 암호화는 유용한 기밀성 특성(Confidentiality Properties)을 제공하지만, 연산 복잡도(Computational Complexity)와 통신 오버헤드(Communication Overhead)가 실제 시스템의 확장성(Scalability)을 제한할 수 있다.

보안 다자간 연산(Secure Multiparty Computation)은 여러 독립적인 참여자가 개별 입력 정보(Individual Input)의 기밀성을 유지하면서 공동으로 연산 작업을 수행할 수 있도록 한다. 정보는 암호학적 공유 조각(Cryptographic Share)으로 분할되어 협력하는 연산 주체(Computational Entity)에게 분산될 수 있다. 기반 보안 가정(Security Assumptions)에 따라 참여자는 다른 주체에게 자신의 원본 입력(Original Input)을 공개하지 않고도 공동으로 집계 결과(Aggregation Result)를 계산할 수 있다.

신뢰 실행 환경(Trusted Execution Environment)은 공유 컴퓨팅 플랫폼(Shared Computing Platform) 내부에서 민감한 연산 작업을 무단 접근으로부터 보호하는 하드웨어 기반 격리 메커니즘(Hardware-Supported Isolation Mechanism)을 제공한다. 모델 집계(Model Aggregation), 기밀 추론(Confidential Inference) 및 선택적인 학습 작업은 보호된 실행 환경(Protected Execution Environment) 내부에서 수행될 수 있다. 하드웨어 증명(Hardware Attestation)과 보안 메모리 관리(Secure Memory Management)는 신뢰 관계(Trust Relationship)의 확립을 지원하지만, 하드웨어 취약점(Hardware Vulnerability)과 부채널 공격(Side-Channel Attack)은 여전히 중요한 고려사항이다.

개인정보 보호 학습은 협력 학습 프로세스(Collaborative Training Process)를 조작하려는 악의적인 참여자(Malicious Participant)에 대한 보호도 요구한다. 모델 오염(Model Poisoning), 위조된 업데이트(Fabricated Update) 및 승인되지 않은 참여자 접근(Unauthorized Participant Access)은 모델 무결성(Model Integrity)과 기밀성을 훼손할 수 있다. 인증 메커니즘(Authentication Mechanism), 디지털 서명(Digital Signature), 강건한 집계(Robust Aggregation) 및 개인정보 보호와 호환되는 업데이트 검증(Privacy-Compatible Update Validation)은 분산 연산 환경 전반에서 신뢰할 수 있는 협력 체계를 확립하는 데 기여한다.

통신 보안(Communication Security)은 연합 학습이 잠재적으로 신뢰할 수 없는 네트워크(Untrusted Network)를 통해 모델 정보를 반복적으로 교환한다는 점에서 개인정보 보호 인프라(Privacy-Preserving Infrastructure)의 필수 구성요소이다. 암호화된 통신 채널(Encrypted Communication Channel), 인증서 관리(Certificate Management), 접근 제어 정책(Access Control Policy) 및 보안 키 배포(Secure Key Distribution)는 전송되는 정보를 가로채기(Interception)와 변조(Modification)로부터 보호한다. 이러한 메커니즘은 학습 알고리즘(Learning Algorithm) 내부에 구현된 개인정보 보호 기능을 보완한다.

개인정보 보호는 연산 효율성(Computational Efficiency), 통신 오버헤드, 모델 정확도 및 수렴 안정성(Convergence Stability)과 관련된 중요한 상충관계(Trade-off)를 발생시킨다. 과도한 통계적 잡음은 학습 성능(Learning Performance)을 저하시킬 수 있으며, 복잡한 암호학적 연산(Cryptographic Operation)은 처리 지연시간(Processing Latency)과 자원 소비(Resource Consumption)를 증가시킬 수 있다. 효과적인 시스템 설계(System Design)는 응용 분야 요구사항(Application Requirements), 위협 모델(Threat Model), 가용 인프라(Available Infrastructure) 및 허용 가능한 성능 저하(Acceptable Performance Degradation)에 따라 상호 보완적인 개인정보 보호 메커니즘을 선택해야 한다.

개인정보 보호 학습은 의료(Healthcare), 금융 서비스(Financial Services), 산업 제조(Industrial Manufacturing), 자율주행 차량(Autonomous Vehicle) 및 물리적 AI(Physical AI) 시스템에서 특히 높은 가치를 제공한다. 병원은 환자 기록(Patient Record)을 직접 교환하지 않고 협력할 수 있으며, 금융기관은 고객 정보(Customer Information)를 보호하면서 공유 분석 모델(Shared Analytical Model)을 개발할 수 있다. 또한 로봇 시스템(Robotic System)은 민감한 센서 기록(Sensitive Sensor Recording)과 독점적인 산업 공정(Proprietary Industrial Process)의 공개를 제한하면서 운영 지식(Operational Knowledge)을 공동 학습에 제공할 수 있다.

상용 개인정보 보호 학습(Production Privacy-Preserving Learning)은 데이터 거버넌스(Data Governance), 규제 준수(Regulatory Compliance), 보안 모니터링(Security Monitoring) 및 기계 학습 운영(MLOps) 인프라와의 통합을 요구한다. 개인정보 보호 정책(Privacy Policy)은 허용되는 정보 교환(Information Exchange), 참여자 책임(Participant Responsibility), 데이터 보존 요구사항(Retention Requirements) 및 허용 가능한 정보 공개 위험(Acceptable Disclosure Risk)을 정의해야 한다. 지속적인 개인정보 보호 감사(Continuous Privacy Auditing), 취약점 평가(Vulnerability Assessment) 및 모델 평가(Model Evaluation)는 전체 운영 수명주기(Operational Lifecycle)에 걸쳐 기밀성을 유지하고 책임성 있는 분산 지능(Accountable Distributed Intelligence)의 구현을 지원한다.

## 20.03 Federated Optimization

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

연합 최적화(Federated Optimization)는 학습 데이터 세트(Training Dataset)에 대한 중앙 집중식 접근(Centralized Access) 없이 분산된 참여자 간의 모델 개선(Model Improvement)을 조정하는 기계 학습 최적화(Machine Learning Optimization)의 전문 분야이다. 주요 목적은 통계적 이질성(Statistical Heterogeneity), 연산 제약(Computational Limitations), 통신 제약(Communication Constraints) 및 개인정보 보호 요구사항(Privacy Requirements)을 수용하면서 여러 독립적인 데이터 환경에서 효과적으로 작동하는 모델 매개변수(Model Parameters)를 식별하는 것이다.

기존의 중앙 집중식 최적화(Centralized Optimization)와 달리 연합 최적화는 개별 참여자와 관련된 여러 로컬 목적함수(Local Objective Function)를 기반으로 작동한다. 각 클라이언트(Client)는 로컬에서 사용 가능한 학습 샘플(Training Sample)을 활용하여 독립적으로 매개변수 업데이트(Parameter Update)를 계산한다. 전역 최적화 목적함수(Global Optimization Objective)는 일반적으로 이러한 로컬 목적함수의 가중 결합(Weighted Combination)으로 정의되며, 직접적인 데이터 통합(Data Consolidation) 없이 분산된 지식(Distributed Knowledge)이 공유 모델(Shared Model)에 기여할 수 있도록 한다.

연합 평균화(Federated Averaging)는 일반적으로 FedAvg라고 불리며, 연합 최적화의 대표적인 기본 알고리즘(Foundational Algorithm)이다. 각 통신 라운드(Communication Round)에서 선택된 클라이언트는 현재의 전역 모델(Global Model)을 전달받고 여러 차례의 로컬 확률적 경사 하강법(Local Stochastic Gradient Descent) 연산을 수행한다. 이후 조정 서버(Coordination Server)는 일반적으로 로컬 데이터 세트 크기(Local Dataset Size)에 따른 가중 평균(Weighted Averaging)을 통해 업데이트된 모델 매개변수를 결합하여 다음 전역 모델을 생성한다.

로컬 최적화(Local Optimization)는 참여 클라이언트가 모델 업데이트를 교환하기 전에 여러 학습 반복(Training Iteration)을 수행할 수 있도록 함으로써 통신 요구사항(Communication Requirements)을 감소시킨다. 그러나 로컬 최적화 단계(Local Optimization Step)의 수를 증가시키는 것이 반드시 전역 수렴(Global Convergence)을 향상시키는 것은 아니다. 로컬 데이터 세트가 상당히 다른 통계적 특성(Statistical Characteristics)을 나타내는 경우, 과도한 로컬 학습(Local Training)은 개별 모델이 서로 호환되지 않는 최적화 방향(Optimization Direction)으로 이동하도록 할 수 있다.

클라이언트 드리프트(Client Drift)는 로컬 최적화 궤적(Local Optimization Trajectory)과 목표 전역 최적화 방향(Global Optimization Direction) 사이의 편차(Divergence)를 의미한다. 이러한 현상은 분산 데이터 세트가 비독립·비동일 분포(Non-IID) 특성을 나타낼 때 특히 중요해진다. 클래스 분포(Class Distribution), 특징 표현(Feature Representation), 환경 조건(Environmental Conditions) 및 샘플 가용성(Sample Availability)의 차이는 상충하는 기울기(Conflicting Gradient)를 발생시키고 기존 매개변수 평균화(Parameter Averaging)의 효과를 감소시킬 수 있다.

연합 근접 최적화(Federated Proximal Optimization)는 일반적으로 FedProx라고 불리며, 로컬 목적함수에 근접 정규화 항(Proximal Regularization Term)을 도입함으로써 통계적 이질성과 시스템 이질성(System Heterogeneity)을 해결한다. 이러한 추가 항은 로컬 학습 과정에서 현재 전역 모델로부터 과도하게 벗어나는 경우에 페널티(Penalty)를 부과한다. 로컬 매개변수 변화량(Local Parameter Change)의 크기를 제한함으로써 FedProx는 참여자가 상당히 다른 데이터 세트와 연산 성능(Computational Capability)을 보유한 환경에서 최적화 안정성(Optimization Stability)을 향상시킬 수 있다.

확률적 제어 평균화(Stochastic Controlled Averaging)는 일반적으로 SCAFFOLD라고 불리며, 로컬 최적화 방향과 전역 최적화 방향 사이의 불일치를 보정하기 위해 제어 변수(Control Variate)를 도입한다. 이러한 보정 메커니즘(Correction Mechanism)은 참여 클라이언트 간의 기울기 추정값(Gradient Estimate)에서 발생하는 체계적인 차이를 보상한다. SCAFFOLD는 이질적인 데이터 분포(Heterogeneous Data Distribution) 환경에서 클라이언트 드리프트를 감소시키고 통신 효율성(Communication Efficiency)을 향상시킬 수 있지만, 추가적인 최적화 상태(Optimization State)를 유지해야 하므로 자원 오버헤드(Resource Overhead)가 발생한다.

적응형 연합 최적화(Adaptive Federated Optimization)는 중앙 집중식 적응형 학습 방법(Centralized Adaptive Learning Method)에서 영감을 얻은 서버 측 최적화 알고리즘(Server-Side Optimization Algorithm)을 통합함으로써 기존 집계(Aggregation) 방식의 범위를 확장한다. FedAdam, FedAdagrad 및 FedYogi와 같은 접근 방식은 이전 최적화 단계에서 축적된 정보를 활용하여 전역 매개변수 업데이트(Global Parameter Update)를 조정한다. 이러한 방법은 집계된 클라이언트 기여 정보(Aggregated Client Contribution)의 통계적 특성에 따라 업데이트 크기(Update Magnitude)를 적응적으로 조정함으로써 수렴 특성(Convergence Behavior)을 향상시킬 수 있다.

학습률 관리(Learning Rate Management)는 로컬 최적화와 전역 최적화 프로세스가 서로 다른 연산 계층(Computational Level)에서 작동한다는 점에서 연합 최적화의 필수 구성요소이다. 로컬 학습률(Local Learning Rate)은 개별 클라이언트 업데이트의 크기를 결정하는 반면, 서버 학습률(Server Learning Rate)은 집계된 정보가 전역 모델에 반영되는 정도를 제어한다. 조정된 학습률 스케줄(Learning Rate Schedule)은 수렴 속도(Convergence Speed), 수치적 안정성(Numerical Stability) 및 일반화 성능(Generalization Performance) 사이의 균형을 유지하는 데 기여한다.

클라이언트 선택(Client Selection)은 각 학습 라운드(Training Round)에서 사용 가능한 참여자의 일부만 기여할 수 있다는 점에서 연합 최적화에 상당한 영향을 미친다. 무작위 선택(Random Selection)은 단순한 참여 메커니즘(Participation Mechanism)을 제공하는 반면, 자원 인식형 선택(Resource-Aware Selection) 및 통계 정보 기반 선택(Statistically Informed Selection) 전략은 학습 효율성(Training Efficiency)을 향상시킬 수 있다. 그러나 고성능 클라이언트를 반복적으로 우선시하면 참여 편향(Participation Bias)이 발생하고 자원이 제한된 환경(Resource-Constrained Environment)의 대표성(Representativeness)이 감소할 수 있다.

집계 가중치 부여(Aggregation Weighting)는 개별 클라이언트의 기여가 전역 모델 개발(Global Model Development)에 미치는 영향의 정도를 결정한다. 데이터 세트 크기 기반 가중치 부여(Dataset-Size Weighting)는 사용 가능한 학습 샘플의 수를 반영하기 때문에 널리 사용되지만, 더 큰 데이터 세트를 보유한 참여자가 최적화 과정을 지배하도록 할 수 있다. 대안적인 가중치 부여 메커니즘(Weighting Mechanism)은 목표 전역 학습 목적함수(Global Learning Objective)에 따라 데이터 품질(Data Quality), 모델 성능(Model Performance), 분포 다양성(Distribution Diversity), 조직적 우선순위(Organizational Priorities) 및 공정성 요구사항(Fairness Requirements)을 반영할 수 있다.

통신 효율적 연합 최적화(Communication-Efficient Federated Optimization)는 참여 클라이언트와 조정 서버 사이에서 교환되는 정보량을 최소화하고자 한다. 기울기 희소화(Gradient Sparsification), 매개변수 양자화(Parameter Quantization), 업데이트 압축(Update Compression) 및 선택적 매개변수 전송(Selective Parameter Transmission)은 네트워크 대역폭 소비(Network Bandwidth Consumption)를 감소시킬 수 있다. 이러한 기술은 통신 비용 절감(Communication Savings), 정보 손실(Information Loss), 수치적 오류(Numerical Error) 및 최적화 수렴 성능의 잠재적 저하(Potential Degradation) 사이의 균형을 신중하게 유지해야 한다.

비동기식 연합 최적화(Asynchronous Federated Optimization)는 선택된 모든 참여자가 로컬 학습 작업을 완료할 때까지 기다리지 않고 조정 서버가 클라이언트 업데이트를 반영할 수 있도록 한다. 이러한 접근 방식은 연산 자원 활용률(Computational Resource Utilization)을 향상시키고 처리 속도가 느린 클라이언트로 인해 발생하는 지연(Delay)을 감소시킬 수 있다. 그러나 오래된 전역 모델(Outdated Global Model)에서 생성된 업데이트는 매개변수 노후화(Parameter Staleness)를 발생시키므로 적절한 가중치 부여(Weighting), 버전 관리(Version Management) 및 수렴 제어 메커니즘(Convergence Control Mechanism)이 필요하다.

개인화 연합 최적화(Personalized Federated Optimization)는 단일 전역 모델이 모든 참여 클라이언트에게 최적의 성능(Optimal Performance)을 제공하지 못할 수 있다는 점을 고려한다. 공유 특징 표현(Shared Feature Representation)은 협력적으로 최적화하면서 선택된 모델 구성요소(Model Component)는 로컬 환경에 적응할 수 있도록 유지할 수 있다. 개인화 아키텍처(Personalized Architecture), 로컬 미세 조정(Local Fine-Tuning), 군집 기반 연합 학습(Clustered Federated Learning) 및 다중 작업 최적화(Multitask Optimization)는 집단 지식 획득(Collective Knowledge Acquisition)의 이점을 유지하면서 개별 클라이언트 성능을 향상시킬 수 있다.

강건한 연합 최적화(Robust Federated Optimization)는 신뢰할 수 없는 업데이트(Unreliable Update), 악의적인 참여자(Malicious Participant) 및 개인정보 보호 관련 교란(Privacy-Related Disturbance)을 처리해야 한다. 비정상적인 매개변수 기여(Abnormal Parameter Contribution)는 전역 학습을 불안정하게 만들 수 있으며, 차등 개인정보 보호(Differential Privacy) 메커니즘은 최적화 프로세스에 통계적 잡음(Statistical Noise)을 추가한다. 강건한 집계(Robust Aggregation), 기울기 클리핑(Gradient Clipping), 업데이트 크기 제어(Controlled Update Magnitude) 및 개인정보 보호 인식형 최적화(Privacy-Aware Optimization) 전략은 까다로운 운영 조건에서 모델 무결성(Model Integrity)과 수렴 성능을 유지하는 데 기여한다.

연합 최적화의 실제 효과는 전역 모델 정확도(Global Model Accuracy), 로컬 성능(Local Performance), 수렴 속도, 통신 효율성, 연산 자원 소비(Computational Resource Consumption) 및 개인정보 보호(Privacy Protection) 사이의 균형에 따라 결정된다. 상용 AI 인프라(Production AI Infrastructure)에서 최적화 전략은 현실적인 참여 패턴(Participation Pattern)과 이질적인 운영 조건(Heterogeneous Operating Conditions)하에서 평가되어야 한다. 이러한 역량은 분산된 엣지 AI(Edge AI) 및 기업형 AI(Enterprise AI) 시스템 전반에서 확장 가능한 협력 지능(Scalable Collaborative Intelligence)을 구현하기 위한 기반을 확립한다.

## 20.04 Cross Device Learning

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

장치 간 학습(Cross-Device Learning)은 대규모 분산 컴퓨팅 장치(Distributed Computing Device)가 로컬에서 생성된 데이터(Local Data)를 활용하여 협력적으로 기계 학습(Machine Learning) 모델을 학습하는 연합 학습(Federated Learning) 패러다임이다. 스마트폰(Smartphone), 웨어러블 장치(Wearable Device), 임베디드 시스템(Embedded System), 자율 로봇(Autonomous Robot) 및 사물인터넷 장치(IoT Device)는 원본 데이터 세트(Original Dataset)를 중앙 집중식 컴퓨팅 인프라(Centralized Computing Infrastructure)로 전송하지 않고 집단 모델 개발(Collective Model Development)에 참여할 수 있다.

일반적으로 제한된 수의 상대적으로 안정적인 조직이 참여하는 사일로 간 연합 학습(Cross-Silo Federated Learning)과 달리, 장치 간 학습은 잠재적으로 수백만 개의 독립적으로 관리되는 장치에서 작동한다. 이러한 장치는 간헐적 연결성(Intermittent Connectivity), 예측하기 어려운 가용성(Unpredictable Availability) 및 연산 성능(Computational Capability)의 상당한 차이를 나타내는 경우가 많다. 따라서 장치 간 학습은 높은 확장성(Scalability)과 적응성(Adaptability)을 갖춘 조정 메커니즘(Coordination Mechanism)을 요구한다.

장치 간 학습의 기본 아키텍처(Fundamental Architecture)는 참여 엣지 장치(Participating Edge Device), 중앙 집중식 또는 계층적 조정 서비스(Centralized or Hierarchical Coordination Service), 통신 네트워크(Communication Network) 및 모델 집계 인프라(Model Aggregation Infrastructure)로 구성된다. 각 참여 장치는 로컬에서 접근 가능한 학습 정보를 유지하고 선택된 최적화 작업(Optimization Operation)을 수행한다. 조정 서비스는 장치 등록(Device Registration), 참여자 선택(Participant Selection), 모델 배포(Model Distribution), 업데이트 수집(Update Collection) 및 전역 모델 집계(Global Model Aggregation)를 관리한다.

일반적인 장치 간 학습 주기(Cross-Device Learning Cycle)는 조정 서버(Coordination Server)가 참여 자격을 갖춘 장치의 일부를 선택하고 현재 전역 모델(Global Model)을 배포하는 것으로 시작된다. 선택된 장치는 가용 연산 자원(Available Computational Resources)과 로컬에서 생성된 데이터 세트를 활용하여 독립적으로 로컬 학습(Local Training)을 수행한다. 이후 업데이트된 모델 매개변수(Model Parameters)는 집계 인프라(Aggregation Infrastructure)로 전송되며, 집단 기여 정보(Collective Contribution)를 결합하여 개선된 전역 모델을 생성한다.

장치 참여 자격 관리(Device Eligibility Management)는 참여 장치가 협력 학습(Collaborative Learning)과 직접적으로 관련되지 않은 주요 운영 작업(Primary Operational Task)을 수행하는 경우가 많기 때문에 필수적이다. 학습 활동은 가용 처리 용량(Available Processing Capacity), 메모리 사용률(Memory Utilization), 배터리 상태(Battery Condition), 네트워크 연결성(Network Connectivity) 및 장치 온도(Device Temperature)에 따라 스케줄링되어야 한다. 자원 인식형 참여 메커니즘(Resource-Aware Participation Mechanism)은 정상적인 장치 작동에 대한 간섭을 최소화하고 적절한 사용자 경험(User Experience)을 유지하는 데 기여한다.

연산 이질성(Computational Heterogeneity)은 분산 장치가 서로 다른 프로세서 아키텍처(Processor Architecture), 가속기 기술(Accelerator Technology), 메모리 구성(Memory Configuration) 및 운영체제(Operating System)를 사용할 수 있다는 점에서 주요 공학적 과제이다. 고성능 엣지 플랫폼(High-Performance Edge Platform)은 복잡한 신경망 학습(Neural Network Training) 작업을 수행할 수 있는 반면, 자원 제약형 임베디드 장치(Resource-Constrained Embedded Device)는 제한적인 매개변수 업데이트(Parameter Update)만 지원할 수 있다. 적응형 학습 구성(Adaptive Training Configuration)은 이러한 차이를 수용하는 데 기여한다.

에너지 효율성(Energy Efficiency)은 많은 참여 장치가 제한된 배터리 자원(Battery Resources)을 사용하여 작동하기 때문에 장치 간 학습에서 특히 중요하다. 로컬 학습, 메모리 접근(Memory Access) 및 무선 통신(Wireless Communication)은 에너지 소비(Energy Consumption)를 상당히 증가시킬 수 있다. 에너지 인식형 스케줄링(Energy-Aware Scheduling), 경량 신경망 아키텍처(Lightweight Neural Network Architecture), 선택적 매개변수 최적화(Selective Parameter Optimization) 및 충전 상태 기반 참여(Charging-State-Based Participation)는 협력 학습이 장치 운영에 미치는 영향을 감소시킬 수 있다.

통계적 이질성(Statistical Heterogeneity)은 개별 장치가 서로 다른 사용자 행동(User Behavior), 환경 조건(Environmental Conditions), 센서 특성(Sensor Characteristics) 및 운영 패턴(Operational Pattern)에 따라 데이터를 생성하기 때문에 발생한다. 결과적으로 로컬 데이터 세트는 비독립·비동일 분포(Non-IID) 특성을 나타내는 경우가 많다. 연합 최적화 알고리즘(Federated Optimization Algorithm)은 전역 수렴(Global Convergence), 일반화 성능(Generalization Performance) 및 개별 장치 정확도(Individual Device Accuracy)를 유지하기 위해 이러한 데이터 분포의 차이를 처리해야 한다.

통신 효율성(Communication Efficiency)은 참여 장치의 수와 공유 모델(Shared Model)의 크기가 증가함에 따라 더욱 중요해진다. 전체 모델 매개변수(Complete Model Parameters)를 반복적으로 전송하면 상당한 네트워크 트래픽(Network Traffic)과 통신 비용(Communication Cost)이 발생할 수 있다. 모델 압축(Model Compression), 매개변수 양자화(Parameter Quantization), 기울기 희소화(Gradient Sparsification) 및 매개변수 효율적 미세 조정(Parameter-Efficient Fine-Tuning)은 유용한 학습 정보(Learning Information)를 유지하면서 데이터 전송 요구사항(Transmission Requirements)을 감소시킬 수 있다.

부분 참여(Partial Participation)는 대규모 장치 간 학습(Large-Scale Cross-Device Learning)의 기본적인 운영 특성이다. 등록된 모든 장치가 각 학습 라운드(Training Round)에 기여하도록 요구하는 대신, 조정 서비스는 가용 참여자 중 관리 가능한 부분집합(Subset)을 선택한다. 적절한 샘플링 전략(Sampling Strategy)은 연산 효율성(Computational Efficiency), 통계적 대표성(Statistical Representativeness), 참여 공정성(Participation Fairness) 및 자원이 제한된 장치(Resource-Constrained Device)가 체계적으로 배제될 위험 사이의 균형을 유지해야 한다.

개인정보 보호(Privacy) 및 보안(Security) 요구사항은 장치 간 학습이 개인정보(Personal Information)와 민감한 운영 데이터(Sensitive Operational Data)를 포함하는 경우가 많기 때문에 특히 중요하다. 원본 데이터 세트가 참여 장치에 유지되더라도 전송되는 모델 업데이트(Model Update)를 통해 로컬 학습 샘플(Local Training Sample)에 관한 정보가 노출될 수 있다. 보안 집계(Secure Aggregation), 차등 개인정보 보호(Differential Privacy), 암호화 통신(Encrypted Communication) 및 장치 인증(Device Authentication)은 정보 공개 위험(Disclosure Risk)을 감소시키기 위한 상호 보완적인 메커니즘을 제공한다.

개인화 장치 간 학습(Personalized Cross-Device Learning)은 서로 다른 조건에서 작동하는 장치에 단일 전역 모델(Single Global Model)을 적용할 때 발생하는 한계를 해결한다. 공유 신경망 구성요소(Shared Neural Network Component)는 공통 표현(Common Representation)을 학습할 수 있으며, 선택된 매개변수는 개별 환경(Individual Environment)에 적응할 수 있도록 유지된다. 로컬 미세 조정(Local Fine-Tuning), 개인화 예측 계층(Personalized Prediction Layer) 및 군집 기반 연합 학습(Clustered Federated Learning)은 집단 학습(Collective Learning)의 이점을 유지하면서 장치별 성능(Device-Specific Performance)을 향상시킬 수 있다.

내결함성(Fault Tolerance)과 비동기식 조정(Asynchronous Coordination)은 참여 장치가 네트워크 연결을 해제하거나 학습을 중단하거나 예기치 않은 자원 제약(Resource Limitation)을 경험할 수 있기 때문에 필수적이다. 학습 인프라(Training Infrastructure)는 통신 시간 초과(Communication Timeout), 불완전한 업데이트 처리(Incomplete Update Handling), 모델 버전 관리(Model Version Management) 및 복구 메커니즘(Recovery Mechanism)을 지원해야 한다. 비동기식 집계(Asynchronous Aggregation)는 오래된 업데이트(Outdated Update)가 적절하게 관리되는 조건에서 자원 활용률(Resource Utilization)을 향상시킬 수 있다.

계층적 장치 간 학습(Hierarchical Cross-Device Learning)은 참여 장치와 중앙 집중식 조정 인프라(Centralized Coordination Infrastructure) 사이에 중간 집계 서비스(Intermediate Aggregation Service)를 도입한다. 엣지 게이트웨이(Edge Gateway), 지역 서버(Regional Server) 및 산업용 컴퓨팅 플랫폼(Industrial Computing Platform)은 통합된 정보(Consolidated Information)를 상위 계층 서비스(Higher-Level Service)로 전송하기 전에 로컬 모델 업데이트를 집계할 수 있다. 이러한 아키텍처는 광역 네트워크 트래픽(Wide-Area Network Traffic)을 감소시키고 연산 작업 부하(Computational Workload)를 분산하며 지리적 영역(Geographical Region) 전반에서 확장성을 향상시킬 수 있다.

장치 간 학습은 물리적 AI(Physical AI), 자율주행 차량(Autonomous Vehicle), 이동 로봇(Mobile Robotics), 스마트 제조(Smart Manufacturing) 및 지능형 센서 네트워크(Intelligent Sensor Network)에 상당한 발전 기회를 제공한다. 분산된 기계(Distributed Machine)는 원시 센서 기록(Raw Sensor Recording)을 지속적으로 업로드하지 않고 다양한 운영 환경(Operational Environment)에서 획득한 지식을 공동 학습에 제공할 수 있다. 협력 학습은 적절한 검증 절차(Validation Procedure)를 기반으로 인식 모델(Perception Model), 예지 보전 역량(Predictive Maintenance Capability) 및 환경 적응성(Environmental Adaptability)을 향상시킬 수 있다.

상용 장치 간 학습(Production Cross-Device Learning)은 엣지 AI 인프라(Edge AI Infrastructure), 장치 관리 플랫폼(Device Management Platform), 기계 학습 운영 파이프라인(MLOps Pipeline), 보안 모니터링(Security Monitoring) 및 자동화된 모델 배포(Automated Model Deployment)와의 통합을 요구한다. 성능 평가(Performance Evaluation)는 전역 정확도(Global Accuracy), 장치별 성능, 에너지 소비, 통신 효율성, 참여율(Participation Rate) 및 운영 신뢰성(Operational Reliability)을 고려해야 한다. 이러한 역량은 상호 연결된 물리적 환경(Physical Environment)과 디지털 환경(Digital Environment) 전반에서 확장 가능한 탈중앙화 지능(Scalable Decentralized Intelligence)을 구현하기 위한 기반을 확립한다.

## 20.05 Enterprise Federated AI

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

기업형 연합 AI(Enterprise Federated AI)는 조직이 자체 데이터와 연산 인프라(Computational Infrastructure)에 대한 독립적인 제어권을 유지하면서 협력적으로 인공지능 모델을 개발, 최적화 및 배포할 수 있도록 하는 아키텍처 접근 방식(Architectural Approach)이다. 기존의 중앙 집중식 AI 플랫폼(Centralized AI Platform)과 달리 기업형 연합 AI는 조직 경계(Organizational Boundary)를 넘어 학습 작업을 분산함으로써 민감한 정보(Sensitive Information)의 직접적인 통합 없이 협력 지능(Collaborative Intelligence)을 지원한다.

기업형 연합 AI는 주로 사일로 간 연합 학습(Cross-Silo Federated Learning) 환경에서 작동하며, 참여 주체(Participating Entity)는 일반적으로 기업, 연구기관, 병원, 제조시설 또는 정부기관으로 구성된다. 이러한 참여자는 일반적으로 상대적으로 안정적인 연산 자원(Computational Resources)과 네트워크 연결성(Network Connectivity)을 보유하고 있다. 그러나 조직 정책(Organizational Policy), 보안 요구사항(Security Requirements) 및 데이터 거버넌스(Data Governance)의 차이는 상당한 통합 과제(Integration Challenge)를 발생시킨다.

기업형 연합 AI의 기본 아키텍처(Fundamental Architecture)는 조직별 데이터 저장소(Organizational Data Repository), 로컬 학습 환경(Local Training Environment), 연합 조정 서비스(Federation Coordination Service), 보안 통신 채널(Secure Communication Channel) 및 전역 모델 관리 인프라(Global Model Management Infrastructure)로 구성된다. 각 조직은 내부 정보에 대한 관리 권한을 유지하면서 승인된 모델 업데이트(Authorized Model Update)를 협력 학습 프로세스(Collaborative Learning Process)에 제공한다. 중앙 집중식 또는 분산형 조정 메커니즘(Distributed Coordination Mechanism)은 이러한 기여 정보를 공유 AI 모델(Shared AI Model)로 통합한다.

기업 데이터 거버넌스(Enterprise Data Governance)는 협력 학습이 수행될 수 있는 운영 경계(Operational Boundary)를 설정한다. 참여 조직은 데이터 소유권(Data Ownership), 허용되는 연산 작업(Permitted Computational Operation), 정보 교환 정책(Information Exchange Policy), 데이터 보존 요구사항(Retention Requirements) 및 모델 관리 책임(Model Management Responsibility)을 정의해야 한다. 거버넌스 프레임워크(Governance Framework)는 연합 학습 활동이 계약상 의무(Contractual Obligation), 내부 보안 정책(Internal Security Policy) 및 적용 가능한 규제 요구사항(Regulatory Requirements)과 일치하도록 보장한다.

상호운용성(Interoperability)은 참여 기업이 서로 다른 하드웨어 플랫폼(Hardware Platform), 소프트웨어 환경(Software Environment), 데이터 관리 시스템(Data Management System) 및 기계 학습 프레임워크(Machine Learning Framework)를 운영하는 경우가 많기 때문에 근본적인 요구사항이다. 표준화된 통신 프로토콜(Communication Protocol), 응용 프로그램 인터페이스(Application Programming Interface, API), 모델 직렬화 형식(Model Serialization Format) 및 메타데이터 정의(Metadata Definition)는 시스템 통합을 용이하게 한다. 공통 기술 명세(Common Technical Specification)는 구현 복잡도(Implementation Complexity)를 감소시키고 이질적인 기업 환경(Heterogeneous Enterprise Environment) 전반에서 지속 가능한 협력을 지원한다.

연합 오케스트레이션(Federation Orchestration)은 참여 조직 전반에서 수행되는 협력 학습의 전체 수명주기(Lifecycle)를 관리한다. 조정 서비스(Coordination Service)는 모델 구성(Model Configuration)을 배포하고, 로컬 학습 작업을 스케줄링하며, 승인된 업데이트를 수집하고, 집계 알고리즘(Aggregation Algorithm)을 실행하며, 수렴(Convergence)을 모니터링한다. 기업형 오케스트레이션(Enterprise Orchestration)은 조직 간 협약(Organizational Agreement)과 운영 제약(Operational Constraints)에 따라 참여자 등록(Participant Registration), 자원 할당(Resource Allocation), 장애 복구(Failure Recovery) 및 제어된 실행(Controlled Execution)도 지원해야 한다.

보안 아키텍처(Security Architecture)는 기업형 연합 AI가 상업적으로 민감한 정보(Commercially Sensitive Information), 독점 기술(Proprietary Technology) 및 핵심 운영 데이터(Critical Operational Data)를 포함하는 경우가 많기 때문에 특히 중요하다. 신원 관리(Identity Management), 상호 인증(Mutual Authentication), 암호화 통신(Encrypted Communication), 디지털 서명(Digital Signature) 및 역할 기반 접근 제어(Role-Based Access Control, RBAC)는 보호된 협력 환경(Protected Collaboration Environment)을 확립한다. 제로 트러스트 원칙(Zero-Trust Principles)은 신원과 접근 권한(Permission)을 지속적으로 검증함으로써 무단 접근(Unauthorized Access)의 위험을 추가적으로 감소시킬 수 있다.

개인정보 보호 기술(Privacy-Preserving Technology)은 원시 데이터 세트(Raw Dataset)를 조직 내부에 유지하는 것 이상의 추가적인 보호 기능을 제공한다. 보안 집계(Secure Aggregation), 차등 개인정보 보호(Differential Privacy), 동형 암호화(Homomorphic Encryption) 및 보안 다자간 연산(Secure Multiparty Computation)은 협력 학습 과정에서 정보 공개(Information Disclosure)를 감소시킬 수 있다. 기업은 위협 모델(Threat Model), 기밀성 요구사항(Confidentiality Requirements), 연산 자원 및 허용 가능한 성능 상충관계(Performance Trade-off)에 따라 적절한 보호 메커니즘(Protection Mechanism)을 선택해야 한다.

기업 환경에서의 연합 최적화(Federated Optimization)는 데이터 세트 크기(Dataset Size), 통계적 분포(Statistical Distribution), 레이블링 품질(Labeling Quality) 및 조직 목표(Organizational Objective)의 차이를 수용해야 한다. 기존의 샘플 수 기반 가중 집계(Sample-Weighted Aggregation)는 더 큰 데이터 세트를 보유한 기업에 불균형적으로 유리하게 작용할 수 있다. 대안적인 최적화 전략(Optimization Strategy)은 데이터 품질(Data Quality), 분포 다양성(Distribution Diversity), 공정성 요구사항(Fairness Requirements) 및 협의된 기여 정책(Negotiated Contribution Policy)을 반영하여 더욱 균형 잡힌 협력 학습 결과를 달성할 수 있다.

기업형 연합 AI는 기계 학습 운영(Machine Learning Operations, MLOps) 인프라와의 포괄적인 통합을 요구한다. 모델 레지스트리(Model Registry), 실험 추적(Experiment Tracking), 구성 관리(Configuration Management), 자동화된 검증(Automated Validation), 배포 파이프라인(Deployment Pipeline) 및 모니터링 서비스(Monitoring Service)는 분산된 조직 환경(Distributed Organizational Environment)을 지원해야 한다. 일관된 모델 버전 관리(Model Versioning)와 재현 가능한 학습 구성(Reproducible Training Configuration)은 참여자가 공유 모델을 평가하고 전체 AI 수명주기(AI Lifecycle)에 걸쳐 추적성(Traceability)을 유지할 수 있도록 한다.

모델 소유권(Model Ownership)과 지식재산권 관리(Intellectual Property Management)는 협력적인 기업형 AI 개발(Collaborative Enterprise AI Development)에서 중요한 고려사항이다. 참여 조직은 초기 모델(Initial Model), 로컬에서 생성된 업데이트(Locally Generated Update), 집계 모델(Aggregated Model) 및 후속 개선 사항(Subsequent Improvement)에 대한 소유권을 정의하는 협약을 수립해야 한다. 라이선스 조건(Licensing Conditions), 상용화 권리(Commercialization Rights), 기여자 명시(Contribution Attribution) 및 참여자 탈퇴 절차(Participant Withdrawal Procedure)는 협력 학습을 시작하기 전에 확립되어야 한다.

산업 제조(Industrial Manufacturing)는 생산시설(Production Facility)이 서로 다른 환경 및 장비 조건에서 가치 있는 운영 정보(Operational Information)를 생성하기 때문에 기업형 연합 AI에 상당한 적용 기회를 제공한다. 제조기업은 민감한 생산 기록(Sensitive Production Record)과 독점적인 제조 지식(Proprietary Manufacturing Knowledge)을 각자의 시설 내부에 유지하면서 결함 검출(Defect Detection), 예지 보전(Predictive Maintenance), 공정 최적화(Process Optimization) 및 품질 검사(Quality Inspection) 모델을 협력적으로 개선할 수 있다.

물리적 AI(Physical AI)와 자율 로봇공학(Autonomous Robotics)은 지리적으로 분산된 로봇 플릿(Distributed Robot Fleet)과 산업 운영 환경(Industrial Operating Environment) 전반에서 기업형 연합 학습(Enterprise Federated Learning)의 이점을 활용할 수 있다. 조직은 서로 다른 센서 구성(Sensor Configuration), 지형 조건(Terrain Conditions), 장비 특성(Equipment Characteristics) 및 운영 시나리오(Operational Scenario)에서 획득한 지식을 공동 학습에 제공할 수 있다. 검증된 협력 모델(Validated Collaborative Model)은 모든 원시 센서 기록(Raw Sensor Recording)을 중앙 집중식으로 수집하지 않고도 인식 성능(Perception Performance), 환경 적응성(Environmental Adaptability) 및 운영 신뢰성(Operational Reliability)을 향상시킬 수 있다.

기업형 연합 AI는 인프라 투자(Infrastructure Investment), 연산 자원 할당(Computational Resource Allocation), 통신 비용(Communication Cost), 보안 관리(Security Management) 및 조직 간 조정(Organizational Coordination)과 관련된 경제적 고려사항(Economic Consideration)도 발생시킨다. 협력 학습은 중복된 모델 개발(Duplicated Model Development)과 중앙 집중식 데이터 저장 요구사항(Centralized Data Storage Requirements)을 감소시킬 수 있지만, 추가적인 거버넌스와 암호학적 처리(Cryptographic Processing)는 운영 비용(Operational Expense)을 증가시킬 수 있다. 따라서 경제성 평가(Economic Evaluation)는 총소유비용(Total Cost of Ownership, TCO)과 측정 가능한 사업적 이점(Measurable Business Benefit)을 고려해야 한다.

상용 환경의 신뢰성(Production Reliability)은 참여자 가용성(Participant Availability), 모델 수렴(Model Convergence), 업데이트 무결성(Update Integrity), 통신 성능(Communication Performance) 및 로컬 배포 결과(Local Deployment Outcome)에 대한 지속적인 모니터링(Continuous Monitoring)을 요구한다. 비정상적인 기여 정보(Abnormal Contribution), 호환되지 않는 소프트웨어 버전(Incompatible Software Version) 및 인프라 장애(Infrastructure Failure)는 확립된 운영 절차(Operational Procedure)를 통해 탐지되고 관리되어야 한다. 독립적 검증(Independent Validation), 단계적 배포(Staged Deployment), 롤백 메커니즘(Rollback Mechanism) 및 감사 추적 기록(Audit Trail)은 책임성과 복원력을 갖춘 기업형 AI 운영(Resilient Enterprise AI Operations)을 지원한다.

기업형 연합 AI는 궁극적으로 독립적인 조직과 분산 산업 생태계(Distributed Industrial Ecosystem) 전반에서 협력 지능을 구현하기 위한 기반을 확립한다. 그 효과는 연합 최적화, 개인정보 보호 연산(Privacy-Preserving Computation), 상호운용 가능한 인프라(Interoperable Infrastructure), 보안 아키텍처 및 조직 거버넌스(Organizational Governance)의 통합에 따라 결정된다. 이러한 역량은 기업이 운영 자율성(Operational Autonomy), 데이터 주권(Data Sovereignty) 및 경쟁적 이해관계(Competitive Interests)를 유지하면서 공유 AI 자원(Shared AI Resources)을 개발할 수 있도록 한다.
