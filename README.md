# Лаборатори 15 — Git workflow, PR review, CI

**Хичээл:** F.CSA313 (2026 намар)  
**Оюутан:** Munkhtur  
**Код:** B242270800  
**Repository:** https://github.com/Munkhtur20/lab15-sqat

## 1. Орчны мэдээлэл

| Үзүүлэлт | Хувилбар |
|---|---|
| Java | OpenJDK 21.0.11 LTS (BellSoft) |
| Maven | 3.9.6 |
| OS | macOS 26.6, aarch64 |
| Checkstyle | 9.3 |
| JaCoCo | 0.8.12 |
| Test framework | JUnit |

Дэлгэрэнгүй: `results/versions.txt`

## 2. Main branch хамгаалалт

`protect-main` ruleset идэвхтэй. Main-д өөрчлөлт оруулахдаа Pull Request ашиглах болон `build` status check амжилттай бай�� шаардлагатай.

Шууд push-ийн алдаа (`results/direct-push-rejected.txt`):

```text
GH013: Repository rule violations found for refs/heads/main.
Changes must be made through a pull request.
Required status check "build" is expected.
```

## 3. Pull Request #1 — Multiply ба Divide

https://github.com/Munkhtur20/lab15-sqat/pull/1

Үржүүлэх, хуваах үйлдэл болон unit test нэмсэн. CI амжилттай болж merge хийгдсэн.

| Review finding | Шийдвэр |
|---|---|
| PR том, log олон | Шаардлагатай log-уудыг PR-д хадгалсан |
| Integer overflow | Javadoc-д тайлбарласан |
| Divide exception message | Даалгаврын шаардлагын message-ийг тестээр шалгасан |

GitHub дээр inline review comments болон хариултууд хадгалагдсан. `review-ai.md`, `review-checklist.md` файлууд хавсаргасан.

## 4. Pull Request #2 — PercentOf ба CI

https://github.com/Munkhtur20/lab15-sqat/pull/2

`percentOf(int a, int b)` аргыг нэмсэн. `b == 0` үед 0 буцаана.

| Үе шат | Үр дүн |
|---|---|
| Checkstyle эхний commit | RED — 6 зөрчил |
| Checkstyle зассаны дараах JaCoCo | RED — coverage 70%, шаардлага 80% |
| Тест нэмсний дараа | GREEN — 14 тест, 0 failure, 0 error |

Log: `results/pr2-1-checkstyle.txt`, `results/pr2-2-coverage.txt`, `results/pr2-3-green.txt`.

Checkstyle нь Maven lifecycle-ийн validate үе шатанд ажилладаг. Эхний build дээр Checkstyle унасан тул Maven дараагийн үе шатанд хүрээгүй, JaCoCo ажиллаагүй. Засварын дараа JaCoCo coverage шалгалт ажилласан. PR #2 squash merge хийгдсэн.

## 5. Үр дүнгийн файлууд

`results/` хавтсанд versions, direct push rejection, эхний Maven verify, PR #1-ийн verify болон PR #2-ийн RED/RED/GREEN log-ууд хадгалагдсан.

## 6. Git workflow

```text
feature/multiply-divide -> PR #1 -> CI GREEN -> merge
feature/percent         -> PR #2 -> RED -> RED -> GREEN -> merge
docs/report             -> PR #3 -> CI GREEN -> merge
```

## 7. Дүгнэлт

Энэ лабораториор Git branch болон Pull Request ашиглан хөгжүүлэлтийн ажлын урсгалыг дадлагажууллаа. Main branch-д шууд push хийхийг ruleset-ээр хориглож болдгийг шалгасан. Pull Request дээр inline review comment бичиж, саналд хариу өгсөн. Checkstyle нь кодын хэв маягийн зөрчлийг илрүүлдэг болохыг туршсан. JaCoCo нь тестийн хамрах хүрээг хэмжиж, 80%-ийн шаардлага хангаагүй үед build-ийг улаан болгосон. Нэмэлт тест бичсэний дараа 14 тест амжилттай ажиллаж, CI ногоон болсон. Эцэст нь өөрчлөлтүүдийг squash merge ашиглан main branch-д нэгтгэх дадлага эзэмшлээ.
