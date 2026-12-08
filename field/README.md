# field/ — CJ제일제당센터 화재대피훈련 영상

2025-05-21 실제 화재대피훈련 CCTV. **수집분은 지상 1층(1F)·16층(16F)** (15F 아님).

> ⚠️ **실제 재실자 영상(개인정보)** — git·공개 저장소 금지. 영상은 `.gitignore`로 차단하고
> 이 README 만 git 에 둔다. 영상은 비공개 HF `backseollgi/MCMOT/field/**` 에 있다 —
> `bash tools/fetch_assets.sh --field` 로 받는다.

## 폴더 구조 (원본 / 송출용 분리)
```
field/
  raw/       원본 그대로 (아카이브 + 원본을 직접 RTSP로 쏠 케이스용)
    1F/*.avi  · 16F/*.avi  (+ 카메라별 미리보기 .jpg)
  encoded/   RTSP 송출용 H.264 baseline mp4 (WebRTC/mediamtx 호환, 재인코딩본)
    1F/*.mp4  · 16F/*.mp4
```
- **raw = 원본 보존/원본 송출**, **encoded = 상시 릴레이 송출**. 둘을 분리 관리.

## 원본 정보 (raw/, 각 ≈180초)
| 층 | 카메라(원본명) | 코덱 | 해상도 | fps |
|----|------|------|--------|-----|
| 1F | 서측게이트 | H.264 | 1920×1080 | 30 |
| 1F | 동측_비상구 | H.264 | 1920×1080 | 30 |
| 1F | 서측_비상구 | H.264 | 1920×1080 | 30 |
| 16F | 동측_비상구 | H.264 | 1920×1080 | 60 |
| 16F | 서측_비상구 | H.264 | 1920×1080 | 60 |
| 16F | 동 / 서 / 남 / 북 | **MSMPEG4v3** | 1280×720 | 30 |
- encoded/ 는 위를 전부 H.264 baseline·yuv420p·30fps·무음(mp4)으로 통일(MSMPEG4v3·60fps 정규화).

## RTSP 릴레이 송출 (pm2, `-c copy` — 재인코딩 없음)
`tools/rtsp/field_relay.sh` 가 encoded mp4를 mediamtx(:8554)로 무한 루프 송출.
실측 **채널당 ~1% CPU**(9채널 합 8.7%). 송출 주소 = `rtsp://<이서버IP>:8554/<스트림>`.

| 층 | 카메라 | 스트림 이름 | URL |
|----|------|------|-----|
| 1F | 서측게이트 | `field_1f_gate_w` | rtsp://localhost:8554/field_1f_gate_w |
| 1F | 동측 비상구 | `field_1f_exit_e` | rtsp://localhost:8554/field_1f_exit_e |
| 1F | 서측 비상구 | `field_1f_exit_w` | rtsp://localhost:8554/field_1f_exit_w |
| 16F | 동 | `field_16f_e` | rtsp://localhost:8554/field_16f_e |
| 16F | 서 | `field_16f_w` | rtsp://localhost:8554/field_16f_w |
| 16F | 남 | `field_16f_s` | rtsp://localhost:8554/field_16f_s |
| 16F | 북 | `field_16f_n` | rtsp://localhost:8554/field_16f_n |
| 16F | 동측 비상구 | `field_16f_exit_e` | rtsp://localhost:8554/field_16f_exit_e |
| 16F | 서측 비상구 | `field_16f_exit_w` | rtsp://localhost:8554/field_16f_exit_w |

### 제어
> 지금은 레포 루트 **`ecosystem.config.js`** 가 이 9채널을 한 번에 등록한다
> (`pm2 start ecosystem.config.js` — `field/encoded/**` 를 읽어 자동 구성). 아래는 손으로 다룰 때의 명령.

```bash
pm2 list | grep field_          # 상태
pm2 stop field_16f_e            # 특정 스트림 중지 / start / restart
pm2 delete all --silent; pm2 save   # (주의) 전체 정리
# 재등록:
for f in field/encoded/1F/*.mp4 field/encoded/16F/*.mp4; do
  n=$(basename "$f" .mp4)
  pm2 start tools/rtsp/field_relay.sh --name "$n" -- "$(realpath "$f")" "$n"
done; pm2 save
```
- 원본을 그대로 쏘려면 encoded 대신 `raw/…/*.avi` 로 같은 방식(단, MSMPEG4v3는 RTSP 페이로드 비표준이라 H.264 원본만 권장).
- :8900 등록 = 운영 뷰 ② 카메라 등록·매핑에서 위 URL을 해당 층(1F=floor3, 16F=신규)에 매핑.
