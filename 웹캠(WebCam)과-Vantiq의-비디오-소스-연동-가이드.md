# Vantiq Webcam → Video Source 연동 가이드

## 1. 개요

이 문서는 로컬 웹캠 또는 RTSP 카메라를 Vantiq Video Source에 연결하고, 이미지 캡처 및 GenAI 연동까지 수행하는 전체 흐름을 설명합니다.

핵심 흐름:
Webcam → FFmpeg → RTSP Server(MediaMTX) → Vantiq Video Source → Procedure → Image 저장 → GenAI 처리

---

## 2. 사전 준비 및 필수 구성 요소

### 2.1 Vantiq 프로젝트 다운로드

* Edge 환경용
  [https://dev.vantiq.com/downloads/videoAssistantServiceEdge.zip](https://dev.vantiq.com/downloads/videoAssistantServiceEdge.zip)

* Non-Edge 환경용
  [https://dev.vantiq.com/downloads/videoAssistantService.zip](https://dev.vantiq.com/downloads/videoAssistantService.zip)

---

### 2.2 프로젝트 Import

다음 중 하나에 Import합니다:

* dev.vantiq.com의 Root Sandbox
* Edge Server

---

### 2.3 Video Source Assistant Service Connector 설정 (필수)

이 단계가 없으면 Video Source는 동작하지 않습니다.

* Org 또는 Namespace 내에서 반드시 설정이 필요합니다.
* Video Source는 해당 Connector를 통해 Assistant Service와 연결됩니다.
* Admin Guide 또는 Edge Guide를 참고합니다.

---

## 3. 로컬 Webcam → RTSP 스트림 구성

### 3.1 FFmpeg 설치

brew install ffmpeg

Homebrew가 없는 경우:
/bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"

---

### 3.2 MediaMTX 다운로드

[https://github.com/bluenviron/mediamtx/releases](https://github.com/bluenviron/mediamtx/releases)

* Mac M 시리즈의 경우 darwin_arm64 버전을 사용합니다.

---

### 3.3 RTSP 서버 실행

./mediamtx

---

### 3.4 Webcam → RTSP 송출

ffmpeg -f avfoundation -framerate 30 -video_size 640x480 -i "0" 
-c:v libx264 -preset veryfast -tune zerolatency -pix_fmt yuv420p 
-f rtsp rtsp://localhost:8554/webcam

---

참조: [MMFPEG과 MediaRTX를 함께 사용하는 이유](https://github.com/knight35-vantiq/development-tips/wiki/%EB%B9%84%EB%94%94%EC%98%A4-%EC%86%8C%EC%8A%A4:-FFmpeg---MediaMTX%EB%A5%BC-%ED%95%A8%EA%BB%98-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)

## 4. Vantiq 연결 방식

### 4.1 Edge 환경

rtsp://localhost:8554/webcam
→ 그대로 사용 가능합니다.

---

### 4.2 Cloud (dev.vantiq.com) 환경

로컬 RTSP를 외부에서 접근 가능하도록 구성해야 합니다.

방법:

* Router Port Forwarding을 사용합니다.
* 터널링 솔루션 사용을 권장합니다.

예:
rtsp://eu.loclx.io:8554/webcam

---

## 5. Vantiq Video Source 설정

* Source Type: Video로 설정합니다.
* URL에 RTSP 주소를 입력합니다.

<img width="2076" height="456" alt="image" src="https://github.com/user-attachments/assets/1fe2b97c-2e24-417f-9f8a-6f0f462753a6" />

---

## 6. 이미지 캡처 Procedure

### 6.1 Vantiq Procedure 코드

```javascript id="qckrmq"
package com.vantiq

stateless PROCEDURE WebCamHandler.getImage()

var imageRef = "system.documents/myImage"

var fetchedImg = 
    SELECT ONE 
    FROM SOURCE com.vantiq.AdrigWebCam 
    WITH saveAs = imageRef
```

### 6.2 동작 설명

* Video Source에서 현재 프레임을 캡처합니다.
* 결과 이미지를 Documents 영역에 저장합니다.
* 이후 GenAI 또는 다른 서비스에서 활용 가능합니다.

---

## 7. Dashboard 영상 표시

RTSP는 직접 표시하기 어려우므로 HTTP endpoint를 사용합니다.

예:
[http://localhost:8889/webcam](http://localhost:8889/webcam)
[http://adrigwebcam.eu.loclx.io:8889/webcam](http://adrigwebcam.eu.loclx.io:8889/webcam)

→ Vantiq HTML Widget에서 표시 가능합니다.

---

## 8. GenAI 연동 (이미지 처리)

### 8.1 LangChain 코드 예제

```python id="uyfrcf"
from langchain_core.messages import HumanMessage

msg = HumanMessage(
    content=[
        {"type": "text", "text": input.get("prompt")},
        {"type": "image_url", "image_url": {"url": input.get("image_url")}},
    ]
)
return [msg]
```

---

### 8.2 입력 Payload

```json id="y14s1k"
{
  "prompt": "<prompt>",
  "image_url": "<image_url>"
}
```

<img width="582" height="802" alt="image" src="https://github.com/user-attachments/assets/3d4815f1-6dcb-4e4c-900d-f9f153d708ad" />


---

### 8.3 참고 사항

* Google Gemini는 정상 동작이 확인되었습니다.
* OpenAI는 추가 설정이 필요하며 현재는 정상 동작하지 않습니다.

---

## 9. 활용 시나리오

### 9.1 Demo / PoC

* 실시간 영상을 캡처하여 이미지를 생성합니다.
* 생성된 이미지를 GenAI로 분석합니다.

### 9.2 Use Case

* 이상 감지를 수행합니다.
* 객체 인식을 수행합니다.
* 상황 설명 생성(Captioning)에 활용합니다.

---

## 10. 트러블슈팅

### 문제 1: Video Source 연결 실패

원인:

* Assistant Service Connector가 설정되지 않았습니다.

해결:

* Org / Namespace 설정을 확인합니다.

---

### 문제 2: Cloud에서 RTSP 접속 불가

원인:

* localhost는 외부에서 접근할 수 없습니다.

해결:

* 터널링 또는 포트포워딩을 설정합니다.

---

### 문제 3: 영상은 나오지만 캡처 실패

원인:

* Source 이름 또는 권한 문제가 있습니다.

해결:

* Source 이름을 확인합니다.
* 권한 설정을 확인합니다.

---

## 11. 확장 방향

* Multi-camera ingest를 구성합니다.
* Edge inference와 중앙 집계를 결합합니다.
* GenAI 기반 이벤트 해석 자동화를 구현합니다.
* Video를 Event Stream으로 변환합니다.

---

## 12. 요약

1. RTSP 스트림을 생성합니다 (FFmpeg + MediaMTX).
2. 외부 접근이 가능하도록 구성합니다.
3. Vantiq Video Source를 연결합니다.
4. Procedure로 이미지를 캡처합니다.
5. GenAI와 연동합니다.

---

이 문서는 PoC 및 데모 환경에서 바로 재현 가능한 수준으로 작성되었으며, 필요 시 아키텍처 설계 문서로 확장 가능합니다.
