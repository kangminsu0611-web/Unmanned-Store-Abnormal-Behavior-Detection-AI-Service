# AI 번견 (AI CCTV Monitoring System)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![MongoDB](https://img.shields.io/badge/MongoDB-5.0+-brightgreen.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**AI 기반 실시간 CCTV 모니터링 및 이상행동 감지 시스템**

무인점포를 위한 24시간 자동 보안 감시 솔루션

[기능 소개](#-주요-기능) • [설치 방법](#-설치-방법) • [사용법](#-사용-방법) • [API 문서](#-api-엔드포인트)

</div>

---

## 📋 목차

- [프로젝트 개요](#-프로젝트-개요)
- [주요 기능](#-주요-기능)
- [기술 스택](#-기술-스택)
- [시스템 아키텍처](#-시스템-아키텍처)
- [프로젝트 구조](#-프로젝트-구조)
- [설치 방법](#-설치-방법)
- [설정](#-설정)
- [사용 방법](#-사용-방법)
- [API 엔드포인트](#-api-엔드포인트)
- [데이터베이스 구조](#-데이터베이스-구조)
- [주요 알고리즘](#-주요-알고리즘)
- [문제 해결](#-문제-해결)
- [기여하기](#-기여하기)
- [라이선스](#-라이선스)

---

## 🎯 프로젝트 개요

**AI 번견**은 무인점포를 위한 실시간 CCTV 모니터링 시스템입니다. YOLOv8과 MMAction2를 활용한 딥러닝 기반 이상행동 감지 기술로 도난 행위를 실시간으로 감지하고, 위험도에 따라 영상을 자동 분류하여 저장합니다. 또한 카카오톡 메시지를 통한 즉각적인 알림 기능을 제공합니다.

### 핵심 가치

- 🤖 **AI 기반 자동 감지**: 사람 개입 없이 24시간 자동 모니터링
- ⚡ **실시간 처리**: 지연 없는 실시간 비디오 스트리밍 및 분석
- 📊 **스마트 분류**: 위험도에 따른 자동 영상 분류 및 저장
- 🔔 **즉각 알림**: 이상행동 감지 시 카카오톡 알림 전송
- 📈 **통계 분석**: 위험도별 통계 및 시각화 제공

---

## ✨ 주요 기능

### 1. 실시간 CCTV 모니터링
- 최대 4대의 CCTV 동시 스트리밍
- 카메라 연결 상태 자동 감지 및 재연결
- 실시간 FPS 모니터링 및 성능 최적화

### 2. AI 기반 이상행동 감지
- **YOLOv8**: 실시간 사람 감지
- **MMAction2**: 행동 분석 (도난/구매 행동 구분)
  - 물품습득 행동 감지
  - 구매 행동 감지
  - 확률 기반 위험도 평가

### 3. 위험도별 자동 분류
- **위험 (Danger)**: 물품습득 확률 ≥ 97%, 구매 확률 < 80%
- **주의 (Warning)**: 물품습득 확률 90~97%, 구매 확률 < 80%
- **안전 (Safety)**: 구매 확률 ≥ 80% 또는 정상 행동

### 4. 영상 관리 시스템
- MongoDB GridFS를 통한 대용량 영상 저장
- 위험도별 컬렉션 분리 관리
- 자동 영상 정리 (안전 영상 24시간 후 자동 삭제)
- 영상 스트리밍 및 다운로드 지원

### 5. 알림 시스템
- 카카오톡 메시지 자동 전송
- 위험/주의 행동 감지 시 즉각 알림
- 경고음 재생

### 6. 대시보드 및 통계
- 실시간 CCTV 모니터링 화면
- 위험도별 통계 및 시각화
- 최근 이벤트 목록
- 녹화 영상 조회 및 필터링

---

## 🛠 기술 스택

### Backend
- **Flask 2.0+**: 웹 프레임워크
- **Python 3.10+**: 프로그래밍 언어

### AI/ML
- **YOLOv8**: 객체 감지 (사람 감지)
- **MMAction2**: 행동 인식 (이상행동 감지)
- **OpenCV**: 영상 처리
- **PyTorch**: 딥러닝 프레임워크

### Database
- **MongoDB**: 메인 데이터베이스
- **GridFS**: 대용량 영상 파일 저장

### Frontend
- **HTML5/CSS3**: 마크업 및 스타일링
- **JavaScript (ES6+)**: 클라이언트 사이드 로직
- **Bootstrap 5**: UI 프레임워크
- **Chart.js**: 통계 시각화

### 기타
- **APScheduler**: 백그라운드 작업 스케줄링
- **bcrypt**: 비밀번호 암호화
- **Kakao Talk API**: 메시지 전송

---

## 🏗 시스템 아키텍처

```
┌─────────────────┐
│   Web Browser   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Flask Server  │◄────┐
│   (app.py)      │     │
└────────┬────────┘     │
         │              │
    ┌────┴────┐          │
    │        │          │
    ▼        ▼          │
┌────────┐ ┌──────────┐ │
│ YOLOv8 │ │ MMAction2│ │
│ (사람  │ │ (행동    │ │
│ 감지)  │ │ 분석)    │ │
└───┬────┘ └────┬─────┘ │
    │           │       │
    └─────┬─────┘       │
          │             │
          ▼             │
    ┌──────────┐        │
    │  OpenCV  │        │
    │ (영상처리)│        │
    └────┬─────┘        │
         │              │
         ▼              │
┌─────────────────┐     │
│    MongoDB      │─────┘
│  (GridFS)       │
└─────────────────┘
```

### 데이터 흐름

1. **영상 캡처**: OpenCV를 통한 CCTV 영상 수집
2. **사람 감지**: YOLOv8로 프레임 내 사람 존재 여부 확인
3. **행동 분석**: 사람 감지 시 MMAction2로 8프레임 시퀀스 분석
4. **위험도 평가**: 물품습득/구매 확률 기반 위험도 계산
5. **영상 저장**: 위험도에 따라 MongoDB GridFS에 저장
6. **알림 전송**: 위험/주의 행동 감지 시 카카오톡 알림

---

## 📁 프로젝트 구조

```
졸작 코드/
├── app.py                      # Flask 메인 애플리케이션
├── kakao_api.py                # 카카오톡 API 연동
├── README.md                   # 프로젝트 문서
│
├── templates/                  # HTML 템플릿
│   ├── index.html              # 랜딩 페이지
│   ├── login.html              # 로그인 페이지
│   ├── main.html               # 대시보드 (메인 페이지)
│   ├── recodingvideos.html     # 녹화 영상 목록
│   ├── statistics.html         # 통계 페이지
│   └── error.html              # 에러 페이지
│
├── static/                     # 정적 파일
│   ├── css/                    # 스타일시트
│   │   ├── index.css
│   │   ├── login.css
│   │   ├── main.css
│   │   ├── recodingvideos.css
│   │   ├── statistics.css
│   │   └── style.css
│   │
│   ├── js/                     # JavaScript 파일
│   │   ├── index.js
│   │   ├── login.js
│   │   ├── main.js
│   │   ├── recodingvideos.js
│   │   └── statistics.js
│   │
│   ├── img/                    # 이미지 파일
│   │   ├── cctv.jpg
│   │   ├── disconnected.jpg
│   │   └── 경남대이미지.png
│   │
│   ├── audio/                  # 오디오 파일
│   │   └── alert_sound.mp3     # 경고음
│   │
│   ├── videos/                  # 비디오 파일
│   │   └── background.mp4      # 배경 영상
│   │
│   └── save_to_data/           # 임시 영상 저장 경로
│       ├── danger/              # 위험 영상
│       ├── middle/              # 주의 영상
│       ├── safety/               # 안전 영상
│       └── other/                # 기타 영상
│
└── logs/                        # 로그 파일 (자동 생성)
    └── video_cleanup.log
```

---

## 🚀 설치 방법

### 필수 요구사항

- Python 3.10 이상
- MongoDB 5.0 이상
- CUDA 지원 GPU (권장, CPU도 가능하나 성능 저하)
- Windows 10/11 또는 Linux

### 1. 저장소 클론

```bash
git clone <repository-url>
cd "졸작 코드"
```

### 2. 가상환경 생성 및 활성화

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. 의존성 패키지 설치

**방법 1: requirements.txt 사용 (권장)**

```bash
pip install -r requirements.txt
```

**방법 2: 개별 설치**

```bash
pip install flask pymongo bcrypt matplotlib ultralytics apscheduler opencv-python pillow numpy mmaction2 mmengine pygame requests rich
```

**중요: PyTorch 설치**

MMAction2와 YOLOv8은 PyTorch가 필요합니다. 시스템 환경에 맞게 설치하세요:

**CPU 버전:**
```bash
pip install torch torchvision torchaudio
```

**CUDA 11.8 버전 (GPU 사용):**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

**CUDA 12.1 버전 (GPU 사용):**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

> 💡 **참고**: GPU를 사용하려면 NVIDIA CUDA가 설치되어 있어야 합니다. CUDA 버전을 확인한 후 적절한 PyTorch 버전을 설치하세요.

### 4. MongoDB 설치 및 실행

**Windows:**
1. [MongoDB 공식 사이트](https://www.mongodb.com/try/download/community)에서 다운로드
2. 설치 후 MongoDB 서비스 시작

**Linux:**
```bash
sudo apt-get install mongodb
sudo systemctl start mongodb
```

**확인:**
```bash
mongosh
# 또는
mongo
```

### 5. AI 모델 준비

프로젝트는 다음 경로에 모델 파일이 필요합니다:

```
C:/py/model/
├── Abnormal_Behavior/
│   ├── tsm_imagenet-pretrained-r50_8xb16-1x1x8-100e_kinetics400-rgb.py
│   └── tsm_best_acc_epoch7.pth
└── Purchase_Behavior/
    ├── tsm_imagenet-pretrained-r50_8xb16-1x1x8-100e_kinetics400-rgb.py
    └── best_acc_top1_epoch_10.pth
```

**YOLOv8 모델은 자동 다운로드됩니다** (최초 실행 시)

### 6. 카카오톡 API 설정

`kakao_api.py` 파일에서 액세스 토큰을 설정합니다:

```python
access_token = 'YOUR_KAKAO_ACCESS_TOKEN'
```

카카오톡 API 토큰 발급 방법:
1. [카카오 개발자 콘솔](https://developers.kakao.com/) 접속
2. 애플리케이션 생성
3. REST API 키 발급
4. 카카오톡 메시지 API 권한 설정
5. 액세스 토큰 발급

---

## ⚙️ 설정

### 1. 카메라 설정

`app.py`의 `CAMERA_CONFIG`에서 카메라 정보를 수정할 수 있습니다:

```python
CAMERA_CONFIG = {
    0: {"name": "CCTV-A002", "resolution": (640, 480)},
    1: {"name": "CCTV-B003", "resolution": (640, 480)},
    2: {"name": "CCTV-B001", "resolution": (640, 480)},
    3: {"name": "CCTV-A003", "resolution": (640, 480)}
}
```

### 2. 위험도 임계값 설정

```python
HYPER_VALUE_STEAL = 0.97      # 위험 (Danger) 임계값
HYPER_VALUE_WARNING = 0.90     # 주의 (Warning) 임계값
```

### 3. MongoDB 연결 설정

기본값: `mongodb://localhost:27017/`

변경이 필요한 경우 `app.py`에서 수정:

```python
client = MongoClient('mongodb://localhost:27017/')
```

### 4. 로그인 정보

기본 비밀번호: `1234` (bcrypt 해시)

변경하려면 `app.py`에서 수정:

```python
hashed_password = bcrypt.hashpw(b"YOUR_PASSWORD", bcrypt.gensalt())
```

---

## 📖 사용 방법

### 1. 서버 실행

```bash
python app.py
```

서버가 `http://0.0.0.0:5000`에서 실행됩니다.

### 2. 웹 브라우저 접속

```
http://localhost:5000
```

### 3. 로그인

- **아이디**: `admin`
- **비밀번호**: `1234`

### 4. 주요 기능 사용

#### 대시보드
- 실시간 CCTV 모니터링 화면 확인
- 위험도별 통계 확인
- 최근 이벤트 목록 확인

#### 감지기록
- 위험도별 필터링 (위험/주의/안전/전체)
- 녹화된 영상 재생
- 영상 상세 정보 확인

#### 통계
- 위험도별 통계 차트
- 최근 추론 이미지 로그

---

## 🔌 API 엔드포인트

### 인증 필요 엔드포인트

모든 API는 로그인 세션이 필요합니다 (`@login_required`).

### 비디오 스트리밍

```
GET /video_feed/<camera_id>
```
- 실시간 CCTV 스트림 제공
- `camera_id`: 0~3

### 영상 목록 조회

```
GET /api/videos?risk_level=<level>&page=<page>&per_page=<per_page>
```
- `risk_level`: `danger`, `warning`, `safety`, `all` (기본값: `all`)
- `page`: 페이지 번호 (기본값: 1)
- `per_page`: 페이지당 항목 수 (기본값: 10)

**응답 예시:**
```json
{
  "videos": [
    {
      "id": "...",
      "risk_level": "danger",
      "filename": "theft_event_20250610_080816.mp4",
      "created_date": "2025-06-10",
      "created_time": "08:08:16",
      "steal_score": 0.98,
      "video_url": "/video/..."
    }
  ],
  "pagination": {
    "total_items": 50,
    "total_pages": 5,
    "current_page": 1,
    "per_page": 10
  }
}
```

### 통계 조회

```
GET /api/stats
```

**응답 예시:**
```json
{
  "danger": {"count": 10, "percent": 20.0, "avg_score": 0.95},
  "warning": {"count": 15, "percent": 30.0, "avg_score": 0.92},
  "safety": {"count": 25, "percent": 50.0, "avg_score": 0.85}
}
```

### 카메라 상태 조회

```
GET /api/camera-status
```

**응답 예시:**
```json
{
  "0": {
    "name": "CCTV-A002",
    "resolution": [640, 480],
    "status": "connected"
  },
  "1": {
    "name": "CCTV-B003",
    "resolution": [640, 480],
    "status": "disconnected"
  }
}
```

### 카메라 재연결

```
GET /api/camera-reconnect/<camera_id>
```

### 영상 스트리밍

```
GET /video/<file_id>
```
- MongoDB GridFS에 저장된 영상 스트리밍

---

## 🗄 데이터베이스 구조

### 데이터베이스

1. **video_surveillance**: 이벤트 로그 저장
2. **save_to_data_video**: 영상 파일 저장 (GridFS)

### 컬렉션 구조

#### events (video_surveillance)
```json
{
  "_id": ObjectId,
  "timestamp": ISODate,
  "cctv_name": "CCTV-A002",
  "risk_level": "danger",
  "steal_score": 0.98,
  "purchase_score": 0.15
}
```

#### danger_videos / warning_videos / safety_videos (save_to_data_video)
```json
{
  "_id": ObjectId,
  "filename": "theft_event_20250610_080816.mp4",
  "risk_level": "danger",
  "steal_score": 0.98,
  "purchase_score": 0.15,
  "file_size": 5242880,
  "created_date": ISODate,
  "upload_date": ISODate,
  "status": "active",
  "cctv_name": "CCTV-A002",
  "duration": 5.2
}
```

#### GridFS (fs.files)
- 실제 영상 파일은 GridFS에 저장
- 메타데이터는 위험도별 컬렉션에 저장
- `_id`로 연결

---

## 🧠 주요 알고리즘

### 1. 이상행동 감지 파이프라인

```
프레임 수집 (8프레임)
    ↓
YOLOv8 사람 감지
    ↓
사람 감지됨?
    ├─ Yes → MMAction2 행동 분석
    │         ├─ 물품습득 확률 계산
    │         └─ 구매 확률 계산
    │
    └─ No → 다음 프레임으로
```

### 2. 위험도 평가 로직

```python
if 구매_확률 >= 0.8:
    위험도 = "안전"
elif 물품습득_확률 >= 0.97:
    위험도 = "위험"
elif 물품습득_확률 >= 0.90:
    위험도 = "주의"
else:
    위험도 = "안전"
```

### 3. 영상 녹화 로직

- 사람 감지 시 녹화 시작
- 사람이 사라진 후 3초(90프레임) 추가 녹화
- 이상행동 감지 시 위험도에 따라 분류 저장
- 정상 행동은 임시 파일 삭제

### 4. 자동 정리 스케줄러

- 1시간마다 실행
- 안전 영상 중 24시간 이상 경과된 영상 자동 삭제
- DB 상태도 함께 업데이트 (soft delete)

---

## 🔧 문제 해결

### 카메라 연결 실패

**문제**: 카메라가 연결되지 않음

**해결 방법**:
1. 카메라가 올바르게 연결되어 있는지 확인
2. 다른 프로그램에서 카메라를 사용 중인지 확인
3. `app.py`의 카메라 ID 확인 (0, 1, 2, 3)
4. 웹 인터페이스에서 재연결 버튼 클릭

### MongoDB 연결 오류

**문제**: `MongoDB 연결 실패`

**해결 방법**:
1. MongoDB 서비스가 실행 중인지 확인
   ```bash
   # Windows
   net start MongoDB
   
   # Linux
   sudo systemctl start mongodb
   ```
2. 포트 27017이 사용 가능한지 확인
3. 방화벽 설정 확인

### AI 모델 로딩 실패

**문제**: 모델 파일을 찾을 수 없음

**해결 방법**:
1. 모델 파일 경로 확인 (`C:/py/model/`)
2. 모델 파일이 존재하는지 확인
3. `app.py`의 `MODEL_CONFIG` 경로 수정

### 메모리 부족

**문제**: GPU 메모리 부족 오류

**해결 방법**:
1. 배치 크기 줄이기
2. 동시 처리 카메라 수 줄이기
3. 해상도 낮추기 (640x480 → 320x240)

### 영상 저장 실패

**문제**: 영상이 저장되지 않음

**해결 방법**:
1. MongoDB GridFS 연결 확인
2. 디스크 공간 확인
3. `static/save_to_data/` 디렉토리 권한 확인

---

## 🤝 기여하기

프로젝트 개선을 위한 기여를 환영합니다!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 라이선스

이 프로젝트는 MIT 라이선스를 따릅니다.

---

## 👥 개발자

- **경남대학교** 졸업작품 프로젝트

---

## 📞 문의

프로젝트 관련 문의사항이 있으시면 이슈를 등록해주세요.

---

<div align="center">

**Made with ❤️ for Unmanned Store Security**

</div>
