# Домашнее задание к занятию «Git» - Курбонов Далер

Репозиторий с выполнением заданий: https://github.com/dalerk0003-sketch/git-practice

---

### Задание 1

Создан публичный репозиторий `git-practice` с README, склонирован по https, настроены `user.name` и `user.email`. Файл README.md отредактирован и пройден весь цикл состояний с проверкой `git status`, `git diff` и `git diff --staged` на каждом шаге: unmodified → modified → staged → commit → push.

Основная ветка в новых репозиториях GitHub называется `main`, поэтому пуш выполнен командой `git push origin main`.

Ссылка на коммит: https://github.com/dalerk0003-sketch/git-practice/commit/5d216aa508ffa302fe2b3d855cc0f48094011eeb

---

### Задание 2

Файл `.gitignore`:

```gitignore
# Python bytecode
*.pyc

# Everything inside cache directories
cache/
```

Сразу после создания файл в статусе untracked (`??`), после `git add` — added (`A`), после записи правил — added и снова modified (`AM`), поэтому перед коммитом выполнен повторный `git add`. Правила проверены командой `git check-ignore -v` на тестовых файлах `test.pyc` и `cache/data.tmp`.

Ссылка на коммит: https://github.com/dalerk0003-sketch/git-practice/commit/beb6da92c29dbb70c61b6e944ad96e694aadcdab

---

### Задание 3

В ветке `dev` создан `test.sh` и сделаны три коммита с пушем каждого. В основной ветке параллельно добавлен `main.sh`, после чего ветка `dev` слита в `main` (`git merge dev`) и результат запушен. Ветка `dev` не удалена.

```
*   Merge branch dev: add test.sh greeting script
|\
| * test.sh: print the current date
| * test.sh: greet by name from the first argument
| * Add test.sh skeleton
* | Add main.sh
|/
* Add .gitignore for .pyc files and cache directory
* First commit
* Initial commit
```

Граф коммитов: https://github.com/dalerk0003-sketch/git-practice/network
