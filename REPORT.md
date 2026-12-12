# Отчёт: сквозной пайплайн — от коммита до деплоя

Репозиторий: https://github.com/<ЛОГИН>/pipeline-lab
Образ: `ghcr.io/<логин>/pipeline-lab`

Итоговые файлы:
- `.github/workflows/ci.yml` — lint → test → build → Trivy → push в GHCR → smoke;
- `app/Dockerfile` — `python:3.12-slim` и обновление пакетов;
- `.trivyignore` — политика подавления находок;
- `docker-compose.deploy.yml` — деплой из `docker-release-local`.

Скриншоты лежат в `docs/screenshots/` (имена файлов указаны ниже).

---

## Занятие 1

| Шаг | Что | Скриншот |
|---|---|---|
| 0 | Репозиторий после первого пуша | `l1-step0-repo.png` |
| 2 | Зелёный прогон lint + test (`3 passed`) | `l1-step2-green.png` |
| 4 | Упавший прогон с отчётом Trivy на `python:3.8-slim` | `l1-step4-red.png` |
| 4 | Зелёный прогон после перехода на `python:3.12-slim` | `l1-step4-green.png` |
| 5 | Пакет в GHCR с двумя тегами | `l1-step5-ghcr.png` |
| 7 | `curl localhost:8080` и `docker compose ps` | `l1-step7-deploy.png` |

**Зачем запускать локально то, что сделает CI?** Цикл обратной связи
на своей машине занимает секунды, а пуш и ожидание раннера — минуты.
Кроме того, если команду нельзя выполнить руками, в CI её не отладить:
пайплайн только автоматизирует проверенные шаги.

---

## Задание 1. Кэш

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: app/requirements-dev.txt
...
      - uses: docker/setup-buildx-action@v3
      - name: Build image (load locally for scan)
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          build-args: APP_VERSION=${{ steps.vars.outputs.version }}
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Пуш через action (`push: true`), а не ручной `docker push`.** Ручной
`docker push` с токеном Actions отвечает `denied`, а action пушит
надёжно и сразу все теги из metadata-action. Порядок такой: сборка
с `load: true` → скан Trivy → второй вызов build-push-action с
`push: true`. Второй вызов берёт все слои из кэша, поэтому пересборки
нет, а образ с уязвимостями никогда не попадает в реестр.

Время джобы `docker`: до — `__ c`, после — `__ c` (`t1-before.png`, `t1-after.png`).

**Почему второй прогон быстрее:** зависимости pip и неизменившиеся слои
образа восстанавливаются из кэша GitHub Actions, а не скачиваются
и не собираются заново.

---

## Задание 2. Версия из git-тега

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
...
      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.vars.outputs.image }}
          tags: |
            type=sha,format=long
            type=semver,pattern={{version}}
            type=raw,value=latest,enable={{is_default_branch}}
```

`APP_VERSION`: на теге `v0.1.0` передаётся `0.1.0` (`${GITHUB_REF_NAME#v}`
из `github.ref_name`), на ветке — хэш коммита.
`type=sha,format=long` даёт тег `sha-<полный хэш>`, по нему smoke-джоба
однозначно находит только что собранный образ.

Проверка: `git tag v0.1.0 && git push origin v0.1.0` → в GHCR теги
`0.1.0`, `latest`, `sha-…` (`t2-ghcr-tags.png`).

```
$ curl localhost:8080
{"service":"demo-app","version":"0.1.0"}
```

---

## Задание 3. HIGH и .trivyignore

```yaml
      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ${{ steps.vars.outputs.image }}:sha-${{ github.sha }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          trivyignores: .trivyignore
          exit-code: "1"
```

**Что общего у большинства находок?** У них статус `affected` /
`will_not_fix`: исправления в Debian пока нет (или его не будет вообще).
Мы можем только ждать обновления дистрибутива, поэтому «починить всё
сейчас» невозможно. Блокировать на них релиз бессмысленно: пайплайн
будет красным всегда, и команда перестанет обращать внимание на сканер.

**Оставшиеся находки после `ignore-unfixed`:**

| CVE | Пакет | Установлено | Фикс |
|---|---|---|---|
| `<CVE>` | `<пакет>` | `<версия>` | `<версия>` |

**Как поступил: починил, а не подавил.** В Dockerfile добавлены
`apt-get upgrade` (подтягивает исправленные ОС-пакеты, которые вышли
после сборки базового образа) и `pip install --upgrade pip setuptools wheel`.
Плюс такого пути в том, что уязвимость действительно закрыта. Минусы:
сборка становится менее воспроизводимой (версии пакетов зависят
от дня сборки), а слой образа растёт. Это компенсируется регулярной
пересборкой и сканом.
`.trivyignore` оставлен с политикой подавления: CVE вносится только
с причиной и датой пересмотра.

```dockerfile
FROM python:3.12-slim
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir --upgrade pip setuptools wheel
```

---

## Задание 4. Сломанный пайплайн

1. **Невалидный YAML:** у шага `- run: ruff check app` лишний отступ,
   он оказался вложен в предыдущий шаг, и GitHub не смог разобрать
   workflow (джобы не появились). Исправил: выровнял отступ с соседними шагами.
2. **Имя образа с заглавными буквами:** `IMAGE: ghcr.io/.../DEMO-APP`
   → docker: `repository name must be lowercase`. Исправил на строчное
   `pipeline-lab` (владельца тоже приводим к нижнему регистру).
3. **Нет логина перед пушем:** шаг Push падал с `denied`/`unauthorized`.
   Исправил: добавил `docker/login-action@v3` в `ghcr.io` с `GITHUB_TOKEN`
   перед `build-push-action`.

Итоговый зелёный прогон: `t4-green.png`. После этого `broken.yml` удалён
из репозитория.

---

## Задание 5. Smoke-тест

```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    env:
      IMAGE: ${{ needs.docker.outputs.image }}:sha-${{ github.sha }}
      EXPECTED_VERSION: ${{ needs.docker.outputs.version }}
    steps:
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker pull "$IMAGE"
          docker run -d --name smoke -p 8000:8000 "$IMAGE"
      - run: |
          set -euo pipefail
          for i in $(seq 1 15); do
            curl -fsS http://localhost:8000/health && break
            [ "$i" -eq 15 ] && { docker logs smoke; exit 1; }
            sleep 2
          done
          curl -fsS http://localhost:8000/health | grep -q '"status":"ok"'
          curl -fsS http://localhost:8000/ | grep -q "\"version\":\"${EXPECTED_VERSION}\""
```

Проверка честности: в `/health` временно вернул `jsonify(status="fail"), 500`,
джоба `smoke` упала (`curl -f` возвращает ошибку на 5xx) — `t5-red.png`.
Вернул как было — `t5-green.png`.
(Проверка падает и раньше, на `pytest`. Для чистоты эксперимента тест
`test_health_is_ok` можно временно пропустить, иначе до smoke дело не дойдёт.)

---

## Задание 6. Promotion staging → release

```bash
docker login localhost:8081
docker pull localhost:8081/docker/<логин>/pipeline-lab:1.0.0
docker tag  localhost:8081/docker/<логин>/pipeline-lab:1.0.0 \
            localhost:8081/docker-staging-local/pipeline-lab:1.0.0
docker push localhost:8081/docker-staging-local/pipeline-lab:1.0.0

jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=1.0.0 --copy
jf rt s "docker-release-local/"
```

Аргументы `docker-promote`: имя образа, исходный репозиторий, целевой
репозиторий. `--source-tag` — какой тег продвигаем (без него продвигаются
все теги). `--copy` — копировать, а не перемещать, чтобы образ остался
и в staging (история и возможность повторной проверки).

Вывод команды и список файлов: `t6-promote.png`.

`docker-compose.deploy.yml`:

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:${APP_TAG:-1.0.0}
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**Чем promotion лучше прямого push в release?** В release попадает ровно
тот же образ (тот же digest), который прошёл проверки в staging, без
пересборки и повторной загрузки. Права на запись в release можно дать
только процессу promotion. В Artifactory остаётся след, что и когда
продвинули. Прямой push позволяет положить в release что угодно,
в том числе непроверенную сборку.

---

## Задание 7. Откат

```bash
# выпуск новой версии
APP_TAG=1.0.1 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080     # {"service":"demo-app","version":"1.0.1"}

# инцидент -> откат без сборки
APP_TAG=1.0.0 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080     # {"service":"demo-app","version":"1.0.0"}
```

1. **Время:** выпуск занял несколько минут (пайплайн + promotion), а откат —
   секунды: образ уже лежит в реестре (и, скорее всего, в локальном кэше
   Docker), нужно только пересоздать контейнер.
2. **Если собирать на сервере при деплое:** откат означал бы пересборку
   старого коммита. Это долго, и результат может отличаться: за это время
   обновились базовый образ и пакеты, а сборка может просто упасть.
   Под откатом не было бы проверенного артефакта.
3. **Почему не `latest`:** это плавающий тег, он уже указывает на сломанную
   версию, и «вернуться на latest» ничего не откатит. Хэш или семвер
   неизменны и однозначно указывают на конкретную проверенную сборку.

---

## Задание 8. Полный цикл

Чек-лист (скриншот на каждый пункт):

- [ ] нет лишних workflow, `broken.yml` удалён — `t8-1-workflows.png`
- [ ] `.trivyignore` с осмысленным комментарием — `t8-2-trivyignore.png`
- [ ] пайплайн зелёный по тегу `v1.0.0` и по ветке main — `t8-3-green.png`
- [ ] deploy-файл смотрит в `docker-release-local` — `t8-4-deploy.png`
- [ ] откат к `1.0.0` меньше минуты — `t8-5-rollback.png`

```
$ curl localhost:8080/health
{"status":"ok"}
$ curl localhost:8080
{"service":"demo-app","version":"1.0.0"}
$ docker compose -f docker-compose.deploy.yml ps
NAME       IMAGE                                                  STATUS
demo-app   localhost:8081/docker-release-local/pipeline-lab:1.0.0  Up
```
