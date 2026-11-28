---
title: Motion SVG
emoji: ✨
colorFrom: purple
colorTo: pink
sdk: gradio
sdk_version: 6.11.0
python_version: "3.11"
app_file: app.py
---

# Motion SVG

한국어와 영어로 만들고 싶은 움직임을 설명하면 다운로드할 수 있는 SVG 애니메이션을 생성합니다. 생성한 결과의 속도, 반복 횟수, 대표 색상을 편집하고 바로 재생할 수 있습니다. 대표 색상 편집은 SVG 안에서 가장 많이 쓰인 6자리 HEX 색상 한 가지를 바꿉니다.

기존 SVG 파일도 올릴 수 있습니다. 이 경우 모델이 프롬프트에 어울리는 동작과 길이를 선택하고, 앱이 전체 그림에 해당 효과를 추가합니다. 지원하는 동작은 튀기, 떠다니기, 회전, 흔들기, 맥박, 페이드입니다. 파일은 UTF-8 SVG여야 하며 최대 크기는 100 KB입니다. 도형과 패스, 그룹, 기본 텍스트, 그라디언트, 클리핑과 SMIL을 지원합니다. CSS, 외부 리소스, 스크립트가 포함된 SVG는 입력 시 거부합니다.

## 로컬 실행

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

터미널에 표시된 로컬 주소를 엽니다. **샘플 보기**에서는 `HF_TOKEN` 없이도 재생, 편집, 다운로드를 이용할 수 있습니다. AI 생성에 필요한 `HF_TOKEN`은 서버 환경변수에 등록한 뒤 앱을 실행합니다. 토큰에는 **Make calls to Inference Providers** 권한이 필요합니다. [Hugging Face 토큰 설정](https://huggingface.co/settings/tokens)

기본 모델은 `Qwen/Qwen3-Coder-30B-A3B-Instruct`입니다. `HF_MODEL` 환경변수에 다른 [Inference Providers 모델](https://router.huggingface.co/v1/models)을 지정해 비교할 수 있습니다. AI 생성 시 프롬프트가 Inference Providers로 전송됩니다. 업로드한 SVG 파일은 서버에서 처리합니다.

## Google Colab

Colab Secrets에 `HF_TOKEN`을 추가하고 노트북 액세스를 허용합니다. GitHub에 코드가 올라간 뒤 첫 번째 셀을 실행합니다.

```python
!git clone https://github.com/DoyeonKim9/motion-svg-vector.git
%cd motion-svg-vector
%pip install -q -r requirements.txt
```

다음 셀에서 앱을 엽니다. `share=True`로 생성한 URL은 해당 Colab 런타임이 실행되는 동안 사용할 수 있습니다.

```python
import os
from google.colab import userdata
from app import launch

os.environ["HF_TOKEN"] = userdata.get("HF_TOKEN")
launch(share=True)
```

## Hugging Face Spaces

팀 Organization에 Gradio Space를 만든 후 이 저장소의 파일을 Space에 올립니다. Space의 **Settings → Variables and secrets**에서 `HF_TOKEN`을 Secret으로 추가합니다. 모델을 바꾸려면 `HF_MODEL`을 Variable로 추가합니다. [Gradio Spaces 문서](https://huggingface.co/docs/hub/spaces-sdks-gradio)

## 코드

- `app.py` · Gradio UI와 SVG 미리보기, 다운로드
- `generator.py` · Hugging Face 프롬프트와 호출
- `validator.py` · SVG 구문과 지원 요소 검증
- `motion.py` · 기존 SVG에 애니메이션 추가, 속도·반복·색상 편집
