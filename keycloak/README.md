# Загрузка тестовых клиентов в Keycloak через Partial Import

Шаблон: [`partial-import-clients.template.json`](partial-import-clients.template.json).
Совместим с Keycloak 17 (Quarkus) и Keycloak 21+ — формат client representation в этих версиях одинаков.

В шаблоне три эталонных клиента — по одному на каждый тип, встречающийся в НТ-сценариях:

| clientId | Тип | Аутентификация | Флоу |
|---|---|---|---|
| `nt-client-confidential-001` | confidential | `client-secret` | client_credentials (сервис-сервис) |
| `nt-client-x509-001` | confidential | `client-x509` (файловый сертификат, mTLS) | client_credentials |
| `nt-client-public-001` | public | — | Authorization Code + PKCE (пользовательский логин) |

## Порядок работы

1. Выгрузите из Новой Афины список клиентов (clientId, тип, способ аутентификации, DN сертификата — что есть).
2. Размножьте подходящий эталонный блок из шаблона под каждый клиент (см. генератор ниже).
3. Замените все значения `CHANGE_ME*`:
   - `secret` — сгенерируйте (`openssl rand -hex 32`) и сложите туда, откуда их заберёт нагрузочный инструмент (Vault, параметры JMeter/Gatling/k6). **Секреты в git не коммитить** — в репозитории живёт только шаблон.
   - `x509.subjectdn` — точный Subject DN клиентского сертификата.
   - `redirectUris` — адреса нагрузочного стенда.
4. Импортируйте файл (два способа ниже).

## Способ 1: через админ-консоль

Realm Settings → вкладка/действие **Partial Import** → выбрать файл → отметить **Clients** → выбрать политику **Skip** (или **Overwrite** для повторной заливки) → Import.

Консоль сама разбирает файл; поле `ifResourceExists` в этом случае игнорируется — политика выбирается в UI.

## Способ 2: через Admin REST API (для CI/CD)

```bash
KC_URL="https://keycloak-nt.example.internal"
REALM="nt-realm"

TOKEN=$(curl -s "$KC_URL/realms/master/protocol/openid-connect/token" \
  -d "grant_type=password" -d "client_id=admin-cli" \
  -d "username=$KC_ADMIN" -d "password=$KC_ADMIN_PASSWORD" | jq -r .access_token)

curl -s -X POST "$KC_URL/admin/realms/$REALM/partialImport" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data @partial-import-clients.json
```

Здесь `ifResourceExists` берётся из файла: `SKIP` — существующие клиенты не трогать, `OVERWRITE` — заменить, `FAIL` — упасть при конфликте. Для идемпотентного перезапуска в CI обычно подходит `OVERWRITE`.

## Генерация 80 клиентов из выгрузки

Пример: выгрузка из Новой Афины в `clients.csv` вида `clientId;type;subjectDn`
(`type`: `secret` | `x509`), генерация итогового файла через `jq`:

```bash
TEMPLATE=partial-import-clients.template.json

jq -n --argjson tpl "$(cat $TEMPLATE)" '
  {ifResourceExists: "OVERWRITE", clients: [inputs]}' <(
  tail -n +2 clients.csv | while IFS=';' read -r id type dn; do
    case "$type" in
      x509)
        jq -c --arg id "$id" --arg dn "$dn" \
          '.clients[] | select(.clientAuthenticatorType=="client-x509")
           | .clientId=$id | .name="НТ: "+$id | .attributes["x509.subjectdn"]=$dn' \
          "$TEMPLATE" ;;
      *)
        jq -c --arg id "$id" --arg secret "$(openssl rand -hex 32)" \
          '.clients[] | select(.clientAuthenticatorType=="client-secret")
           | .clientId=$id | .name="НТ: "+$id | .secret=$secret' \
          "$TEMPLATE" ;;
    esac
  done
) > partial-import-clients.json
```

Сгенерированный `partial-import-clients.json` содержит секреты — он должен попасть в Vault/хранилище артефактов CI, а не в git (добавлен в `.gitignore`).

## Примечания

- **Таймауты сессий.** В шаблоне у сервисных клиентов `client.session.*` = `0` — берутся настройки реалма. «15 минут» из текущего контура — это realm-настройки (Realm Settings → Sessions / Tokens), их можно увеличить на НТ-реалме независимо от версии Keycloak.
- **mTLS.** Для `client-x509` на стенде должен быть настроен TLS-терминатор, пробрасывающий клиентский сертификат в Keycloak (mutual SSL на ingress/reverse proxy + `spi-x509cert-lookup-*` провайдер, если терминация не на самом Keycloak).
- **Scopes и роли.** В шаблоне минимальный набор (`profile`, `roles`). Если токены боевых клиентов несут кастомные scope/роли — добавьте их в реалм до импорта и пропишите в `defaultClientScopes`, иначе профиль токена (и его размер, что важно для НТ) будет нерепрезентативным.
- Partial Import создаёт только перечисленные ресурсы; настройки реалма, флоу и клиент-скоупы он не трогает.
