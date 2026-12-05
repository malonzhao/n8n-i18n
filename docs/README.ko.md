# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | **한국어** | [ไทย](README.th.md)

편집기 UI가 12개 언어를 추가로 지원하는 [n8n](https://github.com/n8n-io/n8n) 컨테이너 이미지입니다. 각 이미지는 n8n 공식 안정 버전의 소스 코드로 빌드되므로, 같은 버전의 공식 이미지와 똑같이 동작합니다.

> [!NOTE]
> 이 프로젝트는 비공식 커뮤니티 프로젝트이며 n8n GmbH와 아무런 관련이 없고 승인을 받지도 않았습니다. 모든 UI 번역은 대규모 언어 모델을 이용한 기계 번역으로 생성되었고 원어민의 검토를 거치지 않았으므로 일부 표현이 부정확할 수 있습니다. 이 README의 번역도 기계로 생성되었으며, 내용이 다를 경우 영어 버전이 우선합니다.

## 지원 언어

| 언어 | 코드 |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> 언어는 [Ethnologue](https://www.ethnologue.com/) 기준 전 세계 사용자 수(모국어 화자와 제2언어 화자 합계)가 많은 순서로 나열했습니다. 페이지 상단의 언어 링크도 같은 순서를 따릅니다.

영어(`en`)는 n8n에 내장되어 있으며 계속 기본 언어로 사용됩니다.

## 이미지 사용법

`N8N_DEFAULT_LOCALE`에 언어 코드를 지정해 n8n을 시작합니다.

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=ko \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

그런 다음 <http://localhost:5678> 을 엽니다. Docker Compose에서는 같은 이미지와 변수를 설정합니다.

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=ko
```

- `N8N_DEFAULT_LOCALE`를 설정하지 않거나 위 표에 없는 코드를 지정하면 편집기는 영어로 표시됩니다.
- 포트, 실행 사용자, 엔트리포인트, 데이터 디렉터리는 공식 이미지와 같습니다. 기존 배포를 전환하려면 공식 이미지 이름을 `ghcr.io/malonzhao/n8n-i18n`으로 바꾸고 나머지 설정은 그대로 두면 됩니다. 모든 업스트림 버전이 여기에 게시되지는 않으므로 [Releases](https://github.com/malonzhao/n8n-i18n/releases) 페이지에 나열된 버전 태그를 선택하세요.
- 번역 범위는 편집기 UI입니다. 노드와 매개변수 설명처럼 노드 정의에서 오는 텍스트는 영어로 유지됩니다.

## 이미지 태그

| 태그 | 의미 |
| --- | --- |
| `X.Y.Z` | n8n 릴리스 `n8n@X.Y.Z`. 태그는 업스트림 버전에서 `n8n@` 접두사를 뺀 값입니다. |
| `latest` | 이 저장소가 게시한 가장 최신의 업스트림 안정 버전. |

- 모든 태그는 `linux/amd64`와 `linux/arm64` 이미지를 제공합니다.
- 업스트림 안정 버전만 게시됩니다. 사전 릴리스와 이전 버전 라인은 자동으로 빌드되지 않습니다.
- 게시된 버전은 [Releases](https://github.com/malonzhao/n8n-i18n/releases) 페이지에서 확인할 수 있습니다. 프로덕션에서는 버전 태그를 고정해 업그레이드가 원할 때만 일어나도록 하세요.

## 동작 방식

GitHub Actions 파이프라인이 6시간마다 실행되며 네 단계를 차례로 거칩니다.

1. **동기화**: n8n의 최신 안정 버전을 확인하고, 이 저장소의 `n8n` 서브모듈을 해당 릴리스 태그의 커밋으로 옮깁니다. 서브모듈은 이후 단계의 버전 기준이 됩니다.
2. **번역**: 해당 버전의 영어 UI 문구를 추출하고, 새로 추가되었거나 변경된 문구만 각 언어로 번역합니다. 업스트림에서 삭제된 문구는 번역에서도 삭제됩니다. 결과는 `locales/`에 커밋됩니다.
3. **게시**: `n8n@X.Y.Z`처럼 업스트림과 같은 이름의 태그와 GitHub Release를 만듭니다.
4. **빌드**: 해당 버전의 업스트림 소스 코드를 체크아웃하고 i18n overlay를 적용합니다. overlay는 편집기에 작은 부팅 스크립트와 언어 로더를 추가하고 번역을 정적 파일로 포함합니다. 그런 다음 n8n 전체를 컴파일하고 업스트림의 Docker 빌드로 두 아키텍처용 이미지를 패키징합니다.

최신 릴리스가 이미 게시되어 있으면 파이프라인은 첫 단계 후에 종료됩니다. 실행 시 편집기는 서버 설정에서 기본 언어를 읽고 시작 전에 해당 번역을 불러옵니다.

저장소 구성:

- `config.json`: 언어, 언어별 용어집, 번역 설정.
- `scripts/`: 번역 원본 생성, 번역, 결과 병합, overlay 적용을 수행하는 스크립트.
- `overlay/`: overlay가 편집기에 추가하는 파일.
- `locales/`와 `state/`: 언어별 번역과 번역 상태.
- `n8n/`: 서브모듈로 포함된 업스트림 n8n 저장소.
- `.github/workflows/`: 파이프라인과 각 단계. 각 단계는 수동으로도 실행할 수 있습니다.

## 라이선스

n8n은 n8n GmbH가 개발합니다. 그 소스 코드와, 따라서 이를 바탕으로 빌드한 이미지는 업스트림 라이선스인 [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)와 [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md)의 적용을 받습니다. 이미지는 공식 n8n 이미지와 같은 조건으로 사용하세요. "n8n"은 n8n GmbH의 상표이며, 이 프로젝트는 업스트림 소프트웨어를 가리키는 용도로만 이 이름을 사용합니다.
