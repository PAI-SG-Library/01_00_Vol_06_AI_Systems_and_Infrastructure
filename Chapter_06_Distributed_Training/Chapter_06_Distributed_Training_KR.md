**Volume 06. AI Systems and Infrastructure**

# 06. Distributed Training

## 06.00 Distributed Training Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

분산 학습(Distributed Training)은 인공지능 모델(Artificial Intelligence Model)을 여러 처리 장치 또는 컴퓨팅 노드(Computing Node)에 걸쳐 학습할 수 있도록 하는 기본적인 컴퓨팅 패러다임(Computing Paradigm)이다. 신경망(Neural Network)의 복잡성, 파라미터 수(Parameter Count), 데이터셋 크기(Dataset Size)가 증가함에 따라 개별 가속기(Accelerator)만으로는 연산 및 메모리 요구사항을 충족하기 어려워진다. 분산 학습은 통합된 학습 과정 내에서 여러 자원을 조정함으로써 이러한 한계를 극복한다.

분산 학습(Distributed Training)의 주요 목적은 모델 개발에 활용할 수 있는 연산 용량(Computational Capacity)을 확장하면서 학습 시간(Training Time)을 단축하는 것이다. 모든 수학적 연산을 단일 GPU 또는 가속기에서 실행하는 대신, 학습 작업부하(Training Workload)를 상호 연결된 여러 장치에 분산한다. 이러한 접근 방식은 연구자와 엔지니어가 더 큰 모델을 개발하고, 대규모 데이터셋을 처리하며, 현실적인 시간 제약 내에서 다양한 실험을 수행할 수 있도록 한다.

분산 학습 환경(Distributed Training Environment)은 일반적으로 GPU, TPU 또는 특수 인공지능 가속기(Specialized AI Accelerator)가 장착된 여러 컴퓨팅 노드(Computing Node)로 구성된다. 각 노드는 연산 자원(Computational Resource), 로컬 메모리(Local Memory), 통신 인터페이스(Communication Interface)를 제공한다. 고속 인터커넥트(High-Speed Interconnect)는 이러한 노드를 연결하여 학습 과정에서 모델 파라미터(Model Parameter), 기울기(Gradient), 활성화 값(Activation) 및 기타 중간 정보를 교환할 수 있도록 한다.

기본적인 학습 작업 흐름(Training Workflow)은 순전파(Forward Propagation), 손실 계산(Loss Computation), 역전파(Backward Propagation), 파라미터 최적화(Parameter Optimization)를 기반으로 유지된다. 그러나 분산 실행(Distributed Execution)은 참여 장치 간에 추가적인 조정 요구사항을 발생시킨다. 연산 작업은 적절하게 할당되어야 하며, 중간 결과는 장치 간에 전달되어야 하고, 파라미터 갱신(Parameter Update)은 선택된 분산 최적화 전략(Distributed Optimization Strategy)과 일관성을 유지해야 한다.

데이터 병렬성(Data Parallelism)은 가장 널리 채택되는 분산 학습 접근 방식 중 하나이다. 이러한 구성에서는 여러 장치가 동일한 신경망의 복제본(Model Replica)을 유지하면서 학습 데이터셋의 서로 다른 부분집합(Subset)을 처리한다. 각 장치는 독립적으로 로컬 기울기(Local Gradient)를 계산하며, 이후 이러한 기울기를 집계하여 조정된 파라미터 갱신을 수행한다. 이 방법은 공통된 모델 표현(Model Representation)을 유지하면서 데이터 처리량(Data Processing Throughput)을 증가시킨다.

모델 병렬성(Model Parallelism)은 신경망의 서로 다른 구성 요소를 여러 연산 장치에 분산하는 방식이다. 각 장치는 완전한 모델 복제본을 유지하는 대신 할당된 모델의 일부를 실행한다. 이러한 접근 방식은 모델 파라미터(Model Parameter), 중간 활성화 값(Intermediate Activation), 최적화기 상태(Optimizer State)가 단일 가속기의 메모리 용량(Memory Capacity)을 초과하여 기존의 데이터 병렬성(Data Parallelism)만으로는 충분하지 않은 경우에 특히 중요하다.

파이프라인 병렬성(Pipeline Parallelism)은 신경망 계층(Neural Network Layer)을 여러 장치에 분산된 순차적 연산 단계(Computational Stage)로 구성한다. 학습 배치(Training Batch)는 더 작은 마이크로배치(Microbatch)로 분할되며, 이러한 마이크로배치는 중첩 실행 방식(Overlapping Execution Pattern)을 통해 각 단계를 순차적으로 통과한다. 효과적인 파이프라인 스케줄링(Pipeline Scheduling)은 가속기의 유휴 시간(Idle Time)을 줄이고 연산 활용률(Computational Utilization)을 향상시키지만, 단계 간 의존성으로 인해 추가적인 동기화 및 스케줄링 복잡성이 발생한다.

기울기 동기화(Gradient Synchronization)는 분산 학습 작업자(Distributed Training Worker) 간의 일관성을 유지하기 위한 핵심 메커니즘이다. AllReduce와 같은 집단 통신 연산(Collective Communication Operation)은 중앙 집중형 파라미터 서버(Centralized Parameter Server)에 의존하지 않고 각 장치에서 계산된 로컬 기울기를 집계할 수 있도록 한다. 효율적인 동기화 전략(Synchronization Strategy)은 통신 오버헤드(Communication Overhead)를 최소화하면서 참여 장치가 수학적으로 조정된 최적화 갱신(Optimization Update)을 수행하도록 보장한다.

분산 학습(Distributed Training)은 동기식 실행(Synchronous Execution) 또는 비동기식 실행(Asynchronous Execution) 메커니즘을 통해 동작할 수 있다. 동기식 학습(Synchronous Training)은 각 전역 최적화 단계(Global Optimization Step)를 완료하기 전에 참여 작업자들을 조정하여 일관된 파라미터 상태(Parameter State)를 제공한다. 비동기식 학습(Asynchronous Training)은 작업자가 더 적은 동기화 장벽(Synchronization Barrier)으로 학습을 진행하도록 허용하여 자원 활용률(Resource Utilization)을 향상시킬 수 있지만, 기울기 지연(Gradient Staleness)과 추가적인 수렴 문제(Convergence Challenge)를 발생시킨다.

통신 효율성(Communication Efficiency)은 분산 학습 시스템의 확장성(Scalability)에 직접적인 영향을 미친다. 참여하는 가속기의 수가 증가함에 따라 데이터 교환(Data Exchange)은 주요 성능 병목현상(Performance Bottleneck)이 될 수 있다. NVLink, NVSwitch, InfiniBand 및 RDMA 지원 이더넷(RDMA-enabled Ethernet)과 같은 고대역폭 기술(High-Bandwidth Technology)은 통신 지연(Communication Latency)을 줄이고, 점차 대규모화되는 컴퓨팅 인프라(Computing Infrastructure) 전반에서 효율적인 집단 통신 연산을 지원한다.

메모리 관리(Memory Management)는 분산 학습의 또 다른 핵심 기반을 구성한다. 대규모 신경망(Large-Scale Neural Network)은 파라미터, 기울기, 최적화기 상태 및 중간 활성화 값을 저장하기 위해 상당한 메모리를 요구한다. 혼합 정밀도 학습(Mixed-Precision Training), 활성화 체크포인팅(Activation Checkpointing), 파라미터 샤딩(Parameter Sharding), 최적화기 상태 분할(Optimizer State Partitioning)과 같은 기술은 메모리 사용량(Memory Consumption)을 줄이고, 가용 하드웨어 자원 내에서 더 큰 연산 작업부하를 처리할 수 있도록 한다.

학습 확장성(Training Scalability)은 일반적으로 강한 확장(Strong Scaling)과 약한 확장(Weak Scaling) 방법론을 통해 평가된다. 강한 확장은 고정된 작업부하(Fixed Workload)를 처리하는 연산 자원이 증가함에 따라 실행 시간(Execution Time)이 얼마나 감소하는지를 측정한다. 약한 확장은 가용 자원에 비례하여 작업부하의 크기가 증가할 때 연산 효율성(Computational Efficiency)이 안정적으로 유지되는지를 평가한다. 통신 오버헤드와 동기화 지연(Synchronization Delay)은 이상적인 선형 확장(Linear Scaling)을 제한하는 주요 요인이다.

분산 학습은 최적화 하이퍼파라미터(Optimization Hyperparameter)의 신중한 조정도 요구한다. 작업자 수(Number of Workers)가 증가하면 일반적으로 유효 전역 배치 크기(Effective Global Batch Size)가 증가하며, 이는 기울기 통계적 특성(Gradient Statistics)과 수렴 거동(Convergence Behavior)을 변화시킬 수 있다. 학습률 스케줄링(Learning Rate Scheduling), 워밍업 전략(Warmup Strategy), 기울기 누적(Gradient Accumulation), 적절한 배치 크기 선택(Batch Size Selection)은 확장된 연산 용량을 활용하면서 학습 안정성(Training Stability)을 유지하는 데 도움을 준다.

현대적인 분산 학습 프레임워크(Distributed Training Framework)는 자원 조정(Resource Coordination)과 병렬 실행(Parallel Execution)을 단순화하는 소프트웨어 추상화(Software Abstraction)를 제공한다. PyTorch Distributed, DeepSpeed, Megatron-LM 및 JAX와 같은 기술은 다양한 병렬성(Parallelism), 집단 통신(Collective Communication), 메모리 최적화(Memory Optimization)의 조합을 지원한다. 이러한 프레임워크는 개발자가 복잡한 분산 연산 환경을 관리하면서 모델 아키텍처(Model Architecture)에 집중할 수 있도록 한다.

학습 인프라(Training Infrastructure)가 확장됨에 따라 결함 허용성(Fault Tolerance)과 운영 신뢰성(Operational Reliability)은 점점 더 중요해진다. 하드웨어 장애(Hardware Failure), 네트워크 중단(Network Interruption), 스토리지 오류(Storage Error), 소프트웨어 예외(Software Exception)는 장시간 진행되는 학습 작업을 중단시킬 수 있다. 분산 체크포인팅(Distributed Checkpointing), 자동 복구(Automated Recovery), 작업부하 모니터링(Workload Monitoring), 복원력 있는 오케스트레이션(Resilient Orchestration) 메커니즘은 연산 진행 상태를 보존하고 예상치 못한 장애로 인한 경제적 손실을 줄이는 데 도움을 준다.

대규모 언어 모델 학습(Large-Scale Language Model Training)은 수십억 또는 수조 개의 파라미터를 수용하기 위해 여러 분산 실행 전략(Distributed Execution Strategy)을 결합한다. 데이터 병렬성(Data Parallelism), 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 전문가 병렬성(Expert Parallelism)은 계층적 컴퓨팅 인프라(Hierarchical Computing Infrastructure) 내에서 함께 동작할 수 있다. 이러한 전략의 효과는 연산 처리량(Computational Throughput), 메모리 용량(Memory Capacity), 통신 대역폭(Communication Bandwidth), 에너지 소비량(Energy Consumption), 전체 학습 비용(Training Cost) 간의 균형에 따라 결정된다.

궁극적으로 분산 학습(Distributed Training)은 인공지능 모델 개발을 개별 가속기 실행 방식에서 조정된 시스템 수준 엔지니어링(System-Level Engineering)으로 전환한다. 분산 학습의 기반은 학습 알고리즘(Learning Algorithm), 연산 아키텍처(Computational Architecture), 메모리 관리(Memory Management), 통신 네트워크(Communication Network) 사이의 상호관계를 확립한다. 이러한 원리를 이해하는 것은 점차 고도화되는 인공지능 시스템을 지원할 수 있는 확장 가능하고(Scalable), 신뢰성 있으며(Reliable), 경제적으로 효율적인(Economically Efficient) 인공지능 인프라(AI Infrastructure)를 개발하는 데 필수적이다.

## 06.01 Data Parallel Training

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 병렬 학습(Data Parallel Training)은 논리적으로 동일한 모델 복제본(Model Replica)을 유지하면서 입력 데이터(Input Data)를 여러 연산 장치(Computational Device)에 분할하여 신경망 학습(Neural Network Training)을 가속하는 분산 학습 방법론(Distributed Learning Methodology)이다. 각 참여 장치는 학습 데이터의 서로 다른 부분집합(Subset)을 처리하고 독립적으로 로컬 기울기(Local Gradient)를 계산한다. 이후 이러한 기울기를 집계하여 분산 컴퓨팅 환경(Distributed Computing Environment) 전반에서 조정된 모델 파라미터 갱신(Model Parameter Update)을 수행한다.

데이터 병렬 학습(Data Parallel Training)의 기본 원리는 개별 학습 샘플(Training Sample)에 대한 기울기 계산(Gradient Computation)을 독립적으로 수행한 후 그 결과를 결합할 수 있다는 것이다. 전체 학습 배치(Training Batch)를 단일 가속기(Accelerator)에서 처리하는 대신 작업부하(Workload)를 여러 GPU, TPU 또는 기타 연산 장치에 분할한다. 이러한 접근 방식은 신경망 아키텍처(Neural Network Architecture)의 근본적인 변경 없이 전체 연산 처리량(Aggregate Computational Throughput)을 증가시킨다.

기존의 데이터 병렬 학습 시스템(Conventional Data Parallel Training System)은 각 참여 장치에 신경망의 완전한 복제본(Complete Replica)을 유지한다. 모델 파라미터(Model Parameter)는 모든 작업자(Worker)에서 일관되게 초기화되어 동일한 연산 상태(Computational State)에서 학습이 시작되도록 보장한다. 각 학습 반복(Training Iteration) 동안 개별 작업자는 할당된 학습 데이터셋(Training Dataset)의 부분집합을 사용하여 순전파(Forward Propagation), 로컬 손실 계산(Local Loss Computation), 역전파(Backward Propagation)를 수행한다.

로컬 배치 크기(Local Batch Size)와 전역 배치 크기(Global Batch Size) 사이의 관계는 분산 데이터 병렬성(Distributed Data Parallelism)의 기본 요소이다. 각 작업자가 동일한 수의 샘플을 처리하는 경우 전역 배치 크기는 로컬 배치 크기에 참여 작업자 수(Number of Participating Workers)를 곱한 값과 같다. 기울기 누적(Gradient Accumulation)은 조정된 최적화 갱신(Optimization Update)을 수행하기 전에 여러 로컬 반복(Local Iteration)에서 계산된 기울기를 결합함으로써 유효 전역 배치 크기(Effective Global Batch Size)를 추가로 증가시킬 수 있다.

기울기 집계(Gradient Aggregation)는 독립적으로 계산된 기울기가 공통의 최적화 방향(Optimization Direction)에 기여하도록 보장한다. 동기식 데이터 병렬 학습(Synchronous Data Parallel Training)에서는 일반적으로 모델 파라미터를 갱신하기 전에 참여 장치의 로컬 기울기를 합산하거나 평균화한다. 기울기 가중치 부여(Gradient Weighting)와 손실 정규화(Loss Normalization)가 올바르게 구현되면 이러한 절차는 단일 연산 장치에서 동일한 전역 배치(Equivalent Global Batch)를 사용하여 학습하는 수학적 동작에 근접한다.

AllReduce는 분산 기울기 집계(Distributed Gradient Aggregation)를 위해 널리 채택되는 집단 통신 연산(Collective Communication Operation)이다. 여러 작업자의 기울기 텐서(Gradient Tensor)를 결합하고 집계된 결과(Aggregated Result)를 모든 참여 장치에 다시 분배한다. 링 AllReduce(Ring AllReduce), 트리 기반 AllReduce(Tree-Based AllReduce), 계층적 집단 통신 알고리즘(Hierarchical Collective Algorithm)은 네트워크 토폴로지(Network Topology), 메시지 크기(Message Size), 가속기 수(Accelerator Count), 가용 통신 대역폭(Available Communication Bandwidth)에 따라 서로 다른 통신 특성을 제공한다.

통신 오버헤드(Communication Overhead)는 대규모 데이터 병렬 학습(Data Parallel Training at Scale)의 주요 제한 요소이다. 연산 장치를 추가하면 이론적인 처리 용량(Theoretical Processing Capacity)이 증가하지만, 기울기 동기화(Gradient Synchronization)는 추가적인 통신 요구사항(Communication Requirement)을 발생시킨다. 작업자 수가 증가함에 따라 네트워크 혼잡(Network Congestion), 동기화 지연(Synchronization Latency), 대역폭 제한(Bandwidth Limitation)은 병렬 효율성(Parallel Efficiency)을 감소시킬 수 있다. 기울기 통신(Gradient Communication)과 역방향 연산(Backward Computation)을 중첩하여 실행하면 이러한 성능 손실(Performance Loss)을 완화할 수 있다.

효율적인 데이터 분배(Efficient Data Distribution)는 가속기 활용률(Accelerator Utilization)을 유지하는 데에도 중요하다. 분산 데이터 로더(Distributed Data Loader)는 학습 데이터셋을 개별 부분집합으로 분할하고 작업자 간의 샘플 선택(Sample Selection)을 조정한다. 적절한 데이터 셔플링(Data Shuffling), 전처리(Preprocessing), 캐싱(Caching), 비동기 데이터 로딩(Asynchronous Data Loading)은 불필요한 데이터 중복(Data Duplication)을 방지하고 입력 파이프라인 병목현상(Input Pipeline Bottleneck)을 감소시킨다. 일관된 샘플링 전략(Sampling Strategy)은 학습 과정 전반에서 대표성 있는 데이터 분포(Representative Data Distribution)를 유지하는 데에도 기여한다.

동기식 데이터 병렬 학습(Synchronous Data Parallel Training)은 조정된 파라미터 갱신(Coordinated Parameter Update)을 실행하기 전에 참여 작업자가 각자의 로컬 연산(Local Computation)을 완료하도록 요구한다. 이러한 접근 방식은 일관된 모델 상태(Consistent Model State)와 예측 가능한 최적화 거동(Predictable Optimization Behavior)을 제공한다. 그러나 연산 성능(Computational Performance), 데이터 처리 시간(Data Processing Time), 네트워크 상태(Network Condition)의 차이는 지연 작업자 효과(Straggler Effect)를 발생시킬 수 있으며, 이로 인해 상대적으로 느린 작업자가 전체 분산 학습 시스템의 진행을 지연시킬 수 있다.

비동기식 데이터 병렬 학습(Asynchronous Data Parallel Training)은 작업자가 독립적으로 기울기를 계산하고 갱신 정보를 제출할 수 있도록 하여 동기화 장벽(Synchronization Barrier)을 감소시킨다. 이러한 접근 방식은 이기종 컴퓨팅 환경(Heterogeneous Computing Environment)에서 자원 활용률(Resource Utilization)을 향상시킬 수 있지만, 작업자가 이전 시점의 모델 파라미터(Outdated Model Parameter)를 사용하여 기울기를 계산할 가능성이 있다. 기울기 지연(Gradient Staleness)이라고 알려진 이러한 현상은 수렴 안정성(Convergence Stability)에 부정적인 영향을 미칠 수 있으므로 신중하게 설계된 분산 최적화 메커니즘(Distributed Optimization Mechanism)이 필요하다.

대규모 배치 학습(Large-Batch Training)은 작업자 수의 증가가 기울기 분산(Gradient Variance)과 학습 동역학(Learning Dynamics)을 변화시킬 수 있기 때문에 추가적인 최적화 문제(Optimization Challenge)를 발생시킨다. 학습률 스케일링(Learning Rate Scaling), 워밍업 스케줄(Warmup Schedule), 기울기 클리핑(Gradient Clipping), 적응형 최적화 기술(Adaptive Optimization Technique)은 이러한 영향을 관리하는 데 도움을 준다. 그러나 전역 배치 크기의 증가가 반드시 수렴 속도(Convergence Speed), 일반화 성능(Generalization Performance), 최종 모델 정확도(Final Model Accuracy)의 비례적인 향상을 보장하는 것은 아니다.

기존의 데이터 병렬 학습은 개별 가속기에 모델 파라미터, 기울기, 최적화기 상태(Optimizer State)를 복제하기 때문에 메모리 사용량(Memory Consumption)이 중요한 제약사항으로 남는다. 완전 샤딩 데이터 병렬성(Fully Sharded Data Parallel, FSDP)과 제로 중복 최적화기(Zero Redundancy Optimizer, ZeRO) 기술은 학습 상태(Training State)를 여러 작업자에 분할함으로써 이러한 한계를 해결한다. 이러한 접근 방식은 중복 메모리 할당(Redundant Memory Allocation)을 감소시키는 동시에 추가적인 통신 및 파라미터 재구성(Parameter Reconstruction) 요구사항을 발생시킨다.

현대적인 데이터 병렬 학습 프레임워크(Data Parallel Training Framework)는 분산 실행(Distributed Execution)의 다양한 측면을 자동화한다. PyTorch 분산 데이터 병렬(PyTorch Distributed Data Parallel, DDP), TensorFlow 분산 전략(TensorFlow Distribution Strategy), DeepSpeed, JAX 기반 분산 실행(JAX-Based Distributed Execution)은 프로세스 조정(Process Coordination), 기울기 동기화(Gradient Synchronization), 장치 할당(Device Assignment), 집단 통신(Collective Communication)을 위한 메커니즘을 제공한다. NCCL과 같은 통신 라이브러리(Communication Library)는 지원되는 가속기 아키텍처(Accelerator Architecture)와 네트워크 구성(Network Configuration) 전반에서 데이터 교환을 추가로 최적화한다.

성능 평가(Performance Evaluation)는 학습 처리량(Training Throughput), 가속기 활용률(Accelerator Utilization), 통신 오버헤드(Communication Overhead), 확장 효율성(Scaling Efficiency), 수렴까지의 시간(Time to Convergence)을 측정하는 것을 요구한다. 초당 처리 샘플 수(Samples per Second) 또는 초당 처리 토큰 수(Tokens per Second)는 유용한 처리량 지표(Throughput Metric)를 제공하며, 단일 장치 기준 성능(Single-Device Baseline)과의 비교를 통해 병렬 효율성을 확인할 수 있다. 의미 있는 성능 평가는 모델 품질(Model Quality), 에너지 소비량(Energy Consumption), 인프라 비용(Infrastructure Cost), 전체 학습 소요 시간(Total Training Duration)도 함께 고려해야 한다.

데이터 병렬 학습이 여러 서버 또는 대규모 가속기 클러스터(Large-Scale Accelerator Cluster)로 확장됨에 따라 운영 신뢰성(Operational Reliability)은 점점 더 중요해진다. 분산 체크포인팅(Distributed Checkpointing)은 모델 파라미터, 최적화기 상태, 학습 진행 상태(Training Progress)를 보존하여 중단된 작업부하(Interrupted Workload)를 재개할 수 있도록 한다. 자동화된 장애 감지(Automated Failure Detection), 프로세스 복구(Process Recovery), 일관된 난수 생성(Consistent Random Number Generation), 조정된 데이터셋 상태 관리(Coordinated Dataset State Management)는 재현 가능하고 복원력 있는 분산 학습(Reproducible and Resilient Distributed Training)을 구현하는 데 기여한다.

데이터 병렬 학습(Data Parallel Training)은 기존의 컴퓨터 비전 모델(Computer Vision Model)부터 대규모 언어 모델(Large Language Model, LLM)과 멀티모달 기반 모델(Multimodal Foundation Model)에 이르기까지 확장 가능한 인공지능 개발(Scalable AI Development)을 위한 핵심 기반을 제공한다. 개별 모델 복제본이 가속기의 메모리 용량(Memory Capacity)을 초과하는 경우 데이터 병렬성(Data Parallelism)은 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 파라미터 샤딩(Parameter Sharding)과 결합될 수 있다. 효과적인 구현을 위해서는 연산 용량(Computational Capacity), 통신 효율성(Communication Efficiency), 메모리 활용률(Memory Utilization), 최적화 안정성(Optimization Stability) 사이의 균형을 확보해야 한다.

## 06.02 Model Parallel Training

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

모델 병렬 학습(Model Parallel Training)은 신경망(Neural Network)을 여러 연산 장치(Computational Device)에 분할하여 개별 가속기(Accelerator)의 메모리 및 연산 한계를 초과하는 모델을 학습할 수 있도록 하는 분산 학습 방법론(Distributed Learning Methodology)이다. 전체 모델을 참여 장치에 복제하는 기존의 데이터 병렬 학습(Data Parallel Training)과 달리, 모델 병렬 학습은 파라미터(Parameter), 연산 작업(Computational Operation), 중간 표현(Intermediate Representation)을 상호 연결된 자원에 분산한다.

모델 병렬 학습(Model Parallel Training)의 주요 필요성은 현대 인공지능 모델(Artificial Intelligence Model)의 크기와 복잡성이 증가하는 데서 비롯된다. 수십억 또는 수조 개의 파라미터를 포함하는 신경망은 파라미터 저장(Parameter Storage), 기울기 계산(Gradient Computation), 최적화기 상태(Optimizer State), 중간 활성화 값(Intermediate Activation)을 위해 상당한 메모리를 요구한다. 모델 병렬성(Model Parallelism)은 이러한 요구사항을 여러 가속기에 분산하여 학습에 활용할 수 있는 유효 연산 용량(Effective Computational Capacity)과 메모리 용량(Memory Capacity)을 확장한다.

모델 병렬 학습의 기본 원리는 신경망을 서로 다른 장치에서 실행할 수 있는 연산 분할 영역(Computational Partition)으로 분해하는 것이다. 각 참여 가속기는 전체 연산 그래프(Computational Graph)에서 지정된 부분을 담당한다. 중간 결과(Intermediate Result)는 연산 의존성(Computational Dependency)에 따라 장치 간에 교환되어야 하며, 이를 통해 분산 순전파(Distributed Forward Propagation)와 역전파(Backward Propagation)가 수학적 일관성(Mathematical Consistency)을 유지하도록 보장한다.

모델 분할(Model Partitioning)은 서로 다른 수준의 연산 세분성(Computational Granularity)에서 이루어질 수 있다. 계층 단위 분할(Layer-Wise Partitioning)은 완전한 신경망 계층(Neural Network Layer)을 개별 장치에 할당하는 반면, 계층 내부 분할(Intra-Layer Partitioning)은 개별 계층 내부의 수학적 연산(Mathematical Operation)을 분할한다. 분할 세분성(Partitioning Granularity)의 선택은 모델 아키텍처(Model Architecture), 가속기 메모리 용량(Accelerator Memory Capacity), 통신 대역폭(Communication Bandwidth), 연산 특성(Computational Characteristic), 예상 학습 작업부하 분포(Training Workload Distribution)에 따라 결정된다.

텐서 병렬성(Tensor Parallelism)은 계층 내부 모델 병렬성(Intra-Layer Model Parallelism)의 중요한 형태이다. 대규모 가중치 행렬(Large Weight Matrix)과 관련 텐서 연산(Tensor Operation)을 여러 가속기에 분할하여 개별 수학적 연산을 협력적으로 실행할 수 있도록 한다. 행렬 곱셈(Matrix Multiplication), 어텐션 메커니즘(Attention Mechanism), 순방향 신경망 연산(Feedforward Neural Network Computation)은 해당 연산의 차원(Dimension)이 개별 장치의 실질적인 처리 용량을 초과할 때 텐서 분할(Tensor Partitioning)을 통해 이점을 얻을 수 있다.

파이프라인 병렬성(Pipeline Parallelism)은 순차적으로 구성된 신경망 계층 그룹(Neural Network Layer Group)을 여러 연산 단계(Computational Stage)에 분산한다. 각 단계는 할당된 모델 부분을 실행하고 순전파(Forward Propagation) 과정에서 중간 활성화 값(Intermediate Activation)을 다음 단계로 전달한다. 역전파(Backward Propagation) 과정에서는 기울기 정보(Gradient Information)가 반대 방향으로 전달된다. 학습 배치(Training Batch)를 마이크로배치(Microbatch)로 분할하면 중첩 실행(Overlapping Execution)이 가능해지고 가속기 활용률(Accelerator Utilization)이 향상된다.

전문가 병렬성(Expert Parallelism)은 또 다른 모델 분할 전략(Model Partitioning Strategy)을 제공하며, 특히 전문가 혼합 아키텍처(Mixture of Experts Architecture, MoE)에서 중요하다. 서로 다른 전문가 네트워크(Expert Network)는 개별 연산 장치에 할당되며, 라우팅 메커니즘(Routing Mechanism)은 개별 입력 토큰(Input Token)을 처리할 전문가를 결정한다. 이러한 접근 방식은 모든 입력 토큰과 관련된 연산 요구사항(Computational Requirement)을 비례적으로 증가시키지 않으면서 전체 모델 파라미터 용량(Model Parameter Capacity)을 크게 확장할 수 있도록 한다.

통신 관리(Communication Management)는 연산 의존성(Computational Dependency)으로 인해 장치 간 정보 교환이 빈번하게 요구되기 때문에 모델 병렬 학습의 핵심 과제이다. 개별 학습 반복(Training Iteration) 과정에서 활성화 값(Activation), 기울기(Gradient), 부분 행렬 곱셈 결과(Partial Matrix Multiplication Result), 라우팅 정보(Routing Information)를 전송해야 할 수 있다. 과도한 통신 지연(Communication Latency) 또는 불충분한 대역폭(Bandwidth)은 분산 실행(Distributed Execution)을 통해 얻을 수 있는 성능상의 이점을 크게 감소시킬 수 있다.

고속 인터커넥트 기술(High-Speed Interconnect Technology)은 효율적인 모델 병렬 학습을 위한 핵심 인프라(Infrastructure)를 제공한다. NVLink와 NVSwitch는 호환되는 가속기 간의 고대역폭 통신(High-Bandwidth Communication)을 지원하며, InfiniBand와 RDMA 지원 이더넷(RDMA-enabled Ethernet)은 컴퓨팅 노드(Computing Node) 간의 통신을 지원한다. 모델 분할 영역(Model Partition)을 효과적으로 배치하기 위해서는 물리적 네트워크 토폴로지(Physical Network Topology), 통신 거리(Communication Distance), 가용 대역폭(Available Bandwidth), 집단 통신 기능(Collective Communication Capability)을 고려해야 한다.

메모리 최적화(Memory Optimization)는 개별 가속기에 상주해야 하는 정보의 양을 감소시킴으로써 모델 병렬성을 보완한다. 혼합 정밀도 학습(Mixed-Precision Training)은 수치 데이터 저장 요구사항(Numerical Storage Requirement)을 감소시키며, 활성화 체크포인팅(Activation Checkpointing)은 추가적인 연산을 수행하는 대신 활성화 값에 필요한 메모리(Activation Memory)를 감소시킨다. 파라미터 샤딩(Parameter Sharding)과 최적화기 상태 분할(Optimizer State Partitioning)은 학습 관련 메모리 사용량(Training-Related Memory Consumption)을 참여 연산 자원 전반에 추가로 분산한다.

부하 균형(Load Balancing)은 분산 모델 실행(Distributed Model Execution) 전반에서 연산 자원이 얼마나 효과적으로 활용되는지를 결정한다. 불균등한 분할(Uneven Partitioning)은 일부 가속기에 과부하(Overload)를 발생시키는 반면 다른 가속기의 활용률을 낮출 수 있다. 따라서 분할 전략(Partitioning Strategy)은 각 장치에 할당된 신경망 계층의 수에만 의존해서는 안 되며, 연산 복잡성(Computational Complexity), 활성화 값의 크기(Activation Size), 파라미터 분포(Parameter Distribution), 통신 요구사항(Communication Requirement)을 종합적으로 고려해야 한다.

분산 최적화(Distributed Optimization)는 학습 과정에서 모델 분할 영역 사이의 수학적 관계(Mathematical Relationship)를 유지해야 한다. 역전파를 통해 생성된 기울기 정보는 해당 파라미터를 담당하는 장치(Parameter Owner)에 전달되어야 하며, 최적화기 갱신(Optimizer Update)은 전체 학습 목적(Learning Objective)과 일관성을 유지해야 한다. 수치 정밀도(Numerical Precision), 기울기 누적(Gradient Accumulation), 동기화 순서(Synchronization Ordering), 집단 통신 연산(Collective Communication Operation)은 학습 안정성(Training Stability)과 재현성(Reproducibility)에 영향을 미친다.

현대적인 대규모 학습 시스템(Large-Scale Training System)은 다차원 확장성(Multidimensional Scalability)을 확보하기 위해 모델 병렬성(Model Parallelism)과 데이터 병렬성(Data Parallelism)을 빈번하게 결합한다. 여러 분산 모델 복제본(Distributed Model Replica)은 서로 다른 학습 샘플(Training Sample)을 처리할 수 있으며, 각 복제본은 내부적으로 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 전문가 병렬성(Expert Parallelism)을 적용할 수 있다. 이러한 하이브리드 아키텍처(Hybrid Architecture)는 모델 용량(Model Capacity)과 데이터 처리량(Data Processing Throughput)을 모두 확장하는 동시에 추가적인 조정 요구사항(Coordination Requirement)을 발생시킨다.

Megatron-LM, DeepSpeed, PyTorch Distributed, JAX와 같은 소프트웨어 프레임워크(Software Framework)는 분산 모델 실행(Distributed Model Execution)을 구현하기 위한 메커니즘을 제공한다. 이러한 프레임워크는 텐서 분할(Tensor Partitioning), 파이프라인 스케줄링(Pipeline Scheduling), 메모리 최적화(Memory Optimization), 집단 통신(Collective Communication)의 다양한 조합을 지원한다. 자동화된 분할(Automated Partitioning)과 토폴로지 인식 자원 할당(Topology-Aware Resource Allocation)은 연산 효율성(Computational Efficiency)을 향상시키면서 구현 복잡성(Implementation Complexity)을 감소시킬 수 있다.

모델 병렬 학습의 성능 평가(Performance Evaluation)는 연산 처리량(Computational Throughput), 가속기 메모리 활용률(Accelerator Memory Utilization), 통신 오버헤드(Communication Overhead), 동기화 지연(Synchronization Delay)을 고려해야 한다. 초당 처리 토큰 수(Tokens per Second), 모델 FLOPs 활용률(Model FLOPs Utilization, MFU), 파이프라인 유휴 시간(Pipeline Idle Time), 확장 효율성(Scaling Efficiency)과 같은 지표는 시스템 동작 특성(System Behavior)을 이해하는 데 도움을 준다. 효과적인 성능 평가는 수렴 품질(Convergence Quality), 에너지 소비량(Energy Consumption), 전체 학습 비용(Total Training Cost)도 함께 고려해야 한다.

모델 분할 영역이 대규모 가속기 클러스터(Large-Scale Accelerator Cluster) 전반으로 확장됨에 따라 운영 신뢰성(Operational Reliability)은 점점 더 중요해진다. 하나의 연산 장치에 발생한 장애(Failure)는 상호 의존적인 여러 분할 영역(Dependent Partition)의 실행을 중단시킬 수 있다. 분산 체크포인팅(Distributed Checkpointing), 조정된 복구(Coordinated Recovery), 통신 타임아웃 관리(Communication Timeout Management), 지속적인 인프라 모니터링(Continuous Infrastructure Monitoring)은 학습 진행 상태(Training Progress)를 보존하고 하드웨어, 네트워크 및 소프트웨어 장애에 대한 복원력(Resilience)을 향상시키는 데 기여한다.

궁극적으로 모델 병렬 학습(Model Parallel Training)은 개별 연산 장치의 처리 능력을 초과하는 인공지능 모델을 개발하기 위한 핵심 기반을 확립한다. 모델 병렬 학습의 효과는 신경망 아키텍처(Neural Network Architecture), 연산 분할(Computational Partitioning), 메모리 관리(Memory Management), 통신 인프라(Communication Infrastructure), 분산 최적화(Distributed Optimization)의 통합적이고 조정된 설계(Coordinated Design)에 따라 결정된다. 이러한 원리는 점차 고도화되는 기반 모델(Foundation Model)을 현실적인 기술적 제약(Technological Constraint)과 경제적 제약(Economic Constraint) 내에서 학습할 수 있도록 한다.

## 06.03 Pipeline Parallelism

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

파이프라인 병렬성(Pipeline Parallelism)은 신경망(Neural Network)을 순차적인 연산 단계(Computational Stage)로 분할하고 각 단계를 별도의 가속기(Accelerator)에 할당하는 분산 학습 방법론(Distributed Training Methodology)이다. 단일 장치에서 전체 모델을 실행하는 대신, 파이프라인 병렬성은 여러 장치가 연산 그래프(Computational Graph)의 서로 다른 부분을 협력적으로 처리할 수 있도록 한다. 이러한 접근 방식은 자원 활용률(Resource Utilization)을 향상시키면서 모델 용량(Model Capacity)을 확장한다.

파이프라인 병렬성(Pipeline Parallelism)의 기본 원리는 신경망 계층(Neural Network Layer) 사이의 순차적 의존성(Sequential Dependency)에서 비롯된다. 순전파(Forward Propagation) 과정에서 각 연산 단계는 입력 활성화 값(Input Activation)을 수신하고 할당된 연산을 수행한 후, 결과 활성화 값(Output Activation)을 다음 단계로 전달한다. 역전파(Backward Propagation) 과정에서는 기울기 정보(Gradient Information)가 반대 방향으로 이동하여 분산 모델(Distributed Model) 전반에서 파라미터 최적화(Parameter Optimization)가 이루어지도록 한다.

기존의 순차 실행 전략(Sequential Execution Strategy)은 각 단계가 이전 연산의 완료를 기다려야 하기 때문에 상당한 가속기 유휴 시간(Accelerator Idle Time)을 발생시킬 수 있다. 파이프라인 병렬성은 학습 배치(Training Batch)를 마이크로배치(Microbatch)라고 불리는 더 작은 단위로 분할함으로써 이러한 한계를 해결한다. 여러 마이크로배치는 서로 다른 연산 단계를 동시에 통과하며, 이를 통해 연산 의존성(Computational Dependency)을 유지하면서 가속기가 중첩 연산(Overlapping Operation)을 수행할 수 있도록 한다.

파이프라인 분할(Pipeline Partitioning)은 신경망 계층이 참여 연산 장치(Computational Device) 전반에 어떻게 분산되는지를 결정한다. 각 파이프라인 단계(Pipeline Stage)는 여러 트랜스포머 블록(Transformer Block), 어텐션 계층(Attention Layer), 순방향 신경망(Feedforward Network) 또는 기타 아키텍처 구성 요소(Architectural Component)를 포함할 수 있다. 효과적인 분할을 위해서는 단순히 동일한 수의 계층을 할당하는 것이 아니라 연산 복잡성(Computational Complexity), 파라미터 크기(Parameter Size), 활성화 메모리(Activation Memory), 통신 요구사항(Communication Requirement)을 고려해야 한다.

마이크로배치 스케줄링(Microbatch Scheduling)은 파이프라인 효율성(Pipeline Efficiency)을 결정하는 데 핵심적인 역할을 수행한다. 마이크로배치 수를 증가시키면 연산 중첩(Computational Overlap)을 향상시키고 가속기 유휴 시간을 감소시킬 수 있지만, 지나치게 작은 마이크로배치는 커널 효율성(Kernel Efficiency)을 저하시키고 통신 오버헤드(Communication Overhead)를 증가시킬 수 있다. 최적의 마이크로배치 구성(Microbatch Configuration)은 모델 아키텍처(Model Architecture), 하드웨어 특성(Hardware Characteristic), 가용 메모리(Available Memory), 전역 배치 크기(Global Batch Size)에 따라 결정된다.

파이프라인 버블(Pipeline Bubble)은 필요한 입력 데이터 또는 기울기를 사용할 수 없어 연산 단계가 유휴 상태(Idle State)로 유지되는 시간 구간을 의미한다. 이러한 버블은 일반적으로 파이프라인 초기화(Pipeline Initialization), 파이프라인 종료(Pipeline Completion), 순방향 연산(Forward Computation)과 역방향 연산(Backward Computation) 사이의 동기화(Synchronization) 과정에서 발생한다. 파이프라인 버블 오버헤드(Pipeline Bubble Overhead)를 감소시키는 것은 높은 가속기 활용률(Accelerator Utilization)을 달성하는 데 필수적이며, 특히 다수의 파이프라인 단계에 걸쳐 모델을 학습하는 경우 더욱 중요하다.

GPipe는 역전파(Backward Propagation)가 시작되기 전에 여러 마이크로배치가 순전파(Forward Propagation)를 완료하는 파이프라인 스케줄링 접근 방식(Pipeline Scheduling Approach)을 도입하였다. 개별 마이크로배치에서 생성된 기울기는 조정된 파라미터 갱신(Coordinated Parameter Update)이 수행되기 전에 누적된다. 이러한 접근 방식은 동기식 최적화의 의미 체계(Synchronous Optimization Semantics)를 유지하지만, 여러 마이크로배치의 중간 활성화 값(Intermediate Activation)을 저장해야 하므로 상당한 메모리 요구사항(Memory Requirement)이 발생할 수 있다.

일반적으로 1F1B라고 불리는 단일 순방향·단일 역방향 스케줄링 전략(One-Forward-One-Backward Scheduling Strategy)은 초기 파이프라인 워밍업(Pipeline Warmup) 이후 순방향 연산과 역방향 연산을 교대로 수행한다. 이러한 스케줄링 접근 방식은 가속기 메모리(Accelerator Memory)에 동시에 유지되어야 하는 중간 활성화 값의 수를 감소시킨다. 결과적으로 연산 중첩(Computational Overlap), 메모리 사용량(Memory Consumption), 파이프라인 실행 효율성(Pipeline Execution Efficiency) 사이에서 효과적인 균형을 제공한다.

인터리브드 파이프라인 병렬성(Interleaved Pipeline Parallelism)은 서로 연속되지 않는 여러 신경망 계층 그룹(Neural Network Layer Group)을 각각의 물리적 가속기(Physical Accelerator)에 할당함으로써 자원 활용률을 추가로 향상시킨다. 이러한 가상 파이프라인 단계(Virtual Pipeline Stage)는 더욱 유연한 스케줄링(Flexible Scheduling)을 가능하게 하며 파이프라인 버블 오버헤드를 감소시킬 수 있다. 그러나 인터리브드 실행(Interleaved Execution)은 추가적인 통신 연산(Communication Operation)과 스케줄링 복잡성(Scheduling Complexity)을 발생시키므로 이를 신중하게 관리해야 한다.

인접한 파이프라인 단계(Adjacent Pipeline Stage) 사이의 통신은 주로 순전파 과정에서 활성화 텐서(Activation Tensor)를 전송하고 역전파 과정에서 기울기 텐서(Gradient Tensor)를 전송하는 방식으로 이루어진다. 개별 계층 내부에서 집단 통신(Collective Communication)을 빈번하게 요구하는 텐서 병렬성(Tensor Parallelism)과 달리, 파이프라인 병렬성은 일반적으로 점대점 통신(Point-to-Point Communication)에 의존한다. 따라서 파이프라인 병렬성의 효율성은 활성화 값의 크기(Activation Size)와 인터커넥트 성능(Interconnect Performance)에 크게 좌우된다.

NVLink, NVSwitch, InfiniBand 및 RDMA 지원 이더넷(RDMA-enabled Ethernet)과 같은 고속 통신 기술(High-Speed Communication Technology)은 효율적인 파이프라인 실행(Pipeline Execution)을 위한 핵심 인프라(Infrastructure)를 제공한다. 비동기 데이터 전송(Asynchronous Data Transfer)과 조정된 실행 스트림(Coordinated Execution Stream)을 통해 통신과 연산을 중첩하여 수행할 수 있다. 토폴로지 인식 단계 배치(Topology-Aware Stage Placement)는 빈번하게 통신하는 단계들을 적절하게 연결된 장치에 할당함으로써 통신 병목현상(Communication Bottleneck)을 추가로 감소시킨다.

메모리 관리(Memory Management)는 각 파이프라인 단계가 할당된 파라미터(Parameter), 최적화기 상태(Optimizer State), 기울기(Gradient), 중간 활성화 값(Intermediate Activation)을 저장해야 하기 때문에 또 다른 중요한 고려사항이다. 활성화 체크포인팅(Activation Checkpointing)은 역전파 과정에서 선택된 중간 결과(Intermediate Result)를 재계산함으로써 메모리 사용량을 감소시킨다. 혼합 정밀도 학습(Mixed-Precision Training)과 분산 최적화기 상태 관리(Distributed Optimizer State Management)는 파이프라인 기반 시스템(Pipeline-Based System)의 실질적인 모델 용량을 추가로 확장한다.

부하 균형(Load Balancing)은 가장 느린 파이프라인 단계가 전체 분산 학습 시스템(Distributed Training System)의 처리량(Throughput)을 제한할 수 있기 때문에 필수적이다. 연산 복잡성(Computational Complexity), 시퀀스 길이(Sequence Length), 어텐션 연산(Attention Operation), 하드웨어 성능(Hardware Performance)의 차이는 불균등한 실행 시간(Uneven Execution Time)을 발생시킬 수 있다. 개별 단계의 프로파일링(Profiling)과 분할 경계(Partition Boundary)의 조정은 균형 잡힌 연산 작업부하(Balanced Computational Workload)를 구성하고 불필요한 동기화 지연(Synchronization Delay)을 감소시키는 데 도움을 준다.

파이프라인 병렬성(Pipeline Parallelism)은 대규모 인공지능 학습(Large-Scale AI Training)에서 데이터 병렬성(Data Parallelism) 및 텐서 병렬성(Tensor Parallelism)과 빈번하게 결합된다. 텐서 병렬성은 개별 계층 내부의 연산을 분산하고, 파이프라인 병렬성은 순차적인 계층 그룹(Sequential Layer Group)을 분산하며, 데이터 병렬성은 여러 분산 모델 복제본(Distributed Model Replica)이 서로 다른 학습 샘플(Training Sample)을 처리할 수 있도록 한다. 이러한 하이브리드 접근 방식(Hybrid Approach)은 가속기 클러스터(Accelerator Cluster) 전반에서 다차원 확장성(Multidimensional Scalability)을 지원한다.

Megatron-LM, DeepSpeed, PyTorch와 같은 현대적인 분산 학습 프레임워크(Distributed Training Framework)는 파이프라인 분할(Pipeline Partitioning), 마이크로배치 스케줄링(Microbatch Scheduling), 통신 관리(Communication Management), 분산 기울기 누적(Distributed Gradient Accumulation)을 위한 메커니즘을 제공한다. 성능 평가(Performance Evaluation)는 일반적으로 파이프라인 버블 비율(Pipeline Bubble Ratio), 가속기 활용률(Accelerator Utilization), 메모리 사용량(Memory Consumption), 통신 지연(Communication Latency), 학습 처리량(Training Throughput), 목표 모델 품질 달성 시간(Time to Target Model Quality)을 고려한다.

궁극적으로 파이프라인 병렬성(Pipeline Parallelism)은 신경망 학습(Neural Network Training)이 개별 가속기의 연산 및 메모리 한계(Computational and Memory Limitation)를 넘어 확장될 수 있도록 한다. 파이프라인 병렬성의 효과는 조정된 모델 분할(Coordinated Model Partitioning), 마이크로배치 스케줄링(Microbatch Scheduling), 통신 인프라(Communication Infrastructure), 메모리 최적화(Memory Optimization), 작업부하 균형(Workload Balancing)에 따라 결정된다. 이러한 원리는 확장 가능하고(Scalable) 경제적으로 효율적인(Economically Efficient) 대규모 언어 모델 학습(Large-Scale Language Model Training)을 구현하기 위한 핵심 기반을 확립한다.

## 06.04 Gradient Synchronization

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

기울기 동기화(Gradient Synchronization)는 여러 연산 장치(Computational Device) 사이에서 기울기 정보(Gradient Information)를 조정하는 분산 신경망 학습(Distributed Neural Network Training)의 기본 메커니즘이다. 학습 작업부하(Training Workload)가 GPU, TPU 또는 기타 가속기(Accelerator)에 분산되면 개별 작업자(Worker)는 독립적으로 기울기를 계산할 수 있다. 동기화는 이러한 로컬 기울기(Local Gradient)를 결합하거나 해당 파라미터를 담당하는 장치(Parameter Owner)에 전달하여 분산 모델(Distributed Model) 전반에서 조정된 최적화(Coordinated Optimization)가 이루어지도록 보장한다.

기울기 동기화(Gradient Synchronization)의 수학적 기반(Mathematical Foundation)은 학습 샘플(Training Sample)에 대해 계산된 기울기의 가산적 특성(Additive Property)에서 비롯된다. 전역 학습 배치(Global Training Batch)가 여러 작업자에 분할되면 각 작업자는 할당된 데이터 부분집합(Data Subset)을 사용하여 기울기를 계산한다. 이러한 로컬 기울기를 적절하게 집계함으로써 분산 시스템(Distributed System)은 수치 정밀도(Numerical Precision)와 모델 동작 특성(Model Behavior)의 영향을 받는 범위 내에서 동일한 전역 배치(Equivalent Global Batch)의 기울기를 재현할 수 있다.

동기식 데이터 병렬 학습(Synchronous Data Parallel Training)에서 기울기 동기화는 일반적으로 로컬 역전파(Local Backward Propagation) 이후, 최적화기(Optimizer)가 모델 파라미터(Model Parameter)를 갱신하기 전에 수행된다. 각 작업자는 로컬에서 계산된 기울기를 집단 집계 연산(Collective Aggregation Operation)에 제공한다. 작업자가 동일한 수의 샘플을 처리하는 경우 기울기를 평균화하면 전역 평균 기울기(Global Mean Gradient)가 생성된다. 샘플 수가 서로 다른 경우에는 의도된 최적화 목적(Optimization Objective)을 유지하기 위해 적절한 가중치 부여(Weighting)가 필요하다.

AllReduce는 기울기 동기화를 위해 가장 널리 채택되는 집단 통신 연산(Collective Communication Operation) 중 하나이다. 참여 작업자의 기울기 텐서(Gradient Tensor)를 결합하고 집계된 결과(Aggregated Result)를 모든 참여 장치에 다시 분배한다. 파라미터 서버(Parameter Server)를 통한 중앙 집중형 집계(Centralized Aggregation)와 달리, AllReduce는 분산형 통신(Decentralized Communication)을 가능하게 하여 개별 컴퓨팅 노드(Computing Node)에 대한 의존성을 감소시키고 확장 가능한 분산 실행(Scalable Distributed Execution)을 지원한다.

링 AllReduce(Ring AllReduce)는 참여 연산 장치를 논리적 통신 링(Logical Communication Ring)으로 구성한다. 기울기 텐서는 더 작은 세그먼트(Segment)로 분할되며, 축소 분산(Reduce-Scatter)과 전체 수집(All-Gather) 단계를 통해 인접 장치(Neighboring Device) 사이에서 교환된다. 이러한 접근 방식은 가용 네트워크 링크(Available Network Link) 전반에 통신 작업부하(Communication Workload)를 분산하고 대규모 텐서(Large Tensor)에 대해 높은 대역폭 효율성(Bandwidth Efficiency)을 달성하지만, 참여 작업자 수가 증가함에 따라 통신 지연(Communication Latency)도 증가한다.

트리 기반 AllReduce(Tree-Based AllReduce)는 참여 장치 사이의 계층적 관계(Hierarchical Relationship)를 통해 통신을 구성한다. 기울기 정보는 연속적인 트리 계층(Tree Level)을 통해 집계되며, 이후 집계된 결과가 개별 작업자에게 다시 분배된다. 링 기반 접근 방식(Ring-Based Approach)과 비교하여 트리 기반 알고리즘(Tree-Based Algorithm)은 통신 라운드(Communication Round)의 수를 감소시킬 수 있으므로, 상대적으로 작은 메시지(Small Message)와 지연 시간에 민감한 동기화 연산(Latency-Sensitive Synchronization Operation)에 특히 효과적이다.

계층적 기울기 동기화(Hierarchical Gradient Synchronization)는 현대적인 가속기 클러스터(Accelerator Cluster)의 물리적 구성(Physical Organization)을 활용한다. 기울기는 먼저 고속 로컬 인터커넥트(High-Speed Local Interconnect)를 사용하여 개별 컴퓨팅 노드 내부의 가속기 사이에서 집계될 수 있다. 이후 통신을 통해 서로 다른 노드 사이의 결과를 조정한다. 이러한 전략은 상대적으로 느린 노드 간 네트워크(Inter-Node Network)의 부담을 감소시키고 이기종 대역폭 특성(Heterogeneous Bandwidth Characteristic)을 가진 인프라에서 통신 효율성(Communication Efficiency)을 향상시킨다.

신경망 크기(Neural Network Size)와 가속기 수(Accelerator Count)가 증가함에 따라 통신 오버헤드(Communication Overhead)는 점점 더 중요해진다. 대규모 기울기 텐서(Large Gradient Tensor)는 학습 과정 전반에서 반복적으로 전송되어야 하므로 상당한 네트워크 대역폭(Network Bandwidth)을 소비할 수 있다. 동기화 지연(Synchronization Latency), 네트워크 혼잡(Network Congestion), 통신 경합(Communication Contention)은 가속기 활용률(Accelerator Utilization)을 감소시킬 수 있다. 따라서 기울기 동기화 성능(Gradient Synchronization Performance)은 분산 학습 처리량(Distributed Training Throughput)과 전체 확장성(Overall Scalability)에 직접적인 영향을 미친다.

기울기 버킷화(Gradient Bucketing)는 여러 기울기 텐서를 더 큰 통신 버퍼(Communication Buffer)로 그룹화함으로써 통신 효율성을 향상시킨다. 모든 모델 파라미터에 대해 개별적인 통신 연산을 시작하는 대신, 분산 학습 프레임워크(Distributed Training Framework)는 기울기를 적절한 크기의 버킷(Bucket)으로 집계한다. 이러한 접근 방식은 통신 시작 오버헤드(Communication Initiation Overhead)를 감소시키고 대역폭 활용률(Bandwidth Utilization)을 향상시키며, 특히 모델이 상대적으로 작은 파라미터 텐서(Parameter Tensor)를 다수 포함하는 경우 효과적이다.

기울기 동기화와 역전파의 중첩 실행(Overlapping Gradient Synchronization with Backward Propagation)은 또 다른 중요한 최적화 메커니즘(Optimization Mechanism)을 제공한다. 역방향 연산(Backward Computation) 과정에서 기울기가 생성되면 나머지 기울기의 계산이 완료되기 전에 통신 연산을 시작할 수 있다. 이러한 중첩 실행(Overlapping Execution)은 연산으로 은폐되지 않은 통신 지연(Exposed Communication Latency)을 감소시키고, 이전에 생성된 기울기 정보가 분산 시스템 전반에서 교환되는 동안 가속기가 연산 작업을 지속할 수 있도록 한다.

기울기 누적(Gradient Accumulation)은 전역 집계 연산(Global Aggregation Operation)을 수행하기 전에 여러 로컬 마이크로배치(Local Microbatch)에서 계산된 기울기를 결합함으로써 동기화 빈도(Synchronization Frequency)를 감소시킨다. 이러한 기술은 모든 학습 샘플을 가속기 메모리(Accelerator Memory)에 동시에 저장하지 않고도 유효 전역 배치 크기(Effective Global Batch Size)를 증가시킨다. 그러나 누적된 기울기(Accumulated Gradient)는 적절하게 정규화(Normalization)되어야 하며, 배치 크기(Batch Size)의 변화에 따라 학습률(Learning Rate)과 최적화 스케줄(Optimization Schedule)을 조정해야 할 수 있다.

기울기 압축 기술(Gradient Compression Technique)은 동기화 과정에서 전송되는 정보의 양을 감소시킨다. 저정밀도 통신(Lower-Precision Communication), 기울기 양자화(Gradient Quantization), 희소화(Sparsification), 저랭크 근사(Low-Rank Approximation)는 대역폭 요구사항(Bandwidth Requirement)을 감소시킬 수 있다. 그러나 이러한 접근 방식은 수치적 오차(Numerical Error) 또는 정보 손실(Information Loss)을 발생시킬 수 있다. 오차 피드백(Error Feedback)과 신중하게 선택된 압축 전략(Compression Strategy)은 통신 효율성, 수렴 안정성(Convergence Stability), 최종 모델 품질(Final Model Quality) 사이의 균형을 유지하는 데 도움을 준다.

비동기식 기울기 동기화(Asynchronous Gradient Synchronization)는 모든 참여 작업자가 현재 연산을 완료할 때까지 기다리지 않고 개별 작업자가 기울기 갱신 정보(Gradient Update)를 제출할 수 있도록 한다. 이러한 접근 방식은 이기종 컴퓨팅 환경(Heterogeneous Computing Environment) 또는 신뢰성이 낮은 컴퓨팅 환경(Unreliable Computing Environment)에서 자원 활용률(Resource Utilization)을 향상시킬 수 있다. 그러나 이전 버전의 파라미터(Outdated Parameter Version)를 사용하여 기울기를 계산할 수 있으며, 이로 인해 발생하는 기울기 노후화(Gradient Staleness)는 수렴(Convergence)에 부정적인 영향을 미칠 수 있으므로 적절한 일관성 관리(Consistency Management)가 필요하다.

고속 인터커넥트 기술(High-Speed Interconnect Technology)과 최적화된 통신 라이브러리(Optimized Communication Library)는 효율적인 기울기 동기화를 위한 핵심 인프라(Infrastructure)를 제공한다. NVLink, NVSwitch, InfiniBand 및 RDMA 지원 이더넷(RDMA-enabled Ethernet)은 고대역폭 데이터 교환(High-Bandwidth Data Exchange)을 지원하며, NCCL과 기타 집단 통신 라이브러리(Collective Communication Library)는 동기화 알고리즘(Synchronization Algorithm)을 최적화한다. 성능 평가(Performance Evaluation)는 통신 지연(Communication Latency), 유효 대역폭(Effective Bandwidth), 동기화 오버헤드(Synchronization Overhead), 확장 효율성(Scaling Efficiency)을 측정해야 한다.

궁극적으로 기울기 동기화(Gradient Synchronization)는 독립적인 분산 연산(Distributed Computation)을 조정된 학습 과정(Coordinated Learning Process)으로 연결한다. 기울기 동기화의 효과는 수학적 정확성(Mathematical Correctness), 통신 알고리즘(Communication Algorithm), 네트워크 토폴로지(Network Topology), 수치 정밀도(Numerical Precision), 동기화 스케줄링(Synchronization Scheduling)에 따라 결정된다. 효율적인 기울기 동기화는 최적화 안정성(Optimization Stability)을 유지하고 가속기 활용률(Accelerator Utilization)을 극대화하며, 경제적으로 실현 가능한 대규모 인공지능 학습(Economically Practical Large-Scale AI Training)을 구현하는 데 필수적이다.

## 06.05 Large Scale LLM Training

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델 학습(Large-Scale Large Language Model Training)은 분산 인공지능 인프라(Distributed AI Infrastructure)에서 가장 높은 연산 요구사항을 가진 응용 분야 중 하나이다. 현대적인 언어 모델(Language Model)은 수십억 또는 수조 개의 파라미터(Parameter)를 포함하며, 방대한 데이터셋(Dataset), 상당한 가속기 메모리(Accelerator Memory), 장시간의 연산 실행(Computational Execution)을 요구한다. 이러한 모델의 학습은 하드웨어 자원(Hardware Resource), 분산 알고리즘(Distributed Algorithm), 고성능 통신 시스템(High-Performance Communication System)의 조정된 통합(Coordinated Integration)에 의존한다.

대규모 언어 모델 학습의 연산 요구사항(Computational Requirement)은 주로 모델 파라미터 수(Model Parameter Count), 학습 토큰 규모(Training Token Volume), 시퀀스 길이(Sequence Length), 아키텍처 복잡성(Architectural Complexity)에 의해 결정된다. 트랜스포머 기반 아키텍처(Transformer-Based Architecture)는 대규모 행렬 곱셈(Matrix Multiplication), 어텐션 연산(Attention Computation), 비선형 변환(Nonlinear Transformation)을 수행한다. 이러한 요구사항이 증가함에 따라 현실적인 시간 및 자원 제약(Time and Resource Constraint) 내에서 학습을 완료하기 위해 분산 실행(Distributed Execution)이 필수적이 된다.

대규모 학습 인프라(Large-Scale Training Infrastructure)는 일반적으로 GPU, TPU 또는 특수 인공지능 가속기(Specialized AI Accelerator)가 장착된 상호 연결된 컴퓨팅 노드(Interconnected Computing Node)로 구성된다. 각 노드는 연산 용량(Computational Capacity), 고대역폭 메모리(High-Bandwidth Memory), 통신 인터페이스(Communication Interface)를 제공한다. 고속 인터커넥트(High-Speed Interconnect), 분산 스토리지 시스템(Distributed Storage System), 자원 오케스트레이션 플랫폼(Resource Orchestration Platform)은 개별 컴퓨팅 노드를 조정된 학습 환경(Coordinated Training Environment)으로 전환한다.

데이터 병렬성(Data Parallelism)은 서로 다른 학습 토큰 부분집합(Training Token Subset)을 여러 모델 복제본(Model Replica)에 분산함으로써 학습 처리량(Training Throughput)을 증가시킨다. 각 복제본은 독립적으로 기울기(Gradient)를 계산한 후 조정된 기울기 집계(Coordinated Gradient Aggregation)에 참여한다. 데이터 병렬성은 방대한 데이터셋을 처리하기 위한 효과적인 메커니즘을 제공하지만, 개별 모델이 가용 가속기의 메모리 용량(Memory Capacity)을 초과하는 경우 기존의 모델 복제 방식(Conventional Model Replication)은 현실적으로 적용하기 어려워진다.

텐서 병렬성(Tensor Parallelism)은 대규모 가중치 행렬(Large Weight Matrix)과 관련 수학적 연산(Mathematical Operation)을 여러 가속기에 분산함으로써 모델 용량의 한계(Model Capacity Limitation)를 해결한다. 트랜스포머 어텐션 계층(Transformer Attention Layer)과 순방향 신경망(Feedforward Network)은 협력적 실행(Collaborative Execution)이 가능하도록 분할될 수 있다. 텐서 병렬성은 개별 계층 내부에서 빈번한 통신을 요구하기 때문에 고대역폭·저지연 가속기 인터커넥트(High-Bandwidth, Low-Latency Accelerator Interconnect)를 통해 상당한 성능상의 이점을 얻을 수 있다.

파이프라인 병렬성(Pipeline Parallelism)은 순차적인 트랜스포머 계층 그룹(Sequential Transformer Layer Group)을 여러 연산 단계(Computational Stage)에 분산한다. 학습 배치(Training Batch)는 마이크로배치(Microbatch)로 분할되며, 조정된 실행 스케줄(Coordinated Execution Schedule)에 따라 각 단계를 통과한다. 효과적인 파이프라인 스케줄링(Pipeline Scheduling)은 가속기 유휴 시간(Accelerator Idle Time)을 감소시키고 메모리 사용량(Memory Consumption)의 균형을 유지하며, 완전한 모델 복제(Complete Model Replication) 없이 대규모 신경망이 여러 컴퓨팅 노드에 걸쳐 동작할 수 있도록 한다.

하이브리드 병렬성(Hybrid Parallelism)은 데이터 병렬성(Data Parallelism), 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 추가적인 분할 기술(Partitioning Technique)을 통합 학습 아키텍처(Unified Training Architecture) 내에서 결합한다. 각각의 병렬성 차원(Parallelism Dimension)은 서로 다른 연산, 메모리 또는 처리량의 한계를 해결한다. 적절한 병렬성 구성(Parallelism Configuration)을 선택하기 위해서는 모델 아키텍처(Model Architecture), 가속기 수(Accelerator Count), 물리적 네트워크 토폴로지(Physical Network Topology), 통신 오버헤드(Communication Overhead)를 신중하게 고려해야 한다.

전문가 혼합 아키텍처(Mixture of Experts Architecture, MoE)는 전문가 병렬성(Expert Parallelism)과 조건부 연산(Conditional Computation)을 통해 추가적인 확장성(Scalability)을 제공한다. 개별 입력 토큰(Input Token)은 모든 모델 파라미터를 활성화하는 대신 선택된 전문가 네트워크(Expert Network)로 전달된다. 이러한 접근 방식은 토큰당 연산량(Computation per Token)을 제어하면서 전체 파라미터 용량(Total Parameter Capacity)을 증가시킨다. 그러나 전문가 부하 균형(Expert Load Balancing), 토큰 라우팅(Token Routing), 전체 대 전체 통신(All-to-All Communication)은 추가적인 인프라 요구사항(Infrastructure Requirement)을 발생시킨다.

메모리 최적화(Memory Optimization)는 대규모 언어 모델 학습에서 모델 파라미터(Model Parameter), 기울기(Gradient), 최적화기 상태(Optimizer State), 중간 활성화 값(Intermediate Activation)을 저장해야 하기 때문에 필수적이다. 혼합 정밀도 학습(Mixed-Precision Training), 활성화 체크포인팅(Activation Checkpointing), 완전 샤딩 데이터 병렬성(Fully Sharded Data Parallel, FSDP), 제로 중복 최적화기(Zero Redundancy Optimizer, ZeRO) 기술은 메모리 요구사항(Memory Requirement)을 감소시킨다. 이러한 메커니즘은 더 큰 모델과 더 긴 학습 시퀀스(Training Sequence)가 가용 가속기 메모리 내에서 동작할 수 있도록 한다.

기울기 동기화(Gradient Synchronization)는 분산 모델 복제본(Distributed Model Replica)과 분할된 학습 상태(Partitioned Training State) 전반에서 최적화를 조정한다. AllReduce, ReduceScatter, AllGather와 같은 집단 통신 연산(Collective Communication Operation)은 효율적인 기울기 집계(Gradient Aggregation)와 파라미터 재구성(Parameter Reconstruction)을 지원한다. 통신 스케줄링(Communication Scheduling), 기울기 누적(Gradient Accumulation), 연산과 통신의 중첩 실행(Overlapping Computation with Communication)은 동기화 오버헤드(Synchronization Overhead)를 감소시키고 가속기 활용률(Accelerator Utilization)을 향상시키는 데 도움을 준다.

학습 데이터 인프라(Training Data Infrastructure)는 참여 가속기에 방대한 양의 고품질 토큰화 정보(High-Quality Tokenized Information)를 지속적으로 공급해야 한다. 데이터셋 준비(Dataset Preparation)는 데이터 필터링(Data Filtering), 중복 제거(Deduplication), 토큰화(Tokenization), 시퀀스 패킹(Sequence Packing), 데이터 혼합 관리(Data Mixture Management)를 포함한다. 분산 스토리지(Distributed Storage), 병렬 데이터 로딩(Parallel Data Loading), 캐싱(Caching), 비동기 전처리(Asynchronous Preprocessing)는 입력 파이프라인 병목현상(Input Pipeline Bottleneck)이 전체 연산 처리량(Computational Throughput)을 제한하는 것을 방지한다.

모델 크기(Model Size)와 전역 배치 크기(Global Batch Size)가 증가함에 따라 수치 안정성(Numerical Stability)과 최적화 관리(Optimization Management)는 점점 더 중요해진다. 학습률 스케줄(Learning Rate Schedule), 워밍업 기간(Warmup Period), 기울기 클리핑(Gradient Clipping), 적절한 초기화(Appropriate Initialization), 수치 정밀도 관리(Numerical Precision Management)는 안정적인 수렴(Stable Convergence)을 유지하는 데 도움을 준다. 학습 손실(Training Loss), 기울기 노름(Gradient Norm), 활성화 통계(Activation Statistics)에 대한 지속적인 모니터링(Continuous Monitoring)은 비정상적인 학습 거동(Abnormal Training Behavior)과 수치적 불안정성(Numerical Instability)을 조기에 감지할 수 있도록 한다.

결함 허용성(Fault Tolerance)은 수주 또는 수개월 동안 지속적으로 실행될 수 있는 대규모 학습 작업부하(Large-Scale Training Workload)의 기본 요구사항이다. 하드웨어 장애(Hardware Failure), 네트워크 중단(Network Interruption), 소프트웨어 예외(Software Exception)는 분산 실행을 중단시킬 수 있다. 분산 체크포인팅(Distributed Checkpointing)은 모델 파라미터, 최적화기 상태, 학습 진행 상태(Training Progress)를 보존하며, 자동화된 복구 메커니즘(Automated Recovery Mechanism)은 연산 손실(Computational Loss)을 감소시키고 중단된 작업부하(Interrupted Workload)를 재개할 수 있도록 한다.

성능 평가(Performance Evaluation)는 이론적인 가속기 성능(Theoretical Accelerator Capability)을 넘어 실제 학습 효율성(Actual Training Efficiency)을 측정해야 한다. 초당 처리 토큰 수(Tokens per Second), 모델 FLOPs 활용률(Model FLOPs Utilization, MFU), 통신 오버헤드(Communication Overhead), 메모리 활용률(Memory Utilization), 확장 효율성(Scaling Efficiency)은 중요한 운영 지표(Operational Indicator)를 제공한다. 에너지 소비량(Energy Consumption), 가속기 운영 시간(Accelerator Operating Hours), 인프라 지출(Infrastructure Expenditure), 목표 모델 품질 달성 시간(Time to Target Model Quality)은 학습의 전체적인 경제적 효과성(Economic Effectiveness)을 결정한다.

Megatron-LM, DeepSpeed, PyTorch Distributed, JAX와 같은 대규모 언어 모델 학습 프레임워크(Large-Scale Language Model Training Framework)는 분산 실행(Distributed Execution)과 자원 조정(Resource Coordination)을 위한 통합 메커니즘(Integrated Mechanism)을 제공한다. 이러한 프레임워크는 병렬성(Parallelism), 메모리 최적화(Memory Optimization), 집단 통신(Collective Communication), 체크포인트 관리(Checkpoint Management)의 다양한 조합을 지원한다. 효과적인 구현을 위해서는 체계적인 프로파일링(Systematic Profiling), 구성 최적화(Configuration Optimization), 지속적인 인프라 모니터링(Continuous Infrastructure Monitoring)이 필요하다.

궁극적으로 대규모 언어 모델 학습(Large-Scale LLM Training)은 신경망 개발(Neural Network Development)을 포괄적인 시스템 수준 엔지니어링 분야(System-Level Engineering Discipline)로 전환한다. 성공적인 실행은 연산 용량(Computational Capacity), 메모리 효율성(Memory Efficiency), 통신 성능(Communication Performance), 데이터 품질(Data Quality), 최적화 안정성(Optimization Stability), 운영 신뢰성(Operational Reliability), 경제적 제약(Economic Constraint) 사이의 균형을 확보하는 데 달려 있다. 이러한 원리는 점차 고도화되는 언어 모델과 미래의 초대규모 인공지능 인프라(Hyperscale AI Infrastructure)를 구현하기 위한 기술적 기반(Technological Foundation)을 확립한다.
