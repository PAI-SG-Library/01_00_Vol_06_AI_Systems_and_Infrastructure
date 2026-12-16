**Volume 06. AI Systems and Infrastructure**

# 08. Data Parallelism

## 08.00 Data Parallelism Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 병렬성(Data Parallelism)은 동일한 모델 복제본(Model Replica)을 유지하면서 입력 데이터를 여러 처리 장치에 분산하여 인공지능 학습(AI Training)을 가속하는 기본적인 분산 컴퓨팅(Distributed Computing) 전략이다. 서로 다른 신경망 계층(Neural Network Layer)을 개별 프로세서에 할당하는 대신, 각 프로세서가 서로 다른 데이터 샘플에 대해 동일한 모델을 독립적으로 실행하도록 함으로써 연산 처리량(Computational Throughput)을 증가시키고 학습 시간(Training Time)을 단축한다.

데이터 병렬성(Data Parallelism)의 기본 아키텍처(Architecture)는 동일한 신경망 매개변수(Neural Network Parameters)의 복제본을 유지하는 여러 연산 작업자(Computational Worker)로 구성된다. 이러한 작업자는 단일 서버 내부 또는 여러 컴퓨팅 노드(Computing Node)에 분산된 GPU, TPU 또는 특수 인공지능 가속기(AI Accelerator)에서 동작할 수 있다. 각 작업자는 할당된 학습 데이터세트(Training Dataset)의 일부를 사용하여 순전파(Forward Propagation), 손실 계산(Loss Calculation), 역전파(Backward Propagation)를 수행한다.

순전파(Forward Propagation) 과정에서 각 작업자는 현재 모델 매개변수(Model Parameters)를 사용하여 로컬 미니배치(Local Mini-batch)를 처리하고 예측 결과(Prediction)를 생성한다. 해당 손실 함수(Loss Function)는 예측 출력과 기대 출력 사이의 차이를 측정한다. 이후 역전파(Backward Propagation)는 개별 학습 샘플이 매개변수 최적화(Parameter Optimization)에 기여하는 정도를 나타내는 로컬 기울기(Local Gradient)를 계산한다. 분산된 모델 복제본 사이에서 일관된 학습을 유지하려면 이러한 기울기를 조정해야 한다.

기울기 집계(Gradient Aggregation)는 전통적인 데이터 병렬 학습(Data Parallel Training)의 핵심 메커니즘이다. 로컬 기울기 계산이 완료되면 작업자들은 분산 통신 인프라(Distributed Communication Infrastructure)를 통해 기울기 정보를 교환한다. 집계된 기울기는 여러 미니배치(Mini-batch)에서 획득한 통합 학습 정보를 나타낸다. 이후 각 작업자는 동일한 매개변수 갱신(Parameter Update)을 적용하여 연속적인 학습 반복(Training Iteration) 과정에서 분산 모델 복제본의 동기화(Synchronization)를 유지한다.

전역 배치 크기(Global Batch Size)는 데이터 병렬 작업자 수, 각 작업자에게 할당된 로컬 배치 크기(Local Batch Size), 기울기 누적 단계(Gradient Accumulation Step)의 수에 의해 결정된다. 예를 들어, 8개의 GPU가 각각 32개의 샘플을 처리하면 기울기 누적 없이 256개의 샘플로 구성된 전역 배치 크기가 형성된다. 따라서 작업자 수를 증가시키면 장치별 활성화 메모리(Activation Memory) 요구량을 비례적으로 증가시키지 않고도 더 큰 유효 배치(Effective Batch)와 높은 학습 처리량(Training Throughput)을 확보할 수 있다.

동기식 데이터 병렬성(Synchronous Data Parallelism)은 조정된 매개변수 갱신이 수행되기 전에 모든 참여 작업자가 로컬 연산을 완료하도록 요구한다. 이러한 접근 방식은 일관된 모델 상태(Model State)를 유지하며, 기울기가 올바르게 집계될 경우 기존 미니배치 학습(Mini-batch Training)과 유사한 최적화 동작을 제공한다. 그러나 연산 성능(Computational Performance), 네트워크 지연시간(Network Latency), 데이터 처리 속도(Data Processing Speed)의 차이는 동기화 지연(Synchronization Delay)을 발생시켜 전체 하드웨어 활용률(Hardware Utilization)을 감소시킬 수 있다.

비동기식 데이터 병렬성(Asynchronous Data Parallelism)은 모든 참여 작업자가 연산을 완료할 때까지 기다리지 않고 각 작업자가 기울기를 계산하고 매개변수 갱신 정보를 제출할 수 있도록 한다. 이러한 아키텍처는 이기종 분산 환경(Heterogeneous Distributed Environment)에서 자원 활용률(Resource Utilization)을 향상시킬 수 있다. 그러나 작업자가 오래된 모델 매개변수를 사용하여 기울기를 계산할 수 있으며, 이로 인해 발생하는 기울기 노후화(Gradient Staleness)는 최적화 안정성(Optimization Stability), 수렴 속도(Convergence Speed), 최종 모델 정확도(Model Accuracy)에 부정적인 영향을 미칠 수 있다.

분산 통신(Distributed Communication)은 모델 복제본 사이의 일관성(Consistency)을 유지하는 데 필수적이다. 올리듀스(AllReduce)와 같은 집단 통신 연산(Collective Communication Operation)은 여러 작업자가 중앙집중형 매개변수 서버(Centralized Parameter Server)에 전적으로 의존하지 않고 기울기를 집계할 수 있도록 한다. 링 기반(Ring-based), 트리 기반(Tree-based), 계층형(Hierarchical) 통신 알고리즘은 네트워크 토폴로지(Network Topology), 메시지 크기(Message Size), 가용 대역폭(Available Bandwidth), 참여 장치 수에 따라 서로 다른 방식으로 통신 작업 부하(Communication Workload)를 분산한다.

고속 인터커넥트 기술(High-speed Interconnect Technology)은 데이터 병렬 시스템(Data Parallel System)의 성능에 상당한 영향을 미친다. NVLink, NVSwitch, PCI Express, InfiniBand 및 고성능 이더넷(High-performance Ethernet)은 가속기와 분산 컴퓨팅 노드 사이의 통신 경로(Communication Pathway)를 제공한다. 원격 직접 메모리 접근(Remote Direct Memory Access, RDMA)은 CPU의 개입을 최소화하면서 효율적인 데이터 전송(Data Transfer)을 가능하게 하여, 특히 대규모 분산 인공지능 인프라(Large-scale Distributed AI Infrastructure)에서 통신 오버헤드(Communication Overhead)를 더욱 감소시킬 수 있다.

연산 확장성(Computational Scalability)은 로컬 처리 요구사항(Local Processing Requirements)과 분산 통신 오버헤드(Distributed Communication Overhead) 사이의 관계에 의해 결정된다. 이상적인 환경에서는 가속기 수를 두 배로 증가시키면 학습 처리량도 두 배로 증가한다. 그러나 실제 환경에서는 기울기 동기화(Gradient Synchronization), 네트워크 혼잡(Network Congestion), 메모리 접근(Memory Access), 작업 부하 불균형(Workload Imbalance)이 완전한 선형 확장성(Linear Scalability)을 제한한다. 따라서 확장 효율성(Scaling Efficiency)은 추가된 하드웨어가 유효 연산 성능에 얼마나 효과적으로 기여하는지를 평가하는 중요한 지표이다.

효율적인 데이터 분산(Data Distribution)은 데이터 병렬 학습의 또 다른 기본 요구사항이다. 분산 데이터 로더(Distributed Data Loader)와 샘플링 메커니즘(Sampling Mechanism)은 의도하지 않은 데이터 중복을 최소화하고 대표성 있는 데이터 범위(Data Coverage)를 유지하면서 개별 작업자에게 적절한 학습 샘플의 부분집합(Subset)을 할당한다. 무작위 셔플링(Random Shuffling), 전처리(Preprocessing), 캐싱(Caching), 비동기식 데이터 로딩(Asynchronous Data Loading)은 학습 과정에서 저장장치 및 CPU 병목현상(Bottleneck)이 가속기 활용률(Accelerator Utilization)을 제한하는 것을 방지하는 데 기여한다.

메모리 관리(Memory Management)는 중요한 아키텍처 설계 고려사항을 제시한다. 전통적인 데이터 병렬성은 참여 장치 전체에 모델 매개변수(Model Parameters), 기울기(Gradient), 최적화기 상태(Optimizer State)를 복제하기 때문이다. 고정된 전역 배치에서 학습 샘플을 분산하면 로컬 활성화 메모리 요구량은 감소하지만, 모델 관련 메모리 사용량(Model-related Memory Consumption)은 대부분 중복된 상태로 유지된다. 샤딩 기반 데이터 병렬성(Sharded Data Parallelism)은 특정 모델 상태를 작업자 사이에 분산하고 필요할 때 해당 정보를 재구성함으로써 이러한 한계를 해결한다.

분산 최적화(Distributed Optimization)는 전역 배치 크기(Global Batch Size)와 기울기 특성(Gradient Characteristics)의 변화를 고려해야 한다. 배치 크기를 증가시키면 기울기 분산(Gradient Variance)을 감소시킬 수 있지만, 학습 에포크(Training Epoch)당 수행되는 최적화 단계(Optimization Step)의 수는 감소한다. 학습률 조정(Learning Rate Adjustment), 웜업 스케줄(Warmup Schedule), 기울기 누적(Gradient Accumulation), 적응형 최적화 기법(Adaptive Optimization Technique)은 안정적인 수렴(Stable Convergence)을 유지하는 데 기여한다. 그러나 배치 크기의 증가가 반드시 일반화 성능(Generalization Performance)의 향상이나 목표 정확도 도달 시간(Time to Target Accuracy)의 단축을 보장하는 것은 아니다.

현대적인 딥러닝 프레임워크(Deep Learning Framework)는 데이터 병렬 아키텍처(Data Parallel Architecture)를 구현하기 위한 통합 메커니즘을 제공한다. PyTorch의 분산 데이터 병렬화(DistributedDataParallel), TensorFlow의 분산 전략(Distributed Strategies), JAX의 분산 컴퓨팅 기능(Distributed Computing Capability)은 모델 복제(Model Replication), 기울기 집계(Gradient Aggregation), 조정된 최적화(Coordinated Optimization)를 지원한다. 이러한 프레임워크는 다양한 통신 및 동기화 연산을 추상화(Abstraction)하여 개발자가 신경망 설계(Neural Network Design), 학습 알고리즘(Training Algorithm), 분산 성능 최적화(Distributed Performance Optimization)에 집중할 수 있도록 한다.

궁극적으로 데이터 병렬성(Data Parallelism)은 컴퓨터 비전 시스템(Computer Vision System), 대규모 언어 모델(Large Language Model, LLM), 멀티모달 기반 모델(Multimodal Foundation Model), 로봇 지능 시스템(Robotic Intelligence System)을 포함한 현대 신경망 학습을 위한 확장 가능한 기반을 제공한다. 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 분산 메모리 최적화(Distributed Memory Optimization)와 결합하면 더욱 높은 연산 요구사항을 가진 인공지능 작업 부하(AI Workload)를 지원할 수 있다. 이러한 데이터 병렬성의 효과는 연산 처리량(Computational Throughput), 통신 효율성(Communication Efficiency), 메모리 용량(Memory Capacity), 수렴 특성(Convergence Behavior), 인프라 비용(Infrastructure Cost) 사이의 균형에 의해 결정된다.

## 08.01 Synchronous Training

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

동기식 학습(Synchronous Training)은 여러 연산 작업자(Computational Worker)가 조정된 매개변수 갱신(Parameter Update)을 통해 공유 인공지능 모델(Shared AI Model)을 최적화하는 분산 학습(Distributed Learning) 방법론이다. 각 작업자는 일관된 모델 상태(Model State)를 유지하면서 학습 데이터세트(Training Dataset)의 서로 다른 부분을 처리한다. 비동기식 학습(Asynchronous Training)과 달리, 동기식 학습에서는 다음 조정된 최적화 단계(Optimization Step)가 시작되기 전에 참여 작업자들이 필요한 기울기 계산(Gradient Computation)을 완료해야 한다.

동기식 학습(Synchronous Training)의 기본 아키텍처(Architecture)는 조정된 연산 환경(Coordinated Computational Environment)에서 동작하는 여러 GPU, TPU 또는 특수 인공지능 가속기(AI Accelerator)로 구성된다. 각 작업자는 일반적으로 동일한 모델 복제본(Model Replica)을 유지하며 독립적으로 할당된 미니배치(Mini-batch)를 전달받는다. 로컬 연산(Local Computation)은 동시에 수행되지만, 계산된 기울기는 동기화 메커니즘(Synchronization Mechanism)을 통해 통합되어 모든 모델 복제본이 일관된 최적화 경로(Optimization Trajectory)를 따르도록 한다.

동기식 학습 반복(Synchronous Training Iteration)은 참여 작업자 사이에 학습 샘플(Training Sample)을 분산하는 과정으로 시작된다. 각 작업자는 현재 모델 매개변수(Model Parameters)를 사용하여 순전파(Forward Propagation)를 실행하고, 해당 손실(Loss)을 계산하며, 역전파(Backward Propagation)를 수행하여 로컬 기울기(Local Gradient)를 획득한다. 이러한 연산은 기울기 동기화(Gradient Synchronization)가 필요해질 때까지 독립적으로 수행된다. 이후 분산 시스템(Distributed System)은 로컬 기울기를 집계하여 전역 학습 목표(Global Learning Objective)의 통합 표현(Unified Representation)을 구성한다.

기울기 평균화(Gradient Averaging)는 동기식 데이터 병렬 학습(Synchronous Data Parallel Training)의 기본 연산이다. 각 작업자가 동일한 크기의 미니배치를 처리하는 경우, 분해 가능한 손실 함수(Decomposable Loss Function)를 전제로 로컬 평균 기울기(Local Mean Gradient)를 평균화하면 통합된 전역 배치(Global Batch)에 해당하는 기울기를 얻을 수 있다. 로컬 배치 크기(Local Batch Size)가 서로 다른 경우에는 개별 샘플의 기여도를 올바르게 유지하기 위해 가중 집계(Weighted Aggregation)가 필요하다. 이러한 수학적 관계는 기존 미니배치 최적화(Mini-batch Optimization)와의 일관성을 유지한다.

집단 통신 메커니즘(Collective Communication Mechanism)은 분산 작업자 사이에서 효율적인 기울기 동기화(Gradient Synchronization)를 가능하게 한다. 올리듀스(AllReduce)는 참여 장치의 기울기 정보를 통합하고 집계된 결과를 각 작업자에게 다시 분배하기 때문에 널리 사용된다. 중앙집중형 매개변수 서버 아키텍처(Centralized Parameter Server Architecture)와 달리, 집단 통신(Collective Communication)은 연산 인프라(Computational Infrastructure) 전체에 집계 작업을 분산함으로써 중앙집중형 통신 병목현상(Communication Bottleneck)을 감소시키고 확장성(Scalability)을 향상시킬 수 있다.

동기화 장벽(Synchronization Barrier)은 연속적인 최적화 단계 사이에 조정 경계(Coordination Boundary)를 설정한다. 작업자는 필요한 기울기 정보를 사용할 수 있을 때까지 다음 동기화된 매개변수 갱신 단계로 안전하게 진행할 수 없다. 결과적으로 전체 반복 시간(Iteration Time)은 가장 느린 참여 작업자의 성능에 의해 결정될 수 있다. 일반적으로 지연 작업자 문제(Straggler Problem)라고 불리는 이러한 현상은 분산 학습 환경(Distributed Training Environment)이 이기종 하드웨어(Heterogeneous Hardware)와 네트워크 자원(Network Resource)으로 확장됨에 따라 더욱 중요해진다.

전역 배치 크기(Global Batch Size)는 동기식 학습의 동작 특성에 직접적인 영향을 미친다. 전역 배치 크기는 참여하는 데이터 병렬 작업자(Data Parallel Worker)의 수, 로컬 배치 크기(Local Batch Size), 기울기 누적 단계(Gradient Accumulation Step)의 수에 의해 결정된다. 일정한 로컬 배치 크기를 유지하면서 가속기 수를 증가시키면 유효 전역 배치 크기(Effective Global Batch Size)가 증가한다. 이는 연산 처리량(Computational Throughput)을 향상시키지만, 동시에 기울기 통계적 특성(Gradient Statistics)과 각 학습 에포크(Training Epoch)에서 수행되는 최적화 단계의 수를 변화시킨다.

학습률 관리(Learning Rate Management)는 동기식 학습이 대규모 전역 배치(Large Global Batch)를 사용하여 수행될 때 특히 중요해진다. 선형 학습률 확장(Linear Learning Rate Scaling)은 초기 전략으로 자주 사용되며, 최적화 불안정성(Optimization Instability)을 감소시키기 위한 점진적인 웜업 스케줄(Warmup Schedule)과 함께 적용된다. 그러나 적절한 학습률(Learning Rate)은 모델 아키텍처(Model Architecture), 최적화기 특성(Optimizer Characteristics), 데이터세트 특성(Dataset Properties), 배치 크기(Batch Size)에 따라 달라진다. 수렴 품질(Convergence Quality)과 일반화 성능(Generalization Performance)을 유지하기 위해서는 실험적 검증(Empirical Validation)이 필수적이다.

통신 오버헤드(Communication Overhead)는 동기식 학습의 주요 제한 요소 중 하나이다. 대규모 신경망(Large-scale Neural Network)은 최적화 과정에서 교환해야 하는 상당한 크기의 기울기 텐서(Gradient Tensor)를 생성한다. NVLink, NVSwitch, InfiniBand 및 RDMA 지원 이더넷(RDMA-enabled Ethernet)과 같은 고속 인터커넥트(High-speed Interconnect)는 동기화 지연시간(Synchronization Latency)을 감소시키는 데 기여한다. 그러나 실질적인 통신 성능(Communication Performance)은 네트워크 토폴로지(Network Topology), 집단 통신 알고리즘(Collective Communication Algorithm)의 선택, 메시지 크기(Message Size), 가용 대역폭(Available Bandwidth)에 의해서도 결정된다.

통신 및 연산 중첩(Communication and Computation Overlapping)은 전체 역전파(Backward Propagation) 과정이 완료되기 전에 기울기 동기화를 시작함으로써 동기식 학습의 효율성을 향상시킨다. 개별 매개변수 그룹(Parameter Group)의 기울기를 사용할 수 있게 되면, 통신 연산(Communication Operation)은 나머지 기울기 계산과 동시에 진행될 수 있다. 기울기 버킷화(Gradient Bucketing)는 작은 기울기 텐서를 더 큰 통신 메시지(Communication Message)로 통합하여 반복적인 통신 시작 오버헤드(Communication Initiation Overhead)를 감소시킴으로써 효율성을 더욱 향상시킨다.

기울기 누적(Gradient Accumulation)은 동기식 학습의 유연성(Flexibility)을 향상시키는 추가적인 메커니즘을 제공한다. 각 로컬 미니배치(Local Mini-batch)를 처리할 때마다 기울기를 동기화하는 대신, 작업자는 조정된 최적화 단계를 실행하기 전에 여러 마이크로배치(Micro-batch)에 걸쳐 기울기를 누적한다. 이러한 접근 방식은 활성화 메모리 사용량(Activation Memory Consumption)을 비례적으로 증가시키지 않고도 유효 배치 크기(Effective Batch Size)를 증가시킨다. 의도된 최적화 동작(Optimization Behavior)을 유지하기 위해서는 올바른 기울기 정규화(Gradient Normalization)와 동기화 스케줄링(Synchronization Scheduling)이 필요하다.

메모리 사용량(Memory Consumption)은 전통적인 동기식 데이터 병렬성(Synchronous Data Parallelism)이 모델 매개변수(Model Parameters), 기울기(Gradient), 최적화기 상태(Optimizer State)를 각 작업자에 복제하기 때문에 여전히 중요한 고려사항이다. 대규모 학습 프레임워크(Large-scale Training Framework)는 완전 샤딩 데이터 병렬성(Fully Sharded Data Parallelism, FSDP)과 무중복 최적화기(Zero Redundancy Optimizer, ZeRO)와 같은 메모리 효율화 기법(Memory-efficient Technique)을 통해 이러한 한계를 해결한다. 이러한 접근 방식은 조정된 최적화를 유지하면서 특정 모델 상태를 분산하여 개별 가속기의 메모리 용량을 초과하는 모델의 동기식 학습을 가능하게 한다.

결함 허용성(Fault Tolerance)은 참여 작업자의 장애가 집단 통신(Collective Communication)을 중단시키고 다른 작업자의 진행을 방해할 수 있기 때문에 대규모 동기식 학습에서 필수적이다. 분산 체크포인팅(Distributed Checkpointing)은 모델 매개변수, 최적화기 상태, 학습 진행 상태(Training Progress) 및 복구(Recovery)에 필요한 기타 정보를 보존한다. 탄력적 학습 메커니즘(Elastic Training Mechanism)은 작업자 가용성(Worker Availability)의 변화를 지원할 수 있지만, 복구 이후 배치 크기, 학습률 및 데이터 분산(Data Distribution)에 대한 조정이 필요할 수 있다.

현대적인 딥러닝 프레임워크(Deep Learning Framework)는 통합된 분산 실행 메커니즘(Distributed Execution Mechanism)을 통해 동기식 학습을 구현한다. PyTorch의 분산 데이터 병렬화(DistributedDataParallel), TensorFlow의 분산 전략(Distributed Strategies), JAX의 집단 통신 연산(Collective Operations)은 조정된 기울기 집계(Gradient Aggregation)와 매개변수 갱신을 위한 추상화(Abstraction)를 제공한다. 성능 평가(Performance Evaluation)에서는 초당 처리 샘플 수(Samples per Second), 가속기 활용률(Accelerator Utilization), 통신 오버헤드(Communication Overhead), 확장 효율성(Scaling Efficiency), 지정된 모델 품질(Model Quality)에 도달하는 데 필요한 전체 시간을 고려해야 한다.

동기식 학습(Synchronous Training)은 분산 딥러닝(Distributed Deep Learning), 대규모 언어 모델 개발(Large Language Model Development), 멀티모달 기반 모델(Multimodal Foundation Model), 산업용 인공지능 시스템(Industrial AI System)을 위한 신뢰성 높은 아키텍처 기반(Architectural Foundation)을 제공한다. 주요 장점은 비동기식 기울기 노후화(Asynchronous Gradient Staleness)를 발생시키지 않으면서 분산 연산 자원 전체에서 일관된 최적화를 수행할 수 있다는 것이다. 궁극적으로 동기식 학습의 효과는 연산 병렬성(Computational Parallelism), 통신 효율성(Communication Efficiency), 메모리 관리(Memory Management), 수렴 안정성(Convergence Stability), 인프라 신뢰성(Infrastructure Reliability) 사이의 균형에 의해 결정된다.

## 08.02 Asynchronous Training

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

비동기식 학습(Asynchronous Training)은 여러 연산 작업자(Computational Worker)가 각 최적화 단계에서 전역 동기화(Global Synchronization)를 요구하지 않고 독립적으로 기울기(Gradient)를 계산하고 매개변수 갱신(Parameter Update)에 기여하는 분산 학습(Distributed Learning) 방법론이다. 동기식 학습(Synchronous Training)과 달리, 작업자는 다른 참여자의 연산이 완료될 때까지 기다리지 않고 자신의 연산을 계속 수행할 수 있다. 이러한 아키텍처는 분산 컴퓨팅 환경(Distributed Computing Environment)에서 더욱 높은 실행 유연성(Execution Flexibility)을 제공한다.

비동기식 학습(Asynchronous Training)의 기본 아키텍처(Architecture)는 일반적으로 분산된 연산 작업자와 공유 매개변수 관리 메커니즘(Shared Parameter Management Mechanism)으로 구성된다. 각 작업자는 모델 매개변수(Model Parameters)를 가져오고, 할당된 미니배치(Mini-batch)를 처리하며, 로컬 기울기(Local Gradient)를 계산하고, 독립적으로 갱신 정보를 제출한다. 중앙집중형 매개변수 서버(Centralized Parameter Server) 또는 분산형 조정 메커니즘(Decentralized Coordination Mechanism)은 작업자가 추가 학습 샘플을 계속 처리하는 동안 이러한 갱신 정보를 지속적으로 변화하는 모델에 통합한다.

매개변수 서버(Parameter Server)는 비동기식 분산 학습(Asynchronous Distributed Training)의 전통적인 구현 방식이다. 이러한 서버는 공유 모델 매개변수(Shared Model Parameters)를 유지하고 여러 연산 작업자로부터 기울기 갱신(Gradient Update) 정보를 수신한다. 작업자는 주기적으로 갱신된 매개변수를 가져오고 사용 가능한 모델 상태(Model State)를 기반으로 로컬 연산(Local Computation)을 수행한다. 매개변수 서버는 모든 작업자의 연산이 완료될 때까지 기다리지 않고 선택된 최적화 알고리즘(Optimization Algorithm)에 따라 수신된 기울기를 적용한다.

기울기 노후화(Gradient Staleness)는 비동기식 학습에서 가장 중요한 해결 과제 중 하나이다. 로컬 연산이 수행되는 동안 특정 작업자가 자신의 기울기를 제출하기 전에 다른 작업자들이 공유 모델 매개변수를 변경할 수 있다. 결과적으로 제출된 기울기는 현재 최적화 상태(Optimization State)가 아닌 이전 모델 상태(Outdated Model State)에 대응할 수 있다. 과도한 기울기 노후화는 부정확한 최적화 방향(Optimization Direction)을 유발하고 수렴 안정성(Convergence Stability)에 부정적인 영향을 미칠 수 있다.

비동기식 확률적 경사 하강법(Asynchronous Stochastic Gradient Descent, ASGD)은 분산 작업자가 독립적인 매개변수 갱신에 기여하도록 함으로써 기존 확률적 경사 하강법(Stochastic Gradient Descent, SGD)을 확장한다. 최적화 과정(Optimization Process)은 서로 다른 모델 버전(Model Version)에서 계산되었을 가능성이 있는 기울기를 통합한다. 이러한 접근 방식은 연산 처리량(Computational Throughput)을 향상시킬 수 있지만, 수렴 특성(Convergence Behavior)은 학습률 선택(Learning Rate Selection), 기울기 지연(Gradient Delay), 목적 함수 특성(Objective Function Characteristics), 학습 데이터의 통계적 특성(Statistical Properties)에 의해 결정된다.

엄격한 동기화 장벽(Synchronization Barrier)의 제거는 이기종 컴퓨팅 환경(Heterogeneous Computing Environment)에서 중요한 장점을 제공한다. 서로 다른 하드웨어 구성(Hardware Configuration)에서 동작하는 작업자는 각자의 가용 연산 능력(Computational Capability)에 따라 학습에 기여할 수 있다. 빠른 작업자는 느린 장치를 기다리지 않고 더 많은 최적화 연산(Optimization Operation)을 완료할 수 있다. 이러한 유연성은 연산 불균형(Computational Imbalance), 네트워크 혼잡(Network Congestion), 가변적인 데이터 처리 요구사항(Data Processing Requirements)으로 인해 발생하는 지연 작업자 문제(Straggler Problem)의 영향을 감소시킨다.

비동기식 학습에서 통신 효율성(Communication Efficiency)은 매개변수 교환(Parameter Exchange)의 빈도, 크기 및 구성 방식에 의해 결정된다. 빈번한 통신은 모델 최신성(Model Freshness)을 향상시키지만 네트워크 사용량(Network Utilization)과 매개변수 서버의 작업 부하(Workload)를 증가시킨다. 반대로 통신 빈도를 낮추면 오버헤드(Overhead)는 감소하지만 기울기 노후화가 증가할 가능성이 있다. 따라서 효과적인 비동기식 아키텍처(Asynchronous Architecture)는 통신 비용(Communication Cost)과 지연된 정보 교환이 최적화에 미치는 영향 사이에서 균형을 유지해야 한다.

제한된 노후화 메커니즘(Bounded Staleness Mechanism)은 비동기식 학습 환경에 제어된 동기화 제약조건(Synchronization Constraint)을 도입한다. 작업자의 진행 상태(Worker Progress)와 공유 모델 버전(Shared Model Version) 사이의 차이를 무제한으로 허용하는 대신, 이러한 메커니즘은 최대 허용 지연(Maximum Permitted Delay)을 제한한다. 설정된 노후화 임계값(Staleness Threshold)을 초과한 작업자는 갱신된 매개변수를 확보할 때까지 일시적으로 대기할 수 있다. 이러한 접근 방식은 비동기식 실행 유연성과 더욱 예측 가능한 최적화 동작(Optimization Behavior)을 결합하고자 한다.

분산형 비동기식 학습(Decentralized Asynchronous Training)은 작업자가 인접한 참여자와 모델 정보를 직접 교환하도록 함으로써 단일 중앙집중형 매개변수 서버에 대한 의존성을 제거한다. 가십 기반 통신(Gossip-based Communication)과 피어 투 피어 최적화(Peer-to-Peer Optimization)는 연산 인프라(Computational Infrastructure) 전체에 조정 책임(Coordination Responsibility)을 분산한다. 이러한 접근 방식은 중앙집중형 병목현상(Centralized Bottleneck)을 감소시킬 수 있지만, 일관된 학습 동작(Learning Behavior)을 유지하기 위해서는 신중하게 설계된 통신 토폴로지(Communication Topology)와 수렴 메커니즘(Convergence Mechanism)이 필요하다.

분산 최적화 알고리즘(Distributed Optimization Algorithm)은 비동기식 기울기 정보의 시간적 불일치(Temporal Inconsistency)를 고려해야 한다. 모멘텀 기반 최적화(Momentum-based Optimization), 적응형 학습률(Adaptive Learning Rate), 지연 보상(Delay Compensation), 노후화 인식 기울기 가중치 부여(Staleness-aware Gradient Weighting)는 오래된 갱신 정보의 부정적인 영향을 감소시키는 데 기여할 수 있다. 그러나 이러한 기법의 효과는 작업 부하 특성(Workload Characteristics), 통신 지연(Communication Delay), 모델 아키텍처(Model Architecture)에 따라 달라진다. 지나치게 공격적인 매개변수 갱신은 수렴을 개선하기보다 불안정성(Instability)을 증폭시킬 수 있다.

데이터 분산(Data Distribution) 역시 비동기식 학습의 성능에 영향을 미친다. 각 작업자가 서로 다른 수량과 분포의 학습 샘플(Training Sample)을 처리할 수 있기 때문이다. 빠른 작업자는 모델 갱신(Model Update)에 불균형적으로 많은 기여를 할 수 있으며, 로컬 데이터세트(Local Dataset)가 독립적이고 동일한 분포(Independent and Identically Distributed, IID)를 따르지 않는 경우 통계적 편향(Statistical Bias)이 발생할 가능성이 있다. 균형 샘플링(Balanced Sampling), 작업 부하 인식 스케줄링(Workload-aware Scheduling), 적절한 갱신 가중치 부여(Update Weighting)는 전역 학습 목표(Global Learning Objective)에 대한 대표성 있는 기여를 유지하는 데 도움을 준다.

결함 허용성(Fault Tolerance)은 비동기식 학습의 느슨하게 결합된 실행 특성(Loosely Coupled Execution Characteristics)을 통해 향상될 수 있다. 개별 작업자 장애(Worker Failure)가 발생하더라도 나머지 작업자가 계속해서 갱신 정보를 제공할 수 있기 때문에 전체 최적화 과정이 반드시 중단되는 것은 아니다. 그러나 공유 매개변수 서버 또는 핵심 통신 구성요소(Critical Communication Component)에 영향을 미치는 장애는 학습을 중단시킬 수 있다. 복제(Replication), 분산 체크포인팅(Distributed Checkpointing), 복구 메커니즘(Recovery Mechanism)은 신뢰성 높은 모델 상태 관리(Model State Management)를 유지하는 데 여전히 필수적이다.

비동기식 학습(Asynchronous Training)은 이기종 가속기(Heterogeneous Accelerator), 지리적으로 분리된 컴퓨팅 자원(Geographically Separated Computing Resources), 간헐적 연결성(Intermittent Connectivity), 예측하기 어려운 연산 가용성(Computational Availability)을 특징으로 하는 분산 환경에서 특히 중요하다. 그러나 현대적인 대규모 언어 모델 학습(Large Language Model Training)은 안정적인 대규모 학습을 유지하기 위해 예측 가능한 최적화(Predictable Optimization)와 효율적인 집단 통신(Collective Communication)이 중요하므로 동기식 또는 하이브리드 병렬 아키텍처(Hybrid Parallel Architecture)를 선호하는 경우가 많다.

비동기식 학습의 성능 평가(Performance Evaluation)는 연산 처리량(Computational Throughput)과 통계적 학습 효율성(Statistical Learning Efficiency)을 구분해야 한다. 시스템이 초당 더 많은 샘플을 처리하더라도 원하는 모델 품질(Model Quality)에 도달하기 위해 추가적인 최적화 단계(Optimization Step)가 필요할 수 있다. 주요 평가 지표(Evaluation Metric)에는 기울기 노후화(Gradient Staleness), 갱신 빈도(Update Frequency), 통신 지연시간(Communication Latency), 가속기 활용률(Accelerator Utilization), 수렴 안정성(Convergence Stability), 최종 모델 정확도(Final Model Accuracy), 목표 성능 도달에 필요한 전체 시간(Time to Target Performance)이 포함된다.

궁극적으로 비동기식 학습(Asynchronous Training)은 연산 작업자 사이의 엄격한 조정 요구사항(Coordination Requirements)을 완화함으로써 확장 가능한 분산 인공지능(Scalable Distributed AI)을 위한 대안적 기반을 제공한다. 주요 장점은 향상된 실행 유연성(Execution Flexibility)이며, 근본적인 해결 과제는 일관되지 않은 모델 상태(Inconsistent Model State)에서도 신뢰성 높은 최적화(Reliable Optimization)를 유지하는 것이다. 성공적인 구현을 위해서는 연산 효율성(Computational Efficiency), 통신 오버헤드(Communication Overhead), 기울기 최신성(Gradient Freshness), 수렴 품질(Convergence Quality), 인프라 신뢰성(Infrastructure Reliability) 사이의 균형을 유지해야 한다.

## 08.03 AllReduce Algorithms

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

올리듀스(AllReduce)는 분산 인공지능 학습(Distributed AI Training), 특히 동기식 데이터 병렬 아키텍처(Synchronous Data Parallel Architecture)에서 핵심적인 역할을 수행하는 집단 통신 연산(Collective Communication Operation)이다. 여러 연산 작업자(Computational Worker)의 수치 정보를 통합하고 집계된 결과를 모든 참여 장치에 분배한다. 이러한 연산은 중앙집중형 집계 서버(Centralized Aggregation Server) 없이도 분산 모델 복제본(Distributed Model Replica)이 일관된 기울기(Gradient)와 조정된 매개변수 갱신(Parameter Update)을 유지할 수 있도록 한다.

올리듀스(AllReduce)의 기본 원리는 분산된 데이터 요소(Data Element)에 대해 축약 연산(Reduction Operation)을 수행하고 그 결과값을 모든 참여 작업자가 사용할 수 있도록 하는 것이다. 일반적인 축약 연산에는 합산(Summation), 평균화(Averaging), 최댓값(Maximum), 최솟값(Minimum)이 포함된다. 분산 딥러닝(Distributed Deep Learning)에서는 일반적으로 로컬 기울기 텐서(Local Gradient Tensor)에 합산 연산을 적용한 후 적절한 정규화(Normalization)를 수행하여 통합된 전역 학습 배치(Global Training Batch)를 나타내는 기울기를 획득한다.

올리듀스(AllReduce)는 전체 연산 장치 그룹에 걸쳐 데이터 교환(Data Exchange)을 조정한다는 점에서 기존의 점대점 통신(Point-to-Point Communication)과 다르다. 개별 송신자(Sender)와 수신자(Receiver) 사이에서만 정보를 전송하는 대신, 집단 통신(Collective Communication)은 사전에 정의된 알고리즘에 따라 여러 데이터 전송을 구성한다. 이러한 전송의 효율성은 동기화 지연시간(Synchronization Latency), 네트워크 활용률(Network Utilization), 가속기 생산성(Accelerator Productivity), 전체 분산 학습 성능(Distributed Training Performance)에 직접적인 영향을 미친다.

일반적인 올리듀스(AllReduce) 연산은 축약 분산(ReduceScatter)과 전체 수집(AllGather)이라고 불리는 두 가지 상호 보완적인 통신 단계로 분해할 수 있다. 축약 분산(ReduceScatter)은 분산 텐서(Distributed Tensor)의 대응하는 부분을 집계하고 서로 다른 축약 세그먼트(Reduced Segment)를 참여 작업자에게 할당한다. 이후 전체 수집(AllGather)은 모든 작업자가 완전하게 집계된 텐서(Aggregated Tensor)를 보유할 때까지 이러한 세그먼트를 교환한다. 이러한 분해 방식은 여러 대역폭 효율적인 집단 통신 알고리즘(Bandwidth-efficient Collective Communication Algorithm)의 아키텍처 기반을 제공한다.

링 올리듀스(Ring AllReduce)는 참여 작업자를 논리적인 순환형 통신 토폴로지(Logical Circular Communication Topology)로 구성한다. 각 작업자는 인접 장치(Neighboring Device)와 통신하면서 텐서 세그먼트(Tensor Segment)를 점진적으로 교환하고 축약한다. 축약 분산 단계(ReduceScatter Phase)에서는 각 작업자가 완전히 축약된 세그먼트를 보유할 때까지 부분 결과(Partial Result)가 링을 따라 순환한다. 전체 수집 단계(AllGather Phase)에서는 모든 참여자가 완전하게 집계된 텐서를 재구성할 때까지 이러한 세그먼트가 다시 순환한다.

링 올리듀스(Ring AllReduce)의 주요 장점은 대용량 메시지(Large Message)에 대한 효율적인 통신 대역폭(Communication Bandwidth) 활용이다. 참여 작업자 수가 N이고 텐서 크기(Tensor Size)가 S인 경우, 각 작업자는 두 통신 단계에 걸쳐 약 2S(N−1)/N 바이트의 데이터를 전송한다. 결과적으로 작업자 수가 증가함에 따라 작업자별 통신량(Per-worker Communication Volume)은 텐서 크기의 두 배에 근접한다. 그러나 순차적인 통신 라운드(Sequential Communication Round)의 수는 참여자 수에 비례하여 선형적으로 증가한다.

트리 올리듀스(Tree AllReduce)는 연산 작업자를 계층형 통신 구조(Hierarchical Communication Structure)로 구성한다. 축약 단계(Reduction Phase)에서는 로컬 정보가 리프 노드(Leaf Node)에서 상위 계층 노드(Higher-level Node) 방향으로 점진적으로 집계된다. 이후 집계된 결과는 계층 구조를 따라 다시 분배된다. 균형 트리 구조(Balanced Tree Structure)는 통신 라운드 수를 로그 복잡도(Logarithmic Complexity) 수준으로 감소시킬 수 있으므로 지연시간에 민감한 연산(Latency-sensitive Operation)과 상대적으로 작은 기울기 텐서(Gradient Tensor)를 처리하는 데 특히 유리하다.

재귀적 배증(Recursive Doubling)은 연속적인 통신 라운드에서 작업자가 서로 다른 통신 상대(Communication Partner)와 점진적으로 집계된 정보를 교환하는 또 다른 집단 통신 알고리즘(Collective Communication Algorithm)이다. 작업자 수가 2의 거듭제곱(Power of Two)인 경우, 로그 수준의 통신 단계(Communication Stage)를 통해 완전한 집계(Complete Aggregation)를 달성할 수 있다. 이러한 접근 방식은 유리한 지연시간 특성(Latency Characteristics)을 제공하지만, 대규모 텐서를 처리할 때는 세그먼트 기반 알고리즘(Segmented Algorithm)보다 대역폭 활용 효율성이 낮아질 수 있다.

계층형 올리듀스(Hierarchical AllReduce)는 노드 내부(Intra-node)와 노드 간(Inter-node) 네트워크 성능의 차이를 활용하기 위해 여러 통신 알고리즘을 결합한다. 기울기 정보(Gradient Information)는 먼저 고속 로컬 인터커넥트(High-speed Local Interconnect)를 사용하여 개별 서버 내부의 가속기 사이에서 집계될 수 있다. 이후 노드 간 통신(Inter-node Communication)을 통해 여러 서버의 정보를 통합하고 로컬 재분배(Local Redistribution)를 수행한다. 이러한 구성은 상대적으로 제한된 외부 네트워크 연결(External Network Connection)을 통과하는 불필요한 통신 트래픽(Communication Traffic)을 감소시킨다.

네트워크 토폴로지(Network Topology)는 물리적 통신 경로(Physical Communication Pathway)가 달성 가능한 대역폭(Bandwidth)과 지연시간(Latency)을 결정하기 때문에 올리듀스(AllReduce) 성능에 상당한 영향을 미친다. NVLink, NVSwitch, PCI Express, InfiniBand 및 RDMA 지원 이더넷(RDMA-enabled Ethernet)과 같은 기술은 서로 다른 통신 능력(Communication Capability)을 제공한다. 토폴로지 인식 집단 통신 알고리즘(Topology-aware Collective Algorithm)은 네트워크 혼잡(Network Congestion)을 최소화하고 병렬 링크(Parallel Link)를 활용하며 가용 네트워크 자원(Network Resource)의 활용률을 향상시키는 통신 경로와 작업자 배치를 선택한다.

통신 및 연산 중첩(Communication and Computation Overlapping)은 올리듀스(AllReduce) 연산을 위한 중요한 최적화 기법(Optimization Technique)이다. 분산 학습 프레임워크(Distributed Training Framework)는 역전파(Backward Propagation)가 완전히 종료될 때까지 기다리는 대신, 개별 기울기 그룹(Gradient Group)을 사용할 수 있게 되는 시점부터 집단 통신을 시작한다. 기울기 버킷화(Gradient Bucketing)는 작은 텐서를 더 큰 통신 단위(Communication Unit)로 통합하여 연산과 통신의 동시 수행 가능성을 유지하면서 반복적인 연산 시작 오버헤드(Operation Initiation Overhead)를 감소시킨다.

수치 정밀도(Numerical Precision)는 올리듀스(AllReduce) 연산이 수십억 개의 부동소수점 값(Floating-point Value)을 포함할 수 있기 때문에 또 다른 중요한 고려사항이다. FP16 및 BF16과 같은 저정밀도 통신 형식(Lower-precision Communication Format)은 전송 데이터량(Transmitted Data Volume)을 감소시킬 수 있으며, 지원되는 환경에서는 고정밀도 누적(Higher-precision Accumulation)을 통해 수치 안정성(Numerical Stability)을 향상시킬 수 있다. 부동소수점 덧셈(Floating-point Addition)은 엄밀한 결합법칙(Associative Law)을 만족하지 않으므로 수학적 연산이 동일하더라도 서로 다른 축약 순서(Reduction Order)에 따라 미세하게 다른 수치 결과가 생성될 수 있다.

현대적인 분산 컴퓨팅 라이브러리(Distributed Computing Library)는 집단 통신 알고리즘의 최적화된 구현(Optimized Implementation)을 제공한다. 엔비디아 집단 통신 라이브러리(NVIDIA Collective Communications Library, NCCL), AMD ROCm 집단 통신 라이브러리(ROCm Collective Communication Library, RCCL), 메시지 전달 인터페이스(Message Passing Interface, MPI), Gloo는 다양한 하드웨어 플랫폼(Hardware Platform)과 네트워크 구성(Network Configuration)을 지원한다. 이러한 라이브러리는 텐서 크기(Tensor Size), 장치 토폴로지(Device Topology), 가용 대역폭(Available Bandwidth), 참여 작업자 수에 따라 통신 알고리즘(Communication Algorithm), 프로토콜(Protocol), 실행 전략(Execution Strategy)을 동적으로 선택할 수 있다.

올리듀스 성능 평가(AllReduce Performance Evaluation)는 집단 통신 연산 지연시간(Collective Operation Latency), 유효 대역폭(Effective Bandwidth), 확장 효율성(Scaling Efficiency), 통신 오버헤드(Communication Overhead), 가속기 활용률(Accelerator Utilization)에 대한 측정을 요구한다. 작은 메시지(Small Message)는 일반적으로 통신 시작 지연시간(Communication Startup Latency)에 더욱 민감한 반면, 대용량 메시지는 대역폭에 의해 더욱 크게 제한된다. 신뢰성 높은 벤치마킹(Benchmarking)을 위해서는 네트워크 경합(Network Contention), 동시 작업 부하(Concurrent Workload), 동기화 지연(Synchronization Delay), 이론적 통신 성능(Theoretical Communication Performance)과 실측 통신 성능(Measured Communication Performance) 사이의 차이도 고려해야 한다.

궁극적으로 올리듀스 알고리즘(AllReduce Algorithm)은 확장 가능한 동기식 데이터 병렬 학습(Scalable Synchronous Data Parallel Training)을 위한 필수적인 통신 기반(Communication Foundation)을 제공한다. 이러한 알고리즘의 효과는 모델 크기(Model Size), 기울기 특성(Gradient Characteristics), 네트워크 토폴로지(Network Topology), 분산 인프라 역량(Distributed Infrastructure Capability)에 따라 적절한 통신 전략(Communication Strategy)을 선택하는 데 달려 있다. 인공지능 시스템(AI System)이 초대규모 컴퓨팅 환경(Hyperscale Computing Environment)으로 확장됨에 따라 효율적인 집단 통신(Collective Communication)은 지속 가능한 학습 성능(Sustainable Training Performance)과 인프라 효율성(Infrastructure Efficiency)을 달성하는 데 더욱 중요해진다.

## 08.04 Distributed Optimization

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

분산 최적화(Distributed Optimization)는 여러 연산 작업자(Computational Worker)에 걸쳐 인공지능 모델(AI Model)의 학습 과정을 조정하기 위한 기본적인 방법론이다. 단일 처리 장치(Processing Device)에서 매개변수 최적화(Parameter Optimization)를 수행하는 대신, 분산 최적화는 여러 가속기(Accelerator)에서 생성된 기울기 정보(Gradient Information)를 통합한다. 주요 목적은 수학적 일관성(Mathematical Consistency)과 연산 안정성(Computational Stability)을 유지하면서 효율적이고 확장 가능한 모델 수렴(Model Convergence)을 달성하는 것이다.

분산 최적화(Distributed Optimization)의 기본 원리는 전역 학습 목표(Global Learning Objective)를 여러 로컬 연산 작업(Local Computational Task)으로 분해하는 것이다. 각 작업자는 학습 데이터세트(Training Dataset)의 부분집합(Subset)을 처리하고 전체 목적 함수(Objective Function)에 대한 자신의 기여도를 나타내는 기울기(Gradient)를 계산한다. 이후 이러한 기울기는 분산 통신 메커니즘(Distributed Communication Mechanism)을 통해 집계되거나 교환되어 전체 연산 인프라(Computational Infrastructure)에 걸쳐 조정된 매개변수 갱신(Parameter Update)을 가능하게 한다.

분산 확률적 경사 하강법(Distributed Stochastic Gradient Descent)은 여러 작업자가 기울기 계산(Gradient Computation)에 참여하도록 함으로써 기존 확률적 경사 하강법(Stochastic Gradient Descent, SGD)을 확장한다. 동기식 구현(Synchronous Implementation)에서는 공통 매개변수 갱신이 수행되기 전에 로컬 기울기(Local Gradient)가 집계된다. 비동기식 구현(Asynchronous Implementation)에서는 작업자가 서로 다른 모델 버전(Model Version)을 사용할 가능성이 있는 상태에서 독립적으로 갱신 정보를 제공한다. 이러한 접근 방식은 연산 효율성(Computational Efficiency)과 최적화 일관성(Optimization Consistency) 사이에서 서로 다른 상충관계(Tradeoff)를 제공한다.

기울기 집계(Gradient Aggregation)는 분산 학습 정보(Distributed Learning Information)가 전역 최적화 과정(Global Optimization Process)에 어떻게 기여하는지를 결정한다. 작업자들이 동일한 크기의 배치(Batch)를 처리하는 경우, 로컬 평균 기울기(Local Mean Gradient)의 산술 평균(Arithmetic Averaging)은 일반적으로 분해 가능한 손실 함수(Decomposable Loss Function)에 대해 적절한 전역 기울기(Global Gradient)를 생성한다. 로컬 샘플 수(Local Sample Count)가 서로 다른 경우에는 대표성 있는 기여도를 유지하고 전역 학습 목표의 의도하지 않은 왜곡을 방지하기 위해 가중 집계(Weighted Aggregation)가 필요하다.

학습률 관리(Learning Rate Management)는 분산 학습(Distributed Training)이 더욱 대규모의 컴퓨팅 클러스터(Computing Cluster)로 확장됨에 따라 중요성이 증가한다. 작업자 수의 증가는 일반적으로 유효 전역 배치 크기(Effective Global Batch Size)를 증가시키며, 이에 따라 기울기 분산(Gradient Variance)과 최적화 동역학(Optimization Dynamics)이 변화한다. 선형 또는 제곱근 학습률 확장(Linear or Square-root Learning Rate Scaling), 점진적인 웜업 스케줄(Warmup Schedule), 학습률 감쇠(Learning Rate Decay)는 안정적인 수렴(Stable Convergence)을 유지하는 데 기여할 수 있지만, 그 효과는 실험적 검증(Empirical Validation)을 필요로 한다.

모멘텀 기반 최적화(Momentum-based Optimization)는 이전 기울기 갱신 정보를 이후 최적화 단계(Optimization Step)에 통합함으로써 분산 학습의 성능을 향상시킨다. 모멘텀 확률적 경사 하강법(Momentum Stochastic Gradient Descent)과 네스테로프 가속 기울기(Nesterov Accelerated Gradient)와 같은 알고리즘은 진동(Oscillation)을 감소시키고 일관된 최적화 방향(Optimization Direction)을 따라 진행되는 학습을 개선할 수 있다. 동기식 데이터 병렬 시스템(Synchronous Data Parallel System)에서는 동일하게 집계된 기울기와 최적화기 상태(Optimizer State)를 통해 모델 복제본(Model Replica)이 조정된 매개변수 갱신을 유지할 수 있다.

Adam, AdamW 및 RMSprop과 같은 적응형 최적화 알고리즘(Adaptive Optimization Algorithm)은 과거 기울기 통계(Gradient Statistics)에 따라 매개변수별 학습률(Parameter-specific Learning Rate)을 조정한다. 이러한 알고리즘은 트랜스포머 아키텍처(Transformer Architecture), 대규모 언어 모델(Large Language Model, LLM), 멀티모달 기반 모델(Multimodal Foundation Model)에서 널리 사용된다. 분산 구현(Distributed Implementation)은 적응형 매개변수 갱신(Adaptive Parameter Update)의 의도된 수학적 동작(Mathematical Behavior)을 유지하기 위해 최적화기 상태, 수치 정밀도(Numerical Precision), 동기화 요구사항(Synchronization Requirements)을 신중하게 관리해야 한다.

대규모 배치 최적화(Large-batch Optimization)는 연산 병렬성(Computational Parallelism)의 증가가 기울기 잡음(Gradient Noise), 수렴 속도(Convergence Speed), 일반화 성능(Generalization Performance) 사이의 관계를 변화시킬 수 있기 때문에 여러 해결 과제를 발생시킨다. 계층별 적응형 학습률 확장(Layer-wise Adaptive Rate Scaling, LARS)과 계층별 적응형 모멘트(Layer-wise Adaptive Moments, LAMB)와 같은 알고리즘은 특정 대규모 배치 구성에서 학습 안정성(Training Stability)을 향상시킬 수 있다. 그러나 배치 크기(Batch Size)를 최대화하는 것이 반드시 지정된 모델 품질(Model Quality)에 도달하는 데 필요한 전체 시간을 최소화하는 것은 아니다.

최적화기 상태 관리(Optimizer State Management)는 대규모 분산 학습에서 중요한 메모리 관련 해결 과제이다. 전통적인 데이터 병렬 아키텍처(Data Parallel Architecture)는 참여 장치 전체에 최적화기 상태를 복제함으로써 중복 메모리 사용량(Redundant Memory Consumption)을 증가시킨다. 무중복 최적화기(Zero Redundancy Optimizer, ZeRO)와 같은 기법은 최적화기 상태, 기울기 및 필요한 경우 모델 매개변수(Model Parameters)를 작업자 사이에 분산하여 조정된 최적화(Coordinated Optimization)를 유지하면서 장치별 메모리 요구량(Per-device Memory Requirements)을 감소시킨다.

기울기 누적(Gradient Accumulation)은 분산 최적화 시스템(Distributed Optimization System)이 활성화 메모리 요구량(Activation Memory Requirements)을 비례적으로 증가시키지 않고도 유효 배치 크기(Effective Batch Size)를 증가시킬 수 있도록 한다. 작업자는 동기화된 최적화 단계(Synchronized Optimization Step)를 수행하기 전에 여러 마이크로배치(Micro-batch)에 걸쳐 기울기를 누적한다. 누적된 기울기(Accumulated Gradient)가 의도된 전역 학습 목표(Global Learning Objective)를 정확하게 나타내도록 하기 위해서는 적절한 기울기 정규화(Gradient Normalization), 통신 스케줄링(Communication Scheduling), 학습률 설정(Learning Rate Configuration)이 필수적이다.

통신 효율적 최적화(Communication-efficient Optimization)는 분산 작업자 사이에서 교환되는 정보량을 감소시키는 것을 목표로 한다. 기울기 압축(Gradient Compression), 양자화(Quantization), 희소화(Sparsification), 주기적 동기화(Periodic Synchronization)는 네트워크 트래픽(Network Traffic)과 통신 오버헤드(Communication Overhead)를 감소시킬 수 있다. 오차 피드백 메커니즘(Error Feedback Mechanism)은 압축 과정에서 손실된 정보를 보상할 수 있다. 그러나 통신 절감 효과(Communication Savings)는 수치 정확도(Numerical Accuracy)와 수렴 성능(Convergence Performance)의 잠재적인 저하를 함께 고려하여 평가해야 한다.

로컬 확률적 경사 하강법(Local Stochastic Gradient Descent, Local SGD)은 작업자가 모델 매개변수를 교환하기 전에 여러 로컬 최적화 단계(Local Optimization Step)를 수행하도록 함으로써 통신 빈도(Communication Frequency)를 감소시킨다. 이러한 접근 방식은 대역폭이 제한된 분산 환경(Bandwidth-constrained Distributed Environment)에서 연산 효율성을 향상시킬 수 있다. 그러나 독립적으로 변화하는 모델 복제본은 동기화 이벤트(Synchronization Event) 사이에서 서로 다른 방향으로 발산(Divergence)할 수 있으며, 특히 로컬 데이터세트(Local Dataset)가 서로 다른 통계적 분포(Statistical Distribution) 또는 학습 특성(Learning Characteristics)을 나타내는 경우 이러한 현상이 더욱 두드러질 수 있다.

탈중앙화 최적화(Decentralized Optimization)는 중앙집중형 매개변수 관리 시스템(Centralized Parameter Management System)에 의존하는 대신 연산 작업자 전체에 조정 책임(Coordination Responsibility)을 분산한다. 작업자는 피어 투 피어 통신 네트워크(Peer-to-Peer Communication Network), 가십 프로토콜(Gossip Protocol), 합의 알고리즘(Consensus Algorithm)을 통해 기울기 또는 매개변수 정보를 교환한다. 이러한 아키텍처는 확장성(Scalability)과 복원력(Resilience)을 향상시킬 수 있지만, 통신 토폴로지(Communication Topology)와 동기화 빈도(Synchronization Frequency)는 수렴 특성(Convergence Behavior)에 상당한 영향을 미친다.

수치 안정성(Numerical Stability)은 분산 최적화가 대규모 가속기 클러스터(Accelerator Cluster) 전체에서 혼합 정밀도 연산(Mixed-precision Computation)을 활용할 때 필수적이다. 저정밀도 형식(Lower-precision Format)은 메모리 사용량(Memory Consumption)을 감소시키고 연산 처리량(Computational Throughput)을 향상시키는 반면, 고정밀도 최적화기 상태(Higher-precision Optimizer State)와 기울기 누적(Gradient Accumulation)은 수치 정확도를 유지할 수 있다. 손실 스케일링(Loss Scaling), 기울기 클리핑(Gradient Clipping), 유효하지 않은 수치값에 대한 조정된 검출(Coordinated Detection of Invalid Numerical Values)은 분산 작업자 전체에서 불안정한 갱신(Unstable Update)이 발생하는 것을 방지하는 데 기여한다.

분산 최적화의 성능 평가(Performance Evaluation)는 연산 효율성(Computational Efficiency)과 통계적 학습 효율성(Statistical Learning Efficiency)을 모두 고려해야 한다. 주요 측정 지표에는 학습 처리량(Training Throughput), 통신 오버헤드(Communication Overhead), 메모리 활용률(Memory Utilization), 수렴율(Convergence Rate), 확장 효율성(Scaling Efficiency), 목표 정확도 도달 시간(Time to Target Accuracy)이 포함된다. 초당 더 많은 샘플을 처리하는 분산 시스템이라도 추가적인 최적화 단계가 필요할 수 있으므로, 단순한 처리량보다 종단 간 학습 성능(End-to-End Learning Performance)이 더욱 의미 있는 평가 기준이 된다.

궁극적으로 분산 최적화(Distributed Optimization)는 분산 연산 자원(Distributed Computational Resources)을 효과적인 인공지능 학습 시스템(AI Learning System)으로 전환하기 위한 알고리즘 기반(Algorithmic Foundation)을 제공한다. 이러한 최적화의 성공 여부는 기울기 집계(Gradient Aggregation), 최적화기 동작(Optimizer Behavior), 통신 효율성(Communication Efficiency), 메모리 분산(Memory Distribution), 수렴 안정성(Convergence Stability)을 조정하는 능력에 의해 결정된다. 인공지능 인프라(AI Infrastructure)가 초대규모 컴퓨팅 환경(Hyperscale Computing Environment)으로 확장됨에 따라 분산 최적화는 신뢰성(Reliability), 확장성(Scalability), 경제적 지속 가능성(Economic Sustainability)을 갖춘 모델 학습(Model Training)을 달성하는 데 더욱 중요해진다.

## 08.05 Scaling Data Parallelism

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 병렬성 확장(Scaling Data Parallelism)은 인공지능 학습 용량(AI Learning Capacity)과 연산 처리량(Computational Throughput)을 향상시키기 위해 더욱 많은 연산 작업자(Computational Worker)에 걸쳐 분산 학습(Distributed Training)을 확장하는 과정이다. 조정된 모델 최적화(Coordinated Model Optimization)를 유지하면서 여러 가속기(Accelerator)에 학습 샘플(Training Sample)을 분산함으로써 데이터 병렬성(Data Parallelism)은 현실적인 시간 제약(Time Constraint) 내에서 더욱 큰 작업 부하(Workload)를 처리할 수 있도록 한다. 효과적인 확장을 위해서는 단순한 하드웨어 자원(Hardware Resource)의 증가 이상의 접근 방식이 필요하다.

강한 확장성(Strong Scaling)은 전체 연산 작업 부하(Total Computational Workload)를 고정된 상태로 유지하면서 실행 시간(Execution Time)을 단축하는 분산 시스템(Distributed System)의 능력을 의미한다. 데이터 병렬 학습(Data Parallel Training)에서는 일반적으로 고정된 전역 배치(Global Batch)를 더욱 많은 작업자에게 분산하는 방식으로 구현된다. 이상적인 환경에서는 가속기 수를 두 배로 증가시키면 연산 시간(Computation Time)이 절반으로 감소한다. 그러나 통신 오버헤드(Communication Overhead), 동기화 지연(Synchronization Delay), 로컬 연산 작업 부하(Local Computational Workload)의 감소는 달성 가능한 성능 향상(Performance Improvement)을 제한한다.

약한 확장성(Weak Scaling)은 전체 연산 작업 부하가 참여 작업자 수에 비례하여 증가할 때의 분산 성능(Distributed Performance)을 의미한다. 각 가속기는 거의 동일한 로컬 배치 크기(Local Batch Size)를 유지하면서 전역 배치 크기(Global Batch Size)를 증가시킨다. 이러한 접근 방식은 로컬 연산 효율성(Local Computational Efficiency)을 유지하고 전체 처리량(Aggregate Throughput)을 향상시킬 수 있다. 그러나 전역 배치 크기의 증가는 수렴(Convergence)과 일반화(Generalization)에 영향을 미칠 수 있는 최적화 관련 해결 과제(Optimization Challenge)를 발생시킨다.

확장 효율성(Scaling Efficiency)은 추가적인 연산 자원(Computational Resource)이 분산 학습 성능(Distributed Training Performance)에 얼마나 효과적으로 기여하는지를 측정한다. 고정된 작업 부하에서 병렬 가속비(Parallel Speedup)는 단일 장치 실행 시간(Single-device Execution Time)을 분산 실행 시간(Distributed Execution Time)으로 나누어 계산한다. 확장 효율성은 이러한 가속비를 참여 장치 수로 나누어 계산한다. 효율성의 감소는 통신(Communication), 동기화(Synchronization) 또는 기타 시스템 병목현상(System Bottleneck)이 가용 자원의 점점 더 많은 부분을 소비하고 있음을 나타낸다.

통신 오버헤드(Communication Overhead)는 데이터 병렬 시스템(Data Parallel System)이 개별 서버의 범위를 넘어 확장됨에 따라 더욱 중요해진다. 기울기 동기화(Gradient Synchronization)는 참여 가속기 사이에서 상당한 양의 정보를 교환해야 한다. 최적화된 올리듀스 알고리즘(AllReduce Algorithm)은 작업자별 통신량(Per-worker Communication Volume)을 제한할 수 있지만, 클러스터 크기(Cluster Size)가 증가함에 따라 네트워크 지연시간(Network Latency), 네트워크 혼잡(Network Congestion), 토폴로지 제약조건(Topology Constraint)이 더욱 중요해진다. 따라서 효율적인 통신 인프라(Communication Infrastructure)는 지속 가능한 확장(Sustainable Scaling)을 위해 필수적이다.

계층형 통신 아키텍처(Hierarchical Communication Architecture)는 로컬 및 원격 네트워크 역량(Local and Remote Network Capability)의 차이를 활용함으로써 확장성(Scalability)을 향상시킨다. 개별 서버 내부의 가속기는 NVLink 및 NVSwitch와 같은 고속 인터커넥트(High-speed Interconnect)를 통해 기울기 정보(Gradient Information)를 교환할 수 있다. 이후 서버 간 통신(Inter-server Communication)은 InfiniBand 또는 RDMA 지원 이더넷(RDMA-enabled Ethernet)을 사용할 수 있다. 토폴로지 인식 집단 통신 알고리즘(Topology-aware Collective Algorithm)은 불필요한 네트워크 트래픽(Network Traffic)을 최소화하고 전체 통신 효율성(Aggregate Communication Efficiency)을 향상시키는 데 기여한다.

연산(Computation)과 통신(Communication) 사이의 관계는 데이터 병렬 학습의 실질적인 확장 한계(Practical Scaling Limit)를 결정한다. 더 큰 로컬 작업 부하(Local Workload)는 기울기 동기화 요구사항(Gradient Synchronization Requirements)에 비해 더 많은 연산을 제공하므로 가속기 활용률(Accelerator Utilization)을 향상시킬 수 있다. 반대로 지나치게 작은 로컬 배치(Local Batch)는 통신 오버헤드가 전체 반복 시간(Iteration Time)을 지배하도록 만들 수 있다. 기울기 통신(Gradient Communication)과 역전파 연산(Backward Computation)을 중첩하는 방식은 실제로 노출되는 동기화 비용(Exposed Synchronization Cost)을 감소시키는 데 기여한다.

전역 배치 크기 관리(Global Batch Size Management)는 데이터 병렬성을 확장할 때 발생하는 근본적인 최적화 과제(Fundamental Optimization Challenge)이다. 일정한 로컬 배치 크기를 유지하면서 작업자 수를 증가시키면 각 매개변수 갱신(Parameter Update)에 기여하는 샘플 수가 증가한다. 더 큰 배치는 하드웨어 처리량(Hardware Throughput)을 향상시킬 수 있지만, 학습 에포크(Training Epoch)당 최적화 단계(Optimization Step)의 수를 감소시키며 기울기 잡음(Gradient Noise), 수렴 특성(Convergence Characteristics), 모델 일반화(Model Generalization)를 변화시킬 수 있다.

대규모 배치 학습(Large-batch Training)은 연산 자원이 증가함에 따라 학습 효과성(Learning Effectiveness)을 유지하기 위한 적절한 최적화 전략(Optimization Strategy)을 요구한다. 학습률 확장(Learning Rate Scaling), 웜업 스케줄(Warmup Schedule), 적응형 최적화 알고리즘(Adaptive Optimization Algorithm), 기울기 클리핑(Gradient Clipping)은 확장된 배치 구성(Batch Configuration)에서 학습을 안정화하는 데 기여할 수 있다. 그러나 연산 측면에서 효율적인 최대 배치 크기(Maximum Computationally Efficient Batch Size)는 통계적으로 효율적인 배치 크기(Statistically Efficient Batch Size)와 상당한 차이가 있을 수 있다. 따라서 확장 관련 의사결정(Scaling Decision)은 실제 모델 품질(Model Quality)을 고려해야 한다.

메모리 확장성(Memory Scalability)은 전통적인 데이터 병렬 아키텍처(Data Parallel Architecture)에서 각 작업자가 복제된 모델 매개변수(Model Parameters), 기울기(Gradient), 최적화기 상태(Optimizer State)를 유지하기 때문에 제한된다. 가속기를 추가하면 전체 클러스터 메모리(Aggregate Cluster Memory)는 증가하지만, 각 모델 복제본(Model Replica)이 지원할 수 있는 최대 모델 크기(Maximum Model Size)가 자동으로 증가하는 것은 아니다. 완전 샤딩 데이터 병렬성(Fully Sharded Data Parallelism, FSDP)과 무중복 최적화기(Zero Redundancy Optimizer, ZeRO) 기법은 모델 관련 메모리 요구량(Model-related Memory Requirements)을 참여 작업자 사이에 분산함으로써 이러한 한계를 해결한다.

데이터 파이프라인 확장성(Data Pipeline Scalability)은 가속기 클러스터(Accelerator Cluster)의 확장이 전체 데이터 소비율(Aggregate Data Consumption Rate)을 상당히 증가시키기 때문에 매우 중요하다. 분산 저장 시스템(Distributed Storage System), 병렬 데이터 로더(Parallel Data Loader), 데이터세트 샤딩(Dataset Sharding), 캐싱(Caching), 비동기식 전처리(Asynchronous Preprocessing)는 충분한 속도로 학습 샘플을 공급해야 한다. 불충분한 저장장치 대역폭(Storage Bandwidth) 또는 CPU 전처리 용량(CPU Preprocessing Capacity)은 고가의 가속기를 유휴 상태(Idle State)로 만들 수 있으며, 분산 학습의 경제적 이점(Economic Benefit)을 크게 감소시킨다.

작업 부하 균형화(Workload Balancing)는 데이터 병렬 학습이 이기종 연산 환경(Heterogeneous Computational Environment)으로 확장됨에 따라 더욱 어려워진다. 가속기 성능(Accelerator Performance)의 차이, 가변적인 시퀀스 길이(Variable Sequence Length), 데이터 전처리 복잡도(Data Preprocessing Complexity), 네트워크 상태(Network Condition)는 지연 작업자 현상(Straggler Effect)을 발생시킬 수 있다. 동적 배치 처리(Dynamic Batching), 길이 인식 샘플링(Length-aware Sampling), 작업 부하 인식 스케줄링(Workload-aware Scheduling), 최적화된 자원 할당(Optimized Resource Allocation)은 실행 불균형(Execution Imbalance)을 감소시키고 전체 분산 학습 효율성(Distributed Training Efficiency)을 향상시키는 데 기여한다.

결함 허용성(Fault Tolerance)은 클러스터 크기가 증가함에 따라 개별 하드웨어 장애(Hardware Failure) 또는 통신 장애(Communication Failure)의 발생 확률이 증가하기 때문에 대규모 환경에서 필수적이다. 분산 체크포인팅(Distributed Checkpointing), 자동화된 장애 감지(Automated Failure Detection), 탄력적 작업자 관리(Elastic Worker Management), 효율적인 복구 메커니즘(Recovery Mechanism)은 이미 수행된 연산 진행 상태(Computational Progress)의 손실을 최소화하는 데 기여한다. 신뢰성 높은 확장(Reliable Scaling)을 위해서는 체크포인트 생성 빈도(Checkpoint Frequency), 저장장치 오버헤드(Storage Overhead), 복구 시간(Recovery Time), 학습 작업 부하 중단에 따른 운영 비용(Operational Cost) 사이의 균형을 유지해야 한다.

하이브리드 병렬성(Hybrid Parallelism)은 데이터 병렬성을 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 전문가 병렬성(Expert Parallelism), 분산 메모리 최적화(Distributed Memory Optimization)와 결합함으로써 데이터 병렬성의 확장 범위를 확대한다. 이러한 접근 방식은 초대규모 신경망(Extremely Large Neural Network)을 여러 가속기 그룹에 걸쳐 분할하는 동시에 여러 모델 그룹(Model Group)이 서로 다른 학습 샘플을 처리할 수 있도록 한다. 적절한 병렬성 차원(Parallelism Dimension)을 선택하기 위해서는 모델 아키텍처(Model Architecture), 메모리 용량(Memory Capacity), 통신 토폴로지(Communication Topology)를 신중하게 고려해야 한다.

경제적 확장성(Economic Scalability)은 가속기 수의 증가가 반드시 전체 학습 비용(Total Training Expenditure)의 감소로 이어지는 것은 아니므로 연산 성능(Computational Performance)과 함께 평가해야 한다. 하드웨어 활용률(Hardware Utilization), 가속기 사용 시간(Accelerator-hours), 네트워크 인프라 비용(Network Infrastructure Cost), 에너지 소비량(Energy Consumption), 목표 정확도 도달 시간(Time to Target Accuracy)은 분산 학습의 실제 경제적 효율성(Economic Efficiency)을 결정한다. 성능 벤치마킹(Performance Benchmarking)은 허용 가능한 전체 운영 비용(Total Operational Cost)으로 요구되는 모델 품질을 달성할 수 있는 시스템 구성(Configuration)을 식별해야 한다.

궁극적으로 데이터 병렬성 확장(Scaling Data Parallelism)은 연산 하드웨어(Computational Hardware), 통신 인프라(Communication Infrastructure), 분산 학습 알고리즘(Distributed Learning Algorithm), 메모리 관리(Memory Management), 데이터 엔지니어링(Data Engineering) 전반에 걸친 조정된 최적화(Coordinated Optimization)를 요구한다. 성공적인 확장(Successful Scaling)은 단순히 참여 가속기 수에 의해 정의되는 것이 아니라, 점차 대규모화되는 인공지능 시스템(AI System) 전반에서 예측 가능한 수렴(Predictable Convergence), 신뢰성 높은 실행(Reliable Execution), 효율적인 자원 활용(Efficient Resource Utilization), 경제적으로 지속 가능한 학습 성능(Economically Sustainable Training Performance)을 달성할 수 있는 능력에 의해 결정된다.
