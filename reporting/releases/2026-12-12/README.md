# Windows VST3 updates — 2026-12-12

29 additional Windows releases. EQ 2.1.0 and Tube 1.0.1 were published earlier today. Existing prices, product IDs and macOS downloads are preserved.

Source synchronization: SVN r125, 33 projects, 277 explicitly selected paths. Filter Table and unrelated working-copy files are excluded.

| Product | Previous | Released | Change |
| --- | --- | --- | --- |
| TB_Ambient | 1.0.1 | 1.1.0 | 10~100% HUMIDITY로 거리별 고역 공기 흡음을 조절합니다. 기본값 50%에서는 기존 소리를 유지합니다. |
| TB_AudioPlayer | 1.0.0 | 1.0.1 | 같은 샘플레이트의 일반 재생을 블록 단위로 처리해 불필요한 샘플별 연산을 줄였습니다. |
| TB_Center | 1.5.0 | 1.5.1 | 비정상 입력 샘플이 정위·상관도 계산에 남지 않도록 처리했습니다. |
| TB_Compressor | 2.3.0 | 2.3.1 | 오디오 블록을 준비된 크기로 나눠 처리하고 바이패스 복귀 시 드라이 버퍼 재할당을 줄였습니다. |
| TB_DeEsser | 1.1.1 | 1.1.2 | 최신 소스의 공통 프리셋 헤더와 메뉴 디자인을 Windows VST3에 반영했습니다. |
| TB_Disperser | 2.1.0 | 2.1.1 | 고정된 주파수·Pinch·Speed의 계수를 재사용하고 비정상 입력을 차단했습니다. 프리셋 헤더도 갱신했습니다. |
| TB_Distortion | 2.1.0 | 2.1.1 | 프리셋 헤더·메뉴를 정리하고 큰 오디오 블록과 비정상 입력의 처리를 개선했습니다. |
| TB_GeometryReverb | 1.0.1 | 1.0.2 | IR 전환 완료 후 읽기 위치와 바이패스 출력 게인 곡선을 수정했습니다. |
| TB_GrainPhaser | 2.0.1 | 2.1.0 | LOW CUT·HIGH CUT으로 효과 대역을 제한하는 기능을 추가했습니다. 범위 밖은 지연을 맞춘 원음으로 유지합니다. |
| TB_InvertedFlanger | 3.1.0 | 3.1.1 | 호스트 초기화 시 지연·피드백 상태를 초기화하고 지연선 경계와 좌우 탭 계산을 개선했습니다. |
| TB_InvertedPhaser | 4.1.0 | 4.1.1 | 호스트 초기화 시 올패스·피드백·LFO를 초기화하고 고정값의 계수 재계산을 줄였습니다. |
| TB_Limiter | 1.4.0 | 1.5.0 | 측정 구간과 목표 LUFS를 바탕으로 입력 게인을 제안하는 기능을 추가했습니다. 제안값은 사용자가 직접 적용합니다. |
| TB_Louder | 1.1.0 | 1.1.1 | 최신 소스의 공통 프리셋 헤더와 메뉴 디자인을 Windows VST3에 반영했습니다. |
| TB_MultiBandCompressor | 2.1.0 | 2.2.0 | 여섯 밴드에 FOLLOW를 추가했습니다. 평균 RMS 변화에 따라 임계값이 기준값의 ±12 dB 범위에서 움직입니다. |
| TB_NoiseRemover | 3.1.1 | 3.1.2 | 음성 모델·게이트·바이패스를 같은 블록 크기로 처리하고 사용하지 않는 미터 집계를 생략했습니다. |
| TB_ParallelReverb | 3.3.1 | 3.3.2 | 큰 오디오 블록과 바이패스 전환을 준비된 크기로 분할하고 콜백 중 버퍼 재할당을 줄였습니다. |
| TB_PitchShifter | 3.1.0 | 3.1.1 | 스펙트럼 변환과 원음 지연선에 비정상 입력이 남지 않도록 수정했습니다. |
| TB_Recorder | 1.0.1 | 1.0.2 | 현재 소스 기준으로 Windows VST3를 다시 빌드하고 배포 버전·메타데이터를 정렬했습니다. |
| TB_Resonator | 1.2.0 | 1.2.1 | 비정상 입력을 차단하고 음높이·Body·Memory가 고정된 구간의 모드 재계산을 줄였습니다. |
| TB_RingModulation | 1.2.0 | 1.2.1 | 비정상 입력을 차단하고 관련 값이 바뀌는 구간에만 계수를 갱신합니다. |
| TB_Scrambler | 3.1.0 | 3.1.1 | 입력의 비정상 값을 차단하고 FFT 대역 매핑의 불필요한 재생성을 줄였습니다. 공통 프리셋 헤더를 반영했습니다. |
| TB_Shimmer | 2.1.1 | 2.2.0 | SPRAY SCALE로 새 그레인의 음정을 지정 음계에 맞추는 기능을 추가했습니다. |
| TB_SpectralTransientShaper | 1.5.1 | 1.5.2 | 동기 처리 경로의 불필요한 메모리 할당을 없애고 공통 프리셋 UI를 반영했습니다. |
| TB_SubLow | 1.4.0 | 1.4.1 | 최신 소스의 공통 프리셋 헤더와 메뉴 디자인을 Windows VST3에 반영했습니다. |
| TB_Tape | 1.0.1 | 1.1.0 | STOP TIME과 START TIME에 DAW 템포를 따르는 12단계 음표 동기화를 추가했습니다. |
| TB_Tune | 2.2.1 | 2.2.2 | 비정상 입력을 차단하고 호스트 초기화 시 지연선과 복귀 페이드를 함께 초기화합니다. |
| TB_Vocoder | 3.0.1 | 3.1.0 | 대역 연결 MATRIX, 최대 100밴드, 2~10차 필터와 구간별 캐리어 공진 조절을 추가했습니다. 기존 제품 식별자와 자동화 ID를 유지합니다. |
| TB_Volume | 1.3.1 | 1.3.2 | 리미터의 릴리스 계수와 누적 이득 정밀도를 높이고 이동평균 계산을 개선했습니다. |
| TB_XYZPanner | 1.5.1 | 1.6.0 | 최대 16개 점의 3차원 PATH를 1~16마디로 반복하는 기능을 추가하고 x64 HRTF 계산을 최적화했습니다. |

## Verification and limits

Each final bundle passed VST3 rendering at 44.1, 48 and 96 kHz with no non-finite output. Its host contract matches the previously tested current-source build apart from the version. ZIP integrity and the packaged module hash were checked, and each installer was built from that same bundle. Remote assets and catalog hashes are verified after publication.

Total: 87 render combinations, 6,066 parameter set/get cases, and 485 state-parameter comparisons. The Ring optional-profile failure described below is not counted as a passing profile test.

Default-render comparison against the earlier tested current-source builds: 29/29 bit-identical; maximum absolute sample difference 0. This is not an all-preset or listening test.

Filter Table is not released: its existing current-source regression executable reported 96 checks and 25 failures, including response-shape errors. The public 3.0.0 entry remains unchanged. Doppler and Engine Simulator retain their documented public-release HOLD status; Unity LUFS Meter is a separate Unity-format project, not a catalog VST3 product. Retired products remain excluded.

Ring Modulation has an existing optional host-profile mismatch: its profile covers 6 programs while the runtime exposes 40. The same profile failure was present before this update; metadata, text, set/get and state checks are evaluated separately and the full snapshot is compared against the baseline.

Manual DAW listening, installer execution, code signing and macOS/AU builds are not covered. Earlier measurements observed real-time budget overruns for Pitch Shifter and Parallel Reverb at some 192 kHz/small-block settings. The Vocoder 100-band/10th-order maximum load remains unmeasured. Existing sessions are readable, but new Ambient states and newly added Tape/Shimmer/Grain Phaser settings are not guaranteed to reopen in older versions.
