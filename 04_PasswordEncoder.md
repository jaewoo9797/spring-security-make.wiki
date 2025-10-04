# 04 암호 처리
- `PasswordEncoder` 의 구현 및 이용
- 스프링 시큐리티 암호화 모듈에 있는 툴 이용

스프링 시큐리티로 구현한 애플리케이션에서 암호와 비밀을 관리하는 방법을 배운다.

이를 위해 `PasswordEncoder` 의 계약을 살펴보고 스프링 시큐리티 암호화 모듈 (`Spring Security Crypto module` ) 의 툴을 소개한다.

# PasswordEncoder 계약의 이해

> 인증 프로세스, `AuthenticationProvider` 는 인증 프로세스에서 `PasswordEncoder` 를 이용해 사용자 의 암호를 검증한다.

<img width="900" height="auto" alt="04-01인증프로세스" src="https://github.com/user-attachments/assets/5abdc0e4-34a7-4fdd-a4bd-614b93f5ff91" />


## 1. PasswordEncoder 계약의 정의

`PasswordEncoder` 는 암호를 인코딩하기 위한 인터페이스입니다.
계약에 정의된 `encode`와 `matches` 메서드는 서로 긴밀하게 연결되어 있으며, 인코딩 방식은 곧 검증 방식과 직결됩니다.


<aside>

`upgradeEncoding`**의 기본 반환값은 `false`입니다.

이를 `true`로 오버라이드하면, 이미 인코딩된 암호를 다시 인코딩하여 보안을 강화할 수 있습니다.

다만, 재인코딩을 통해 원래 암호를 알아내기가 더 어려워지는 장점이 있지만, 결과가 모호해질 수 있어 일반적으로 권장되지 않습니다.

</aside>

### 1.2 PasswordEncoder 계약의 구현

`encode()`와 `matches()` 메서드는 서로 밀접하게 연결되어 있습니다.

따라서 이들을 재정의할 때는 반드시 기능적으로 일관성을 유지해야 합니다.

특히, `encode()`가 반환한 문자열은 동일한 `PasswordEncoder`의 `matches()` 메서드를 통해 항상 검증 가능해야 합니다.

<aside>

2장의 첫 번째 예제에서 나온 `NoOpPasswordEncoder`의 인스턴스가 암호를 일반 텍스트로 취급했습니다.

</aside>

```java
public class PlainTextPasswordEncoder implements PasswordEncoder {
    @Override
    public String encode(CharSequence rawPassword) {
        return rawPassword.toString();  <- 암호를 변경하지 않는다.
    }

    @Override
    public boolean matches(CharSequence rawPassword, String encodedPassword) {
        return rawPassword.equals(encodedPassword);  <- 두 문자열이 같은지 확인한다.
    }
}
```

해싱 알고리즘 `SHA-512` 를 이용한 `PasswordEncoder` 의 간단한 구현

String → 암호화 해싱 알고리즘

```java
public class Sha512PasswordEncoder implements PasswordEncoder {
    @Override
    public String encode(CharSequence rawPassword) {
        return hasWithSHA512(rawPassword.toString());
    }

    @Override
    public boolean matches(CharSequence rawPassword, String encodedPassword) {
        String hashedPassword = encode(rawPassword);
        return encodedPassword.equals(hashedPassword);
    }

    private String hasWithSHA512(String input) {
        StringBuilder result = new StringBuilder();
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-512");
            byte[] digested = md.digest(input.getBytes());
            for (byte b : digested) {
                result.append(Integer.toHexString(0xFF & b));
            }
        } catch (NoSuchAlgorithmException exception) {
            throw new RuntimeException("Bad algorithm", exception);
        }
        return result.toString();
    }
    
}
```

<aside>

입력된 원시 암호를 해시하고 주어진 해시와 비교해 검증합니다.

다음 절에서 더 나은 옵션을 살펴볼 것이므로 이 코드에 너무 신경 쓸 필요는 없습니다.

</aside>

### 1.3 PasswordEncoder 의 제공된 구현 선택

`PasswordEncoder` 구현 방법을 직접 알면 도움이 되지만, 스프링 시큐리티에서 이미 제공하는 유용한 구현들도 알아두는 것이 중요합니다.

- **`NoOpPasswordEncoder`**: 암호를 인코딩하지 않고 평문으로 유지합니다. → **실제 환경에서는 절대 사용 금지.**
- **`StandardPasswordEncoder`**: SHA-256 알고리즘으로 암호를 해싱합니다.
- **`Pbkdf2PasswordEncoder`**: PBKDF2 알고리즘을 사용합니다.
- **`BCryptPasswordEncoder`**: BCrypt 강력 해싱 함수로 암호를 인코딩합니다.
- **`SCryptPasswordEncoder`**: SCrypt 해싱 함수로 암호를 인코딩합니다.

### StandardPasswordEncoder

`StandardPasswordEncoder`는 SHA-256 알고리즘을 사용하여 암호를 해싱합니다.
생성자 매개변수로 **비밀 키(secret key)** 값을 전달할 수 있으며, 인자가 없는 생성자를 호출하면 기본적으로 빈 문자열이 키로 사용됩니다.

```java
PasswordEncoder p = new StandardEncoder();
PasswordEncoder p = new StandardEncoder("Secret");
```

> ⚠️ `StandardPasswordEncoder`는 현재 **구식(deprecated)** 으로 간주되므로, 새로운 구현에서는 사용하지 않는 것이 좋습니다.
> 

### Pbkdf2PasswordEncoder

```java
PasswordEncoder p = new Pbkdf2PasswordEncoder();
p = new Pbkdf2PasswordEncoder("secret");
p = new Pbkdf2PasswordEncoder("secret", 185_000, 256);  // Default Value
```

`PBKDF2`는 지정된 반복 횟수만큼 HMAC 연산을 수행하는 단순하지만 느린 해싱 함수입니다.

생성자 매개변수의 의미는 다음과 같습니다.

- **Secret**: 인코딩 과정에서 사용되는 키 값
- **Iterations**: 해싱 반복 횟수
- **Hash Width**: 해시 결과의 크기

두 번째와 세 번째 인자는 결과의 강도에 직접적인 영향을 줍니다.

- 반복 횟수를 늘리면 보안은 강화되지만 애플리케이션의 리소스 소모가 증가합니다.
- 해시 길이가 길수록 암호는 더 강력해지지만, 그만큼 성능에도 영향을 줍니다.

### BcryptPasswordEncoder

`BcryptPasswordEncoder` 인스턴스는 기본 생성자를 사용하거나, 인코딩에 사용될 **강도 계수(log rounds)** 를 지정하여 생성할 수 있습니다.

```java
PasswordEncoder p = new BcryptPasswordEncoder()
PasswordEncoder p = new BcryptPasswordEncoder(4)

SecureRandom s = SecureRandom.getInstanceStrong();
PasswordEncoder p = new BcryptPasswordEncoder(4, s);
```

- **Log Rounds**: 해싱 과정의 반복 횟수를 결정하며, 값은 **4~31** 범위에서 지정해야 합니다.
- **SecureRandom**: 필요하다면 기본값 대신 별도의 `SecureRandom` 인스턴스를 지정할 수도 있습니다.

> 로그 라운드 값이 높을수록 해싱 연산이 더 많이 수행되어 보안은 강화되지만, 그만큼 성능 부담도 커집니다.
> 

## DelegatingPasswordEncoder 를 이용한 여러 인코딩 전략

인증 과정에서 암호 일치를 위해 다양한 인코딩 구현을 적용해야 할 때가 있습니다.

이때 유용하게 사용할 수 있는 도구가 `DelegatingPasswordEncoder`입니다. 이 클래스는 직접 인코딩 로직을 구현하지 않고, `PasswordEncoder` 인터페이스를 구현한 다른 객체에 작업을 위임합니다.

일부 애플리케이션에서는 여러 암호 인코더를 동시에 갖추고, **상황이나 구성에 따라 적절한 인코더를 선택하는 방식**이 필요할 수 있습니다.

<aside>

운영 중 기존 알고리즘에 취약점이 발견되면, 새 사용자에게는 강력한 알고리즘을 적용하면서도 기존 사용자의 암호는 그대로 유지해야 하는 상황이 발생할 수 있습니다.

</aside>

`DelegatingPasswordEncoder`는 이러한 문제를 해결할 수 있는 대표적인 방법 중 하나입니다.

즉, **여러 암호화 알고리즘을 등록해두고 상황에 맞게 선택 적용**하는 전략을 제공합니다.

```java
@Configuration
public class ProjectConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        Map<String, PasswordEncoder> encoders = new HashMap<>();

        encoders.put("noop", NoOpPasswordEncoder.getInstance());
        encoders.put("bcrypt", new BCryptPasswordEncoder());
        encoders.put("scrypt", new SCryptPasswordEncoder(16384, 8, 1, 32, 64));

        return new DelegatingPasswordEncoder("bcrypt", encoders);
    }
}
```

- `DelegatingPasswordEncoder`는 `PasswordEncoder`와 동일하게 동작하지만, 내부적으로 여러 인코더를 등록해두고 prefix를 기준으로 어떤 인코더를 사용할지 결정합니다.
- 기본값(`idForEncode`)은 보통 `bcrypt`로 지정되며, `encode()`를 호출하면 `{bcrypt}...` 형태로 저장됩니다.

<img width="900" height="auto" alt="delegate result" src="https://github.com/user-attachments/assets/3bacfc78-9c34-4df1-b51b-9fdbd688287d" />

## 2. 스프링 시큐리티 암호화 모듈에 관한 추가 정보

자바 자체에는 **암호화/복호화 함수와 키 생성 기능**이 기본 제공되지 않기 때문에, 외부 라이브러리에 의존해야 하는 제약이 있습니다.

스프링 시큐리티는 이런 불편을 줄이기 위해, 별도의 라이브러리 없이도 사용할 수 있는 자체 암호화 솔루션을 제공합니다.

- **KeyGenerator (키 생성기)** : 해싱이나 알고리즘에 필요한 키를 만들어주는 객체
- **Encryptor (암호기)** : 데이터를 암호화하거나 복호화하는 객체

### 01. 키 생성기 **Key Generator**

**Key Generator**는 암호화나 해싱 알고리즘에 필요한 키를 생성하는 객체입니다.

스프링 시큐리티는 별도의 라이브러리 없이 사용할 수 있는 유용한 키 생성기 구현을 제공합니다.

외부 종속성을 추가하지 않고도 바로 사용할 수 있으므로 알아두면 편리합니다.

### 주요 인터페이스

- **`BytesKeyGenerator`**
- **`StringKeyGenerator`**

이 두 가지는 키 생성기의 대표적인 인터페이스이며, **팩토리 클래스 `KeyGenerators`** 를 통해 인스턴스를 만들 수 있습니다.

```java
public interface StringKeyGenerator {
  String generateKey();
}
```

- `generateKey()` 메서드 하나만 있으며, 키 값을 문자열로 반환합니다.

```java
StringKeyGenerator keyGenerator = KeyGenerator.String();
String salt = keyGenerator.generateKey();
```

- 위 생성기는 8바이트 키를 생성한 뒤, 이를 **16진수 문자열**로 인코딩하여 반환합니다.

### 02. 암호화와 복호화 작업에 암호기 이용

스프링 시큐리티에 있는 암호기의 구현을 코드 예제에 적용.

암호기는 암호를 알고리즘을 구현하는 객체다. 암호화와 복호화는 보안을 위한 공통적인 기능이므로 애플리케이션에 이러한 기능이 필요할 가능성이 크다.

시스템의 구성 요소 간에 데이터를 전송하거나 데이터를 저장할 때 암호화가 필요할 때가 많다.