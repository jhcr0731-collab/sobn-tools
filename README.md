# sobn-tools — Windows 11 PC checkup tools

Free, static HTML checklists that help you decide **where to start checking** when a Windows 11 PC misbehaves.
No sign-up, no install, no tracking: everything runs in the browser, and checklist state is kept only in the
visitor's own browser (`localStorage`).

**Live site:** <https://jhcr0731-collab.github.io/sobn-tools/>

> The checklist pages are written in Korean and follow Korean Windows 11 (24H2–25H2) menu names.
> The site is a companion to the Korean tech blog [sobn.tistory.com](https://sobn.tistory.com/), and each
> checklist links to the longer step-by-step article on that topic.

## Pages

The site is seven static HTML pages: one hub and six symptom checklists.

| Page | What it helps with |
| --- | --- |
| [`index.html`](index.html) | Hub — pick a symptom and open the matching checklist |
| [`boot.html`](boot.html) | Windows 11 won't boot — boot loop / automatic repair screen (5 checks) |
| [`blackscreen.html`](blackscreen.html) | Black screen or "no signal" after sleep, or on an external monitor (4 checks) |
| [`ssd.html`](ssd.html) | SSD health, estimated remaining life and free space using Windows 11 Settings (4 checks) |
| [`mic-camera.html`](mic-camera.html) | Microphone or camera not working before a call (4 checks) |
| [`slow-pc.html`](slow-pc.html) | Slow PC — find the bottleneck (CPU / memory / disk) before formatting (4 checks) |
| [`tpm.html`](tpm.html) | Windows 11 requirements: TPM 2.0 and Secure Boot (3 checks) |

Each checklist page:

- lists ordered check items, each with a short hint on why it matters;
- shows a progress bar and a "confirmed / total" counter;
- saves the checked state in the browser (`localStorage`) so it survives closing the tab;
- includes a canonical URL and `HowTo` structured data (JSON-LD);
- links to the related in-depth article on sobn.tistory.com.

## How it is built

- Plain HTML, CSS and one small inline script per page. No framework, no build step, no external assets, no analytics.
- Hosted on GitHub Pages from the `main` branch (`/`); `.nojekyll` disables Jekyll processing.
- `sitemap.xml` and `robots.txt` describe the site for search engines.

## Local preview

```bash
git clone https://github.com/jhcr0731-collab/sobn-tools.git
cd sobn-tools
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly in a browser also works, because all internal links are relative.

## Automated checks (CI)

The GitHub Actions workflow [`.github/workflows/site-check.yml`](.github/workflows/site-check.yml) runs on
every push and pull request to `main` (and can be started manually). It validates:

- all seven HTML pages, `sitemap.xml` and `robots.txt` exist and are non-empty;
- HTML tags are balanced on every page;
- every internal relative `href`/`src` resolves to a file that exists, and `#fragment` targets exist;
- each page has the expected head metadata (charset, title, description, viewport, canonical, `lang`) and
  its JSON-LD blocks parse as valid JSON;
- `sitemap.xml` is valid XML, lists every page, and every URL in it maps to a file in the repository;
- `robots.txt` points to the sitemap.

## Contributing

Feedback and corrections are welcome.

- **A menu name is wrong or a step no longer matches Windows 11?** Open an issue with the page name, your
  Windows 11 version, and what you see instead.
- **Have a fix?** Open a pull request against `main`. Keep changes small and limited to accurate, verifiable
  content, and make sure the `Site check` workflow passes.
- Please don't add tracking scripts, external dependencies, or claims that the page content doesn't support.

## Roadmap

- [x] Automated HTML, internal-link, sitemap and robots.txt checks in GitHub Actions
- [ ] Accessibility improvements: explicit labels and ARIA states for checklist items, clearer keyboard focus styles
- [ ] Mobile layout refinements (spacing and tap targets)
- [ ] Additional symptom checklists — only after verifying each step against a real Windows 11 (24H2–25H2) screen

## License

[MIT](LICENSE) © 2026 Jihoon Lee

---

## 한국어 요약

윈도우11 PC에 문제가 생겼을 때 "무엇부터 확인할지"를 순서대로 점검하는 무료 정적 HTML 도구 모음입니다.
회원가입·설치·추적 없이 브라우저에서만 동작하며, 체크 상태는 방문자의 브라우저(`localStorage`)에만 저장됩니다.

- **사이트:** <https://jhcr0731-collab.github.io/sobn-tools/>
- **페이지(7개):** 허브(`index.html`) + 부팅(`boot.html`), 검은 화면(`blackscreen.html`), SSD 수명(`ssd.html`),
  마이크·카메라(`mic-camera.html`), 느려짐(`slow-pc.html`), TPM·보안 부팅(`tpm.html`)
- **구성:** 프레임워크·빌드 도구·외부 에셋·분석 도구 없이 HTML/CSS/인라인 스크립트만 사용.
  GitHub Pages(`main` 브랜치 `/`)에서 제공하며 `.nojekyll`로 Jekyll 처리를 끕니다.
- **로컬 미리보기:** `python3 -m http.server 8000` 실행 후 <http://localhost:8000/> 접속
- **CI:** 푸시·PR마다 페이지 존재, 태그 균형, 내부 상대 링크·앵커, 헤드 메타데이터·JSON-LD,
  `sitemap.xml`·`robots.txt`를 검사합니다 (`.github/workflows/site-check.yml`).
- **기여:** 잘못된 메뉴 이름·단계 제보는 이슈로, 수정은 `main` 대상 PR로 부탁드립니다.
- **로드맵:** 접근성(라벨·키보드 포커스) 개선, 모바일 레이아웃 다듬기, 실제 윈도우11 화면으로 검증한 점검 항목 추가
- **라이선스:** MIT
