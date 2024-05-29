# API 명세서 (#으로 각주를 표기)
```
GET
/texts/{content_idx}
\#content_idx는 1~20의 integer
 -Response
"string"
```

```
GET
/{roleplay}/goals
\#roleplay 는 situation1과 situation2 2가지 밖에 없음
 -Response
[
  "string",
  "string",
  "string"
]
```
* 위 두 개의 GET 요청은 사용할 필요가 없도록 client쪽에 미리 데이터를 제공함*
-----------------------------------------------------------------------------------------------

```
goals 데이터
roleplay_to_goal_map = {
        "situation1": ["아픈곳 말하기",
                      "이름과 생년월일 말하기",
                      "진료예약 확인하기"],
        "situation2": ["밥을 잘 먹고있는지 말하기",
                       "나의 알레르기에 대해 말하기",
                       "내가 지금 먹고있는 약이 있는지 말하기"]
        }

```
-----------------------------------------------------------------------------------------------
```
POST
/lev1_assessment
 -Request body:
    (multipart/form-data):
	string($binary) audio_file
	integer content_idx
	#lev1은 1~10의 integer를 사용
 -Response:
{
  "status": "ok",
  "total_score": {
    "pron_score": 100,
    "accuracy_score": 100,
    "completeness_score": 100,
    "fluency_score": 100
  },
  "words_score": {
    "0": [
      "text1",
      100,
      "None"
    ],
    "1": [
      "text2",
      100,
      "None"
    ],
   ... ,
    "n": [
      "text n-1",
      100,
      "None"
    ]
  }
}
```
\#words_score는 단어 별 텍스트, 점수, (만약 발음에 문제가 있다면) 발음 에러 타입을 반환한다.

\#발음 에러 타입은 타 문서에 있다.

\#음성 처리에 실패하는경우 Custom Error Code 420을 일으킨다

-----------------------------------------------------------------------------------------------
```
POST
/lev2_assessment
 -Request body:
    (multipart/form-data):
	string($binary) audio_file
	integer content_idx
	integer language_idx
	\#lev1은 11~20의 integer를 사용
	\#language_idx 0은 한국어, 1은 베트남어 평가를 지원한다
 -Response:
{
  "status": "ok",
  "total_score": {
    "pron_score": 100,
    "accuracy_score": 100,
    "completeness_score": 100,
    "fluency_score": 100
  },
  "words_score": {
    "0": [
      "text1",
      100,
      "None"
    ],
    "1": [
      "text2",
      100,
      "None"
    ],
   ... ,
    "n": [
      "text n-1",
      100,
      "None"
    ]
  },
  "stt_result": "string",
  "contents_feedback": "string"
}
```

\# 음성 처리에 실패하는경우 Custom Error Code 420을 일으킨다

-----------------------------------------------------------------------------------------------
```
POST
/chat/{roleplay}
\#roleplay 는 situation1과 situation2 2가지 밖에 없음
 -Request body:
    (multipart/form-data):
	string($binary) audio_file
	string history_msg

\#history_msg는 슬래시(/)로 대화를 구분한 하나의 string입니다.

\#예시) "안녕하세요/안녕하세요. 어디가 아파서 오셨나요?,/목이 아프고 감기 기운이 있는 것 같아요./알겠습니다. 성함과 생년월일을 알려주시겠어요?"

\#AI roleplay의 대화는 항상 이용자의 인사로 시작하게 되어있습니다.

\#첫 인사 시 history_msg는 빈 string ("")을 보내주시면 됩니다.

 -Response:
{
  "status": "ok",
  "total_score": {
    "pron_score": 100,
    "accuracy_score": 100,
    "completeness_score": 100,
    "fluency_score": 100
  },
  "words_score": {
    "0": [
      "text1",
      100,
      "None"
    ],
    "1": [
      "text2",
      100,
      "None"
    ],
   ... ,
    "n": [
      "text n-1",
      100,
      "None"
    ]
  },
  "stt_result": "string",
  "ai_response": "string"
}
```

\#음성 처리에 실패하는경우 Custom Error Code 420을 일으킨다

-----------------------------------------------------------------------------------------------
```
POST
/text_to_speech
\#위 요청으로부터 ai_response 의 "string"부분을 response_txt에 놓고 바로 다시 request 걸어주시면 됩니다.
 -Request body:
	string response_txt

 -Response:
{
  "status": "ok",
  BINARY AUDIO FILE
}
```
-----------------------------------------------------------------------------------------------
```
POST
/{roleplay}/check_goals
 -Request body:
	messages: Messages (string을 이용한 특수 구조체, 형식은 밑에 설명)

\#/chat/{roleplay} post로부터 받는 데이터를 캐싱하고, request body에 실어주셔야 합니다.

\# EX) { "messages": [ ] } 안에 {"role":"-", "content":"string"} 이 여러개 들어있는 형태입니다.

\#이 request object는 제가 임의로 설정한 langchain용 구조체라고 생각하시면 됩니다.

{
  "messages": [
{"role":"user", "content":"안녕하세요?"},
{"role": "assistant","content": "안녕하세요. 어디가 아파서 오셨나요?"},
{"role":"user", "content":"목이 아프고 감기 기운이 있는 것 같아요."},
{"role": "assistant","content": "알겠습니다. 성함과 생년월일을 알려주시겠어요?"},
{"role":"user", "content":"응우옌입니다. 천구백구십구년 오월 팔일입니다."},
{"role": "assistant","content": "확인했습니다, 응우옌 님. 혹시 전화로 진료 예약을 하셨나요?"},
{"role":"user", "content":"아니요 안했어요."},
{"role": "assistant","content": "알겠습니다. 잠시만 기다려주세요. 접수 완료되었으니 앉아서 기다려 주시면 됩니다. [END]"}
]
}

-Response
{
  "goal_list": [
    {
      "goal": "아픈곳 말하기",
      "goal_number": 0,
      "accomplished": true
    },
    {
      "goal": "이름과 생년월일 말하기",
      "goal_number": 1,
      "accomplished": false
    },
    {
      "goal": "진료예약 확인하기",
      "goal_number": 2,
      "accomplished": false
    }
  ]
}
```