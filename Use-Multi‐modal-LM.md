# Multi-modal Language Model (MLM) 사용 가이드

본 문서는 텍스트를 넘어 이미지, 동영상 등 다양한 형태의 데이터를 동시에 처리할 수 있는 Multi-modal Language Model (MLM)의 개념과 실제 구현 방법을 설명합니다.

## 1. Multi-modal LM 소개

Multi-modal Language Model (MLM)은 전통적인 텍스트 전용 모델의 한계를 넘어, 시각적 정보(이미지, 비디오)와 언어 정보를 통합적으로 이해하고 생성하는 모델입니다.

* 주요 특징: 시각적 맥락 파악, 이미지 내 텍스트 추출(OCR), 영상 흐름 분석 및 요약 등.
* 활용 사례: 제품 사진을 보고 상세 페이지 설명 자동 생성, 보안 영상의 이상 징후 포착, 차트 및 도식 분석 등.


## 2. 사용 방법

Multi-modal 모델을 사용하기 위해서는 입력 데이터(Prompt) 구성 시 텍스트와 미디어 파일(URI)을 적절한 구조로 결합해야 합니다.

### 2.1 GenAI Flow 설정
입력 데이터는 보통 분석용 Prompt와 미디어 파일의 Public URI(또는 Base64 인코딩 데이터)로 구성됩니다. LangChain과 같은 프레임워크를 사용하면 이를 표준화된 메시지 객체로 변환할 수 있습니다. CodeBlock에 다음에 소개하는 코드를 삽입하고, LLM에는 적절한 multi-modal LM을 설정하면 됩니다.

<img width="534" height="647" alt="스크린샷 2026-04-03 오후 2 50 24" src="https://github.com/user-attachments/assets/fa05e82f-5df9-4c1c-819d-08d613906548" />

### 2.2 코드 구현 (Python)
아래는 `langchain_core`를 활용하여 사용자 입력값으로부터 Multi-modal 메시지를 구성하는 GenAI Flow의 Codeblock에 추가하는 예시 코드입니다.

```python
from langchain_core.messages import HumanMessage
    """
    입력 데이터로부터 Multi-modal 메시지를 생성합니다.
    :param input_data: dict (prompt, image_url 포함)
    :return: list [HumanMessage]
    """
    
    # 메시지 컨텐츠 구성: 텍스트와 이미지 URL을 리스트 형태로 전달
    msg = HumanMessage(
        content=[
            {"type": "text", "text": input.get("prompt")},
            {
                "type": "image_url", 
                "image_url": {"url": input.get("image_url")}
            },
        ]
    )
    
    return [msg]
```

### 2.3. LLM 호출

구성된 메시지는 Multi-modal을 지원하는 최신 모델에 전달되어 처리됩니다. 

* 추천 모델: Gemini 3.1 (Google)
    * Gemini 3.1는 고해상도 이미지 분석뿐만 아니라 긴 분량의 동영상 시퀀스를 정밀하게 이해하는 데 최적화되어 있습니다.
* 작동 원리:
    1.  Input: 위에서 생성된 `HumanMessage` 객체를 모델에 전달.
    2.  Processing: 모델이 이미지/비디오 특징점(Feature)과 텍스트 토큰을 결합하여 분석.
    3.  Output: 시각적 정보를 바탕으로 한 텍스트 답변 생성.

## 3. 동영상 처리 (예: Google Gemini)

현재 2026년 기준으로 Gemini 3.1 (등 최신 계열) 모델은 비디오 형식을 네이티브하게 지원합니다.

다만, API 호출 시 `image_url` 처럼 단순히 외부 웹 URL(예: `https://.../video.mp4`)을 입력하는 방식보다는, 보안과 처리 효율을 위해 Google Cloud Storage(GCS) URI를 사용하거나 File API를 통해 먼저 업로드한 후 해당 리소스를 참조하는 방식을 권장하고 있습니다.


### 3.1. 비디오 입력 방식 (중요)
일반적인 퍼블릭 HTTP URL을 `content` 내에 직접 넣는 방식은 라이브러리나 환경에 따라 제한될 수 있습니다. Gemini API에서 비디오를 처리하는 표준 방식은 다음과 같습니다.

* Google Cloud Storage 사용: `gs://my-bucket/video.mp4` 형태의 URI를 전달합니다. 대용량 비디오 처리에 가장 안정적입니다.
* Gemini File API 사용: 비디오 파일을 먼저 업로드하고 생성된 `file_uri`를 메시지에 포함합니다.
* 직접 인코딩 (Base64): 아주 짧은 클립의 경우 가능하지만, 비디오는 용량 문제로 권장되지 않습니다.

### 3.2. 코드 예시 수정 (LangChain 기준)
비디오를 포함할 경우, `type`을 `video_url`로 명시하거나(프레임워크 업데이트 버전에 따라), 파일의 MIME 타입을 지정하여 전달해야 합니다.

```python
from langchain_core.messages import HumanMessage

# 비디오 처리를 위한 메시지 구성 예시
msg = HumanMessage(
    content=[
        {"type": "text", "text": input.get("prompt")},
        {
            "type": "media", # 또는 모델 인터페이스에 따라 "image_url" 구조 내 mimetype 지정
            "file_uri": input.get("video_uri"), # gs:// 형식 또는 File API URI
            "mime_type": "video/mp4"
        },
    ]
)
```

### 3.3. Gemini 3.1의 비디오 처리 능력
* 최대 길이: 약 45분~1시간 내외의 영상을 한 번에 컨텍스트로 수용할 수 있습니다.
* 분석 방식: 영상 내의 시각적 흐름뿐만 아니라 오디오 트랙까지 동시에 분석하여 답변을 생성합니다.
* 토큰 소모: 비디오는 프레임당 일정량의 토큰을 소모하므로, 긴 영상의 경우 `Gemini 3.1 Pro`와 같이 거대 컨텍스트 창(1M~2M 토큰)을 가진 모델을 선택하는 것이 유리합니다.

