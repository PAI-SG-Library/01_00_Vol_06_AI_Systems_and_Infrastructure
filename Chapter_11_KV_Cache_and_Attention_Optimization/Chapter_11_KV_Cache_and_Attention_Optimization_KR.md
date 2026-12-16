**Volume 06. AI Systems and Infrastructure**

# 11. KV Cache and Attention Optimization

## 11.00 KV Cache Fundamentals

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

키-값 캐시(Key-Value Cache, KV Cache)는 트랜스포머(Transformer) 기반의 대규모 언어 모델(Large Language Model, LLM)에서 자기회귀 추론(Autoregressive Inference)을 가속하기 위해 사용되는 핵심 메모리 최적화(Memory Optimization) 메커니즘이다. 이전에 처리된 토큰(Token)의 어텐션 표현(Attention Representation)을 반복적으로 계산하는 대신, 키(Key)와 값(Value) 텐서를 저장하여 이후 연산에서 재사용한다. 이러한 메커니즘은 중복 연산(Redundant Computation)을 크게 줄이고 토큰 생성 효율(Token Generation Efficiency)을 향상시킨다.

트랜스포머 아키텍처(Transformer Architecture)에서 어텐션 메커니즘(Attention Mechanism)은 각 입력 토큰에 대해 쿼리(Query, Q), 키(Key, K), 값(Value, V)이라는 세 가지 표현을 생성한다. 쿼리는 탐색하고자 하는 정보를 나타내며, 키는 쿼리와 비교되는 특성을 나타내고, 값은 문맥 표현(Contextual Representation)을 구성하는 데 사용되는 정보를 포함한다. 어텐션 점수(Attention Score)는 각 토큰이 다른 토큰의 정보를 얼마나 강하게 반영해야 하는지를 결정한다.

자기회귀 언어 모델(Autoregressive Language Model)은 한 번에 하나의 토큰을 생성하면서 출력 시퀀스(Output Sequence)를 구성한다. 새롭게 생성되는 각 토큰은 시퀀스 내의 이전 토큰에 의존한다. 캐싱(Caching)을 사용하지 않으면 모델은 지속적으로 증가하는 시퀀스를 반복적으로 처리하고, 각 생성 단계에서 중간 어텐션 표현(Intermediate Attention Representation)을 다시 계산한다. 이러한 연산 중복은 문맥 길이(Context Length)와 생성 토큰 수가 증가할수록 더 많은 연산 비용을 발생시킨다.

KV 캐시(KV Cache)는 이전 추론 단계에서 계산된 키와 값 텐서(Key and Value Tensor)를 보존함으로써 이러한 비효율성을 해결한다. 새로운 토큰이 입력되면 모델은 해당 토큰의 쿼리, 키, 값 표현을 계산하는 동시에 이전에 저장된 키와 값을 불러온다. 새롭게 계산된 키와 값 텐서는 기존 캐시에 추가되며, 이후의 어텐션 연산(Attention Computation)은 이전 표현을 다시 계산하지 않고 재사용할 수 있다.

자기회귀 언어 모델의 추론 과정(Inference Process)은 일반적으로 사전 채우기(Prefill)와 디코딩(Decoding)이라는 두 가지 단계로 구성된다. 사전 채우기 단계에서는 모델이 전체 입력 프롬프트(Input Prompt)를 처리하고, 어텐션 표현을 계산하며, 각 트랜스포머 계층(Transformer Layer)의 KV 캐시를 초기화한다. 이 단계는 일반적으로 상당한 병렬 연산(Parallel Computation)을 수반하며, 첫 번째 토큰 생성 시간(Time to First Token, TTFT)에 큰 영향을 미친다.

디코딩 단계에서는 모델이 KV 캐시를 지속적으로 갱신하면서 후속 토큰을 순차적으로 생성한다. 각각의 새로운 쿼리는 캐시에 저장된 키와 값과 상호작용하여 예측에 필요한 문맥 정보(Contextual Information)를 결정한다. 캐싱은 중복된 투영 연산(Projection Computation)과 이전 토큰에 대한 반복 연산을 제거하지만, 어텐션은 각 생성 단계에서 여전히 관련된 이전 표현에 접근해야 한다.

KV 캐싱의 연산상 이점은 장문맥 언어 모델(Long-Context Language Model)에서 특히 중요하다. 캐싱을 사용하지 않고 전체 시퀀스를 반복적으로 처리하면 상당한 연산 오버헤드(Computational Overhead)가 발생한다. 캐싱을 적용하면 기존의 밀집 어텐션(Dense Attention)에서 개별 디코딩 단계의 어텐션 연산량은 사용 가능한 문맥 길이에 비례하여 대략 선형적으로 증가한다. 그러나 전체 토큰 생성 과정에서 발생하는 누적 연산 비용(Cumulative Computational Cost)은 여전히 상당하다.

KV 캐시는 연산 효율성(Computational Efficiency)과 메모리 사용량(Memory Consumption) 사이에 중요한 상충 관계(Trade-off)를 형성한다. 캐시에 저장된 텐서는 전체 생성 과정에서 접근 가능한 상태로 유지되어야 하며, 전체 크기는 트랜스포머 계층 수, 시퀀스 길이(Sequence Length), 배치 크기(Batch Size), 키-값 헤드(Key-Value Head) 수, 헤드 차원(Head Dimension), 수치 정밀도(Numerical Precision)에 따라 증가한다. 따라서 캐시 용량(Cache Capacity)은 대규모 추론 인프라(Large-Scale Inference Infrastructure)의 주요 제약 조건이 된다.

일반적인 KV 캐시의 대략적인 메모리 요구량(Memory Requirement)은 트랜스포머 계층 수, 배치 크기, 시퀀스 길이, 키-값 헤드 수, 헤드 차원, 수치 요소당 바이트 수를 모두 곱한 후 2를 곱하여 계산할 수 있다. 계수 2는 키 텐서(Key Tensor)와 값 텐서(Value Tensor)를 모두 저장해야 한다는 점을 반영한다. 실제 메모리 사용량은 할당 오버헤드(Allocation Overhead), 메모리 정렬 요구사항(Memory Alignment Requirement), 런타임 메타데이터(Runtime Metadata)로 인해 더 커질 수 있다.

예를 들어, 32개의 트랜스포머 계층, 8개의 키-값 헤드, 128의 헤드 차원, 16비트 캐시 표현(16-bit Cache Representation)을 사용하는 트랜스포머는 시퀀스당 토큰 하나에 약 128 KiB의 KV 캐시 메모리를 필요로 한다. 따라서 32,768개의 토큰으로 구성된 문맥을 처리하려면 단일 시퀀스에 약 4 GiB의 캐시 메모리가 필요하다. 이는 모델 가중치(Model Weight), 임시 활성화 값(Temporary Activation), 기타 런타임 메모리 요구량과는 별도로 필요한 용량이다.

현대의 AI 가속기(AI Accelerator)는 일반적으로 활성 상태의 KV 캐시 텐서를 고대역폭 메모리(High Bandwidth Memory, HBM) 또는 기타 장치 로컬 메모리(Device-Local Memory)에 저장한다. 디코딩 과정에서 어텐션 연산은 이러한 텐서를 반복적으로 불러오기 때문에 상당한 메모리 트래픽(Memory Traffic)이 발생한다. 문맥 길이가 증가하면 가속기가 높은 연산 능력을 제공하더라도 추론 성능(Inference Performance)은 산술 연산 처리량(Arithmetic Throughput)보다 메모리 대역폭(Memory Bandwidth)에 의해 제한될 수 있다.

어텐션 헤드(Attention Head)의 구성은 KV 캐시 효율성에 직접적인 영향을 미친다. 다중 헤드 어텐션(Multi-Head Attention, MHA)은 각 어텐션 헤드에 대해 독립적인 키와 값 표현을 유지한다. 다중 쿼리 어텐션(Multi-Query Attention, MQA)은 여러 쿼리 헤드가 하나의 키-값 헤드를 공유하도록 구성하며, 그룹화 쿼리 어텐션(Grouped-Query Attention, GQA)은 쿼리 헤드 그룹 내에서 키-값 표현을 공유한다. 이러한 아키텍처적 접근 방식은 캐시 용량과 메모리 대역폭 요구량을 감소시킨다.

수치 정밀도(Numerical Precision) 역시 캐시 최적화(Cache Optimization)에서 중요한 역할을 한다. 일반적인 구현에서는 키와 값 텐서를 FP16 또는 BF16 형식으로 저장한다. FP8 및 INT8과 같은 저정밀도 형식(Lower-Precision Format)은 메모리 사용량과 데이터 이동(Data Movement)을 줄일 수 있다. 그러나 더욱 적극적인 양자화(Quantization)는 수치 오차(Numerical Error)를 발생시킬 수 있으므로 적절한 스케일링 전략(Scaling Strategy)과 다양한 워크로드(Workload)에 대한 생성 품질(Generation Quality) 검증이 필요하다.

추론 서버(Inference Server)가 서로 다른 시퀀스 길이를 가진 여러 동시 요청(Concurrent Request)을 처리할 때 캐시 관리(Cache Management)는 더욱 복잡해진다. 정적 메모리 할당(Static Memory Allocation)은 과도한 메모리 용량을 예약할 수 있으며, 동적 메모리 할당(Dynamic Memory Allocation)은 유연성을 향상시키지만 메모리 단편화(Memory Fragmentation)를 발생시킬 수 있다. 따라서 효율적인 캐시 관리를 위해서는 전체 요청 수명주기(Request Lifecycle)에 걸쳐 메모리 할당, 스케줄링(Scheduling), 회수(Reclamation), 재사용(Memory Reuse) 메커니즘을 조율해야 한다.

접두사 캐싱(Prefix Caching)은 여러 요청이 동일한 초기 토큰 시퀀스(Initial Token Sequence)를 공유할 때 추론 효율성을 향상시킬 수 있는 또 다른 방법이다. 이전에 계산된 키와 값 텐서를 재사용하면 반복적인 사전 채우기 연산(Prefill Computation)을 줄이고 응답 지연시간(Response Latency)을 개선할 수 있다. 그러나 캐시 재사용(Cache Reuse)을 위해서는 호환되는 모델 파라미터(Model Parameter), 토큰 시퀀스, 위치 정보(Positional Information), 어텐션 설정(Attention Configuration)이 필요하며, 사용자 간의 적절한 격리(User Isolation)도 보장되어야 한다.

분산 추론 환경(Distributed Inference Environment)에서는 모델 병렬화 전략(Model Parallelism Strategy)에 따라 KV 캐시 텐서를 여러 가속기에 분할하여 배치할 수 있다. 텐서 병렬화(Tensor Parallelism)는 아키텍처가 허용하는 경우 키-값 헤드를 여러 가속기에 분산할 수 있으며, 파이프라인 병렬화(Pipeline Parallelism)는 계층 배치(Layer Placement)에 따라 캐시된 표현을 분산한다. 통신 오버헤드(Communication Overhead)가 연산 및 메모리 효율성 향상 효과를 상쇄하지 않도록 효과적인 조율이 필요하다.

KV 캐싱의 효과는 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 출력 토큰당 처리 시간(Time per Output Token, TPOT), 생성 처리량(Generation Throughput), 메모리 활용률(Memory Utilization), 캐시 점유율(Cache Occupancy), 동시 요청 처리 용량(Concurrent Request Capacity)과 같은 지표를 사용하여 평가해야 한다. 측정 과정에서는 다양한 프롬프트 길이(Prompt Length), 출력 길이(Output Length), 배치 크기, 하드웨어 구성(Hardware Configuration)을 고려해야 한다. 이러한 지표는 캐시 관리가 전체 추론 성능과 운영 비용(Operating Cost)에 미치는 영향을 보여준다.

궁극적으로 KV 캐시는 자기회귀 추론을 반복적인 시퀀스 처리 방식에서 지속적으로 유지되는 중간 표현(Persistent Intermediate Representation)을 활용하는 점진적 연산(Incremental Computation) 방식으로 전환한다. 이러한 기본 원리는 페이지 기반 어텐션(PagedAttention), 플래시 어텐션(FlashAttention), 장문맥 최적화(Long-Context Optimization), 고급 LLM 추론 가속(LLM Inference Acceleration) 기술의 기반을 제공한다. 따라서 효율적인 캐시 관리는 확장성(Scalability), 응답성(Responsiveness), 경제적 지속 가능성(Economic Sustainability)을 갖춘 AI 인프라를 구축하는 데 필수적인 요소이다.

## 11.01 Attention Bottlenecks

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

어텐션 병목현상(Attention Bottleneck)은 트랜스포머(Transformer) 기반 인공지능 시스템, 특히 대규모 언어 모델(Large Language Model, LLM)에서 가장 중요한 성능 제한 요소 중 하나이다. 어텐션 메커니즘(Attention Mechanism)은 모델이 토큰(Token) 간의 복잡한 관계를 파악하고 문맥 표현(Contextual Representation)을 구성할 수 있도록 하지만, 연산 복잡도(Computational Complexity), 메모리 요구량(Memory Requirement), 데이터 이동 비용(Data Movement Cost)은 확장 가능한 추론 및 학습(Scalable Inference and Training)에 상당한 어려움을 발생시킨다.

기본적인 어텐션 연산(Attention Operation)은 쿼리(Query)와 키(Key) 표현 사이의 유사도 점수(Similarity Score)를 계산하고, 소프트맥스 함수(Softmax Function)를 통해 이러한 점수를 정규화(Normalization)하며, 값(Value) 표현의 가중 결합(Weighted Combination)을 계산하는 과정으로 구성된다. 기존의 밀집 자기 어텐션(Dense Self-Attention)에서는 각 토큰이 시퀀스(Sequence) 내에서 상호작용이 허용된 모든 토큰과 관계를 형성한다. 따라서 입력 시퀀스의 길이가 증가할수록 연산 요구량(Computational Requirement)이 급격하게 증가한다.

N개의 토큰으로 구성된 시퀀스에서 어텐션 차원(Attention Dimension)이 고정되어 있을 경우, 기존의 밀집 자기 어텐션은 시퀀스 길이에 대해 O(N²)으로 표현되는 이차 연산 복잡도(Quadratic Computational Complexity)를 나타낸다. 시퀀스 길이가 두 배로 증가하면 토큰 간 상호작용(Token Interaction)의 수는 약 네 배로 증가한다. 이러한 확장 특성(Scaling Behavior)은 문서 분석(Document Analysis), 멀티모달 추론(Multimodal Reasoning), 대화형 AI(Conversational AI), 자율 에이전트(Autonomous Agent) 응용 분야에서 장문맥 처리(Long-Context Processing)의 비용을 크게 증가시킨다.

메모리 사용량(Memory Consumption)은 또 다른 핵심 병목 요소이다. 기존의 어텐션 구현(Attention Implementation)은 각 어텐션 헤드(Attention Head)에 대해 N × N개의 요소를 포함하는 중간 어텐션 점수 행렬(Intermediate Attention Score Matrix)을 메모리에 명시적으로 생성할 수 있다. 이러한 행렬은 학습(Training) 및 프롬프트 처리(Prompt Processing) 과정에서 상당한 가속기 메모리(Accelerator Memory)를 소비한다. 충분한 연산 자원(Computational Resource)이 확보되어 있더라도 중간 메모리 요구량(Intermediate Memory Requirement)은 지원 가능한 최대 시퀀스 길이(Maximum Sequence Length)를 제한할 수 있다.

어텐션 병목현상은 산술 연산 복잡도(Arithmetic Complexity)에 의해서만 발생하는 것은 아니다. 현대의 GPU와 AI 가속기(AI Accelerator)는 특화된 행렬 곱셈 하드웨어(Matrix Multiplication Hardware)를 통해 높은 연산 처리량(Computational Throughput)을 제공하지만, 고대역폭 메모리(High Bandwidth Memory, HBM)에서 데이터에 접근하는 과정은 추가적인 지연시간(Latency)과 에너지 소비(Energy Consumption)를 발생시킨다. 외부 메모리(External Memory)와 온칩 저장장치(On-Chip Storage) 사이의 반복적인 데이터 전송(Data Transfer)은 연산 장치(Computational Unit)가 이론적인 최대 성능을 발휘하지 못하게 할 수 있다.

어텐션 병목현상의 특성은 자기회귀 추론(Autoregressive Inference)의 사전 채우기(Prefill) 단계와 디코딩(Decoding) 단계에서 크게 다르게 나타난다. 사전 채우기 단계에서는 모델이 고도로 병렬화된 행렬 연산(Parallel Matrix Operation)을 사용하여 입력 프롬프트(Input Prompt)를 처리하므로, 긴 시퀀스에서 어텐션 연산 부담이 특히 증가한다. 디코딩 단계에서는 개별 토큰이 순차적으로 처리되며, 이전 키-값 표현(Key-Value Representation)에 대한 반복적인 접근이 주요 성능 제한 요소가 되는 경우가 많다.

키-값 캐시(Key-Value Cache, KV Cache)는 이전에 계산된 키와 값 텐서(Key and Value Tensor)를 보존함으로써 중복 연산(Redundant Computation)을 감소시킨다. 그러나 이후의 어텐션 연산에서 이러한 표현을 불러와야 하는 요구사항까지 제거하는 것은 아니다. 문맥 길이(Context Length)가 증가함에 따라 각 디코딩 단계에서 접근해야 하는 캐시 정보(Cached Information)의 양도 증가하며, 이는 메모리 대역폭(Memory Bandwidth)에 대한 부담을 높이고 달성 가능한 토큰 생성 처리량(Token Generation Throughput)을 감소시킨다.

추론 시스템(Inference System)이 여러 동시 요청(Concurrent Request)을 처리할 때 메모리 용량 제한(Memory Capacity Limitation)은 더욱 심각해진다. 일반적으로 각 활성 시퀀스(Active Sequence)는 자체적인 KV 캐시를 필요로 하며, 요청마다 프롬프트 길이(Prompt Length)와 출력 길이(Output Length)가 크게 다를 수 있다. 대규모 캐시 할당(Cache Allocation)은 추가 요청에 사용할 수 있는 메모리를 감소시켜 유효 배치 크기(Effective Batch Size)와 가속기 활용률(Accelerator Utilization)을 제한하며, 요청 대기열 지연시간(Request Queuing Delay)을 증가시킬 수 있다.

어텐션 헤드(Attention Head)의 구성 역시 시스템 성능(System Performance)에 영향을 미친다. 다중 헤드 어텐션(Multi-Head Attention, MHA)은 각 어텐션 헤드에 대해 독립적인 키와 값 표현을 유지하므로 캐시 저장 요구량(Cache Storage Requirement)이 증가한다. 다중 쿼리 어텐션(Multi-Query Attention, MQA)과 그룹화 쿼리 어텐션(Grouped-Query Attention, GQA)은 키-값 표현을 공유함으로써 이러한 요구량을 감소시킨다. 다만 그 효과는 모델 아키텍처(Model Architecture), 구현 효율성(Implementation Efficiency), 품질 요구사항(Quality Requirement)에 따라 달라진다.

하드웨어 활용률(Hardware Utilization)은 연산량과 메모리 트래픽(Memory Traffic) 사이의 관계를 나타내는 어텐션 연산의 산술 집약도(Arithmetic Intensity)에 의해서도 영향을 받는다. 사전 채우기 단계의 대규모 행렬 연산(Large Matrix Operation)은 상대적으로 높은 산술 집약도를 달성할 수 있지만, 단일 토큰 디코딩(Single-Token Decoding)은 일반적으로 낮은 산술 집약도를 나타낸다. 이러한 차이는 가속기의 이론적 연산 성능(Theoretical Computational Performance)을 향상시키더라도 토큰 생성 속도(Generation Speed)가 반드시 비례하여 증가하지 않는 이유를 설명한다.

어텐션 병목현상은 분산 추론 아키텍처(Distributed Inference Architecture)에서도 발생할 수 있다. 텐서 병렬화(Tensor Parallelism)와 시퀀스 병렬화(Sequence Parallelism)는 어텐션 연산과 관련 텐서를 여러 가속기에 분산한다. 그러나 동기화(Synchronization), 집단 통신(Collective Communication), 원격 데이터 전송(Remote Data Transfer)은 추가적인 오버헤드(Overhead)를 발생시킨다. 불충분한 인터커넥트 대역폭(Interconnect Bandwidth)이나 과도한 통신 지연시간(Communication Latency)은 분산 연산(Distributed Computation)을 통해 얻을 수 있는 성능 향상 효과를 감소시킬 수 있다.

효율적인 어텐션 구현(Efficient Attention Implementation)은 메모리 접근 패턴(Memory Access Pattern)을 개선하고, 중간 텐서의 명시적 생성(Intermediate Tensor Materialization)을 감소시키며, 가속기 로컬 메모리(Accelerator-Local Memory) 내의 데이터 재사용(Data Reuse)을 증가시킴으로써 이러한 제한을 해결한다. 플래시 어텐션(FlashAttention)은 타일 기반 연산(Tiled Computation)과 온라인 소프트맥스(Online Softmax) 계산 방식을 사용하여 전체 어텐션 행렬을 외부 메모리에 저장하지 않도록 한다. 페이지 기반 어텐션(PagedAttention)은 동시 추론 요청에 대한 KV 캐시 할당 및 관리를 개선함으로써 상호 보완적인 문제를 해결한다.

장문맥 최적화(Long-Context Optimization)는 슬라이딩 윈도우 어텐션(Sliding-Window Attention), 희소 어텐션(Sparse Attention), 계층적 어텐션(Hierarchical Attention), 선택적 캐시 유지(Selective Cache Retention)와 같은 추가적인 전략을 도입한다. 이러한 접근 방식은 토큰 간의 상호작용을 제한하거나 재구성함으로써 연산 및 메모리 요구량을 감소시킨다. 정확 어텐션 구현(Exact Attention Implementation)과 달리 이러한 방법 중 일부는 모델이 활용할 수 있는 정보를 변경하며, 문맥 이해(Contextual Understanding)와 예측 품질(Prediction Quality) 사이의 상충 관계(Trade-off)를 발생시킬 수 있다.

수치 정밀도(Numerical Precision)는 어텐션 병목현상을 완화할 수 있는 또 다른 기회를 제공한다. 저정밀도 표현(Lower-Precision Representation)은 어텐션 텐서(Attention Tensor)와 KV 캐시 항목(KV Cache Entry)의 메모리 점유량(Memory Footprint)을 감소시키는 동시에 데이터 전송 요구량(Data Transfer Requirement)을 줄인다. 그러나 어텐션 점수(Attention Score)와 소프트맥스 정규화(Softmax Normalization)는 수치 오차(Numerical Error)에 민감할 수 있다. 따라서 모델 신뢰성(Model Reliability)을 유지하기 위해서는 적절한 스케일링(Scaling), 누적 연산 정밀도(Accumulation Precision), 워크로드별 검증(Workload-Specific Validation)이 필요하다.

어텐션 병목현상을 평가하기 위해서는 연산 제한(Computational Limitation)과 메모리 및 통신 제약(Memory and Communication Constraint)을 구분할 수 있는 측정이 필요하다. 주요 평가 지표에는 메모리 대역폭 활용률(Memory Bandwidth Utilization), 가속기 점유율(Accelerator Occupancy), 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 출력 토큰당 처리 시간(Time per Output Token, TPOT), 생성 처리량(Generation Throughput), 최대 메모리 사용량(Peak Memory Consumption)이 포함된다. 궁극적으로 확장 가능한 어텐션 최적화(Scalable Attention Optimization)를 구현하기 위해서는 모델 아키텍처, 수치 표현(Numerical Representation), 메모리 관리(Memory Management), 하드웨어 활용률, 추론 스케줄링(Inference Scheduling)에 대한 통합적인 개선이 필요하다.

## 11.02 PagedAttention

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

페이지 기반 어텐션(PagedAttention)은 대규모 언어 모델(Large Language Model, LLM)의 추론 효율성(Inference Efficiency)을 향상시키기 위해 설계된 메모리 관리(Memory Management) 및 어텐션 실행(Attention Execution) 기술이다. 운영체제(Operating System)에서 사용되는 페이징 메커니즘(Paging Mechanism)에서 영감을 얻은 PagedAttention은 연속적인 메모리 할당(Contiguous Memory Allocation)을 요구하는 대신 키-값 캐시(Key-Value Cache, KV Cache)를 고정 크기의 메모리 블록(Fixed-Size Memory Block)으로 구성한다. 이러한 접근 방식은 메모리 활용률(Memory Utilization)을 향상시키고, 메모리 단편화(Memory Fragmentation)를 감소시키며, 확장 가능한 추론 서비스(Scalable Inference Serving)를 가능하게 한다.

기존의 LLM 추론 시스템(LLM Inference System)은 개별 시퀀스(Sequence)와 관련된 키와 값 텐서(Key and Value Tensor)를 저장하기 위해 연속적인 메모리 영역(Contiguous Memory Region)을 할당하는 경우가 많다. 일반적으로 토큰 생성이 시작되기 전에 최종 출력 길이(Output Length)를 알 수 없기 때문에 이러한 시스템은 실제로 필요한 용량보다 더 많은 메모리를 예약할 수 있다. 이러한 과잉 할당(Overprovisioning)은 귀중한 가속기 메모리(Accelerator Memory)를 낭비하고 추론 서버(Inference Server)가 수용할 수 있는 동시 요청(Concurrent Request)의 수를 제한한다.

메모리 단편화(Memory Fragmentation)는 기존의 KV 캐시 관리(KV Cache Management)에서 또 다른 제한 요소로 작용한다. 내부 단편화(Internal Fragmentation)는 할당된 메모리가 시퀀스의 실제 저장 요구량(Storage Requirement)을 초과할 때 발생하며, 외부 단편화(External Fragmentation)는 사용 가능한 메모리가 서로 분리된 영역으로 나누어질 때 발생한다. 이러한 문제는 요청이 동적으로 유입되고 시퀀스 길이(Sequence Length)가 크게 달라지는 운영 환경(Production Environment)에서 더욱 중요해진다.

PagedAttention은 KV 캐시를 고정 크기의 블록으로 분할하고, 각 블록이 사전에 정의된 수의 토큰에 대한 키와 값 표현(Key and Value Representation)을 저장하도록 구성함으로써 이러한 제한을 해결한다. 추론 엔진(Inference Engine)은 전체 시퀀스에 필요한 메모리를 사전에 할당하는 대신 시퀀스가 증가함에 따라 추가 블록을 할당한다. 이러한 점진적 할당 전략(Incremental Allocation Strategy)은 불필요한 메모리 예약(Memory Reservation)을 감소시키고 유연한 시퀀스 확장(Sequence Expansion)을 지원한다.

이러한 아키텍처(Architecture)는 논리적 블록(Logical Block)과 물리적 블록(Physical Block)을 구분한다. 논리적 블록은 개별 요청 내에서 토큰이 순차적으로 구성되는 방식을 나타내며, 물리적 블록은 가속기에 할당된 실제 메모리 영역에 해당한다. 블록 테이블(Block Table)은 논리적 블록과 물리적 블록 사이의 매핑(Mapping)을 유지한다. 이를 통해 논리적으로 연속적인 시퀀스는 토큰 순서(Token Order)를 변경하지 않고도 비연속적인 물리적 메모리 위치(Noncontiguous Physical Memory Location)를 사용할 수 있다.

어텐션 연산(Attention Computation) 과정에서 PagedAttention 커널(Kernel)은 필요한 키와 값 텐서가 저장된 물리적 메모리 블록의 위치를 확인하기 위해 블록 테이블을 참조한다. 이러한 표현은 논리적 시퀀스 위치(Logical Sequence Position)에 따라 불러와 처리된다. 따라서 캐시된 텐서(Cached Tensor)가 서로 다른 메모리 위치에 분산되어 있더라도 어텐션 메커니즘(Attention Mechanism)은 올바르게 동작할 수 있으며, 연속적인 캐시 저장(Contiguous Cache Storage)에 대한 요구사항을 제거할 수 있다.

동적 블록 할당(Dynamic Block Allocation)은 자기회귀 디코딩(Autoregressive Decoding) 과정에서 특히 유리하다. 새로운 토큰이 생성되면 해당 토큰의 키와 값 표현은 현재 블록의 저장 용량이 가득 찰 때까지 추가된다. 추가 저장 공간이 필요해지면 사용 가능한 메모리 풀(Memory Pool)에서 새로운 물리적 블록을 할당한다. 요청 처리가 완료되면 다른 시퀀스와 공유되지 않는 블록을 해제하고, 다른 활성 요청(Active Request)이나 새롭게 유입되는 요청(Incoming Request)에 즉시 재사용할 수 있다.

PagedAttention은 동일한 토큰 접두사(Token Prefix)를 포함하는 시퀀스 사이에서 효율적인 메모리 공유(Memory Sharing)를 가능하게 한다. 동일한 키와 값 표현의 독립적인 복사본을 유지하는 대신 여러 시퀀스가 동일한 물리적 블록을 참조할 수 있다. 이러한 기능은 공유 시스템 프롬프트(Shared System Prompt), 병렬 샘플링(Parallel Sampling), 빔 탐색(Beam Search), 반복적인 문맥 정보(Contextual Information)를 포함하는 추론 워크로드(Inference Workload)에서 특히 유용하다.

기록 시 복사(Copy-on-Write, CoW) 메커니즘은 여러 시퀀스가 초기에는 캐시된 표현을 공유하지만 이후 서로 다른 방향으로 분기할 때 추가적인 유연성을 제공한다. 공유 블록(Shared Block)은 내부 내용이 변경되지 않는 동안 여러 시퀀스에서 계속 접근할 수 있다. 특정 시퀀스가 공유 블록을 수정해야 하는 경우 추론 엔진은 필요에 따라 별도의 복사본을 생성한다. 참조 계수(Reference Counting)는 물리적 블록이 더 이상 필요하지 않을 때만 회수(Reclamation)되도록 보장하는 데 도움을 준다.

PagedAttention과 연속 배치 처리(Continuous Batching)의 통합은 추론 서버의 효율성을 크게 향상시킨다. 연속 배치 처리는 모든 시퀀스의 처리가 완료될 때까지 기다리는 대신 각 토큰 생성 반복 단계(Generation Iteration) 사이에서 요청이 활성 배치(Active Batch)에 진입하거나 이탈할 수 있도록 한다. 동적 KV 캐시 할당(Dynamic KV Cache Allocation)은 서로 다른 길이의 시퀀스를 수용하면서 메모리 낭비를 감소시키고 가속기 활용률(Accelerator Utilization)을 향상시킴으로써 이러한 스케줄링 전략(Scheduling Strategy)을 보완한다.

블록 크기 선택(Block Size Selection)은 중요한 공학적 상충 관계(Engineering Trade-off)를 나타낸다. 작은 블록은 더욱 세밀한 할당 단위(Allocation Granularity)를 제공하고 부분적으로 채워진 블록 내부의 미사용 메모리(Unused Memory)를 감소시키지만, 블록 테이블의 크기와 관리 오버헤드(Management Overhead)를 증가시킨다. 큰 블록은 메타데이터 요구량(Metadata Requirement)을 감소시키고 메모리 접근 효율성(Memory Access Efficiency)을 향상시킬 수 있지만, 내부 단편화를 증가시킬 수 있다. 최적의 블록 크기(Optimal Block Size)는 하드웨어 특성(Hardware Characteristic)과 워크로드 분포(Workload Distribution)에 따라 달라진다.

PagedAttention은 밀집 어텐션(Dense Attention)의 근본적인 연산 복잡도(Computational Complexity)를 제거하기보다는 메모리 할당 효율성(Memory Allocation Efficiency)을 개선하는 데 중점을 둔다. 각각의 디코딩 쿼리(Decoding Query)는 여전히 관련된 이전 키와 값 표현과 상호작용해야 한다. 그러나 향상된 메모리 활용률은 추론 시스템이 더 큰 유효 배치(Effective Batch)를 수용할 수 있도록 하며, 토큰당 필요한 어텐션 연산량을 반드시 감소시키지 않더라도 전체 생성 처리량(Aggregate Generation Throughput)을 증가시킬 수 있다.

PagedAttention과 플래시 어텐션(FlashAttention)은 어텐션 최적화(Attention Optimization)의 상호 보완적인 측면을 해결한다. PagedAttention은 지속적으로 유지되는 KV 캐시 메모리(Persistent KV Cache Memory)의 구성, 할당 및 공유 방식을 개선하는 반면, FlashAttention은 타일 기반 처리(Tiled Processing)와 온라인 소프트맥스 정규화(Online Softmax Normalization)를 통해 어텐션 연산과 관련된 메모리 트래픽(Memory Traffic)을 감소시킨다. 호환 가능한 구현(Compatible Implementation)은 이러한 원리를 결합하여 메모리 관리와 연산 효율성(Computational Efficiency)을 동시에 향상시킬 수 있다.

분산 추론 환경(Distributed Inference Environment)에서는 페이지 기반 KV 캐시 관리(Paged KV Cache Management)가 텐서 병렬화(Tensor Parallelism), 파이프라인 병렬화(Pipeline Parallelism), 가속기 메모리 분할(Accelerator Memory Partitioning)과 연계되어야 한다. 물리적 블록은 특정 가속기에 할당된 키-값 헤드(Key-Value Head) 또는 트랜스포머 계층(Transformer Layer)만을 저장할 수 있다. 분산 컴퓨팅 자원(Distributed Computing Resource) 전반에서 올바른 어텐션 실행을 유지하기 위해서는 일관된 블록 매핑(Block Mapping), 조율된 메모리 할당(Coordinated Allocation), 효율적인 통신(Efficient Communication)이 필요하다.

PagedAttention의 효과는 캐시 점유율(Cache Occupancy), 메모리 단편화, 동시 요청 처리 용량(Concurrent Request Capacity), 생성 처리량(Generation Throughput), 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 출력 토큰당 처리 시간(Time per Output Token, TPOT)을 통해 평가할 수 있다. 벤치마킹(Benchmarking) 과정에서는 다양한 시퀀스 길이, 요청 유입 패턴(Request Arrival Pattern), 동시성 수준(Concurrency Level)을 고려해야 한다. 이러한 측정 결과는 향상된 메모리 활용률이 실제 성능 및 비용 측면의 이점(Performance and Cost Advantage)으로 이어지는지를 보여준다.

vLLM 추론 프레임워크(vLLM Inference Framework)를 통해 처음 소개된 PagedAttention은 운영체제의 메모리 관리 원리(Operating System Memory Management Principle)가 현대 AI 인프라(AI Infrastructure)에 어떻게 적용될 수 있는지를 보여준다. 논리적 시퀀스 구성(Logical Sequence Organization)과 물리적 메모리 할당(Physical Memory Allocation)을 분리함으로써 KV 캐시 관리를 유연한 자원 할당 문제(Resource Allocation Problem)로 전환한다. 이러한 아키텍처 원리(Architectural Principle)는 확장성(Scalability), 높은 처리량(High Throughput), 비용 효율성(Cost Efficiency)을 갖춘 LLM 서비스 시스템(LLM Serving System)을 구축하는 데 중요한 기술적 기반을 제공한다.

## 11.03 FlashAttention

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

플래시 어텐션(FlashAttention)은 가속기 메모리(Accelerator Memory)의 서로 다른 계층 사이에서 발생하는 메모리 트래픽(Memory Traffic)을 감소시켜 트랜스포머(Transformer) 기반 신경망(Neural Network)을 가속하도록 설계된 입출력 인식 어텐션 최적화(Input-Output-Aware Attention Optimization) 기술이다. FlashAttention은 기존 어텐션의 수학적 공식(Mathematical Formulation)을 변경하는 대신 실행 방식을 재구성하여 연산 효율성(Computational Efficiency)을 향상시키고, 중간 메모리 사용량(Intermediate Memory Consumption)을 감소시키며, 더 긴 입력 시퀀스(Input Sequence)를 지원한다.

기존의 스케일링된 내적 어텐션(Scaled Dot-Product Attention)은 쿼리(Query)와 키(Key) 행렬 사이의 유사도 점수(Similarity Score)를 계산하고, 소프트맥스 정규화(Softmax Normalization)를 적용한 후, 계산된 어텐션 확률(Attention Probability)을 값(Value) 행렬과 곱한다. 일반적인 구현 방식은 중간 어텐션 행렬(Intermediate Attention Matrix)을 가속기 메모리에 명시적으로 생성한다. 긴 시퀀스에서는 이러한 중간 행렬이 상당한 메모리 요구량(Memory Requirement)과 반복적인 데이터 전송(Data Transfer)을 발생시켜 전체 성능을 제한한다.

기존의 밀집 자기 어텐션(Dense Self-Attention)의 연산 복잡도(Computational Complexity)는 시퀀스 길이(Sequence Length)에 대해 이차적으로 증가한다. N개의 토큰(Token)으로 구성된 시퀀스에서 어텐션 점수 행렬(Attention Score Matrix)은 각 어텐션 헤드(Attention Head)에 대해 N × N개의 요소를 포함한다. 현대의 GPU는 상당한 산술 연산 처리량(Arithmetic Throughput)을 제공하지만, 이러한 중간 행렬을 고대역폭 메모리(High Bandwidth Memory, HBM)에 반복적으로 기록하고 읽는 과정은 심각한 메모리 대역폭 병목현상(Memory Bandwidth Bottleneck)을 발생시킬 수 있다.

FlashAttention은 현대 AI 가속기(AI Accelerator)의 메모리 계층 구조(Memory Hierarchy)를 활용하여 이러한 문제를 해결한다. GPU는 일반적으로 상대적으로 큰 용량의 외부 메모리(External Memory)와 공유 메모리(Shared Memory), 레지스터(Register)를 포함하는 작지만 훨씬 빠른 온칩 메모리(On-Chip Memory)로 구성된다. FlashAttention은 이러한 고속 메모리 자원(Memory Resource)을 중심으로 어텐션 연산(Attention Computation)을 구성함으로써 비용이 높은 외부 메모리 접근(External Memory Access)을 최소화하고 중간 데이터(Intermediate Data)의 재사용률을 증가시킨다.

FlashAttention의 핵심 메커니즘은 타일 기반 연산(Tiled Computation)이다. 전체 쿼리, 키, 값 행렬을 동시에 처리하는 대신, 알고리즘은 사용 가능한 온칩 메모리 용량에 적합하도록 행렬을 더 작은 블록(Block)으로 분할한다. 어텐션 점수는 이러한 블록 단위로 점진적으로 계산된다. 이를 통해 중간 연산 결과(Intermediate Result)를 외부 메모리로 반복적으로 전송하지 않고 연산 장치(Computational Unit)와 가까운 위치에 유지할 수 있다.

타일 기반 어텐션 연산(Tiled Attention Computation)의 주요 기술적 과제는 일반적으로 어텐션 점수 행렬의 전체 행에 대한 정보를 필요로 하는 소프트맥스 정규화(Softmax Normalization)이다. FlashAttention은 누적 최대값(Running Maximum)과 정규화 계수(Normalization Factor)를 점진적으로 유지하는 온라인 소프트맥스 알고리즘(Online Softmax Algorithm)을 통해 이러한 문제를 해결한다. 수치 안정성(Numerical Stability)과 수학적 정확성(Mathematical Correctness)을 유지하기 위해 필요한 경우 이전에 누적된 결과의 스케일을 재조정(Rescaling)한다.

근사 어텐션 방식(Approximate Attention Method)과 달리 FlashAttention은 일반적인 부동소수점 반올림 차이(Floating-Point Rounding Difference)를 제외하면 기존 밀집 어텐션(Dense Attention)과 수학적으로 동일한 어텐션 연산을 수행한다. FlashAttention은 본질적으로 토큰을 제거하거나 문맥 관계(Contextual Relationship)를 제한하거나 어텐션 점수를 근사하지 않는다. 따라서 일부 희소 어텐션(Sparse Attention) 또는 압축 어텐션(Compressed Attention) 메커니즘에서 발생할 수 있는 정보 손실(Information Loss) 없이 실행 효율성(Execution Efficiency)을 향상시킬 수 있다.

FlashAttention은 전체 어텐션 점수 행렬과 확률 행렬(Probability Matrix)을 외부 메모리에 명시적으로 저장하지 않음으로써 어텐션 연산에 필요한 보조 메모리(Auxiliary Memory)를 크게 감소시킨다. 어텐션 차원(Attention Dimension)이 고정되어 있을 경우, 이러한 보조 메모리 요구량은 시퀀스 길이에 대해 이차적(Quadratic)이 아닌 대략 선형적(Linear)으로 증가할 수 있다. 그러나 기존 밀집 어텐션의 근본적인 산술 연산 복잡도(Arithmetic Complexity)는 여전히 이차적으로 증가한다.

신경망 학습(Neural Network Training) 과정에서 FlashAttention은 순전파(Forward Pass)의 모든 중간 결과를 저장하는 대신 중간 어텐션 계산값(Intermediate Attention Quantity)을 선택적으로 재계산(Recomputation)함으로써 역전파(Backward Propagation)도 최적화한다. 재계산은 추가적인 산술 연산(Arithmetic Operation)을 발생시키지만, 메모리 트래픽과 활성화 값 저장량(Activation Storage)을 감소시킴으로써 전체 학습 효율성(Training Efficiency)을 향상시킬 수 있다. 특히 가속기 메모리 대역폭이 성능 제한 요소인 경우 이러한 접근 방식은 더욱 효과적이다.

FlashAttention의 장점은 대규모 언어 모델(Large Language Model, LLM) 추론의 사전 채우기(Prefill) 단계에서 특히 중요하게 나타난다. 긴 입력 프롬프트(Input Prompt)는 토큰 사이의 광범위한 상호작용(Token Interaction)을 필요로 하며, 이로 인해 대규모 중간 어텐션 워크로드(Intermediate Attention Workload)가 발생한다. 효율적인 타일 기반 연산은 데이터 이동(Data Movement)을 감소시키고 프롬프트 처리 성능(Prompt Processing Performance)을 향상시켜 광범위한 문맥 정보(Contextual Information)를 활용하는 응용 분야에서 첫 번째 토큰 생성 시간(Time to First Token, TTFT)을 단축할 수 있다.

자기회귀 디코딩(Autoregressive Decoding) 과정에서 어텐션 연산은 각각의 새로운 쿼리가 지속적으로 증가하는 키-값 캐시(Key-Value Cache, KV Cache)와 상호작용하기 때문에 서로 다른 성능 특성(Performance Characteristic)을 나타낸다. FlashAttention과 호환되는 특화 디코딩 커널(Specialized Decoding Kernel)은 메모리 접근(Memory Access)과 병렬 실행(Parallel Execution)을 개선할 수 있다. 그럼에도 불구하고 이전 키와 값 텐서(Key and Value Tensor)를 읽는 과정은 여전히 필요하며, 캐시 대역폭(Cache Bandwidth)은 지속적으로 토큰 생성 성능(Generation Performance)을 제한할 수 있다.

후속 FlashAttention 구현에서는 병렬성(Parallelism)을 증가시키고, 워크로드 분할(Workload Partitioning)을 개선하며, 비행렬 산술 연산 오버헤드(Non-Matrix Arithmetic Overhead)를 감소시키기 위한 아키텍처 개선(Architectural Improvement)이 도입되었다. FlashAttention-2는 GPU 스레드 블록(Thread Block)과 워프(Warp) 사이의 작업 분배(Work Distribution)를 개선한다. FlashAttention-3는 지원되는 가속기에서 비동기 실행(Asynchronous Execution)과 저정밀도 연산(Low-Precision Computation) 등의 하드웨어 기능을 활용하여 더욱 높은 하드웨어 활용률(Hardware Utilization)을 달성한다.

FlashAttention은 구현 지원 범위에 따라 인과적 마스킹(Causal Masking), 가변 길이 시퀀스(Variable-Length Sequence), 다중 헤드 어텐션(Multi-Head Attention, MHA), 다중 쿼리 어텐션(Multi-Query Attention, MQA), 그룹화 쿼리 어텐션(Grouped-Query Attention, GQA)과 통합될 수 있다. 이러한 기능을 통해 최적화된 어텐션 커널(Optimized Attention Kernel)은 다양한 트랜스포머 아키텍처(Transformer Architecture)를 지원할 수 있다. 효율적인 마스킹(Masking)과 시퀀스 처리(Sequence Handling)는 유효하지 않은 토큰 상호작용과 패딩(Padding)에 관련된 불필요한 연산도 감소시킬 수 있다.

FlashAttention과 페이지 기반 어텐션(PagedAttention)은 LLM 추론 인프라(LLM Inference Infrastructure)에서 상호 보완적인 기술적 과제를 해결한다. FlashAttention은 주로 어텐션 연산의 실행 방식(Execution Pattern)과 메모리 접근 패턴(Memory Access Pattern)을 최적화하는 반면, PagedAttention은 지속적으로 유지되는 KV 캐시 메모리(Persistent KV Cache Memory)의 할당 및 구성 방식을 개선한다. 호환 가능한 구현(Compatible Implementation)은 이러한 원리를 결합하여 처리량(Throughput)을 증가시키고, 메모리 낭비(Memory Waste)를 감소시키며, 동시 추론 워크로드(Concurrent Inference Workload)를 지원할 수 있다.

FlashAttention의 효과는 하드웨어 아키텍처(Hardware Architecture), 사용 가능한 온칩 메모리, 메모리 대역폭(Memory Bandwidth), 어텐션 헤드 차원(Attention Head Dimension), 수치 정밀도(Numerical Precision), 시퀀스 길이, 커널 구현(Kernel Implementation)에 따라 달라진다. 성능 평가(Performance Evaluation)는 이론적인 연산 성능(Theoretical Computational Performance)에만 의존하기보다는 실행 지연시간(Execution Latency), 최대 메모리 사용량(Peak Memory Consumption), 메모리 대역폭 활용률(Memory Bandwidth Utilization), 학습 처리량(Training Throughput), 추론 처리량(Inference Throughput)을 종합적으로 고려해야 한다.

궁극적으로 FlashAttention은 효율적인 인공지능 인프라(Artificial Intelligence Infrastructure)를 구축하기 위해 산술 연산뿐만 아니라 데이터 이동에 대한 최적화도 필요하다는 사실을 보여준다. 타일 기반 연산(Tiled Computation), 온라인 소프트맥스 정규화(Online Softmax Normalization), 메모리 인식 실행(Memory-Aware Execution), 하드웨어 특화 병렬성(Hardware-Specific Parallelism)을 통합함으로써 FlashAttention은 확장 가능한 트랜스포머 학습(Scalable Transformer Training), 장문맥 처리(Long-Context Processing), 고성능 LLM 추론(High-Performance LLM Inference)을 위한 중요한 기술적 기반을 확립한다.

## 11.04 Long Context Optimization

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

장문맥 최적화(Long-Context Optimization)는 대규모 언어 모델(Large Language Model, LLM)이 방대한 입력 시퀀스(Input Sequence)를 효율적으로 처리할 수 있도록 설계된 아키텍처 수준(Architectural Level), 알고리즘 수준(Algorithmic Level), 시스템 수준(System Level)의 기술을 포괄한다. 응용 분야에서 문서 분석(Document Analysis), 지속적인 대화(Persistent Conversation), 멀티모달 추론(Multimodal Reasoning), 자율 에이전트 워크플로(Autonomous Agent Workflow)에 대한 요구가 증가함에 따라 대량의 문맥 정보(Contextual Information)를 유지하고 처리하는 능력은 실용적인 AI 인프라(AI Infrastructure)의 필수 요소가 되고 있다.

기존의 트랜스포머 아키텍처(Transformer Architecture)는 밀집 자기 어텐션(Dense Self-Attention)이 시퀀스 길이(Sequence Length)에 대해 이차 연산 복잡도(Quadratic Computational Complexity)를 나타내기 때문에 상당한 확장성 제한(Scalability Limitation)에 직면한다. 문맥 윈도우(Context Window)가 증가하면 프롬프트 처리(Prompt Processing) 과정에서 훨씬 더 많은 어텐션 연산(Attention Operation)이 필요하다. 또한 키-값 캐시(Key-Value Cache, KV Cache)는 처리된 토큰(Token)의 수에 따라 증가하므로 자기회귀 생성(Autoregressive Generation) 과정에서 메모리 용량(Memory Capacity)과 대역폭 요구량(Bandwidth Requirement)이 증가한다.

문맥 윈도우(Context Window)는 입력 프롬프트(Input Prompt)와 생성된 출력(Generated Output)을 포함하여 언어 모델(Language Model)이 단일 시퀀스 내에서 처리할 수 있는 최대 토큰 수(Maximum Token Count)를 정의한다. 그러나 이론적으로 큰 문맥 윈도우를 지원한다고 해서 효과적인 문맥 이해(Contextual Understanding)가 반드시 보장되는 것은 아니다. 중요한 세부 정보가 방대한 시퀀스 전체에 분산되어 있을 경우 모델은 검색 정확도(Retrieval Accuracy) 저하, 추론 성능(Reasoning Performance) 약화, 관련 정보(Relevant Information) 식별의 어려움을 경험할 수 있다.

위치 인코딩(Positional Encoding)은 어텐션 메커니즘(Attention Mechanism)이 토큰의 위치와 상대적 관계(Relative Relationship)에 대한 정보를 필요로 하기 때문에 장문맥 처리(Long-Context Processing)에서 핵심적인 역할을 수행한다. 회전 위치 임베딩(Rotary Position Embedding, RoPE)은 쿼리(Query)와 키(Key) 표현에 회전 변환(Rotation)을 적용하여 위치 정보를 인코딩한다. 위치 보간법(Positional Interpolation)과 주파수 스케일링(Frequency Scaling) 등의 기술은 사용 가능한 문맥 길이(Context Length)를 확장할 수 있지만, 모델 품질(Model Quality)을 유지하기 위해 추가적인 학습(Training)이나 적응(Adaptation)이 필요할 수 있다.

슬라이딩 윈도우 어텐션(Sliding-Window Attention)은 각 토큰의 어텐션 범위를 사전에 정의된 이전 토큰의 인접 영역(Neighborhood)으로 제한함으로써 연산 요구량(Computational Requirement)을 감소시킨다. 모델은 전체 이전 시퀀스(Historical Sequence)와 상호작용하는 대신 제한된 문맥 영역(Contextual Region)에 집중한다. 이러한 접근 방식은 어텐션 복잡도(Attention Complexity)를 감소시키고 KV 캐시 증가량을 제한할 수 있지만, 장거리 의존성(Long-Range Dependency)을 보존하는 보완 메커니즘(Complementary Mechanism)이 없다면 활성 윈도우(Active Window) 외부의 정보에 대한 접근성이 감소할 수 있다.

희소 어텐션(Sparse Attention)은 가능한 모든 토큰 상호작용(Token Interaction)을 계산하는 대신 토큰 사이의 연결을 선택적으로 구성하는 또 다른 접근 방식이다. 지역 어텐션(Local Attention), 전역 어텐션(Global Attention), 구조화된 희소 패턴(Structured Sparse Pattern)을 결합하여 중요한 문맥 관계(Contextual Relationship)를 유지하면서 연산 오버헤드(Computational Overhead)를 감소시킬 수 있다. 희소 어텐션의 효과는 해당 상호작용 패턴(Interaction Pattern)이 대상 워크로드(Target Workload)에 필요한 정보를 얼마나 적절하게 표현하는지에 따라 달라진다.

계층적 어텐션(Hierarchical Attention)은 여러 표현 수준(Representation Level)에 걸쳐 문맥 정보를 구성한다. 지역 토큰 그룹(Local Token Group)은 독립적으로 처리될 수 있으며, 이후 상위 수준 표현(Higher-Level Representation)이 더 큰 세그먼트(Segment) 사이의 관계를 파악한다. 이러한 아키텍처는 방대한 문서 처리(Document Processing)와 구조화된 추론(Structured Reasoning)의 효율성을 향상시킬 수 있다. 그러나 정보를 계층적 표현(Hierarchical Representation)으로 압축하는 과정에서 정밀한 예측(Precise Prediction)에 필요한 세부 정보(Fine-Grained Detail)에 대한 접근성이 감소할 수 있다.

플래시 어텐션(FlashAttention)은 어텐션 연산 과정에서 중간 메모리 사용량(Intermediate Memory Consumption)과 데이터 이동(Data Movement)을 감소시킴으로써 장문맥 최적화에 기여한다. 타일 기반 실행 전략(Tiled Execution Strategy)과 온라인 소프트맥스 정규화(Online Softmax Normalization)는 전체 어텐션 행렬(Attention Matrix)을 외부 가속기 메모리(External Accelerator Memory)에 명시적으로 저장하지 않도록 한다. 밀집 어텐션의 산술 연산 복잡도(Arithmetic Complexity)는 여전히 이차적으로 증가하지만, 향상된 메모리 효율성(Memory Efficiency)을 통해 사용 가능한 하드웨어 자원(Hardware Resource) 내에서 더 긴 시퀀스를 처리할 수 있다.

페이지 기반 어텐션(PagedAttention)은 KV 캐시 메모리를 동적으로 할당되는 블록(Dynamically Allocated Block)으로 구성하여 장문맥 추론(Long-Context Inference)의 효율성을 향상시킨다. 이러한 접근 방식은 여러 요청이 서로 다른 시퀀스 길이를 포함할 때 발생하는 메모리 단편화(Memory Fragmentation)와 불필요한 메모리 예약(Memory Reservation)을 감소시킨다. 효율적인 블록 할당(Block Allocation), 공유(Sharing), 회수(Reclamation)를 통해 추론 서버(Inference Server)는 각 시퀀스에 대해 물리적으로 연속된 캐시 저장 공간(Physically Contiguous Cache Storage)을 요구하지 않고도 더 많은 동시 장문맥 요청(Concurrent Long-Context Request)을 수용할 수 있다.

KV 캐시 압축(KV Cache Compression)은 방대한 문맥 정보와 관련된 메모리 요구량 증가 문제를 해결한다. 양자화(Quantization)는 캐시된 텐서(Cached Tensor)의 수치 정밀도(Numerical Precision)를 감소시키며, 선택적 유지(Selective Retention) 및 제거 전략(Eviction Strategy)은 상대적으로 중요도가 낮다고 판단되는 표현을 제거한다. 이러한 기술은 메모리 트래픽(Memory Traffic)을 감소시키고 생성 처리량(Generation Throughput)을 향상시킬 수 있지만, 검색 정확도(Retrieval Accuracy), 문맥 일관성(Contextual Consistency), 추론 품질(Reasoning Quality)에 미치는 영향을 신중하게 평가해야 한다.

그룹화 쿼리 어텐션(Grouped-Query Attention, GQA)과 다중 쿼리 어텐션(Multi-Query Attention, MQA)은 여러 쿼리 헤드(Query Head)가 키와 값 표현(Key and Value Representation)을 공유하도록 구성함으로써 KV 캐시 요구량을 감소시킨다. 이러한 아키텍처적 접근 방식은 디코딩(Decoding) 과정에서 저장하고 불러와야 하는 캐시 정보(Cached Information)의 양을 줄인다. 이러한 기술의 장점은 긴 시퀀스와 동시 추론 요청(Concurrent Inference Request)이 제한된 가속기 메모리 용량(Accelerator Memory Capacity)을 두고 경쟁하는 환경에서 특히 중요하게 나타난다.

메모리 오프로딩(Memory Offloading)은 선택된 KV 캐시 데이터를 가속기 메모리에서 호스트 메모리(Host Memory) 또는 기타 저장 계층(Storage Tier)으로 전송함으로써 유효 문맥 용량(Effective Context Capacity)을 확장한다. 이러한 접근 방식은 더 긴 시퀀스를 지원할 수 있도록 하지만, 상대적으로 느린 메모리 접근(Memory Access)과 인터커넥트 제한(Interconnect Limitation)으로 인해 추가적인 지연시간(Latency)이 발생할 수 있다. 메모리 용량과 응답 성능(Response Performance) 사이의 균형을 유지하기 위해서는 효율적인 사전 인출(Prefetching), 비동기 전송(Asynchronous Transfer), 워크로드 인식 캐시 배치(Workload-Aware Cache Placement)가 필요하다.

분산 장문맥 처리(Distributed Long-Context Processing)는 어텐션 워크로드(Attention Workload)와 관련 텐서(Tensor)를 여러 가속기에 분할하여 배치한다. 문맥 병렬화(Context Parallelism)는 시퀀스 세그먼트를 분산하는 동시에 어텐션 연산에 필요한 정보 교환(Information Exchange)을 조율한다. 링 기반 통신(Ring-Based Communication)과 기타 분산 어텐션 전략(Distributed Attention Strategy)은 개별 장치의 용량을 초과하는 시퀀스를 지원할 수 있다. 그러나 통신 대역폭(Communication Bandwidth)과 동기화 오버헤드(Synchronization Overhead)는 여전히 중요한 제약 조건으로 작용한다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 사용 가능한 모든 정보를 문맥 윈도우에 직접 배치하는 대신 외부 지식 소스(External Knowledge Source)에서 관련 정보를 검색하는 상호 보완적인 시스템 수준 접근 방식(System-Level Approach)을 제공한다. 문맥 선택(Context Selection), 문서 순위화(Document Ranking), 프롬프트 압축(Prompt Compression)은 불필요한 토큰 처리(Token Processing)를 감소시킬 수 있다. 그러나 검색 실패(Retrieval Failure) 또는 과도한 압축(Excessive Compression)은 정확한 추론과 의사결정(Decision-Making)에 필수적인 정보를 제외할 수 있다.

장문맥 최적화는 시스템 성능(System Performance)과 모델 품질(Model Quality)을 모두 고려하여 평가해야 한다. 주요 평가 지표에는 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 출력 토큰당 처리 시간(Time per Output Token, TPOT), 메모리 사용량(Memory Consumption), 생성 처리량(Generation Throughput), 검색 정확도(Retrieval Accuracy), 추론 일관성(Reasoning Consistency)이 포함된다. 벤치마킹(Benchmarking)은 다양한 문맥 길이와 정보 위치(Information Position)를 검토하여 긴 시퀀스의 중간 부분에 위치한 중요한 정보를 간과하는 경향을 포함한 성능 저하(Performance Degradation)를 식별해야 한다.

궁극적으로 효과적인 장문맥 최적화를 구현하기 위해서는 어텐션 아키텍처(Attention Architecture), 위치 인코딩(Positional Encoding), KV 캐시 관리(KV Cache Management), 메모리 계층 구조(Memory Hierarchy), 분산 연산(Distributed Computation), 정보 선택(Information Selection)에 대한 통합적인 개선이 필요하다. 최종 목표는 단순히 지원 가능한 토큰 수를 최대화하는 것이 아니라, 허용 가능한 지연시간(Latency), 처리량(Throughput), 에너지 소비(Energy Consumption), 인프라 비용(Infrastructure Cost)을 유지하면서 의미 있는 문맥 이해(Contextual Understanding)를 보존하는 것이다.

## 11.05 LLM Inference Acceleration

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델 추론 가속(Large Language Model Inference Acceleration, LLM Inference Acceleration)은 응답 지연시간(Response Latency)을 감소시키고, 토큰 생성 처리량(Token Generation Throughput)을 증가시키며, 연산 효율성(Computational Efficiency)을 향상시키기 위해 설계된 아키텍처 수준(Architectural Level), 알고리즘 수준(Algorithmic Level), 인프라 수준(Infrastructure Level)의 기술을 포괄한다. 언어 모델이 점차 복잡해지고 더 큰 문맥 윈도우(Context Window)를 지원함에 따라 효율적인 추론 실행(Inference Execution)은 확장 가능한 AI 서비스(Scalable AI Service), 기업용 응용 프로그램(Enterprise Application), 실시간 지능형 시스템(Real-Time Intelligent System)의 필수 요소가 되고 있다.

자기회귀 추론(Autoregressive Inference)은 연산 특성이 서로 다른 사전 채우기(Prefill)와 디코딩(Decoding)이라는 두 가지 단계로 구성된다. 사전 채우기 단계에서는 모델이 병렬 행렬 연산(Parallel Matrix Operation)을 통해 입력 프롬프트(Input Prompt)를 처리하고 키-값 캐시(Key-Value Cache, KV Cache)를 초기화한다. 디코딩 단계에서는 이전에 계산된 표현에 접근하면서 토큰(Token)을 순차적으로 생성한다. 효과적인 추론 가속을 위해서는 두 단계의 성능 특성(Performance Characteristic)에 적합한 최적화 전략(Optimization Strategy)이 필요하다.

KV 캐시는 이전 키와 값 표현(Historical Key and Value Representation)의 중복 연산(Redundant Computation)을 제거함으로써 자기회귀 생성(Autoregressive Generation)을 가속하는 핵심 메커니즘을 제공한다. 그러나 메모리 요구량(Memory Requirement)은 시퀀스 길이(Sequence Length), 모델 깊이(Model Depth), 요청 동시성(Request Concurrency)에 따라 증가한다. 따라서 효율적인 캐시 할당(Cache Allocation), 압축(Compression), 공유(Sharing), 회수(Reclamation)는 높은 가속기 활용률(Accelerator Utilization)을 유지하고 대규모 추론 워크로드(Large-Scale Inference Workload)를 지원하는 데 필수적이다.

어텐션 최적화(Attention Optimization)는 전체 추론 성능(Inference Performance)에 상당한 영향을 미친다. 플래시 어텐션(FlashAttention)은 타일 기반 연산(Tiled Computation)과 온라인 소프트맥스 정규화(Online Softmax Normalization)를 통해 중간 메모리 사용량(Intermediate Memory Consumption)과 데이터 이동(Data Movement)을 감소시키는 반면, 페이지 기반 어텐션(PagedAttention)은 동적으로 관리되는 메모리 블록(Dynamically Managed Memory Block)을 통해 KV 캐시 할당을 개선한다. 이러한 상호 보완적인 기술(Complementary Technique)을 결합하면 추론 시스템(Inference System)은 더 긴 시퀀스를 처리하고 더 많은 동시 요청(Concurrent Request)을 효율적으로 수용할 수 있다.

모델 양자화(Model Quantization)는 모델 가중치(Model Weight), 활성화 값(Activation), 캐시된 텐서(Cached Tensor)를 낮은 수치 정밀도(Numerical Precision)로 표현함으로써 추론을 가속한다. FP8, INT8, INT4와 같은 형식은 호환 가능한 하드웨어(Compatible Hardware)에서 메모리 사용량(Memory Consumption)을 감소시키고 연산 처리량(Computational Throughput)을 향상시킬 수 있다. 그러나 양자화의 효과는 하드웨어 지원(Hardware Support), 커널 구현(Kernel Implementation), 수치 안정성(Numerical Stability), 대표적인 워크로드(Representative Workload)에서의 모델 정확도(Model Accuracy) 유지 여부에 따라 달라진다.

연속 배치 처리(Continuous Batching)는 토큰 생성 반복 단계(Generation Iteration) 사이에서 활성 배치(Active Batch)에 요청을 동적으로 추가하거나 제거함으로써 추론 처리량(Inference Throughput)을 향상시킨다. 기존의 정적 배치 처리(Static Batching)와 달리 이러한 접근 방식은 모든 시퀀스가 동시에 완료될 것을 요구하지 않는다. 요청 스케줄링(Request Scheduling)과 KV 캐시 관리(KV Cache Management)를 조율함으로써 연속 배치 처리는 가속기 유휴 시간(Accelerator Idle Time)을 감소시키고 가변 시퀀스 길이(Variable Sequence Length)를 가진 워크로드 전반에서 자원 활용률(Resource Utilization)을 향상시킨다.

추측 디코딩(Speculative Decoding)은 상대적으로 작은 초안 모델(Draft Model) 또는 다른 예측 메커니즘(Prediction Mechanism)을 사용하여 여러 후보 토큰(Candidate Token)을 제안함으로써 자기회귀 생성을 가속한다. 더 큰 대상 모델(Target Model)은 병렬 연산(Parallel Computation)을 통해 이러한 후보를 검증하며, 단일 검증 단계(Verification Step)에서 여러 토큰을 채택할 수 있도록 한다. 성능 향상(Performance Improvement)은 후보 채택률(Candidate Acceptance Rate), 검증 비용(Verification Cost), 초안 생성 메커니즘(Drafting Mechanism)의 연산 효율성에 따라 달라진다.

커널 융합(Kernel Fusion)은 여러 연산 작업(Computational Operation)을 하나의 가속기 커널(Accelerator Kernel)로 결합함으로써 실행 오버헤드(Execution Overhead)를 감소시킨다. 정규화(Normalization), 행렬 곱셈(Matrix Multiplication), 활성화 함수(Activation Function), 어텐션(Attention)과 관련된 연산을 통합하여 중간 메모리 전송(Intermediate Memory Transfer)과 커널 실행 오버헤드(Kernel Launch Overhead)를 최소화할 수 있다. 효율적인 커널 융합은 상대적으로 작은 다수의 연산이 하드웨어 활용률(Hardware Utilization)을 제한할 수 있는 디코딩 단계에서 특히 중요하다.

모델 컴파일(Model Compilation)과 런타임 최적화(Runtime Optimization)는 연산 그래프(Computational Graph)를 하드웨어 특화 실행 계획(Hardware-Specific Execution Plan)으로 변환함으로써 추론 효율성(Inference Efficiency)을 향상시킨다. 연산자 융합(Operator Fusion), 메모리 계획(Memory Planning), 그래프 캡처(Graph Capture), 특화 커널 선택(Specialized Kernel Selection)과 같은 기술은 불필요한 런타임 오버헤드(Runtime Overhead)를 감소시킨다. 동적 시퀀스 길이(Dynamic Sequence Length)와 가변 배치 크기(Variable Batch Size)를 지원하려면 실행 효율성(Execution Efficiency), 재컴파일 비용(Recompilation Cost), 운영 복잡도(Operational Complexity) 사이의 균형을 유지하는 유연한 컴파일 전략(Compilation Strategy)이 필요하다.

텐서 병렬화(Tensor Parallelism)는 모델 파라미터(Model Parameter)와 연산 작업을 여러 가속기에 분산함으로써 개별 장치의 메모리 용량(Device Memory Capacity)을 초과하는 모델의 추론을 가능하게 한다. 파이프라인 병렬화(Pipeline Parallelism)는 트랜스포머 계층(Transformer Layer)을 서로 다른 장치에 분산하며, 전문가 병렬화(Expert Parallelism)는 전문가 혼합(Mixture-of-Experts, MoE) 아키텍처의 전문가 모델(Expert Model)을 분산한다. 이러한 전략을 통해 실질적인 가속 효과를 달성하기 위해서는 효율적인 인터커넥트(Interconnect)와 통신 관리(Communication Management)가 필요하다.

분리형 추론(Disaggregated Inference)은 사전 채우기 워크로드(Prefill Workload)와 디코딩 워크로드(Decoding Workload)를 독립적으로 관리되는 가속기 자원(Accelerator Resource)에 분리하여 배치한다. 사전 채우기 단계는 일반적으로 높은 연산 처리량을 요구하는 반면, 디코딩 단계는 메모리 대역폭(Memory Bandwidth)에 의해 제한되는 경우가 많으므로 특화된 자원 할당(Specialized Resource Allocation)을 통해 전체 인프라 효율성(Infrastructure Efficiency)을 향상시킬 수 있다. 그러나 실행 자원(Execution Resource) 사이에서 KV 캐시 텐서(KV Cache Tensor)를 전송하는 과정은 통신 오버헤드(Communication Overhead)를 발생시키므로 신중하게 관리해야 한다.

접두사 캐싱(Prefix Caching)은 동일한 토큰 접두사(Token Prefix)와 관련하여 이전에 계산된 키와 값 표현을 재사용함으로써 반복적인 프롬프트 처리(Prompt Processing)를 가속한다. 이러한 기술은 공유 시스템 지침(Shared System Instruction), 반복적으로 사용되는 문서(Repeated Document), 대화 이력(Conversational History), 구조화된 에이전트 워크플로(Structured Agent Workflow)를 포함하는 응용 분야에서 특히 유용하다. 캐시 호환성(Cache Compatibility), 캐시 제거 정책(Eviction Policy), 요청 라우팅(Request Routing), 사용자 격리(User Isolation)는 여전히 중요한 운영 고려사항(Operational Consideration)이다.

장문맥 추론 가속(Long-Context Inference Acceleration)은 효율적인 어텐션 알고리즘(Efficient Attention Algorithm), 저정밀도 KV 캐시 표현(Reduced-Precision KV Cache Representation), 문맥 병렬화(Context Parallelism), 선택적 정보 처리(Selective Information Processing)를 결합한다. 검색 증강 생성(Retrieval-Augmented Generation, RAG)과 프롬프트 압축(Prompt Compression)은 불필요한 입력 토큰(Input Token)을 추가적으로 감소시킬 수 있다. 이러한 접근 방식은 연산 효율성과 문맥 이해(Contextual Understanding), 정보 보존(Information Retention), 검색 정확도(Retrieval Accuracy), 추론 품질(Reasoning Quality) 사이의 균형을 유지해야 한다.

운영 환경의 추론 시스템(Production Inference System)은 지연시간(Latency), 처리량(Throughput), 서비스 신뢰성(Service Reliability) 사이의 균형을 유지하기 위해 지능형 스케줄링(Intelligent Scheduling)과 자원 관리(Resource Management)를 필요로 한다. 요청 수용 제어(Admission Control), 분할 사전 채우기(Chunked Prefill), 우선순위 스케줄링(Priority Scheduling), 부하 분산(Load Balancing), 동적 자원 할당(Dynamic Resource Allocation)은 서로 경쟁하는 요청을 관리하는 데 도움을 준다. 이러한 메커니즘은 짧은 대화형 요청(Interactive Conversation)과 연산 집약적인 장문맥 워크로드(Computationally Intensive Long-Context Workload)가 동일한 가속기 인프라(Accelerator Infrastructure)를 공유하는 환경에서 특히 중요하다.

추론 가속은 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 출력 토큰당 처리 시간(Time per Output Token, TPOT), 토큰 간 지연시간(Inter-Token Latency, ITL), 전체 토큰 처리량(Aggregate Token Throughput), 최대 메모리 사용량(Peak Memory Consumption), 생성 토큰당 에너지 소비량(Energy Consumption per Generated Token)을 사용하여 평가해야 한다. 성능 측정(Performance Measurement)에는 실제적인 동시성 수준(Concurrency Level), 프롬프트 길이(Prompt Length), 출력 길이(Output Length), 꼬리 지연시간 분포(Tail Latency Distribution)가 포함되어야 한다. 백만 토큰당 비용(Cost per Million Tokens)은 운영 효율성(Operational Efficiency)을 평가하는 추가적인 지표를 제공한다.

궁극적으로 효과적인 LLM 추론 가속을 구현하기 위해서는 모델 아키텍처(Model Architecture), 어텐션 연산(Attention Computation), 수치 정밀도(Numerical Precision), 메모리 관리(Memory Management), 병렬 실행(Parallel Execution), 인프라 스케줄링(Infrastructure Scheduling)에 대한 통합적인 최적화(Coordinated Optimization)가 필요하다. 단일 최적화 기술만으로 모든 성능 병목현상(Performance Bottleneck)을 해결할 수는 없다. 적절한 기술 조합은 워크로드 특성(Workload Characteristic), 하드웨어 성능 및 기능(Hardware Capability), 모델 품질 요구사항(Model Quality Requirement), 서비스 수준 목표(Service-Level Objective, SLO)에 따라 결정되며, 이는 확장성(Scalability)과 경제적 지속 가능성(Economic Sustainability)을 갖춘 AI 인프라를 구축하는 기반이 된다.
