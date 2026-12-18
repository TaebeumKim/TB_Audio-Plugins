# Windows VST3 and TB Hub · 2026-12-19

[All 37 plug-ins](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugin-windows-updates-2026-12-19) · [TB Hub 1.3.22](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/hub-windows-v1.3.22) · [SHA-256 for all 75 files](windows-manifest.csv)

37 Windows x64 VST3 plug-ins, including 35 updates. Use TB Hub or the individual installers below. Each ZIP contains a complete VST3 bundle.

- Geometry Reverb reduces CPU use with smaller FFT blocks while retaining zero reported latency.
- Center recovers correctly after lookahead changes during playback. Convolusion fixes a hang when unloading after opening its editor.
- XYZ Panner adds editable motion paths and 11 controls while retaining the 11 existing VST3 parameter IDs. The factory bank now contains 47 presets.
- Volume fixes the limiter transition into host bypass. Inverted Flanger and Inverted Phaser report their tails. Noise Remover indicates when its voice model is unavailable.
- Ring Modulation now lists all 40 factory presets in its host profile.
- The remaining updates simplify processing and remove unused code and assets.

Blender 1.1.0 and Filter Table 3.0.0 use their existing public packages. The initial Filter Table candidate failed 25 of 96 checks and was excluded from this batch. The [separate 3.0.1 update](filter-table.md) resolves those failures. Prices, product IDs and macOS downloads are unchanged.

All 37 packages passed host loading, 8,281 parameter set/get cases in total, state restoration and rendering at 44.1, 48 and 96 kHz. The default test renders of all 35 updates matched the previous releases. TB Hub staged all 37 ZIPs and rejected a one-byte change in each ZIP and in the Hub installer. No system installation or DAW listening test was performed.

Windows Hub 1.3.22 verifies the catalog signature before using download links and SHA-256 checksums. Windows Authenticode signatures are absent, so Windows may warn about the publisher. Use the official GitHub release for the initial Hub installation.

## Independent verification

Check the public key against a previously trusted copy. Its SHA-256 fingerprint over DER SubjectPublicKeyInfo is `a31b3bb05d57f79fb033194332d62b08badf87b45356bc8ea9747dc87ed6f50b`. Run these commands at the root of the release checkout. Keep the catalog bytes unchanged. The signed JSON includes hashes for the Windows ZIPs, standalone installers and Hub setup.

```sh
openssl dgst -sha256 -verify catalog-public.pem -signature catalog.json.sig catalog.json
openssl dgst -sha256 Hub/TB_GeometryReverb.zip
```

Compare the second result with the corresponding SHA-256 in the verified catalog. The test verifies the downloaded file before installation.

| Product | Previous | Windows | Set/get cases | Changes |
|---|---|---|---:|---|
| TB Ambient | 1.1.0 | 1.1.1 | 27 | 파라미터 전환을 부드럽게 만드는 처리 코드를 통합했습니다. |
| TB AudioPlayer | 1.0.1 | 1.0.2 | 4 | 사용하지 않는 프리셋 구조와 템플릿을 정리했습니다. |
| TB Blender | 1.1.0 | 1.1.0 | 235 | 기존 공개 버전 유지 |
| TB Center | 1.5.1 | 1.5.2 | 66 | 재생 중 Lookahead나 프리셋을 바꾼 뒤 소리가 계속 꺼지는 문제를 수정했습니다. |
| TB Colorizer | 3.0.1 | 3.0.2 | 12 | 필터 계수 계산을 통합하고 사용하지 않는 리소스를 정리했습니다. |
| TB Compressor | 2.3.1 | 2.3.2 | 96 | 기존에 사용하지 않는 압축 엔진 두 개와 미사용 코드를 정리했습니다. |
| TB Convolusion | 1.0.0 | 1.0.1 | 80 | 편집기를 연 뒤 플러그인을 제거할 때 호스트가 멈출 수 있는 문제를 수정했습니다. |
| TB De-Esser | 1.1.2 | 1.1.3 | 12 | 사용하지 않는 내부 함수를 정리했습니다. |
| TB Delay | 1.2.3 | 1.2.4 | 245 | 박자 계산과 상태 초기화를 통합하고 사용하지 않는 미터 코드를 정리했습니다. |
| TB Disperser | 2.1.1 | 2.1.2 | 64 | 각 단계의 극점 계산을 통합하고 사용하지 않는 화면 코드를 정리했습니다. |
| TB Distortion | 2.1.1 | 2.1.2 | 139 | 필터 설정을 한곳에 모으고 이전 구현을 정리했습니다. |
| TB EQ | 2.1.0 | 2.1.1 | 1325 | 세 곳에 나뉘어 있던 원음 지연 처리를 하나로 통합했습니다. |
| TB Exciter | 1.4.0 | 1.4.1 | 17 | 사용하지 않는 내부 상수를 정리했습니다. |
| TB Filter Table | 3.0.0 | 3.0.0 | 201 | 기존 공개 버전 유지 |
| TB Geometry Reverb | 1.0.2 | 1.0.3 | 71 | 초기 반사 처리의 FFT 크기를 줄여 작은 버퍼에서 CPU 부하를 낮췄습니다. 보고 지연은 0샘플입니다. |
| TB Grain Phaser | 2.1.0 | 2.1.1 | 20 | 사용하지 않는 타이머 값과 템플릿을 정리했습니다. |
| TB Inverted Flanger | 3.1.1 | 3.1.2 | 25 | Mix, Feedback, Color, Depth 자동화 전환을 부드럽게 하고 잔향 길이를 호스트에 알립니다. |
| TB Inverted Phaser | 4.1.1 | 4.1.2 | 50 | 호스트에 잔향 길이를 알리고 파라미터 등록 코드를 정리했습니다. |
| TB Limiter | 1.5.0 | 1.5.1 | 63 | 사용하지 않는 이전 앱 코드를 정리했습니다. |
| TB Louder | 1.1.1 | 1.1.2 | 47 | 사용하지 않는 내부 함수를 정리했습니다. |
| TB Multiband Compressor | 2.2.0 | 2.2.1 | 345 | 파라미터 표시와 값 해석, 인접 밴드 탐색 코드를 통합했습니다. |
| TB Noise Remover | 3.1.2 | 3.1.3 | 29 | 음성 모델을 사용할 수 없는 경우 안내를 표시합니다. |
| TB Parallel Reverb | 3.3.2 | 3.3.3 | 121 | 세 리버브 엔진에서 반복되던 지연, 스무딩, 음색 필터 처리를 통합했습니다. |
| TB Pitch Shifter | 3.1.1 | 3.1.2 | 48 | 포먼트 곡선 계산을 통합하고 중복 키 처리를 정리했습니다. |
| TB Recorder | 1.0.2 | 1.0.3 | 17 | 사용하지 않는 템플릿을 정리했습니다. |
| TB Resonator | 1.2.1 | 1.2.2 | 57 | 화면과 엔진에서 사용하는 음색 이름 목록을 통합했습니다. |
| TB Ring Modulation | 1.2.1 | 1.2.2 | 53 | 호스트용 프리셋 목록을 실제 팩토리 프리셋 40개와 일치시켰습니다. 미사용 템플릿과 내부 함수를 정리했습니다. |
| TB Scrambler | 3.1.1 | 3.1.2 | 23 | 사용하지 않는 색상과 내부 함수를 정리했습니다. |
| TB Shimmer | 2.2.0 | 2.2.1 | 152 | 입자별 보이스 선택 로직을 통합하고 화면 코드를 정리했습니다. |
| TB Spectral Transient Shaper | 1.5.2 | 1.5.3 | 143 | 버튼 그리기 동작을 통합하고 쓰이지 않는 계산 코드를 정리했습니다. |
| TB SubLow | 1.4.1 | 1.4.2 | 32 | 시험용 엔진을 제품 코드에서 분리하고 프리셋 관련 코드를 정리했습니다. |
| TB Tape | 1.1.0 | 1.1.1 | 44 | 사용하지 않는 템플릿과 변경 카운터를 정리했습니다. |
| TB Tube | 1.0.1 | 1.0.2 | 69 | 사용하지 않는 그리기 코드를 정리하고 컨트롤 처리 방식을 통합했습니다. |
| TB Tune | 2.2.2 | 2.2.3 | 39 | 음정 검출에 쓰이는 주기 탐색 코드를 통합했습니다. |
| TB Vocoder | 3.1.0 | 3.1.1 | 4246 | 밴드 초기화와 상태 복사 코드를 정리했습니다. |
| TB Volume | 1.3.2 | 1.3.3 | 7 | 호스트 바이패스가 켜질 때 리미터에 남은 1 ms 구간의 소리가 튀는 문제를 수정했습니다. |
| TB XYZ Panner | 1.6.0 | 1.6.1 | 57 | 경로 편집과 트리거, 도플러, 거리 감쇠 제어를 추가했습니다. 편집 가능한 경로 20개를 포함해 프리셋 47개를 제공합니다. |
| TB Hub | 1.3.21 | 1.3.22 | — | 카탈로그 서명을 검증하고 사용자가 동의한 경우에만 검증된 다운로드를 집계합니다. |
