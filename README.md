# FoodVision-Calorie 🍱  
YOLOv8으로 음식 이미지를 탐지하고, JSON 칼로리 DB를 이용해  
**각 음식의 예상 칼로리 + 이미지 전체 총 칼로리**를 계산·시각화하는 데모 프로젝트입니다.

---

## 1. 구현된 기능 소개

### ✅ YOLOv8 기반 음식 탐지
- `ultralytics.YOLO` 모델(`yolov8s.pt`)을 사용해 이미지 속 음식 객체를 탐지합니다.
- 각 bounding box에 대해 클래스 ID → 클래스 이름(예: `pizza`, `sandwich`)을 얻습니다.

### ✅ 칼로리 계산 및 합산
- `data/calorie_db.json`에서 **클래스 이름 → 1인분 기준 kcal**을 조회합니다.
- 탐지 1개를 1인분으로 보고 같은 음식이 여러 번 탐지되면 그만큼 칼로리를 누적합니다.
- 예) `sandwich` 2개, `pizza` 1개 → `433 × 2 + 285 = 1151 kcal`

### ✅ 결과 이미지 시각화
- 각 탐지 박스마다:
  - 초록색 bounding box
  - `라벨 (XXX kcal)` 텍스트 (DB에 없으면 `N/A kcal`)
- 이미지 좌상단에 전체 합계:
  - `Total: NNN kcal` (빨간색 텍스트) 표시
- 최종 이미지를 파일로 저장하고, 총 칼로리를 함께 반환합니다.

### ✅ 간단한 CLI 실행
- 아래 한 줄로 실행 가능:
  
    python src/main.py --image path/to/image.jpg --out result.jpg

- 실행 후 콘솔 예시:
    Detection completed!
    Output saved at: result.jpg
    Total calories: 1151

### ✅ 인식 가능한 음식 클래스 (현재)

현재 YOLOv8 모델과 `calorie_db.json`이 지원하도록 구성된 음식 클래스는 다음과 같습니다.

- `banana`
- `apple`
- `sandwich`
- `orange`
- `broccoli`
- `carrot`
- `hot dog`
- `pizza`
- `donut`
- `cake`

> ※ YOLO 모델이 내보내는 클래스 이름과 `calorie_db.json`의 key가 위 목록과 동일해야  
>   칼로리가 제대로 합산됩니다.

---

## 2. 데모 이미지 / 동영상

- 예시 입력 이미지 파일: `demo/sample1.jpeg`  
- 예시 출력 이미지 파일: `demo/result.jpg`  

실제 예시는 아래와 같습니다.

![예시 입력 이미지](demo/sample1.jpeg)

![예시 출력 이미지](demo/result.jpg)

(선택) 추후에 시연 영상을 제작했다면, 아래와 같이 링크를 추가할 수 있습니다.

- 데모 영상: (추가 예정)  
  예시: https://youtu.be/your-demo-link

---

## 3. 설치 방법 (pip install)

### 3-1. 환경 준비

저장소 클론:

    git clone https://github.com/vividhoya/FoodVision-Calorie.git
    cd FoodVision-Calorie

가상환경 생성(선택):

- Windows:

      python -m venv .venv
      .\.venv\Scripts\activate

- macOS / Linux:

      python -m venv .venv
      source .venv/bin/activate

### 3-2. 패키지 설치

    pip install -r requirements.txt

`requirements.txt`에는 대략 다음과 같은 의존성이 포함됩니다.

- ultralytics (YOLOv8)
- opencv-python
- numpy
- torch (PyTorch)

### 3-3. YOLO 가중치 파일

- `yolov8s.pt` 파일은 프로젝트 루트(최상단)에 위치해야 합니다.
- 저장소에 포함되어 있지 않다면 Ultralytics 공식 배포 또는 문서를 참고해 동일 이름으로 다운로드 후 **프로젝트 루트에 두면 됩니다.**

---

## 4. 실행 방법 (python src/main.py)

프로젝트 루트에서 다음과 같이 실행합니다.

    python src/main.py --image path/to/input.jpg --out result.jpg

### 주요 인자

- `--image` (필수)  
  분석할 입력 이미지 경로  
  예: `--image demo/sample1.jpeg`

- `--out` (선택, 기본값: `result.jpg`)  
  결과 이미지를 저장할 파일 이름 또는 경로  
  예: `--out demo/result.jpg`

### 실행 결과 예시 (콘솔)

    Detection completed!
    Output saved at: result.jpg
    Total calories: 1151

---

## 5. 사용한 기술 (YOLO, OpenCV 등)

- **Python 3.x**  
  전체 애플리케이션 로직 구현

- **Ultralytics YOLOv8 (`ultralytics`)**  
  사전 학습된 YOLOv8s 객체 탐지 모델을 이용해 음식 객체 탐지

- **PyTorch (`torch`)**  
  YOLOv8 내부에서 사용하는 딥러닝 프레임워크

- **OpenCV (`opencv-python`)**  
  이미지 읽기/쓰기(`cv2.imread`, `cv2.imwrite`),  
  bounding box 및 텍스트 그리기(`cv2.rectangle`, `cv2.putText`)

- **NumPy (`numpy`)**  
  모델 결과를 다루는 수치 연산, 배열 처리

- **JSON**  
  `data/calorie_db.json`을 통해 음식 이름 ↔ 칼로리 매핑 관리

---

## 6. 참고자료 링크

- YOLOv8 공식 문서  
  https://docs.ultralytics.com/models/yolov8/

- Ultralytics YOLO GitHub 저장소  
  https://github.com/ultralytics/ultralytics

- OpenCV 공식 사이트 & 문서  
  https://opencv.org/  
  https://docs.opencv.org/

- PyTorch 공식 사이트  
  https://pytorch.org/

---

## 7. 폴더 구조 설명

    FoodVision-Calorie/
    ├── data/
    │   └── calorie_db.json        # 음식별 1인분 칼로리 정보(JSON)
    ├── demo/
    │   ├── sample1.jpeg           # 예시 입력 이미지
    │   └── result.jpg             # 예시 출력 이미지 (실행 후 생성)
    ├── src/
    │   ├── main.py                # CLI 진입점 (argparse + FoodDetector 실행)
    │   ├── detector.py            # FoodDetector 클래스 (YOLO + 칼로리 합산 로직)
    │   └── __pycache__/           # Python 바이트코드 캐시
    ├── yolov8s.pt                 # YOLOv8s 가중치 파일
    ├── requirements.txt           # Python 의존성 목록
    ├── LICENSE                    # MIT License
    └── README.md                  # 프로젝트 설명 문서(본 파일)

### 주요 파일 설명

- `data/calorie_db.json`  
  - 형식:  
        {
          "banana": 105,
          "apple": 95,
          "sandwich": 433,
          "orange": 70,
          "broccoli": 35,
          "carrot": 60,
          "hot dog": 290,
          "pizza": 285,
          "donut": 250,
          "cake": 340
        }
  - YOLO 모델이 반환하는 클래스 이름과 key 이름이 일치해야 합니다.

- `src/detector.py`  
  - `FoodDetector` 클래스에서
    - 모델 로딩 (`YOLO(model_path)`)
    - 칼로리 DB 로딩 (`calorie_db.json`)
    - `detect_and_annotate(img_path, out_path)` 메서드를 통해  
      이미지 로딩 → 탐지 → 박스/텍스트 그리기 → Total kcal 계산 → 저장까지 처리

- `src/main.py`  
  - `argparse`로 CLI 인자를 받은 뒤 `FoodDetector`를 호출해 한 번에 실행할 수 있도록 구성

---

## 8. 라이선스 안내 (MIT)

이 프로젝트는 **MIT License**를 따릅니다.  
자세한 내용은 저장소의 `LICENSE` 파일을 참고하세요.

---

## 9. 프로젝트 진행 중 문제점과 개선할 점

### 9-1. 칼로리 추정 정확도 한계

- 문제점  
  - 현재 구현은 “탐지 1개 = 1인분”으로 가정합니다.  
  - 실제로는 접시에 담긴 양(반접시, 두 접시 등)을 구분하지 못합니다.

- 개선 아이디어  
  - bounding box 면적이나 세그멘테이션을 활용해 **양(비율)**을 추정  
    예) 박스 면적이 기준보다 작으면 0.5인분, 크면 1.5인분 등으로 조정  
  - 그람 단위 데이터가 있다면  
    “칼로리/그램 × 추정 그람수”로 더 정교하게 계산

### 9-2. 칼로리 DB와 클래스 이름의 불일치

- 문제점  
  - YOLO 모델이 반환하는 라벨 이름과 `calorie_db.json`의 key가 다르면 `N/A kcal`로 출력됩니다.

- 개선 아이디어  
  - 라벨 이름을 정규화하는 매핑 테이블 추가  
    예) `"hotdog" → "hot dog"`  
  - 다양한 음식에 대한 칼로리 정보를 추가해 DB 확장

### 9-3. 모델/데이터 커스터마이징 부족

- 문제점  
  - 기본 YOLOv8s 모델만 사용하면, 특정 음식(한식 등)에 대한 인식률이 낮을 수 있습니다.

- 개선 아이디어  
  - Food-11, Food-101 등 공개 음식 데이터셋을 활용해 **커스텀 학습** 진행  
  - 실제 사용 환경(학교 급식, 한식당 메뉴 등)에 맞는 **자체 데이터셋** 수집 후 파인튜닝

### 9-4. UI/UX 부족 (CLI-only)

- 문제점  
  - 현재는 CLI로만 사용할 수 있어, 비개발자 입장에서 사용성이 떨어집니다.

- 개선 아이디어  
  - 간단한 웹 UI(예: Streamlit, Gradio) 추가  
  - 이미지를 드래그 앤 드롭하면 바로 결과를 보여주는 인터페이스 제공

### 9-5. 성능 및 확장성

- 문제점  
  - CPU 환경에서 큰 이미지를 여러 장 처리할 경우 속도가 느릴 수 있습니다.

- 개선 아이디어  
  - GPU 환경에서 실행하는 옵션 안내  
  - 폴더 단위 이미지 일괄 처리 스크립트 추가  
  - 결과를 CSV/JSON 등으로 저장해 나중에 통계 분석에 활용

---

## 10. 개발 과정에서의 시행착오 (Food-11 기반 v1)

이 프로젝트는 처음부터 지금과 같은 **YOLOv8 객체 탐지 + 칼로리 합산** 구조였던 것은 아닙니다.  
초기에는 `Food-11` 데이터셋을 이용해 **분류(Classification) 모델**을 파인튜닝하는 방식으로 시작했습니다.

### 10-1. Food-11 + YOLOv8 분류 기반 초기 버전

- `Food-11` 공개 데이터셋을 다운로드해서 YOLOv8 분류 모드에 맞게 폴더 구조를 정리했습니다.
- YOLOv8 분류 모델을 Food-11의 11개 클래스(예: Bread, Dessert, Fried food …)에 맞게 파인튜닝했습니다.
- 학습된 모델을 이용해 아래와 같은 **CLI 프로그램**을 만들었습니다.
  - 사용자가 이미지 경로와 “몇 인분인지”를 터미널에 입력
  - 모델이 가장 가능성이 높은 음식 클래스를 예측
  - 해당 클래스에 대응하는 1인분 칼로리에 인분 수를 곱해 결과를 출력

CLI 예시는 아래와 같습니다.

![초기 버전 CLI 예시](demo/v1_cli_example.png)

- 예측 결과 예:
  - 클래스: Dessert  
  - 신뢰도: 54.89%  
  - 기준 1인분 칼로리: 150 kcal  
  - 1.0 인분 기준 예상 칼로리: 150.0 kcal  

이미지 위에는 아래와 같이 상단에 텍스트만 간단히 표시하는 방식이었습니다.

![초기 버전 시각화 예시](demo/v1_overlay_example.png)

### 10-2. 이 접근을 버리게 된 이유

초기 버전은 “돌아가기는” 했지만, 실제로 써 보기에는 다음과 같은 한계가 분명했습니다.

1. **정확도가 충분히 높지 않음**
   - 일부 이미지는 Food-11 클래스들 사이에서 애매하게 헷갈리는 경우가 많았고,
   - 위 예시처럼 신뢰도가 50~60%대에 머무는 경우도 자주 발생했습니다.
2. **한 장에 한 가지 음식만 있다는 가정**
   - 분류 모델 특성상 이미지를 통째로 하나의 클래스로만 예측하기 때문에,
   - 한 이미지에 두 가지 이상 음식이 있는 경우(예: 샌드위치 + 피자)를 다룰 수 없었습니다.
3. **시각화/사용성 측면에서 아쉬움**
   - bounding box가 없어서 “어느 부분을 보고 예측했는지” 직관적으로 보이지 않았습니다.
   - 결과가 CLI 텍스트 위주라, 팀 프로젝트 시연이나 README에서 보여주기에 임팩트가 떨어졌습니다.

이런 이유들 때문에, Food-11 분류 기반 v1은 결국 **가라엎고** 새로 설계하기로 했습니다.

### 10-3. 현재 방식으로 전환하면서 얻은 것

이후 방향을 완전히 바꿔서, 지금 README에서 설명하는 것처럼 **YOLOv8 객체 탐지 + 칼로리 DB 합산** 방식으로 전환했습니다.

- 한 장에 여러 개의 음식이 있어도 각각 bounding box를 만들고,  
  각 음식별 칼로리를 따로 계산한 뒤 총합을 구할 수 있게 됨
- “어디가 무엇인지”를 바로 알 수 있는 시각적인 결과 이미지 제공
- 현재 지원 중인 10개 클래스(바나나, 사과, 샌드위치, 오렌지, 브로콜리, 당근, 핫도그, 피자, 도넛, 케이크)에 대해  
  `calorie_db.json`만 잘 맞춰 주면 데모로 보여 주기에도 직관적인 결과를 얻을 수 있게 됨

이 시행착오 과정을 통해,

- 이 프로젝트의 목표(한 이미지 안에서 **여러 음식의 총 칼로리**를 계산하는 것)에  
  **분류 모델**보다 **객체 탐지 모델**이 훨씬 잘 맞는다는 점을 확인했고,
- 그 결과, 지금의 구조와 UI/시각화 방식으로 정착하게 되었습니다.
