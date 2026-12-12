# Отчёт по лабораторной: сквозной пайплайн

Краснослободцев Егор

Репозиторий: https://github.com/escorpio1/pipeline-lab
Образ: `ghcr.io/escorpio1/pipeline-lab`

Что в итоге получилось. Пайплайн в `.github/workflows/ci.yml` делает lint, тесты, собирает образ, сканирует его Trivy, пушит в GHCR и потом запускает smoke-проверку. Базовый образ поменял на `python:3.12-slim`. Деплой идёт через `docker-compose.deploy.yml` из release-репозитория в Artifactory.

Все скрины лежат в `docs/screenshots/`.

## Занятие 1

Создал репозиторий и залил код:

![](docs/screenshots/l1-step0-repo.png)

Первый зелёный прогон (lint и тесты, `3 passed`):

![](docs/screenshots/l1-step2-green.png)

Trivy на старом `python:3.8-slim` уронил пайплайн. На втором скрине видно, что находки сидят в пакетах из `python3.8/site-packages`:

![](docs/screenshots/l1-step4-red.jpg)
![](docs/screenshots/l1-step4-red-2.png)

Поменял базовый образ на `python:3.12-slim`, пайплайн снова зелёный:

![](docs/screenshots/l1-step4-green.jpg)

Пакет в GHCR, сделал его публичным:

![](docs/screenshots/l1-step5-ghcr.jpg)

Скачал образ через Artifactory и задеплоил:

![](docs/screenshots/l1-step7-deploy.png)

Зачем гонять всё локально, если есть CI. Локально проверка занимает пару секунд, а пуш и ожидание раннера несколько минут. И если команда не работает у меня руками, в CI её отлаживать будет ещё больнее. 

## Задание 1. Кэш

Для pip включил встроенный кэш в `setup-python`, для Docker перешёл на buildx и кэш GitHub Actions:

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

Пуш оставил в action (`push: true`), руками `docker push` не делаю. С токеном Actions ручной пуш отвечает `denied`, action нормально пушит сразу все теги. Сначала собираю образ с `load: true`, потом его сканирует Trivy, и только если скан прошёл, тот же action пушит с `push: true`. Второй раз он ничего не пересобирает соответственно; т.е. все берёт из кэша. Так в реестр не попадает образ, который не прошёл скан.

Сборка образа без кэша заняла 20 секунд, с кэшем 9:

![](docs/screenshots/t1-before.jpg)
![](docs/screenshots/t1-after.jpg)

Второй прогон быстрее, потому что pip-пакеты и слои образа, которые не поменялись, берутся из кэша GitHub.

## Задание 2. Версия из git-тега

Добавил запуск по тегам `v*` и `docker/metadata-action`:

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

В `APP_VERSION` на теге уходит версия без буквы v (из `v1.0.0` получается `1.0.0`), а на обычном коммите хэш. Тег `sha-<хэш>` сделал с полным хэшем, по нему smoke-джоба точно находит образ, который только что собрался.

Выпустил `v1.0.0`, в GHCR появились теги `1.0.0`, `latest` и `sha-...`:

![](docs/screenshots/t2-ghcr-tags.jpg)

```
$ curl localhost:8080
{"service":"demo-app","version":"1.0.0"}
```

Этот же ответ на живом деплое видно на скрине в задании 8 (`t8-4-deploy`).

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

Что общего у большинства находок. У них нет исправления, статус `affected` или `will_not_fix`. То есть Debian ещё не выпустил фикс или вообще не собирается скорее всего. Сделать с этим я ничего не могу, только подождать. Если валить на них пайплайн, он будет красным всегда, и на сканер просто перестанут смотреть я думаю:).

После `ignore-unfixed` осталась одна находка:

| CVE | Пакет | Версия в образе | Исправлено в |
|---|---|---|---|
| CVE-2025-47273 (HIGH) | setuptools | 70.3.0 | 78.1.1 |

![](docs/screenshots/t3-finding.jpg)

Сначала пробовал починить: добавил в Dockerfile `pip install --upgrade pip setuptools wheel`. Не помогло, Trivy всё равно видит setuptools 70.3.0, эта копия приходит вместе с базовым образом. Поэтому подавил через `.trivyignore`. Почему посчитал это нормальным:

- уязвимость в `PackageIndex`, это path traversal при скачивании пакетов во время установки;
- работающее приложение (Flask) setuptools не вызывает и ничего не скачивает, так что в контейнере её не через что эксплуатировать;
- строку уберу, когда выйдет новый `python:3.12-slim` с setuptools 78.1.1 или новее. Если к 1 марта 2027 этого не случится, всё равно вернусь и посмотрю ещё раз.

Если сравнивать два пути. Починка лучше тем, что дыра закрыта, но сборка становится менее предсказуемой,  образ растёт, и, как оказалось, не всё так обновляется. Подавление даёт зелёный пайплайн и записанное решение, но про него надо не забыть.

`.trivyignore`:

```
CVE-2025-47273 # setuptools 70.3.0, фикс в 78.1.1; path traversal в PackageIndex при скачивании пакетов; в рантайме Flask-приложения setuptools не используется; пересмотреть при обновлении python:3.12-slim, не позже 01.03.2027
```

## Задание 4. Сломанный пайплайн

Ошибки нашёл по очереди, по логам:

1. Лишний отступ у шага `- run: ruff check app`. Он оказался вложен в предыдущий шаг, YAML стал невалидным, и GitHub даже не запустил джобы. Выровнял отступ.
2. В имени образа были заглавные буквы (`DEMO-APP`), docker ругался `repository name must be lowercase`. Поменял на `ghcr.io/escorpio1/pipeline-lab`.
3. Перед пушем не было логина в GHCR, пуш падал с `denied`. Добавил `docker/login-action@v3` с `GITHUB_TOKEN` перед шагом пуша.

Ошибки по порядку:

![](docs/screenshots/t4-err1.jpg)
![](docs/screenshots/t4-err2.jpg)
![](docs/screenshots/t4-err3.jpg)

После третьего исправления всё зелёное:

![](docs/screenshots/t4-green.jpg)

Потом удалил `broken.yml`, чтобы он не дублировал основной пайплайн.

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

Чтобы проверить, что тест честный, сломал `/health`: он стал отдавать 500. Тест `test_health_is_ok` на это время пропустил, иначе прогон упал бы ещё на pytest и до smoke бы не дошёл. Джоба smoke упала:

![](docs/screenshots/t5-red.jpg)

Откатил изменение через `git revert`, всё снова зелёное:

![](docs/screenshots/t5-green.jpg)

## Задание 6. Promotion staging и release

Создал в Artifactory два локальных docker-репозитория, `docker-staging-local` и `docker-release-local`. Положил образ в staging и скопировал в release:

```bash
docker login localhost:8081
docker pull --platform linux/amd64 localhost:8081/docker/escorpio1/pipeline-lab:1.0.0
docker tag  localhost:8081/docker/escorpio1/pipeline-lab:1.0.0 \
            localhost:8081/docker-staging-local/pipeline-lab:1.0.0
docker push localhost:8081/docker-staging-local/pipeline-lab:1.0.0

jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=1.0.0 --copy
jf rt s "docker-release-local/"
```

![](docs/screenshots/t6-promote.png)

У `docker-promote` три аргумента: имя образа, откуда и куда. `--source-tag` говорит, какой тег переносить, без него уедут все. `--copy` нужен, чтобы образ скопировался, а не переместился, и остался в staging.

Деплой теперь берёт образ из release:

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:${APP_TAG:-1.0.0}
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

Чем promotion лучше, чем сразу пушить в release. В release попадает тот же самый образ (тот же digest), который проверили в staging, его никто не пересобирает. Писать в release можно разрешить только promotion, тогда туда случайно не попадёт непроверенная сборка. И в Artifactory видно, что и когда перенесли.

## Задание 7. Откат

Добавил в ответ `/` поле `release`, выпустил `v1.0.1`, провёл через staging в release и задеплоил. Потом сделал вид, что версия сломана, и откатился на 1.0.0:

```bash
# новая версия
APP_TAG=1.0.1 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080   # версия 1.0.1, есть поле release

# откат, ничего не пересобираю
time APP_TAG=1.0.0 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080   # снова 1.0.0
```

![](docs/screenshots/t8-5-rollback.jpg)

1. Выпуск новой версии занял несколько минут (пайплайн плюс promotion), а откат пару секунд. Образ уже лежит в реестре и даже в локальном кэше docker, надо только пересоздать контейнер.
2. Если бы образы собирались прямо на сервере при деплое, откат означал бы пересборку старого коммита. Это долго, и результат мог бы отличаться от того, что работало раньше: за это время обновились базовый образ и пакеты. Сборка вообще могла бы упасть.
3. `latest` для отката не годится, он уже указывает на сломанную версию. Хэш или номер версии не меняются и всегда указывают на конкретную проверенную сборку.

## Задание 8. Полный цикл

- [x] лишних workflow нет, `broken.yml` удалён

![](docs/screenshots/t8-1-workflows.png)

- [x] `.trivyignore` с объяснением

![](docs/screenshots/t8-2-trivyignore.png)

- [x] пайплайн зелёный и по тегу, и по ветке main

![](docs/screenshots/t8-3-green.jpg)

Список прогонов, зелёные и по `main`, и по тегу:

![](docs/screenshots/t8-3-list.png)

- [x] деплой идёт из `docker-release-local`

![](docs/screenshots/t8-4-deploy.png)

- [x] откат к 1.0.0 занимает меньше минуты (скрин выше, в задании 7)

```
$ curl localhost:8080/health
{"status":"ok"}
$ curl localhost:8080
{"service":"demo-app","version":"1.0.0"}
```

## С чем пришлось повозиться

Свежий JCR (`artifactory-jcr:latest`) не запускался. Роутер всё время ждал сервис `jfbus` (`Missing required services: [jfbus]`), а UI отвечал 503. Я вычитал, что в новых версиях JFrog этот сервис включён по умолчанию, но в одном docker-контейнере он не стартует. Добавил `docker-compose.override.yml`, где выключил его через `JF_JFBUS_ENABLED=false`, и после перезапуска всё поднялось.

<img width="453" height="173" alt="image" src="https://github.com/user-attachments/assets/d38f498e-e4ae-47fc-b677-916d38796637" />


У меня Mac на Apple Silicon, и `docker pull` сначала падал с `no matching manifest for linux/arm64/v8`. CI собирает образ только под `linux/amd64`. Решил так: при pull указываю `--platform linux/amd64`, а в compose-файлах `platform: linux/amd64`, Docker Desktop запускает такой образ в эмуляции. По-хорошему можно было бы собирать сразу под две платформы через `platforms: linux/amd64,linux/arm64` в build-push-action.
