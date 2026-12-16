**Volume 06. AI Systems and Infrastructure**

# 07. Model Parallelism

## 07.00 Model Parallelism Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

![](images/image2.png){width="7.268055555555556in" height="4.845138888888889in"}

모델 병렬성(Model Parallelism)은 신경망(Neural Network)을 여러 연산 장치에 분할하여 개별 가속기(Accelerator)의 메모리 및 처리 능력 한계를 극복할 수 있도록 하는 분산 컴퓨팅(Distributed Computing) 전략이다. 전체 모델을 여러 장치에 복제하는 데이터 병렬성(Data Parallelism)과 달리, 모델 병렬성은 모델 아키텍처(Model Architecture), 매개변수(Parameter), 연산 작업(Computational Operation)을 상호 연결된 처리 장치에 분산한다.

모델 병렬성(Model Parallelism)의 근본적인 필요성은 현대 신경망의 급격한 규모 증가에서 비롯된다. 대규모 언어 모델(Large Language Model, LLM), 멀티모달 기반 모델(Multimodal Foundation Model), 고도화된 생성형 아키텍처(Generative Architecture)는 단일 GPU에서 제공할 수 있는 용량을 초과하는 메모리를 요구하는 경우가 많다. 모델 병렬성은 연산 책임과 메모리 요구사항을 여러 가속기에 분산함으로써 이러한 한계를 해결한다.

신경망 학습(Neural Network Training)에는 모델 매개변수(Model Parameter)뿐만 아니라 기울기(Gradient), 최적화기 상태(Optimizer State), 중간 활성화(Intermediate Activation), 임시 연산 버퍼(Temporary Computational Buffer)를 위한 메모리가 필요하다. 모델의 복잡성이 증가함에 따라 이러한 요구사항은 매개변수 자체가 차지하는 메모리 용량을 크게 초과할 수 있다. 모델 분할(Model Partitioning)은 분산 메모리 활용(Distributed Memory Utilization)을 가능하게 하여 기존에는 불가능했던 학습 구성을 기술적으로 실현할 수 있도록 한다.

모델 병렬성의 기본 원리는 연산 그래프(Computational Graph)를 상호 연결된 여러 분할 영역(Partition)으로 분해하는 것이다. 각 분할 영역은 지정된 수학적 연산의 부분집합을 실행하면서 다른 분할 영역과 중간 결과(Intermediate Result)를 교환한다. 분산 연산 그래프(Distributed Computational Graph)는 순전파(Forward Propagation)와 역전파(Backward Propagation) 과정 전체에서 원래 신경망의 수학적 관계와 의존성(Dependency)을 유지해야 한다.

순전파(Forward Propagation) 과정에서 입력 정보는 모델 아키텍처에 따라 분산된 연산 영역을 통과한다. 하나의 장치에서 생성된 중간 활성화(Intermediate Activation)는 다른 장치의 입력으로 사용될 수 있다. 역전파(Backward Propagation) 과정에서는 기울기(Gradient)가 해당 의존성의 역순으로 전달되며, 이를 통해 각 처리 장치가 자신에게 할당된 모델 매개변수에 대한 기울기를 계산할 수 있다.

모델 분할(Model Partitioning)은 다양한 연산 세분성(Computational Granularity) 수준에서 수행될 수 있다. 계층 수준 분할(Layer-Level Partitioning)은 완전한 신경망 계층을 서로 다른 장치에 할당하는 반면, 연산 수준 분할(Operation-Level Partitioning)은 개별 수학적 연산을 여러 가속기에 분산한다. 적절한 세분성은 모델 아키텍처, 가용 메모리(Available Memory), 연산 집약도(Computational Intensity), 통신 인프라(Communication Infrastructure)의 특성에 따라 결정된다.

텐서 병렬성(Tensor Parallelism)은 대규모 텐서(Tensor)와 행렬 연산(Matrix Operation)을 여러 장치에 분산하는 세분화된 접근 방식이다. 개별 가속기는 부분 결과(Partial Result)를 계산하고, 이후 통신 연산(Communication Operation)을 통해 이러한 결과를 결합한다. 이러한 접근 방식은 대규모 어텐션 투영(Attention Projection), 임베딩 행렬(Embedding Matrix), 순방향 신경망(Feedforward Neural Network) 구성요소를 포함하는 트랜스포머 아키텍처(Transformer Architecture)에 특히 효과적이다.

파이프라인 병렬성(Pipeline Parallelism)은 순차적인 신경망 계층 그룹을 여러 연산 단계(Computational Stage)에 분산한다. 각 단계는 자신에게 할당된 모델의 일부를 처리하고 중간 활성화(Intermediate Activation)를 다음 단계로 전달한다. 학습 배치(Training Batch)를 더 작은 마이크로배치(Microbatch)로 분할하면 여러 단계가 동시에 작동할 수 있으며, 이를 통해 유휴 시간(Idle Time)을 감소시키고 전체 가속기 활용률(Accelerator Utilization)을 향상시킬 수 있다.

전문가 병렬성(Expert Parallelism)은 특화된 연산 모듈(Specialized Computational Module)을 포함하는 아키텍처, 특히 전문가 혼합 모델(Mixture of Experts, MoE)로 모델 분할의 개념을 확장한다. 서로 다른 전문가(Expert)는 각각 다른 장치에 할당되며, 라우팅 메커니즘(Routing Mechanism)은 개별 입력 토큰(Input Token)을 처리할 전문가를 결정한다. 이러한 아키텍처는 모든 연산에 전체 모델 매개변수를 참여시키지 않고도 총 매개변수 용량(Parameter Capacity)을 증가시킬 수 있다.

하이브리드 병렬성(Hybrid Parallelism)은 여러 분산 컴퓨팅 전략을 하나의 통합 학습 아키텍처(Unified Training Architecture) 내에서 결합한다. 텐서 병렬성(Tensor Parallelism)은 개별 계층을 분산하고, 파이프라인 병렬성(Pipeline Parallelism)은 순차적인 계층 그룹을 분산하며, 데이터 병렬성(Data Parallelism)은 분산된 모델 인스턴스(Model Instance)를 복제할 수 있다. 전문가 병렬성(Expert Parallelism)은 희소 활성화 신경망 아키텍처(Sparsely Activated Neural Network Architecture)에 추가적인 확장성(Scalability) 차원을 제공할 수 있다.

통신 오버헤드(Communication Overhead)는 모델 병렬성에서 가장 중요한 기술적 과제 중 하나이다. 분산 연산(Distributed Computation)은 중간 활성화, 기울기 또는 부분적인 수학적 연산 결과를 가속기 사이에서 빈번하게 전송해야 한다. 통신 지연시간(Communication Latency)과 대역폭(Bandwidth)의 한계는 연산 효율성(Computational Efficiency)을 저하시킬 수 있으며, 특히 빈번한 동기화(Synchronization)가 독립적으로 수행될 수 있는 처리 작업을 중단시키는 경우 그 영향이 더욱 커진다.

고속 인터커넥트 기술(High-Speed Interconnect Technology)은 효율적인 모델 병렬성을 지원하는 데 핵심적인 역할을 수행한다. NVLink, NVSwitch, 인피니밴드(InfiniBand), 원격 직접 메모리 접근(Remote Direct Memory Access, RDMA)은 연산 장치 사이에서 대량의 정보를 전송하기 위한 메커니즘을 제공한다. 효과적인 시스템 설계(System Design)는 통신 집약적인 분할 영역(Communication-Intensive Partition)을 충분한 대역폭과 최소한의 지연시간을 제공하는 네트워크 영역(Network Domain)에 배치한다.

부하 균형(Load Balancing)은 분산 모델 실행(Distributed Model Execution)을 위한 또 다른 기본 요구사항이다. 개별 장치에 동일한 수의 매개변수 또는 계층을 할당한다고 해서 반드시 동일한 연산 작업량(Computational Workload)이 발생하는 것은 아니다. 효율적인 모델 분할 전략(Model Partitioning Strategy)을 결정할 때는 수학적 복잡성(Mathematical Complexity), 활성화 메모리(Activation Memory), 통신 요구사항(Communication Requirement), 실행 시간(Execution Time)의 차이를 종합적으로 고려해야 한다.

메모리 최적화 기술(Memory Optimization Technique)은 개별 연산 분할 영역에서 요구되는 자원을 감소시킴으로써 모델 병렬성을 보완한다. 활성화 체크포인팅(Activation Checkpointing), 혼합 정밀도 연산(Mixed-Precision Computation), 최적화기 상태 샤딩(Optimizer State Sharding), 선택적 재연산(Selective Recomputation)은 더욱 효율적인 메모리 활용을 가능하게 한다. 그러나 메모리 절감이 추가적인 연산 또는 통신 오버헤드를 발생시킬 수 있으므로 이러한 기술들은 신중하게 조율되어야 한다.

모델 병렬성은 대규모 추론(Large-Scale Inference)에서도 동일하게 중요하며, 분산 실행(Distributed Execution)을 통해 기반 모델(Foundation Model)이 여러 가속기에서 작동할 수 있도록 한다. 그러나 추론 과정에서는 응답 지연시간(Response Latency), 토큰 생성 속도(Token Generation Speed), 동시 요청 처리(Concurrent Request Handling), 키-값 캐시 관리(Key-Value Cache Management)와 관련된 별도의 요구사항이 발생한다. 따라서 학습 중심의 분할 전략(Training-Oriented Partitioning Strategy)은 운영 환경의 추론 시스템(Production Inference System)에 적합하도록 수정될 필요가 있다.

모델 병렬성의 효과는 확장성(Scalability), 가속기 활용률(Accelerator Utilization), 메모리 효율성(Memory Efficiency), 통신 오버헤드(Communication Overhead), 연산 처리량(Computational Throughput), 운영 비용(Operational Cost)을 통해 평가된다. 가속기의 수를 증가시킨다고 해서 자동으로 비례적인 성능 향상이 이루어지는 것은 아니다. 성공적인 확장(Scaling)을 위해서는 신경망 아키텍처(Neural Network Architecture), 분산 실행 소프트웨어(Distributed Execution Software), 물리적 컴퓨팅 인프라(Physical Computing Infrastructure) 사이의 체계적인 조율이 필요하다.

인공지능(Artificial Intelligence)이 조 단위 매개변수 모델(Trillion-Parameter Model)로 발전함에 따라 모델 병렬성은 초대규모 AI 인프라(Hyperscale AI Infrastructure)의 핵심 기반 구성요소가 된다. 그 중요성은 개별 가속기의 메모리 한계를 극복하는 것을 넘어 대규모 이기종 시스템(Heterogeneous System) 전체에서 조율된 연산(Coordinated Computation)을 가능하게 하는 데 있다. 이러한 기초 원리에 대한 이해는 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 전문가 병렬성(Expert Parallelism), 하이브리드 병렬성(Hybrid Parallelism) 아키텍처를 이해하기 위한 기반을 형성한다.

## 07.01 Tensor Parallelism

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

텐서 병렬성(Tensor Parallelism)은 개별 텐서(Tensor)와 수학적 연산(Mathematical Operation)을 여러 연산 장치에 분산하는 세분화된 모델 병렬성(Model Parallelism) 기술이다. 완전한 신경망 계층(Neural Network Layer)을 서로 다른 가속기에 할당하는 대신, 텐서 병렬성은 각 계층의 내부 연산을 분할하여 여러 장치가 하나의 수학적 연산을 실행하는 과정에 동시에 참여할 수 있도록 한다.

텐서 병렬성의 근본적인 필요성은 현대 신경망(Neural Network)의 차원(Dimensionality)이 지속적으로 증가하는 데서 비롯된다. 대규모 트랜스포머 아키텍처(Transformer Architecture)는 상당한 메모리 용량(Memory Capacity)과 연산 자원(Computational Resource)을 요구하는 가중치 행렬(Weight Matrix), 어텐션 투영(Attention Projection), 순방향 신경망(Feedforward Neural Network)을 포함한다. 이러한 구조를 여러 가속기에 분할하면 개별 장치의 자원 요구사항을 감소시키면서 조율된 병렬 실행(Coordinated Parallel Execution)을 가능하게 한다.

행렬 곱셈(Matrix Multiplication)은 텐서 병렬성의 수학적 기반을 제공한다. 대규모 가중치 행렬(Weight Matrix)은 여러 GPU에 분산되는 작은 부분 행렬(Submatrix)로 분할될 수 있다. 각 GPU는 자신에게 할당된 분할 영역(Partition)과 해당 입력 정보를 사용하여 행렬 곱셈을 수행한다. 이렇게 생성된 부분 출력(Partial Output)은 후속 연산 작업의 요구사항에 따라 결합되거나 분산된 형태(Distributed Form)로 유지된다.

열 병렬성(Column Parallelism)은 가중치 행렬을 출력 차원(Output Dimension)을 기준으로 분할하여 개별 장치가 공유된 입력 정보를 사용해 서로 다른 출력 특징(Output Feature)의 부분집합을 계산할 수 있도록 한다. 각 가속기는 자신에게 할당된 열(Column)만 저장하고 이에 대응하는 출력 분할 영역(Output Partition)을 생성한다. 후속 계층의 구조에 따라 이러한 분할 영역은 분산된 상태로 유지되거나 전체 수집(AllGather) 통신 연산을 통해 재구성될 수 있다.

행 병렬성(Row Parallelism)은 가중치 행렬을 입력 차원(Input Dimension)을 기준으로 분할하여 가중치 행렬과 이에 대응하는 입력 특징(Input Feature)을 여러 가속기에 분산한다. 각 장치는 최종 출력에 대한 부분 기여분(Partial Contribution)을 계산한다. 이러한 기여분은 후속 신경망 연산에서 수학적으로 일관된 결과를 생성하기 위해 전체 축약(AllReduce) 또는 축약 분산(ReduceScatter)과 같은 축약 연산(Reduction Operation)을 통해 결합되어야 한다.

트랜스포머 아키텍처(Transformer Architecture)는 반복적인 행렬 곱셈 연산을 포함하는 연산 구조로 인해 텐서 병렬성에 특히 적합하다. 다중 헤드 어텐션 메커니즘(Multi-Head Attention Mechanism)은 어텐션 헤드(Attention Head)를 여러 가속기에 분산할 수 있으며, 순방향 신경망(Feedforward Neural Network)은 중간 특징 차원(Intermediate Feature Dimension)을 분할할 수 있다. 이러한 구성은 동기화(Synchronization)가 필요해지기 전까지 트랜스포머 연산의 상당 부분을 독립적으로 실행할 수 있도록 한다.

트랜스포머의 어텐션 메커니즘(Attention Mechanism) 내부에서 질의(Query), 키(Key), 값(Value)의 투영 행렬(Projection Matrix)은 여러 장치에 분할될 수 있다. 각 가속기는 자신에게 할당된 어텐션 헤드를 처리하고 지역 어텐션 출력(Local Attention Output)을 계산한다. 생성된 표현(Representation)은 분산 출력 투영(Distributed Output Projection)을 통해 결합된다. 그룹화 질의 어텐션(Grouped-Query Attention, GQA)과 다중 질의 어텐션(Multi-Query Attention, MQA)은 키-값 헤드(Key-Value Head)를 균등하게 분할할 수 없는 경우 추가적인 조율을 요구할 수 있다.

순방향 신경망(Feedforward Neural Network)은 일반적으로 은닉 표현(Hidden Representation)을 더 큰 중간 차원(Intermediate Dimension)을 통해 변환하는 확장(Expansion) 및 축소(Contraction) 연산을 포함한다. 텐서 병렬성은 열 병렬 확장(Column-Parallel Expansion)과 행 병렬 축소(Row-Parallel Contraction)를 결합하여 중간 활성화(Intermediate Activation)가 분산된 상태로 유지되도록 할 수 있다. 이러한 조율된 구성은 원래 신경망 계층의 수학적 기능을 유지하면서 불필요한 통신을 감소시킨다.

집합 통신 연산(Collective Communication Operation)은 텐서 병렬 실행(Tensor Parallel Execution)의 필수 구성요소이다. 전체 축약(AllReduce)은 참여 장치 전체의 부분 수치 결과를 결합하고, 전체 수집(AllGather)은 분산된 텐서 분할 영역을 재구성하며, 축약 분산(ReduceScatter)은 결과의 축약과 재분산을 동시에 수행한다. 학습과 추론 과정에서 개별 트랜스포머 계층 내부의 통신이 빈번하게 발생하므로 효율적인 집합 통신 구현(Collective Implementation)은 전체 시스템 성능에 직접적인 영향을 미친다.

고속 인터커넥트 인프라(High-Speed Interconnect Infrastructure)는 텐서 병렬성의 실질적인 확장성(Scalability)을 결정한다. NVLink와 NVSwitch 같은 기술은 가속기 사이에서 고대역폭 통신(High-Bandwidth Communication)을 제공하며, 인피니밴드(InfiniBand)와 원격 직접 메모리 접근(Remote Direct Memory Access, RDMA)은 연산 노드(Computing Node) 사이의 분산 통신을 지원한다. 텐서 병렬 그룹(Tensor-Parallel Group)은 통신 지연시간(Communication Latency)과 동기화 오버헤드(Synchronization Overhead)를 최소화하기 위해 일반적으로 긴밀하게 상호 연결된 하드웨어 영역에 배치된다.

분산 학습(Distributed Training) 과정에서 텐서 병렬성은 모델 매개변수(Model Parameter)와 이에 관련된 기울기 연산(Gradient Computation)을 참여 장치 전체에 분할한다. 순전파(Forward Propagation)는 분산된 중간 표현(Distributed Intermediate Representation)을 생성하며, 역전파(Backward Propagation)는 해당 수학적 의존성(Mathematical Dependency)을 통해 기울기를 계산한다. 통신 연산은 분산된 기울기 기여분(Gradient Contribution)이 전체 모델의 최적화 목표(Optimization Objective)와 일관성을 유지하도록 보장한다.

메모리 효율성(Memory Efficiency)은 텐서 병렬성의 주요 장점으로, 각 가속기가 분할된 모델 매개변수와 관련 연산 상태(Computational State)의 일부만 저장하기 때문에 실현된다. 그러나 모든 메모리 할당(Memory Allocation)이 장치 수에 비례하여 감소하는 것은 아니다. 복제된 활성화(Replicated Activation), 통신 버퍼(Communication Buffer), 정규화 매개변수(Normalization Parameter), 임시 텐서(Temporary Tensor)는 추가적인 메모리 요구사항을 발생시킬 수 있으므로 시스템 설계 과정에서 반드시 고려되어야 한다.

시퀀스 병렬성(Sequence Parallelism)은 선택된 활성화 텐서(Activation Tensor)를 시퀀스 차원(Sequence Dimension)을 기준으로 분산함으로써 텐서 병렬성을 보완한다. 계층 정규화(Layer Normalization)와 드롭아웃(Dropout) 같은 연산은 모든 참여 장치에 중복된 활성화 복사본을 유지하는 대신 서로 다른 시퀀스 분할 영역(Sequence Partition)에서 실행될 수 있다. 이러한 접근 방식은 특히 대규모 배치 크기(Batch Size) 또는 확장된 문맥 길이(Context Length)를 사용하는 트랜스포머 모델의 학습 과정에서 메모리 효율성을 향상시킨다.

텐서 병렬성은 모델 가중치(Model Weight)와 연산 작업을 여러 가속기에 분산함으로써 대규모 추론(Large-Scale Inference)도 지원한다. 그러나 자기회귀 생성(Autoregressive Generation) 과정에서는 빈번한 동기화가 토큰 생성 지연시간(Token Generation Latency)에 상당한 영향을 미칠 수 있다. 효율적인 추론을 위해서는 가중치 분산(Weight Distribution), 메모리 대역폭(Memory Bandwidth), 키-값 캐시 배치(Key-Value Cache Placement), 집합 통신(Collective Communication), 개별 디코딩 연산(Decoding Operation)의 연산 특성 사이에서 균형을 유지해야 한다.

텐서 병렬성 차수(Tensor Parallelism Degree)는 분할된 연산의 실행에 참여하는 가속기의 수를 결정한다. 이러한 차수를 증가시키면 개별 장치의 매개변수 저장 용량(Parameter Storage)은 감소하지만 통신 오버헤드가 증가하고 지역 행렬 차원(Local Matrix Dimension)이 감소할 수 있다. 지나치게 작은 연산 분할 영역은 가속기 효율성(Accelerator Efficiency)을 저하시킬 수 있으므로 최적의 텐서 병렬성은 모델 차원(Model Dimension), 하드웨어 토폴로지(Hardware Topology), 수치 정밀도(Numerical Precision), 작업부하 특성(Workload Characteristic)에 따라 결정된다.

분산 AI 프레임워크(Distributed AI Framework)는 장치 메시(Device Mesh), 텐서 배치 정책(Tensor Placement Policy), 통신 라이브러리(Communication Library), 병렬 실행 전략(Parallel Execution Strategy)을 통해 텐서 병렬성을 구현하기 위한 메커니즘을 제공한다. Megatron-LM, PyTorch Distributed Tensor, NVIDIA NCCL과 같은 기술은 조율된 텐서 분할(Tensor Partitioning)과 집합 통신을 지원한다. 이러한 메커니즘은 구현을 단순화하지만 수치적 정확성(Numerical Correctness)과 연산 효율성(Computational Efficiency)을 유지하기 위해 신중한 구성이 필요하다.

초대규모 환경(Hyperscale)에서 텐서 병렬성은 다차원 분산 아키텍처(Multidimensional Distributed Architecture)를 구축하기 위해 파이프라인 병렬성(Pipeline Parallelism), 데이터 병렬성(Data Parallelism), 전문가 병렬성(Expert Parallelism)과 빈번하게 결합된다. 텐서 병렬성은 개별 계층 내부에서 세분화된 연산 분산(Fine-Grained Computational Distribution)을 제공하며, 상호 보완적인 전략들은 모델 확장성의 다른 차원들을 해결한다. 텐서 병렬성의 효과적인 구현은 지속적으로 대형화되는 기반 모델(Foundation Model)을 학습하고 배포하기 위한 필수적인 기술적 기반을 형성한다.

## 07.02 Pipeline Parallelism

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

파이프라인 병렬성(Pipeline Parallelism)은 순차적인 신경망 계층(Neural Network Layer) 그룹을 여러 연산 장치에 분산하는 모델 병렬성(Model Parallelism) 기술이다. 각 장치는 모델의 지정된 부분을 실행하며, 정보가 흐르는 연산 파이프라인(Computational Pipeline)을 형성한다. 이러한 아키텍처는 대규모 신경망이 개별 가속기(Accelerator)의 메모리 한계를 극복하여 작동할 수 있도록 하면서 여러 단계에서의 동시 처리(Concurrent Processing)를 지원한다.

파이프라인 병렬성의 근본적인 필요성은 현대 신경망 아키텍처(Neural Network Architecture)의 깊이(Depth)와 복잡성(Complexity)이 지속적으로 증가하는 데서 비롯된다. 대규모 트랜스포머 모델(Transformer Model)은 수많은 순차적 계층(Sequential Layer)을 포함하며, 이러한 계층의 전체 메모리 요구사항은 개별 GPU의 용량을 초과할 수 있다. 이러한 계층을 여러 가속기에 분산하면 훨씬 더 큰 규모의 인공지능 모델(Artificial Intelligence Model)을 구축하고 학습하며 배포할 수 있다.

연산 파이프라인(Computational Pipeline)은 상호 연결된 여러 단계(Stage)로 구성되며, 각 단계는 하나 이상의 신경망 계층을 포함한다. 첫 번째 단계는 입력 데이터(Input Data)를 수신하고 중간 활성화(Intermediate Activation)를 생성하여 다음 단계로 전달한다. 이러한 과정은 마지막 단계에서 모델 출력(Model Output)이 생성될 때까지 지속된다. 각 단계는 자신에게 할당된 매개변수(Parameter), 연산 자원(Computational Resource), 관련 실행 상태(Execution State)를 유지한다.

단순 모델 분할(Naive Model Partitioning)은 순차적 의존성(Sequential Dependency)으로 인해 모든 가속기가 단일 배치(Batch)를 동시에 처리할 수 없으므로 상당한 비효율성을 발생시킨다. 하나의 단계가 연산을 수행하는 동안 다른 단계들은 중간 결과(Intermediate Result)를 기다리면서 유휴 상태(Idle State)에 머무를 수 있다. 파이프라인 병렬성은 입력 작업부하(Input Workload)의 서로 다른 부분이 여러 단계에서 동시에 처리될 수 있도록 하는 스케줄링 메커니즘(Scheduling Mechanism)을 도입하여 이러한 한계를 해결한다.

마이크로배치 처리(Microbatching)는 파이프라인 효율성(Pipeline Efficiency)을 향상시키기 위한 기본적인 메커니즘이다. 하나의 학습 배치(Training Batch)는 마이크로배치(Microbatch)라고 불리는 더 작은 연산 단위(Computational Unit)로 분할되며, 이러한 단위는 순차적으로 파이프라인에 입력된다. 첫 번째 단계가 새로운 마이크로배치를 처리하는 동안 후속 단계들은 이전 마이크로배치를 처리한다. 이러한 중첩 실행(Overlapping Execution)은 가속기 활용률(Accelerator Utilization)을 향상시키고 연산 의존성으로 인해 대기하는 시간의 비율을 감소시킨다.

파이프라인 버블(Pipeline Bubble)은 연산 단계가 입력 활성화(Incoming Activation) 또는 기울기(Gradient)를 기다리는 동안 발생하는 유휴 시간(Idle Period)을 의미한다. 이러한 시간은 일반적으로 파이프라인 초기화(Pipeline Initialization), 종료(Termination), 순전파와 역전파 연산 사이의 전환(Transition) 과정에서 발생한다. 파이프라인 단계 수에 비해 마이크로배치의 수를 증가시키면 일반적으로 버블 오버헤드(Bubble Overhead)가 감소하지만, 지나치게 작은 마이크로배치는 연산 효율성(Computational Efficiency)을 저하시킬 수 있다.

파이프라인 스케줄링(Pipeline Scheduling)은 분산된 단계 전체에서 순전파(Forward Propagation)와 역전파(Backward Propagation) 연산이 실행되는 순서를 결정한다. GPipe 스케줄링 방식(GPipe Scheduling Approach)은 역전파를 시작하기 전에 모든 마이크로배치에 대한 순전파를 수행한다. 이러한 전략은 비교적 단순한 실행 모델(Execution Model)을 제공하지만, 수많은 마이크로배치의 중간 활성화를 저장해야 하므로 메모리 사용량(Memory Consumption)이 상당히 증가할 수 있다.

순전파-역전파 교대 스케줄링(One-Forward-One-Backward Scheduling) 전략은 일반적으로 1F1B라고 불리며, 초기 파이프라인 준비 기간(Pipeline Warm-Up Period) 이후 순전파와 역전파 연산을 교대로 수행한다. 이러한 구성은 역전파 처리를 기다리는 중간 활성화의 수를 감소시키고, 모든 순전파 연산을 먼저 완료하는 스케줄링 방식과 비교하여 메모리 효율성(Memory Efficiency)을 향상시킨다. 그 효과는 단계 균형(Stage Balance), 마이크로배치 구성(Microbatch Configuration), 통신 성능(Communication Performance)에 따라 달라진다.

인터리브 파이프라인 병렬성(Interleaved Pipeline Parallelism)은 서로 연속되지 않는 여러 모델 분할 영역(Model Partition)을 개별 물리적 가속기(Physical Accelerator)에 할당함으로써 스케줄링 유연성(Scheduling Flexibility)을 더욱 향상시킨다. 이러한 가상 파이프라인 단계(Virtual Pipeline Stage)는 모델의 서로 다른 부분에 대한 연산이 교차 실행될 수 있도록 한다. 인터리빙(Interleaving)은 파이프라인 버블 오버헤드를 감소시킬 수 있지만, 통신 빈도(Communication Frequency)를 증가시키고 분산 실행 스케줄링(Distributed Execution Scheduling)에 추가적인 복잡성을 발생시킬 수 있다.

파이프라인 병렬성에서의 통신(Communication)은 주로 순전파 과정에서 중간 활성화를 전송하고 역전파 과정에서 활성화 기울기(Activation Gradient)를 전송하는 작업으로 구성된다. 개별 계층 내부에서 빈번하게 집합 통신(Collective Communication)을 요구하는 텐서 병렬성(Tensor Parallelism)과 달리, 파이프라인 병렬성은 일반적으로 인접한 단계 사이의 점대점 통신(Point-to-Point Communication)에 의존한다. 이러한 특성으로 인해 파이프라인 병렬성은 여러 연산 노드(Computing Node)에 걸쳐 모델을 분산하는 데 적합할 수 있다.

부하 균형(Load Balancing)은 전체 파이프라인 처리량(Pipeline Throughput)이 가장 느린 연산 단계에 의해 제한되기 때문에 필수적이다. 각 가속기에 동일한 수의 신경망 계층을 할당한다고 해서 반드시 균형 잡힌 실행 시간(Execution Time)이 보장되는 것은 아니다. 적절한 파이프라인 분할 경계(Pipeline Partition Boundary)를 결정할 때는 어텐션 복잡성(Attention Complexity), 임베딩 연산(Embedding Operation), 활성화 크기(Activation Size), 하드웨어 성능(Hardware Capability)의 차이를 종합적으로 고려해야 한다.

파이프라인 단계 내부의 메모리 관리(Memory Management)는 모델 매개변수(Model Parameter), 최적화기 상태(Optimizer State), 기울기(Gradient), 중간 활성화(Intermediate Activation), 통신 버퍼(Communication Buffer) 사이의 신중한 조율을 요구한다. 활성화 체크포인팅(Activation Checkpointing)은 역전파 과정에서 중간 결과를 선택적으로 재연산(Recomputation)함으로써 메모리 사용량을 감소시킬 수 있다. 이러한 메모리 절감과 추가 연산 사이의 상충관계(Trade-off)는 선택된 파이프라인 스케줄링 전략과 함께 평가되어야 한다.

기울기 누적(Gradient Accumulation)은 여러 마이크로배치가 하나의 최적화 단계(Optimization Step)에 기여할 수 있도록 한다. 각 파이프라인 단계는 자신에게 할당된 매개변수와 관련된 기울기를 누적한 후 해당 매개변수 갱신(Parameter Update)을 수행한다. 동기식 스케줄링 전략(Synchronous Scheduling Strategy)은 하나의 최적화 단계 내에서 모든 마이크로배치가 일관된 매개변수 버전(Parameter Version)을 사용하도록 유지하는 반면, 비동기식 접근 방식(Asynchronous Approach)은 가중치 노후화(Weight Staleness)와 학습 안정성(Training Stability)을 관리하기 위한 별도의 메커니즘을 요구할 수 있다.

파이프라인 병렬성은 모델 계층을 여러 가속기에 분산함으로써 대규모 추론(Large-Scale Inference)도 지원한다. 동시 추론 요청(Concurrent Inference Request)은 서로 다른 파이프라인 단계에서 처리될 수 있으며, 이를 통해 전체 서빙 처리량(Aggregate Serving Throughput)을 향상시킬 수 있다. 그러나 개별 요청은 여전히 순차적인 모델 분할 영역을 통과해야 하므로 통신 지연시간(Communication Latency), 요청 스케줄링(Request Scheduling), 자기회귀 토큰 의존성(Autoregressive Token Dependency)은 운영 환경의 추론 시스템(Production Inference System)에서 중요한 고려사항이 된다.

하이브리드 분산 아키텍처(Hybrid Distributed Architecture)는 파이프라인 병렬성을 텐서 병렬성(Tensor Parallelism), 데이터 병렬성(Data Parallelism), 전문가 병렬성(Expert Parallelism)과 빈번하게 결합한다. 텐서 병렬성은 개별 계층 내부의 연산을 분산하는 반면, 파이프라인 병렬성은 계층 그룹을 여러 단계에 분산한다. 데이터 병렬성은 분산된 모델 인스턴스(Distributed Model Instance)를 복제함으로써 각 가속기가 전체 신경망을 저장하지 않고도 추가적인 학습 처리량(Training Throughput)을 확보할 수 있도록 한다.

파이프라인 병렬성의 효과는 연산 처리량(Computational Throughput), 가속기 활용률(Accelerator Utilization), 파이프라인 버블 비율(Pipeline Bubble Ratio), 최대 메모리 사용량(Peak Memory Consumption), 통신 오버헤드(Communication Overhead), 종단 간 실행 지연시간(End-to-End Execution Latency)을 통해 평가된다. 최적의 구성(Optimal Configuration)은 모델 아키텍처, 마이크로배치 크기(Microbatch Size), 파이프라인 깊이(Pipeline Depth), 하드웨어 토폴로지(Hardware Topology), 작업부하 특성(Workload Characteristic)에 따라 결정된다. 파이프라인 깊이를 증가시킨다고 해서 반드시 비례적인 성능 향상이 보장되는 것은 아니다.

초대규모 환경(Hyperscale)에서 파이프라인 병렬성은 수천억 또는 수조 개의 매개변수를 포함하는 모델을 학습하고 배포하기 위한 필수적인 아키텍처 기반(Architectural Foundation)을 제공한다. 그 중요성은 메모리 요구사항을 분산하는 것을 넘어 상호 연결된 가속기 클러스터(Accelerator Cluster) 전체에서 연산을 조율하는 데 있다. 효과적인 파이프라인 설계(Pipeline Design)는 순차적인 신경망 의존성(Sequential Neural Network Dependency)을 확장 가능한 분산 실행(Scalable Distributed Execution)으로 전환하면서 연산 효율성(Computational Efficiency), 통신 비용(Communication Cost), 운영 신뢰성(Operational Reliability) 사이의 균형을 유지한다.

## 07.03 Expert Parallelism

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

전문가 병렬성(Expert Parallelism)은 전문가(Expert)라고 불리는 독립적인 신경망 모듈(Neural Network Module)을 여러 연산 장치에 분산하는 특화된 모델 병렬성(Model Parallelism) 기술이다. 이는 주로 전문가 혼합 아키텍처(Mixture-of-Experts Architecture, MoE)와 관련되며, 각 입력 토큰(Input Token)을 처리할 때 선택된 일부 모델 매개변수(Model Parameter)만 연산에 참여한다. 이러한 접근 방식은 연산 요구사항(Computational Requirement)을 비례적으로 증가시키지 않으면서 모델 용량(Model Capacity)을 크게 확장할 수 있도록 한다.

전문가 병렬성의 근본적인 필요성은 밀집 활성화 신경망(Densely Activated Neural Network)의 한계에서 비롯된다. 기존의 밀집 아키텍처(Dense Architecture)에서는 거의 모든 모델 매개변수가 각각의 입력을 처리하는 과정에 참여한다. 따라서 모델 용량을 증가시키면 일반적으로 연산 비용(Computational Cost)도 증가한다. 전문가 병렬성은 조건부 연산(Conditional Computation)을 도입하여 서로 다른 입력이 특화된 연산 모듈(Specialized Computational Module)의 서로 다른 부분집합을 활성화할 수 있도록 한다.

전문가 혼합 아키텍처(Mixture-of-Experts Architecture)는 일반적으로 여러 전문가 네트워크(Expert Network)와 개별 입력 토큰을 처리할 전문가를 결정하는 라우팅 메커니즘(Routing Mechanism)으로 구성된다. 각 전문가는 일반적으로 독립적으로 학습된 매개변수를 갖는 순방향 신경망(Feedforward Neural Network)을 포함한다. 이러한 전문가를 여러 가속기(Accelerator)에 분산함으로써 시스템은 유사한 연산 제약조건(Computational Constraint)에서 작동하는 기존 모델보다 훨씬 많은 매개변수를 수용할 수 있다.

게이팅 네트워크(Gating Network)라고도 불리는 라우팅 메커니즘(Routing Mechanism)은 입력 표현(Input Representation)을 평가하고 가용 전문가의 적합성을 나타내는 점수(Score)를 생성한다. 상위 K개 라우팅(Top-K Routing)은 이러한 점수에 따라 사전에 정의된 수의 전문가를 선택한다. 선택된 전문가들은 해당 입력 토큰을 처리하며, 각각의 출력은 라우팅 가중치(Routing Weight)를 사용하여 결합된 후 후속 신경망 계층(Neural Network Layer)을 위한 표현을 생성한다.

희소 활성화(Sparse Activation)는 전문가 병렬성을 정의하는 핵심적인 연산 특성(Computational Characteristic)이다. 하나의 모델이 수십 또는 수백 개의 전문가를 포함할 수 있지만, 각각의 입력 토큰은 일반적으로 소수의 전문가만 활성화한다. 예를 들어, 64개의 전문가로 구성된 집합에서 2개의 전문가만 선택하면 각 토큰에 대해 수행되는 전문가 연산(Expert Computation)을 제한하면서도 상당한 매개변수 용량(Parameter Capacity)을 유지할 수 있다.

전문가 분산(Expert Distribution)은 개별 전문가 네트워크가 가용 연산 장치에 어떻게 할당되는지를 결정한다. 각 가속기는 모델 아키텍처(Model Architecture), 메모리 용량(Memory Capacity), 연산 요구사항에 따라 하나 또는 여러 개의 전문가를 수용할 수 있다. 개별 수학적 연산(Mathematical Operation)을 분할하는 텐서 병렬성(Tensor Parallelism)과 달리, 전문가 병렬성은 주로 독립적으로 실행 가능한 연산 모듈을 상호 연결된 가속기 전체에 분산한다.

토큰 분배(Token Dispatching)는 전문가 병렬 아키텍처(Expert-Parallel Architecture)에서 기본적인 통신 연산(Communication Operation)이다. 라우팅 결정(Routing Decision)이 생성된 이후 입력 토큰은 선택된 전문가를 수용하고 있는 장치로 전송되어야 한다. 전체 대 전체 통신(All-to-All Communication)은 참여 가속기들이 가변적인 양의 토큰 표현(Token Representation)을 교환할 수 있도록 하며, 입력 특성(Input Characteristic)과 라우팅 결정에 따라 달라지는 동적 통신 패턴(Dynamic Communication Pattern)을 형성한다.

전문가 연산(Expert Computation)이 완료된 이후 처리된 토큰 표현은 원래의 장치 또는 해당 출력 위치(Output Location)로 다시 전송되어야 한다. 이러한 토큰 결합(Token Combination) 과정은 원래의 토큰 순서(Token Ordering)를 재구성하고 선택된 여러 전문가의 출력을 통합한다. 통신 오버헤드(Communication Overhead)가 희소 활성화의 연산상 이점을 크게 감소시킬 수 있으므로 효율적인 토큰 분배 및 결합 메커니즘(Dispatching and Combination Mechanism)은 필수적이다.

부하 균형(Load Balancing)은 전문가 병렬성에서 가장 중요한 기술적 과제 중 하나이다. 라우팅 결정으로 인해 특정 전문가에게 많은 수의 토큰이 집중되는 반면, 다른 전문가들은 충분히 활용되지 못할 수 있다. 이러한 부하 불균형(Load Imbalance)은 실행 지연시간(Execution Latency)을 증가시키고 가속기 활용률(Accelerator Utilization)을 감소시키며 메모리 압박(Memory Pressure)을 발생시킨다. 따라서 균형 잡힌 전문가 활용률(Expert Utilization)은 예측 가능한 분산 연산 성능(Distributed Computational Performance)을 유지하는 데 필수적이다.

보조 부하 균형 손실(Auxiliary Load-Balancing Loss)은 라우팅 메커니즘이 가용 전문가 전체에 연산 작업부하(Computational Workload)를 더욱 균등하게 분산하도록 유도한다. 이러한 추가적인 최적화 목표(Optimization Objective)는 주요 학습 목표(Primary Learning Objective)를 유지하면서 라우팅 할당(Routing Assignment)의 과도한 집중에 불이익을 부여한다. 대안적인 접근 방식은 상당한 보조 최적화 페널티(Auxiliary Optimization Penalty)를 도입하지 않고도 작업부하 분산(Workload Distribution)을 개선하기 위해 라우팅 편향(Routing Bias) 또는 전문가 할당(Expert Assignment)을 동적으로 조정한다.

전문가 처리 용량(Expert Capacity)은 특정 연산 배치(Computational Batch) 내에서 개별 전문가가 처리할 수 있는 최대 토큰 수를 정의한다. 용량 계수(Capacity Factor)는 라우팅 수요(Routing Demand)의 변동을 수용하기 위한 추가적인 처리 여유를 제공한다. 토큰 할당(Token Assignment)이 가용 처리 용량을 초과하는 경우 시스템은 구현 방식에 따라 토큰을 다른 전문가로 재라우팅(Rerouting)하거나, 선택된 전문가 연산을 우회(Bypass)하거나, 추가적인 자원을 동적으로 할당할 수 있다.

고속 인터커넥트 인프라(High-Speed Interconnect Infrastructure)는 전문가 병렬성의 실질적인 확장성(Scalability)을 결정하는 데 핵심적인 역할을 수행한다. NVLink, NVSwitch, 인피니밴드(InfiniBand), 원격 직접 메모리 접근(Remote Direct Memory Access, RDMA)은 분산 토큰 교환(Distributed Token Exchange)에 필요한 통신 기능을 제공한다. 네트워크 토폴로지(Network Topology), 가용 대역폭(Available Bandwidth), 통신 지연시간(Communication Latency), 혼잡 관리(Congestion Management)는 성능에 직접적인 영향을 미치며, 특히 전문가 그룹(Expert Group)이 여러 연산 노드(Computing Node)에 걸쳐 구성되는 경우 그 중요성이 더욱 증가한다.

분산 학습(Distributed Training) 과정에서 전문가 병렬성은 참여 장치 전체에 걸쳐 조율된 순전파(Forward Propagation), 역전파(Backward Propagation), 매개변수 최적화(Parameter Optimization)를 요구한다. 각 전문가는 자신이 처리하는 토큰과 관련된 기울기(Gradient)를 계산하며, 라우팅 매개변수(Routing Parameter)는 학습 목표(Training Objective)에 따라 갱신된다. 복제된 전문가 인스턴스(Replicated Expert Instance)는 분산된 복제본 전체에서 일관된 매개변수 갱신(Parameter Update)을 유지하기 위해 추가적인 기울기 동기화(Gradient Synchronization)를 요구할 수 있다.

전문가 병렬성은 각 장치가 자신에게 할당된 전문가 매개변수(Expert Parameter), 최적화기 상태(Optimizer State), 활성화 텐서(Activation Tensor), 통신 버퍼(Communication Buffer)를 저장하기 때문에 고유한 메모리 관리 요구사항(Memory Management Requirement)을 발생시킨다. 동적 토큰 할당(Dynamic Token Assignment)은 활성화 메모리 사용량(Activation Memory Consumption)에 일시적인 변동을 발생시킬 수 있다. 따라서 효과적인 메모리 할당 전략(Memory Allocation Strategy)은 불균등한 라우팅 패턴을 수용하면서 메모리 고갈(Memory Exhaustion)과 과도한 연산 단편화(Computational Fragmentation)를 방지해야 한다.

대규모 추론(Large-Scale Inference)은 동적 요청 스케줄링(Dynamic Request Scheduling), 전문가 활용률(Expert Utilization), 응답 지연시간(Response Latency)과 관련된 추가적인 기술적 과제를 발생시킨다. 자기회귀 토큰 생성(Autoregressive Token Generation)은 연속적인 디코딩 단계(Decoding Step)에서 불규칙한 라우팅 패턴(Irregular Routing Pattern)을 생성할 수 있다. 전문가 복제(Expert Replication), 동적 배치 처리(Dynamic Batching), 토폴로지 인식 라우팅(Topology-Aware Routing), 통신 최적화(Communication Optimization)와 같은 기술은 변화하는 운영 환경의 작업부하(Production Workload)에서 지연시간 변동(Latency Variation)을 감소시키면서 서빙 처리량(Serving Throughput)을 향상시킬 수 있다.

하이브리드 병렬성(Hybrid Parallelism)은 전문가 병렬성(Expert Parallelism)을 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 데이터 병렬성(Data Parallelism)과 빈번하게 결합한다. 개별 전문가 자체는 텐서 병렬성을 통해 분할될 수 있으며, 신경망 계층 그룹은 파이프라인 병렬성을 통해 분산된다. 데이터 병렬성은 분산된 가속기 그룹(Distributed Accelerator Group) 전체에 적절한 모델 구성요소(Model Component)를 복제함으로써 추가적인 학습 처리 능력(Training Capacity)을 제공한다.

초대규모 환경(Hyperscale)에서 전문가 병렬성은 상대적으로 제한된 활성 매개변수 수(Active Parameter Count)를 유지하면서 조 단위 매개변수 모델(Trillion-Parameter Model)을 개발하기 위한 중요한 아키텍처 기반(Architectural Foundation)을 제공한다. 그 효과는 라우팅 품질(Routing Quality), 전문가 특화(Expert Specialization), 작업부하 균형(Workload Balance), 통신 효율성(Communication Efficiency), 하드웨어 활용률(Hardware Utilization)에 따라 결정된다. 성공적인 구현은 매개변수 증가(Parameter Growth)가 자동으로 모델 지능(Model Intelligence)의 비례적인 향상을 보장한다고 가정하지 않으면서, 희소 조건부 연산(Sparse Conditional Computation)을 확장 가능한 분산 실행(Scalable Distributed Execution)으로 전환한다.

## 07.04 Hybrid Parallelism

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

하이브리드 병렬성(Hybrid Parallelism)은 여러 병렬 실행 기술(Parallel Execution Technique)을 하나의 통합 인공지능 아키텍처(Unified Artificial Intelligence Architecture) 내에서 결합하는 분산 컴퓨팅(Distributed Computing) 전략이다. 하이브리드 병렬성은 단일 연산 분산 방식에만 의존하는 대신 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 데이터 병렬성(Data Parallelism), 전문가 병렬성(Expert Parallelism)을 통합하여 모델 확장성(Model Scalability)과 연산 효율성(Computational Efficiency)의 다양한 차원을 해결한다.

하이브리드 병렬성의 근본적인 필요성은 개별 병렬성 전략(Parallelism Strategy)의 한계에서 비롯된다. 텐서 병렬성은 가속기(Accelerator) 사이에서 빈번한 통신을 발생시키고, 파이프라인 병렬성은 순차적 의존성(Sequential Dependency)과 유휴 시간(Idle Period)을 발생시키며, 기존 데이터 병렬성은 전체 모델 복제(Model Replication)를 요구한다. 상호 보완적인 전략(Complementary Strategy)을 결합함으로써 분산 시스템(Distributed System)은 이러한 한계를 더욱 효과적으로 극복할 수 있다.

다차원 병렬성(Multidimensional Parallelism)은 하이브리드 실행(Hybrid Execution)을 위한 아키텍처 기반(Architectural Foundation)을 제공한다. 연산 장치(Computational Device)는 논리적 그룹(Logical Group)으로 구성되며, 각 그룹은 특정 병렬성 차원(Parallelism Dimension)을 담당한다. 이러한 차원은 모델 매개변수(Model Parameter), 신경망 계층(Neural Network Layer), 학습 샘플(Training Sample), 특화된 연산 모듈(Specialized Computational Module)이 가용 가속기 인프라(Accelerator Infrastructure) 전체에 어떻게 분산되는지를 결정한다.

일반적으로 3D 병렬성(3D Parallelism)이라고 불리는 3차원 병렬성(Three-Dimensional Parallelism)은 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 데이터 병렬성(Data Parallelism)을 결합한다. 텐서 병렬성은 개별 계층 내부의 수학적 연산(Mathematical Operation)을 분할하고, 파이프라인 병렬성은 순차적인 계층 그룹을 분산하며, 데이터 병렬성은 분산된 모델 인스턴스(Distributed Model Instance)를 복제한다. 이러한 전략들은 모델 용량(Model Capacity), 메모리 한계(Memory Limitation), 학습 처리량(Training Throughput)과 관련된 문제를 종합적으로 해결한다.

장치 메시(Device Mesh)는 하이브리드 병렬 아키텍처(Hybrid Parallel Architecture) 내에서 가속기의 논리적 구성(Logical Organization)을 나타낸다. 각 메시 차원(Mesh Dimension)은 특정 병렬성 전략에 대응하며, 이를 통해 분산 실행 프레임워크(Distributed Execution Framework)는 적절한 통신 그룹(Communication Group)을 식별할 수 있다. 예를 들어, 64개의 GPU는 4방향 텐서 병렬성(4-Way Tensor Parallelism), 4단계 파이프라인 병렬성(4-Stage Pipeline Parallelism), 4방향 데이터 병렬성(4-Way Data Parallelism)을 사용하여 구성될 수 있다.

하드웨어 토폴로지(Hardware Topology)는 하이브리드 병렬성의 효율성을 결정하는 데 핵심적인 역할을 수행한다. 통신 집약적인 텐서 병렬 그룹(Communication-Intensive Tensor-Parallel Group)은 일반적으로 NVLink 또는 NVSwitch를 통해 연결된 고대역폭 가속기 영역(High-Bandwidth Accelerator Domain)에 배치된다. 파이프라인 병렬 단계(Pipeline-Parallel Stage)와 데이터 병렬 그룹(Data-Parallel Group)은 통신 요구사항(Communication Requirement)이 허용하는 경우 인피니밴드(InfiniBand) 또는 기타 고성능 네트워킹 인프라(High-Performance Networking Infrastructure)를 통해 여러 연산 노드(Computing Node)에 걸쳐 확장될 수 있다.

여러 병렬성 전략이 동시에 작동하면 통신 관리(Communication Management)의 복잡성이 더욱 증가한다. 텐서 병렬성은 집합 통신 연산(Collective Operation)을 요구하고, 파이프라인 병렬성은 단계 사이에서 활성화(Activation)와 기울기(Gradient)를 교환하며, 데이터 병렬성은 복제본(Replica) 전체에서 기울기 기여분(Gradient Contribution)을 동기화한다. 이러한 통신 패턴(Communication Pattern)을 조율하는 것은 네트워크 혼잡(Network Congestion)을 방지하고 동기화 지연(Synchronization Delay)을 최소화하는 데 필수적이다.

메모리 최적화(Memory Optimization)는 하이브리드 병렬성의 또 다른 근본적인 목표이다. 텐서 분할(Tensor Partitioning)은 개별 장치의 매개변수 저장량(Parameter Storage)을 감소시키고, 파이프라인 분할(Pipeline Partitioning)은 신경망 계층을 분산하며, 최적화기 상태 샤딩(Optimizer State Sharding)은 복제본 전체에서 중복된 학습 상태(Training State)를 감소시킨다. 활성화 체크포인팅(Activation Checkpointing)과 혼합 정밀도 연산(Mixed-Precision Computation)은 추가적인 메모리 절감(Memory Saving)을 제공하여 제한된 가속기 용량 내에서 더욱 대규모의 모델이 작동할 수 있도록 한다.

완전 샤딩 데이터 병렬성(Fully Sharded Data Parallelism, FSDP)과 ZeRO 최적화(Zero Redundancy Optimizer, ZeRO)는 모델 매개변수, 기울기 또는 최적화기 상태(Optimizer State)를 데이터 병렬 장치 전체에 분산함으로써 하이브리드 아키텍처를 보완한다. 이러한 기술은 메모리 중복성(Memory Redundancy)을 감소시키는 동시에 추가적인 통신 요구사항을 발생시킨다. 텐서 병렬성 및 파이프라인 병렬성과의 통합은 매개변수 수집(Parameter Gathering), 기울기 축약(Gradient Reduction), 메모리 할당(Memory Allocation) 사이의 신중한 조율을 요구한다.

시퀀스 병렬성(Sequence Parallelism)과 문맥 병렬성(Context Parallelism)은 활성화 메모리(Activation Memory)와 장문맥 연산(Long-Context Computation)을 분산하기 위한 추가적인 차원을 제공한다. 시퀀스 병렬성은 선택된 연산을 시퀀스 차원(Sequence Dimension)을 기준으로 분할하는 반면, 문맥 병렬성은 어텐션 관련 작업부하(Attention-Related Workload)를 여러 장치에 분산한다. 이러한 상호 보완적인 기술은 확장된 입력 시퀀스(Extended Input Sequence)를 사용하는 기반 모델(Foundation Model)의 학습 과정에서 더욱 중요해진다.

전문가 병렬성(Expert Parallelism)은 하이브리드 아키텍처를 희소 활성화 전문가 혼합 모델(Sparsely Activated Mixture-of-Experts Model, MoE)로 확장한다. 개별 전문가(Expert)는 가속기 그룹(Accelerator Group) 전체에 분산되며, 텐서 병렬성은 전문가 내부의 연산을 추가적으로 분할할 수 있다. 파이프라인 병렬성은 신경망 계층 그룹을 분산하고, 데이터 병렬성은 복제된 학습 작업부하(Replicated Training Workload)를 지원함으로써 초대규모 희소 모델(Extremely Large Sparse Model)을 위한 다차원 아키텍처(Multidimensional Architecture)를 형성한다.

분산 실행 스케줄링(Distributed Execution Scheduling)은 모든 병렬성 차원에 걸쳐 연산 작업을 조율해야 한다. 마이크로배치 스케줄링(Microbatch Scheduling), 기울기 누적(Gradient Accumulation), 집합 통신(Collective Communication), 전문가 라우팅(Expert Routing)은 상호 연결된 의존성(Interconnected Dependency)을 발생시킨다. 효과적인 스케줄링은 가능한 경우 통신과 연산을 중첩(Communication-Computation Overlap)하여 분산 학습 연산(Distributed Training Operation)의 수학적 일관성(Mathematical Consistency)을 유지하면서 가속기의 유휴 시간을 감소시킨다.

하이브리드 아키텍처 내부의 부하 균형(Load Balancing)은 연산 집약도(Computational Intensity), 메모리 사용량(Memory Consumption), 통신량(Communication Volume), 실행 의존성(Execution Dependency)을 동시에 고려해야 한다. 불균등한 파이프라인 단계(Uneven Pipeline Stage), 불균형한 전문가 할당(Imbalanced Expert Assignment), 비효율적인 텐서 분할(Inefficient Tensor Partition)은 시스템 전체의 병목현상(System-Wide Bottleneck)을 발생시킬 수 있다. 성능 프로파일링(Performance Profiling)은 이러한 한계를 식별하고 분할 경계(Partition Boundary)와 병렬성 차수(Parallelism Degree)의 조정을 지원한다.

하이브리드 병렬성은 대규모 분산 모델이 수많은 장치에 걸친 조율된 실행(Coordinated Execution)에 의존하기 때문에 상당한 운영 신뢰성(Operational Reliability) 문제도 발생시킨다. 하드웨어 장애(Hardware Failure), 통신 중단(Communication Interruption), 일관되지 않은 실행 상태(Inconsistent Execution State)는 전체 학습 작업부하(Training Workload)를 중단시킬 수 있다. 따라서 분산 체크포인팅(Distributed Checkpointing), 조율된 복구(Coordinated Recovery), 토폴로지 인식 자원 관리(Topology-Aware Resource Management)는 신뢰성 높은 하이브리드 시스템(Reliable Hybrid System)의 필수 구성요소이다.

현대 분산 AI 프레임워크(Distributed AI Framework)는 하이브리드 병렬성을 구현하기 위한 통합 메커니즘(Integrated Mechanism)을 제공한다. Megatron-LM, DeepSpeed, PyTorch Distributed 및 관련 기술은 다차원 장치 구성(Multidimensional Device Organization), 분산 텐서 배치(Distributed Tensor Placement), 파이프라인 스케줄링(Pipeline Scheduling), 메모리 최적화(Memory Optimization)를 지원한다. 이러한 기술을 효과적으로 활용하기 위해서는 모델 아키텍처, 가속기 특성(Accelerator Characteristic), 가용 네트워크 자원(Available Network Resource)에 부합하는 구성이 필요하다.

하이브리드 병렬성은 분산 모델 실행(Distributed Model Execution)과 요청 수준 복제(Request-Level Replication)를 결합함으로써 대규모 추론(Large-Scale Inference)을 지원한다. 텐서 병렬성은 개별 계층의 연산을 가속할 수 있으며, 파이프라인 병렬성은 단일 노드 메모리 용량(Single-Node Memory Capacity)을 초과하는 모델을 수용하고, 전문가 병렬성은 희소 작업부하(Sparse Workload)를 분산한다. 추가적인 복제본은 서빙 용량(Serving Capacity)을 증가시키지만, 통신 오버헤드(Communication Overhead)는 개별 응답 지연시간(Response Latency)에 부정적인 영향을 미칠 수 있다.

하이브리드 병렬성의 효과는 학습 처리량(Training Throughput), 모델 부동소수점 연산 활용률(Model FLOPS Utilization, MFU), 최대 메모리 사용량(Peak Memory Consumption), 통신 오버헤드(Communication Overhead), 확장 효율성(Scaling Efficiency), 총운영비용(Total Operational Cost)을 통해 평가된다. 최적의 구성(Optimal Configuration)은 모델 차원(Model Dimension), 수치 정밀도(Numerical Precision), 배치 크기(Batch Size), 시퀀스 길이(Sequence Length), 하드웨어 토폴로지(Hardware Topology)에 따라 결정된다. 병렬성 차원의 수를 증가시킨다고 해서 자동으로 전체 시스템 성능(System Performance)이 향상되는 것은 아니다.

초대규모 환경(Hyperscale)에서 하이브리드 병렬성은 수천억 또는 수조 개의 매개변수를 포함하는 모델을 학습하고 배포하기 위한 필수적인 아키텍처 기반(Architectural Foundation)을 제공한다. 그 중요성은 특정한 단일 병렬성 형태를 극대화하는 것이 아니라 상호 보완적인 분산 전략(Complementary Distribution Strategy)을 조율하는 데 있다. 효과적인 하이브리드 아키텍처(Hybrid Architecture)는 대규모 가속기 클러스터(Large-Scale Accelerator Cluster) 전체에서 연산 용량(Computational Capacity), 메모리 효율성(Memory Efficiency), 통신 성능(Communication Performance), 운영 신뢰성(Operational Reliability) 사이의 균형을 유지한다.

## 07.05 Trillion Parameter Models

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

조 단위 매개변수 모델(Trillion-Parameter Model)은 약 1조 개 이상의 학습 가능한 매개변수(Trainable Parameter)를 포함하는 대규모 인공지능 아키텍처(Large-Scale Artificial Intelligence Architecture)의 한 유형이다. 이러한 모델의 개발에는 막대한 연산 자원(Computational Resource)과 메모리 자원(Memory Resource)을 조율할 수 있는 분산 컴퓨팅 시스템(Distributed Computing System)이 필요하다. 모델 병렬성(Model Parallelism)은 개별 가속기(Accelerator)의 용량을 초과하는 모델을 구축하고 학습하며 배포하기 위한 아키텍처 기반(Architectural Foundation)을 제공한다.

전체 매개변수(Total Parameter)와 활성 매개변수(Active Parameter)의 구분은 조 단위 매개변수 모델을 이해하는 데 필수적이다. 밀집 아키텍처(Dense Architecture)는 각 순전파(Forward Pass) 과정에서 거의 모든 매개변수를 활성화하는 반면, 희소 전문가 혼합 아키텍처(Sparse Mixture-of-Experts Architecture, MoE)는 개별 토큰(Token)에 대해 선택된 매개변수 부분집합만 활성화한다. 따라서 유사한 전체 매개변수 수를 가진 모델이라도 연산 비용(Computational Cost)과 추론 특성(Inference Characteristic)은 상당히 다를 수 있다.

메모리 용량(Memory Capacity)은 이러한 규모에서 직면하는 직접적인 기술적 과제이다. 1조 개의 매개변수를 포함하는 모델은 16비트 수치 정밀도(16-Bit Numerical Precision)로 표현할 경우 가중치(Weight)만을 저장하는 데 약 2테라바이트(Terabyte, TB)의 저장 공간이 필요하다. 학습 과정에서는 기울기(Gradient), 최적화기 상태(Optimizer State), 중간 활성화(Intermediate Activation), 임시 버퍼(Temporary Buffer)가 추가적으로 필요하므로 전체 메모리 요구사항(Aggregate Memory Requirement)은 수십 테라바이트까지 증가할 수 있다.

연산 요구사항(Computational Requirement)은 모델 아키텍처(Model Architecture), 활성 매개변수 수(Active Parameter Count), 학습 토큰 규모(Training Token Volume), 수치 정밀도(Numerical Precision)에 따라 결정된다. 기존의 밀집 트랜스포머 학습(Dense Transformer Training)에서 연산 비용은 매개변수 수와 학습 토큰 수를 곱한 값의 약 6배로 추정할 수 있다. 희소 아키텍처(Sparse Architecture)에서는 선택된 전문가(Expert)만 개별 토큰 연산에 참여하므로 이러한 관계가 달라진다.

텐서 병렬성(Tensor Parallelism)은 조 단위 매개변수 모델이 대규모 가중치 행렬(Weight Matrix)과 수학적 연산(Mathematical Operation)을 여러 가속기에 분산할 수 있도록 한다. 개별 장치는 부분 결과(Partial Result)를 계산하며, 이러한 결과는 집합 통신(Collective Communication)을 통해 결합된다. 이러한 접근 방식은 개별 장치의 메모리 요구사항(Local Memory Requirement)을 감소시키지만, 과도한 텐서 분할(Tensor Partitioning)은 동기화 오버헤드(Synchronization Overhead)를 증가시키고 개별 행렬 곱셈 연산(Matrix Multiplication Operation)의 효율성을 저하시킬 수 있다.

파이프라인 병렬성(Pipeline Parallelism)은 순차적인 신경망 계층(Neural Network Layer) 그룹을 여러 연산 단계(Computational Stage)에 분산한다. 마이크로배치 스케줄링(Microbatch Scheduling)은 서로 다른 단계가 학습 작업부하(Training Workload)의 개별 부분을 동시에 처리할 수 있도록 한다. 조 단위 매개변수 규모에서는 파이프라인 버블(Pipeline Bubble)을 최소화하고 활성화 메모리 요구사항(Activation Memory Requirement)의 균형을 유지하며 일관된 가속기 활용률(Accelerator Utilization)을 확보하기 위해 신중한 단계 분할(Stage Partitioning)과 스케줄링(Scheduling)이 필수적이다.

전문가 병렬성(Expert Parallelism)은 희소 조건부 연산(Sparse Conditional Computation)을 통해 매개변수 용량(Parameter Capacity)을 증가시키는 대안적인 접근 방식을 제공한다. 개별 전문가는 가속기 그룹(Accelerator Group) 전체에 분산되며, 라우팅 메커니즘(Routing Mechanism)은 각 입력 토큰(Input Token)을 처리할 전문가를 결정한다. 이러한 아키텍처는 조 단위 매개변수 모델이 훨씬 적은 활성 매개변수 수를 유지할 수 있도록 하지만, 동적 토큰 교환(Dynamic Token Exchange)은 상당한 통신 관련 기술적 과제를 발생시킨다.

하이브리드 병렬성(Hybrid Parallelism)은 다차원 분산 아키텍처(Multidimensional Distributed Architecture) 내에서 텐서 병렬성(Tensor Parallelism), 파이프라인 병렬성(Pipeline Parallelism), 전문가 병렬성(Expert Parallelism), 데이터 병렬성(Data Parallelism)을 결합한다. 각 병렬성 차원(Parallelism Dimension)은 매개변수 저장량(Parameter Storage), 연산 집약도(Computational Intensity), 활성화 메모리(Activation Memory), 학습 처리량(Training Throughput)을 포함하는 서로 다른 자원 제약조건(Resource Constraint)을 해결한다. 논리적 장치 메시(Logical Device Mesh)는 참여 가속기를 물리적 하드웨어 토폴로지(Physical Hardware Topology)에 부합하는 통신 그룹(Communication Group)으로 구성한다.

메모리 최적화(Memory Optimization)는 조 단위 매개변수 규모의 모델을 학습할 때 필수적인 요소가 된다. 최적화기 상태 샤딩(Optimizer State Sharding), 활성화 체크포인팅(Activation Checkpointing), 혼합 정밀도 연산(Mixed-Precision Computation), 선택적 재연산(Selective Recomputation)은 중복된 메모리 사용량(Redundant Memory Consumption)을 감소시킨다. 완전 샤딩 데이터 병렬성(Fully Sharded Data Parallelism, FSDP)과 ZeRO 최적화(Zero Redundancy Optimizer, ZeRO)는 학습 상태(Training State)를 추가적으로 분산할 수 있지만, 이러한 기술의 통신 요구사항은 가용 네트워크 대역폭(Available Network Bandwidth)과 균형을 이루어야 한다.

고속 인터커넥트 인프라(High-Speed Interconnect Infrastructure)는 분산된 연산 자원이 하나의 조율된 시스템(Coordinated System)으로 작동할 수 있는지를 결정한다. NVLink와 NVSwitch는 가속기 영역(Accelerator Domain) 내부의 통신을 지원하며, 인피니밴드(InfiniBand)와 원격 직접 메모리 접근(Remote Direct Memory Access, RDMA)은 연산 노드(Computing Node) 사이의 통신을 지원한다. 토폴로지 인식 배치(Topology-Aware Placement)는 통신 집약적인 연산(Communication-Intensive Operation)을 적절한 네트워크 영역(Network Domain)에 할당함으로써 비용이 큰 데이터 전송(Data Transfer)을 최소화한다.

학습 안정성(Training Stability)은 모델 용량(Model Capacity)과 분산 시스템 복잡성(Distributed System Complexity)이 증가함에 따라 더욱 중요해진다. 수치 오버플로(Numerical Overflow), 기울기 불안정성(Gradient Instability), 라우팅 불균형(Routing Imbalance), 일관되지 않은 최적화 상태(Inconsistent Optimization State)는 학습 진행(Training Progress)을 저해할 수 있다. 적절한 초기화(Initialization), 학습률 스케줄(Learning Rate Schedule), 기울기 클리핑(Gradient Clipping), 수치 정밀도 관리(Numerical Precision Management), 지속적인 모니터링(Continuous Monitoring)은 대규모 가속기 클러스터(Accelerator Cluster) 전체에서 안정적인 최적화(Stable Optimization)를 유지하도록 지원한다.

운영 신뢰성(Operational Reliability)은 대규모 학습 작업부하가 수천 개의 가속기에서 지속적으로 실행될 수 있기 때문에 또 다른 핵심 요구사항이다. 인프라 규모가 증가함에 따라 하드웨어 장애(Hardware Failure), 네트워크 중단(Network Interruption), 저장장치 문제(Storage Problem)의 영향은 더욱 커진다. 분산 체크포인팅(Distributed Checkpointing), 조율된 복구(Coordinated Recovery), 장애 감지(Failure Detection), 자원 교체 메커니즘(Resource Replacement Mechanism)은 예기치 않은 중단으로 인해 발생하는 연산 손실(Computational Loss)을 감소시킨다.

데이터 인프라(Data Infrastructure)는 모델 용량 및 연산 자원과 함께 확장되어야 한다. 조 단위 매개변수 모델은 방대한 학습 데이터세트(Training Dataset)의 효율적인 수집(Ingestion), 전처리(Preprocessing), 저장(Storage), 분산(Distribution)을 요구한다. 고처리량 데이터 파이프라인(High-Throughput Data Pipeline), 분산 캐싱(Distributed Caching), 데이터세트 샤딩(Dataset Sharding), 재현 가능한 샘플링 메커니즘(Reproducible Sampling Mechanism)은 데이터 품질(Data Quality)과 일관된 학습 동작(Consistent Training Behavior)을 유지하면서 가속기 데이터 공급 부족(Accelerator Starvation)을 방지하도록 지원한다.

조 단위 매개변수 규모의 추론(Inference)은 가중치 분산(Weight Distribution), 메모리 대역폭(Memory Bandwidth), 키-값 캐시 용량(Key-Value Cache Capacity), 자기회귀 디코딩 지연시간(Autoregressive Decoding Latency)과 관련된 고유한 기술적 과제를 발생시킨다. 양자화(Quantization), 분산 모델 실행(Distributed Model Execution), 연속 배치 처리(Continuous Batching), 전문가 인식 스케줄링(Expert-Aware Scheduling)은 서빙 효율성(Serving Efficiency)을 향상시킬 수 있다. 그럼에도 불구하고 활성 매개변수 수를 감소시키는 것이 비활성 모델 매개변수(Inactive Model Parameter)를 저장하거나 접근하는 데 필요한 메모리 요구사항까지 제거하는 것은 아니다.

경제적 및 환경적 고려사항(Economic and Environmental Consideration)은 조 단위 매개변수 모델 개발의 근본적인 구성요소가 된다. 가속기 도입(Accelerator Acquisition), 전력 소비(Electricity Consumption), 냉각 인프라(Cooling Infrastructure), 네트워크 장비(Network Equipment), 저장 시스템(Storage System), 엔지니어링 자원(Engineering Resource)은 총운영비용(Total Operational Cost)을 구성한다. 따라서 성능 평가(Performance Evaluation)는 유효 연산 처리량(Useful Computational Throughput), 에너지 효율성(Energy Efficiency), 자원 활용률(Resource Utilization), 처리 토큰당 비용(Cost per Processed Token)을 종합적으로 고려해야 한다.

매개변수 수(Parameter Count)를 증가시킨다고 해서 지능(Intelligence), 추론 능력(Reasoning), 일반화 능력(Generalization)이 자동으로 비례하여 향상되는 것은 아니다. 모델의 효과성(Model Effectiveness)은 아키텍처 설계(Architectural Design), 학습 데이터 품질(Training Data Quality), 최적화 전략(Optimization Strategy), 평가 방법론(Evaluation Methodology)에도 의존한다. 스케일링 법칙(Scaling Law)은 모델 크기(Model Size), 데이터세트 규모(Dataset Volume), 연산 예산(Computational Budget) 사이의 균형을 유지하기 위한 경험적 지침(Empirical Guidance)을 제공하지만, 그 적용 가능성(Applicability)은 기반 아키텍처(Underlying Architecture)와 학습 조건(Training Condition)에 따라 달라진다.

조 단위 매개변수 모델(Trillion-Parameter Model)은 신경망 아키텍처(Neural Network Architecture), 분산 컴퓨팅(Distributed Computing), 고성능 네트워킹(High-Performance Networking), 대규모 인프라 엔지니어링(Large-Scale Infrastructure Engineering)의 융합을 보여준다. 이러한 모델의 실질적인 실현 가능성(Practical Feasibility)은 단순한 매개변수 수가 아니라 조율된 자원 관리(Coordinated Resource Management)에 의해 결정된다. 효과적인 모델 병렬성(Model Parallelism)은 지리적으로 집중된 가속기 클러스터(Geographically Concentrated Accelerator Cluster)를 지속적으로 고도화되는 기반 모델(Foundation Model)을 지원할 수 있는 확장 가능한 연산 시스템(Scalable Computational System)으로 전환한다.
