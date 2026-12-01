# Kookmin Campus Autonomous Driving Testbed

> **EN** — HD-map building from a single campus drive (Sonata DN8 test vehicle), a CARLA 0.9.15 + Autoware digital twin of Kookmin University,
> HiP-AD (Bench2Drive) end-to-end model as a 3D detector / driver, risk-constrained residual RL (PPO-Lagrangian) for pop-out & construction scenarios,
> and camera-perception studies on the real vehicle rig. Code comments are in Korean.

국민대학교 캠퍼스를 대상으로 한 자율주행 연구 테스트베드 소스 일체이다.

| 구성 | 위치 | 내용 |
|---|---|---|
| HD 지도 자동 구축 | `sonata/hdmap/`, `sonata/map/tools/`, `sonata/slam/` | 주행 bag → GLIM SLAM → RTK 정합 → 3D 자동 라벨 → RGB 분할 → 벡터 지도 → Lanelet2 → HiP-AD 지도 |
| 시뮬레이션 | `scripts/`, `config/`, `ros/` | CARLA 국민대 월드 로드, Autoware 연동, HiP-AD ROS 2 노드, 돌발 시나리오 |
| HiP-AD 검출기 하네스 | `calib.py`, `hipad_runner.py`, `sweep.py`, `aw_convert.py` | 카메라 리그 변화(조건 A/B)에 따른 단안 3D 검출 실험 |
| 잔차 강화학습 | `rl/` | PID 위 PPO 잔차 + 가림 인지 관측 + 위험 제약(PPO-Lagrangian, RSS cost, 기준 운전 정규화 예산) + 진입 이후 통과 폭 관측·교착 벌점(post); CARLA 폐루프 평가 `rl/carla_rl_eval.py` |
| 인지 실험 (StradVision 4 문제 캠퍼스 판) | `scripts/p1_kookmin.py`, `problem2_probe.py`, `p4_kookmin.py`, `docs/` | 실차 리그 거리 편향·보정, 미학습 물체, 라벨링 정책 |
| 실행 환경 | `docker/`, `docker-compose.yml`, `env/` | CARLA 0.9.15 + ROS 2 Humble/Autoware + HiP-AD venv |

## 빠른 시작
```bash
cp env/.env.example .env
sudo bash docker/install_sysctl.sh
docker compose build sv && docker compose up -d
docker compose exec sv bash
python smoke_test.py --dummy
```
자세한 버전·설치는 [`env/ENVIRONMENT.md`](env/ENVIRONMENT.md), 개발 메모는 [`CLAUDE.md`](CLAUDE.md).

## 데이터·모델 (Hugging Face)
코드 저장소에는 데이터가 없다. 지도·CARLA 월드·실험 로그는 HF dataset, 강화학습 체크포인트는 HF model 저장소에 있다 (`release/upload_hf.sh`).
- 지도는 `~/autoware_data/maps/` 아래에 풀어 두면 `docker-compose.yml` 이 `/root/autoware_data` 로 마운트한다.
- HiP-AD 체크포인트(`hipad_stage2.pth`)는 [HiP-AD 원 저장소](https://github.com/nullmax-vision/HiP-AD) 안내에 따라 받는다.

## 주요 결과 (2026-11-30, 자세한 내용: `sonata/hdmap/paper/kookmin_hdmap_stages.pdf`)
- 잔차 RL: PPO 53.4 % → PPO + occl + rlag 68.2 % 성공률 (8 시나리오, p = 0.002), 충돌 2.3 → 1.6 %. 공사·차로 폐쇄는 미해결.
- 실차 리그 단안 거리: 학습 화각 크롭 + 리그별 1차 보정으로 편향 0.0 %, |오차| 1.9 %.
- 라벨링 정책: Ignore 띠로 라벨러 간 GT↔배경 뒤집힘 9.7 → 0.2 % (지하 주차장).

## 재현 경로 요약
```bash
python3 rl/train_compare.py --algo ppo --seed 0 --steps 1500000 --reward_v 6 --mods occl,rlag   # → rl/runs_v6/ppo+occl+rlag_s0/
python3 rl/summary_ablation.py
python3 rl/diag_fail.py runs_v6/ppo+occl+rlag_s0                    # 공사·폐쇄 실패 원인 분해
python3 scripts/load_kookmin_world.py && python3 rl/carla_rl_eval.py --policies base,ppo+occl+rlag_s0 --eps 5   # CARLA 국민대 3D 폐루프
python3 scripts/p1_kookmin.py --out logs/p1k.csv && python3 scripts/p1_range_correction.py logs/p1k.csv
python3 scripts/p4_kookmin.py --out logs/p4k_garage --road garage --layouts 40
```

## 공개하지 않는 것
원시 주행 bag·카메라 영상(보행자·번호판 개인정보), VWorld API 키(`VWORLD_KEY` 환경변수로 주입), 제3자 체크포인트·문서.

## 라이선스
소스 코드: Apache License 2.0 (`LICENSE`). 지도·실험 데이터(Hugging Face dataset): CC BY 4.0. 강화학습 체크포인트(Hugging Face model): Apache-2.0.
지도 일부는 국토교통부 공간정보 오픈플랫폼(VWorld) 정사영상·수치지도를 참고해 만들었다 (출처: 공간정보 오픈플랫폼 브이월드).
의존 프로젝트는 각자의 라이선스를 따른다: CARLA (MIT, 에셋 CC-BY), Autoware (Apache-2.0), HiP-AD (원 저장소 라이선스, 체크포인트는 포함하지 않음), Stable-Baselines3 (MIT).
스크립트의 절대 경로는 `/home/user/...` 로 바꿔 두었으니 자기 환경에 맞게 고쳐 쓴다.
