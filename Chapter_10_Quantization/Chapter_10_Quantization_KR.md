**Volume 06. AI Systems and Infrastructure**

# 10. Quantization

## 10.00 Quantization Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

인공지능(Artificial Intelligence)에서 양자화(Quantization)는 모델 매개변수(Model Parameters), 활성화 값(Activations), 중간 계산 결과(Intermediate Computational Results)를 표현하는 데 사용되는 수치 정밀도(Numerical Precision)를 낮추는 핵심 최적화 기술이다. 고정밀 부동소수점 표현에만 의존하는 대신, 양자화를 통해 신경망(Neural Network)이 더 낮은 비트 수의 수치 형식으로 연산하도록 하여 메모리 사용량, 계산 요구량, 에너지 소비를 줄이면서도 허용 가능한 예측 성능을 유지할 수 있다.

최신 신경망은 일반적으로 FP32, FP16 또는 BF16 수치 형식으로 표현되는 수백만 개에서 수십억 개의 매개변수를 포함한다. 이러한 표현 방식은 높은 수치적 유연성을 제공하지만, 추론(Inference) 과정에서 상당한 메모리 및 연산 오버헤드(Computational Overhead)를 발생시킬 수 있다. 양자화는 이러한 문제를 해결하기 위해 선택된 수치 값을 INT8, INT4 또는 특수한 저정밀 부동소수점 형식과 같이 더 작은 표현 방식으로 변환한다.

양자화의 수학적 기초는 연속적이거나 고정밀인 수치 값을 유한한 개수의 이산 표현 수준(Discrete Representation Levels)에 매핑하는 과정이다. 일반적으로 이 변환에는 스케일링 계수(Scaling Factor), 반올림(Rounding) 연산, 그리고 일부 양자화 방식에서 영점(Zero-point) 매개변수가 필요하다. 스케일링 계수는 원래 수치 범위와 양자화된 표현 사이의 관계를 결정하며, 이를 통해 원래 값에 대한 근사적인 복원이 가능해진다.

균일 양자화(Uniform Quantization)는 선택된 수치 범위 전체에 이산 표현 수준을 동일한 간격으로 분배한다. 이 방식은 수치 변환을 단순화하며 범용 프로세서와 특수 AI 가속기에서 효율적으로 구현할 수 있다. 비균일 양자화(Non-uniform Quantization)는 표현 수준을 불균등하게 분배하여 모델 매개변수의 통계적 분포가 특정 영역에 집중되거나 비대칭적이거나 복잡한 경우 수치 정확도를 향상시킬 수 있다.

대칭 양자화(Symmetric Quantization)는 일반적으로 0을 중심으로 하는 수치 범위를 사용하며, 비영(Non-zero) 영점 매개변수가 필요하지 않도록 설계된다. 비대칭 양자화(Asymmetric Quantization)는 0을 중심으로 하지 않는 데이터 분포를 수용하기 위해 조정 가능한 영점(Zero Point)을 도입한다. 대칭 방식은 하드웨어 연산을 단순화하는 데 유리하며, 비대칭 방식은 특정 활성화 값(Activation) 분포에서 사용 가능한 표현 수준을 더 효과적으로 활용할 수 있다.

양자화는 여러 원래 값을 동일한 이산 표현 수준으로 매핑할 수 있기 때문에 필연적으로 수치 근사 오차(Numerical Approximation Error)를 발생시킨다. 이러한 오차는 주로 반올림과 클리핑(Clipping) 연산에서 비롯된다. 개별 오차는 작아 보일 수 있지만, 여러 신경망 계층을 통과하면서 누적되어 예측 정확도, 특징 표현 품질(Feature Representation Quality), 수치적 안정성(Numerical Stability), 그리고 모델 출력의 전반적인 신뢰성에 영향을 줄 수 있다.

수치 정밀도(Numerical Precision)의 선택은 계산 효율성과 모델 충실도(Model Fidelity) 사이의 핵심적인 엔지니어링 절충 관계(Engineering Trade-off)를 형성한다. 8비트 정수 표현은 이론적으로 FP32에 비해 매개변수 저장 공간을 4분의 1로 줄일 수 있으며, 4비트 표현은 8분의 1로 줄일 수 있다. 단, 이러한 계산에는 추가 메타데이터(Metadata)가 포함되지 않는다. 실제 압축률과 추론 가속 효과는 양자화 세분화 방식(Quantization Granularity), 하드웨어 성능, 런타임 구현 방식에 따라 달라진다.

양자화 세분화 방식(Quantization Granularity)은 스케일링 계수와 영점 매개변수를 모델 텐서(Model Tensor)에 어떻게 할당하는지를 결정한다. 텐서별 양자화(Per-tensor Quantization)는 하나의 텐서 전체에 공통 양자화 매개변수를 적용하는 반면, 채널별 양자화(Per-channel Quantization)는 각 채널에 별도의 매개변수를 할당한다. 그룹별 양자화(Group-wise Quantization)는 텐서를 더 작은 그룹으로 나누어 수치 복원 정확도, 메타데이터 오버헤드, 계산 효율성 사이에서 조정 가능한 균형을 제공한다.

보정(Calibration)은 양자화된 신경망을 배포하기 전에 적절한 수치 범위를 결정하는 중요한 과정이다. 대표적인 입력 샘플을 모델에 통과시켜 활성화 값의 분포를 관찰하고 적합한 양자화 매개변수를 추정한다. 보정 기법에는 최솟값과 최댓값, 백분위수 임계값(Percentile Threshold), 히스토그램 분석(Histogram Analysis), 통계적 최적화(Statistical Optimization) 등이 활용된다. 이를 통해 수치 클리핑과 반올림 오차의 영향을 최소화할 수 있다.

학습 후 양자화(Post-Training Quantization)는 이미 학습된 신경망을 전체 재학습 없이 저정밀 표현으로 변환하는 방법이다. 학습 자원, 원본 데이터셋 또는 개발 시간이 제한된 상황에서 실용적인 배포 전략을 제공한다. 선택한 방법에 따라 가중치 변환(Weight Conversion), 활성화 보정(Activation Calibration), 복원 최적화(Reconstruction Optimization), 또는 모델 정확도를 유지하기 위한 제한적인 매개변수 조정이 수행될 수 있다.

양자화 인식 학습(Quantization-Aware Training)은 모의 양자화(Simulated Quantization) 효과를 신경망 학습 과정에 반영한다. 순전파(Forward Propagation) 과정에서 선택된 가중치와 활성화 값은 실제 배포 시 적용될 정밀도에 맞도록 제한된다. 반올림 연산의 미분 불가능성에도 불구하고 기울기 추정 기법(Gradient Estimation Techniques)을 활용하여 최적화를 수행할 수 있다. 이를 통해 모델이 내부 표현을 조정하고 양자화로 발생하는 수치 오차에 대한 강건성을 높일 수 있다.

하드웨어 가속(Hardware Acceleration)은 최신 AI 인프라에서 양자화를 채택하는 주요 동기 중 하나이다. GPU, TPU, 신경망 처리 장치(Neural Processing Unit, NPU), 특수 엣지 가속기(Edge Accelerator)는 저정밀 연산을 위한 전용 기능을 제공할 수 있다. 정수 곱셈과 누산(Integer Multiplication and Accumulation)은 연산 밀도를 높이고 메모리 데이터 이동을 줄일 수 있다. 다만 실제 가속 효과를 얻으려면 호환 가능한 실행 커널(Execution Kernel), 효율적인 데이터 레이아웃(Data Layout), 적절한 누산기 정밀도(Accumulator Precision)가 필요하다.

대규모 언어 모델(Large Language Model, LLM)은 방대한 매개변수 규모로 인해 메모리 용량과 대역폭 요구량이 매우 크므로 양자화의 이점을 크게 얻을 수 있다. 가중치 전용 양자화(Weight-only Quantization)는 자동회귀 생성(Autoregressive Generation) 과정에서 전송되는 데이터의 양을 줄이면서 활성화 값은 더 높은 정밀도로 유지할 수 있다. 보다 적극적인 최적화 방식은 가중치와 활성화 값을 모두 양자화하며, 이 경우 수치적 이상치(Outlier)와 트랜스포머 계층(Transformer Layer)별 민감도를 세심하게 관리해야 한다.

엣지 AI(Edge AI) 시스템은 엄격한 메모리, 전력, 열, 지연시간 제약 조건에서 지능형 연산을 수행하기 위해 양자화를 활용한다. 임베디드 프로세서(Embedded Processor), 자율주행 로봇(Autonomous Robot), 산업용 제어기(Industrial Controller), 마이크로컨트롤러(Microcontroller)는 제한된 계산 자원으로 동작하는 경우가 많다. 적절하게 양자화된 신경망은 로컬 추론(Local Inference)을 가능하게 하고 클라우드 인프라에 대한 의존성을 줄이며, 애플리케이션별 성능 요구사항을 충족하면서 운영 효율성을 향상시킬 수 있다.

혼합 정밀도 양자화(Mixed-Precision Quantization)는 신경망의 구성 요소마다 수치 정밀도에 대한 민감도가 다르다는 점을 고려한다. 중요한 계층, 정규화 연산(Normalization Operation), 또는 민감한 활성화 경로(Activation Pathway)는 더 높은 정밀도를 유지하는 반면, 상대적으로 민감도가 낮은 구성 요소는 더 낮은 비트 수로 동작할 수 있다. 효과적인 정밀도 할당을 위해서는 모델 정확도, 메모리 사용량, 추론 지연시간, 처리량(Throughput), 에너지 소비, 하드웨어 호환성을 체계적으로 평가해야 한다.

궁극적으로 양자화는 단순한 수치 압축 작업이 아니라 하드웨어와 소프트웨어의 공동 설계(Hardware-Software Co-design) 방법론으로 이해해야 한다. 성공적인 구현을 위해서는 모델 아키텍처(Model Architecture), 수치 표현(Numerical Representation), 보정(Calibration), 학습 방법론(Training Methodology), 컴파일러 최적화(Compiler Optimization), 가속기 성능 간의 유기적인 조정이 필요하다. 이러한 기초 개념은 학습 후 양자화(Post-Training Quantization), 양자화 인식 학습(Quantization-Aware Training), INT8 및 INT4 추론(INT8 and INT4 Inference), LLM 양자화(LLM Quantization), 엣지 AI 배포(Edge AI Deployment)를 이해하기 위한 기술적 기반을 제공한다.

## 10.01 Post Training Quantization

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

학습 후 양자화(Post-Training Quantization, PTQ)는 이미 학습된 신경망(Neural Network)을 전체 재학습 없이 더 낮은 정밀도의 수치 표현으로 변환하는 모델 최적화 방법론(Model Optimization Methodology)이다. 주요 목적은 허용 가능한 수준의 예측 정확도(Predictive Accuracy)와 기능적 신뢰성(Functional Reliability)을 유지하면서 모델 저장 공간 요구량, 메모리 대역폭(Memory Bandwidth) 사용량, 추론 지연시간(Inference Latency), 에너지 소비량을 줄이는 것이다.

학습 후 양자화의 기본 원리는 많은 신경망이 적절한 수준의 정밀도 감소를 허용할 수 있는 충분한 수치적 중복성(Numerical Redundancy)을 가지고 있다는 점에 기반한다. 원래 FP32, FP16 또는 BF16으로 표현된 매개변수(Parameters)는 INT8, INT4 또는 기타 압축된 수치 형식으로 근사화할 수 있다. 이러한 변환을 통해 기존에 학습된 모델은 클라우드 인프라(Cloud Infrastructure)와 자원 제약형 컴퓨팅 플랫폼(Resource-constrained Computing Platform)에서 더욱 효율적으로 동작할 수 있다.

일반적인 학습 후 양자화 작업 흐름(Workflow)은 사전 학습된 모델(Pretrained Model)을 기반으로 계산 그래프(Computational Graph), 매개변수 분포(Parameter Distribution), 대상 하드웨어의 성능 및 지원 기능을 분석하는 과정에서 시작된다. 이후 선택된 텐서(Tensor)에 대한 양자화 매개변수를 결정하고 수치 변환(Numerical Conversion), 그래프 변환(Graph Transformation), 런타임 최적화(Runtime Optimization)를 수행한다. 생성된 모델은 실제 운영 추론 환경(Production Inference Environment)에 통합되기 전에 체계적인 검증(Validation)을 거쳐야 한다.

가중치 전용 양자화(Weight-only Quantization)는 학습 후 양자화의 가장 단순한 형태 중 하나이다. 이 방식에서는 모델 가중치(Model Weights)를 저정밀 수치 형식으로 변환하는 반면, 활성화 값(Activations)은 일반적으로 더 높은 정밀도를 유지한다. 이러한 기술은 매개변수 저장 공간 요구량과 추론 과정에서 메모리와 연산 처리 장치 사이에 전송되는 데이터의 양을 줄일 수 있기 때문에 메모리 병목형 작업 부하(Memory-bound Workload)에서 특히 효과적이다.

가중치 및 활성화 양자화(Weight and Activation Quantization)는 신경망 실행 과정에서 생성되는 중간 계산 결과(Intermediate Computational Results)까지 수치 압축의 범위를 확장한다. 가중치와 활성화 값을 모두 양자화하면 전용 정수 연산 하드웨어(Integer Arithmetic Hardware)의 활용도를 높이고 메모리 데이터 이동량을 추가로 줄일 수 있다. 그러나 활성화 값의 분포는 입력 데이터에 따라 달라지므로 가중치 전용 양자화보다 정확한 수치 범위 추정(Numerical Range Estimation)과 수치 오차 관리(Numerical Error Management)가 더욱 어렵다.

정적 양자화(Static Quantization)는 모델 배포 이전에 보정(Calibration) 절차를 통해 활성화 값의 스케일링 계수(Scaling Factor)와 영점(Zero-point) 매개변수를 결정한다. 대표적인 입력 샘플(Representative Input Samples)을 사전 학습된 신경망에 통과시켜 선택된 계층의 활성화 값 분포(Activation Distribution)를 추정한다. 이렇게 결정된 양자화 매개변수는 추론 과정에서 고정된 상태로 유지되므로 런타임 오버헤드(Runtime Overhead)를 줄이고 호환 가능한 하드웨어 가속기(Hardware Accelerator)에서 효율적인 실행을 가능하게 한다.

동적 양자화(Dynamic Quantization)는 입력 데이터의 수치적 특성에 따라 선택된 활성화 양자화 매개변수를 추론 과정에서 결정한다. 모델 가중치는 일반적으로 사전에 양자화되며, 활성화 값의 수치 범위는 런타임(Runtime)에서 추정된다. 이러한 방식은 입력 데이터의 분포가 크게 변화하는 환경에서 더 높은 유연성(Flexibility)을 제공한다. 그러나 추가적인 수치 범위 추정과 수치 변환 연산으로 인해 계산 오버헤드(Computational Overhead)가 발생할 수 있다.

보정 데이터셋(Calibration Dataset)의 품질은 학습 후 양자화의 정확도에 영향을 미치는 핵심 요소이다. 대표적인 보정 샘플은 실제 배포 환경에서 예상되는 통계적 특성(Statistical Characteristics), 운영 조건(Operating Conditions), 입력 데이터의 다양성(Input Diversity)을 반영해야 한다. 부적절한 보정 데이터는 부정확한 수치 범위, 과도한 클리핑(Clipping), 또는 사용 가능한 양자화 수준(Quantization Levels)의 비효율적인 활용을 초래하여 실제 운영 환경에서 모델 성능을 저하시킬 수 있다.

적절한 수치 범위를 결정하기 위해 다양한 보정 방법론(Calibration Methodology)을 활용할 수 있다. 최솟값-최댓값 보정(Min-Max Calibration)은 관측된 수치의 극단값을 사용하며, 백분위수 기반 보정(Percentile-based Calibration)은 주요 데이터 분포의 표현 정확도를 향상시키기 위해 일부 극단값을 제외한다. 히스토그램 기반 방법(Histogram-based Method)과 통계적 최적화(Statistical Optimization) 기법은 복원 오차(Reconstruction Error) 또는 원본 수치 분포와 양자화된 수치 분포 사이의 차이를 최소화하는 방식으로 클리핑 임계값(Clipping Threshold)을 추정한다.

이상치 관리(Outlier Management)는 심층 신경망(Deep Neural Network)과 트랜스포머 아키텍처(Transformer Architecture)를 양자화할 때 특히 중요하다. 상대적으로 적은 수의 비정상적으로 큰 수치 값이 전체 양자화 범위를 확장하여 나머지 값의 표현 정확도를 감소시킬 수 있다. 선택적 클리핑(Selective Clipping), 채널별 스케일링(Channel-wise Scaling), 활성화 평활화(Activation Smoothing), 혼합 정밀도 할당(Mixed-precision Allocation) 등의 기술은 모델의 중요한 특성을 유지하면서 이러한 영향을 완화할 수 있다.

양자화 세분화 방식(Quantization Granularity)은 학습 후 최적화의 정확도와 효율성에 상당한 영향을 미친다. 텐서별 양자화(Per-tensor Quantization)는 전체 텐서에 공통 스케일링 계수를 적용하여 구현을 단순화하고 메타데이터(Metadata) 요구량을 줄인다. 채널별 양자화(Per-channel Quantization)와 그룹별 양자화(Group-wise Quantization)는 수치 분포를 더욱 세밀하게 제어할 수 있으므로 복원 정확도를 향상시킬 수 있지만, 추가적인 스케일링 정보와 실행 복잡도(Execution Complexity)가 증가한다.

고급 학습 후 양자화 방법(Advanced Post-Training Quantization Methods)은 기존의 종단 간 재학습(End-to-End Retraining)을 수행하지 않고도 계층별 복원(Layer-wise Reconstruction), 근사적 2차 최적화(Approximate Second-order Optimization), 제한적인 매개변수 조정(Parameter Adjustment)을 적용할 수 있다. 이러한 접근 방식은 원본 계층 출력과 양자화된 계층 출력 사이의 차이를 최소화하는 것을 목표로 한다. 특히 4비트 가중치 양자화(4-bit Weight Quantization)와 같은 고강도 수치 압축에서 단순한 반올림(Rounding)만으로 오차를 충분히 제어하기 어려운 경우 유용하다.

하드웨어 호환성(Hardware Compatibility)은 학습 후 양자화가 실제 운영 성능의 유의미한 향상을 제공할 수 있는지를 결정한다. 최신 GPU, TPU, 신경망 처리 장치(Neural Processing Unit, NPU), 임베디드 가속기(Embedded Accelerator)는 다양한 저정밀 연산 형식(Low-precision Arithmetic Format)을 지원하지만, 실제 실행 능력에는 상당한 차이가 존재한다. 효율적인 배포를 위해서는 호환 가능한 연산 커널(Computational Kernel), 적절한 텐서 레이아웃(Tensor Layout), 최적화된 메모리 접근 패턴(Memory Access Pattern), 수치 오버플로(Numerical Overflow)를 방지하기 위한 적절한 누산 정밀도(Accumulation Precision)가 필요하다.

모델 변환 프레임워크(Model Conversion Framework)와 추론 엔진(Inference Engine)은 자동화된 그래프 분석(Graph Analysis), 보정(Calibration), 수치 변환(Numerical Transformation), 하드웨어 특화 최적화(Hardware-specific Optimization)를 통해 학습 후 양자화의 실질적인 구현을 지원한다. ONNX Runtime, TensorRT, OpenVINO, TensorFlow Lite와 같은 기술은 서로 다른 양자화 기능을 제공한다. 프레임워크를 선택할 때는 연산자 지원 범위(Operator Coverage), 지원되는 수치 형식(Numerical Format), 대상 하드웨어(Target Hardware), 배포 요구사항(Deployment Requirements)을 종합적으로 고려해야 한다.

성능 검증(Performance Validation)은 기존의 모델 정확도 측정 범위를 넘어 수행되어야 한다. 엔지니어는 대표적인 작업 부하(Representative Workload)에서 추론 지연시간(Inference Latency), 처리량(Throughput), 최대 메모리 사용량(Peak Memory Utilization), 모델 저장 크기(Model Storage Size), 에너지 소비량(Energy Consumption), 수치적 안정성(Numerical Stability)을 평가해야 한다. 지원되지 않는 연산자(Unsupported Operator), 반복적인 양자화 및 역양자화(Quantization and Dequantization), 비효율적인 메모리 레이아웃(Memory Layout)은 이론적인 성능 향상 효과를 상쇄할 수 있으므로 신뢰할 수 있는 배포 의사결정을 위해 종단 간 벤치마킹(End-to-End Benchmarking)이 필수적이다.

학습 후 양자화는 확장 가능하고 경제적으로 효율적인 AI 인프라(Scalable and Economically Efficient AI Infrastructure)를 구축하기 위한 중요한 엔지니어링 기반을 제공한다. 가장 큰 장점은 상대적으로 제한된 계산 자원(Computational Resources)과 개발 노력으로 기존 모델을 최적화할 수 있다는 점이다. 그러나 실제 효과는 모델 민감도(Model Sensitivity), 보정 품질(Calibration Quality), 수치 정밀도(Numerical Precision), 하드웨어 지원(Hardware Support)에 따라 달라진다. 정확도 저하(Accuracy Degradation)가 허용 가능한 한계를 초과하는 경우, 양자화 인식 학습(Quantization-Aware Training, QAT)이 대안적인 최적화 경로(Alternative Optimization Pathway)를 제공한다.

## 10.02 Quantization Aware Training

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

양자화 인식 학습(Quantization-Aware Training, QAT)은 감소된 수치 정밀도(Numerical Precision)의 영향을 신경망 학습 과정에 직접 반영하는 신경망 최적화 방법론(Neural Network Optimization Methodology)이다. 이미 학습된 모델을 저정밀 표현으로 변환하는 학습 후 양자화(Post-Training Quantization, PTQ)와 달리, QAT는 모델 매개변수가 양자화로 인해 발생하는 오차(Quantization-induced Error)에 적응하도록 하여 저정밀 추론(Low-precision Inference) 과정에서 예측 정확도(Predictive Accuracy)와 수치적 강건성(Numerical Robustness)을 향상시킨다.

양자화 인식 학습의 기본 원리는 신경망(Neural Network)이 실제 배포 환경에서 경험하게 될 수치적 제약 조건(Numerical Constraints)에 노출되도록 하는 것이다. 학습 과정에서 선택된 가중치(Weights)와 활성화 값(Activations)에 모의 양자화 연산(Simulated Quantization Operations)을 적용한다. 이러한 연산은 저정밀 수치 형식에서 발생하는 반올림(Rounding), 클리핑(Clipping), 표현 한계(Representation Limitations)를 재현하면서도 기존의 최적화 절차(Optimization Procedures)를 지속할 수 있도록 한다.

가상 양자화(Fake Quantization)는 양자화 인식 학습에서 사용되는 핵심 메커니즘(Mechanism)이다. 부동소수점 값(Floating-point Values)을 이산 양자화 수준(Discrete Quantization Levels)으로 변환하는 과정을 모의하고, 이후 근사적인 부동소수점 표현으로 복원한다. 실제 학습 연산은 일반적으로 부동소수점 정밀도(Floating-point Precision)를 유지하지만, 순전파(Forward Propagation) 과정에서는 양자화된 추론 하드웨어(Quantized Inference Hardware)에서 예상되는 수치적 동작 특성(Numerical Behavior)이 반영된다.

반올림 연산은 불연속점(Discontinuity)에서 미분이 불가능하고 거의 모든 지점에서 도함수(Derivative)가 0이 되기 때문에 중요한 수학적 문제가 발생한다. 양자화 인식 학습은 일반적으로 역전파(Backpropagation) 과정에서 기울기를 근사하는 직통 추정기(Straight-Through Estimator, STE)를 통해 이러한 한계를 해결한다. 이러한 근사화(Approximation)는 순전파 과정에서 이산적인 수치 변환(Discrete Numerical Transformation)이 발생하더라도 최적화 알고리즘(Optimization Algorithm)이 모델 매개변수를 갱신할 수 있도록 한다.

양자화 인식 학습의 작업 흐름(Workflow)은 일반적으로 사전 학습된 부동소수점 신경망(Pretrained Floating-point Neural Network)에서 시작된다. 양자화 시뮬레이션 모듈(Quantization Simulation Module)과 수치 관측기(Numerical Observer)를 계산 그래프(Computational Graph)의 선택된 구성 요소에 삽입한다. 이후 수정된 모델을 대표적인 학습 데이터(Representative Training Data)를 활용하여 미세 조정(Fine-tuning)함으로써 내부 매개변수와 활성화 값의 분포가 대상 추론 표현(Target Inference Representation)의 수치적 제약 조건에 점진적으로 적응하도록 한다.

스케일링 계수(Scaling Factor), 영점(Zero Point), 클리핑 임계값(Clipping Threshold) 등의 양자화 매개변수(Quantization Parameters)는 학습 효과에 상당한 영향을 미친다. 이러한 매개변수는 통계적 관측(Statistical Observation), 보정 절차(Calibration Procedure), 또는 학습 가능한 최적화 메커니즘(Trainable Optimization Mechanism)을 통해 결정할 수 있다. 학습 과정에서는 선택된 방법론, 수치 형식(Numerical Format), 배포 요구사항(Deployment Requirements)에 따라 매개변수 값을 동적으로 갱신하거나 안정화 이후 고정할 수 있다.

학습 과정에서의 가중치 양자화(Weight Quantization)는 신경망 매개변수가 제한된 정밀도 수준에서 정확하게 표현될 수 있는 수치 값으로 수렴(Convergence)하도록 유도한다. 학습 이후 기존 매개변수를 단순히 반올림하는 대신, 최적화 과정에서 매개변수 분포(Parameter Distribution)를 조정하여 양자화로 발생하는 오차를 감소시킨다. 이러한 적응 과정(Adaptation Process)은 INT4와 같은 고강도 수치 압축 형식(Aggressive Numerical Compression Format)을 사용하여 모델을 배포할 때 더욱 중요해진다.

활성화 양자화(Activation Quantization)는 중간 수치 분포(Intermediate Numerical Distribution)가 입력 특성과 신경망의 동작에 따라 변화하기 때문에 추가적인 복잡성을 발생시킨다. 양자화 인식 학습은 모델이 제한된 활성화 범위(Activation Range)에 더욱 적합한 내부 특징 표현(Internal Feature Representation)을 형성하도록 한다. 적절한 클리핑 임계값과 스케일링 전략(Scaling Strategy)은 여러 신경망 계층에 걸쳐 안정적인 신호 전파(Signal Propagation)를 유지하면서 정보 손실(Information Loss)을 줄이는 데 기여한다.

학습 안정성(Training Stability)은 양자화 인식 학습을 구현할 때 고려해야 하는 중요한 엔지니어링 요소이다. 모의 양자화를 지나치게 이른 시점에 도입하거나 과도한 정밀도 제약 조건을 적용하면 모델 수렴(Model Convergence)을 방해할 수 있다. 점진적 양자화(Progressive Quantization), 감소된 학습률(Reduced Learning Rate), 양자화 모듈의 단계적 활성화(Gradual Activation), 신중하게 설계된 미세 조정 일정(Fine-tuning Schedule)은 최적화 안정성을 향상시키고 이전에 학습된 표현(Learned Representation)을 보존하는 데 도움이 된다.

혼합 정밀도 양자화 인식 학습(Mixed-Precision Quantization-Aware Training)은 서로 다른 신경망 구성 요소가 각기 다른 모의 수치 정밀도 제약 조건에서 동작할 수 있도록 한다. 민감한 계층(Sensitive Layer), 정규화 연산(Normalization Operation), 핵심 계산 경로(Critical Computational Pathway)는 높은 정밀도를 유지하는 반면, 상대적으로 민감도가 낮은 구성 요소는 더 낮은 비트 수의 표현으로 최적화된다. 이러한 접근 방식은 예측 정확도, 계산 효율성(Computational Efficiency), 메모리 사용량, 대상 하드웨어 호환성(Hardware Compatibility) 사이의 균형을 제공한다.

고급 양자화 인식 학습 기법(Advanced Quantization-Aware Training Techniques)은 학습 가능한 스케일링 계수(Learnable Scaling Factor), 적응형 클리핑 임계값(Adaptive Clipping Threshold), 지식 증류(Knowledge Distillation), 특수 손실 함수(Specialized Loss Function)를 포함할 수 있다. 지식 증류는 양자화된 학생 모델(Student Model)이 더 높은 정밀도를 사용하는 교사 모델(Teacher Model)의 출력 또는 중간 표현(Intermediate Representation)으로부터 학습할 수 있도록 한다. 이러한 기술은 최적화 과정 전반에서 중요한 통계적 관계(Statistical Relationship)와 의미론적 정보(Semantic Information)를 보존하여 정확도 저하를 줄일 수 있다.

대규모 언어 모델(Large Language Model, LLM)은 방대한 매개변수 규모, 복잡한 활성화 값 분포, 상당한 학습 자원 요구량으로 인해 양자화 인식 학습에서 고유한 기술적 과제를 제시한다. 트랜스포머 아키텍처(Transformer Architecture)는 수치적 이상치(Numerical Outlier)와 정밀도에 민감한 계산 경로(Precision-sensitive Computational Pathway)를 포함하는 경우가 많다. 선택적 양자화(Selective Quantization), 매개변수 효율적 미세 조정(Parameter-Efficient Fine-tuning, PEFT), 특화된 학습 전략(Specialized Training Strategy)은 전체 모델을 재학습하지 않고도 이러한 문제를 관리하는 데 도움이 된다.

하드웨어 인식 양자화(Hardware-Aware Quantization)는 모의 학습 환경이 대상 추론 플랫폼(Target Inference Platform)의 실제 수치적 동작 특성을 반영하도록 요구한다. 정수 연산(Integer Arithmetic), 누산기 정밀도(Accumulator Precision), 포화 동작(Saturation Behavior), 반올림 규칙(Rounding Convention), 지원되는 연산자 구성(Operator Configuration)을 고려해야 한다. 모의 양자화와 실제 하드웨어 실행 사이의 차이는 예상하지 못한 수치적 불일치(Numerical Discrepancy)를 발생시켜 성공적으로 수행된 학습 절차의 효과를 감소시킬 수 있다.

양자화 인식 학습은 엄격한 계산, 메모리, 전력 및 열 제약 조건(Thermal Constraints)에서 동작하는 엣지 AI(Edge AI) 애플리케이션에서 특히 중요하다. 산업용 비전 시스템(Industrial Vision System), 자율 로봇(Autonomous Robot), 임베디드 제어기(Embedded Controller), 지능형 센서(Intelligent Sensor)는 제한된 하드웨어 자원으로 예측 가능한 추론 성능(Predictable Inference Performance)을 제공해야 할 수 있다. 적절하게 최적화된 저정밀 신경망은 애플리케이션별 정확도(Application-specific Accuracy)와 기능적 신뢰성(Functional Reliability)을 유지하면서 이러한 요구사항을 충족할 수 있다.

성능 검증(Performance Validation)은 대표적인 운영 조건(Representative Operating Conditions)에서 양자화 인식 학습을 적용한 모델과 원본 부동소수점 모델을 비교하는 방식으로 수행되어야 한다. 평가 항목에는 예측 정확도, 수치적 안정성(Numerical Stability), 추론 지연시간(Inference Latency), 처리량(Throughput), 메모리 사용량(Memory Utilization), 에너지 소비량(Energy Consumption), 입력 변화에 대한 강건성(Robustness Against Input Variations)이 포함되어야 한다. 모의 양자화만으로는 동일한 운영 동작을 보장할 수 없으므로 실제 배포 하드웨어(Deployment Hardware)에서의 검증이 필수적이다.

궁극적으로 양자화 인식 학습은 수치 최적화(Numerical Optimization), 신경망 학습(Neural Network Learning), 하드웨어와 소프트웨어의 공동 설계(Hardware-Software Co-design)를 체계적으로 통합하는 방법론이다. 일반적으로 학습 후 양자화보다 더 많은 계산 자원(Computational Resources)과 엔지니어링 노력이 필요하지만, 강도 높은 정밀도 제약 조건에서도 더욱 우수한 정확도 보존(Accuracy Preservation) 효과를 제공할 수 있다. 이러한 효과는 INT8 및 INT4 추론(INT8 and INT4 Inference), 대규모 언어 모델 최적화(LLM Optimization), 자원 효율적인 엣지 AI 배포(Resource-efficient Edge AI Deployment)를 위한 중요한 기술적 기반을 형성한다.

## 10.03 INT8 and INT4 Inference

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

INT8 및 INT4 추론(INT8 and INT4 Inference)은 최신 인공지능 인프라(Artificial Intelligence Infrastructure)에서 저정밀 신경망 실행(Low-precision Neural Network Execution)을 구현하기 위한 두 가지 중요한 접근 방식이다. 모델 가중치(Model Weights)와 필요한 경우 활성화 값(Activations)을 표현하는 데 필요한 비트 수를 줄임으로써 메모리 요구량(Memory Requirements), 데이터 이동량(Data Movement), 계산 오버헤드(Computational Overhead)를 감소시키고, 클라우드 및 엣지 컴퓨팅 플랫폼에서 더욱 자원 효율적인 배포(Resource-efficient Deployment)를 가능하게 한다.

INT8 추론(INT8 Inference)은 원래 고정밀 부동소수점 형식(Floating-point Format)으로 저장된 수치 값을 근사하기 위해 8비트 정수 표현(8-bit Integer Representation)을 활용한다. 부호 있는 INT8 표현(Signed INT8 Representation)은 일반적으로 -128에서 127까지 총 256개의 이산 정수 값(Discrete Integer Values)을 제공한다. 적절한 스케일링 계수(Scaling Factor)와 영점 매개변수(Zero-point Parameter)를 통해 신경망 연산에 필요한 핵심 정보를 보존하면서 부동소수점 텐서(Floating-point Tensor)를 제한된 수치 범위로 매핑할 수 있다.

INT4 추론(INT4 Inference)은 선택된 모델 매개변수 또는 활성화 값을 4비트 정수(4-bit Integer)로 표현함으로써 수치 정밀도(Numerical Precision)를 더욱 낮춘다. 부호 있는 INT4 표현(Signed INT4 Representation)은 일반적으로 -8에서 7까지 총 16개의 이산 수치 값만을 제공한다. 이러한 방식은 수치 압축률(Numerical Compression Ratio)을 크게 향상시키지만 더 큰 근사 오차(Approximation Error)를 발생시키므로, 허용 가능한 모델 정확도(Model Accuracy)와 계산 신뢰성(Computational Reliability)을 유지하기 위해 더욱 정교한 양자화 전략(Quantization Strategy)이 필요하다.

INT8과 INT4의 이론적인 저장 공간 절감 효과(Storage Reduction Benefit)는 매우 크다. FP32 표현과 비교하면 INT8은 순수 매개변수 저장 공간(Raw Parameter Storage)을 75% 감소시키며, INT4는 87.5% 감소시킨다. 70억 개의 매개변수를 포함하는 모델은 FP32에서 약 28GB, INT8에서 7GB, INT4에서 3.5GB의 저장 공간을 필요로 한다. 단, 이러한 계산에는 스케일링 매개변수(Scaling Parameters), 양자화 메타데이터(Quantization Metadata), 활성화 메모리(Activation Memory), 런타임 실행 오버헤드(Runtime Execution Overhead)가 포함되지 않는다.

정수 기반 추론(Integer-based Inference)은 일반적으로 스케일링(Scaling), 반올림(Rounding), 클리핑(Clipping)을 통해 부동소수점 값을 이산 정수 표현(Discrete Integer Representation)으로 변환하는 과정을 포함한다. 양자화된 행렬 곱셈(Quantized Matrix Multiplication) 연산은 이러한 정수 값을 처리하며, 중간 누산(Intermediate Accumulation) 과정에서는 INT32와 같은 더 높은 정밀도의 수치 형식이 사용되는 경우가 많다. 이후 적절한 재스케일링(Rescaling)과 재양자화(Requantization) 절차를 통해 누산 결과를 후속 신경망 계층에서 요구하는 수치 표현으로 변환한다.

INT8 추론은 수치 정확도(Numerical Accuracy), 계산 효율성(Computational Efficiency), 하드웨어 호환성(Hardware Compatibility) 사이에서 실용적인 균형을 제공하기 때문에 널리 채택되고 있다. 많은 합성곱 신경망(Convolutional Neural Network, CNN), 컴퓨터 비전 모델(Computer Vision Model), 트랜스포머 아키텍처(Transformer Architecture)는 학습 후 양자화(Post-Training Quantization, PTQ) 또는 양자화 인식 학습(Quantization-Aware Training, QAT)을 통해 만족스러운 INT8 성능을 달성할 수 있다. 최적화된 추론 커널(Inference Kernel)이 지원되는 경우 전용 INT8 실행 장치(INT8 Execution Unit)는 상당한 연산 가속 효과를 제공할 수 있다.

INT4 추론은 실행 성능이 주로 메모리 용량(Memory Capacity)과 메모리 대역폭(Memory Bandwidth)에 의해 제한되는 대규모 신경망(Large-scale Neural Network)에서 특히 매력적인 기술이다. 가중치 전용 INT4 양자화(Weight-only INT4 Quantization)는 활성화 값의 정밀도를 높게 유지하면서 모델 매개변수가 차지하는 메모리 공간을 크게 줄일 수 있다. 실행 과정에서 압축된 가중치(Compressed Weights)는 최적화된 연산 커널 내부에서 패킹 해제(Unpacking) 및 역양자화(Dequantization)되거나, 하드웨어에서 지원하는 경우 네이티브 저정밀 연산(Native Low-precision Arithmetic)을 통해 직접 처리될 수 있다.

가중치 정밀도(Weight Precision)와 활성화 정밀도(Activation Precision)의 구분은 저정밀 추론 구성(Low-precision Inference Configuration)을 이해하기 위한 핵심 개념이다. W8A8은 8비트 가중치와 8비트 활성화 값을 의미하며, W4A16은 4비트 가중치와 16비트 활성화 값의 조합을 의미한다. W4A8과 W4A4는 점진적으로 더욱 높은 압축 수준을 제공하지만, 실제 효과는 모델 민감도(Model Sensitivity), 수치 분포(Numerical Distribution), 사용 가능한 하드웨어 실행 능력(Hardware Execution Capability)에 따라 달라진다.

양자화 세분화 방식(Quantization Granularity)은 수치 정밀도가 낮아질수록 더욱 중요한 역할을 수행한다. 텐서별 양자화(Per-tensor Quantization)는 특정 INT8 작업 부하(Workload)에서 충분한 정확도를 제공할 수 있지만, INT4 추론은 채널별 양자화(Per-channel Quantization) 또는 그룹별 양자화(Group-wise Quantization)를 통해 더 큰 이점을 얻는 경우가 많다. 더 작은 매개변수 그룹에 독립적인 스케일링 계수를 할당하면 국소적인 수치 표현(Local Numerical Representation)의 정확도를 향상시킬 수 있지만, 추가적인 메타데이터와 스케일링 연산으로 인해 저장 공간 및 계산 오버헤드가 발생한다.

수치적 이상치(Numerical Outlier)는 INT8 및 INT4 추론에서 중요한 기술적 과제이며, 특히 트랜스포머 기반 아키텍처(Transformer-based Architecture)에서 두드러진다. 극단적으로 큰 활성화 값 또는 가중치 값은 전체 양자화 범위(Quantization Range)를 지배하여 나머지 수치 값의 표현 정확도(Representation Accuracy)를 감소시킬 수 있다. 이상치 인식 양자화(Outlier-aware Quantization), 활성화 평활화(Activation Smoothing), 선택적 클리핑(Selective Clipping), 혼합 정밀도 실행(Mixed-precision Execution)은 중요한 계산 경로와 모델 특성을 보존하면서 이러한 문제를 완화하는 데 기여한다.

하드웨어 아키텍처(Hardware Architecture)는 감소된 수치 정밀도가 실제로 측정 가능한 추론 가속(Inference Acceleration) 효과로 이어지는지를 결정한다. 최신 GPU, TPU, 신경망 처리 장치(Neural Processing Unit, NPU), 특수 AI 가속기(Specialized AI Accelerator)는 전용 정수 행렬 곱셈 장치(Integer Matrix Multiplication Unit)를 포함할 수 있다. 그러나 INT4 지원 수준은 하드웨어 세대에 따라 상당한 차이가 존재한다. 네이티브 실행 기능(Native Execution Capability)이나 최적화된 역양자화 커널(Dequantization Kernel)이 없다면, 낮은 비트 수의 표현은 메모리 사용량을 줄일 수 있지만 이에 비례하는 계산 처리량(Computational Throughput)의 향상을 제공하지 못할 수 있다.

메모리 대역폭 최적화(Memory Bandwidth Optimization)는 연속적인 출력 토큰(Output Token)을 생성하기 위해 모델 가중치에 반복적으로 접근하는 자기회귀 언어 모델 생성(Autoregressive Language Model Generation) 과정에서 특히 중요하다. INT8 및 INT4 가중치 표현은 전송되는 매개변수 데이터의 양을 줄여 토큰 생성 처리량(Token Generation Throughput)을 향상시킬 수 있다. 그러나 실제 성능은 배치 크기(Batch Size), 시퀀스 길이(Sequence Length), KV 캐시 요구량(KV Cache Requirements), 메모리 계층 구조(Memory Hierarchy), 추론 스케줄링 메커니즘(Inference Scheduling Mechanism)의 효율성에도 영향을 받는다.

엣지 AI(Edge AI) 시스템은 임베디드 컴퓨팅 플랫폼(Embedded Computing Platform)이 엄격한 전력, 열, 메모리 및 지연시간 제약 조건에서 동작하는 경우가 많기 때문에 정수 추론(Integer Inference)을 통해 상당한 이점을 얻을 수 있다. INT8은 일반적으로 산업용 비전(Industrial Vision), 로봇 인지(Robotic Perception), 지능형 센서 처리(Intelligent Sensor Processing)에 적합하며, INT4는 제한된 메모리 용량에서 더욱 큰 모델을 실행할 수 있도록 지원한다. 수치 압축이 핵심 탐지 기능(Critical Detection Capability)이나 의사결정 능력(Decision-making Capability)을 저하시키지 않도록 애플리케이션별 검증(Application-specific Validation)이 반드시 수행되어야 한다.

추론 프레임워크(Inference Framework)와 컴파일러 기술(Compiler Technology)은 계산 그래프 최적화(Computational Graph Optimization), 연산자 융합(Operator Fusion), 텐서 패킹(Tensor Packing), 하드웨어 특화 커널 선택(Hardware-specific Kernel Selection)을 통해 INT8 및 INT4 배포를 지원한다. 효율적인 구현은 계산 계층 사이에서 호환 가능한 수치 표현을 유지하면서 불필요한 양자화 및 역양자화 연산을 최소화한다. 지원되지 않는 연산자(Unsupported Operator)와 정밀도 변환(Precision Conversion)은 성능 병목 현상(Performance Bottleneck)을 발생시켜 저정밀 실행에서 기대되는 이점을 감소시킬 수 있다.

종합적인 성능 평가(Comprehensive Performance Evaluation)는 대표적인 작업 부하와 배포 조건에서 INT8 및 INT4 추론을 고정밀 기준 모델(High-precision Reference Model)과 비교하는 방식으로 수행되어야 한다. 주요 측정 항목에는 예측 정확도(Predictive Accuracy), 추론 지연시간(Inference Latency), 처리량(Throughput), 최대 메모리 사용량(Peak Memory Utilization), 에너지 소비량(Energy Consumption), 수치적 안정성(Numerical Stability)이 포함된다. 실시간 및 안전 민감형 애플리케이션(Real-time and Safety-sensitive Application)에서는 최악 조건 실행 특성(Worst-case Execution Behavior), 치명적인 예측 오류(Critical Prediction Error), 환경 변화에 대한 강건성(Robustness Against Environmental Variations)을 추가적으로 평가해야 한다.

궁극적으로 INT8 및 INT4 추론은 모든 상황에서 상호 교환할 수 있는 수치 형식이 아니라 상호 보완적인 최적화 전략(Complementary Optimization Strategy)으로 이해해야 한다. INT8은 일반적으로 정확도와 실행 효율성(Execution Efficiency) 사이에서 유리한 균형을 제공하는 반면, INT4는 더 큰 수치적 과제를 수반하면서 더욱 높은 수준의 메모리 압축(Memory Compression)을 제공한다. 적절한 정밀도 구성(Precision Configuration)을 선택하기 위해서는 모델 아키텍처(Model Architecture), 양자화 방법론(Quantization Methodology), 가속기 성능 및 지원 기능(Accelerator Capability), 운영 제약 조건(Operational Constraints), 배포 목표(Deployment Objectives)를 종합적으로 고려해야 한다.

## 10.04 LLM Quantization

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

대규모 언어 모델 양자화(Large Language Model Quantization, LLM Quantization)는 트랜스포머 기반 아키텍처(Transformer-based Architecture) 내부의 모델 매개변수(Model Parameters), 활성화 값(Activations), 선택된 중간 표현(Intermediate Representations)의 수치 정밀도(Numerical Precision)를 낮추는 특화된 최적화 방법론(Specialized Optimization Methodology)이다. 주요 목적은 언어 이해(Language Understanding), 생성 품질(Generation Quality), 추론 능력(Reasoning Capability)을 유지하면서 메모리 용량 요구량, 메모리 대역폭 사용량, 계산 비용, 에너지 소비량을 감소시키는 것이다.

대규모 언어 모델이 수십억 개에서 수천억 개의 매개변수 규모로 확장됨에 따라 양자화의 중요성은 크게 증가한다. 기존 FP16 및 BF16 표현 방식은 매개변수당 약 2바이트를 필요로 하므로 모델 배포 과정에서 상당한 메모리 요구량(Memory Requirements)이 발생한다. INT8 및 INT4와 같은 저정밀 표현(Low-precision Representation)은 더 적은 수의 가속기(Accelerator)에서 대규모 모델을 실행할 수 있도록 하며, 잠재적으로 인프라 비용(Infrastructure Cost)을 절감하고 하드웨어 접근성(Hardware Accessibility)을 향상시킨다.

가중치 전용 양자화(Weight-only Quantization)는 대규모 언어 모델 최적화에서 가장 널리 채택되는 접근 방식 중 하나이다. 모델 가중치(Model Weights)는 압축된 수치 표현(Compact Numerical Representation)으로 변환되는 반면, 활성화 값은 일반적으로 FP16 또는 BF16 정밀도를 유지한다. 이러한 구성은 활성화 양자화 오차(Activation Quantization Error)를 발생시키지 않으면서 매개변수 저장 공간과 메모리 대역폭 요구량을 줄일 수 있으므로 메모리 병목형 자기회귀 생성 작업 부하(Memory-bound Autoregressive Generation Workload)에서 특히 유용하다.

가중치 및 활성화 양자화(Weight and Activation Quantization)는 트랜스포머 실행 과정에서 생성되는 중간 표현까지 수치 압축(Numerical Compression)의 범위를 확장한다. W8A8 및 W4A8과 같은 구성은 전용 저정밀 연산 기능(Dedicated Low-precision Arithmetic Capability)을 활용하면서 매개변수와 활성화 값의 메모리 데이터 이동량(Memory Traffic)을 모두 줄일 수 있다. 그러나 대규모 언어 모델의 활성화 값 분포(Activation Distribution)는 상당한 변동성과 수치적 이상치(Numerical Outlier)를 나타내는 경우가 많으므로 정교한 보정(Calibration) 및 스케일링 방법론(Scaling Methodology)이 필요하다.

GPTQ는 개별 신경망 계층 내부의 복원 오차(Reconstruction Error)를 최소화하기 위해 근사적 2차 정보(Approximate Second-order Information)를 활용하는 학습 후 가중치 양자화(Post-Training Weight Quantization) 방법론이다. 모든 매개변수를 독립적으로 반올림(Rounding)하는 대신, GPTQ는 변환 과정에서 나머지 가중치를 조정하여 양자화 오차(Quantization Error)를 보상한다. 이러한 접근 방식은 원본 모델의 예측 능력(Predictive Capability)을 상당 부분 보존하면서 높은 수준의 가중치 압축(Weight Compression)을 가능하게 한다.

활성화 인식 가중치 양자화(Activation-aware Weight Quantization, AWQ)는 관련 활성화 값의 크기(Activation Magnitude)를 분석하여 중요한 가중치 채널(Weight Channel)을 식별한다. 이 방법론은 중요한 가중치(Salient Weight)를 반드시 높은 정밀도로 유지하지 않더라도 과도한 양자화 오차로부터 보호할 수 있도록 스케일링 변환(Scaling Transformation)을 적용한다. AWQ는 활성화 통계(Activation Statistics)가 가중치 전용 압축을 유도하고 저비트 언어 모델 배포(Low-bit Language Model Deployment)에서 정확도 보존(Accuracy Preservation)을 향상시키는 데 어떻게 활용될 수 있는지를 보여준다.

SmoothQuant는 모델 활성화 값과 가중치 사이에서 수치적 스케일링의 어려움을 재분배함으로써 활성화 양자화 문제(Activation Quantization Challenge)를 해결한다. 수학적으로 동등한 스케일링 변환(Mathematically Equivalent Scaling Transformation)을 통해 활성화 값의 이상치를 감소시키는 동시에 관련 가중치의 수치 범위(Numerical Range)를 확장한다. 이러한 접근 방식은 트랜스포머 아키텍처 내부의 가중치 분포(Weight Distribution)가 일반적으로 양자화에 대해 더 높은 허용성(Quantization Tolerance)을 가진다는 특성을 활용하여 효율적인 INT8 가중치 및 활성화 양자화를 가능하게 한다.

비균일 수치 형식(Non-uniform Numerical Format)은 언어 모델 매개변수를 표현하기 위한 대안적인 접근 방식을 제공한다. 일반적으로 NF4로 약칭되는 NormalFloat4는 근사적으로 정규분포(Normal Distribution)를 따르는 가중치 값에 적합하도록 설계된 양자화 수준(Quantization Levels)을 활용한다. 이러한 표현 방식은 적절한 데이터 분포에서 균일 정수 양자화(Uniform Integer Quantization)보다 우수한 수치 복원(Numerical Reconstruction) 성능을 제공할 수 있다. 다만 계산 효율성은 호환 가능한 디코딩 메커니즘(Decoding Mechanism)과 실행 커널(Execution Kernel)에 따라 달라진다.

양자화 저랭크 적응(Quantized Low-Rank Adaptation, QLoRA)은 저정밀 모델 저장(Low-precision Model Storage)과 매개변수 효율적 미세 조정(Parameter-Efficient Fine-tuning, PEFT)을 결합하는 방법론이다. 사전 학습된 기반 모델(Pretrained Base Model)은 양자화된 표현으로 고정된 상태를 유지하며, 학습 가능한 저랭크 어댑터 매개변수(Trainable Low-rank Adapter Parameters)는 더 높은 정밀도의 연산을 통해 최적화된다. 이러한 방법론은 미세 조정에 필요한 메모리 요구량을 크게 감소시키며, 상대적으로 제한된 가속기 자원(Accelerator Resources)을 활용하여 대규모 언어 모델을 특정 목적에 맞게 적응시킬 수 있도록 한다.

트랜스포머 계층(Transformer Layer)은 기능적 역할(Functional Role)과 통계적 특성(Statistical Characteristics)에 따라 수치 정밀도에 대해 서로 다른 민감도(Sensitivity)를 나타낸다. 어텐션 투영(Attention Projection), 순방향 신경망(Feedforward Network), 임베딩 계층(Embedding Layer), 정규화 연산(Normalization Operation), 출력 투영(Output Projection)은 서로 다른 양자화 구성(Quantization Configuration)을 필요로 할 수 있다. 혼합 정밀도 전략(Mixed-precision Strategy)은 민감한 계산 경로(Sensitive Computational Pathway)를 보존하면서 전체 압축 효율성(Compression Efficiency)을 극대화하기 위해 수치 정밀도를 선택적으로 할당한다.

키-값 캐시(Key-Value Cache, KV Cache)는 대규모 언어 모델 인프라 내부의 또 다른 중요한 최적화 대상이다. 자기회귀 생성(Autoregressive Generation) 과정에서는 중복 계산(Redundant Computation)을 방지하기 위해 이전에 계산된 어텐션 키(Attention Key)와 어텐션 값(Attention Value)을 저장한다. 이러한 캐시 표현(Cached Representation)을 양자화하면 장문맥 추론(Long-context Inference)과 동시 요청 처리(Concurrent Request Processing) 과정에서 메모리 소비량을 줄일 수 있다. 그러나 과도한 정밀도 감소는 어텐션 정확도(Attention Accuracy)와 생성 품질을 저하시킬 수 있다.

대규모 언어 모델 양자화의 성능 향상 효과는 사전 채움 단계(Prefill Phase)와 디코딩 단계(Decoding Phase)에서 서로 다르게 나타난다. 사전 채움 단계는 입력 토큰(Input Token)을 병렬로 처리하므로 계산 집약적(Computationally Intensive)일 수 있는 반면, 디코딩 단계는 특히 작은 배치 크기(Batch Size)에서 메모리 대역폭 제약(Memory Bandwidth Limitation)에 직면하는 경우가 많다. 따라서 가중치 압축과 저정밀 연산은 작업 부하 특성(Workload Characteristics) 및 하드웨어 성능과 지원 기능(Hardware Capability)에 따라 서로 다른 가속 효과(Acceleration Benefit)를 제공할 수 있다.

효율적인 배포를 위해서는 양자화 모델 형식(Quantized Model Format), 추론 엔진(Inference Engine), 연산 커널(Computational Kernel), 가속기 아키텍처(Accelerator Architecture) 사이의 유기적인 조정이 필요하다. 최적화된 텐서 패킹(Tensor Packing), 융합 역양자화(Fused Dequantization), 행렬 곱셈(Matrix Multiplication), 메모리 접근 연산(Memory Access Operation)은 이론적인 압축 효과를 실제 성능 향상으로 전환하는 데 필수적이다. 호환되지 않는 실행 커널이나 과도한 정밀도 변환(Precision Conversion)은 기대되는 지연시간(Latency) 및 처리량(Throughput) 개선 효과를 상쇄할 수 있다.

양자화 품질(Quantization Quality)은 혼잡도(Perplexity)와 같은 기존 언어 모델링 평가 지표(Language Modeling Metrics)를 넘어 종합적으로 평가되어야 한다. 종합적인 평가에는 추론 정확도(Reasoning Accuracy), 수학적 문제 해결(Mathematical Problem-solving), 다국어 처리 능력(Multilingual Capability), 지시사항 준수(Instruction Following), 사실적 일관성(Factual Consistency), 장문맥 이해(Long-context Comprehension), 출력 안전성(Output Safety)이 포함되어야 한다. 작은 수치적 교란(Numerical Perturbation)도 토큰 선택(Token Selection)을 변화시키고 자기회귀 추론 과정에서 점차 더 크게 달라지는 생성 시퀀스(Generation Sequence)를 만들어낼 수 있다.

인프라 수준 벤치마킹(Infrastructure-level Benchmarking)은 첫 번째 토큰 생성 시간(Time to First Token, TTFT), 토큰 간 지연시간(Inter-token Latency, ITL), 토큰 생성 처리량(Token Generation Throughput), 최대 가속기 메모리 사용량(Peak Accelerator Memory Utilization), 에너지 소비량(Energy Consumption), 생성 토큰당 비용(Cost per Generated Token)을 측정해야 한다. 이러한 측정은 대표적인 문맥 길이(Context Length), 배치 크기, 동시 처리 수준(Concurrency Level), 서비스 요구사항(Service Requirements)을 반영해야 한다. 또한 양자화된 모델은 지속적인 작업 부하(Sustained Workload)와 다양한 배포 조건에서의 운영 안정성(Operational Stability)에 대해서도 평가되어야 한다.

궁극적으로 대규모 언어 모델 양자화는 수치 표현(Numerical Representation), 트랜스포머 아키텍처(Transformer Architecture), 메모리 계층 구조(Memory Hierarchy), 추론 런타임(Inference Runtime), 가속기 성능 및 지원 기능(Accelerator Capability)을 유기적으로 결합하는 최적화 방법론이다. 이러한 최적화의 효과는 애플리케이션별 지능 요구사항(Application-specific Intelligence Requirements)을 보존하면서 적절한 정밀도 형식(Precision Format)과 압축 방법론(Compression Methodology)을 선택하는 데 달려 있다. 이러한 원리는 확장 가능한 클라우드 추론(Scalable Cloud Inference), 비용 효율적인 AI 서비스(Cost-efficient AI Service), 자원 제약형 엣지 배포(Resource-constrained Edge Deployment)를 지원하는 핵심 기술적 기반을 제공한다.

## 10.05 Edge AI Quantization

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

엣지 AI 양자화(Edge AI Quantization)는 물리적 데이터 소스(Physical Data Source)와 가까운 위치에 있는 자원 제약형 컴퓨팅 플랫폼(Resource-constrained Computing Platform)에서 인공지능 모델이 효율적으로 동작할 수 있도록 하는 특화된 최적화 방법론(Specialized Optimization Methodology)이다. 모델 가중치(Model Weights), 활성화 값(Activations), 중간 표현(Intermediate Representations)의 수치 정밀도(Numerical Precision)를 낮춤으로써 메모리 요구량(Memory Requirements), 계산 작업 부하(Computational Workload), 에너지 소비량(Energy Consumption)을 감소시키고, 잠재적으로 추론 지연시간(Inference Latency)을 단축할 수 있다.

클라우드 기반 AI 인프라(Cloud-based AI Infrastructure)와 달리 엣지 컴퓨팅 환경(Edge Computing Environment)은 처리 용량(Processing Capacity), 메모리 대역폭(Memory Bandwidth), 전력(Electrical Power), 열 방출(Thermal Dissipation), 물리적 크기(Physical Dimensions)와 관련된 엄격한 제약 조건에서 동작하는 경우가 많다. 임베디드 프로세서(Embedded Processor), 산업용 제어기(Industrial Controller), 모바일 장치(Mobile Device), 자율 로봇(Autonomous Robot), 지능형 센서(Intelligent Sensor)는 이러한 제약 조건 내에서 애플리케이션별 성능(Application-specific Performance)과 신뢰성(Reliability)을 유지하면서 신경망을 실행해야 한다.

엣지 AI 양자화의 기본 목적은 모델 정확도(Model Accuracy)와 사용 가능한 하드웨어 자원(Hardware Resources) 사이에서 적절한 균형을 확립하는 것이다. 원래 FP32, FP16 또는 BF16 표현을 사용하여 개발된 신경망(Neural Network)은 INT8, INT4 또는 기타 지원되는 저정밀 수치 형식(Low-precision Numerical Format)으로 변환할 수 있다. 이러한 변환을 통해 제한된 메모리 용량(Memory Capacity)과 계산 자원 예산(Computational Budget) 내에서도 더욱 크고 정교한 모델을 실행할 수 있다.

INT8 양자화(INT8 Quantization)는 수치 정확도(Numerical Accuracy)와 실행 효율성(Execution Efficiency) 사이에서 실용적인 절충 관계(Trade-off)를 제공하기 때문에 엣지 AI에서 널리 사용된다. 많은 임베디드 신경망 처리 장치(Embedded Neural Processing Unit, NPU), 디지털 신호 처리기(Digital Signal Processor, DSP), 특수 AI 가속기(Specialized AI Accelerator)는 전용 8비트 정수 연산 기능을 제공한다. 최적화된 실행 커널(Execution Kernel)이 지원되는 경우 INT8 추론은 상당한 정확도 저하(Accuracy Degradation) 없이 메모리 데이터 이동량(Memory Traffic)을 줄이고 계산 처리량(Computational Throughput)을 향상시킬 수 있다.

INT4 양자화(INT4 Quantization)는 더욱 높은 수준의 수치 압축(Numerical Compression)을 제공하며, 메모리 제약형 엣지 장치(Memory-constrained Edge Device)에 대규모 신경망과 언어 모델(Language Model)을 배포하는 데 특히 유용하다. 그러나 4비트 표현은 더 큰 수치 근사 오차(Numerical Approximation Error)를 발생시키므로 특화된 양자화 전략(Quantization Strategy)이 필요하다. 실제 가속 효과(Acceleration Benefit)는 네이티브 INT4 하드웨어 지원(Native INT4 Hardware Support) 또는 효율적인 가중치 패킹 해제(Weight Unpacking) 및 역양자화 메커니즘(Dequantization Mechanism)에 따라 달라진다.

학습 후 양자화(Post-Training Quantization, PTQ)는 기존의 사전 학습된 모델(Pretrained Model)을 전체 재학습 없이 최적화할 수 있기 때문에 엣지 AI 배포(Edge AI Deployment)를 위한 실용적인 출발점을 제공한다. 대표적인 보정 데이터셋(Representative Calibration Dataset)을 사용하여 활성화 값의 분포(Activation Distribution)를 추정하고 적절한 수치 스케일링 매개변수(Numerical Scaling Parameters)를 결정한다. 이러한 접근 방식은 특히 기존 학습 인프라(Training Infrastructure) 또는 원본 데이터셋을 사용할 수 없는 상황에서 개발 비용(Development Cost)과 구현 시간(Implementation Time)을 줄일 수 있다.

양자화 인식 학습(Quantization-Aware Training, QAT)은 학습 후 양자화가 엣지 애플리케이션에서 요구하는 정확도를 보존하지 못할 때 더욱 중요해진다. 모의 저정밀 수치 연산(Simulated Low-precision Numerical Operation)을 학습 과정에 반영함으로써 신경망의 내부 표현(Internal Representation)이 실제 배포 제약 조건(Deployment Constraints)에 적응할 수 있도록 한다. 이러한 방법론은 특히 정밀도에 민감한 인지(Perception), 분류(Classification), 탐지(Detection), 제어(Control) 애플리케이션에서 높은 가치를 제공한다.

하드웨어 인식 양자화(Hardware-Aware Quantization)는 대상 프로세서 아키텍처(Target Processor Architecture)와 지원되는 수치 연산(Numerical Operation)에 대한 세부적인 고려를 요구한다. 임베디드 GPU(Embedded GPU), 신경망 처리 장치(NPU), 디지털 신호 처리기(DSP), 현장 프로그래밍 가능 게이트 배열(Field-Programmable Gate Array, FPGA), 마이크로컨트롤러(Microcontroller)는 서로 다른 계산 능력(Computational Capability), 메모리 계층 구조(Memory Hierarchy), 연산자 제약 조건(Operator Restriction)을 가진다. 따라서 양자화 구성(Quantization Configuration)은 이론적인 수치 압축률(Numerical Compression Ratio)뿐만 아니라 실제 하드웨어 실행 특성(Hardware Execution Characteristics)을 기반으로 선택해야 한다.

메모리 최적화(Memory Optimization)는 엣지 장치가 제한된 시스템 메모리(System Memory)와 온칩 저장 용량(On-chip Storage Capacity)을 가지는 경우가 많기 때문에 핵심적인 고려사항이다. 양자화된 모델 매개변수(Quantized Model Parameters)는 저장 공간 요구량을 줄이며, 양자화된 활성화 값(Quantized Activations)은 중간 텐서 메모리 사용량(Intermediate Tensor Memory Consumption)을 감소시킬 수 있다. 효율적인 메모리 할당(Memory Allocation), 텐서 재사용(Tensor Reuse), 연산자 융합(Operator Fusion), 외부 메모리 접근(External Memory Access)의 감소는 저정밀 추론(Low-precision Inference)의 실질적인 이점을 더욱 향상시킨다.

에너지 효율성(Energy Efficiency)은 엣지 AI 양자화를 채택하는 또 다른 주요 동기이다. 저정밀 연산(Low-precision Arithmetic)은 수치 계산에 필요한 에너지를 감소시킬 수 있으며, 더욱 작은 데이터 표현(Data Representation)은 에너지 소비가 큰 메모리 전송(Memory Transfer)을 줄인다. 이러한 개선 효과는 에너지 가용성(Energy Availability)이 운영 지속시간(Operational Endurance)에 직접적인 영향을 미치는 배터리 구동 로봇(Battery-powered Robot), 휴대용 계측기(Portable Instrument), 무선 센서(Wireless Sensor), 연속 동작형 임베디드 시스템(Continuously Operating Embedded System)에서 특히 중요하다.

열 관리(Thermal Management)는 소형 엣지 AI 시스템(Compact Edge AI System)의 계산 효율성(Computational Efficiency)과 밀접하게 관련되어 있다. 지속적인 고정밀 추론 작업 부하(High-precision Inference Workload)는 프로세서 온도(Processor Temperature)를 상승시키고 열 스로틀링(Thermal Throttling)을 유발하여 사용 가능한 계산 성능을 저하시킬 수 있다. 적절하게 양자화된 신경망은 전력 소모에 따른 열 발생(Power Dissipation)을 줄이고, 까다로운 환경 조건(Environmental Conditions)에서 장시간 동작하는 동안 더욱 일관된 실행 성능(Execution Performance)을 유지하는 데 도움이 된다.

실시간 엣지 AI 애플리케이션(Real-time Edge AI Application)은 높은 평균 계산 처리량(Average Computational Throughput)뿐만 아니라 예측 가능한 추론 지연시간(Predictable Inference Latency)을 요구한다. 자율 로봇(Autonomous Robot), 산업용 검사 시스템(Industrial Inspection System), 지능형 제어 플랫폼(Intelligent Control Platform)은 정의된 시간 제약 조건(Timing Constraints) 내에서 센서 정보를 처리해야 한다. 양자화는 실행 시간(Execution Time)을 단축하는 데 기여할 수 있지만, 최악 조건 지연시간(Worst-case Latency), 스케줄링 간섭(Scheduling Interference), 메모리 경합(Memory Contention), 정밀도 변환 오버헤드(Precision Conversion Overhead)도 함께 평가해야 한다.

엣지 AI를 위한 보정 데이터셋(Calibration Dataset)은 배포된 시스템이 동작하는 실제 물리적 환경(Physical Environment)을 정확하게 반영해야 한다. 조명(Illumination), 온도(Temperature), 센서 잡음(Sensor Noise), 객체 외형(Object Appearance), 움직임(Motion), 환경 조건의 변화는 활성화 값의 분포에 영향을 줄 수 있다. 보정 데이터의 다양성(Calibration Diversity)이 충분하지 않으면 과도한 수치 클리핑(Numerical Clipping)이나 표현 정확도(Representation Accuracy)의 저하가 발생하여 통제된 실험실 환경(Controlled Laboratory Environment)을 벗어난 실제 운영 환경에서 모델 강건성(Model Robustness)이 저하될 수 있다.

혼합 정밀도 양자화(Mixed-precision Quantization)는 엣지 AI 개발자가 개별 신경망 구성 요소의 기능적 민감도(Functional Sensitivity)에 따라 수치 정밀도를 할당할 수 있도록 한다. 핵심 인지 계층(Critical Perception Layer), 회귀 출력(Regression Output), 수치적으로 민감한 연산(Numerically Sensitive Operation)은 더 높은 정밀도를 유지하는 반면, 상대적으로 민감도가 낮은 구성 요소는 INT8 또는 INT4 표현을 사용할 수 있다. 이러한 전략은 계산 효율성과 애플리케이션별 정확도 및 신뢰성 요구사항(Application-specific Accuracy and Reliability Requirements) 사이에서 균형을 제공한다.

엣지 추론 프레임워크(Edge Inference Framework)와 컴파일러 기술(Compiler Technology)은 그래프 최적화(Graph Optimization), 연산자 융합(Operator Fusion), 메모리 계획(Memory Planning), 하드웨어 특화 커널 생성(Hardware-specific Kernel Generation)을 통해 양자화된 모델의 배포를 지원한다. TensorRT, OpenVINO, LiteRT, ONNX Runtime, 공급업체별 NPU 도구 체인(Vendor-specific NPU Toolchain)과 같은 기술은 서로 다른 최적화 기능(Optimization Capability)을 제공한다. 프레임워크를 선택할 때는 연산자 지원 범위(Operator Coverage), 수치 형식 호환성(Numerical Format Compatibility), 대상 장치의 제약 조건(Target Device Constraints)을 고려해야 한다.

마이크로컨트롤러 기반 AI(Microcontroller-based AI)를 위한 양자화는 사용 가능한 메모리와 계산 자원이 극도로 제한될 수 있기 때문에 추가적인 기술적 과제를 제시한다. 완전 정수 추론(Fully Integer Inference)은 지원되는 연산에서 부동소수점 하드웨어(Floating-point Hardware)에 대한 의존성을 제거하여 저전력 마이크로컨트롤러(Low-power Microcontroller)에서도 신경망을 실행할 수 있도록 한다. 효율적인 소규모 텐서 할당(Compact Tensor Allocation)과 최적화된 고정소수점 연산(Fixed-point Arithmetic)은 실용적인 초소형 머신러닝(TinyML) 및 임베디드 지능(Embedded Intelligence) 애플리케이션을 구현하는 데 필수적이다.

종합적인 검증(Comprehensive Validation)은 대표적인 운영 조건(Representative Operating Conditions)과 최악의 운영 조건(Worst-case Operating Conditions)에서 양자화된 엣지 AI 모델을 평가해야 한다. 엔지니어는 예측 정확도(Predictive Accuracy), 추론 지연시간(Inference Latency), 최대 메모리 사용량(Peak Memory Utilization), 추론당 에너지 소비량(Energy per Inference), 프로세서 온도(Processor Temperature), 지속 실행 안정성(Sustained Execution Stability)을 측정해야 한다. 안전 민감형 애플리케이션(Safety-sensitive Application)에서는 치명적인 예측 오류(Critical Prediction Error), 환경적 강건성(Environmental Robustness), 시스템 수준 성능 요구사항(System-level Performance Requirements)의 충족 여부를 추가적으로 평가해야 한다.

궁극적으로 엣지 AI 양자화는 수치 최적화(Numerical Optimization), 신경망 아키텍처(Neural Network Architecture), 임베디드 컴퓨팅(Embedded Computing), 물리적 운영 제약 조건(Physical Operating Constraints)을 통합하는 하드웨어와 소프트웨어의 공동 설계(Hardware-Software Co-design) 방법론이다. 성공적인 구현을 위해서는 모델 학습(Model Training), 보정(Calibration), 컴파일러 최적화(Compiler Optimization), 하드웨어 선택(Hardware Selection), 현장 검증(Field Validation)에 걸쳐 유기적으로 조정된 의사결정이 필요하다. 이러한 접근 방식은 엣지 환경에서 신뢰할 수 있고 에너지 효율적인 지능(Reliable and Energy-efficient Intelligence)을 구현하기 위한 핵심적인 기술적 기반을 확립한다.
