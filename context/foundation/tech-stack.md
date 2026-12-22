---
starter_id: 10x-astro-starter
package_manager: npm
project_name: party-quiz
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: true
  has_ai: false
  has_background_jobs: false
---

## Why this stack

Solo autor buduje w ok. 3 tygodnie po godzinach quiz na żywo z logowaniem prowadzącego i jednoczesną rozgrywką graczy, a kod pisze głównie agent AI. 10x Astro Starter (Astro, React, TypeScript, Tailwind, Supabase, Cloudflare) jest stackiem rekomendowanym przez kurs dla aplikacji webowej w JavaScript/TypeScript i spełnia wszystkie cztery kryteria przyjazności dla agentów AI. Daje od razu logowanie autora i bazę danych, a aktualizacje na żywo realizowane przez odpytywanie serwera nie wymagają stale działającego serwera ani gniazd. Stan gry trzeba więc trzymać w bazie, a nie w pamięci serwera. Pewność bootstrappera to first-class, czyli możliwe są pojedyncze ręczne kroki. Wdrożenie na Cloudflare Pages i CI na GitHub Actions z auto-deployem po merge to domyślne ustawienia startera.
