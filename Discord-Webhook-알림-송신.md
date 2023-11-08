# Discord Webhook 알림 송신
## 📦 &nbsp;&nbsp; 1. 패키지 구조

<div>
    <table>
        <tr>
            <th align="center">Package</th>
            <th align="center">Class</th>
            <th align="center">Description</th>
        </tr>
        <tr>
            <td><b><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/2f32b4cd-187c-4b92-a136-2d86cd3341cd" width="20px">&nbsp;&nbsp;service</b></td>
            <td><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/d3866f61-24f0-4bf2-a68c-1eb18596bf2f" height="32px">&nbsp;&nbsp;RestaurantService</b></td>
            <td>스케쥴러를 실행하여 WebhookClient를 호출하는 클래스</td>
        </tr>
        <tr><td colspan="3"></td></tr>
        <tr>
            <td rowspan="2"><b><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/f16a8719-281f-4535-a958-c1c62d69cfa2" width="20px">&nbsp;&nbsp;webhook</b></td>
            <td><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/d3866f61-24f0-4bf2-a68c-1eb18596bf2f" height="32px">&nbsp;&nbsp;WebhookClient</b></td>
            <td>Webhook에 관한 메서드를 정의하는 인터페이스</td>
        </tr>
        <tr>
            <td><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/d3866f61-24f0-4bf2-a68c-1eb18596bf2f" height="32px">&nbsp;&nbsp;DiscordWebhookClient</b></td>
            <td>WebHookClient의 메서드를 구현하는 클래스</td>
        </tr>
        <tr><td colspan="3"></td></tr>
        <tr>
            <td rowspan="1"><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/219d6ae0-19c4-4984-970d-ea244700b6a9" width="20px">&nbsp;&nbsp;constants</b></td>
            <td><b><img align="center" src="https://github.com/woowacourse-precourse/java-racingcar-6/assets/112257466/3ef9d8a2-d4bb-42a1-900f-754799cac3fd" height="32px">&nbsp;&nbsp;WebhookConstants</b></td>
            <td>WebHook과 관련된 상수들을 모아놓은 상수 클래스</td>
        </tr>
    </table>
</div>

## 📝 &nbsp;&nbsp; 2. 요구사항
- [x] `유저` 중 `점심 추천 서비스` 사용여부를 체크한 유저에 한해, 점심시간 30분전(ex) 주변 맛집 리스트를 제공한다.
- 모든 기준은 직접 설정.
- ex)
    - 점심시간을 12시로 정하고 30분 전인 11:30 분에 `유저` 모델의 `lat`, `lon` 기반으로
    - 500 미터 이내의 맛집을 카테고리별로 5개씩 제공한다.
    - (한식 평점높음 5개, 중식 평점높은 5개 …)

> 요구사항 변경점 ❗️  
> 가장 가까운 맛집 중, 평점이 4이상 5이하인 맛집 5개 리턴으로 변경   
> 기존 요구사항처럼 500미터 이내로 설정하게 되면 가게가 없을 때가 많을 것 같아서 다음과 같이 수정하였습니다.

## 🔑 &nbsp;&nbsp; 3. 비지니스 로직

3-1. **discord 서버에 POST통신을 위해 페이로드 정의**  
`contentMap`에 아바타 사진, 이름, 맛집 등 프로퍼티를 넣는 작업을 하였습니다.  
여기에 들어가는 프로퍼티는 디스코드 메세지에서 확인할 수 있습니다.

```java
private Map<String, Object> createDiscordMessage(List<Restaurant> restaurants) {
    Map<String, Object> contentMap = new HashMap<>();
    contentMap.put(USERNAME, DEFAULT_USERNAME);
    contentMap.put(AVATAR_URL, DEFAULT_AVATAR_URL);
    contentMap.put(CONTENT, DEFAULT_CONTENT);

    List<Map<String, Object>> embeds = createEmbeds(restaurants);
    contentMap.put(EMBEDS, embeds);

    return contentMap;
}
```

3-2. **baseWebClient() 호출**  
`WebClient.builder()`를 통해 `WebClient`타입의 `baseWebClient`를 생성합니다. 

```java
private WebClient getBaseWebClient() {
    return WebClient.builder()
    header, baseUrl등 설정...
    .build();
}
```

3-3. **postRequest() 제네릭 메서드로 discord 서버에 POST 요청**
```java
private <T> void postRequest(String webhookUrl, Map<String, Object> bodyMap, WebClient webClient) {
        webClient
            .post()
            .uri(webhookUrl)
            .bodyValue(bodyMap)
            .retrieve()
            .bodyToMono(String.class)
            .subscribe();
    }
}
```

## 🔐 &nbsp;&nbsp; 4. 비동기 처리
알림 설정을 한 모든 유저가 스케쥴러 메소드를 실행하므로, 비동기 처리가 필요합니다.

4-1. **스케쥴러 스레드 설정**
```java
@EnableScheduling
@Configuration
class SchedulerConfig {

    private final static int SCHEDULER_POOL_SIZE = 5;
    private final static String SCHEDULER_THREAD_NAME_PREFIX = "sc-thread-";

    @Bean
    public TaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(SCHEDULER_POOL_SIZE);
        scheduler.setThreadNamePrefix(SCHEDULER_THREAD_NAME_PREFIX);
        return scheduler;
    }

}
```
우선 스케쥴러의 스레드 풀 사이즈를 설정하였습니다.

4-1. **Async 메소드 사용**

```java
@EnableAsync // 추가
public class BabDodukApplication {

    public static void main(String[] args) {
        SpringApplication.run(BabDodukApplication.class, args);
    }
}
```

EnableAsync을 추가 한 뒤 

```java
@Async
public void sendAsyncWebhookMessage(User user) {
    // Webhook URL 을 유저 마다 직접 등록했다는 전제
    // String webhookUrl = user.getWebHookUrl();

    // 현재로서는, 테스트 URL 사용
    String webhookUrl = this.webhookUrl;

    List<Restaurant> recommendedRestaurants =
        restaurantRepository.findRecommendedRestaurants(user);

    webhookClient.sendRestaurantNoticeMessage(webhookUrl, recommendedRestaurants);
}
```
해당 메서드에 `@Async`어노테이션을 붙여 비동기적으로 처리되도록 하였습니다.  
앞에서 설정한 스레드 풀 사이즈가 5라면 해당 메서드는 동시에 5개 까지 실행이 됩니다.

## 🖥️ &nbsp;&nbsp; 4. 구현 화면

**근처 맛집이 있는 경우**

<img width="250" alt="image" src="https://github.com/wanted-pre-onboarding-backend-team-s/bab-doduk/assets/45661217/ea484b47-b70d-409d-8a9e-b68afcb5afad">
<br/>
<br/>

**근처 맛집이 없는 경우**

<img src="https://github.com/wanted-pre-onboarding-backend-team-s/bab-doduk/assets/45661217/f75f2060-f4f7-4c60-adbb-574f892d838f" width="300px"></img>

## 🆘 &nbsp;&nbsp; 5. 고민한 내용

### 1️⃣ &nbsp;&nbsp;RestTemplate를 사용하는 것이 좋을까? WebClient를 사용하는 것이 좋을까?

- 개발하기 전 비교적 예제가 많은 RestTemplate을 사용할지 새로 떠오르는 WebClient를 사용할지 고민하였습니다.

![image](https://github.com/Recipe-GPT/server/assets/45661217/8d28e6bf-f54d-40da-8368-1e95a0d6827b)

- WebClient는 Non-Blocking과 비동기화를 지원하기 때문에 RestTemplate보다 더 성능 면에서 우세합니다.
- 해당 요구사항 특징 상, 동시 사용자의 규모가 커질 것이기 때문에 WebClient를 채택하였습니다.
> Non-Blocking 이란?

시스템을 호출한 직후에 프로그램으로 제어가 다시 돌아와서 시스템 호출의 종료를 기다리지 않고 다음 동작을 진행하는 것이다.    
호출한 시스템의 동작을 기다리지 않고 동시에 다른 작업을 진행할 수 있어서 작업의 속도가 빨라진다는 장점이 있다.

### 2️⃣ &nbsp;&nbsp;Parallel Stream, 성능장애
알림 설정한 모든 유저에게 알림을 보내는 과정에서 Parallel Stream을 사용하였습니다.   
하지만 `Parallel()`은 공유된 `thread pool`을 사용하기 때문에 심각한 성능장애를 일으킬 수 있다는 단점이 있습니다.
   
해당 부분을 `Scheduler`의 스레드 풀을 설정해 해결하였습니다.   
스레드 풀을 이용해 `@Scheduled` 어노테이션을 사용하는 메서드의 실행 시 동시에 실행될 수 있는 스레드의 수를 제한할 수 있습니다.  
따라서 `Parallel()`의 성능 문제도 해결할 수 있었습니다. 

## ⌨️ &nbsp;&nbsp; 6. 참고 레퍼런스
[RestTemplate과 WebClient](https://tecoble.techcourse.co.kr/post/2021-07-25-resttemplate-webclient/)  
[Spring Scheduler 어떤걸 사용해야 할까 ? - Spring Scheduler와 Spring Quartz](https://sabarada.tistory.com/113)  
[Spring Scheduling](https://velog.io/@max9106/Spring-Scheduling)  
[Java8 Parallel Stream, 성능장애를 조심하세요!](https://m.blog.naver.com/tmondev/220945933678)
