# Matter Tunnel AI Dashboard

> Matter 기기의 블록체인 거래 기록을 자연어로 조회하는 데스크톱 대시보드

🏆 LG전자 IC-PBL 산학 프로젝트 최우수상 · 4인 팀 · 2024.09 ~ 2024.12

## 문제

- 블록체인에 쌓인 기기 거래 기록은 조회 방법을 아는 사람만 확인할 수 있음
- "Get three transactions from [공개키]"처럼 문장으로 물으면 결과를 보여주는 것이 목표
- 이 도메인의 학습 데이터가 없어 직접 만들어야 했음

## 구동 화면

<img width="3360" height="1850" alt="image" src="https://github.com/user-attachments/assets/f40bea98-ca37-475e-aa37-81f8d0e7a45d" />

🎥 [팀 시연 영상](https://youtu.be/oe0lZCAcnCs)


## 처리 흐름

```mermaid
flowchart LR
    subgraph 학습
        A[질의·코드 쌍 생성] --> B[문장 증강] --> C[T5-small 학습]
    end
    subgraph 조회
        D[채팅창 질문] --> E[FastAPI + T5] --> F[필터 코드 생성] --> G[거래 데이터 필터링] --> H[대시보드 표시]
    end
    C --> E
```

## 내 담당 (정서윤)

- 학습 데이터 생성과 증강
- T5-small 모델 학습·파인튜닝과 추론 코드
- 자연어 질문을 거래 필터로 바꾸는 FastAPI 서버
- 대시보드 채팅창과 API 연동

## 자연어를 필터 코드로

모델은 질문을 `TransactionFilter` 메서드 체인으로 바꿉니다. 아래는 학습 데이터의 예시입니다.

```text
입력: Get most recent transaction by [pk]
출력: txn.by_pk(-1).by_src_pk('[pk]').by_func_name(-1).by_order(1).get_result(1)[0]
```

송신·수신 공개키, 함수 이름, 시간 조건, 정렬 순서, 개수를 조합할 수 있습니다.

## 학습 데이터

| 데이터 | 개수 | 내용 |
| --- | --- | --- |
| `core_dataset.json` | 10,000쌍 | 규칙 기반 생성기로 만든 질의·코드 쌍 |
| `augmentation_template_dataset.json` | 1,500쌍 | 최근 순서 표현 등을 보강한 증강용 원본 |
| `augmented_dataset.json` | 3,094쌍 | BERT 문맥 치환과 단어 순서 교환으로 늘린 데이터 (현재 학습 코드에서 사용) |

증강할 때 공개키, 시각, 함수 이름은 바뀌지 않도록 보존했습니다.

추가 파인튜닝도 시도했지만 생성 코드의 품질이 떨어져, 처음 학습한 모델을 사용했습니다.

## 기술 스택

- AI: Python, PyTorch, Transformers (T5-small), nlpaug
- 서버: FastAPI, Uvicorn
- 화면: Electron, React, MUI, D3

## 실행 방법

1. [모델 체크포인트](https://drive.google.com/file/d/1nOoDVvYlb8ZzcUZbZO14z0UE2z38AF9t/view)를 받아 `ai/models/best_model/model_checkpoint.pt`에 둡니다.
2. AI 서버를 실행합니다. (Python 3.11, 포트 8000)

```bash
pip install -r requirements.txt
cd ai/src
python FastAPI.py
```

3. 다른 터미널에서 대시보드를 실행합니다.

```bash
cd frontend
npm install
npm start
```

거래 데이터는 별도의 Matter Tunnel 서버(`localhost:8080`)에서 가져옵니다.

## 팀 소개

| 김동욱 | 박기람 | 정서윤 | 신지수 |
| :---: | :---: | :---: | :---: |
| [dongwook1214](https://github.com/dongwook1214) | [7lram](https://github.com/7lram) | [yoooonnn](https://github.com/yoooonnn) | [jisusin](https://github.com/jisusin) |
