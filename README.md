# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026)

- Оюутан: Мөнх-Оргил, B242270130
- Репо: https://github.com/melchior0510/lab15-sqat
- Хэлбэр: ганцаарчилсан

## Хувилбарууд (results/versions.txt)

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-48-generic", arch: "amd64", family: "unix"
```

## Хэсэг 1: Хамгаалагдсан main

Ruleset `protect-main` (Active, bypass list хоосон): pull request заавал (approval 0),
status check `build` заавал, branch шинэчлэгдсэн байх, force push болон устгахыг хориглосон.

Шууд push татгалзсан гаралт:

```
remote: error: GH013: Repository rule violations found for refs/heads/main.        
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 ба review

https://github.com/melchior0510/lab15-sqat/pull/1

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `multiply` их утгад int хэтрэлт гарна | Зөв байдал | Няцаасан: add, subtract-тай адил Java-гийн int арифметикийг хадгална, даалгаварт хэтрэлт шалгах шаардлага алга |
| `divide(-7, 2)` -3 буцаадаг нь Javadoc-д бичигдээгүй | Уншигдах байдал | Зассан: Javadoc-д 0 руу таслана гэж нэмсэн |

AI review-ийн гаралт: [review-ai.md](review-ai.md)

## Хэсэг 4: PR #2, улаан CI

https://github.com/melchior0510/lab15-sqat/pull/2

1-р commit (Checkstyle):

```
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:33:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:34:9: 'if' construct must use '{}'s. [NeedBraces]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:35:17: '*' is not followed by whitespace. [WhitespaceAround]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:35:17: '*' is not preceded with whitespace. [WhitespaceAround]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:35:23: '/' is not followed by whitespace. [WhitespaceAround]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:35:23: '/' is not preceded with whitespace. [WhitespaceAround]
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[33,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[34,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

2-р commit (JaCoCo):

```
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

3-р commit: percentOf-д 2 тест нэмсний дараа CI ногоон болсон (results/pr2-3-green.txt).

Эхний логт JaCoCo-гийн шалгалт гараагүй шалтгаан: Checkstyle нь `validate` үе шатанд
холбогдсон, JaCoCo-гийн check нь `verify` үе шатанд ажиллана. Maven lifecycle дараалалтай
тул `validate` унахад compile, test, verify үе шатууд огт эхлэхгүй.

## Дүгнэлт

Review-гээр int хэтрэлтийн эрсдэл, Javadoc-д таслалтын дүрэм дутсан зэрэг CI барьж чадахгүй зүйлс илэрсэн.
Эдгээр нь бүх тест ногоон байхад ч кодод үлддэг.
Харин CI нь нэршил, хаалт, зай зэрэг 6 зөрчил болон тестгүй мөрүүдийг хүний анхааралгүйгээр тогтвортой барьсан.
PR жижиг байсан тул diff-ийг бүтнээр нь уншиж, мөр бүрээр нь сэтгэгдэл бичихэд амар байсан.
Мөн улаан CI ямар хаалга дээр унаснаас хамааран засах зүйл тодорхой болдгийг харлаа.
Энэ процессыг курсын бусад төслүүддээ branch хамгаалалт, CI-тай нь хэрэглэх нь зүйтэй.
