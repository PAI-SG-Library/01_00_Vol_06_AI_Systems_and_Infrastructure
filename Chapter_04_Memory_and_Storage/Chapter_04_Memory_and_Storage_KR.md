**Volume 06. AI Systems and Infrastructure**

# 04. Memory and Storage

## 04.00 Memory Hierarchy

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

메모리 계층 구조(Memory Hierarchy)는 접근 지연시간(Access Latency), 대역폭(Bandwidth), 용량(Capacity), 에너지 소비량(Energy Consumption), 비용(Cost)에 따라 메모리와 저장장치 자원을 여러 계층으로 구성하는 기본적인 아키텍처 설계 원리이다. 현대 인공지능(Artificial Intelligence) 시스템의 연산 성능은 GPU, TPU 및 특수 가속기(Specialized Accelerator)의 처리 능력뿐만 아니라 전체 연산 파이프라인(Computational Pipeline)에서 데이터를 얼마나 효율적으로 저장, 검색, 전송 및 재사용할 수 있는지에 따라 결정된다.

메모리 계층 구조의 주요 설계 배경은 메모리 속도(Memory Speed)와 저장 용량(Storage Capacity) 사이의 물리적·경제적 상충관계(Trade-off)에 있다. 초고속 메모리 기술은 상당한 실리콘 면적(Silicon Area)을 요구하며 일반적으로 비트당 비용(Cost per Bit)이 높다. 반면 대용량 저장 기술은 더 큰 용량을 제공하지만 접근 속도가 상대적으로 느리다. 계층적 구성(Hierarchical Organization)은 이러한 기술들을 결합하여 연산 성능, 자원 활용률(Resource Utilization), 시스템 경제성(System Affordability) 사이에서 효과적인 균형을 제공한다.

메모리 계층 구조의 최상위에는 프로세서 레지스터(Processor Register)가 위치하며, 피연산자(Operand), 중간값(Intermediate Value), 연산 결과(Computational Result)에 대한 즉각적인 접근을 제공한다. 레지스터는 처리 장치(Processing Unit) 내부에 직접 통합되어 매우 낮은 접근 지연시간을 제공한다. GPU 아키텍처에서는 대규모 레지스터 파일(Register File)이 수천 개의 동시 스레드(Concurrent Thread)를 지원하여 병렬 실행(Parallel Execution)을 가능하게 하고, 상대적으로 느린 메모리 계층에 대한 접근 빈도를 감소시킨다. 그러나 과도한 레지스터 사용은 스레드 점유율(Thread Occupancy)을 감소시킬 수 있다.

캐시 메모리(Cache Memory)는 메모리 계층 구조의 다음 단계에 위치하며, 자주 접근하는 명령어와 데이터를 임시로 저장한다. 현대 프로세서는 일반적으로 L1, L2 및 아키텍처에 따라 L3 캐시를 포함하는 다단계 캐시(Multi-level Cache)를 구현한다. 이러한 계층은 최근 접근한 데이터가 다시 사용될 가능성이 높은 시간적 지역성(Temporal Locality)과 인접한 메모리 위치가 후속 연산 과정에서 접근될 가능성이 높은 공간적 지역성(Spatial Locality)을 활용한다.

온칩 공유 메모리(On-chip Shared Memory)와 스크래치패드 메모리(Scratchpad Memory)는 인공지능 작업부하(AI Workload)를 가속하기 위한 추가적인 메커니즘을 제공한다. 기존의 하드웨어 관리형 캐시(Hardware-managed Cache)와 달리 이러한 메모리 자원은 소프트웨어 또는 컴파일러가 생성한 명령어(Compiler-generated Instruction)를 통해 명시적으로 제어할 수 있다. 행렬 곱셈(Matrix Multiplication), 합성곱(Convolution), 어텐션(Attention) 연산은 재사용 가능한 데이터를 이러한 고속 메모리 영역에 적재함으로써 외부 메모리(External Memory)에 대한 반복적인 접근을 감소시킬 수 있다.

디바이스 메모리(Device Memory)는 현대 AI 가속기(AI Accelerator)에서 핵심적인 중간 계층을 구성한다. 그래픽 이중 데이터 전송률 메모리(Graphics Double Data Rate Memory, GDDR)와 고대역폭 메모리(High Bandwidth Memory, HBM)는 모델 파라미터(Model Parameter), 활성화 텐서(Activation Tensor), 기울기(Gradient), 중간 연산 결과를 저장하기 위한 상당한 용량과 높은 데이터 전송률(Data Transfer Rate)을 제공한다. 이러한 메모리의 성능은 대규모 신경망 학습(Large-scale Neural Network Training), 트랜스포머 추론(Transformer Inference) 및 기타 메모리 집약적 작업부하(Memory-intensive Workload)의 효율성에 직접적인 영향을 미친다.

호스트 메모리(Host Memory)는 일반적으로 동적 임의 접근 메모리(Dynamic Random Access Memory, DRAM)를 사용하여 구현되며, 애플리케이션 실행(Application Execution), 데이터셋 준비(Dataset Preparation), 전처리(Preprocessing), 연산 장치 간 통신을 위한 더 넓은 작업 공간을 제공한다. AI 시스템은 고속 인터커넥트(High-speed Interconnect)를 통해 호스트 메모리와 가속기 메모리(Accelerator Memory) 사이에서 데이터를 빈번하게 전송한다. 이러한 데이터 전송의 효율성은 가속기가 지속적으로 연산을 수행할 수 있는지, 또는 데이터 공급 문제로 인해 유휴 상태(Idle State)가 발생하는지를 결정한다.

영구 저장장치(Persistent Storage)는 메모리 계층 구조의 하위 계층을 구성하며, 개별 연산 세션(Computational Session)이 종료된 이후에도 정보를 유지한다. 솔리드 스테이트 드라이브(Solid-State Drive, SSD), 비휘발성 메모리 익스프레스(Non-Volatile Memory Express, NVMe) 장치, 하드 디스크 드라이브(Hard Disk Drive, HDD), 분산 저장 시스템(Distributed Storage System)은 학습 데이터셋(Training Dataset), 모델 체크포인트(Model Checkpoint), 과거 기록(Historical Record), 배포 산출물(Deployment Artifact)을 저장한다. 영구 저장장치는 훨씬 큰 저장 용량을 제공하지만 일반적으로 휘발성 메모리(Volatile Memory)보다 접근 지연시간이 길다.

메모리 장벽(Memory Wall)은 연산 처리량(Computational Throughput)과 메모리 접근 성능(Memory Access Performance) 사이의 불균형이 점차 확대되는 현상을 의미한다. AI 가속기가 더욱 강력한 산술 연산 능력(Arithmetic Capability)을 제공함에 따라 연산 장치에 데이터를 공급할 수 있는 속도가 중요한 성능 제한 요소가 된다. 이론적으로 매우 높은 처리 성능(Theoretical Processing Performance)을 갖춘 시스템이라도 메모리 대역폭, 접근 지연시간 또는 데이터 이동(Data Movement)이 지배적인 병목현상(Bottleneck)이 되는 경우 실제 자원 활용률은 상대적으로 낮아질 수 있다.

산술 집약도(Arithmetic Intensity)는 연산과 메모리 접근 사이의 관계를 이해하기 위한 유용한 분석 체계(Analytical Framework)를 제공한다. 이는 특정 메모리 인터페이스(Memory Interface)를 통해 전송되는 데이터의 양에 대한 산술 연산 횟수의 비율을 측정한다. 산술 집약도가 높은 연산은 연산 성능 제한(Compute-bound) 상태가 될 가능성이 높으며, 산술 집약도가 낮은 연산은 메모리 성능 제한(Memory-bound) 상태가 되는 경우가 많다. 이러한 구분은 하드웨어 선정(Hardware Selection)과 연산 최적화(Computational Optimization)를 위한 중요한 기준을 제공한다.

신경망 학습(Neural Network Training) 과정에서 메모리 계층 관리(Memory Hierarchy Management)는 모델 파라미터, 기울기, 최적화기 상태(Optimizer State), 활성화 텐서 및 임시 연산 버퍼(Temporary Computational Buffer)를 수용해야 한다. 이러한 전체 메모리 요구량(Memory Requirement)은 원래 모델 파라미터의 크기를 상당히 초과할 수 있다. 활성화 체크포인팅(Activation Checkpointing), 혼합 정밀도 학습(Mixed-precision Training), 파라미터 샤딩(Parameter Sharding), 메모리 오프로딩(Memory Offloading)과 같은 기술은 서로 다른 연산상의 상충관계를 수반하면서 이러한 메모리 요구량을 사용 가능한 메모리 계층에 재분배한다.

대규모 언어 모델(Large Language Model, LLM)의 추론은 모델 가중치(Model Weight)와 키-값 캐시(Key-Value Cache, KV Cache)의 저장 및 검색 과정에서 추가적인 메모리 계층 구조의 문제를 발생시킨다. 문맥 길이(Context Length)와 동시 요청량(Concurrent Request Volume)이 증가함에 따라 KV 캐시의 메모리 요구량은 가속기 메모리의 상당 부분을 차지할 수 있다. 효율적인 메모리 할당(Memory Allocation), 캐시 관리(Cache Management), 양자화(Quantization), 데이터 배치(Data Placement)는 적절한 응답 지연시간(Response Latency)을 유지하면서 추론 처리량(Inference Throughput)을 향상시키고 더 큰 작업부하를 지원할 수 있도록 한다.

분산 AI 시스템(Distributed AI System)은 기존의 메모리 계층 구조를 개별 연산 장치의 범위를 넘어 확장한다. 가속기 메모리, 호스트 메모리, 원격 서버 메모리(Remote Server Memory), 분산 저장장치(Distributed Storage)는 전체 시스템 수준의 메모리 계층 구조(System-wide Memory Hierarchy)를 형성한다. 고속 인터커넥트는 이러한 자원 간의 데이터 교환(Data Exchange)을 가능하게 하지만, 통신 과정에서 추가적인 지연시간과 대역폭 제약(Bandwidth Constraint)이 발생한다. 따라서 효과적인 데이터 배치와 작업부하 분할(Workload Partitioning)은 확장 가능한 분산 학습(Distributed Training) 및 추론을 구현하는 데 필수적이다.

엣지 AI(Edge AI)와 임베디드 시스템(Embedded System)에서 메모리 계층 구조 설계는 특히 엄격한 용량, 전력, 열적 제약(Thermal Constraint), 실시간 요구사항(Real-time Requirement)을 충족해야 한다. 임베디드 가속기(Embedded Accelerator)와 마이크로컨트롤러(Microcontroller)는 제한된 온칩 정적 임의 접근 메모리(On-chip Static Random Access Memory, SRAM), 외부 DRAM, 비휘발성 플래시 메모리(Non-volatile Flash Memory)에 의존하는 경우가 많다. 체계적으로 계획된 텐서 할당(Tensor Allocation), 모델 압축(Model Compression), 버퍼 재사용(Buffer Reuse), 예측 가능한 메모리 접근 패턴(Memory Access Pattern)은 제한된 하드웨어 환경에서도 지능형 애플리케이션(Intelligent Application)이 동작할 수 있도록 한다.

효과적인 메모리 계층 구조 설계를 위해서는 하드웨어 아키텍처(Hardware Architecture), 운영체제(Operating System), 컴파일러(Compiler), 런타임 환경(Runtime Environment), AI 알고리즘(AI Algorithm) 전반에 걸친 통합적인 최적화(Coordinated Optimization)가 필요하다. 성능 평가(Performance Evaluation)는 캐시 적중률(Cache Hit Rate), 메모리 대역폭 활용률(Memory Bandwidth Utilization), 접근 지연시간, 메모리 사용량(Memory Footprint), 데이터 전송 오버헤드(Data Transfer Overhead), 에너지 소비량을 종합적으로 고려해야 한다. 궁극적으로 잘 설계된 메모리 계층 구조는 불필요한 데이터 이동을 최소화하고 연산 자원 활용률을 극대화하며, 확장성(Scalability), 신뢰성(Reliability), 에너지 효율성(Energy Efficiency)을 갖춘 AI 인프라(AI Infrastructure)의 기반을 형성한다.

## 04.01 HBM and GPU Memory

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

고대역폭 메모리(High Bandwidth Memory, HBM)와 GPU 메모리(GPU Memory)는 현대 인공지능 인프라(Artificial Intelligence Infrastructure)의 핵심 구성요소로, 대규모 병렬 연산 아키텍처(Massively Parallel Computational Architecture)에 필요한 데이터 저장 및 전송 기능을 제공한다. GPU는 복잡한 수학적 연산을 동시에 수행할 수 있는 수천 개의 처리 코어(Processing Core)를 포함하고 있지만, 실제 성능은 메모리 시스템(Memory System)이 충분한 속도로 데이터를 공급할 수 있는 능력에 크게 의존한다.

전통적인 GPU 메모리 아키텍처(GPU Memory Architecture)는 주로 그래픽 이중 데이터 전송률 메모리(Graphics Double Data Rate Memory, GDDR)를 사용하며, 다중 메모리 채널(Multiple Memory Channel)과 높은 신호 전송 주파수(Signaling Frequency)를 통해 높은 대역폭(Bandwidth)을 제공한다. GDDR 메모리는 일반적으로 인쇄회로기판(Printed Circuit Board, PCB)에서 GPU 프로세서 주변에 배치되며 전용 메모리 인터페이스(Dedicated Memory Interface)를 통해 연결된다. 이러한 아키텍처는 메모리 용량(Memory Capacity), 대역폭, 제조 복잡성(Manufacturing Complexity), 시스템 비용(System Cost) 사이에서 실용적인 균형을 제공한다.

고대역폭 메모리(HBM)는 여러 개의 동적 임의 접근 메모리(Dynamic Random Access Memory, DRAM) 다이(Die)를 수직으로 적층하여 소형 메모리 패키지(Memory Package)를 구성하는 근본적으로 다른 아키텍처 접근방식을 도입한다. 이러한 다이는 메모리 계층 사이에 수직 전기적 연결을 형성하는 실리콘 관통 전극(Through-Silicon Via, TSV)을 통해 통신한다. 이러한 3차원 집적 기술(Three-dimensional Integration)은 메모리 구성요소와 처리 장치(Processing Unit) 사이의 물리적 거리를 줄이면서 매우 넓은 메모리 인터페이스를 구현할 수 있도록 한다.

HBM 패키지는 일반적으로 실리콘 인터포저(Silicon Interposer)와 재배선층(Redistribution Layer, RDL) 등의 첨단 패키징 기술(Advanced Packaging Technology)을 사용하여 GPU 프로세서와 함께 통합된다. 이러한 구성은 프로세서와 메모리 스택(Memory Stack) 사이에 수천 개의 병렬 전기적 연결(Parallel Electrical Connection)을 구현할 수 있도록 한다. 주로 신호 전송 주파수를 높여 대역폭을 증가시키는 기존 메모리 아키텍처와 달리 HBM은 비교적 적절한 신호 전송률에서 동작하는 매우 넓은 인터페이스를 통해 높은 대역폭을 달성한다.

HBM 기술의 발전은 HBM, HBM2, HBM2E, HBM3, HBM3E, HBM4를 포함하는 여러 세대에 걸쳐 이루어지고 있다. 후속 세대에서는 메모리 대역폭(Memory Bandwidth), 저장 밀도(Storage Density), 인터페이스 아키텍처(Interface Architecture), 에너지 효율성(Energy Efficiency)이 지속적으로 개선된다. 이러한 기술 발전은 기존 메모리 아키텍처의 물리적 한계(Physical Limitation)를 극복하면서 AI 가속기(AI Accelerator)가 더욱 복잡한 신경망(Neural Network)과 대규모 연산 작업부하(Computational Workload)를 수용할 수 있도록 한다.

메모리 대역폭(Memory Bandwidth)은 메모리와 처리 장치 사이에서 데이터를 전송할 수 있는 이론적인 최대 전송률(Maximum Theoretical Transfer Rate)을 의미한다. 일반적으로 초당 기가바이트(GB/s) 또는 초당 테라바이트(TB/s) 단위로 표현되며, 메모리 인터페이스 폭(Memory Interface Width), 유효 데이터 전송률(Effective Data Transfer Rate), 활성 인터페이스(Active Interface)의 수에 따라 결정된다. 현대의 HBM 기반 가속기는 초당 수 테라바이트에 달하는 총 메모리 대역폭(Aggregate Memory Bandwidth)을 제공하여 높은 성능을 요구하는 병렬 연산(Parallel Computation)을 지원할 수 있다.

GPU 메모리는 모델 파라미터(Model Parameter), 활성화 텐서(Activation Tensor), 기울기(Gradient), 최적화기 상태(Optimizer State), 임시 연산 버퍼(Temporary Computational Buffer)를 수용해야 하므로 메모리 용량(Memory Capacity) 역시 중요하다. 신경망은 학습 과정에서 모델 파라미터의 크기만으로 예상되는 것보다 훨씬 많은 메모리를 요구할 수 있다. GPU 메모리가 부족하면 메모리 부족 오류(Out-of-Memory Error, OOM)가 발생하거나 배치 크기(Batch Size)가 제한될 수 있으며, 연산 작업부하를 여러 가속기에 분산해야 할 수도 있다.

GPU 메모리는 레지스터(Register), 공유 메모리(Shared Memory), L1 캐시(L1 Cache), L2 캐시(L2 Cache), 외부 디바이스 메모리(External Device Memory)로 구성된 계층적 아키텍처(Hierarchical Architecture) 내에서 동작한다. HBM 또는 GDDR은 일반적으로 직접 접근할 수 있는 가장 큰 디바이스 메모리 영역을 구성한다. 효율적인 GPU 프로그래밍(GPU Programming)은 온칩 저장공간(On-chip Storage)을 활용하고 데이터 재사용(Data Reuse)을 극대화하며, 병렬 실행(Parallel Execution) 과정에서 높은 유효 대역폭(Effective Bandwidth)을 달성할 수 있도록 메모리 트랜잭션(Memory Transaction)을 구성하여 외부 메모리에 대한 불필요한 접근을 최소화한다.

대규모 신경망 학습(Large-scale Neural Network Training)은 GPU 메모리 용량과 대역폭 모두에 상당한 요구사항을 부과한다. 순전파(Forward Propagation)는 중간 활성화 값(Intermediate Activation)을 생성하며, 역전파(Backward Propagation)는 기울기를 계산하고 모델 파라미터를 갱신하기 위해 이러한 활성화 값을 필요로 한다. 고대역폭 메모리 시스템은 신속한 텐서 전송(Tensor Transfer)을 지원하여 이러한 연산을 가속한다. 다만 전체 학습 성능(Training Performance)은 연산 효율성(Computational Efficiency), 통신 오버헤드(Communication Overhead), 메모리 접근 패턴(Memory Access Pattern)에도 영향을 받는다.

대규모 언어 모델(Large Language Model, LLM)의 추론은 토큰 생성(Token Generation) 과정에서 모델 가중치(Model Weight)와 키-값 캐시(Key-Value Cache, KV Cache)에 지속적으로 접근해야 하므로 특유의 GPU 메모리 요구사항을 발생시킨다. 자기회귀 디코딩(Autoregressive Decoding)은 특히 상대적으로 작은 배치 크기로 인해 가중치 재사용(Weight Reuse) 기회가 제한될 때 메모리 대역폭 제한(Memory-bandwidth Bound) 상태가 되는 경우가 많다. HBM은 신속한 파라미터 검색(Parameter Retrieval)을 가능하게 하고 사용 가능한 메모리 용량 내에서 더 많은 동시 작업부하(Concurrent Workload)를 지원함으로써 추론 성능(Inference Performance)을 향상시킨다.

메모리 접근 효율성(Memory Access Efficiency)은 이론적인 하드웨어 사양(Hardware Specification)뿐만 아니라 연산 작업부하의 구성 방식에 의해서도 결정된다. 병합 메모리 접근(Coalesced Memory Access)은 인접한 GPU 스레드(GPU Thread)의 호환 가능한 메모리 요청(Memory Request)을 효율적인 트랜잭션으로 통합할 수 있도록 한다. 텐서 타일링(Tensor Tiling), 데이터 레이아웃 최적화(Data Layout Optimization), 연산자 융합(Operator Fusion), 캐시 인식 알고리즘(Cache-aware Algorithm)은 중복 데이터 전송(Redundant Data Transfer)을 추가적으로 감소시키고 사용 가능한 GPU 메모리 대역폭의 활용률을 향상시킨다.

에너지 효율성(Energy Efficiency)은 HBM 기술의 또 다른 주요 장점이다. 넓은 메모리 인터페이스와 짧은 전기적 연결(Electrical Connection)은 기존의 고주파 메모리 인터페이스(High-frequency Memory Interface)와 비교하여 개별 비트를 전송하는 데 필요한 에너지를 감소시킬 수 있다. 데이터 이동(Data Movement)은 현대 AI 시스템에서 에너지 소비량(Energy Consumption)의 상당 부분을 차지하므로 효율적인 메모리 아키텍처는 전력 요구량(Power Requirement)을 감소시키고 와트당 연산 성능(Computational Performance per Watt)을 향상시키는 데 기여한다.

이러한 장점에도 불구하고 HBM은 상당한 제조 및 통합 문제(Manufacturing and Integration Challenge)를 수반한다. 3차원 메모리 적층(Three-dimensional Memory Stacking), 첨단 반도체 패키징(Advanced Semiconductor Packaging), 열 관리(Thermal Management), 복잡한 제조 공정(Manufacturing Process)은 생산 비용(Production Cost)과 엔지니어링 요구사항(Engineering Requirement)을 증가시킨다. 메모리 스택은 고전력 프로세서(High-power Processor)와 함께 안정적으로 동작해야 하며, 패키징 수율(Packaging Yield), 공급 가용성(Supply Availability), 열적 제약(Thermal Constraint)은 HBM 기반 가속기 플랫폼(Accelerator Platform)의 경제적 타당성(Economic Feasibility)에 영향을 미친다.

다중 GPU 시스템(Multi-GPU System)은 모델 파라미터, 활성화 값, 연산 작업부하를 여러 디바이스에 분산함으로써 유효 메모리 용량(Effective Memory Capacity)을 확장한다. 그러나 여러 GPU의 통합 메모리 용량(Combined Memory Capacity)이 자동으로 하나의 균일한 메모리 공간(Uniform Memory Space)처럼 동작하는 것은 아니다. 원격 메모리 접근(Remote Memory Access)을 관리하고 통신 병목현상(Communication Bottleneck)을 최소화하기 위해서는 고속 인터커넥트(High-speed Interconnect), 명시적 데이터 배치(Explicit Data Placement), 파라미터 샤딩(Parameter Sharding), 분산 실행 전략(Distributed Execution Strategy)이 필요하다.

미래의 GPU 메모리 아키텍처는 더욱 높은 대역폭, 향상된 메모리 밀도(Memory Density), 첨단 패키징, 연산 자원(Processing Resource)과 메모리 자원(Memory Resource) 사이의 더욱 긴밀한 통합에 중점을 둘 것이다. 메모리 풀링(Memory Pooling), 메모리 내 연산(Processing-in-Memory, PIM), 이기종 메모리 통합(Heterogeneous Memory Integration)과 같은 새로운 접근방식은 데이터 이동 오버헤드(Data Movement Overhead)를 더욱 감소시킬 수 있다. 궁극적으로 HBM, GPU 아키텍처, 메모리 인식 소프트웨어(Memory-aware Software)의 유기적인 발전은 확장성(Scalability), 비용 효율성(Cost Efficiency), 에너지 효율성을 갖춘 AI 인프라를 구현하는 데 필수적인 요소로 남을 것이다.

## 04.02 DRAM and Cache Systems

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

동적 임의 접근 메모리(Dynamic Random Access Memory, DRAM)와 캐시 시스템(Cache System)은 현대 인공지능 인프라(Artificial Intelligence Infrastructure)에서 메모리 계층 구조(Memory Hierarchy)의 핵심 계층을 구성한다. DRAM은 활성 연산 작업부하(Active Computational Workload)를 위한 비교적 큰 저장 용량을 제공하는 반면, 캐시 메모리(Cache Memory)는 자주 사용되는 데이터와 명령어에 대한 더욱 빠른 접근을 제공한다. 이러한 자원의 유기적인 동작은 메모리 접근 지연(Memory Access Delay)을 감소시키고, 프로세서 활용률(Processor Utilization)을 향상시키며, 복잡한 AI 알고리즘(AI Algorithm)의 효율적인 실행을 지원한다.

DRAM은 메모리 셀 배열(Memory Cell Array)로 구성된 미세한 커패시터(Capacitor)와 트랜지스터(Transistor)를 사용하여 이진 정보(Binary Information)를 저장한다. 각 커패시터는 전하(Electrical Charge)를 통해 저장된 비트(Bit)를 표현하며, 이러한 전하는 시간이 지남에 따라 점차 소실된다. 따라서 저장된 정보를 유지하기 위해서는 주기적인 리프레시 연산(Periodic Refresh Operation)이 필요하다. 이러한 아키텍처는 높은 저장 밀도(Storage Density)와 상대적으로 낮은 제조 비용(Manufacturing Cost)을 제공하므로 DRAM은 컴퓨팅 시스템의 대용량 작업 메모리(Working Memory)에 적합하다.

현대 DRAM 아키텍처(DRAM Architecture)는 메모리 셀을 채널(Channel), 랭크(Rank), 뱅크(Bank), 행(Row), 열(Column)로 구성한다. 메모리 컨트롤러(Memory Controller)는 적절한 행을 활성화하고 열을 선택하며 읽기 또는 쓰기 연산(Read or Write Operation)을 스케줄링함으로써 접근 요청(Access Request)을 조정한다. 여러 메모리 뱅크와 채널에 대한 병렬 접근(Parallel Access)은 유효 대역폭(Effective Bandwidth)을 향상시키는 반면, 비효율적인 접근 패턴(Access Pattern), 뱅크 충돌(Bank Conflict), 빈번한 행 활성화(Row Activation)는 지연시간(Latency)을 증가시키고 전체 메모리 성능(Memory Performance)을 저하시킬 수 있다.

이중 데이터 전송률(Double Data Rate, DDR) 메모리는 클록 신호(Clock Signal)의 상승 에지(Rising Edge)와 하강 에지(Falling Edge) 모두에서 데이터를 전송하는 널리 사용되는 DRAM 기술이다. DDR4와 DDR5를 포함하는 후속 세대에서는 데이터 전송률(Data Transfer Rate), 메모리 밀도(Memory Density), 채널 구성(Channel Organization), 전력 관리(Power Management)가 개선된다. AI 서버(AI Server)는 데이터셋 준비(Dataset Preparation), 전처리(Preprocessing), 모델 적재(Model Loading), 분산 통신(Distributed Communication), 가속기 조정(Accelerator Coordination)을 지원하기 위해 대용량 DDR 메모리를 활용한다.

저전력 이중 데이터 전송률(Low Power Double Data Rate, LPDDR) 메모리는 모바일 디바이스(Mobile Device), 임베디드 시스템(Embedded System), 엣지 AI 플랫폼(Edge AI Platform)의 에너지 및 물리적 제약(Physical Constraint)을 해결하기 위한 기술이다. 이러한 아키텍처는 낮은 동작 전압(Operating Voltage), 효율적인 전력 관리, 소형 집적(Compact Integration)에 중점을 둔다. 이러한 특성으로 인해 LPDDR은 제한된 전력 예산(Power Budget) 내에서 지속적인 AI 처리가 필요한 자율 로봇(Autonomous Robot), 지능형 카메라(Intelligent Camera), 모바일 컴퓨팅 플랫폼(Mobile Computing Platform) 및 기타 애플리케이션에 특히 적합하다.

캐시 메모리(Cache Memory)는 일반적으로 정적 임의 접근 메모리(Static Random Access Memory, SRAM)를 사용하여 구현되며, 전력이 공급되는 동안 주기적인 리프레시 연산 없이 저장된 정보를 유지한다. SRAM은 기존 DRAM보다 현저히 낮은 접근 지연시간(Access Latency)을 제공하지만 메모리 셀당 더 많은 트랜지스터를 필요로 한다. 높은 제조 비용과 낮은 저장 밀도는 실질적인 메모리 용량(Memory Capacity)을 제한하므로 SRAM은 처리 장치(Processing Unit) 가까이에 배치되는 고속 메모리(High-speed Memory)에 특히 적합하다.

현대 프로세서는 일반적으로 접근 속도(Access Speed), 저장 용량(Storage Capacity), 구현 비용(Implementation Cost) 사이의 균형을 확보하기 위해 다단계 캐시(Multi-level Cache)를 사용한다. L1 캐시는 자주 사용되는 명령어와 데이터에 대한 매우 빠른 접근을 제공하며, L2 캐시는 다소 높은 지연시간을 수반하지만 더 큰 용량을 제공한다. 일부 아키텍처는 여러 처리 코어(Processing Core)가 공유하는 추가적인 L3 캐시를 포함하여 외부 메모리 트래픽(External Memory Traffic)을 감소시키고 전체 연산 효율성(Computational Efficiency)을 향상시킨다.

캐시 시스템은 메모리 접근 효율성(Memory Access Efficiency)을 향상시키기 위해 시간적 지역성(Temporal Locality)과 공간적 지역성(Spatial Locality)을 활용한다. 시간적 지역성은 최근 접근한 정보를 다시 사용하는 경향을 의미하며, 공간적 지역성은 인접한 메모리 주소(Memory Address)에 접근하는 경향을 의미한다. 신경망 연산(Neural Network Operation)은 구조화된 수학적 연산(Structured Mathematical Computation) 과정에서 모델 파라미터(Model Parameter), 활성화 텐서(Activation Tensor), 중간 결과(Intermediate Result)를 반복적으로 활용함으로써 이러한 두 가지 특성을 빈번하게 나타낸다.

캐시 구성(Cache Organization)은 메모리 주소가 사용 가능한 캐시 위치(Cache Location)에 매핑(Mapping)되는 방식을 결정한다. 직접 매핑(Direct-mapped), 완전 연관(Fully Associative), 집합 연관(Set-associative) 아키텍처는 하드웨어 복잡성(Hardware Complexity), 접근 지연시간, 충돌 빈도(Conflict Frequency) 사이에서 서로 다른 상충관계(Trade-off)를 제공한다. 캐시 교체 정책(Cache Replacement Policy)은 추가적인 저장 공간이 필요할 때 제거할 기존 항목을 결정하며, 즉시 쓰기(Write-through)와 지연 쓰기(Write-back) 정책은 수정된 데이터가 하위 메모리 계층(Lower Memory Level)으로 전달되는 방식을 제어한다.

캐시 일관성(Cache Coherence)은 여러 처리 코어가 공유 정보(Shared Information)의 로컬 복사본(Local Copy)을 유지하는 경우 중요해진다. 일관성 프로토콜(Coherence Protocol)은 메모리 갱신(Memory Update)을 조정하고 프로세서가 불일치하는 캐시 값을 지속적으로 참조하는 것을 방지한다. CPU, GPU 및 특수 가속기(Specialized Accelerator)를 포함하는 이기종 AI 시스템(Heterogeneous AI System)에서는 과도한 통신 오버헤드(Communication Overhead)를 발생시키지 않으면서 연산의 정확성(Correctness)을 유지하기 위해 일관성 메커니즘(Coherence Mechanism)과 명시적 동기화 연산(Explicit Synchronization Operation)을 신중하게 관리해야 한다.

메모리 접근 최적화(Memory Access Optimization)는 대규모 다차원 텐서(Multidimensional Tensor)를 사용하는 딥러닝 연산(Deep Learning Operation)에서 특히 중요하다. 연속적 데이터 레이아웃(Contiguous Data Layout), 캐시 블로킹(Cache Blocking), 텐서 타일링(Tensor Tiling), 연산자 융합(Operator Fusion)은 데이터 지역성(Data Locality)을 향상시키고 반복적인 DRAM 접근을 감소시킨다. 재사용 가능한 텐서 영역(Tensor Segment)을 더욱 빠른 캐시 또는 스크래치패드 메모리(Scratchpad Memory)에 유지함으로써 연산 커널(Computational Kernel)은 더 높은 유효 대역폭, 향상된 산술 집약도(Arithmetic Intensity), 더욱 효율적인 연산 자원 활용(Processing Resource Utilization)을 달성할 수 있다.

대규모 AI 학습 및 추론(Large-scale AI Training and Inference)은 DRAM 용량과 캐시 성능(Cache Performance)에 상당한 부담을 가한다. 호스트 DRAM(Host DRAM)은 데이터셋 버퍼링(Dataset Buffering), 모델 준비(Model Preparation), 최적화기 상태 오프로딩(Optimizer State Offloading), 비동기 데이터 적재(Asynchronous Data Loading)를 지원하는 반면, 가속기 캐시(Accelerator Cache)는 외부 디바이스 메모리(External Device Memory)에 대한 반복적인 접근을 감소시킨다. 이러한 메모리 자원 사이의 효과적인 조정은 연산 정체(Computational Stall)를 방지하고 안정적인 처리량(Processing Throughput)을 유지하며 고가의 AI 가속기(AI Accelerator) 활용률을 향상시키는 데 기여한다.

비균일 메모리 접근(Non-Uniform Memory Access, NUMA) 아키텍처는 다중 소켓 AI 서버(Multi-socket AI Server)에서 추가적인 고려사항을 발생시킨다. 메모리 접근 지연시간과 사용 가능한 대역폭은 프로세서와 메모리 컨트롤러 사이의 물리적 관계(Physical Relationship)에 따라 달라진다. 원격 메모리 접근(Remote Memory Access)은 로컬 메모리 접근(Local Memory Access)과 비교하여 추가적인 통신 오버헤드를 발생시킬 수 있다. NUMA 인식 메모리 할당(NUMA-aware Memory Allocation), 프로세서 친화성(Processor Affinity), 작업부하 배치(Workload Placement)는 불필요한 소켓 간 데이터 전송(Cross-socket Data Transfer)을 감소시켜 성능을 향상시킨다.

DRAM과 캐시 시스템의 성능 평가(Performance Evaluation)를 위해서는 메모리 대역폭(Memory Bandwidth), 접근 지연시간, 캐시 적중률(Cache Hit Rate), 캐시 미스율(Cache Miss Rate), 메모리 컨트롤러 활용률(Memory Controller Utilization), 데이터 전송 효율성(Data Transfer Efficiency)을 측정해야 한다. 오류 정정 코드(Error-Correcting Code, ECC) 메모리와 같은 신뢰성 메커니즘(Reliability Mechanism)은 특정 유형의 메모리 오류(Memory Error)를 검출하고 정정하는 데에도 기여한다. 이러한 기능은 장시간 AI 학습(Long-duration AI Training), 대규모 데이터센터(Large-scale Data Center), 안전 필수 지능형 시스템(Safety-critical Intelligent System)에서 특히 중요하다.

미래의 DRAM 및 캐시 아키텍처(Cache Architecture)는 더욱 높은 대역폭, 향상된 에너지 효율성(Energy Efficiency), 더 큰 유효 용량(Effective Capacity), 연산 자원(Computational Resource)과의 더욱 긴밀한 통합에 중점을 둘 것이다. 컴퓨트 익스프레스 링크(Compute Express Link, CXL), 적층형 SRAM(Stacked SRAM), 메모리 풀링(Memory Pooling), 메모리 내 연산(Processing-in-Memory, PIM)과 같은 기술은 기존 메모리 아키텍처의 범위를 확장할 수 있다. 궁극적으로 DRAM, 캐시 시스템, AI 소프트웨어(AI Software)의 통합적인 최적화(Coordinated Optimization)는 확장성(Scalability)과 에너지 효율성을 갖춘 AI 인프라를 구현하는 데 필수적인 요소로 남을 것이다.

## 04.03 Storage Architectures

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

저장장치 아키텍처(Storage Architecture)는 현대 인공지능 인프라(Artificial Intelligence Infrastructure)의 기본 구성요소로, AI 생애주기(AI Lifecycle) 전반에 걸쳐 영구적인 데이터 관리(Persistent Data Management) 기능을 제공한다. 활성 연산 데이터를 일시적으로 유지하는 휘발성 메모리 시스템(Volatile Memory System)과 달리 저장 시스템(Storage System)은 학습 데이터셋(Training Dataset), 모델 파라미터(Model Parameter), 체크포인트(Checkpoint), 추론 결과(Inference Result), 운영 기록(Operational Record)을 지속적으로 보존한다. 저장 시스템의 성능은 AI 애플리케이션의 효율성(Efficiency), 확장성(Scalability), 신뢰성(Reliability)에 직접적인 영향을 미친다.

전통적인 저장장치 아키텍처는 회전하는 플래터(Rotating Platter)에 정보를 자기적으로 저장하는 하드 디스크 드라이브(Hard Disk Drive, HDD)를 기반으로 한다. HDD는 상대적으로 낮은 테라바이트당 비용(Cost per Terabyte)으로 대용량 저장 공간을 제공하므로 과거 데이터셋(Historical Dataset), 백업 저장소(Backup Repository), 장기 보관 저장장치(Long-term Archival Storage)에 적합하다. 그러나 기계적 움직임(Mechanical Movement)은 접근 지연시간(Access Latency)을 발생시키고 임의 입출력 성능(Random Input/Output Performance)을 제한하므로 지연시간에 민감한 AI 작업부하(Latency-sensitive AI Workload)에는 상대적으로 적합하지 않다.

솔리드 스테이트 드라이브(Solid-State Drive, SSD)는 일반적으로 NAND 플래시(NAND Flash)와 같은 비휘발성 반도체 메모리(Non-volatile Semiconductor Memory)를 사용하여 기계적 구성요소 없이 정보를 저장한다. HDD와 비교하여 SSD는 일반적으로 낮은 접근 지연시간, 높은 임의 접근 성능(Random Access Performance), 우수한 기계적 진동 저항성(Mechanical Vibration Resistance)을 제공한다. 이러한 특성으로 인해 SSD는 활성 학습 데이터셋(Active Training Dataset), 모델 저장소(Model Repository), 전처리 파이프라인(Preprocessing Pipeline), 빈번하게 접근하는 추론 자원(Inference Resource)에 특히 적합하다.

비휘발성 메모리 익스프레스(Non-Volatile Memory Express, NVMe)는 비휘발성 메모리 장치(Non-volatile Memory Device)의 병렬성(Parallelism)과 성능을 최대한 활용하도록 설계된 저장장치 통신 프로토콜(Storage Communication Protocol)이다. NVMe SSD는 일반적으로 주변장치 구성요소 상호연결 익스프레스(Peripheral Component Interconnect Express, PCIe) 인터페이스를 통해 통신하며, 다중 명령 큐(Multiple Command Queue)와 높은 동시 입출력 성능(Concurrent Input/Output Performance)을 지원한다. 이러한 아키텍처는 프로토콜 오버헤드(Protocol Overhead)를 감소시키고 현대 AI 컴퓨팅 플랫폼(AI Computing Platform)에 효율적인 데이터 공급(Data Delivery)을 가능하게 한다.

저장장치 성능(Storage Performance)은 순차 처리량(Sequential Throughput), 임의 접근 성능(Random Access Performance), 초당 입출력 연산 횟수(Input/Output Operations per Second, IOPS), 접근 지연시간(Access Latency), 큐 깊이(Queue Depth)로 특성화된다. 순차 처리량은 대규모 모델 체크포인트(Large Model Checkpoint)를 적재하거나 연속적으로 배치된 학습 데이터셋(Contiguous Training Dataset)을 읽을 때 특히 중요하다. 임의 접근 성능은 다수의 소규모 파일(Small File)을 처리하거나 개별 샘플(Individual Sample)을 검색하고 분산 특징 저장소(Distributed Feature Repository)에 접근할 때 더욱 중요해진다.

직접 연결 저장장치(Direct-Attached Storage, DAS)는 로컬 인터페이스(Local Interface)를 통해 저장장치를 개별 컴퓨팅 서버(Computing Server)에 직접 연결한다. 이러한 아키텍처는 상대적으로 단순한 배포(Deployment), 예측 가능한 접근 성능(Predictable Access Performance), 낮은 통신 오버헤드(Communication Overhead)를 제공한다. 로컬 NVMe 저장장치(Local NVMe Storage)는 데이터셋 캐싱(Dataset Caching), 임시 연산 파일(Temporary Computational File), 중간 체크포인트(Intermediate Checkpoint)를 위해 AI 서버에서 빈번하게 사용된다. 다만 저장 용량과 접근 가능성(Accessibility)은 개별 컴퓨팅 노드(Computing Node)에 종속된다.

네트워크 연결 저장장치(Network-Attached Storage, NAS)는 네트워크 파일 시스템(Network File System, NFS)과 서버 메시지 블록(Server Message Block, SMB) 등의 네트워크 통신 프로토콜(Network Communication Protocol)을 통해 공유 파일 수준 저장 서비스(Shared File-level Storage Service)를 제공한다. 여러 컴퓨팅 노드는 독립적인 복사본(Independent Copy)을 유지하지 않고도 공통 데이터셋(Common Dataset)과 모델 저장소에 접근할 수 있다. NAS는 중앙집중식 데이터 관리(Centralized Data Management)를 단순화하지만, 네트워크 대역폭(Network Bandwidth), 메타데이터 연산(Metadata Operation), 동시 접근 패턴(Concurrent Access Pattern)은 분산 AI 학습(Distributed AI Training) 과정에서 성능을 제한할 수 있다.

저장장치 영역 네트워크(Storage Area Network, SAN)는 컴퓨팅 서버가 원격 저장 볼륨(Remote Storage Volume)에 접근할 수 있도록 네트워크 기반 블록 저장장치(Network-based Block Storage)를 제공한다. 파이버 채널(Fibre Channel, FC), 인터넷 소형 컴퓨터 시스템 인터페이스(Internet Small Computer Systems Interface, iSCSI), 패브릭 기반 NVMe(NVMe over Fabrics, NVMe-oF)와 같은 기술은 서로 다른 성능 및 배포 요구사항(Deployment Requirement)을 지원한다. SAN 아키텍처는 일반적으로 중앙집중식 저장장치 관리(Centralized Storage Management), 고가용성(High Availability), 신뢰성 높은 데이터 접근(Reliable Data Access)을 요구하는 기업 환경(Enterprise Environment)에서 활용된다.

분산 파일 시스템(Distributed File System)은 더 큰 총 저장 용량(Aggregate Storage Capacity), 처리량(Throughput), 장애 허용성(Fault Tolerance)을 달성하기 위해 데이터와 저장 연산(Storage Operation)을 여러 서버에 분산한다. Lustre, CephFS, BeeGFS와 같은 기술은 동시 접근 요구사항(Concurrent Access Requirement)을 갖는 대규모 컴퓨팅 환경(Large-scale Computing Environment)을 지원한다. 파일 내용(File Content)과 메타데이터 연산을 여러 저장 자원(Storage Resource)에 분산함으로써 이러한 아키텍처는 개별 서버의 병목현상(Server Bottleneck)을 감소시키고 대규모 AI 컴퓨팅 클러스터(AI Computing Cluster)를 지원할 수 있다.

객체 저장장치(Object Storage)는 정보를 데이터(Data), 메타데이터(Metadata), 고유 식별자(Unique Identifier)를 포함하는 독립적으로 식별 가능한 객체(Object)로 구성한다. 기존의 계층적 파일 시스템(Hierarchical File System)과 달리 객체 저장장치는 일반적으로 애플리케이션 프로그래밍 인터페이스(Application Programming Interface, API)를 통해 접근 기능을 제공한다. 객체 저장장치의 확장성, 데이터 내구성(Data Durability), 유연한 메타데이터 관리(Flexible Metadata Management)는 대규모 AI 데이터셋, 모델 아카이브(Model Archive), 데이터 레이크(Data Lake), 클라우드 네이티브 머신러닝 인프라(Cloud-native Machine Learning Infrastructure)에 적합한 특성을 제공한다.

계층적 저장장치 관리(Hierarchical Storage Management, HSM)는 데이터 접근 빈도(Data Access Frequency), 성능 요구사항(Performance Requirement), 경제적 고려사항(Economic Consideration)에 따라 여러 저장 기술을 결합한다. 빈번하게 접근하는 정보는 고성능 저장 계층(High-performance Storage Tier)에 유지되며, 접근 빈도가 낮은 정보는 비용이 낮고 용량 중심적인 저장장치(Capacity-oriented Storage)로 이동된다. 자동화된 데이터 마이그레이션(Automated Data Migration)과 생애주기 정책(Lifecycle Policy)은 저장장치 비용(Storage Expenditure), 데이터 검색 성능(Retrieval Performance), 자원 활용률(Resource Utilization) 사이의 균형을 유지하는 데 기여한다.

AI 학습 파이프라인(AI Training Pipeline)은 연산 가속기(Computational Accelerator)에 데이터를 지속적으로 공급할 수 있는 저장장치 아키텍처를 요구한다. 불충분한 저장장치 처리량(Storage Throughput), 비효율적인 파일 구성(File Organization), 과도한 메타데이터 요청(Metadata Request)은 고가의 GPU를 유휴 상태(Idle State)로 만들 수 있다. 데이터셋 샤딩(Dataset Sharding), 비동기 사전 인출(Asynchronous Prefetching), 로컬 캐싱(Local Caching), 병렬 데이터 적재(Parallel Data Loading)는 데이터 검색과 연산을 중첩(Overlapping)하고 반복적인 저장장치 연산을 감소시킴으로써 저장장치 접근 효율성(Storage Access Efficiency)을 향상시킨다.

모델 체크포인팅(Model Checkpointing)은 대규모 신경망 학습(Large-scale Neural Network Training) 과정에서 상당한 저장 용량 요구사항(Storage Capacity Requirement)을 발생시킨다. 체크포인트는 모델 파라미터, 최적화기 상태(Optimizer State), 난수 생성기 상태(Random Number Generator State), 학습 복구(Training Recovery)에 필요한 기타 정보를 포함할 수 있다. 비동기 체크포인트 기록(Asynchronous Checkpoint Writing), 분산 체크포인팅(Distributed Checkpointing), 증분 저장 전략(Incremental Storage Strategy)은 학습 중단(Training Interruption)을 감소시키면서 복구 능력(Recovery Capability)과 전체 인프라 신뢰성(Infrastructure Reliability)을 향상시킬 수 있다.

저장장치 신뢰성(Storage Reliability)과 보안(Security)은 AI 자원의 무결성(Integrity)과 가용성(Availability)을 유지하는 데 필수적이다. 독립 디스크 중복 배열(Redundant Array of Independent Disks, RAID), 데이터 복제(Replication), 소거 코딩(Erasure Coding), 체크섬(Checksum), 스냅샷(Snapshot), 백업 메커니즘(Backup Mechanism)은 서로 다른 장애 시나리오(Failure Scenario)에 대응한다. 암호화(Encryption), 접근 제어(Access Control), 감사 로깅(Audit Logging)은 민감한 정보(Sensitive Information)를 보호하며, 데이터 버전 관리(Data Versioning)와 보존 정책(Retention Policy)은 재현성(Reproducibility), 거버넌스(Governance), 운영 책임성(Operational Accountability)을 지원한다.

미래의 AI 저장장치 아키텍처는 고대역폭 연결성(High-bandwidth Connectivity), 가속기 직접 접근(Direct Accelerator Access), 지능형 데이터 배치(Intelligent Data Placement), 분산 컴퓨팅 플랫폼(Distributed Computing Platform)과의 통합에 더욱 중점을 둘 것이다. GPUDirect Storage(GDS), 패브릭 기반 NVMe(NVMe-oF), 연산형 저장장치(Computational Storage)와 같은 기술은 불필요한 데이터 이동(Data Movement)과 호스트 처리 오버헤드(Host Processing Overhead)를 감소시킬 수 있다. 궁극적으로 저장장치, 네트워킹(Networking), 메모리(Memory), 연산(Computation)의 통합적인 최적화(Coordinated Optimization)는 확장성과 비용 효율성(Cost Efficiency)을 갖춘 AI 인프라를 구현하는 데 필수적인 요소로 남을 것이다.

## 04.04 Data Access Patterns

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 접근 패턴(Data Access Pattern)은 연산 프로세스(Computational Process)가 메모리 및 저장 시스템(Memory and Storage System) 전반에서 정보를 검색하고 수정하는 순서(Order), 빈도(Frequency), 위치(Location), 타이밍(Timing)을 의미한다. 인공지능 인프라(Artificial Intelligence Infrastructure)에서 이러한 패턴은 연산 처리량(Computational Throughput), 메모리 대역폭 활용률(Memory Bandwidth Utilization), 접근 지연시간(Access Latency), 에너지 소비량(Energy Consumption)에 상당한 영향을 미친다. 높은 성능을 갖춘 AI 가속기(AI Accelerator)라도 데이터 접근이 비효율적으로 구성되면 낮은 성능을 나타낼 수 있다.

순차 접근(Sequential Access)은 연속적인 메모리 주소(Memory Address) 또는 저장 위치(Storage Location)에서 정보를 검색하는 기본적인 데이터 접근 패턴이다. 이러한 패턴은 메모리 컨트롤러(Memory Controller)와 저장장치(Storage Device)가 트랜잭션 오버헤드(Transaction Overhead)를 최소화하면서 대규모 연속 데이터 블록(Contiguous Data Block)을 효율적으로 전송할 수 있도록 한다. 순차 접근은 모델 파라미터 적재(Model Parameter Loading), 대규모 텐서 처리(Large Tensor Processing), 학습 데이터셋 읽기(Training Dataset Reading), 모델 체크포인트 전송(Model Checkpoint Transfer)에 특히 유리하다.

임의 접근(Random Access)은 연산 프로세스가 비연속적인 메모리 주소 또는 저장 위치에서 정보를 검색할 때 발생한다. 순차 접근과 달리 임의 접근은 추가적인 지연시간, 캐시 미스(Cache Miss), 단편화된 메모리 트랜잭션(Fragmented Memory Transaction)을 빈번하게 발생시킨다. 임베딩 테이블(Embedding Table), 그래프 신경망(Graph Neural Network, GNN), 추천 시스템(Recommendation System), 희소 데이터 구조(Sparse Data Structure)를 포함하는 AI 작업부하(AI Workload)는 특수한 최적화(Specialized Optimization)가 필요한 불규칙 접근 패턴(Irregular Access Pattern)을 나타내는 경우가 많다.

시간적 지역성(Temporal Locality)은 연산 프로세스가 비교적 짧은 시간 내에 최근 사용한 정보에 반복적으로 접근하는 경향을 의미한다. 신경망 연산(Neural Network Operation)은 모델 가중치(Model Weight), 활성화 텐서(Activation Tensor), 중간 연산 결과(Intermediate Computational Result)를 빈번하게 재사용한다. 자주 접근하는 정보를 레지스터(Register), 캐시 메모리(Cache Memory), 공유 메모리(Shared Memory)에 유지하면 외부 메모리 트래픽(External Memory Traffic)이 감소하고 반복 연산(Repetitive Operation) 전반의 연산 효율성(Computational Efficiency)이 향상된다.

공간적 지역성(Spatial Locality)은 이전에 접근한 메모리 주소 주변에 위치한 정보에 접근하는 경향을 의미한다. 연속적 텐서 레이아웃(Contiguous Tensor Layout)과 구조화된 수학적 연산(Structured Mathematical Operation)은 메모리 시스템이 효율적인 블록 전송(Block Transfer)을 통해 인접한 데이터 요소(Data Element)를 검색할 수 있도록 한다. 낮은 공간적 지역성은 캐시 미스와 메모리 트랜잭션 오버헤드를 증가시킬 수 있으며, 특히 다차원 텐서(Multidimensional Tensor)에 불규칙 인덱싱(Irregular Indexing) 또는 비효율적인 순회 순서(Traversal Order)를 사용하여 접근하는 경우 이러한 문제가 두드러진다.

스트라이드 접근(Strided Access)은 연속적인 메모리 요청(Memory Request)이 인접한 주소를 대상으로 하지 않고 일정한 간격(Interval)을 유지할 때 발생한다. 이러한 패턴은 행렬 전치(Matrix Transposition), 다차원 텐서 조작(Multidimensional Tensor Manipulation), 합성곱 연산(Convolution Operation), 과학적 컴퓨팅(Scientific Computing)에서 빈번하게 나타난다. 큰 메모리 스트라이드(Memory Stride)는 캐시 활용률(Cache Utilization)과 유효 대역폭(Effective Bandwidth)을 감소시킬 수 있으므로 텐서 레이아웃 변환(Tensor Layout Transformation)과 반복문 재구성(Loop Reorganization)은 중요한 최적화 기술이 된다.

병합 메모리 접근(Coalesced Memory Access)은 여러 병렬 스레드(Parallel Thread)가 동시에 메모리 연산(Memory Operation)을 수행하는 GPU 아키텍처(GPU Architecture)에서 특히 중요하다. 인접한 스레드가 적절하게 정렬된 연속 메모리 주소에 접근하면 각각의 요청을 더 적은 수의 메모리 트랜잭션으로 통합할 수 있다. 비병합 메모리 접근(Non-coalesced Memory Access)은 트랜잭션 오버헤드를 증가시키며, 높은 이론적 하드웨어 성능(Theoretical Hardware Capability)에도 불구하고 유효 메모리 대역폭(Effective Memory Bandwidth)을 상당히 감소시킬 수 있다.

수집 및 분산 연산(Gather and Scatter Operation)은 고급 AI 알고리즘(Advanced AI Algorithm)에서 일반적으로 나타나는 불규칙 데이터 접근 메커니즘(Irregular Data Access Mechanism)이다. 수집 연산(Gather Operation)은 인덱스로 지정된 여러 위치에서 정보를 검색하며, 분산 연산(Scatter Operation)은 선택된 메모리 주소에 결과를 분배한다. 이러한 패턴은 희소 텐서 처리(Sparse Tensor Processing), 그래프 기반 연산(Graph-based Computation), 임베딩 연산(Embedding Operation)에 필수적이지만, 불규칙한 메모리 참조(Irregular Memory Reference)는 병렬 실행(Parallel Execution)과 캐싱(Caching)을 복잡하게 만들 수 있다.

데이터 레이아웃(Data Layout)은 다차원 정보(Multidimensional Information)가 메모리 내부에서 물리적으로 구성되는 방식을 결정한다. 행 우선 레이아웃(Row-major Layout), 열 우선 레이아웃(Column-major Layout), 텐서 차원 순서(Tensor Dimension Ordering), 메모리 정렬(Memory Alignment)은 연산 커널(Computational Kernel)의 효율성에 영향을 미친다. 하드웨어 실행 패턴(Hardware Execution Pattern)에 부합하는 레이아웃을 선택하면 공간적 지역성, 벡터화(Vectorization), 메모리 트랜잭션 효율성(Memory Transaction Efficiency)이 향상되며, 연산자(Computational Operator) 사이에서 발생하는 불필요한 데이터 변환(Data Transformation)을 감소시킬 수 있다.

신경망 학습(Neural Network Training) 과정의 데이터 접근 패턴은 순전파(Forward Propagation), 역전파(Backward Propagation), 파라미터 갱신(Parameter Update) 단계에 따라 서로 다르게 나타난다. 순전파는 모델 가중치에 반복적으로 접근하고 활성화 텐서를 생성하는 반면, 역전파는 기울기(Gradient)를 계산하기 위해 저장된 활성화 값을 검색한다. 최적화기 연산(Optimizer Operation)은 파라미터 갱신과 최적화기 상태(Optimizer State)를 통해 추가적인 메모리 트래픽(Memory Traffic)을 발생시키며, 사용 가능한 메모리 자원(Memory Resource)에 대한 부담을 증가시킨다.

대규모 언어 모델(Large Language Model, LLM)의 추론은 모델 가중치와 키-값 캐시(Key-Value Cache, KV Cache)에 관련된 특유의 데이터 접근 패턴을 발생시킨다. 자기회귀 토큰 생성(Autoregressive Token Generation)은 캐싱된 어텐션 정보(Cached Attention Information)를 읽고 확장하면서 모델 파라미터에 반복적으로 접근한다. 문맥 길이(Context Length)와 동시 요청량(Concurrent Request Volume)이 증가함에 따라 효율적인 캐시 구성(Cache Organization), 메모리 할당(Memory Allocation), 요청 스케줄링(Request Scheduling)은 추론 처리량(Inference Throughput)과 응답 지연시간(Response Latency)을 적절하게 유지하는 데 필수적인 요소가 된다.

저장장치 수준의 접근 패턴(Storage-level Access Pattern)은 정보가 연산 가속기(Computational Accelerator)에 도달하기 이전의 AI 데이터 파이프라인(AI Data Pipeline) 효율성에 영향을 미친다. 수백만 개의 소규모 파일(Small File)을 읽는 과정은 상당한 메타데이터(Metadata) 및 입출력 오버헤드(Input/Output Overhead)를 발생시킬 수 있는 반면, 통합 데이터셋 형식(Consolidated Dataset Format)은 더욱 효율적인 순차 전송(Sequential Transfer)을 가능하게 한다. 데이터셋 샤딩(Dataset Sharding), 비동기 사전 인출(Asynchronous Prefetching), 병렬 데이터 적재(Parallel Data Loading), 로컬 캐싱(Local Caching)은 대규모 학습(Large-scale Training) 과정에서 지속적인 데이터 공급(Continuous Data Delivery)을 유지하는 데 기여한다.

분산 AI 시스템(Distributed AI System)은 데이터 접근 범위가 로컬 메모리(Local Memory), 원격 가속기 메모리(Remote Accelerator Memory), 호스트 메모리(Host Memory), 네트워크 연결 저장장치(Network-connected Storage) 전반으로 확장되므로 추가적인 복잡성(Complexity)을 발생시킨다. 통신 패턴(Communication Pattern)은 네트워크 토폴로지(Network Topology), 인터커넥트 대역폭(Interconnect Bandwidth), 동기화 요구사항(Synchronization Requirement)을 고려해야 한다. 지역성 인식 작업부하 배치(Locality-aware Workload Placement), 분산 캐싱(Distributed Caching), 통신 스케줄링(Communication Scheduling)은 불필요한 원격 데이터 전송(Remote Data Transfer)을 감소시키고 전체 시스템 수준의 자원 활용률(System-wide Resource Utilization)을 향상시킨다.

데이터 접근 패턴의 성능 분석(Performance Analysis)을 위해서는 캐시 적중률(Cache Hit Rate), 메모리 트랜잭션 효율성, 유효 대역폭, 접근 지연시간, 프로세서 정체 사이클(Processor Stall Cycle)을 모니터링해야 한다. 하드웨어 성능 카운터(Hardware Performance Counter)와 프로파일링 도구(Profiling Tool)는 비효율적인 메모리 연산을 식별하고 메모리 성능 제한 작업부하(Memory-bound Workload)와 연산 성능 제한 작업부하(Compute-bound Workload)를 구분하는 데 기여한다. 대표성 있는 벤치마킹(Representative Benchmarking)은 엔지니어가 실제 운영 조건(Realistic Operating Condition)에서 최적화 전략(Optimization Strategy)을 평가할 수 있도록 한다.

미래의 AI 인프라는 메모리 인식 컴파일러(Memory-aware Compiler), 적응형 캐싱(Adaptive Caching), 지능형 사전 인출(Intelligent Prefetching), 자동화된 데이터 레이아웃 최적화(Automated Data Layout Optimization)를 더욱 적극적으로 통합할 것이다. 메모리 내 연산(Processing-in-Memory, PIM)과 이기종 메모리 시스템(Heterogeneous Memory System) 등의 새로운 아키텍처는 불필요한 데이터 전송을 추가적으로 감소시킬 수 있다. 궁극적으로 데이터 접근 패턴에 대한 이해와 최적화는 확장성(Scalability), 신뢰성(Reliability), 비용 효율성(Cost Efficiency), 에너지 효율성(Energy Efficiency)을 갖춘 AI 시스템을 구현하는 데 필수적인 요소로 남을 것이다.

## 04.05 AI Memory Optimization

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

AI 메모리 최적화(AI Memory Optimization)는 인공지능 작업부하(Artificial Intelligence Workload) 전반에서 메모리 활용률(Memory Utilization)을 향상시키고, 불필요한 데이터 이동(Data Movement)을 감소시키며, 연산 효율성(Computational Efficiency)을 극대화하는 체계적인 과정이다. 메모리 계층 구조(Memory Hierarchy), 고대역폭 메모리(High Bandwidth Memory, HBM), DRAM, 캐시 시스템(Cache System), 저장장치 아키텍처(Storage Architecture), 데이터 접근 패턴(Data Access Pattern)을 기반으로 하드웨어 및 소프트웨어 최적화 기술(Hardware and Software Optimization Technique)을 통합하여 현대 신경망(Neural Network)의 지속적으로 증가하는 메모리 요구량(Memory Requirement)에 대응한다.

메모리 최적화는 AI 애플리케이션의 메모리 사용량(Memory Footprint)을 이해하는 것에서 시작된다. 신경망 학습(Neural Network Training) 과정에서 메모리 소비량(Memory Consumption)은 모델 파라미터(Model Parameter), 기울기(Gradient), 최적화기 상태(Optimizer State), 활성화 텐서(Activation Tensor), 임시 연산 버퍼(Temporary Computational Buffer)를 포함한다. 추론(Inference) 과정에서 메모리 요구량은 주로 모델 가중치(Model Weight), 중간 활성화 값(Intermediate Activation), 애플리케이션별 캐시(Application-specific Cache)로 구성된다. 이러한 구성요소를 식별함으로써 엔지니어는 효과적인 메모리 할당 전략(Memory Allocation Strategy)을 수립할 수 있다.

혼합 정밀도 연산(Mixed-precision Computation)은 적절한 연산에 낮은 정밀도의 수치 표현(Lower-precision Numerical Representation)을 활용하여 메모리 소비량을 감소시킨다. FP16과 BF16 등의 형식은 FP32보다 적은 저장 공간을 요구하며, FP8은 이를 지원하는 하드웨어에서 추가적인 메모리 절감(Memory Saving)을 제공할 수 있다. 수치적으로 민감한 연산(Numerically Sensitive Operation)에 높은 정밀도를 유지하면 연산 안정성(Computational Stability)을 보존하는 데 도움이 된다. 혼합 정밀도 기술(Mixed-precision Technique)은 메모리 대역폭 활용률(Memory Bandwidth Utilization)과 산술 연산 처리량(Arithmetic Throughput)을 동시에 향상시킬 수 있다.

양자화(Quantization)는 모델 가중치와 일부 구현에서 활성화 텐서를 INT8 및 INT4와 같은 저비트 수치 형식(Lower-bit Numerical Format)으로 표현함으로써 메모리 요구량을 추가적으로 감소시킨다. 더 작은 수치 표현(Numerical Representation)은 모델 저장 공간 요구량(Model Storage Requirement)을 감소시키고 메모리 전송량(Memory Transfer Volume)을 줄인다. 그러나 양자화는 메모리 절감, 수치 정확도(Numerical Accuracy), 하드웨어 호환성(Hardware Compatibility), 양자화 및 역양자화(Quantization and Dequantization)에 수반되는 연산 오버헤드(Computational Overhead) 사이의 균형을 신중하게 고려해야 한다.

활성화 체크포인팅(Activation Checkpointing)은 순전파(Forward Propagation) 과정에서 선택된 중간 활성화 값만을 유지함으로써 학습 메모리 소비량(Training Memory Consumption)을 감소시킨다. 저장되지 않은 활성화 값은 가속기 메모리(Accelerator Memory)에 지속적으로 저장하는 대신 역전파(Backward Propagation) 과정에서 재계산(Recomputation)된다. 이러한 접근방식은 추가적인 연산을 수행하는 대가로 메모리 요구량을 감소시키며, 기존 하드웨어 제약(Hardware Constraint) 내에서 더 큰 모델(Larger Model), 더 긴 입력 시퀀스(Longer Input Sequence), 증가된 배치 크기(Increased Batch Size)를 지원할 수 있도록 한다.

기울기 누적(Gradient Accumulation)은 전체 배치(Batch)에 대한 활성화 값을 동시에 저장하지 않고도 더 큰 유효 배치 크기(Effective Batch Size)를 사용하여 신경망을 학습할 수 있도록 한다. 개별 마이크로 배치(Micro-batch)는 순차적으로 처리되며, 모델 파라미터가 갱신되기 전에 각각의 기울기가 누적된다. 이러한 기술은 최대 활성화 메모리 소비량(Peak Activation Memory Consumption)을 감소시키지만, 추가적인 실행 오버헤드(Execution Overhead)를 발생시킬 수 있으며 기울기 스케일링(Gradient Scaling)과 동기화(Synchronization)에 대한 신중한 관리가 필요하다.

메모리 효율적 분산 학습(Memory-efficient Distributed Training)은 모델 파라미터, 기울기, 최적화기 상태를 여러 연산 장치(Computational Device)에 분할하여 배치한다. 완전 샤딩 데이터 병렬화(Fully Sharded Data Parallel, FSDP)와 무중복 최적화기(Zero Redundancy Optimizer, ZeRO) 등의 접근방식은 가속기 전반에서 중복 메모리 할당(Redundant Memory Allocation)을 감소시킨다. 이러한 기술은 제한된 디바이스 메모리(Device Memory) 내에서 더 큰 모델을 학습할 수 있도록 하지만, 추가적인 통신(Communication)과 동기화로 인해 성능상의 상충관계(Performance Trade-off)가 발생할 수 있다.

메모리 오프로딩(Memory Offloading)은 가속기에서 즉각적인 접근이 필요하지 않은 경우 선택된 연산 데이터(Computational Data)를 가속기 메모리에서 호스트 DRAM(Host DRAM) 또는 영구 저장장치(Persistent Storage)로 이동시킨다. 모델 파라미터, 최적화기 상태, 활성화 텐서는 메모리 계층 구조의 여러 계층 사이에서 선택적으로 이동할 수 있다. 비동기 전송(Asynchronous Transfer)과 지능형 사전 인출(Intelligent Prefetching)은 데이터 이동과 연산을 중첩(Overlapping)하여 상대적으로 느린 메모리 자원(Memory Resource)에서 발생하는 성능 저하(Performance Penalty)를 감소시키는 데 기여한다.

메모리 할당 전략(Memory Allocation Strategy)은 사용 가능한 가속기 메모리의 실질적인 활용률(Practical Utilization)에 상당한 영향을 미친다. 서로 다른 크기의 텐서를 반복적으로 할당(Allocation)하고 해제(Deallocation)하는 과정은 메모리 단편화(Memory Fragmentation)를 발생시켜 후속 연산(Subsequent Operation)에 사용할 수 있는 메모리 용량을 감소시킬 수 있다. 메모리 풀링(Memory Pooling), 캐싱 할당기(Caching Allocator), 버퍼 재사용(Buffer Reuse), 정적 메모리 계획(Static Memory Planning)은 메모리 할당 오버헤드(Allocation Overhead)를 최소화하고 메모리 소비량의 예측 가능성(Predictability)을 향상시키는 데 기여한다.

연산자 융합(Operator Fusion)과 텐서 타일링(Tensor Tiling)은 불필요한 중간 텐서의 구체화(Intermediate Tensor Materialization)를 감소시키고 데이터 지역성(Data Locality)을 향상시킴으로써 메모리 접근(Memory Access)을 최적화한다. 융합 연산 커널(Fused Computational Kernel)은 중간 결과(Intermediate Result)를 외부 메모리(External Memory)로 반복적으로 전송하지 않고 여러 연산을 수행한다. 텐서 타일링은 대규모 연산 문제(Large Computational Problem)를 레지스터(Register), 공유 메모리(Shared Memory), 캐시(Cache)에 수용할 수 있는 작은 영역으로 분할하여 데이터 재사용(Data Reuse)과 유효 메모리 대역폭(Effective Memory Bandwidth)을 향상시킨다.

대규모 언어 모델(Large Language Model, LLM)의 추론은 문맥 길이(Context Length)와 동시 요청량(Concurrent Request Volume)에 따라 키-값 캐시(Key-Value Cache, KV Cache)가 증가하므로 특수한 메모리 최적화(Specialized Memory Optimization)를 요구한다. 페이지 기반 어텐션(PagedAttention), KV 캐시 양자화(KV Cache Quantization), 접두사 캐싱(Prefix Caching), 선택적 캐시 제거(Selective Cache Eviction)와 같은 기술은 메모리 활용률을 향상시킨다. 효율적인 캐시 관리(Cache Management)는 응답 지연시간(Response Latency), 생성 처리량(Generation Throughput), 모델 정확도(Model Accuracy) 사이의 균형을 유지하면서 추론 서버(Inference Server)가 더 많은 동시 요청(Simultaneous Request)을 수용할 수 있도록 한다.

메모리 최적화는 데이터 파이프라인(Data Pipeline)과 저장 시스템(Storage System)으로도 확장되어야 한다. 비동기 데이터 적재(Asynchronous Data Loading), 데이터셋 캐싱(Dataset Caching), 페이지 고정 호스트 메모리(Pinned Host Memory), 이중 버퍼링(Double Buffering)은 연산 가속기(Computational Accelerator)에 지속적인 데이터 공급(Continuous Data Delivery)을 유지하는 데 기여한다. 저장장치 접근(Storage Access), 전처리(Preprocessing), 메모리 전송(Memory Transfer), 모델 실행(Model Execution)을 중첩함으로써 이러한 기술은 가속기 유휴 시간(Accelerator Idle Time)을 감소시키고 비효율적인 데이터 이동이 지배적인 시스템 병목현상(System Bottleneck)이 되는 것을 방지한다.

엣지 AI(Edge AI)와 임베디드 시스템(Embedded System)은 사용 가능한 메모리 용량(Memory Capacity), 전력 예산(Power Budget), 열적 자원(Thermal Resource)이 제한되므로 특히 적극적인 메모리 최적화를 요구한다. 모델 가지치기(Model Pruning), 구조적 압축(Structured Compression), 양자화, 정적 텐서 할당(Static Tensor Allocation), 버퍼 재사용은 지능형 애플리케이션(Intelligent Application)이 자원 제약형 디바이스(Resource-constrained Device)에서 동작할 수 있도록 한다. 예측 가능한 메모리 소비량(Predictable Memory Consumption)은 실시간 로보틱스(Real-time Robotics)와 안전 필수 임베디드 애플리케이션(Safety-critical Embedded Application)에서 특히 중요하다.

효과적인 메모리 최적화를 위해서는 체계적인 프로파일링(Systematic Profiling)과 성능 평가(Performance Evaluation)가 필요하다. 주요 측정 항목(Measurement Metric)에는 최대 메모리 소비량(Peak Memory Consumption), 할당 메모리(Allocated Memory), 예약 메모리(Reserved Memory), 메모리 단편화, 캐시 적중률(Cache Hit Rate), 유효 메모리 대역폭, 데이터 전송 지연시간(Data Transfer Latency), 가속기 활용률(Accelerator Utilization)이 포함된다. 엔지니어는 수치 정확도, 실행 지연시간(Execution Latency), 처리량(Throughput), 에너지 소비량(Energy Consumption)을 종합적으로 고려하면서 대표성 있는 작업부하(Representative Workload)를 기반으로 최적화 전략(Optimization Strategy)을 평가해야 한다.

미래의 AI 메모리 최적화는 메모리 인식 컴파일러(Memory-aware Compiler), 적응형 런타임 시스템(Adaptive Runtime System), 이기종 메모리 아키텍처(Heterogeneous Memory Architecture), 자동화된 자원 스케줄링(Automated Resource Scheduling)을 더욱 적극적으로 통합할 것이다. 컴퓨트 익스프레스 링크(Compute Express Link, CXL), 메모리 풀링(Memory Pooling), 메모리 내 연산(Processing-in-Memory, PIM)과 같은 기술은 데이터 이동을 감소시키기 위한 추가적인 기회를 제공할 수 있다. 궁극적으로 알고리즘(Algorithm), 소프트웨어(Software), 메모리(Memory), 하드웨어(Hardware) 전반에 걸친 통합적인 최적화(Coordinated Optimization)는 확장성(Scalability)과 에너지 효율성(Energy Efficiency)을 갖춘 AI 인프라(AI Infrastructure)를 구현하는 데 필수적인 요소이다.
