# Учебные команды для веток

```sh
git switch -c feature/welcome-page
git switch main
git merge --no-ff feature/welcome-page
git log --oneline --graph --decorate --all
```

В истории проекта ветка `feature/welcome-page` добавляет страницу, а в `main` есть отдельный коммит. Их слияние оставляет видимый merge-коммит.
