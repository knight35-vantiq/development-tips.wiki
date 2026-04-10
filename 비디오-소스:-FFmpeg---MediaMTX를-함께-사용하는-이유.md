# FFmpeg + MediaMTX를 함께 사용하는 이유

## 1. 개요

웹캠 영상을 Vantiq Video Source에 연결하기 위해 FFmpeg과 MediaMTX를 함께 사용하는 이유는 **역할 분리(Producer vs Server)** 구조를 구현하기 위함입니다.

각 구성요소는 서로 다른 책임을 가지며, 단독으로는 전체 파이프라인을 완성할 수 없습니다.

---

## 2. 구성요소 역할

### 2.1 FFmpeg (영상 생성 및 인코딩)

FFmpeg은 다음 역할을 수행합니다:

* 웹캠으로부터 영상 입력을 수집합니다.
* 영상을 H.264 등의 포맷으로 인코딩합니다.
* RTSP 프로토콜로 스트림을 송출합니다.

정리하면, FFmpeg은 **영상 데이터를 생성하고 전송하는 Producer 역할**을 수행합니다.

---

### 2.2 MediaMTX (RTSP 서버)

MediaMTX는 다음 역할을 수행합니다:

* FFmpeg이 송출한 RTSP 스트림을 수신합니다.
* 해당 스트림을 클라이언트(Vantiq 등)에 제공합니다.
* 다수 클라이언트 접속을 관리합니다.
* 스트림을 안정적으로 유지합니다.

정리하면, MediaMTX는 **스트림을 중계하고 제공하는 Server 역할**을 수행합니다.

---

## 3. 함께 사용해야 하는 이유

### 3.1 FFmpeg은 RTSP 서버 기능이 없습니다

FFmpeg은 스트림을 생성하고 전송할 수 있지만, 다음 기능이 없습니다:

* 클라이언트 접속 관리
* 스트림 유지 및 재연결 처리
* 다중 소비자 처리

따라서 FFmpeg 단독으로는 안정적인 RTSP endpoint를 구성할 수 없습니다.

---

### 3.2 MediaMTX는 영상 입력 기능이 없습니다

MediaMTX는 RTSP 서버 역할만 수행하며:

* 웹캠을 직접 읽을 수 없습니다.
* 영상 생성 기능이 없습니다.

따라서 영상 소스를 생성하기 위해 FFmpeg과 같은 도구가 필요합니다.

---

### 3.3 Producer–Server 구조 필요

영상 스트리밍 시스템은 일반적으로 다음 구조를 따릅니다:

* Producer: 영상 생성 및 인코딩 (FFmpeg)
* Server: 스트림 관리 및 배포 (MediaMTX)
* Consumer: 스트림 사용 (Vantiq 등)

이 구조를 통해 안정성과 확장성을 확보할 수 있습니다.

---

## 4. 전체 데이터 흐름

Webcam
→ FFmpeg (영상 캡처 및 인코딩)
→ MediaMTX (RTSP 서버)
→ Vantiq Video Source (클라이언트)

---

## 5. Vantiq 관점에서의 의미

Vantiq Video Source는 RTSP 스트림을 소비하는 클라이언트입니다.

따라서 다음 조건이 필요합니다:

* 접근 가능한 RTSP endpoint가 존재해야 합니다.
* 해당 endpoint는 안정적으로 스트림을 제공해야 합니다.

MediaMTX는 이 조건을 만족시키는 RTSP 서버 역할을 수행합니다.

---

## 6. 대안 구조

### 6.1 IP Camera 사용

* 대부분 RTSP 서버 기능이 내장되어 있습니다.
* MediaMTX 없이 직접 Vantiq 연결이 가능합니다.

---

### 6.2 OBS + RTSP Plugin

* OBS에서 영상 생성 및 스트리밍을 동시에 수행할 수 있습니다.
* 일부 경우 FFmpeg + MediaMTX를 대체할 수 있습니다.

---

### 6.3 GStreamer 기반 구성

* 더 높은 유연성을 제공하지만 설정이 복잡합니다.
* 고급 스트리밍 환경에서 사용됩니다.

---

## 7. 결론

* FFmpeg은 영상을 생성하고 전송하는 역할을 수행합니다.
* MediaMTX는 해당 영상을 받아 안정적으로 제공하는 역할을 수행합니다.

두 구성요소를 함께 사용함으로써 웹캠 → RTSP 서버 → Vantiq Video Source로 이어지는 전체 스트리밍 파이프라인을 완성할 수 있습니다.
