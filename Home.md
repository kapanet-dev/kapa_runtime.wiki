[학습 허브](https://kapanet-dev.github.io/) · [MCP 설치](https://kapanet-dev.github.io/kapa_mcp/) · [자료 안내](https://kapanet-dev.github.io/resources/)

# kapa_runtime

## 아파트 매매·전월세 자료 찾기

[시장 데이터](https://huggingface.co/datasets/kapanet-dev/kapa-market-data)에서 먼저 사용할 커밋을 선택하세요. 같은 커밋의 `manifests/release.json`에서 지역과 계약월이 수록됐는지 확인합니다. 서울은 먼저 수집한 지역입니다. 전국 세부 지역을 목표로 하지만 판본마다 실제 범위가 다릅니다.

예를 들어 부산 중구 자료를 찾을 때는 지역코드 `26110`, 계약연월, 거래유형을 함께 확인합니다. 해당 구간이 없으면 수집 누락과 실제 거래 없음이 구분될 때까지 판단을 보류하세요.

- 기본 보기에는 선택된 관측본이 들어갑니다. 과거 파일까지 한꺼번에 합치면 같은 거래가 중복될 수 있습니다.
- 매매와 임대차를 분리하고 해제·정정 여부, 주소 공개 수준을 확인하세요.
- 재현하려면 데이터셋 이름, 커밋, 조회일, 지역, 계약월과 필터를 기록하세요.

[사용 가이드](https://github.com/kapanet-dev/kapa_runtime/blob/main/docs/MARKET-DATA-GUIDE.md) · [시장 통계](https://huggingface.co/datasets/kapanet-dev/kapa-market-stats) · [R-ONE 통계](https://huggingface.co/datasets/kapanet-dev/rone-stats)
