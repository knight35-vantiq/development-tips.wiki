</p><hr><h1>📹 Vantiq Webcam → Video Source 연동 가이드</h1><h2>1. 개요</h2><p>이 문서는 로컬 웹캠 또는 RTSP 카메라를 <strong>Vantiq Video Source</strong>에 연결하고,<br>이미지 캡처 및 GenAI 연동까지 수행하는 전체 흐름을 설명한다.</p><h3>핵심 아키텍처</h3><pre><code>Webcam → FFmpeg → RTSP Server (MediaMTX) → Vantiq Video Source → Procedure → Image 저장 → GenAI 처리
</code></pre><hr><h2>2. 사전 준비</h2><h3>2.1 Vantiq 프로젝트 다운로드</h3><ul><li><p>Edge 환경용<br><a href="https://dev.vantiq.com/downloads/videoAssistantServiceEdge.zip">https://dev.vantiq.com/downloads/videoAssistantServiceEdge.zip</a></p></li><li><p>Non-Edge 환경용<br><a href="https://dev.vantiq.com/downloads/videoAssistantService.zip">https://dev.vantiq.com/downloads/videoAssistantService.zip</a></p></li></ul><h3>2.2 프로젝트 Import</h3><p>다음 중 하나에 Import</p><ul><li><p>dev.vantiq.com의 <strong>Root Sandbox</strong></p></li><li><p>또는 <strong>Edge Server</strong></p></li></ul><hr><h2>3. 필수 구성 요소 ⚠️ (중요)</h2><h3>3.1 Video Source Assistant Service Connector 설정</h3><blockquote><p>⚠️ <strong>이 단계가 없으면 Video Source는 동작하지 않음</strong></p></blockquote><ul><li><p>Org 또는 Namespace 내에서 반드시 설정 필요</p></li><li><p>설정 위치:</p><ul><li><p>Admin Guide</p></li><li><p>Edge Guide 참고</p></li></ul></li></ul><hr><h2>4. 로컬 Webcam → RTSP 스트림 구성</h2><h3>4.1 FFmpeg 설치</h3><pre><code class="language-bash">brew install ffmpeg
</code></pre><p>Homebrew가 없는 경우:</p><pre><code class="language-bash">/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
</code></pre><hr><h3>4.2 MediaMTX 다운로드</h3><ul><li><p><a href="https://github.com/bluenviron/mediamtx/releases">https://github.com/bluenviron/mediamtx/releases</a></p></li><li><p>Mac M 시리즈: <code inline="">darwin_arm64</code> 사용</p></li></ul><hr><h3>4.3 RTSP 서버 실행</h3><pre><code class="language-bash">./mediamtx
</code></pre><hr><h3>4.4 Webcam → RTSP 송출</h3><pre><code class="language-bash">ffmpeg -f avfoundation -framerate 30 -video_size 640x480 -i "0" \
-c:v libx264 -preset veryfast -tune zerolatency -pix_fmt yuv420p \
-f rtsp rtsp://localhost:8554/webcam
</code></pre><hr><h2>5. Vantiq 연결 방식</h2><h3>5.1 Edge 환경</h3><pre><code class="language-text">rtsp://localhost:8554/webcam
</code></pre><p>→ 바로 사용 가능</p><hr><h3>5.2 Cloud (dev.vantiq.com) 환경</h3><p>로컬 RTSP를 외부에 노출 필요</p><h4>방법 1: Router Port Forwarding</h4><h4>방법 2: 터널링 (추천)</h4><p>예: LocalXpose</p><pre><code class="language-text">rtsp://eu.loclx.io:8554/webcam
</code></pre><hr><h2>6. Vantiq Video Source 설정</h2><ul><li><p>Source Type: Video</p></li><li><p>URL: 위 RTSP 주소 입력</p></li></ul><hr><h2>7. 이미지 캡처 Procedure</h2><pre><code class="language-javascript">package com.vantiq

stateless PROCEDURE WebCamHandler.getImage()

var imageRef = "system.documents/myImage"

var fetchedImg = 
    SELECT ONE 
    FROM SOURCE com.vantiq.AdrigWebCam 
    WITH saveAs = imageRef
</code></pre><h3>동작</h3><ul><li><p>Video Source에서 프레임 캡처</p></li><li><p><code inline="">Documents</code> 폴더에 이미지 저장</p></li></ul><hr><h2>8. Dashboard 영상 표시</h2><p>RTSP는 직접 표시가 어려우므로 HTTP endpoint 사용</p><p>예:</p><pre><code>http://localhost:8889/webcam
http://adrigwebcam.eu.loclx.io:8889/webcam
</code></pre><p>→ Vantiq HTML Widget에서 사용</p><hr><h2>9. GenAI 연동 (이미지 처리)</h2><h3>9.1 LangChain 메시지 구성</h3><pre><code class="language-python">from langchain_core.messages import HumanMessage

msg = HumanMessage(
    content=[
        {"type": "text", "text": input.get("prompt")},
        {"type": "image_url", "image_url": {"url": input.get("image_url")}},
    ]
)
return [msg]
</code></pre><hr><h3>9.2 입력 Payload</h3><pre><code class="language-json">{
  "prompt": "&lt;prompt&gt;",
  "image_url": "&lt;image_url&gt;"
}
</code></pre><hr><h3>9.3 참고</h3><ul><li><p>Google Gemini: 정상 동작 확인</p></li><li><p>OpenAI: 추가 설정 필요 (현재 미동작)</p></li></ul><hr><h2>10. 활용 시나리오</h2><h3>10.1 Demo / PoC</h3><ul><li><p>실시간 영상 → 이미지 캡처</p></li><li><p>이미지 → GenAI 분석</p></li></ul><h3>10.2 Use Case</h3><ul><li><p>이상 감지</p></li><li><p>객체 인식</p></li><li><p>상황 설명 생성 (Captioning)</p></li></ul><hr><h2>11. 트러블슈팅</h2><h3>문제 1: Video Source 연결 실패</h3><p><strong>원인</strong></p><ul><li><p>Assistant Service Connector 미설정</p></li></ul><p><strong>해결</strong></p><ul><li><p>Org / Namespace 설정 확인</p></li></ul><hr><h3>문제 2: Cloud에서 RTSP 접속 불가</h3><p><strong>원인</strong></p><ul><li><p>localhost 접근 불가</p></li></ul><p><strong>해결</strong></p><ul><li><p>터널링 또는 포트포워딩</p></li></ul><hr><h3>문제 3: 영상은 나오는데 캡처 실패</h3><p><strong>원인</strong></p><ul><li><p>Source 이름 또는 권한 문제</p></li></ul><p><strong>해결</strong></p><ul><li><p>Source 이름 정확히 확인</p></li><li><p>권한 체크</p></li></ul><hr><h2>12. 확장 방향</h2><ul><li><p>Multi-camera ingest</p></li><li><p>Edge inference + 중앙 집계</p></li><li><p>GenAI 기반 이벤트 해석 자동화</p></li><li><p>Video → Event Stream 변환</p></li></ul><hr><h2>13. 요약</h2>
단계 | 핵심
-- | --
1 | RTSP 스트림 생성 (FFmpeg + MediaMTX)
2 | 외부 접근 가능하도록 구성
3 | Vantiq Video Source 연결
4 | Procedure로 이미지 캡처
5 | GenAI 연동