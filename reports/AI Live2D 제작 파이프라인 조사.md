# Claude가 입문급 Live2D는 완성하지만 쇼케이스급은 못 만든다

2026년 11월 말 현재, 그림 한 장이나 파츠 분리된 PSD에서 출발해 Claude 같은 AI 에이전트가 중심이 되어 **VTube Studio에서 실제로 움직이는 Live2D 모델(moc3)을 만드는 것은 가능하다.** 하지만 결과물은 **입문~저가 커미션 수준**(머리 ±30°, 눈 깜빡임, 립싱크, 일반적인 머리카락 흔들림)에 머문다. 明石繆 Live2D Showcase 같은 유튜브 쇼케이스 영상 수준, 즉 입체감 있는 넓은 각도 회전, 풍부한 눈·입 폼, 다단 헤어 물리, 수백 개의 메시는 **어느 오픈소스 도구나 연구도 자동으로 도달하지 못한다.** 단계별로 보면 성숙도 차이가 크다. 레이어 분해·가림 영역 인페인팅은 See-through(SIGGRAPH 2026) 덕분에 "쓸 만한 출발점" 단계까지 왔다. 자동 리깅은 절차적·템플릿 방식(PSD2Live, Cubism 템플릿)만 실제 파일을 내놓고, 학습 기반 방식(Bunraku, AutoRig)은 아직 연구 단계다. 에이전트가 에디터를 조작하는 단계는 2026년 들어 급격히 열렸다. 특히 OranImp의 Cubism 5.3 네이티브 MCP는 키폼 정점 편집과 렌더링 피드백을 모두 지원한다. 다만 비공식 내부 API에 의존하고, 공식 5.4 편집 API는 알파 기간이 끝나 현재 쓸 수 있는 정식 빌드가 없다. 결론적으로 Claude는 "리거를 대체하는 존재"가 아니라 **베이스 리그를 몇 시간 만에 세워 주고 사람이 다듬을 반복 작업을 대신하는 조수**로 보는 것이 현실적이다. 쇼케이스급과의 갭은 대부분 사람의 미적 판단이 필요한 키폼 조형과 물리 튜닝에 있다.

> 조사 범위 주의: 조사 세션에서 arxiv.org, docs.live2d.com, live2d.com, x.com 본문을 직접 열 수 없었다. 이 출처들의 내용은 검색 요약 수준이다. 반면 GitHub README·CHANGELOG·소스는 원문을 읽었다. 明石繆 쇼케이스 영상 자체는 분석하지 못했으므로, 아래 "쇼케이스급" 기준은 시장 가격대와 공개된 대형 모델 규모로 추정한 작업 가설이다.

## 레이어 분해는 23클래스까지 자동화됐지만 프로 PSD보다 한 자릿수 거칠다

이 단계의 사실상 표준은 **See-through**다 ([README](https://github.com/shitagaki-lab/see-through)). 그림 한 장을 받아 **최대 23개 의미 레이어**를 만든다. 레이어는 앞머리, 뒷머리, 얼굴, 홍채, 흰자, 속눈썹, 눈썹, 입, 상의 등으로 나뉘고, 가려진 부분까지 인페인팅되며 깊이 순서가 매겨져 PSD로 나온다. 코드는 Apache-2.0이고 ACM SIGGRAPH 2026에 게재됐다. 구조는 SDXL 기반 투명 레이어 확산 모델 "LayerDiff 3D", 애니메 특화 Marigold 깊이 모델, SAM 기반 신체 파싱의 조합이다. 하드웨어 요구량은 1280px 기본 bf16에서 **약 12~16GB VRAM**이다. `--group_offload`로 약 10GB, NF4 양자화나 block-swap으로 **약 8GB**까지 낮출 수 있다. 권장 환경은 CUDA 12.8 + torch 2.8이며 ROCm·aarch64 메모도 있다. GPU가 없으면 HF ZeroGPU Space(하루 1~2장)나 ModelScope 무료 데모를 쓰면 된다 ([README](https://github.com/shitagaki-lab/see-through)). ComfyUI 노드(좌우 눈·귀·손 분할, 앞뒤 머리 분리), 눈 깜빡임·입 소재를 만드는 PachiPakuGen, Windows 원클릭 도구 PNGAL 등 커뮤니티 생태계도 빠르게 붙었다 ([ComfyUI-See-through](https://github.com/jtydhr88/ComfyUI-See-through)).

한계는 저자들이 직접 밝혔다. README의 "이게 Image-to-Live2D인가? 아직은 아니라고 본다" 절은 세 가지가 부족하다고 쓴다. 변형을 염두에 둔 **더 세밀한 예술적 분할**, **리깅**(메시·물리·모션 커브), 그리고 레이어·인페인팅·리깅을 함께 설계하는 **예술적 의도**다 ([README](https://github.com/shitagaki-lab/see-through)). 실제 클래스 목록을 보면 **입은 단일 클래스**이고(입안·이·혀 분리 없음), 하이라이트·동공·위아래 속눈썹 분리도 없다 ([scrap_model.py](https://raw.githubusercontent.com/shitagaki-lab/see-through/HEAD/common/live2d/scrap_model.py)). 반면 프로 실무에서는 눈 하나를 윗눈꺼풀·아랫눈꺼풀·홍채·동공·흰자·하이라이트로 나눈다 ([Animarts](https://animarts.studio/blog/prepare-psd-file-live2d-rigging)). 입도 윗입술·입안·아랫입술로 나누고, 가려지는 홍채 부분까지 그린다 ([note.com](https://note.com/ao_c_/n/nb33eb5887143?hl=en)). 사용자 후기에서도 귀가 좌우 하나로 합쳐지거나 포니테일이 뒷머리에 붙는 등 정리 작업이 필요했다고 한다 ([note.com 후기](https://note.com/sepiablue/n/n14b0fa3eaeef?hl=en); [lilting.ch](https://lilting.ch/en/articles/see-through-anime-layer-decomposition)). 결과적으로 L/R·깊이 분할 후 약 23~30장이 나오는데, 쇼케이스급 PSD의 수백 장과는 **약 10배 안팎의 차이**가 난다. 그래도 가장 손이 많이 가는 작업인 가려진 영역 인페인팅(머리카락 뒤, 앞머리 아래, 턱 밑의 목)을 덜어 준다는 점이 핵심 가치다.

대안 도구들은 보조 역할에 그친다. **Qwen-Image-Layered**(Apache-2.0)는 레이어 수를 지정하고 재귀적으로 다시 쪼갤 수 있다. 하지만 애니메 파츠를 인식하지 못하고, 이미지를 처음부터 재생성하며, BF16 기준 약 40GB 모델이라 소품·액세서리 분할용으로 적합하다 ([README](https://github.com/QwenLM/Qwen-Image-Layered); [lilting.ch](https://lilting.ch/en/articles/see-through-anime-layer-decomposition)). 선화·평면색·명암 레이어로 분해하는 연구(arXiv 2603.14925)는 파츠 분할과 축이 달라 보완재가 될 수 있다 ([arXiv](https://arxiv.org/pdf/2603.14925)). 유료 "Live2D 레이어" 웹 서비스는 많지만, See-through 저자들은 자신들이 유료 서비스를 운영하지 않는다고 경고했다 ([README](https://github.com/shitagaki-lab/see-through)). 세밀화 단계(눈·입 크롭 업스케일 → SAM2 마스크로 홍채·하이라이트 분리 → SDXL/Qwen-Image-Edit 인페인팅)는 기술적으로 조합할 수 있다. 하지만 이를 자동화한 검증된 도구는 없고, 인페인팅된 조각들 사이의 화풍 불일치 위험이 남는다.

## 자동 리깅은 "실제로 돌아가는 템플릿"과 "일반화되지만 찢어지는 학습 모델"로 갈린다

자동 리깅 도구는 두 계열로 나뉜다. 첫째는 **절차적·템플릿 계열**로, 실제로 로드되는 moc3와 물리를 내놓지만 입력 그림과 레이어 이름에 제약이 있고 움직임이 일반적이다. 둘째는 **학습 기반 키폼 예측 계열**로, 임의의 그림에 일반화하지만 디포머 계층과 물리가 없고 여러 파라미터를 동시에 움직이면 깨진다.

### 절차적 도구 PSD2Live가 현재 가장 완결된 오픈 리거다

**PSD2Live**(tsunehimatoi, v3.8.4, 2026-11-21)는 명명 규칙을 따르는 PSD에서 메시, 디포머 체인, 얼굴 파라미터, 모션, 헤어·천 물리를 자동 생성한다. 공식 SDK 없이 **Cubism 3.0~5.3용 .moc3/.cmo3**로 컴파일하며, 스켈레톤/IK와 XPBD 시뮬레이션을 네이티브 디포머·키폼·진자 물리로 구워 넣는다. **180개 이상의 작업을 노출하는 로컬 MCP 서버**도 있다. 데모에는 "Full" 프리셋으로 AngleX ±45 × AngleY ±30 그리드와 표정 세트를 "수동 편집 없이" 만든 예시가 있다 ([README.en](https://raw.githubusercontent.com/tsunehimatoi/psd2live/HEAD/README.en.md)). 그런데 자체 STATUS 문서는 솔직하다. 에이전트 기준으로 파라미터 조정은 "매우 좋음", 표정·모션 변형은 "한계적", 꼬리 변형·물리는 "평범", **머리카락 분할·가림 보완은 "사용 불가"**라고 평가하고, "몇 개 성공 샘플이 다른 그림에서도 똑같이 안정적이라는 뜻은 아니다"라고 적었다 ([STATUS.md](https://raw.githubusercontent.com/tsunehimatoi/psd2live/HEAD/docs/en/STATUS.md)). 동일한 설명을 단 복제 저장소가 여러 계정에 퍼져 있으므로 바이너리는 tsunehimatoi 원본 릴리스에서만 받아야 한다 ([releases](https://github.com/tsunehimatoi/psd2live/releases)). 복제 저장소를 통한 악성코드 유포는 흔한 패턴이다.

**live2d-halfbody-skill**(Claude Code 스킬)은 "Claude 중심 파이프라인"에 가장 가까운 완성 사례다. 일러스트나 텍스트에서 출발해 **약 1시간**(기계 시간 30~45분) 만에 VTube Studio용 반신 moc3를 만든다. 지원 기능은 머리 X/Y ±30, 호흡, 깜빡임·윙크, 시선, 립싱크, 웃는 입꼬리, 3분절 옆머리 물리, 귀걸이 흔들림, 핫키 표정이다. 대신 그림을 엄격한 조건(정면 반신, 평면 조명, 눈썹 위 일자 앞머리, 그림자 없음)에 맞춰 다시 그려야 한다. 눈 감은 버전·입 벌린 버전 등 13~17장의 변형 이미지가 필요하고 See-through도 돌려야 한다. **macOS에서만 테스트**됐으며, 저자는 프로덕션 품질이 필요하면 Cubism에서 다시 리깅하라고 권한다 ([README](https://raw.githubusercontent.com/bellisji233/live2d-halfbody-skill/HEAD/README.md)). 알리바바 Tongyi Lab의 **Textoon**과 **CartoonAlive**는 수작업으로 리깅된 고정 템플릿("haimeng")에 텍스처를 채워 넣는 방식이다. 1분 안팎으로 진짜 model3.json이 나오지만, 리그 품질과 헤어스타일 다양성은 템플릿에 묶인다 ([Textoon README](https://raw.githubusercontent.com/Human3DAIGC/Textoon/HEAD/README.md); [CartoonAlive](https://raw.githubusercontent.com/Human3DAIGC/CartoonAlive/HEAD/README.md)).

### 학습 기반 리깅은 코드 미공개이거나 자체 기준을 통과하지 못했다

**Bunraku**(칭화대/SparcAI, arXiv 2607.27348)는 가장 야심찬 연구다. 그림 한 장에서 RGBA 레이어 스택을 만들고, 각 레이어의 알파로 메시를 생성한 뒤, 모든 레이어의 키포즈 변위를 하나의 Transformer로 **공동 예측**한다. 데모 리그 규모는 22레이어·1,992정점이고, 24개 표준 파라미터 중 10개를 배포한다 ([manifest.js](https://raw.githubusercontent.com/bunraku-live2d/bunraku-live2d.github.io/main/data/manifest.js)). 저자들이 측정한 한계는 명확하다. 6개 파라미터를 ±30 최대로 동시에 움직이면 레이어 간 벌어짐이 9~18px까지 커져 **"꼬리가 몸에서 떨어지고 몸통이 부푸는"** 현상이 나타난다. 동적인 포즈의 그림은 45개 중 18개가 찢김 기준(3%)을 넘었고, 머리가 떨어져 나가는 사례는 모두 이런 그림에서 나왔다 ([README.txt](https://raw.githubusercontent.com/bunraku-live2d/bunraku-live2d.github.io/main/README.txt)). 코드 저장소는 2026-11-29 현재 README와 LICENSE 모두 404로, 공개되지 않았다 ([Bunraku readme](https://raw.githubusercontent.com/SparcAI-Inc/Bunraku/main/readme.md)). **AutoRig**(MintoAI-Labs, AGPL-3.0)도 2026-11-29 WholeBody V2 보고서에서 자체 계속 진행 기준을 통과하지 못했다. 입 컨트롤 두 개는 "움직이지 않음" 기준선보다도 나빴고, 일부 얼굴 모션은 방향 코사인이 음수였다. 가중치와 데이터셋은 배포하지 않는다 ([wholebody-v2.md](https://raw.githubusercontent.com/MintoAI-Labs/AutoRig/HEAD/research/2026-11-29-wholebody-v2.md)).

**Cubism 자체 자동화 기능**도 보조 수단이다. 자동 메시(오래된 기능), 5.0의 얼굴 디포머·얼굴 XY 모션 자동 생성(정면 얼굴 전용, 부모 디포머가 있으면 오작동), 5.1의 AI 흔들림 자동 생성(워프 디포머 전용, 회전 디포머 미지원), "3D 표현 적용"(깊이 추정 기반 X/Y 회전), 인체형 전신 디포머 자동 생성이 있다 ([5.1.00 업데이트](https://www.live2d.com/en/cubism/update/update_5_1_00/); [얼굴 자동 생성 매뉴얼](https://docs.live2d.com/en/cubism-editor-manual/face-auto-edit)). 이 기능들은 모두 결과를 키폼에 구워 넣는 베이스 리그 생성기다. 숙련 리거들이 말하는 "수천 번의 미세 조정"을 대체하지는 못한다 ([VIVERSE](https://news.viverse.com/post/vtuber-rigging-tips-and-tricks-for-beginners-workflow)).

## 에이전트의 에디터 조작은 열렸지만, 공식 경로는 막히고 비공식 경로는 깨지기 쉽다

Claude가 리깅 품질에 기여하려면 두 능력이 필요하다. **(a) 키폼별 워프 제어점·정점을 수치로 조형하는 능력**과 **(b) 렌더 결과를 보고 고치는 피드백 루프**다. 이 두 기준으로 2026년 말 도구들을 정리하면 다음과 같다.

| 도구 | (a) 키폼 조형 | (b) 렌더 피드백 | 대상/형식 | OS·버전 | 라이선스·리스크 |
|---|---|---|---|---|---|
| Cubism 공식 External API (5.4α2, API 1.1.0) | 불가 | 불가 | Cubism | 알파 2026-10-18 만료 | 공식 |
| nana7chi `cubism-mcp` | 불가 | 불가 | Cubism 5.4α | Win/Mac | MIT |
| MurasameCyan 포크 + CubismBridge DLL | 부분(선택 기반) | 부분(스크린샷·영상) | Cubism 5.4.00α2 전용 | Windows | 비공식 DLL 주입 |
| **OranImp cubism53-native-mcp** (93개 도구) | **가능** (`set_form_positions`) | **가능** (`render_png`) | **Cubism 5.3.03/5.3.04 정식판** | Windows x64 | MIT, 비공개 내부 API 사용 |
| StandRig 0.2.0 (13개 도구) | 가능(자체 형식) | 가능(240px) | .srig, moc3 불가 | Node 22+, Win 테스트 | Apache-2.0 |
| Catchlight | 가능성 높음(미확인) | 가능(리뷰 루프) | .clm, moc3 불가 | 크로스플랫폼 | Apache/MIT |
| PSD2Live MCP (180+ 작업) | 절차 파라미터 중심 | — | moc3/cmo3 출력 | — | GPL-3.0/MIT |
| live2d-automation | 불가(목업) | 불가 | GUI 매크로 | Windows | MIT |

공식 External Application Integration API는 `ws://localhost:22033` WebSocket이다. 5.1~5.3 정식판에서는 **파라미터 값 읽기/쓰기만** 된다. 5.4 알파에서 파츠·디포머·파라미터·키 추가/편집이 열렸지만, 워프 제어점이나 아트메시 정점을 쓰는 필드는 없고 렌더·내보내기 기능도 없다 ([cubism-api-bridge NATIVE-API.md](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/NATIVE-API.md)). 게다가 alpha1은 2026-09-14, alpha2는 **2026-10-18에 사용 기한이 끝났다.** 조사 시점까지 베타나 정식 출시는 확인되지 않았으므로, 5.4 편집 API에 의존하는 도구(nana7chi, MurasameCyan)는 **지금 정상적으로 실행할 수 있는 공식 빌드가 없을 가능성이 높다** ([Live2D X alpha2](https://x.com/Live2D/status/2096886203937341784); [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)).

그래서 현재 실질적인 선택지는 **OranImp/cubism53-native-mcp**다. Java Attach로 정식판 Cubism 5.3.03/5.3.04 프로세스 안에 들어가 93개 도구를 노출한다. 워프 생성, PSD 임포트·재임포트, 자동 메시, 키폼 정점 쓰기(`set_form_positions`), 키폼 미러링, 포즈별 정점 평가(`evaluate`), 오프스크린 투명 PNG 렌더(`render_png`, `render_pose_set`), 물리 프레임 시뮬레이션, Glue 쌍 제안, 런타임 패키지 내보내기, 그리고 계획→적용을 하나의 undo 그룹으로 묶는 `edit_batch`를 지원한다. Claude Code용 `.mcp.json` 생성기도 들어 있다 ([OranImp README.en](https://github.com/OranImp/cubism53-native-mcp/blob/HEAD/README.en.md)). Claude가 "키폼을 수치로 밀고, 렌더를 보고, 다시 미는" 루프를 Cubism 안에서 돌릴 수 있는 유일한 경로다. 대가도 있다. `Live2D_Cubism.jar`의 SHA-256 허용 목록에 묶여 있어 **5.3.05나 5.4로 업데이트하면 바로 깨지고**, 문서화되지 않은 내부 기능을 쓰므로 EULA의 리버스 엔지니어링 금지 조항과 긴장 관계에 있다.

Cubism을 쓰지 않는 쪽에서는 **StandRig**가 가장 잘 설계된 에이전트 전용 루프를 제공한다. dry-run → 수치 QA → 커밋 → 최대 포즈 렌더 → 레퍼런스 비교 순서이고, "수치 QA 통과가 시각적 완성을 의미하지 않는다"고 문서에 명시한다 ([AI_OPERATING_GUIDE.md](https://github.com/sayaka-aiart/StandRig/blob/HEAD/AI_OPERATING_GUIDE.md)). 다만 cmo3/moc3를 만들지도 재생하지도 못해 VTube Studio로 바로 가는 길이 없다 ([README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)). 일본의 いのり(@lnkiai)가 X 구독자에게 선공개한 "VTuber制作キット"는 Cubism 없이 Live2D 형식을 생성하고 에이전트로 Cubism도 조작한다고 하지만, 저장소·문서·라이선스가 없어 평가할 수 없다 ([X](https://x.com/lnkiai/status/2126261370513678396)).

## 오픈 에디터 Ayatsuri2D가 Cubism 없는 moc3 경로를 열었지만 생후 7주다

VTube Studio에서 돌아가는 결과물을 Cubism 없이 만들려면 최종 편집·내보내기를 맡을 에디터가 필요하다. 조건을 갖춘 오픈소스는 **Ayatsuri2D**뿐이다. Rust로 작성됐고 **Windows·macOS·Linux**에서 돌아간다. moc3 3.0~5.3과 cmo3(리그 포함), PSD, Krita, Clip Studio 파일을 열 수 있다. moc3 번들(물리·모션·표정 포함)과 cmo3로 내보내며, **VTube Studio가 아직 5.3을 열지 못하기 때문에 기본 내보내기 타깃은 5.0**이다 ([README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)). 자동 메시, 워프/회전 디포머, Glue, physics3.json 읽기/쓰기, 블렌드 셰이프, 표준 파라미터 모델 템플릿, 실험적 본/IK를 갖췄다. Cubism의 External Integration API를 같은 포트(22033)로 흉내 내므로 Cubism용 클라이언트가 그대로 붙고, VTube Studio 플러그인 프로토콜과 자체 확장 엔드포인트도 제공한다 ([CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md); [integration.md](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/docs/integration.md)). 356메시·229디포머·114파라미터 규모의 VTuber 모델을 1.6초에 연다.

성숙도는 낮다. 첫 공개 빌드가 2026-10-12(0.5.1, "베타")이고, 6주 동안 12번 릴리스했다. 0.6.3에서도 cmo3 레이어가 밀리는 버그, 5.3 블렌드 모드를 5.0 타깃으로 쓰는 버그, 워프 보간을 잘못 읽는 버그가 고쳐졌다. 0.6.2 이전에는 새로 만든 물리가 중력 (0,0)으로 내보내져 VTS에서 동작하지 않았다 ([CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)). README도 cmo3는 "Cubism 없이 프로젝트 파일만으로 쓴 것이라 판정은 에디터 몫"이라고 인정한다. 독립 사용자의 VTS 구동 보고는 찾지 못했다. Inochi2D 계열(Inochi Creator 0.8 정체, nijigenerate 1.0 베타의 MCP API, Catchlight)은 스크립팅하기는 더 쉽지만 moc3를 내보내지 못해 VTS로 가는 길이 막혀 있다 ([Inox2D](https://raw.githubusercontent.com/Inochi2D/inox2d/main/README.md); [nijilive](https://raw.githubusercontent.com/nijigenerate/nijilive/main/README.md); [issoh.co.jp](https://www.issoh.co.jp/tech/details/10294/)).

### 라이선스: AI 사용은 허용, 리스크는 리버스 엔지니어링과 "경쟁 소프트웨어" 조항에 있다

Live2D는 2025-03-11 FAQ에서 이용약관 범위 안이라면 **AI 관련 기술을 쓴 콘텐츠와 소재 준비 과정을 제한하지 않는다**고 밝혔다 ([help other_33](https://help.live2d.com/en/other/other_33/)). 상업 이용은 최근 연 매출 **1천만 엔 미만**인 개인·소규모 사업자면 FREE/PRO 모두 가능하고, 그 이상이면 PRO for business가 필요하다. 요금제는 연간 또는 3년 구독제다 ([help](https://help.live2d.com/en/?p=1908)). 리스크는 다른 곳에 있다. Editor EULA는 리버스 엔지니어링·디컴파일을 금지하고, Core 라이선스는 **출력 파일을 경쟁 소프트웨어·미들웨어와 함께 쓰는 것**을 금지한다 ([Editor EULA](https://www.live2d.com/eula/live2D-editor-software-license-agreement_en.html); [Proprietary License](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html)). Live2D는 2025년 1월 Core 라이선스 우회 도구에 DMCA를 실제로 행사한 전례가 있다 ([github/dmca](https://github.com/github/dmca/blob/master/2025/01/2025-01-28-live2d.md)). 이를 파이프라인별로 해석하면 이렇다(법률 자문이 아니라 해석이다). Cubism의 공식 API나 OS 수준 컴퓨터 유즈로 에디터를 조작하는 것을 명시적으로 금지하는 조항은 찾지 못했다. OranImp처럼 내부 클래스에 붙는 방식은 리버스 엔지니어링 조항과 가장 가깝다. Cubism으로 만든 출력물을 Ayatsuri2D 같은 경쟁 도구로 가져가는 것은 "출력 파일" 조항에 걸릴 수 있다. 반대로 Cubism EULA에 동의한 적 없이 PSD2Live나 Ayatsuri2D만으로 moc3를 쓰는 경로는 계약상 구속은 약하지만, 정책적 압박(테이크다운)에 노출될 수 있다.

## 지금 조합 가능한 세 가지 파이프라인과 쇼케이스급 대비 갭

조사 결과를 실제로 연결하면 다음 세 경로가 나온다. 공통 하드웨어는 See-through를 로컬로 돌리기 위한 **NVIDIA GPU 8~16GB VRAM**(예: 16GB급 소비자용 카드, CUDA 12.8. 구체 모델 권장은 본 조사의 출처에 없는 필자 판단)이다. 없으면 ModelScope/HF 데모로 대체한다. Qwen-Image-Layered까지 로컬로 쓰려면 40GB급 메모리가 필요하다.

**경로 A, 빠른 입문(macOS, 약 1시간).** Claude Code + live2d-halfbody-skill 조합이다. 그림을 스킬의 제약에 맞게 재생성·편집한 뒤 See-through를 돌리고 스크립트로 리깅하면 VTS용 반신 moc3가 나온다. 가장 "Claude 중심"이지만 그림 스타일을 스킬에 맞춰야 하고, 원본 그림을 그대로 살리는 방식은 아니다.

**경로 B, Cubism 정식판 중심(Windows x64, 주력 권장).** 순서는 다음과 같다. See-through(+ComfyUI 노드로 좌우·앞뒤 분할) → 사람 또는 Claude가 Qwen-Image-Edit·SDXL 인페인팅으로 눈·입 파츠를 세분화 → **Cubism 5.3.04 + OranImp MCP**로 Claude가 PSD 임포트, 자동 메시, Cubism 내장 자동 디포머·얼굴 XY·3D 표현·흔들림 생성 실행. 단, 내장 자동 기능은 API로 호출할 수 없어 메뉴 명령이나 컴퓨터 유즈가 필요하다. 이어서 Claude가 `set_form_positions` → `render_png` 루프로 키폼을 다듬고 물리를 시뮬레이션한 뒤 런타임 패키지로 내보낸다. Cubism PRO 구독(매출 조건에 따라 FREE 가능)과 Cubism 업데이트 동결이 전제다. 품질 상한이 가장 높은 경로이고, 사람 리거가 같은 cmo3를 이어받아 마감할 수 있다는 장점이 크다.

**경로 C, Cubism 없는 오픈 스택(Windows/macOS/Linux).** See-through → 레이어 이름을 PSD2Live 규칙에 맞게 정리 → **PSD2Live** "Full" 프리셋과 MCP로 자동 리깅해 moc3/cmo3 생성 → **Ayatsuri2D**에서 보정 후 moc3 5.0으로 내보내 VTS에서 검증. 라이선스 비용이 없고 크로스플랫폼이지만, 두 도구 모두 오류 수정이 매주 일어나는 단계라 내보낼 때마다 VTS 실기 검증이 필수다.

아래 갭 표의 "쇼케이스급" 수치는 Ayatsuri2D 벤치마크 모델(356메시·229디포머·114파라미터)과 시장의 파츠 수 할증 구간(50~150+ 파츠)에서 추정한 작업 가설이다 ([Ayatsuri README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md); [lancers](https://www.lancers.jp/menu/detail/192572)).

| 항목 | 쇼케이스급(추정) | 2026년 말 자동화 도달점 | 갭의 성격 |
|---|---|---|---|
| PSD 레이어 | 수백 장, 눈 6~8조각/개, 입안·혀·이빨, 머리카락 다발 | 23~30장(See-through), 입 단일 | 세분화는 반자동, 화풍 통일은 사람 |
| 메시/디포머 | 300+ 메시, 200+ 디포머 계층 | 22레이어·~2천 정점(Bunraku), 절차적 체인(PSD2Live) | 계층 설계 의도 부재 |
| 파라미터 | 100+ (VBridger 입 형태 포함) | 10~24개 표준 ID, 템플릿 27/40개 | 표정·모음 폼 세트 부족 |
| 머리 회전 | 입체적 시차가 있는 넓은 X/Y, 복합 각도 | ±30(스킬), ±45×±30 데모(PSD2Live), 복합 시 찢김(Bunraku) | 3D감 조형은 수작업 키폼 |
| 물리 | 다단 헤어·의상·액세서리 체인, 튜닝된 지연 | 3분절 옆머리, 일반적 흔들림, 워프 전용 AI 흔들림 | "평범함"을 넘는 튜닝 |
| 표정·모션 | 다수의 표정, 손·팔 연동, 쇼케이스 연출 | 깜빡임·웃음·놀람 등 기본 세트 | 연출 판단은 사람 |

현실적 기대치를 세 단계로 정리한다. **입문급**(정면 반신, 머리 ±30, 깜빡임·립싱크, 기본 흔들림)은 경로 A나 C로 **수 시간 안에 Claude가 사실상 혼자 도달할 수 있다.** 3~6만 엔대 저가 커미션과 비슷한 수준이다 ([imitsu](https://imitsu.jp/cost/movie/live2d-price); [coconala](https://coconala.com/services/3913985)). **중급**(세분화된 눈·입, ±30을 넘는 매끈한 회전, 그럴듯한 다단 물리, 표정 몇 종)은 경로 B에서 Claude가 베이스 리그와 반복 조정을 맡고 **사람이 파츠 보정과 키폼 마감에 며칠을 들이면** 도달할 수 있다. 이 사람이 Live2D를 다룰 줄 알아야 한다는 전제다. **쇼케이스급**(明石繆 쇼케이스류, 서구 기준 $2,000~5,000+ 프로 티어 ([Viverse](https://news.viverse.com/post/vtuber-model-pricing-2026)))은 현재 도구 조합으로는 AI 중심으로 도달할 수 없다. 숙련 리거의 수 주 작업이 여전히 본체이고, Claude는 그 리거의 자동화 보조 정도로 기여한다. 한 실무자는 원 이미지 자동화 실험에서 머리 모양 불일치, 어깨 부근 중복 파츠, 눈·입 위치 어긋남이 생겼다고 보고했다 ([note.com/dn0288](https://note.com/dn0288/n/nf89c79d14d27?hl=en)). 입문급에서도 이런 실패를 검수할 사람의 눈은 필요하다.

## Conclusion

이번 조사에서 가장 의외였던 점은, 병목이 "AI가 그림을 못 나눈다"에서 **"AI가 좋은 움직임을 판단하지 못한다"**로 옮겨 갔다는 것이다. 레이어 분해와 에디터 조작이라는 두 장벽은 2026년에 대부분 무너졌다. 남은 갭은 키폼의 미적 조형, 디포머 계층 설계, 물리 튜닝처럼 "어떻게 움직여야 예쁜가"를 판단해야 하는 영역에 몰려 있다. 이것은 도구 부족이 아니라 평가 기준의 문제다. 그래서 다음 도약은 더 큰 생성 모델보다는 **렌더 결과를 쇼케이스 레퍼런스와 비교해 점수를 매기는 시각 평가 루프**에서 나올 가능성이 높다. OranImp의 `render_pose_set`과 StandRig의 레퍼런스 시트가 이미 그 방향의 인프라다.

전략적으로 주의할 점도 있다. 지금 가장 강력한 Cubism 자동화 경로는 비공식 내부 API에 고정되어 있고, 공식 5.4 편집 API는 알파가 끝난 채 공백 상태다. 따라서 시기가 확인되지 않은 Cubism 5.4 정식 출시와 그 약관, Bunraku 코드 공개, Ayatsuri2D의 cmo3 안정화 세 가지가 판도를 바꿀 변수다. 지금 투자한다면 특정 도구에 묶이기보다 **See-through 출력 → 표준 파라미터 ID → cmo3**라는, 어느 경로로도 옮겨 갈 수 있는 중간 산출물 체계를 먼저 갖추는 것이 가장 덜 후회할 선택이다.
