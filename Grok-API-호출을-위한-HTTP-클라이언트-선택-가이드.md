# Grok API 호출을 위한 HTTP 클라이언트 선택 가이드

## 목차
1. [기본 개념](#기본-개념)
2. [HTTP 클라이언트 도구](#http-클라이언트-도구)
3. [WebClient](#webclient)
4. [RestTemplate](#resttemplate)
5. [WebFlux](#webflux)
6. [프로젝트 요구사항에 따른 선택 기준](#프로젝트-요구사항에-따른-선택-기준)
7. [실전 사용 예시](#실전-사용-예시)

## 기본 개념

### Grok API 호출이란?
Grok API 호출은 xAI의 Grok 모델(예: `grok-2-vision-1212`)을 통해 등기부등본 이미지나 텍스트 데이터를 분석하여 JSON 형식의 요약 데이터를 얻는 작업입니다. HTTP POST 요청을 사용하며, JSON 본문(프롬프트, Base64 이미지)과 인증 헤더(`Authorization: Bearer YOUR_API_KEY`)를 포함합니다.

### Spring에서의 HTTP 클라이언트
Spring 애플리케이션에서 외부 API 호출을 위해 주로 사용되는 도구는 다음과 같습니다:
- **WebClient**: Spring WebFlux의 비동기, 논블록킹 HTTP 클라이언트.
- **RestTemplate**: Spring의 동기, 블록킹 HTTP 클라이언트.
- **WebFlux**: 반응형 프로그래밍 프레임워크로, `WebClient`를 포함.

### 선택 고려사항
- **동기 vs 비동기**: 단일 요청인지, 대량/병렬 요청인지.
- **프로젝트 규모**: 소규모 프로토타입인지, 대규모 프로덕션인지.
- **유지보수**: 최신 Spring 프레임워크와의 호환성.
- **성능**: 요청 처리 속도 및 스레드 효율성.
- **학습 곡선**: 팀의 반응형 프로그래밍 경험.

## HTTP 클라이언트 도구

Spring에서 Grok API 호출에 사용할 수 있는 주요 도구는 다음과 같습니다.

### 도구 비교 표

| 도구 | 동기/비동기 | 프레임워크 | 주요 용도 | 학습 곡선 | 유지보수 |
|------|-------------|------------|-----------|-----------|----------|
| `WebClient` | 비동기 (동기 가능) | Spring WebFlux | 현대적, 확장성 있는 API 호출 | 중간 (Reactor 필요) | 최신, 적극 권장 |
| `RestTemplate` | 동기 | Spring Web | 간단한 동기 API 호출 | 낮음 | 제한적 (유지보수 감소) |
| `WebFlux` | 비동기 | Spring WebFlux | 반응형 애플리케이션 전체 | 높음 | 최신, 복잡 |

## WebClient

### 설명
`WebClient`는 Spring WebFlux에서 제공하는 비동기, 논블록킹 HTTP 클라이언트입니다. Reactor의 `Mono`와 `Flux`를 사용하여 반응형 프로그래밍을 지원하며, 동기 호출도 가능합니다.

### 장점
- **비동기/논블록킹**: 스레드 효율성이 높아 대규모 동시 요청에 적합.
- **최신 표준**: Spring 5 이상에서 `RestTemplate`의 후속으로 권장.
- **유연한 API**: 체인 방식으로 요청, 응답, 에러 처리 구성.
- **기능 풍부**: 재시도, 타임아웃, 스트리밍 지원.
- **Spring Boot 통합**: Spring Boot 2.x/3.x에서 기본 지원.

### 단점
- Reactor와 반응형 프로그래밍 학습 필요.
- 간단한 단일 요청에서 약간 복잡할 수 있음.

### Grok API에 적합성
- 단일 또는 다중 Grok API 호출 모두 처리 가능.
- JSON 요청/응답 및 Base64 이미지 전송에 적합.
- 확장성(예: 병렬 이미지 처리)과 유지보수에 유리.

## RestTemplate

### 설명
`RestTemplate`는 Spring의 전통적인 동기, 블록킹 HTTP 클라이언트입니다. 간단한 HTTP 요청에 적합하며, 직관적인 API를 제공합니다.

### 장점
- **간단한 사용**: 초보자도 쉽게 구현 가능.
- **동기 처리**: 코드가 직선적이고 디버깅 용이.
- **Spring 통합**: Spring 3.x부터 지원, 기존 프로젝트에서 널리 사용.

### 단점
- **블록킹**: 스레드당 요청 처리로 대규모 요청에서 비효율적.
- **제한된 유지보수**: Spring 팀이 `WebClient`로 전환 권장.
- **기능 부족**: 비동기, 스트리밍, 재시도 미지원.

### Grok API에 적합성
- 소규모 프로젝트나 프로토타입에서 단일 Grok API 호출에 적합.
- 복잡한 비동기 처리나 확장성이 필요 없는 경우 간단히 구현 가능.

## WebFlux

### 설명
Spring WebFlux는 반응형 프로그래밍 프레임워크로, `WebClient`를 포함합니다. 전체 애플리케이션을 비동기, 논블록킹 방식으로 설계할 때 사용됩니다.

### 장점
- **반응형 아키텍처**: 대규모 트래픽, 이벤트 기반 처리에 적합.
- **확장성**: 고성능, 스트리밍 데이터 처리 가능.
- **WebClient 포함**: WebFlux 사용 시 `WebClient` 활용.

### 단점
- **복잡성**: Reactive Streams와 Reactor에 대한 이해 필요.
- **오버헤드**: 단순 API 호출에는 불필요한 스택.
- **디버깅 어려움**: 비동기 코드의 디버깅이 복잡.

### Grok API에 적합성
- Grok API 호출 자체만으로는 WebFlux 전체가 필요하지 않음.
- 애플리케이션 전체가 반응형(예: 실시간 데이터 처리)인 경우 적합.
- 단일 API 호출에는 `WebClient`만 사용 권장.

## 프로젝트 요구사항에 따른 선택 기준

프로젝트 특성에 따라 적합한 도구를 선택하는 기준은 다음과 같습니다.

### 1. 소규모 프로젝트 또는 프로토타입
- **추천**: `RestTemplate`
- **이유**: 간단한 동기 호출로 빠르게 구현 가능. 학습 곡선 낮음.
- **예시 시나리오**: 단일 Grok API 호출로 등기부등본 분석 결과를 테스트.

### 2. 대규모 프로젝트 또는 확장성 필요
- **추천**: `WebClient`
- **이유**: 비동기/논블록킹으로 대량 요청(예: 다중 이미지 처리) 처리 가능. Spring의 최신 표준.
- **예시 시나리오**: 수백 개의 등기부등본 이미지를 병렬로 분석.

### 3. 반응형 아키텍처
- **추천**: `WebFlux` + `WebClient`
- **이유**: 애플리케이션 전체가 반응형(예: 실시간 데이터 처리, 이벤트 기반)인 경우 적합.
- **예시 시나리오**: Grok API 결과를 실시간 스트리밍으로 클라이언트에 전달.

## 실전 사용 예시

### WebClient로 Grok API 호출
`WebClient`를 사용해 등기부등본 이미지를 Grok API로 전송하고, JSON 응답을 `PropertySummaryDTO`로 파싱합니다.

```java
package com.example.controller;

import com.example.dto.ChatCompletionDTO;
import com.example.dto.PropertySummaryDTO;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;

@RestController
public class PropertyController {
    private final WebClient webClient;

    public PropertyController(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
            .baseUrl("https://api.x.ai/v1/chat/completions")
            .defaultHeader("Authorization", "Bearer YOUR_API_KEY")
            .build();
    }

    @PostMapping("/analyze-property")
    public Mono<PropertySummaryDTO> analyzeProperty(@RequestBody String base64Image) {
        String requestBody = String.format(
            "{\"model\":\"grok-2-vision-1212\",\"messages\":[{\"role\":\"user\",\"content\":[{\"type\":\"text\",\"text\":\"등기부등본 문서를 분석하여 소유권 및 권리 변동 내역을 요약하되, 결과를 JSON 형식으로 반환해주세요. JSON 구조는 다음과 같아야 합니다:\\n{\\n  \\\"owner\\\": {\\n    \\\"name\\\": \\\"소유자 이름\\\",\\n    \\\"address\\\": \\\"소유자 주소\\\",\\n    \\\"registration_date\\\": \\\"등기일자\\\",\\n    \\\"registration_number\\\": \\\"등기접수번호\\\"\\n  },\\n  \\\"ownership_history\\\": [\\n    {\\n      \\\"name\\\": \\\"과거 소유자 이름\\\",\\n      \\\"address\\\": \\\"과거 소유자 주소\\\",\\n      \\\"registration_date\\\": \\\"등기일자\\\",\\n      \\\"registration_number\\\": \\\"등기접수번호\\\",\\n      \\\"note\\\": \\\"비고\\\"\\n    }\\n  ],\\n  \\\"mortgage\\\": {\\n    \\\"bank\\\": \\\"은행 이름\\\",\\n    \\\"amount\\\": \\\"설정금액\\\",\\n    \\\"date\\\": \\\"설정일자\\\",\\n    \\\"purpose\\\": \\\"설정목적\\\",\\n    \\\"registration_number\\\": \\\"등기접수번호\\\"\\n  },\\n  \\\"summary\\\": {\\n    \\\"current_owner\\\": \\\"현재 소유자\\\",\\n    \\\"past_owners\\\": [\\\"과거 소유자 목록\\\"],\\n    \\\"mortgage_status\\\": \\\"근저당권 상태\\\"\\n  }\\n}\\n반드시 유효한 JSON 형식으로 결과를 반환하고, 등기부등본 데이터를 기반으로 정확히 채워주세요.\"},{\"type\":\"image_url\",\"image_url\":{\"url\":\"data:image/jpeg;base64,%s\"}}]}],\"max_tokens\":1000}",
            base64Image
        );

        return webClient.post()
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(requestBody)
            .retrieve()
            .bodyToMono(ChatCompletionDTO.class)
            .map(response -> response.getChoices().get(0).getMessage().getContentAsPropertySummary())
            .onErrorMap(e -> new RuntimeException("Failed to call Grok API", e));
    }
}
```