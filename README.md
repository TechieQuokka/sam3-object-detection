# SAM3 Object Detection

SAM3 (Segment Anything Model 3)를 사용하여 이미지에서 모든 객체를 자동으로 감지하고 시각화하는 프로젝트입니다.

## 🎯 주요 기능

- **자동 객체 감지**: 10개의 다양한 텍스트 프롬프트를 사용하여 모든 유형의 객체 감지
- **배치 처리**: 여러 이미지를 한 번에 처리
- **시각화**: 감지된 객체를 컬러 마스크로 시각화
- **통계 분석**: 이미지별, 프롬프트별 감지 통계 제공
- **결과 저장**: 감지 결과를 고해상도 이미지로 저장

## 📋 감지 가능한 객체 카테고리

프로젝트는 다음 10가지 텍스트 프롬프트를 사용하여 광범위한 객체를 감지합니다:

| 카테고리 | 설명 |
|---------|------|
| object  | 일반적인 객체 |
| thing   | 사물 |
| item    | 물건 |
| person  | 사람 |
| animal  | 동물 |
| vehicle | 차량 |
| furniture | 가구 |
| food    | 음식 |
| building | 건물 |
| plant   | 식물 |

## 🚀 시작하기

### 필수 요구사항

- Python 3.12 이상
- PyTorch 2.7 이상
- CUDA 지원 GPU (권장)
- Hugging Face 계정 및 인증

### 설치

1. **SAM3 설치 확인**
   ```bash
   cd sam3
   pip install -e .
   ```

2. **Hugging Face 인증**
   ```bash
   huggingface-cli login
   ```

   SAM3 모델은 Hugging Face에서 자동으로 다운로드됩니다.
   모델 접근 권한: https://huggingface.co/facebook/sam3

3. **추가 패키지 설치**
   ```bash
   pip install jupyter matplotlib pillow numpy
   ```

## 📖 사용 방법

### Jupyter Notebook 실행

```bash
jupyter notebook object_detection_all.ipynb
```

노트북을 열고 셀을 순서대로 실행하면:

1. **환경 설정**: 라이브러리 임포트 및 GPU 설정
2. **모델 로드**: SAM3 모델 자동 다운로드 및 초기화
3. **이미지 로드**: `images/` 디렉토리의 모든 이미지 자동 인식
4. **객체 감지**: 각 이미지에서 10가지 프롬프트로 객체 감지
5. **결과 저장**: `results/` 디렉토리에 감지 결과 저장
6. **통계 분석**: 전체 감지 통계 및 시각화

### 프로젝트 구조

```
.
├── object_detection_all.ipynb   # 메인 Jupyter 노트북
├── README.md                     # 프로젝트 문서
├── images/                       # 입력 이미지 디렉토리
│   ├── 1.jpg
│   ├── 2.jpg
│   └── ...
├── results/                      # 감지 결과 저장 디렉토리
│   ├── detection_1.jpg
│   ├── detection_2.jpg
│   └── ...
└── sam3/                         # SAM3 소스 코드
    ├── sam3/
    │   ├── model/
    │   ├── assets/
    │   └── ...
    └── ...
```

## 🎨 결과 예시

각 이미지에 대해 2x5 그리드로 10개의 프롬프트 결과를 표시합니다:

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│   object    │    thing    │    item     │   person    │   animal    │
│  (N objects)│  (N objects)│  (N objects)│  (N objects)│  (N objects)│
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  vehicle    │  furniture  │    food     │  building   │    plant    │
│  (N objects)│  (N objects)│  (N objects)│  (N objects)│  (N objects)│
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

### 실제 감지 결과

프로젝트를 실행하여 생성된 실제 결과 이미지들입니다. 각 이미지는 10개의 서로 다른 텍스트 프롬프트로 감지한 객체를 컬러 마스크로 표시합니다.

#### 샘플 결과 1-3
<table>
  <tr>
    <td><img src="results/detection_1.jpg" width="350"/></td>
    <td><img src="results/detection_2.jpg" width="350"/></td>
    <td><img src="results/detection_3.jpg" width="350"/></td>
  </tr>
  <tr>
    <td align="center"><b>Image 1 Detection</b></td>
    <td align="center"><b>Image 2 Detection</b></td>
    <td align="center"><b>Image 3 Detection</b></td>
  </tr>
</table>

#### 샘플 결과 4-6
<table>
  <tr>
    <td><img src="results/detection_4.jpg" width="350"/></td>
    <td><img src="results/detection_5.jpg" width="350"/></td>
    <td><img src="results/detection_6.jpg" width="350"/></td>
  </tr>
  <tr>
    <td align="center"><b>Image 4 Detection</b></td>
    <td align="center"><b>Image 5 Detection</b></td>
    <td align="center"><b>Image 6 Detection</b></td>
  </tr>
</table>

#### 샘플 결과 7-9
<table>
  <tr>
    <td><img src="results/detection_7.jpg" width="350"/></td>
    <td><img src="results/detection_8.jpg" width="350"/></td>
    <td><img src="results/detection_9.jpg" width="350"/></td>
  </tr>
  <tr>
    <td align="center"><b>Image 7 Detection</b></td>
    <td align="center"><b>Image 8 Detection</b></td>
    <td align="center"><b>Image 9 Detection</b></td>
  </tr>
</table>

#### 샘플 결과 10
<table>
  <tr>
    <td><img src="results/detection_10.jpg" width="350"/></td>
  </tr>
  <tr>
    <td align="center"><b>Image 10 Detection</b></td>
  </tr>
</table>

> 💡 **결과 해석**: 각 결과 이미지는 2×5 그리드로 구성되어 있으며, 각 셀은 서로 다른 텍스트 프롬프트(object, thing, item, person, animal, vehicle, furniture, food, building, plant)의 감지 결과를 보여줍니다. 컬러 마스크는 감지된 객체 영역을 시각적으로 표시합니다.

### 결과 파일 정보

| 파일명 | 크기 | 설명 |
|--------|------|------|
| `detection_1.jpg` | 533 KB | 이미지 1 감지 결과 |
| `detection_2.jpg` | 374 KB | 이미지 2 감지 결과 |
| `detection_3.jpg` | 982 KB | 이미지 3 감지 결과 |
| `detection_4.jpg` | 587 KB | 이미지 4 감지 결과 |
| `detection_5.jpg` | 440 KB | 이미지 5 감지 결과 |
| `detection_6.jpg` | 729 KB | 이미지 6 감지 결과 |
| `detection_7.jpg` | 856 KB | 이미지 7 감지 결과 |
| `detection_8.jpg` | 1.1 MB | 이미지 8 감지 결과 |
| `detection_9.jpg` | 401 KB | 이미지 9 감지 결과 |
| `detection_10.jpg` | 445 KB | 이미지 10 감지 결과 |

**총 용량**: ~6.3 MB (10개 이미지)

## 📊 출력 결과

노트북 실행 시 다음과 같은 결과를 얻을 수 있습니다:

### 1. 이미지별 감지 결과
- 각 프롬프트별 감지된 객체 수
- 시각화된 마스크 이미지
- 고해상도 결과 이미지 저장 (`results/detection_*.jpg`)

### 2. 통계 분석
- **이미지별 통계**: 각 이미지에서 감지된 총 객체 수
- **프롬프트별 통계**: 각 프롬프트로 감지된 총 객체 수
- **막대 그래프**: 프롬프트별/이미지별 감지 수 비교

### 3. 전체 요약
```
전체 감지 결과 요약
============================================================
1.jpg: 45개 객체 (중복 포함)
  - object: 12개
  - person: 5개
  - vehicle: 3개
  ...

프롬프트별 통계
============================================================
object: 120개 (전체 이미지)
person: 45개 (전체 이미지)
...

전체 감지된 객체 수: 450개 (중복 포함)
처리된 이미지 수: 10개
평균 객체 수/이미지: 45.0개
```

## ⚙️ 설정 조정

### Confidence Threshold 변경
```python
processor = Sam3Processor(model, confidence_threshold=0.3)
```
- **낮은 값 (0.2-0.3)**: 더 많은 객체 감지, 오탐지 증가 가능
- **높은 값 (0.5-0.7)**: 확실한 객체만 감지, 누락 가능

### 텍스트 프롬프트 커스터마이징
```python
text_prompts = [
    "object",
    "person",
    "car",
    "dog",
    "cat",
    # 원하는 프롬프트 추가
]
```

### 결과 저장 경로 변경
```python
results_dir = "my_results"  # 원하는 디렉토리 이름
```

## 🔧 문제 해결

### CUDA 메모리 부족
```python
# 이미지를 한 번에 하나씩 처리하거나
# 이미지 크기를 줄이세요
```

### 모델 다운로드 실패
```bash
# Hugging Face 인증 확인
huggingface-cli login

# 또는 수동으로 모델 다운로드
huggingface-cli download facebook/sam3
```

### ImportError
```python
# sys.path에 sam3 추가 확인
import sys
sys.path.insert(0, "sam3")
```

## 📝 기술 스택

- **SAM3**: Meta의 Segment Anything Model 3
- **PyTorch**: 딥러닝 프레임워크
- **Matplotlib**: 결과 시각화
- **PIL/Pillow**: 이미지 처리
- **NumPy**: 수치 연산

## 📚 참고 자료

- [SAM3 공식 GitHub](https://github.com/facebookresearch/sam3)
- [SAM3 논문](https://ai.meta.com/research/publications/sam-3-segment-anything-with-concepts/)
- [SAM3 Hugging Face](https://huggingface.co/facebook/sam3)
- [SAM3 데모](https://segment-anything.com/)

## 📄 라이선스

이 프로젝트는 SAM3의 라이선스를 따릅니다.

## 🤝 기여

버그 리포트, 기능 제안, PR 환영합니다!

## 📧 문의

프로젝트 관련 문의사항이 있으시면 이슈를 열어주세요.

---

**Made with SAM3 🚀**
