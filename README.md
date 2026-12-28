# Orcaton Studio

(0.7.x까지의 이름은 Orcaton Contour / Called Orcaton Contour up to 0.7.x)

[한국어](#한국어) · [English](#english)

> **연구·교육용입니다. 진단이나 치료 계획에 사용할 수 없습니다.**
> **For research and education only. Not for diagnosis or treatment planning.**

---

## 한국어

CT를 비롯한 의료 영상(MR·PET·X선·초음파, 병리 슬라이드, 수술 영상)에 윤곽을 그리고 고치는 데스크톱 프로그램입니다(Windows, macOS). 영상은 컴퓨터 밖으로 나가지 않습니다.

### 할 수 있는 것

- **시점마다 따로 열기(0.8.18)**: 한 시리즈에 여러 시점(조영 MR, 4D CT), 에코, b값이 든 영상을 하나씩 골라 엽니다. 조영 MR은 뒤 시점에서 첫 시점을 뺀 차감 영상도 고를 수 있습니다(움직임 보정은 하지 않습니다). 0.8.17까지는 이런 시리즈가 슬라이스마다 섞인 채 열릴 수 있었으니, 그때 그린 윤곽은 다시 확인하세요. 실제 4D CT·확산·다중 에코 영상으로는 아직 확인하지 못했습니다.
- **개인·Pro 버전(0.8.12)**: 명령줄 도구(Claude Code 등) 연결은 Pro 기능입니다. 무료 체험에는 모두 들어 있고, 지금까지 받은 사용 기간은 Pro로 유지됩니다. 그 밖의 기능은 개인 버전에서도 같습니다.
- **장기 용적 스킬 5개(0.8.10)**: 어시스턴트 탭의 태스크에 간 전체 용적, 좌우 신장 용적, 폐엽별 부피표, 남성 골반 CT 위험 장기 검수(방광·전립선·대퇴골), 비장 용적(시험판)이 들어갔습니다. 모델이 자동 윤곽, QA, QA가 제안한 보정, 보고서까지 하고, 스캔 끝에서 잘린 장기는 장기 전체가 아니라고 적습니다. 공개 CT 3건(TotalSegmentator, CC BY 4.0)에서 Qwen4로 3번씩 확인했습니다: 간 Dice 0.97, 신장 0.92~0.95, 폐엽 0.94~0.98. 커진 비장은 4분의 1가량 모자랄 수 있습니다. [시연 영상](https://youtu.be/cs-T2WEXTXM)
- **폐 결절 윤곽 개선(0.8.9)**: 클릭 한 번으로 잡는 폐 결절 윤곽이 흉벽·종격동에 붙은 결절에서 폐 경계로 잘리고, 혈관은 결절 굵기에 맞춰 따라가지 않으며, 3~6 mm 결절도 잡습니다. 공개 데이터(LUNA16, LIDC 판독의 윤곽)의 절반으로 맞추고 나머지 551개 결절로 확인했습니다: 번짐 없이 잡힘 66%→90%, 장축 오차 중앙값 1.5→0.9 mm(판독의끼리 0.85 mm). 20 mm 이상은 아직 3 mm 정도 차이 납니다.
- **판독 업데이트(0.8.8)**: 판독 탭에서 영상의 병변을 누르면 번호가 남고, 병변의 윤곽과 축상면 장축 × 단축을 재서 선과 숫자로 그리며, 자동 윤곽이 있으면 위치 이름(예: 우상엽)이 붙습니다. 측정한 병변은 소견과 결론, 병변 그림이 든 PDF 보고서에 들어갑니다. 환자 폴더 여러 개를 이어서 볼 수 있고, 판독문 모델이 쓴 글 파일을 측정값과 합칠 수 있습니다(앱이 모델을 돌리지는 않습니다). 병변을 스스로 찾지 않으며, 윤곽이 주변 조직으로 번진 병변에는 '윤곽 확인 필요'가 붙습니다. 공개 흉부 CT(LIDC-IDRI) 8명으로 확인했습니다.
- **RECIST 스킬 업데이트(0.8.7, 시험판)**: 어시스턴트 탭의 태스크에 'RECIST 1.1 추적 판정'이 들어갔습니다. 기준 검사의 표적 병변 라벨과 추적 검사의 병변 윤곽으로 표적을 짝짓고 지름 합과 반응(CR·PR·SD·PD) 초안을 냅니다. 모델은 그림을 보지 않고, 재기·검사 사이 밀림 보정·합계·판정은 앱이 합니다. 새 병변과 비표적 병변은 판정하지 않고 병변을 스스로 찾지 않습니다. 공개 CT 데이터(CC BY 4.0) 12명으로 확인했습니다.
- **고친 것(0.8.6)**: 1~2 fps로 ←/→를 누르고 있어도 화면이 바로 따라오고, 에이전트 터미널에서 Ctrl+C(선택 시 복사)·Ctrl+V가 됩니다(Windows·Linux). 이용약관이 바뀌면 앱을 열 때 짧은 안내 창이 뜹니다.
- **DIY 위젯 캔버스(0.8.3–0.8.5)**: 별도 창의 격자에 칸을 그리고 원하는 기능을 적으면 Claude·Codex·Gemini(또는 어시스턴트 API)가 위젯을 만들어 바로 붙입니다. 위젯은 네트워크가 막힌 샌드박스에서 돌고, `orcaton-studio widget` 명령으로 외부 에이전트와 주고받습니다. CLAHE 필터와 단축키 연결도 됩니다.
- **객체 목록(0.8.2, 영상 모드)**: 지금 프레임의 모든 조각을 면적(px)과 함께 보여 주고, 아주 작은 조각을 표시합니다. 고르기·숨기기·지우기(되돌리기 가능).
- **사이 채우기 구간(0.8.2)**: 시작·끝 프레임을 정할 수 있고, 아주 긴 영상에서 창이 멈추던 문제를 고쳤습니다(메모리를 먼저 계산해 너무 크면 알립니다).
- **에이전트 표시와 마스크 명령(0.8.2)**: 상자·다각형에 지우기·채우기·다시 보기·메모를 남기면 에이전트가 읽습니다(라벨이 아니며 내보내지 않음). `orcaton-studio video mask`로 마스크를 PNG로 읽고 씁니다. 프레임 번호는 어디서나 같은 frame_id입니다.
- **CVAT·COCO 불러오기·내보내기(0.8.1)**: 영상·사진 모드에서 CVAT for images/video 1.1(XML, 내보내기 ZIP)과 COCO 1.0을 열고, 고친 결과를 원래 파일로 돌려보내거나 새로 씁니다. 바뀌지 않은 모양과 속성은 그대로 둡니다.
- **손 관절(0.8.1, 영상 모드)**: 직접 받아 설치한 MediaPipe Hand Landmarker(Google, Apache-2.0)로 프레임마다 손 관절 21개를 이 컴퓨터에서 찾고, 프로젝트에 저장하며 CSV로 내보냅니다. 겹친 손은 놓칠 수 있습니다.
- **어시스턴트 반복 줄이기(0.8.1)**: 다시 따라가기는 바뀐 구간만 계산하고, 같은 요청을 3번 되풀이하면 멈추며 늘 요약을 남깁니다.
- **새 이름 Orcaton Studio(0.8.0)**: 0.7.x에서 업데이트하면 로그인·설정·작업이 그대로 이어집니다.
- **태스크 지시문(0.8.0)**: 어시스턴트 탭에서 태스크를 고르고 '시작'을 누르면 로컬 LLM(Qwen 등)이 앱의 도구로 일을 끝까지 합니다. 병리 태스크는 시험판입니다.
- **음성 메모·명령(0.8.0, 시험판, 기본 꺼짐)**: 누르고 말하면 지금 프레임·슬라이스에 메모가 붙고, '다음 프레임·이전·재생·정지·라벨 바꿔 ○○'는 바로 실행합니다. 인식은 PC 안에서만(Whisper), 소리는 저장하지 않습니다.
- **명령줄로 열린 창 조작(0.8.0, 기본 꺼짐)**: `orcaton-studio app`으로 상태 읽기, 화면 찍기, 한 동작씩 실행. 닫기·지우기는 사람에게 먼저 묻습니다.
- **영상 QA 검사 추가(0.7.18)**: 앞뒤 프레임과 혼자 어긋난 프레임, 앞뒤에 없는 조각을 찾고, 상자만 그린 클래스도 검사합니다.
- **짧아진 화면 문구(0.7.18)**: 버튼·제목을 줄이고 설명은 툴팁으로 옮겨, 작은 창에서도 탭이 한 줄에 들어갑니다.
- **영상 재생 끊김 고침(0.7.17)**: 영상을 한 번에 이어서 풀어, 1080p·4K 60 fps 영상이 끊기지 않고 재생됩니다.
- **덩어리 선택·이동(0.7.17)**: G로 CT 단면과 영상 프레임에서 윤곽 덩어리나 상자를 골라 끌어 옮기고, 꼭짓점으로 모양을 고치고, Delete로 지웁니다.
- **영상 재생 속도와 보여 줄 프레임(0.7.17)**: 0.1–4배 슬라이더, 그리고 60 fps 영상을 30·10·2 fps 등으로 건너뛰어 보기(프레임 번호는 원본 그대로).
- **금속 인공물 줄이기 보기(0.7.16, 연구·교육용)**: 위쪽 MAR 단추로 CT 금속 둘레 줄무늬를 줄여 보여 주고 X로 원본과 오갑니다. 원본 CT는 그대로이며 그리기·측정·내보내기는 원본으로 합니다.
- **선 도구(0.7.16)**: D로 점을 찍어 직선으로 잇는 열린 선, 끌면 자유선, Shift로 각도 고정.
- **단축키 바꾸기(0.7.16)**: ? 메뉴의 단축키 설정에서 동작마다 키를 바꾸고, 겹치면 알려 줍니다.
- **영상 밝기·대비와 윤곽 옮기기(0.7.16)**: 오른쪽 끌기·1–4로 화면 밝기·대비(영상과 내보내기는 그대로), V로 윤곽 덩어리를 옮기고 꼭짓점으로 모양을 고칩니다. 재생 중 상자·윤곽을 잡고 끌면 프레임마다 기록됩니다.
- **영상 화면의 터미널과 에이전트(0.7.16)**: 영상 옆에 터미널을 열고 작업 폴더를 에이전트와 나눠 씁니다.
- **MR 값 그대로 읽기(0.7.16)**: 16비트 범위를 넘는 MR 등의 값을 자르지 않습니다.
- **새 버전 알림(0.7.15)**: 시작·동영상·사진·슬라이드·로그인 화면에도 뜨고, 켤 때마다 확인합니다. 0.7.14 이하에서는 알림이 뜨지 않을 수 있어 0.7.15는 한 번 직접 받아 설치해 주세요.
- **영상 라벨 층과 고정(0.7.15)**: 타임라인에 클래스마다 이름 붙은 줄이 생기고, K로 고른 라벨을 맨 위에 고정합니다(엑셀 틀 고정처럼). CT 구조 목록에서도 고정됩니다.
- **여러 영상 일괄 처리(0.7.15, 시험 단계)**: 어시스턴트에게 한 영상을 부탁한 뒤 같은 지시를 다음 영상들에 차례로 실행하고, 영상마다 프로젝트와 내보내기를 만듭니다. 그린 프레임은 모두 '검토 필요'입니다.
- **증례마다 이어지는 에이전트(0.7.15)**: 다른 CT를 열어도 터미널의 에이전트가 그대로이고, CT마다 `cases/case-NNN` 폴더가 생깁니다.
- **큰 수술 영상(0.7.14)**: 크기 제한 없이 큰 MP4/MOV도 열립니다(5 GB 이상, 6.7 GB 파일로 확인). 보는 부분만 읽습니다.
- **영상 상자 도구(0.7.14)**: R로 상자를 그리고 화살표로 옮기며, Alt/⌥+화살표로 크기를 바꾸고, N으로 다음 프레임에 복사합니다. boxes.csv로 내보냅니다.
- **그린 곳 띠(0.7.14)**: 클래스마다 그려진 프레임이 띠로 보이고, , . 로 앞·뒤 그린 프레임으로 갑니다.
- **마우스 방식: 그리기 우선(0.7.13)**: 붓·지우개 설정에서 '그리기 우선'을 고르면 왼쪽 끌기로 그리고 오른쪽 끌기로 지우며, Ctrl+휠로 붓 크기를 바꿉니다. 창은 W 도구나 숫자 1–6, 확대는 Alt+오른쪽 끌기입니다. 기본 방식은 그대로입니다.
- **모두 숨기기(0.7.13)**: A 또는 구조 목록 위 단추로 보이던 구조를 모두 숨기고, 다시 누르면 숨기기 전에 보이던 구조만 돌아옵니다.
- **시작 화면과 '?' 메뉴(0.7.12)**: 시작 화면에는 끌어다 놓는 칸, '열기'(파일 종류는 프로그램이 알아서 고름), '예제 열어 보기', 최근 작업 목록만 있습니다. 최근 목록은 이 컴퓨터에만 보관되고 '목록 지우기'로 지웁니다. 오른쪽 위 '?' 메뉴에 사용 안내, 단축키, 문의·의견 보내기, 버전 정보가 있고, 새 버전이 있으면 '?'에 점이 뜹니다.
- **문의·의견 보내기(0.7.12)**: 메일 프로그램 없이 앱 안에서 보냅니다. 답장은 계정 메일로 갑니다.
- **작업 기록(0.7.12)**: 케이스 열기, 구조 수정, 자동 윤곽, QA, 판독문 저장, 내보내기를 시각·계정·케이스 가명과 함께 남깁니다. 줄마다 앞 줄의 해시가 이어져 고치거나 지운 곳이 드러나고, CSV·PDF로 내보냅니다. 이 컴퓨터에만 저장됩니다.
- **피부 사진(0.7.12)**: 시작 화면의 '피부 사진'에서 병변을 클릭(SAM 2)·박스·붓·다각형으로 표시하고 레이블 이름은 직접 정합니다(진단명 분류는 하지 않음). 마스크 PNG·COCO JSON·프로젝트로 내보내며, 사진 속 GPS·기기·시각 정보는 화면에 알리고 내보내기에서 뺍니다.
- **CT 열기**: NIfTI, DICOM 폴더(압축 포함), NRRD, MetaImage. 축상면·관상면·시상면과 3차원 보기.
- **윤곽 그리기**: 붓·지우개, 다각형, 가위, 영역 채우기, 임계값, 여백, 다듬기, 슬라이스 사이 보간. 실행 취소 200단계.
- **자동 윤곽**: 모델 파일을 설치하면 이 컴퓨터 안에서만 계산합니다. 임상 사용에 대해 검증되지 않았으며 결과는 반드시 검토해야 합니다.
- **자동 윤곽 프리셋(0.7.7)**: 두경부, 흉부·폐, 유방, 복부, 골반(남·여)을 고르면 모델에 있는 위험 장기가 골라지고(TG-263 이름), 모델에 없는 구조는 따로 보여 줍니다. 고른 조합을 이름 붙여 저장하고, 명령줄은 `segment --preset`입니다. 부위별 목록은 임상 프로토콜이 아닙니다.
- **윤곽 QA와 살펴볼 곳**: 이름 규칙, 빠진 슬라이스, 겹침, 떨어진 조각, 구멍 등을 항목별로 보여 주고 보고서(HTML·CSV·PDF)로 저장합니다.
- **판독문 쓰기(0.7.10)**: 영상 옆 '판독' 탭에서 원본 판독문과 구조화 판독문(임상 정보·비교·검사 방법·소견·결론)을 함께 쓰고, 보고 있는 단면을 주요 영상으로 표시해 PDF·텍스트로 내보냅니다. '판독 폴더 열기'는 CT와 original_report.txt·structured_report.txt를 한 번에 열고 이전·다음으로 여러 건을 넘깁니다. 판독문은 이 컴퓨터 안에만 저장됩니다.
- **읽기·쓰기**: DICOM RTSTRUCT, DICOM SEG, NIfTI 라벨 맵, Slicer `.seg.nrrd`. 표면은 STL·OBJ·PLY·VTK로 내보냅니다.
- **명령줄 도구** `orcaton-studio`(예전 이름 `orcaton-contour`도 동작): 변환, 통계, QA, 그림, 편집, 비교, 자동 윤곽, 일괄 처리. 결과를 JSON으로 냅니다.
- **컨투어 표시(0.7.2)**: 구조·클래스 목록 아래에서 채움·연하게·선만과 진하기를 고르고, C 키로 바꿉니다. CT·영상·슬라이드 모두.
- **여러 영상 종류(0.7.1)**: DICOM MR·PET(SUV)·X선·유방촬영·Enhanced 다중 프레임, 초음파·혈관조영 시네, 시상·관상 시리즈. MR은 공개 무릎 MR로 다른 프로그램과 비교했고, 공개 전신 FDG PET의 SUV는 따로 계산한 값과 0.005 이내, 흉부 X선과 유방촬영은 pydicom과 픽셀이 같음을 확인했습니다.
- **병리 슬라이드(0.7.1)**: SVS·타일 TIFF·DICOM WSI를 필요한 부분만 읽어 열고, 다각형·자유곡선·점으로 클래스별 주석을 달아 GeoJSON(QuPath 형식)으로 주고받습니다.
- **창과 터미널(0.7.1)**: 어느 도구에서든 우클릭한 채 끌어 창(밝기·대비)을 바꾸고 위쪽 막대에서 프리셋을 고릅니다. 위쪽 막대의 터미널 단추로 바로 셸을 엽니다.
- **수술 영상(0.7.0, 시험 단계)**: MP4/MOV를 프레임 단위로 넘기며 클래스별 마스크를 그리고, 사이를 보간으로 채우고, 수술 단계를 표시하고, 영상 QA 뒤 PNG 마스크·단계 CSV·manifest로 내보냅니다. 영상 파일은 이 컴퓨터를 떠나지 않습니다.
- **영상 모델로 그리기(0.7.6, 시험 단계)**: 그림을 보는 모델은 물체 위치(상자)만 짚고, 직접 받아 설치한 SAM 2.1 tiny(Meta, Apache-2.0)가 이 컴퓨터에서 앞 프레임을 따라 그립니다. 직접 그린 프레임이 있으면 거기서 시작합니다. 정확도는 영상마다 크게 다르며, 그린 프레임은 모두 '검토 전'으로 표시됩니다.
- **어시스턴트(0.6.0)**: 직접 설정한 모델 API(OpenAI, Anthropic(Claude), OpenRouter 같은 호스팅 서비스, 또는 이 컴퓨터의 Ollama·LM Studio)에 한국어나 영어로 부탁하면 편집기의 기능으로 일하고, 고친 것은 미리보기로 보여 준 뒤 받아들일 때만 반영됩니다. 기본은 꺼짐.
- **에이전트와 함께 작업(0.6.0)**: 증례 폴더를 공유하고, 프로그램 안의 터미널에서 직접 설치한 AI 에이전트(Claude Code, Codex CLI 등)를 실행합니다. Windows·macOS·Linux(0.7.7부터).
- **nnInteractive 플러그인**: 모델이 비상업용이라 0.8.18부터 들어 있지 않습니다. 이미 설치한 파일은 지우지 않으며, 이 플러그인으로 만들어 저장한 구조와 프로젝트는 계속 열립니다.

### 처음 실행할 때 (orcaton.com 계정으로 로그인)

1. [orcaton.com](https://orcaton.com)에 구글 계정으로 가입합니다.
2. 프로그램을 설치하고 실행합니다. 로그인 화면에서 **브라우저로 로그인**을 누르고, 열린 orcaton.com 화면에서 **로그인**을 누릅니다. 토큰을 쓰려면 **토큰으로 로그인**을 눌러 **Orcaton Contour 전용** 토큰을 붙여 넣습니다.
3. 로그인하면 프로그램이 열리고 **2주 무료 체험**이 시작됩니다(토큰의 유효 기간과는 따로입니다). 체험이 끝나면 받은 코드를 넣어 이어서 쓰거나, 프로그램의 **사용 신청**으로 메모와 함께 요청합니다. 구매는 준비 중입니다. 계정, 남은 체험 기간, 코드 입력, 로그아웃은 오른쪽 위 **계정** 단추에 있습니다.

문의는 프로그램의 **? → 문의·의견 보내기**나 **kanghoun@orcaton.com** 으로 보내 주세요.

### 내려받기와 설치

[Releases](https://github.com/nightandweather/orcaton-contour/releases/latest)에서 내려받습니다.

| 운영체제 | 파일 |
| --- | --- |
| Windows 10/11 (64비트) | `Orcaton-Studio-Setup-<버전>-win-x64.exe` |
| macOS (Apple Silicon: M1 이후) | `Orcaton-Studio-<버전>-mac-arm64.dmg` |
| macOS (Intel) | `Orcaton-Studio-<버전>-mac-x64.dmg` |

각 파일의 SHA-256은 릴리스 설명에 있습니다. 릴리스의 .zip과 .yml 파일은 프로그램 안 업데이트용입니다. 0.7.4부터는 새 버전이 나오면 프로그램의 '업데이트' 단추로 받을 수 있고, 0.7.3 이전에서는 한 번 손으로 설치합니다.

macOS용은 Apple의 공증을 받은 서명 빌드입니다(Developer ID: kanghoun lee). **Windows용은 아직 서명되지 않은 빌드입니다.**

**Windows**
1. 내려받은 설치 파일을 실행합니다.
2. '전용(현재 사용자)'을 그대로 두고 다음 → 설치를 누릅니다. 관리자 권한은 필요 없습니다.
3. 시작 메뉴의 Orcaton Studio로 실행합니다.

Windows 11 Pro 시험 PC에서는 경고 없이 설치 마법사가 열렸습니다. PC 설정에 따라 'Windows의 PC 보호' 창이 먼저 뜰 수 있으며, 그 창에서의 절차는 확인하지 못했습니다.

**macOS**
1. 내려받은 .dmg를 열고 Orcaton Studio를 응용 프로그램 폴더로 옮깁니다.
2. 응용 프로그램 폴더에서 Orcaton Studio를 엽니다. 인터넷에서 받은 앱이라는 확인 창이 한 번 나오면 '열기'를 누릅니다.

이전에 받은 서명되지 않은 빌드에서 쓰던 xattr 명령은 더 이상 필요 없습니다. macOS 26(Apple Silicon)에서 확인했습니다. Intel Mac에서는 확인하지 못했습니다.

### 개인정보

- 영상과 파일 이름은 이 컴퓨터 밖으로 나가지 않습니다. 텔레메트리와 오류 보고가 없고, 묻지 않고 받는 업데이트도 없습니다.
- 기본으로 밖으로 나가는 요청은 계정 확인 하나뿐입니다: `GET https://orcaton.com/api/cli/v1/me`, 토큰과 앱 이름·버전만 보냅니다.
- 새 버전은 계정 확인의 답으로 알려 줍니다. '업데이트'를 누를 때만 이 저장소의 Releases(GitHub)에서 받고, 받은 파일의 해시를 확인한 뒤 다시 시작할 때 설치합니다(0.7.4부터).
- '브라우저로 로그인'을 누르면 그때만 orcaton.com 확인 화면을 브라우저로 열고, 확인한 뒤 일회용 코드와 확인값을 보내 토큰을 받습니다. 브라우저 주소에는 이 컴퓨터의 포트와 임시값만 들어갑니다(0.7.5부터).
- 영상의 '모델로 그리기'는 켜 둔 어시스턴트 모델에 구간마다 첫 프레임 한 장만 보내고, 직접 그린 프레임에서 시작하면 아무것도 보내지 않습니다. SAM 2 파일은 프로그램이 받지 않으며, '받는 곳 열기'를 누를 때만 브라우저로 Hugging Face 페이지를 엽니다(0.7.6부터).
- '문의·의견 보내기'로 보내면 그때 한 번 orcaton.com으로 갑니다: 토큰과 적은 글, 프로그램 버전·운영체제만. 영상·파일 이름·경로는 보내지 않습니다(0.7.12부터).
- 최근 작업 목록과 작업 기록은 이 컴퓨터에만 저장되며 어디로도 보내지 않습니다.
- 연구용 플러그인은 '설치'를 누를 때만 그 플러그인과 가중치를 원래 배포처에서 받고, 계산은 이 컴퓨터에서 합니다.
- 사용 신청이나 코드 등록을 직접 누르면 그때 한 번 orcaton.com으로 보냅니다: 토큰과 적은 메모·앱 버전, 또는 코드만.
- 어시스턴트를 켜면, 켜 둔 동안 대화와 구조의 이름·수치(허용했을 때만 잘라 낸 CT 그림)가 직접 정한 주소 한 곳으로 갑니다. 환자 영상에는 클라우드 모델을 쓰지 마십시오.
- 내장 터미널에서 실행한 프로그램이 보내는 것은 그 프로그램이 하는 일입니다.
- 한 번 확인되면 인터넷 없이 30일 동안 쓸 수 있습니다.

### 알아 둘 점

- 연구·교육용이며 의료기기로 허가받지 않았습니다. 진단이나 치료 계획에 쓸 수 없습니다.
- 실제 치료계획시스템과의 왕복(내보낸 RTSTRUCT를 치료계획시스템에서 여는 것)과 병원 장비가 만든 DICOM은 아직 확인 중입니다. 문제가 있으면 위 메일로 알려 주세요.
- 이 저장소에는 설치 파일과 안내만 있습니다. 소스 코드는 공개하지 않습니다.

---

## English

A desktop program for drawing and correcting contours on CT and other medical images (MR, PET, X-ray, ultrasound, pathology slides, surgical video) (Windows, macOS). Images never leave the computer.

### What it does

- **One time point at a time (0.8.18)**: a series holding several time points (contrast MRI, 4-D CT), echoes or b-values opens one at a time. For contrast MRI you can also choose a subtraction, a later time point minus the first (no motion correction). Up to 0.8.17 such series could open mixed between slices, so check contours drawn on them again. Not yet checked on real 4-D CT, diffusion or multi-echo images.
- **Better lung nodule outlines (0.8.9)**: the one-click outline of a lung nodule is cut along the lung's edge when the nodule sits on the chest wall or mediastinum, does not follow vessels whatever their calibre, and keeps 3–6 mm nodules. Set on half of a public data set (LUNA16, LIDC readers' outlines) and checked on the other 551 nodules: outlined without a leak 66%→90%, median long-axis error 1.5→0.9 mm (readers among themselves 0.85 mm). Masses of 20 mm or more still differ by about 3 mm.
- **Report update (0.8.8)**: in the report tab a click on a lesion leaves a number, outlines the lesion, measures long × short axis on the axial slice and draws both; with auto contours loaded the place is named (e.g. right upper lobe). Measured lesions go into the findings, the conclusion and a PDF report with lesion pictures. A folder of patients can be stepped through, and a report model's text file can be joined with the measurements (the app does not run the model). Lesions are not found automatically; an outline that runs into nearby tissue is marked 'outline to be checked'. Checked on 8 public chest CTs (LIDC-IDRI).
- **RECIST skill update (0.8.7, trial)**: the Assistant tab's tasks now include 'RECIST 1.1 follow-up response'. From the baseline's target-lesion labels and the follow-up's lesion outlines it matches the targets and drafts the sum of diameters and the response (CR, PR, SD, PD). The model sees no pictures; measuring, removing the shift between scans, the sums and the rule are done by the app. New and non-target lesions are not judged and lesions are not found automatically. Checked on 12 patients of a public CT data set (CC BY 4.0).
- **Fixes (0.8.6)**: holding ←/→ at 1–2 fps keeps the picture up to date; Ctrl+C (copy with a selection) and Ctrl+V work in the agent terminal on Windows and Linux. A short notice shows at start when the terms of use change.
- **DIY Widget Canvas (0.8.3–0.8.5)**: draw boxes on a grid in a separate window, describe what you need, and Claude, Codex or Gemini (or the assistant API) builds the widget in place. Widgets run in a sandbox with no network; `orcaton-studio widget` connects outside agents both ways. Also a CLAHE filter and shortcut binding.
- **Objects list (0.8.2, video mode)**: every piece on the frame with its area in pixels, small specks flagged; select, hide or delete (undoable).
- **Fill-between range (0.8.2)**: From and To frames; fill between no longer stops the window on very long videos (memory is worked out first, with a message when it is too much).
- **Marks and a mask command for the agent (0.8.2)**: a box or polygon with erase, fill, review or note, read by the agent (not labels, never exported); `orcaton-studio video mask` reads and writes masks as PNG. One frame numbering (frame_id) everywhere.
- **CVAT·COCO import and export (0.8.1)**: the video and photo modes open CVAT for images/video 1.1 (XML, export ZIP) and COCO 1.0, and write the corrected work back into the original file or anew. Unchanged shapes and attributes are kept.
- **Hand joints (0.8.1, video mode)**: with MediaPipe Hand Landmarker (Google, Apache-2.0) installed by you, finds 21 joints per hand on this computer, saves them and exports CSV. Overlapping hands can be missed.
- **Less repetition by the assistant (0.8.1)**: re-tracking computes only the changed runs; the same request repeated 3 times stops it, and it always leaves a summary.
- **New name, Orcaton Studio (0.8.0)**: updating from 0.7.x keeps the sign-in, settings and work.
- **Task instructions (0.8.0)**: pick a task in the Assistant tab and press Start; a local LLM (Qwen and the like) does it with the app's tools. The pathology task is a trial.
- **Voice memos and commands (0.8.0, trial, off by default)**: hold and speak to add a memo to the frame or slice, or say next/previous/play/stop/label. Recognised on this PC only (Whisper); sound is not saved.
- **Command-line control of the open window (0.8.0, off by default)**: `orcaton-studio app` reads state, captures the window and runs one action at a time; closing and deleting ask the person first.
- **More video QA (0.7.18)**: finds a frame that alone disagrees with its neighbours and pieces the neighbouring frames lack, and checks classes drawn only as boxes.
- **Shorter wording (0.7.18)**: buttons and titles trimmed, explanations in tooltips; the tabs fit on one line in a small window.
- **Smoother video playing (0.7.17)**: the video is decoded in one pass, so 1080p and 4K 60 fps videos play without stutters.
- **Select and move (0.7.17)**: G picks a piece of a contour or a box on a CT slice or a video frame; drag to move, drag a corner to reshape, Delete removes it.
- **Video speed and frames shown (0.7.17)**: a 0.1–4× slider, and viewing a 60 fps video at 30, 10, 2 fps and so on (frame numbers stay the file's).
- **Metal artefact reduction view (0.7.16, research and education)**: the MAR button shows the CT with fewer streaks around metal and X switches back to the original. The original CT is unchanged; drawing, measuring and exporting use it.
- **Line tool (0.7.16)**: D, click points joined by straight lines (an open line), drag for freehand, Shift locks the angle.
- **Your own shortcuts (0.7.16)**: change the key of any action under Shortcut settings in the ? menu; clashes are shown.
- **Video brightness/contrast and moving outlines (0.7.16)**: right-drag or 1–4 for the view (video and export unchanged); V moves a piece of an outline and its corner points reshape it. Boxes and outlines held while playing are recorded frame by frame.
- **Terminal and agent on the video screen (0.7.16)**: a terminal beside the video and a work folder shared with an agent.
- **MR values kept (0.7.16)**: values past the 16-bit range are no longer cut off.
- **New-version notice (0.7.15)**: also on the start, video, photo, slide and sign-in screens, checked at every start. Versions 0.7.14 and older may not show it, so install 0.7.15 once by hand.
- **Video label rows and pinning (0.7.15)**: a named row per class under the timeline; K pins a label to the top, like frozen rows in a spreadsheet. Pinning works in the CT structure list too.
- **Several videos in one go (0.7.15, experimental)**: after the assistant works on one video, the same instruction runs on the next videos, each saved and exported. Every drawn frame is 'to review'.
- **An agent across cases (0.7.15)**: opening another CT keeps the agent in the terminal; each CT gets a `cases/case-NNN` folder.
- **Large surgical videos (0.7.14)**: MP4/MOV files open with no size limit (5 GB and more; checked with a 6.7 GB file), read only in the parts you look at.
- **Video box tool (0.7.14)**: R draws boxes; arrows move them, Alt/⌥+arrows resize, N copies to the next frame. Exported as boxes.csv.
- **Where-drawn strips (0.7.14)**: each class shows a strip of the frames where it is drawn; , and . jump between them.
- **Mouse mode: paint first (0.7.13)**: choose 'Paint first' in the brush or eraser settings and a left drag paints, a right drag erases and Ctrl+wheel sets the brush size. Window: the W tool or the number keys 1–6; zoom: Alt+right drag. The standard mode is unchanged.
- **Hide all (0.7.13)**: A or the button above the structure list hides every shown structure; pressing again brings back only those.
- **Start screen and the '?' menu (0.7.12)**: the start screen keeps one drop area, 'Open' (the program works out the kind of file), 'Try the example' and a recent list. The recent list is kept on this computer only and can be cleared. The '?' menu at the top right holds the user guide, shortcuts, the question form and the version; a dot on '?' means a newer version is out.
- **Questions and comments (0.7.12)**: sent from inside the app, no mail program needed. Replies go to your account's mail.
- **Work record (0.7.12)**: case opening, structure edits, auto-contouring, QA, reports and exports, with time, account and a case pseudonym. Each line carries the previous line's hash, so edits and deletions show; export as CSV or PDF. Stored on this computer only.
- **Skin photos (0.7.12)**: from 'Skin photos' on the start screen, outline lesions by click (SAM 2), box, brush or polygon with labels you name (no diagnosis). Export mask PNGs, COCO JSON or a project; GPS, device and time details in the photo are shown and left out of exports.
- **Opens CT**: NIfTI, DICOM folders (compressed too), NRRD, MetaImage. Axial, coronal and sagittal views and a 3-D view.
- **Contouring**: brush and eraser, polygon, scissors, region fill, threshold, margin, smoothing, interpolation between slices. Undo up to 200 steps.
- **Automatic contouring**: install a model file and everything is computed on this computer. Not validated for clinical use; the results must be reviewed.
- **Auto-contour presets (0.7.7)**: pick head and neck, chest/lung, breast, abdomen or pelvis (male, female) to tick the organs at risk the model has (TG-263 names); those it lacks are listed separately. Save your own choice under a name; on the command line, `segment --preset`. The site lists are not a clinical protocol.
- **Contour QA and places to look at**: naming rules, missing slices, overlaps, detached pieces, holes and more, listed finding by finding, with reports as HTML, CSV and PDF.
- **Reading reports (0.7.10)**: in the Report tab beside the images, write the original and a structured report (clinical information, comparison, technique, findings, impression), mark the slice you are looking at as a key image, and export to PDF or text. 'Open review folder' opens a CT with original_report.txt and structured_report.txt in one step and steps through a folder of cases. Reports stay on this computer.
- **In and out**: DICOM RTSTRUCT, DICOM SEG, NIfTI label maps, Slicer `.seg.nrrd`. Surfaces as STL, OBJ, PLY and VTK.
- **Command-line tool** `orcaton-studio` (the old name `orcaton-contour` still works): conversion, statistics, QA, pictures, editing, comparison, automatic contouring, batches. JSON output.
- **Contour display (0.7.2)**: Filled, Faint or Outline with a strength slider under every structure or class list; the C key cycles them. In CT, video and slide modes.
- **More image kinds (0.7.1)**: DICOM MR, PET (SUV), X-ray, mammography, enhanced multi-frame, ultrasound and angiography cine, sagittal and coronal series. MR was checked against other software with a public knee MR; on public data, whole-body FDG PET SUV is within 0.005 of an independent calculation, and chest X-ray and mammogram pixels equal pydicom's.
- **Pathology slides (0.7.1)**: SVS, tiled TIFF and DICOM WSI, read only where you look; annotate with polygons, freehand outlines and points in classes and exchange them as GeoJSON the way QuPath writes it.
- **Window and terminal (0.7.1)**: change the window (brightness/contrast) with a right-drag in any tool and pick presets in the top bar; a Terminal button in the top bar opens a shell at once.
- **Surgical video (0.7.0, early)**: step through MP4/MOV frame by frame, draw class masks, fill between, mark surgical phases, run the video QA and export PNG masks, phase CSVs and a manifest. The video file never leaves the computer.
- **Video outline with a model (0.7.6, experimental)**: the vision model only points with a box; SAM 2.1 tiny (Meta, Apache-2.0), downloaded and installed by you, follows the object from frame to frame on this computer. If you drew a frame, it starts there. Accuracy varies a lot between videos, and every drawn frame is marked unreviewed.
- **Assistant (0.6.0)**: ask a model API you set up yourself (hosted such as OpenAI, Anthropic (Claude) or OpenRouter, or Ollama / LM Studio on this computer) in Korean or English; it works through the editor's functions and shows its changes as a preview that applies only when you accept. Off by default.
- **Working with an agent (0.6.0)**: share the case through a folder and run an AI agent you installed (Claude Code, Codex CLI …) in the terminal inside the program. Windows, macOS and Linux (from 0.7.7).
- **nnInteractive plugin**: no longer included from 0.8.18, because its model is for non-commercial use. Files already installed are left where they are, and structures and projects saved with its results still open.

### The first time you run it (sign in with an orcaton.com account)

1. Sign up at [orcaton.com](https://orcaton.com) with a Google account.
2. Install the program and start it. Press **Sign in with the browser** on the sign-in screen and confirm on the orcaton.com page that opens. To use a token instead, press **Sign in with a token** and paste an **Orcaton Contour only** token.
3. Once signed in, the program opens and a **two-week free trial** starts (separate from the token's own lifetime). After the trial, enter a code you received to keep using it, or send an **access request** with a note from the program. Purchase is not available yet. Account, trial days left, code entry and sign-out are under the **Account** button at the top right.

Questions: **? → Send a question or comment** in the program, or **kanghoun@orcaton.com**

### Download and install

Download from [Releases](https://github.com/nightandweather/orcaton-contour/releases/latest).

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | `Orcaton-Studio-Setup-<version>-win-x64.exe` |
| macOS (Apple Silicon: M1 and later) | `Orcaton-Studio-<version>-mac-arm64.dmg` |
| macOS (Intel) | `Orcaton-Studio-<version>-mac-x64.dmg` |

The SHA-256 of every file is in the release notes. The release's .zip and .yml files are for in-program updates. From 0.7.4 on, a new version can be installed with the program's Update button; from 0.7.3 or older, install 0.7.4 by hand once.

The macOS builds are signed and notarised by Apple (Developer ID: kanghoun lee). **The Windows build is not signed yet.**

**Windows**
1. Run the downloaded installer.
2. Keep "Only for me (current user)" and press Next → Install. No administrator rights are needed.
3. Start Orcaton Studio from the Start menu.

On the Windows 11 Pro test PC the setup wizard opened without a warning. Depending on the PC's settings a "Windows protected your PC" window may appear first; the steps in that window were not checked.

**macOS**
1. Open the downloaded .dmg and move Orcaton Studio to the Applications folder.
2. Open Orcaton Studio from the Applications folder. If macOS asks once because it was downloaded from the internet, press Open.

The xattr command that earlier unsigned builds needed is no longer needed. Checked on macOS 26 (Apple Silicon); not checked on an Intel Mac.

### Privacy

- Images and file names never leave this computer. No telemetry, no error reports, and nothing is updated without you asking.
- By default the only outgoing request is the account check: `GET https://orcaton.com/api/cli/v1/me`, carrying the token and the app's name and version only.
- A new version is announced in the answer to the account check. Only when you press Update is it fetched from this repository's Releases (GitHub), its hash checked, and installed when the program restarts (from 0.7.4).
- Only when you press Sign in with the browser does the program open the orcaton.com confirmation page in your browser; after you confirm, it sends a one-time code and its check value to get a token. The browser address carries only a local port and one-time values (from 0.7.5).
- In video, 'outline with a model' sends only the first frame of each run to the assistant model you turned on, and nothing when it starts from a frame you drew. The program never downloads the SAM 2 files; 'Open download page' opens the Hugging Face page in your browser only when pressed (from 0.7.6).
- A question sent with 'Send a question or comment' goes to orcaton.com once: the token with your text, the program's version and the system only; no images, file names or paths (from 0.7.12).
- The recent list and the work record stay on this computer and are never sent.
- A research plugin and its weights are fetched from their original source only when you press Install; it computes on this computer.
- An access request or code you send yourself goes to orcaton.com once: the token with your note and the app's version, or the code.
- With the assistant turned on, the conversation and the structures' names and figures (cropped CT pictures only if allowed) go to the one address you set. Do not use cloud models with patient images.
- What a program you start in the built-in terminal sends is that program's doing.
- After one successful check the program works offline for 30 days.

### Good to know

- For research and education only; not cleared as a medical device. Not for diagnosis or treatment planning.
- The round trip with treatment planning systems (opening exported RTSTRUCT there) and DICOM from hospital scanners are still being checked. Please report problems to the address above.
- This repository holds the installers and this guide only. The source code is not published.

© 2026 Orcaton. All rights reserved.
