# Vantiq + CCTV 인프라 사이징 기준서

> **공공 분야 제안용 v2.0**
>
> 본 기준서는 Vantiq 공식 문서(Private Cloud – Customer Managed Prerequisites Rev 1.8, 2024.11), 벤치마크 실측 데이터, 해외 실전 프로젝트 운영 데이터를 종합하여 작성되었습니다. 실제 프로젝트 적용 시에는 PoC를 통한 실측 검증을 권장합니다.

---

## 목차

- [1. 사이징 산출 방법](#1-사이징-산출-방법)
  - [1.1 산출 원칙](#11-산출-원칙)
  - [1.2 Step 1 — 카메라당 메시지 발생률 결정](#12-step-1--카메라당-메시지-발생률-결정)
  - [1.3 Step 2 — 총 Throughput 계산](#13-step-2--총-throughput-계산)
  - [1.4 Step 3 — 총 vCPU 수 계산](#14-step-3--총-vcpu-수-계산)
  - [1.5 Step 4 — 총 메모리 계산](#15-step-4--총-메모리-계산)
- [2. 공공 분야 사이징 레퍼런스 테이블](#2-공공-분야-사이징-레퍼런스-테이블)
  - [2.1 프로파일 A — 이벤트 감지형](#21-프로파일-a--이벤트-감지형-1-evtseccamera)
  - [2.2 프로파일 B — 혼합형](#22-프로파일-b--혼합형-7-evtseccamera)
  - [2.3 프로파일 C — 상시 다중분석형](#23-프로파일-c--상시-다중분석형-30-evtseccamera)
  - [2.4 프로파일 간 비교](#24-프로파일-간-비교)
- [3. 공공 분야 제안을 위한 기준 테이블](#3-공공-분야-제안을-위한-기준-테이블)
  - [3.1 핵심 구성 요소](#31-핵심-구성-요소)
  - [3.2 환경당 기본 단위](#32-환경당-기본-단위)
  - [3.3 공유 인프라](#33-공유-인프라)
  - [3.4 전체 인프라 사이징 기준표](#34-전체-인프라-사이징-기준표)
  - [3.5 총 VM 산출표](#35-총-vm-산출표)
  - [3.6 스토리지 요구사항](#36-스토리지-요구사항)
  - [3.7 확장 옵션](#37-확장-옵션)
  - [3.8 실전 검증](#38-실전-검증)
  - [3.9 기준서 주석](#39-기준서-주석-견적서-필수-병기-사항)
- [4. 제안 준비 가이드](#4-제안-준비-가이드)
  - [4.1 고객 확인 필수 질문 (Questionnaires)](#41-고객-확인-필수-질문-questionnaires)
  - [4.2 필수 인프라 요건 체크리스트](#42-필수-인프라-요건-체크리스트)
  - [4.3 사이징 산출 체크리스트](#43-사이징-산출-체크리스트)
  - [4.4 산출 예시](#44-산출-예시)
- [부록 A: 사이징 근거 데이터 요약](#부록-a-사이징-근거-데이터-요약)
- [부록 B: Vantiq 인증 IaaS 인프라](#부록-b-vantiq-인증-iaas-인프라)

---

## 1. 사이징 산출 방법

### 1.1 산출 원칙

Vantiq 인프라 규모는 **"카메라 대수"가 아니라 "초당 총 이벤트 처리량(msg/sec)"**에 의해 결정됩니다. 동일한 카메라 1,000대라도 적용하는 AI 모델의 종류·수·전송 빈도에 따라 필요한 인프라가 수십 배 달라질 수 있습니다.

Vantiq 플랫폼은 영상 스트리밍이나 디코딩을 수행하지 않습니다. AI/VMS 서버에서 영상을 분석한 뒤 생성된 **메타데이터/이벤트 메시지를 실시간으로 수신·처리·오케스트레이션**하는 것이 Vantiq의 역할이며, 이 메시지 처리량이 사이징의 본질입니다.

### 1.2 Step 1 — 카메라당 메시지 발생률 결정

카메라에 적용되는 AI 모델은 크게 **상시 스트리밍형**과 **이벤트 감지형** 두 가지로 나뉩니다. 상시 스트리밍형은 카메라가 동작하는 동안 매초 수 회씩 끊임없이 메타데이터를 전송하며, 이벤트 감지형은 이상 상황이 발생했을 때에만 메시지를 전송합니다.

해외 대규모 스마트시티 프로젝트 실측 데이터에 따르면, 전체 이벤트의 97%는 상시 스트리밍형 AI 모델(People Counting, 안면인식 등)에서 발생했습니다. 사이징은 사실상 상시분석형 모델의 유무와 적용 범위에 의해 결정됩니다.

#### AI 모델별 이벤트 발생률 참고 (실전 프로젝트 실측 기반)

| AI 모델 | 카메라당 evt/sec | 이벤트 성격 | 실측 비중 |
|:---|:---:|:---:|:---:|
| People Counting / Characteristics | 5.0 | 상시 스트리밍 | 72.7% |
| 안면인식 | 5.0 | 상시 스트리밍 | 24.2% |
| License Plate Detection | 1.0 | 준상시 | 2.9% |
| Unattended Items | 0.01 | 이벤트 감지 | 0.1% |
| Illegal Parking / Wrong Way | 0.01 | 이벤트 감지 | < 0.1% |
| Fire / Theft / Fight | ≈ 0 | 이벤트 감지 | ≈ 0% |
| Car Incident / Object Dropped | 0.001 | 이벤트 감지 | ≈ 0% |

#### 이벤트 프로파일 정의

이 데이터를 바탕으로, 공공 사업에서 발생하는 대표적인 AI 모델 조합을 **3가지 프로파일**로 정의합니다.

| 프로파일 | 카메라당 평균 evt/sec | 설명 | AI 모델 조합 예시 | 레퍼런스 |
|:---|:---:|:---|:---|:---|
| **A. 이벤트 감지형** | **~1** | 이상 상황 감지 시에만 전송 | 침입감지, 화재감지, 배회감지, 싸움감지 등 | 실측 이벤트형 모델 (evt ≈ 0~0.01) |
| **B. 혼합형** | **~7** | 상시분석 1~2개 + 이벤트형 다수 | People Counting + 화재/도난/싸움 + 번호판 인식 | 해외 대규모 스마트시티 (가중평균 6.9) |
| **C. 상시 다중분석형** | **~30** | 다중 AI가 매초 상시 전송 | 밀집도 + 인구흐름 + 객체추적 + 안면인식 + 행동분석 | 해외 스마트빌딩 (10~30/AI × 5개 AI) |

### 1.3 Step 2 — 총 Throughput 계산

AI 모델별 적용 카메라 수와 해당 모델의 evt/sec을 곱하여 합산합니다.

총 msg/sec = Σ (AI 모델별 적용 카메라 수 × 해당 모델의 evt/sec)


프로파일이 확정된 경우 간이 산출도 가능합니다.

총 msg/sec = 카메라 총 수 × 프로파일별 카메라당 평균 evt/sec


**산출 예시 (정밀 방식, 카메라 1,500대급 혼합형 프로젝트)**

| AI 모델 | 카메라 수 | evt/sec | 소계 |
|:---|---:|---:|---:|
| People Counting | 1,500대 | × 5.0 | 7,500 |
| 안면인식 | 500대 | × 5.0 | 2,500 |
| License Plate | 300대 | × 1.0 | 300 |
| 기타 이벤트형 | — | — | ≈ 20 |
| **총합** | | | **10,320 msg/sec** |



### 1.4 Step 3 — 총 vCPU 수 계산

필요 Vantiq vCPU = 총 msg/sec ÷ 500


vCPU당 500 msg/sec은 아래 데이터 소스를 종합하여 도출한 보수적이면서 실전 검증된 기준값입니다.

| 데이터 소스 | vCPU당 처리량 | 성격 |
|:---|:---:|:---|
| Vantiq 공식 문서 (Co-founder 저술) | ~1,000 msg/sec | 이론 최대값 |
| Vantiq 본사 벤치마크 (2vCPU/4GB, Enrichment+필터+전달) | ~400 msg/sec | 실험 실측 |
| 해외 대규모 스마트시티 Production 역산 (18 vCPU → ~10,600 msg/sec) | ~590 msg/sec | 실전 운영 |
| 해외 스마트빌딩 (1,300+ 센서, 7개 AI) | — (정성 확인) | 실전 운영 |

단순 이벤트 라우팅만 수행하는 경우 vCPU당 처리량이 이보다 높을 수 있으며, 복합 룰 엔진·다중 DB 조회·외부 시스템 연동이 추가되면 낮아질 수 있습니다.

**산출 예시**

10,320 ÷ 500 = 20.6 → 18~24 vCPU (3노드 클러스터)


### 1.5 Step 4 — 총 메모리 계산

필요 Vantiq Memory = Vantiq vCPU × 2~4 GB


Vantiq 본사 벤치마크에서 vCPU : Memory = 1 : 2 (2vCPU/4GB, 4vCPU/8GB) 비율이 확인되었으며, 해외 대규모 프로젝트 Production에서는 1:2.7 (6vCPU/16GB)로 배정된 사례가 있습니다. 기본적으로 vCPU당 최소 2GB, 처리 복잡도가 높은 경우 4GB까지 배정합니다.

MongoDB는 **memory-optimized** 노드를 사용하며, Vantiq 대비 높은 메모리를 배정합니다. Vantiq 공식 문서 기준 MongoDB 최소 사양은 2vCPU/16GB이며, 인메모리 캐시(WiredTiger)에 의존하므로 자주 조회되는 데이터셋이 메모리에 올라갈 수 있어야 합니다.

---

## 2. 공공 분야 사이징 레퍼런스 테이블

### 2.1 프로파일 A — 이벤트 감지형 (~1 evt/sec/camera)

일반적인 공공 관제 CCTV 사업에 해당합니다. AI 서버에서 침입·화재·배회 등 이상 감지 시에만 이벤트를 전송하는 구성입니다.

| 카메라 수 | 총 msg/sec | 필요 vCPU | 권장 등급 | Vantiq 스펙 | MongoDB 스펙 |
|:---:|:---:|:---:|:---:|:---|:---|
| 100대 | 100 | 1 | PoC | 2vCPU/4GB ×1 | 2vCPU/16GB ×1 |
| 500대 | 500 | 1 | Small | 4vCPU/8GB ×1 | 4vCPU/16GB ×1 |
| 2,000대 | 2,000 | 4 | Small | 4vCPU/8GB ×1 | 4vCPU/16GB ×1 |
| 5,000대 | 5,000 | 10 | Medium | 4vCPU/8GB ×3 | 4vCPU/16GB ×3 |
| 10,000대 | 10,000 | 20 | Large | 6vCPU/16GB ×3 | 4vCPU/32GB ×3 |
| 20,000대 | 20,000 | 40 | Enterprise+ | 분산 Edge+Cloud | 분산 구성 |

### 2.2 프로파일 B — 혼합형 (~7 evt/sec/camera)

상시분석 1~2개(People Counting, 안면인식 등) + 이벤트 감지형 다수를 조합한 구성입니다.

| 카메라 수 | 총 msg/sec | 필요 vCPU | 권장 등급 | Vantiq 스펙 | MongoDB 스펙 |
|:---:|:---:|:---:|:---:|:---|:---|
| 50대 | 350 | 1 | PoC | 2vCPU/4GB ×1 | 2vCPU/16GB ×1 |
| 140대 | 980 | 2 | PoC~Small | 2~4vCPU ×1 | 2~4vCPU/16GB ×1 |
| 285대 | 2,000 | 4 | Small | 4vCPU/8GB ×1 | 4vCPU/16GB ×1 |
| 850대 | 6,000 | 12 | Medium | 4vCPU/8GB ×3 | 4vCPU/16GB ×3 |
| **1,500대** | **~10,500** | **21** | **Large** | **6vCPU/16GB ×3** | **4vCPU/32GB ×3** |
| 1,700대 | 12,000 | 24 | Enterprise | 8vCPU/32GB ×3 | 8vCPU/64GB ×3 |
| 2,800대+ | 20,000+ | 40+ | Enterprise+ | 분산 Edge+Cloud | 분산 구성 |

> **Note:** 1,500대 행은 해외 대규모 스마트시티 프로젝트(1,500대급, ~10,600 msg/sec, 18 vCPU)에서 실전 검증된 구간입니다.

### 2.3 프로파일 C — 상시 다중분석형 (~30 evt/sec/camera)

밀집도·인구흐름·객체추적·안면인식·행동분석 등 다중 AI가 매초 상시 메타데이터를 전송하는 구성입니다.

| 카메라 수 | 총 msg/sec | 필요 vCPU | 권장 등급 | Vantiq 스펙 | MongoDB 스펙 |
|:---:|:---:|:---:|:---:|:---|:---|
| 30대 | 900 | 2 | PoC | 2vCPU/4GB ×1 | 2vCPU/16GB ×1 |
| 66대 | 2,000 | 4 | Small | 4vCPU/8GB ×1 | 4vCPU/16GB ×1 |
| 200대 | 6,000 | 12 | Medium | 4vCPU/8GB ×3 | 4vCPU/16GB ×3 |
| 300대 | 9,000 | 18 | Large | 6vCPU/16GB ×3 | 4vCPU/32GB ×3 |
| 400대 | 12,000 | 24 | Enterprise | 8vCPU/32GB ×3 | 8vCPU/64GB ×3 |
| 660대+ | 20,000+ | 40+ | Enterprise+ | 분산 Edge+Cloud | 분산 구성 |

### 2.4 프로파일 간 비교

동일한 인프라(4vCPU/8GB ×3 클러스터, Medium 등급)에서의 수용 능력:

| 프로파일 | 카메라당 evt/sec | 수용 CCTV 대수 |
|:---|:---:|:---:|
| A. 이벤트 감지형 | ~1 | **~6,000대** |
| B. 혼합형 | ~7 | **~850대** |
| C. 상시 다중분석형 | ~30 | **~200대** |

> **동일 인프라에서 프로파일에 따라 카메라 수용량이 최대 30배 차이가 납니다.**

---

## 3. 공공 분야 제안을 위한 기준 테이블

### 3.1 핵심 구성 요소

Vantiq 플랫폼은 아래 구성 요소로 운영되며, 각 컴포넌트는 역할에 따라 **compute-optimized, memory-optimized, general-purpose** 노드 타입으로 구분됩니다.

| 구성 요소 | 역할 | 노드 타입 |
|:---|:---|:---|
| **Vantiq Server** | 실시간 이벤트 수신·처리·오케스트레이션 | compute-optimized |
| **Metrics Collector** | Vantiq 성능 지표 수집·집계 | compute-optimized |
| **MongoDB** | 이벤트 데이터 저장·조회·Enrichment | memory-optimized |
| **Monitoring Server (InfluxDB)** | 시계열 모니터링 데이터 저장 (Grafana 백엔드) | memory-optimized |
| **Keycloak + PostgreSQL** | 사용자 인증/인가 | general-purpose |

### 3.2 환경당 기본 단위

각 운영 환경(Production, Dev, Test)은 아래 구성을 1세트로 합니다.

#### Development 구성 (PoC / Small)

| 구성 요소 | 노드 수 | 노드 타입 | 최소 스펙 (AWS 예시) | 스토리지 |
|:---|:---:|:---|:---|:---|
| Vantiq Server | 1 | compute-optimized | 2vCPU/4GB (c6i.large) | 40GB |
| MongoDB Server | 1 | memory-optimized | 2vCPU/16GB (r6i.large) | 40GB + 200GB |
| Monitoring Server (InfluxDB) | 1 | memory-optimized | 2vCPU/16GB (r6i.large) | 40GB + 50GB |
| Keycloak Server (optional) | 1 | general-purpose | 2vCPU/8GB (m6i.large) | 40GB |
| **소계** | **3~4** | — | — | — |

> - Keycloak 노드에 MySQL, Nginx, Grafana가 함께 배포됩니다.
> - 단일 노드 구성은 내결함성이 없으며, 데이터 복제가 없으므로 **정기적 DB 백업이 필수**입니다.

#### Production 구성 (Medium ~ Enterprise)

| 구성 요소 | 노드 수 | 노드 타입 | 최소 스펙 (AWS 예시) | 스토리지 (노드당) |
|:---|:---:|:---|:---|:---|
| Vantiq Cluster | 3 | compute-optimized | 2vCPU/4GB (c6i.large) | 40GB |
| Metrics Collector | 1 | compute-optimized | 2vCPU/4GB (c6i.large) | 40GB |
| MongoDB Cluster | 3 | memory-optimized | 2vCPU/16GB (r6i.large) | 40GB + 500GB |
| Monitoring Server (InfluxDB) | 1 | memory-optimized | 2vCPU/16GB (r6i.large) | 40GB + 150GB |
| Keycloak Cluster | 3 | general-purpose | 2vCPU/8GB (m6i.large) | 40GB |
| **소계** | **11** | — | — | — |

> - Keycloak 노드에 MySQL, Nginx, Grafana가 함께 배포됩니다.
> - Vantiq, MongoDB, Keycloak 클러스터는 **3개 가용영역(AZ)에 분산 배치**해야 합니다.
> - 상기 스펙은 Vantiq 공식 문서(PC-CM Prerequisites Rev 1.8) 기준 **최소 사양**이며, 처리량 요건에 따라 상향합니다.

### 3.3 공유 인프라

Production 클러스터 구성(Medium 이상)에서는 K8s 운영 방식에 따라 공유 인프라가 추가됩니다.

#### 관리형 K8s 사용 시 (AWS EKS / Azure AKS / OCI OKE)

Keycloak 클러스터와 Monitoring Server는 Production 환경의 11 VM에 이미 포함되어 있으므로, 별도 공유 인프라 VM이 추가되지 않습니다. K8s Control Plane은 클라우드 서비스가 관리합니다.

#### 자체 관리형 K8s 사용 시 (Rancher 등)

| 구성 요소 | 노드 수 | 스펙 | 역할 |
|:---|:---:|:---|:---|
| K8s Control Plane (Rancher) | 3 | 2vCPU/4GB | K8s 클러스터 관리 |
| **소계** | **+3** | — | **자체관리형에서만 추가** |

### 3.4 전체 인프라 사이징 기준표

| 등급 | Vantiq Server | MongoDB | Monitoring (InfluxDB) | Metrics Collector | Keycloak | 총 Vantiq vCPU | 처리 용량 (msg/sec) | 프로파일 A (~1) | 프로파일 B (~7) | 프로파일 C (~30) | 환경당 VM | 구성 |
|:---|:---|:---|:---|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **PoC** | 2vCPU/4GB ×1 | 2vCPU/16GB ×1 | 2vCPU/16GB ×1 | — | 2vCPU/8GB ×1 (opt.) | 2 | ~1,000 | ~1,000대 | ~140대 | ~33대 | 3~4 | 단일 노드 |
| **Small** | 4vCPU/8GB ×1 | 4vCPU/16GB ×1 | 2vCPU/16GB ×1 | — | 2vCPU/8GB ×1 (opt.) | 4 | ~2,000 | ~2,000대 | ~285대 | ~66대 | 3~4 | 단일 노드 |
| **Medium** | 4vCPU/8GB ×3 | 4vCPU/16GB ×3 | 4vCPU/16GB ×1 | 4vCPU/8GB ×1 | 2vCPU/8GB ×3 | 12 | ~6,000 | ~6,000대 | ~850대 | ~200대 | 11 | K8s 클러스터 |
| **Large** | 6vCPU/16GB ×3 | 4vCPU/32GB ×3 | 4vCPU/32GB ×1 | 4vCPU/8GB ×1 | 2vCPU/8GB ×3 | 18 | ~9,000 | ~9,000대 | ~1,300대 | ~300대 | 11 | K8s 클러스터 |
| **Enterprise** | 8vCPU/32GB ×3 | 8vCPU/64GB ×3 | 4vCPU/32GB ×1 | 4vCPU/8GB ×1 | 2vCPU/8GB ×3 | 24 | ~12,000 | ~12,000대 | ~1,700대 | ~400대 | 11 | K8s 클러스터 |
| **Enterprise+** | 분산 Edge+Cloud | 분산 구성 | 환경별 1 | 환경별 1 | 클러스터 | 40+ | ~20,000+ | 20,000대+ | ~2,800대+ | ~660대+ | 11+ | 분산 아키텍처 |

### 3.5 총 VM 산출표

#### 관리형 K8s 사용 시 (EKS / AKS / OKE)

| 등급 | Production | Dev | Test | **총 VM** |
|:---|:---:|:---:|:---:|:---:|
| **PoC** | 3~4 | — | — | **3~4** |
| **Small** | 3~4 | — | — | **3~4** |
| **Medium (Prod only)** | 11 | — | — | **11** |
| **Large (Prod+Dev)** | 11 | 4 | — | **15** |
| **Large (Prod+Dev+Test)** | 11 | 4 | 4 | **19** |
| **Enterprise** | 11+ | 4+ | 4+ | **19+** |

> Dev/Test 환경은 Development 구성(4 VM)을 적용하여 비용을 절감할 수 있습니다.

#### 자체 관리형 K8s 사용 시 (Rancher 등)

| 등급 | Production | Dev | Test | K8s Control Plane | **총 VM** |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Medium (Prod only)** | 11 | — | — | +3 | **14** |
| **Large (Prod+Dev)** | 11 | 4 | — | +3 | **18** |
| **Large (Prod+Dev+Test)** | 11 | 4 | 4 | +3 | **22** |
| **Enterprise** | 11+ | 4+ | 4+ | +3 | **22+** |

### 3.6 스토리지 요구사항

| 구성 요소 | Development (PoC/Small) | Production (Medium~Enterprise) | 비고 |
|:---|:---:|:---:|:---|
| 각 VM 로컬 스토리지 | 40GB/노드 | 40GB/노드 | OS + 소프트웨어 설치 |
| MongoDB | 200GB | 500GB/노드 | Persistent Volume 필수 |
| Monitoring (InfluxDB) | 50GB | 150GB | Persistent Volume 필수 |

> **Important:** 스토리지는 Kubernetes Persistent Volume으로 제공되어야 하며, 특정 VM에 고정되지 않고 클러스터 내 어떤 노드에도 바인딩 가능한 클라우드 볼륨이어야 합니다.

### 3.7 확장 옵션

프로젝트 요건에 따라 다음 노드가 추가될 수 있습니다.

| 옵션 | 노드 수 | 스펙 (AWS 예시) | 적용 조건 |
|:---|:---:|:---|:---|
| **Org Compute** | 1+ | 4vCPU/16GB (m6i.xlarge) | Isolated Organizations, Service Connectors, Generative AI 기능 사용 시 |
| **Vision Analytics (GPU)** | 2 | GPU 노드 (g3s.xlarge 등) | Vantiq 자체 Vision Analytics 기능 사용 시 |
| **MongoDB 이중 클러스터** | +3 (memory-optimized) | 4vCPU/32GB (r6i.xlarge) | R1.29+, 공공 서비스 제공 시 Customer/System DB 분리 |

### 3.8 실전 검증

```text
해외 대규모 스마트시티 프로젝트 실제 구성

[Production]
  Vantiq ×3 + MongoDB ×3 + Metrics ×1 + Monitoring ×1 + Keycloak ×3 = 11

[Dev]
  Vantiq ×1 + MongoDB ×1 + Monitoring ×1 + Keycloak ×1 = 4

[Test]
  Vantiq ×1 + MongoDB ×1 + Monitoring ×1 + Keycloak ×1 = 4

[K8s Control Plane]
  Rancher ×3 (자체관리형) = 3

[총합]
  11 + 4 + 4 + 3 = 22 VM
  (관리형 K8s 사용 시: 11 + 4 + 4 = 19 VM)

[프로젝트 정보]
  카메라     : 1,500대급 (프로파일 B 혼합형)
  총 이벤트  : ~10,600 msg/sec
  Prod vCPU  : 18 vCPU → vCPU당 ~590 msg/sec
  기준표 등급 : Large ✓
```



### 3.9 기준서 주석 (견적서 필수 병기 사항)

1. 본 기준의 CCTV 연동 규모는 AI/VMS 서버에서 생성된 메타데이터/이벤트의 실시간 오케스트레이션 처리를 의미합니다. 영상 스트리밍·디코딩·AI 영상분석은 별도 VMS/AI 서버에서 수행되며 본 사이징에 포함되지 않습니다.

2. vCPU당 500 msg/sec 기준은 Vantiq 공식 문서, 벤치마크 실측, 해외 대규모 프로젝트 실전 구성을 종합한 안전 기준입니다. 단순 이벤트 라우팅만 수행할 경우 더 높을 수 있으며, 복합 룰 엔진·다중 DB 조회·외부 시스템 연동이 추가되면 낮아질 수 있습니다.

3. Medium 이상은 Kubernetes 기반 3노드 클러스터 구성이며, Vantiq·MongoDB·Keycloak 클러스터는 **3개 가용영역(AZ)에 분산 배치**해야 합니다. 관리형 K8s(EKS/AKS/OKE) 사용 시 K8s Control Plane은 클라우드가 관리하므로 별도 VM이 불필요합니다. 자체관리형 K8s 사용 시 Control Plane 노드 3대가 추가됩니다.

4. MongoDB는 memory-optimized 노드를 사용하며, 최소 사양은 2vCPU/16GB입니다(Vantiq 공식 PC-CM Prerequisites 기준). 스토리지는 Kubernetes Persistent Volume으로 제공되어야 하며, 클러스터 내 어떤 노드에도 바인딩 가능한 클라우드 볼륨이어야 합니다.

5. 프로파일은 고객과 협의하여 확정해야 합니다. 동일 카메라 대수라도 적용 AI 모델 조합에 따라 필요 인프라가 **수십 배** 달라질 수 있습니다.

6. MQTT Broker, AI/VMS 영상분석 서버, 네트워크 장비는 별도 산정입니다.

7. Enterprise+ 규모는 단일 클러스터 확장이 아닌 Vantiq Edge-Cloud 분산 아키텍처를 적용하며, 별도 아키텍처 설계가 필요합니다.

---

## 4. 제안 준비 가이드

### 4.1 고객 확인 필수 질문 (Questionnaires)

사이징 확정 전 발주처에 반드시 확인해야 할 항목입니다. 이 질문들의 답에 따라 동일한 카메라 대수라도 필요 인프라가 크게 달라집니다.

#### Q1. AI 분석 모델 구성

> "CCTV에 어떤 AI 분석을 적용할 예정입니까? 카메라 1대당 몇 개의 AI 알고리즘을 적용합니까?"

*확인 목적: 프로파일 A/B/C 결정의 핵심 변수*

#### Q2. 이벤트 전송 방식

> "AI 분석 결과를 이상 감지 시에만 전송합니까, 아니면 매초 상시 전송합니까? 예를 들어 People Counting이나 밀집도 분석처럼 상시 데이터를 보내는 모델이 포함됩니까?"

*확인 목적: 상시 스트리밍형 모델 유무 — 사이징에 가장 큰 영향*

#### Q3. 안면인식 포함 여부

> "안면인식이 포함됩니까? 포함된다면 전체 카메라 중 몇 대에 적용됩니까?"

*확인 목적: 안면인식은 카메라당 5 evt/sec의 상시 부하를 발생시키며, 적용 범위에 따라 전체 이벤트량이 크게 변동*

#### Q4. 처리 복잡도

> "Vantiq에서 수행할 처리는 어느 수준입니까? 단순 수집/표출입니까, 아니면 복합 룰 엔진·다중 DB 조회·외부 시스템 연동이 포함됩니까?"

*확인 목적: vCPU당 처리량 보정 (단순 처리 시 500 이상, 복합 처리 시 500 이하)*

#### Q5. 개발/테스트 환경

> "운영(Production) 환경 외에 개발(Dev)·테스트(Test) 환경이 별도로 필요합니까?"

*확인 목적: 환경 수에 따라 총 VM이 증가 (Production 11 VM + Dev/Test 환경당 4 VM)*

#### Q6. 구축 단계

> "전체 카메라를 한 번에 구축합니까, 아니면 Phase별로 나누어 구축합니까?"

*확인 목적: Phase별 확장 시 초기 사이징과 확장 계획을 분리하여 제안*

#### Q7. K8s 운영 방식

> "관리형 Kubernetes 서비스(AWS EKS, Azure AKS, OCI OKE 등)를 사용합니까, 아니면 자체 관리형 K8s(Rancher 등)를 운영합니까?"

*확인 목적: 자체관리형 시 K8s Control Plane 노드 3대 추가 필요*

#### Q8. 인프라 환경

> "퍼블릭 클라우드(AWS/Azure/OCI)를 사용합니까, 아니면 온프레미스 또는 프라이빗 클라우드를 사용합니까?"

*확인 목적: 인증된 IaaS(AWS EKS/Azure AKS/OCI OKE) 외의 환경에서는 추가 Professional Services가 필요할 수 있음*

### 4.2 필수 인프라 요건 체크리스트

Vantiq 플랫폼 배포 전 아래 인프라 요건이 충족되어야 합니다.

| # | 항목 | 설명 | 필수 여부 |
|:---:|:---|:---|:---:|
| 1 | **Kubernetes** | 버전 1.28 이상. Docker Hub, Quay, GCR 등 외부 레지스트리 접근 가능. Network Policy 지원 필수 | 필수 |
| 2 | **SMTP Server** | 이메일 발송용. 호스트명, 포트, 인증 정보 필요 | 필수 |
| 3 | **도메인 네임 + DNS** | Vantiq 배포 도메인 FQDN. CNAME 레코드 등록 필요 | 필수 |
| 4 | **SSL 인증서** | FQDN에 대한 SSL 인증서 + RSA 개인키. cert-manager(Let's Encrypt) 사용 가능 | 필수 |
| 5 | **Persistent Volumes** | 클라우드 볼륨 기반 동적 할당 지원. 특정 VM에 고정되지 않는 스토리지 | 필수 |
| 6 | **Pod Log Collection** | 로그 수집 시스템 (CloudWatch, Azure Monitor 등) | 필수 |
| 7 | **PostgreSQL DB** | Keycloak 사용 시 `keycloak` DB 생성 필요 | Keycloak 사용 시 |
| 8 | **Load Balancer** | L4(TCP) 로드밸런서, SSL Passthrough 지원, 클러스터 내외부 접근 가능 | 필수 |
| 9 | **Outbound Internet** | 외부 레지스트리 접근 불가 시 Private Registry 구성 필요 (업데이트 시마다 이미지 동기화) | 필수 |

### 4.3 사이징 산출 체크리스트

사이징을 산출할 때 아래 순서를 따릅니다.

1. **Step 1)** Q1~Q3 답변을 바탕으로 AI 모델별 적용 카메라 수와 evt/sec을 정리합니다. 정밀 산출이 어려우면 프로파일 A/B/C 중 가장 가까운 것을 선택합니다.

2. **Step 2)** 총 msg/sec을 계산합니다. (모델별 합산 또는 프로파일 × 카메라 수)

3. **Step 3)** 총 msg/sec ÷ 500 = 필요 Vantiq vCPU를 산출합니다.

4. **Step 4)** 기준표에서 해당 등급을 선정하고, Vantiq + MongoDB + Monitoring + Metrics Collector + Keycloak 스펙을 결정합니다.

5. **Step 5)** Q5 답변에 따라 환경 수(Prod/Dev/Test)를 결정합니다. Dev/Test는 Development 구성(4 VM)을 적용합니다.

6. **Step 6)** Q7 답변에 따라 자체관리형 K8s인 경우 Control Plane 노드 3대를 추가합니다.

7. **Step 7)** 총 VM 수를 산출합니다: `Production(11) + Dev/Test(4 × 환경 수) + K8s CP(자체관리형 시 3)`

8. **Step 8)** 스토리지 요구사항을 산출합니다. ([3.6 스토리지 요구사항](#36-스토리지-요구사항) 참조)

9. **Step 9)** 필수 인프라 요건 체크리스트([4.2](#42-필수-인프라-요건-체크리스트))를 확인합니다.

### 4.4 산출 예시

**예시: 공공 관제 CCTV 800대, People Counting + 이벤트형 AI, Prod+Dev, 관리형 K8s**

#### Step 1) AI 모델 정리

| AI 모델 | 카메라 수 | evt/sec | 소계 |
|:---|---:|---:|---:|
| People Counting | 800대 | × 5.0 | 4,000 |
| 침입감지 | 800대 | × 0.01 | 8 |
| 화재감지 | 800대 | × 0 | 0 |

#### Step 2) 총 Throughput

| 항목 | 값 |
|:---|---:|
| **총 msg/sec** | **4,008** |

#### Step 3) 필요 vCPU

| 항목 | 값 |
|:---|:---|
| 산출 | 4,008 ÷ 500 = 8.0 |
| **적용** | **12 vCPU (3노드 클러스터)** |

#### Step 4) 등급 선정: Medium

| 구성 요소 | 스펙 | 노드 타입 |
|:---|:---|:---|
| Vantiq | 4vCPU/8GB ×3 | compute-optimized |
| Metrics Collector | 4vCPU/8GB ×1 | compute-optimized |
| MongoDB | 4vCPU/16GB ×3 | memory-optimized |
| Monitoring (InfluxDB) | 4vCPU/16GB ×1 | memory-optimized |
| Keycloak | 2vCPU/8GB ×3 | general-purpose |
| **Production 환경당** | | **11 VM** |

#### Step 5~7) 환경 및 총 VM 산출

| 환경 | VM 수 | 비고 |
|:---|---:|:---|
| Production | 11 | Medium 등급 |
| Dev | 4 | Development 구성 |
| K8s Control Plane | 0 | 관리형 K8s 사용 |
| **총 VM** | **15** | |

#### Step 8) 스토리지 산출

| 구성 요소 | 용량 | 비고 |
|:---|---:|:---|
| Prod MongoDB | 500GB × 3노드 = 1,500GB | Persistent Volume |
| Prod Monitoring | 150GB | Persistent Volume |
| Dev MongoDB | 200GB | Persistent Volume |
| Dev Monitoring | 50GB | Persistent Volume |
| 전 노드 로컬 | 40GB × 15 = 600GB | OS + 설치 |

#### Step 9) 필수 인프라 요건 확인

| 항목 | 상태 |
|:---|:---:|
| Kubernetes 1.28+ | ✓ |
| SMTP Server | ✓ |
| 도메인 네임 + DNS/SSL | ✓ |
| Persistent Volumes | ✓ |
| Pod Log Collection | ✓ |


---

## 부록 A: 사이징 근거 데이터 요약

| 근거 | 출처 | vCPU당 처리량 | 검증 수준 |
|:---|:---|:---:|:---|
| Vantiq 공식 아키텍처 문서 | Vantiq Co-founder 저술 | ~1,000 msg/sec (이론) | 공식 문서 |
| Vantiq 본사 벤치마크 | Vantiq Performance Sizing | ~400 msg/sec (실측) | 실험 |
| 해외 대규모 스마트시티 Production | 1,500대급, 프로파일 B | ~590 msg/sec (역산) | 실전 운영 |
| 해외 스마트빌딩 | 1,300+ 센서/카메라, 프로파일 C | — (정성 확인) | 실전 운영 |
| **종합 안전 기준** | **상기 4개 소스 종합** | **500 msg/sec** | **본 기준서 적용값** |

## 부록 B: Vantiq 인증 IaaS 인프라

| IaaS | 관리형 K8s 서비스 |
|:---|:---|
| AWS | EKS (Elastic Kubernetes Service) |
| Azure | AKS (Azure Kubernetes Service) |
| OCI | OKE (Container Engine for Kubernetes) |

상기 인증 IaaS 외의 환경(온프레미스, 프라이빗 클라우드 등)에서는 Kubernetes 1.28 이상을 지원해야 하며, 인프라 편차에 따라 Vantiq Professional Services의 추가 지원이 필요할 수 있습니다.

비인증 환경에서의 주요 고려사항:

- 외부 레지스트리 접근 불가 시 Private Registry 구성 (업데이트 시마다 이미지 동기화 필요)
- Load Balancer L4(TCP) / SSL Passthrough 지원 확인
- Kubernetes Network Policy 적용 여부 (미지원 시 Calico 등 별도 구성)
- Kubelet read-only 포트(10255) 활성화 필요

---

> *본 기준서는 Vantiq 공식 문서(Private Cloud – Customer Managed Prerequisites Rev 1.8, 2024.11), 벤치마크 실측 데이터, 해외 실전 프로젝트 운영 데이터를 종합하여 작성되었습니다. 실제 프로젝트 적용 시에는 PoC를 통한 실측 검증을 권장합니다.*

