# n8n Gemini Workflow Starter

이 프로젝트는 n8n에서 Google Gemini API를 활용한 자동화 워크플로우 예제입니다.

## 사전 준비

### n8n 설치 및 실행

1. **n8n 글로벌 설치**
   ```bash
   npm install n8n -g
   ```

2. **n8n 서버 실행**
   ```bash
   n8n
   ```

3. **웹 브라우저에서 접속**
   - http://localhost:5678

### API 키 준비

- Google AI Studio에서 Gemini API 키 발급: https://aistudio.google.com/app/apikey

## 파일 설명

- `n8n-gemini-workflow.json`: n8n에 import할 수 있는 워크플로우 JSON 파일
- `http_node_structure_for_inferring.png`: n8n HTTP Request 노드 구조 참고 이미지
- `second_http_node_error_occurred.png`: 개발 중 발생한 오류 스크린샷

## 사용 방법

1. Google AI Studio에서 Gemini API 키 발급: https://aistudio.google.com/app/apikey
2. `n8n-gemini-workflow.json` 파일에서 `YOUR_GEMINI_API_KEY_HERE`를 실제 API 키로 교체
3. n8n에서 워크플로우 import
4. Manual Trigger로 워크플로우 실행

## 워크플로우 구조

```
워크플로우 시작 → Gemini 1 (주제 생성) → Gemini 2 (이야기 작성) → 결과 표시
```

- **Gemini 1**: 판타지 이야기 주제 제안
- **Gemini 2**: 첫 번째 Gemini의 주제로 200자 이내 이야기 작성

## 주요 기능

- Manual Trigger로 워크플로우 시작
- Google Gemini 2.0 Flash 모델 사용
- 동적 JSON Body 생성으로 노드 간 데이터 전달
- 에러 핸들링 및 결과 표시

## 개발 노트

이 워크플로우는 n8n에서 공식 Gemini 노드가 제공되지 않아 HTTP Request 노드를 사용하여 구현했습니다.