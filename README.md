# 빙하 스튜디오 · BINGHA

실시간 3D 얼음 조형 쇼케이스. Three.js r169 + 후처리(UnrealBloom) + Web Audio로 만들었고, 이미지·영상 파일 없이 코드만으로 돌아갑니다.

- 라이브: https://suhoggh-png.github.io/bingha-3d/
- 씬: `01 SCULPTURE` 거대 얼음 조형 · `02 CORE` 껍질 분리와 결정 코어 · `03 ARCHIVE` 오브제 3점(클릭 시 프로젝트 패널) · `04 MASTERPIECE` 하나로 모인 코어 + 문의 모달
- 조작: 스크롤 · 우측 씬 번호 · 하단 pill · 키보드 1~4 / ↑↓ · 3D 오브제 드래그 회전 · 오브제 클릭
- 사운드: 좌하단 `Sound : OFF` 토글 (Web Audio로 합성한 앰비언트 패드 + 바람 + 크리스탈 벨)

## 비주얼 구성

- **조형**: 고해상도 구체(최대 188×136 = 약 2.6만 정점)에 3D 심플렉스 fBm · 도메인 워프 변위 → 라플라시안 스무딩 5회 → 매끈한 법선 재계산. 각진 로우폴리나 와이어프레임은 쓰지 않습니다.
- **재질**: `MeshPhysicalMaterial` — transmission 0.86, ior 1.48, thickness 2.6, clearcoat 1.0, iridescence, dispersion, 감쇠색(attenuation) + 미세 노멀맵.
- **환경**: 스튜디오 소프트박스·정면 크리스프 스트립·천장 링 라이트로 만든 HDR 스타일 씬을 PMREM(σ 0.035)으로 구워 표면에 반사·굴절을 맺히게 함.
- **무대**: 동심원 텍스처의 원형 플랫폼, 접지 그림자, 빛 웅덩이, 도는 반사광 링, 안개 레이어, 눈가루 파티클.
- **후처리**: `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass`(ACES 톤매핑).

## 성능

- DPR 상한 1.75(모바일 1.5), 모바일은 지오메트리·파티클·전송 해상도를 축소.
- 90프레임 평균이 28ms를 넘으면 해상도를 자동으로 낮춥니다.
- `?s=0~3`으로 특정 씬에서 바로 시작할 수 있습니다.
