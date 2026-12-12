# media/vsource — 송출 준비된 훈련영상

[ADR 08](../../docs/architecture/08-훈련영상-동기송출-설계.md) 동기 송출용 영상 보관소.

```
media/vsource/<시나리오 id>/*.mp4
```

영상은 **git에 올리지 않는다**(대용량). HuggingFace `backseollgi/MCMOT` 에 **레포 경로 그대로**
(`media/vsource/<site>/<set>/...`) 보관하고 `tools/fetch_assets.sh --rehearsal` 로 받는다.
패키지 정의(`rehearsal.json`·README)는 git 추적.

## `field/` 와의 차이

| | 내용 |
|---|---|
| `field/` | **현장 원본** CCTV (개인정보·대용량) |
| `media/vsource/` | **송출용으로 인코딩·길이 정렬까지 끝낸 준비본** |

## 준비 요건

1. **H.264 baseline** — `tools/rtsp/check_video.sh` 로 확인, 아니면 `encode_video.sh`
2. **같은 순간부터 시작** — 전 채널이 훈련 시작 시점부터 잘려 있어야 한다
3. **길이는 달라도 된다** — 시나리오 단위 사이클로 함께 되감긴다.
   다만 시연용이면 짧은 채널 뒤를 채워 길이를 맞추는 편이 보기 좋다

## 폴더 규칙 — 사이트 / 세트 / 시나리오

```
media/vsource/
  <site>/                  cj (CJ제일제당센터) · aihub (AI Hub) · …
    <set>/                 rehearsal (리허설) · drill (실훈련) · …
      README.md            출처 · 시나리오별 카메라 구성 표 (로컬 전용)
      scenario_NN/         송출 대상 camX.mp4 만
      grid_preview/        몽타주 미리보기 — **송출 금지**
```

- vsource 시나리오 id = `<site>-<set>-NN` (예 `cj-rehearsal-01`) → `data/scenarios/<id>.json`
- RTSP `path` = `<site>_camN` (예 `cj_cam8`). 시나리오가 달라도 같은 cam 번호는 같은 경로 →
  :8900 카메라는 사이트당 한 번만 등록
- **층은 사이트 것을 빌린다** — `cameras[].floor` 에 :8900 ① 맵설정의 층 id(`floor10`).
  도면·구역·출구·경로는 ①에서 관리(CAD 편집기). `floorplan/` 은 패키지가 도면을 직접
  들고 가는 자립 모드(`floors[].image`)에만 쓴다 — 기본은 빌리기.
- CJ **실훈련** 원본(0521)은 `field/encoded/` 에 있다 — 예전 mock 시나리오(`data/scenarios/`)는 2026-08-28 제거, 패키지로 다시 만들려면 `tools/rehearsal_prep.py --scaffold`

## 보관 중인 영상 묶음 (로컬, git 제외)

| 폴더 | 내용 | 출처 |
|---|---|---|
| `cj/rehearsal/` | **CJ제일제당센터 리허설 영상** — 시나리오 14개(`scenario_01`~`14`), 각 4~5캠(cam1~14 조합). 1080p·30fps·h264 baseline·23~33초. `grid_preview/` 14개 별도 | **정본** HF `backseollgi/MCMOT/media/vsource/cj/rehearsal/` (`fetch_assets.sh --rehearsal`) · 원본(High 프로파일) 출처 HF dataset `PIA-SPACE/C-lab/03_scenarios.7z.001` |
| `aihub/rehearsal/` | **AI지원센터(AI hub) 리허설 영상** — 시나리오 9개(`scenario_01`~`09`), 각 5~12캠(액션캠 18대, cam01~18 도면 위치 번호). 1080p·30fps·h264 baseline·32~70초. `grid_preview/` 9개 별도 | **정본** HF `backseollgi/MCMOT/media/vsource/aihub/rehearsal/` (`fetch_assets.sh --rehearsal`) · 원본(High 프로파일) 출처 HF dataset `PIA-SPACE/C-lab-AIHub/03_scenarios` |
| `aihub/drill-1f3f/` | **AI hub 1층+3층 합동 훈련** — 시나리오 25개(`scenario_01`~`14` + `combo_01`~`11`), 343파일·22GB. 정답지 `answers.json` | **정본** HF `backseollgi/MCMOT/media/vsource/aihub/drill-1f3f/` · 원본 출처 `PIA-SPACE/C-lab-AIHub` |
| `cj/drill-1022/` | **CJ 실훈련(2026-10-22) 26대** — 건물 `cjpoc` 17·16·1층, 49파일·12.7GB | **정본** HF `backseollgi/MCMOT/media/vsource/cj/drill-1022/` · 원본 출처 `PIA-SPACE/C-lab-AIHub-2026-10-22` |

> 4개 패키지 영상 587개(42.5GB)가 전부 HF 에 있다(2026-11-24 일치 검증). 재인코딩 전 원본(`_orig_high_profile/`)·
> 원본 다운로드(`_raw/`)·비식별 사본(`_deid/`)은 로컬에 두지 않는다 — 원본은 `PIA-SPACE` 데이터셋(`.env` 의 `HF_TOKEN_PIA`)에 있고
> 비식별 사본은 `tools/deid/deid_video.py` 로 다시 만든다.

상세는 각 폴더의 `README.md` 참조.

## 라벨링·벤치마크용 별도 묶음 — HF dataset `PIA-SPACE/MCMOT_REID_dataset`

위 패키지 3개에서 **실촬영 영상과 정답만** 추려 이 레포 없이 단독으로 받아 쓰게 만든 묶음이다(2026-12-08 업로드, 비공개, `HF_TOKEN_PIA`).
ReID(층 비상구 ↔ 1층 출구에서 같은 사람 찾기)·MCMOT 라벨링과 벤치마크 구성에 쓴다. 이 레포의 실행(:8900)에는 필요 없다.

| 데이터셋 폴더 | 뽑아 온 패키지 | 내용 |
|---|---|---|
| `CJ/` | `cj/drill-1022/` | `scenario_16F.zip`·`scenario_17F.zip`(각 17개 영상, 8.2GB) + 층별 피난 종료 시각·비상구별 인원 정답 |
| `AIhub/rehearsal_3F/` | `aihub/rehearsal/` | `scenario_01`~`09.zip`(2.9GB) + 출구 통과 측정 결과 |
| `AIhub/drill_1F3F/` | `aihub/drill-1f3f/` | `scenario_01`~`14.zip`(15.5GB) + `answers.json` |

- 폴더마다 `README.md`(무엇이고 어디까지 라벨링돼 있나) · `ground_truth.json` · `videos_index.csv`(영상 파일 → 층·출구·유효 구간) · `meta/` · `floorplan/` 이 있다.
- **넣지 않은 것**: 합성본(`combo_01`~`11`, `scenario_10_full`) · CJ `.orig.mp4`(검정 처리 전 원본) · `cj/rehearsal/`(정답 없음).
- 라벨은 **층 단위 시각·출구 단위 인원까지만** 있다. 사람 단위 ID·박스·트랙은 없다.
- 정답을 고치면 이 레포의 `answers.json`·`docs/출구-통과-측정결과.md` 가 정본이므로 여기를 먼저 고치고 데이터셋에 다시 올린다.
