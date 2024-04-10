### 1. Azure AI를 이용한 한국어 발음 점수 매기기

**URL: /api/readstring/pronounce_assessement**

**METHOD: POST**

오디오는 HTTP POST 요청 본문에서 전송된다. 이 테이블의 형식 중 하나여야 한다.

(*이 부분은 현재 내부 코드에서 처리하므로 차주 수정 예정)

|형식|Codec|비트 전송률|샘플 속도|
|---|---|---|---|
|WAV|PCM|256kbps|16kHz-mono|
|OGG|OPUS|비트 전송률|16kHz-mono|

```
Response:
code:200
Content:
{
 "pronounce_assessement" : true 
 "data": [
   {
    "id": 1,
    "word": "안녕하세요",
    "accuracy score": "99.0",
  },
  {
    "id": 2,
    "word": "좋은",
    "accuracy score": "80.0",
  },
  {
    "id": 1,
    "word": "저녁입니다",
    "accuracy score": "94.0",
  }
...
}

Error Response:
Code:500
{ pronounce_assessement : false }
```