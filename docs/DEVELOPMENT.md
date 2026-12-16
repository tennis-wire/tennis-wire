# Development

## Prerequisites

- JDK 25 (the Gradle toolchain resolves it automatically)
- Node 24 LTS, pinned in `.nvmrc`
- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- Docker with Compose v2
- ffmpeg (required by the transcription worker for audio extraction)

## Local infrastructure

All shared infrastructure lives in the root `docker-compose.yml`:

```bash
docker compose up -d      # start
docker compose ps         # check
docker compose down       # stop, keep data
docker compose down -v    # stop and wipe all volumes
```

Individual components, when the full stack is not needed:

```bash
docker compose up -d postgres keycloak mailpit   # java services only
docker compose up -d redis minio minio-init      # transcription, avatars
docker compose up -d redis                       # parsing
docker compose up -d postgres keycloak minio minio-init   # content-service with uploads
```

Application services are not containerised yet and are expected to run from the
IDE or the command line against this stack. There is no restart policy: after a
Docker Desktop or machine restart the containers stay down until `up -d`.

| Component | Image | Port | Credentials |
|---|---|---|---|
| PostgreSQL | `postgres:18-alpine` | 5432 | `postgres` / `postgres` (superuser) |
| Redis | `redis:8-alpine` | 6379 | — |
| MinIO (S3 API) | `minio/minio` pinned | 9000 | `minioadmin` / `minioadmin` |
| MinIO console | — | 9001 | `minioadmin` / `minioadmin` |
| Keycloak | `quay.io/keycloak/keycloak` pinned | 8180 | `admin` / `admin` |
| Mailpit (SMTP) | `axllent/mailpit` pinned | 1025 | — |
| Mailpit (web UI) | — | 8025 | — |

These credentials are local development defaults and are intentionally in the
repository. They must never be reused anywhere else.

### Which traffic goes through the gateway

Client traffic only. A browser, the mobile app and `editorial-ui` know one
backend host, the gateway; the service ports are not published outside the
cluster, and CORS is configured on the gateway alone.

Service-to-service traffic deliberately does not. `discussion-service` calls
user-service directly over cluster DNS, because `/internal/**` is not routed
through the gateway and must not be — those endpoints answer to a service
token, not to a person's.

Either way the service checks the token itself: issuer, audience and roles are
verified again behind the gateway, so reaching a service port directly buys
nothing. That is also why a direct `curl` to a service port is a legitimate way
to localise a failure while developing — if a call fails through the gateway on
8090 and succeeds against the service port, the gateway's rules are what to
look at. Prefer the gateway for anything you mean as a check: it is the only
path that exercises both sets of rules.

### Databases

One PostgreSQL instance, one database and one owning role per service. They are
created by `docker/postgres/init/01-create-databases.sh`, which runs **only when
the data volume is empty**. Services connect under their own role, never as the
superuser.

| Service | Database | Role | Password |
|---|---|---|---|
| content-service | `tennis_content` | `content` | `content` |
| discussion-service | `tennis_discussion` | `discussion` | `discussion` |
| user-service | `tennis_users` | `users` | `users` |
| aggregator-service | `tennis_aggregator` | `aggregator` | `aggregator` |

To add a service, append a `create_service_db` line to the init script, then
either recreate the volume:

```bash
docker compose down -v && docker compose up -d   # wipes all local data
```

or apply the same change to the running instance:

```bash
docker compose exec postgres psql -U postgres \
  -c "CREATE ROLE <role> WITH LOGIN PASSWORD '<password>'" \
  -c "CREATE DATABASE <db> OWNER <role>"
```

Two separate `-c` flags, not one with both statements: psql wraps a single
command string in an implicit transaction, and `CREATE DATABASE` cannot run
inside one. The init script above gets away with a heredoc because statements
read from stdin are each sent on their own, in autocommit.

The PostgreSQL major version is pinned in two places that must move together:
the root `docker-compose.yml` and `TestcontainersConfiguration` in each Java
service (content-service, discussion-service).

Note for PostgreSQL 18+: the data volume mounts at `/var/lib/postgresql`, not
`/var/lib/postgresql/data`. The entrypoint refuses to start if it finds a mount
at the old path.

### Object storage

MinIO emulates S3 locally. The `transcription` bucket is created on startup by
the one-shot `minio-init` container, which exits once done and therefore does
not appear in `docker compose ps` (use `ps -a`).

The `avatars` bucket comes from the same container and is public-read
(`mc anonymous set download`): browsers load avatars straight from
`http://localhost:9000/avatars/<size>/<key>`, the way they will from the
production bucket's own domain. Keys are random and never reused, so each object
is written once with a year-long `immutable` Cache-Control. Locally the
anonymous policy also lets anyone list the bucket; public access on R2 does not.
The production bucket (Cloudflare R2) and its domain do not exist yet.

The `media` bucket is public-read as well: content-service writes covers and
article-body images whose URLs are embedded directly in article HTML. Unlike
transcription results, these URLs must outlive any signature. Keys are random,
so a draft's cover is unlisted rather than secret.

An object in `media` is served straight from
`http://localhost:9000/media/<key>`.

The MinIO community edition is archived upstream: the image is pinned to the
last release published to Docker Hub and will not receive updates. This is
acceptable for a local-only emulator; production object storage is a separate
decision. The community console is a read-only object
browser — bucket administration is done with `mc`.

### Identity

Keycloak holds identity only: who someone is, which roles they have, which
tokens they get. Everything else about a user lives in the services.

The realm is imported from `docker/keycloak/import/tennis-wire-realm.json` at
container creation. There is **no volume**: the container keeps its H2 store on
its own filesystem, so recreating it wipes the realm and reimports the file.
That is what keeps the file the single source of truth.

```bash
docker compose up -d --force-recreate keycloak   # after editing the realm file
```

`docker compose restart keycloak` keeps the filesystem and does **not**
reimport. Neither does plain `up -d` when only the mounted JSON changed. The
log line to look for is `Import finished successfully`; `Strategy:
IGNORE_EXISTING` above it means an existing realm is left alone.

The file is written by hand and is not a Keycloak export. Use the admin console
at <http://localhost:8180> to try things out, then port the result back into the
JSON yourself. Three reasons not to export:

- `kc.sh export` cannot run against a live `start-dev` server — the H2 file is
  locked by the running process, and there is no volume to export from once the
  container is gone.
- Partial export from the console omits users entirely and replaces client
  secrets with asterisks.
- A full export is thousands of lines of generated UUIDs, which makes every
  diff unreadable.

Keep the file small and describe only what is ours. Keycloak creates the
built-in client scopes, authentication flows and `default-roles-tennis-wire`
itself. One trap worth knowing: a realm-level `clientScopes` array **replaces**
the built-in scopes rather than adding to them, which strips `roles`, `profile`
and `email` from every client and produces tokens with no `realm_access.roles`.
That is why the audience mapper is repeated on each client instead.

Local principals:

| Principal | Credentials | Groups and roles |
|---|---|---|
| `dev` | `dev` / `dev` | `/staff/admins` and `/staff/chief-editors`: `admin` (so also `author`, `moderator` and `user`), `chief-editor`, `staff`, `realm-management` `realm-admin`; plus `offline_access` |
| `reader` | `reader` / `reader` | `/readers`: `user`; plus `offline_access` |
| `moderator` | `moderator` / `moderator` | `/staff/moderators`: `moderator`, `user`, `staff`; plus `offline_access` |
| `author` | `author` / `author` | `/staff/authors`: `author`, `user`, `staff`; plus `offline_access` |
| `moderation-bot` | client secret `dev-moderation-bot-secret` | `moderator-bot` |
| `user-service` | client secret `dev-user-service-secret` | `service`, plus `realm-management`: `manage-users`, `view-realm` |
| `discussion-service` | client secret `dev-discussion-service-secret` | `service` |
| `parsing-service` | client secret `dev-parsing-service-secret` | `parser`: aggregator-service `/internal/**` only |

`moderator` exists because `dev` is not a moderator in the shape production
has: `admin` is composite and hands it `author` and `user` as well, so a check
a real moderator would fail passes on `dev`. Moderation records who acted, and
that identity is a reader profile in `user-service`, so a moderator needs
`user`. The fixture gets it from `/staff`, as every member of staff does.

`author` exists for the same reason on the editorial side. `dev` carries
`chief-editor` through `admin`, so it never hits the limits a plain author has:
someone else's published article, unpublishing, resetting another person's
pending edit. Ownership and the edit lock need two people with different
rights, and `author` with `dev` are those two. Both also carry `offline_access`,
which a staff account made in the console gets from the default roles, and
`user` from `/staff`: signing in on the site needs both, and without
`offline_access` there is no offline session (see the note on `reader` under
Readers below). `moderator` carries `offline_access` for the same reason, so
that it too can sign in on the site, where it is a reader like every other
member of staff (see Role scope below).

`dev` is also the realm's admin account: `/staff/admins` carries
`realm-management` `realm-admin`, so a `dev` token from `dev-cli` opens the
realm's admin REST API. A token from `editorial-ui` does not (see Role scope
below).

`dev-cli` is a password-grant client that exists only for `curl` and for the
gateway integration test. ROPC is deprecated in OAuth 2.1; this client must
never appear in a deployed realm.

Through the gateway its token reaches no staff route, whatever roles it carries:
the editorial paths, poll writes, moderation and `DELETE /api/users/{id}` take a
token whose `azp` is `editorial-ui`, and the bot's reports one from
`moderation-bot`; anything else is 403. The services behind do not look at
`azp`, so a `curl` with a `dev-cli` token goes to the service port directly.

```bash
TOKEN=$(curl -s -d grant_type=password -d client_id=dev-cli \
  -d username=dev -d password=dev \
  http://localhost:8180/realms/tennis-wire/protocol/openid-connect/token \
  | jq -r .access_token)

echo "$TOKEN" | jq -R 'split(".")[1] | @base64d | fromjson | {aud, azp, realm_access}'
```

#### Readers

The realm allows self-registration. The username **is** the email address:
there is no separate username field, because the public display name lives in
`user-service`, not here. A new account must confirm its address before it can
log in, and lands in the default group `readers`, which carries the `user` role.

Default groups apply to accounts created outside the realm file — by
registration, identity brokering, the admin console or the admin API — and not
to accounts declared in it. A staff account created by an admin therefore lands
in `readers` too, and is moved out of it into its `/staff/...` group. `/staff`
carries `user` itself, so someone on the team who comments on an article is
still a reader like anyone else, while staying out of the group `user-service`
is to be confined to (`architecture/staff.md` §5, §8).

The other half of that rule is easy to trip over. An account declared in the
realm file gets exactly the roles and groups listed for it and nothing besides — Keycloak
skips both default roles and default groups on import. That is what keeps the
service accounts above free of `user`, and it is also why `reader` carries
`offline_access` explicitly: the client scope of that name is gated on the realm
role of the same name, and a user without the role is turned away at the code
exchange with `not_allowed`, "Offline tokens not allowed for the user or
client" (seen on 26.7.3 with `moderator`, before it had the role). Whatever a
fixture is meant to exercise has to be spelled out on the fixture.

`editorial-ui` carries one more mapper of its own: realm roles into the **id**
token. The built-in `roles` scope puts them in the access token, which is
addressed to the services — a browser app reading it would be opening a token
written for someone else. The id token is the one issued to the client, so that
is where a screen decides whether to offer a moderator-only page. Composites are
expanded on the way in, so `dev` arrives in `editorial-ui` carrying `moderator`.

`public-web` and `mobile` carry no staff roles at all (see Role scope below)
and get a `groups` mapper instead: full group paths, `/readers` or
`/staff/...`, in the id and the access token. The site reads the id token's:
`/staff/authors` or `/staff/chief-editors` shows the link to the editor, any
`/staff/...` group, or no claim at all, swaps the deletion on `/me` for a note.
Keycloak leaves the claim out for an account in no group rather than sending an
empty list. Hiding a page or a link is a convenience and never a control: the
gateway and the service each check the role again, and neither trusts that the
browser did.

To register locally, open <http://localhost:8180/realms/tennis-wire/account>,
follow the sign-in link and choose Register. Keycloak sends the confirmation
mail to Mailpit; read it at <http://localhost:8025> and follow the link.

Mailpit accepts everything and delivers nothing. It has no volume, so the
mailbox is empty again after `down -v` — as is the realm itself.

#### Google

The Google button is a realm-level identity provider, so it shows up on the
login page of every client that uses this realm — `public-web`, `mobile` and
`editorial-ui` alike. `trustEmail` is on: an address that arrives from Google
counts as confirmed and the reader skips the verification mail. `syncMode` is
`IMPORT`, so a profile is copied on first login and never overwritten
afterwards; the name shown on the site lives in `user-service` anyway.

Everything else is left at the Keycloak default, the first broker login flow
included. When a Google address matches an account that already registered with
a password, the reader is asked to confirm the link — not signed straight in.
The identity provider names no flow of its own, which in Keycloak 26 means it
falls back to the realm's, and the realm's is the built-in `first broker login`.

The client secret is **not** in the realm file. This repository is public, and
Google scans public repositories for its own credentials and revokes what it
finds. The file carries placeholders:

```json
"config": {
"clientId": "${GOOGLE_CLIENT_ID}",
"clientSecret": "${GOOGLE_CLIENT_SECRET}"
}
```

Two substitutions with the same syntax happen in a row, and it is worth knowing
which one failed. Compose resolves `${GOOGLE_CLIENT_ID}` in `docker-compose.yml`
from `.env` and puts the result in the container's environment. Keycloak then
resolves `${GOOGLE_CLIENT_ID}` in the realm file against that environment, while
reading the file — but only when `keycloak.migration.replace-placeholders` is
set. `kc.sh import` sets it on its own; `start --import-realm` does not, which
is why the compose service passes it as a JVM option:

```yaml
JAVA_OPTS_APPEND: "-Dkeycloak.migration.replace-placeholders=true"
```

Drop that option and nothing breaks loudly: an unresolved placeholder is left in
place as a literal string, the realm imports clean, and the first Google login
fails with `invalid_client` from Google. The canary is the client id, which the
admin API returns in the clear while it masks the secret:

```bash
TOKEN=$(curl -s -d grant_type=password -d client_id=admin-cli \
  -d username=admin -d password=admin \
  http://localhost:8180/realms/master/protocol/openid-connect/token | jq -r .access_token)

curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:8180/admin/realms/tennis-wire/identity-provider/instances/google \
  | jq -r .config.clientId
```

A real id means both substitutions worked. `not-set` means `.env` is missing or
empty. A literal `${GOOGLE_CLIENT_ID}` means the JVM option did not arrive.

Google side: create an OAuth client of type *Web application* and give it one
authorized redirect URI, `http://localhost:8180/realms/tennis-wire/broker/google/endpoint`.
The path is fixed by Keycloak — `/realms/{realm}/broker/{alias}/endpoint`, alias
`google` — and Google matches it exactly, so the port has to be the one the
browser uses. Plain HTTP is accepted for `localhost` and nothing else; a
deployed realm needs its own Google project, its own client and an https URI.

#### Session lengths

Staff and readers get different session lengths out of the same realm. The SSO
session is short for everyone: 30 minutes idle, 8 hours absolute. `public-web`
and `mobile` request the `offline_access` scope, which yields a refresh token
detached from the SSO session and good for 30 days of inactivity. Since Keycloak
26.1 such a login leaves no SSO session of its own, only the offline one: nothing
signs a reader of the site in silently, and `/api/auth/login` shows the login
page again unless another client's SSO session is alive in the same browser.
Every other client, `editorial-ui` included, has `offline_access` removed from
its optional scopes and cannot ask for one:

```bash
curl -s -d grant_type=password -d client_id=dev-cli -d scope=offline_access \
  -d username=reader -d password=reader \
  http://localhost:8180/realms/tennis-wire/protocol/openid-connect/token
# {"error":"invalid_scope","error_description":"Invalid scopes: offline_access"}
```

This is per-client scope assignment, not the realm-level `clientScopes` array
described above, which defines the scopes themselves and must be left alone. The
trap here is the same shape one level down: naming either list on a client makes
that client manage **both**. The moment `optionalClientScopes` appears, the
inherited defaults are dropped as well, `roles` goes with them, and tokens come
back without `realm_access.roles` — valid, correctly audienced, and authorised
for nothing. So both lists are written out in full on every client and both
match what Keycloak assigns by default, apart from the one scope actually in
question.

Keycloak's own clients (`account`, `admin-cli`, `security-admin-console` and the
rest) are not described in the realm file and keep `offline_access`. None of
them carries the `tennis-wire-api` audience mapper, so our services reject their
tokens anyway.

#### Role scope

`public-web` and `mobile` have `fullScopeAllowed` off. Their tokens carry only
the realm roles listed for them under `scopeMappings` — `user` for both — plus
`offline_access`, which comes with the client scope of that name rather than
through the client's own list. Staff who sign in on the site are readers there:
no staff role reaches either token, and the site tells staff by `groups`
instead. Without this an admin who opened an article
would leave every role he has in the site's offline session for up to 180 days,
behind a proxy that forwards moderation and account deletion as readily as
comments.

`editorial-ui` has `fullScopeAllowed` off too, with `user`, `author`,
`chief-editor`, `moderator` and `admin` in its `scopeMappings`: every staff
role, but not the `staff` marker and not the `realm-management` roles `dev`
gets from `/staff/admins`. The admin REST API takes roles from the access token
and checks them against the scope of the client that issued it, so with the
full scope the editor's token, which lives in the browser, would open the realm
to any XSS in the editor. `dev-cli` keeps the full scope and does get in; it
never leaves a local realm.

To see what a client would issue for someone: admin console, Clients →
`public-web` (or `editorial-ui`) → Client scopes → Evaluate, pick the user,
Generated access token. `GatewayKeycloakIT` pins the same through a real code
flow.

#### Login theme

Every page Keycloak draws for the realm — sign-in, registration, password reset,
email verification, errors, logout — uses the `tennis-wire` theme in
`docker/keycloak/themes/tennis-wire/login`, mounted into the container. It
changes how the pages look, not what the flow does. `parent=base`, so a page
the theme does not override still works and is styled by `css/login.css`
through the `kc*` classes in `theme.properties` and plain element selectors.
Overridden are only `template.ftl` (the frame: brand panel, or on registration
the panel with what an account gives), `login.ftl` and `login-verify-email.ftl`.

- The look is the site's default, Court Green with Editorial Classic, copied
  from `apps/public-web/theme/palettes.ts`: Keycloak serves these pages itself
  and cannot see the palette a reader chose on the site. Light or dark follows
  the device. The fonts are self-hosted in the theme, latin and cyrillic.
- The pages are in Russian by default (`defaultLocale: ru`), with English
  texts in `messages_en.properties` for the English site; the language
  switcher is not drawn. Texts the site needs to read differently from
  Keycloak's own Russian are overridden in `messages_ru.properties`.
- "Back to the site" and the wordmark link to the client's `baseUrl`, set for
  `public-web` and `editorial-ui`; a client without one gets neither link.
- The wordmark (`tw.ftl`) is a copy of `apps/public-web/components/Wordmark.tsx`
  and the favicons in `resources/img` are copies of
  `apps/editorial-ui/public/favicon*`: a new logo or icon goes here too.
- The Telegram tile is drawn as "coming" until the realm has an identity
  provider with the alias `telegram`; then it is a real button, with no change
  to the theme.

`start-dev` does not cache themes, so an edit shows on the next page load
without a restart. A realm setting (`loginTheme`, locales, `baseUrl`) needs the
recreate above. A deployed Keycloak has to get the theme some other way — a
mount or an image that copies it into `/opt/keycloak/themes` — and a production
build caches it.

#### Lockout and events

Brute-force detection is on with Keycloak's defaults: 30 failed passwords within
12 hours lock the account for a minute, growing to 15; two failures less than a
second apart lock it for a minute straight away. A locked account sees the usual
wrong-credentials message. A fixture locked while testing is released on
its page in the admin console (Temporarily locked), or by recreating the
container.

Admin events — roles granted, passwords reset, accounts disabled, whether from
the console or through the admin API — are recorded without representations and
kept for 90 days: Realm settings → Events → Admin events, or
`GET /admin/realms/tennis-wire/admin-events`.

Login events are kept for 30 days: admin console → Events → User events. Worth
checking first when a registration mail does not arrive or a login fails for no
visible reason.

The gateway validates tokens against this realm, so it needs Keycloak running
before it can serve anything that is not anonymous. It does start without it —
the issuer is resolved lazily — and only fails when a request carries a token.

To read the gateway's own routing table, run it under the `local` profile and
present an admin token:

```bash
./gradlew :api-gateway:bootRun --args='--spring.profiles.active=local'
curl -s -H "Authorization: Bearer $TOKEN" localhost:8090/actuator/gateway
```

`/actuator/health` stays anonymous for the probes but only shows components to
a token with the admin role.

Production is a separate problem, deliberately unsolved: `--import-realm` only
creates a realm that does not exist yet and never updates one, so it is not a
configuration-management mechanism. What must not drift between local and
production are the role, client and scope names, and those are fixed in
`architecture/auth.md`, not here. The reverse holds too: the SMTP host and
every client secret in the file are local values that a deployed realm has to
override.

## Services

All browser and mobile traffic goes through the gateway, including the
editorial UI: the frontends know one backend host and nothing else.

CORS lives only on the gateway. The services behind it have none, so pointing
a frontend straight at `:8080` or `:8001` will fail preflight — that is the
intended behaviour, not a misconfiguration.

| Service | Port | Notes |
|---|---|---|
| api-gateway | 8090 | routes `/api/**` to the services below; terminates CORS |
| editorial-bff | 8080 | AI chat and translation |
| content-service | 8091 | requires PostgreSQL; MinIO for image uploads |
| discussion-service | 8093 | requires PostgreSQL |
| user-service | 8092 | requires PostgreSQL |
| transcription-service | 8001 | requires Redis + MinIO |
| parsing-service | — | a worker, no port; requires Redis |
| aggregator-service | 8095 | requires PostgreSQL; the gateway routes `/api/aggregator/**` only |
| editorial-ui (Vite) | 5173 | |
| public-web (Next.js) | 3000 | |
| mobile (Expo dev server) | 8081 | |

### Java services

```bash
./gradlew :content-service:bootRun
./gradlew :discussion-service:bootRun
./gradlew :user-service:bootRun
./gradlew :aggregator-service:bootRun
./gradlew :editorial-bff:bootRun
./gradlew :api-gateway:bootRun
```

SQL with bound values and DEBUG from the service's own package are logged only
under the `local` profile, since the bound values carry reader texts and names:
`./gradlew :discussion-service:bootRun --args='--spring.profiles.active=local'`.
The same goes for content-service and user-service.

Datasource settings are overridable via `DB_HOST`, `DB_PORT`, `DB_NAME`,
`DB_USERNAME` and `DB_PASSWORD`.

api-gateway keeps its rate-limit buckets in Redis, over `REDIS_HOST`
(`localhost`) and `REDIS_PORT` (`6379`). Without Redis the limiter fails open —
a request it cannot count goes through — so the gateway keeps serving and only
the counting is gone. Its Redis health indicator is switched off for that
reason: reporting DOWN would take the gateway out of rotation over a degraded
guardrail. The numbers themselves live under `gateway.rate-limit` and are tuned
by configuration rather than a rebuild.

`gateway.rate-limit.trusted-proxies` is how many proxies append to
`X-Forwarded-For` in front of the gateway; the address is counted that far from
the right, because the nearest proxy writes last and everything to its left
arrived in the request. One is right for ingress alone. **Put a CDN in front and
this has to go up**, or the last entry becomes the CDN's own address and every
anonymous reader shares one bucket. With no forwarded chain at all the peer of
the connection answers, which is what makes the address bucket work locally.

`REPORT_HASH_KEY` is the key a reporter's identity is hashed under before it is
stored, so that a repeat complaint can be recognised without keeping who
complained. It has a development default and must be overridden anywhere else:
author ids travel with every comment, so an unkeyed hash of the same pair could
be recomputed for each known reader until one matched. Failure is silent —
reports keep working, and only the anonymity is gone. Rotating the key resets
deduplication (everyone may report once more) and costs no data.

discussion-service calls user-service directly, over `USER_SERVICE_URL`
(`http://localhost:8092` by default) and never through the gateway. Without it
running, an authenticated read, any write and `scripts/smoke.sh` answer 503:
comments carry the reader's platform id and their author's display name, and
both of those live in user-service. Anonymous reads are unaffected.

user-service calls two things of its own, both as itself rather than on behalf
of whoever is on the line. Keycloak's admin API over `KEYCLOAK_BASE_URL`
(`http://localhost:8180`) and `KEYCLOAK_REALM` (`tennis-wire`), authenticating
with `USER_SERVICE_CLIENT_SECRET` — the server root and not the issuer, because
the admin API sits above the realm. And discussion-service over
`DISCUSSION_SERVICE_URL` (`http://localhost:8093`), on its own port and never
through the gateway, to take away what a reader who has left wrote.

aggregator-service keeps the newsroom's working feed: the catalog of sources and
the news the collector sends (design §5.1). `/internal/**` is for the collector's
token (`parsing-service`, role `parser`): the source list
(`PUT /internal/sources`), health snapshots (`PUT /internal/sources/{key}/health`)
and news in batches of up to 100 (`POST /internal/items`), each item answered on
its own — created, updated, ignored (an update of a deleted item) or rejected.
The gateway never routes it. An item is deleted whole 30 days after it arrived,
by a job once an hour (`aggregator.expiry.*`). To try it with `curl`, a collector
token:

```bash
curl -s -d grant_type=client_credentials -d client_id=parsing-service \
  -d client_secret=dev-parsing-service-secret \
  http://localhost:8180/realms/tennis-wire/protocol/openid-connect/token
```

The newsroom's side is `/api/aggregator/**`, for `author` (design §5.2): the
feed newest arrival first, by cursor (`GET /items?source=&language=&search=&cursor=`),
an item whole (`GET /items/{id}`, `GET /items/by-url?url=`), deletion
(`DELETE /items/{id}`) and the sources with their health (`GET /sources`). The
gateway takes only an `editorial-ui` token there, so a `dev-cli` token goes to
the service port:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  'http://localhost:8095/api/aggregator/items?limit=5&search=sinner'
```

Avatars live in the `avatars` bucket, which user-service writes over the S3 API
(`tw.media.*` in `application.yaml`, overridden by `MEDIA_PUBLIC_BASE_URL`,
`MEDIA_S3_ENDPOINT`, `MEDIA_S3_REGION`, `MEDIA_BUCKET`, `MEDIA_S3_ACCESS_KEY` and
`MEDIA_S3_SECRET_KEY`; the defaults are local MinIO) and never serves itself. An
upload (`POST /api/users/me/avatar`, multipart field `file`, up to 5 MB, JPEG, PNG
or WebP) is decoded and drawn anew into two JPEG squares, 96 and 288 px, under
`96/<key>` and `288/<key>`; the profile keeps only the key, and the URLs are
built from `MEDIA_PUBLIC_BASE_URL`. Nothing of the upload but its pixels is
kept, EXIF included. Without MinIO an upload answers 503 and the rest of the
service works. Objects a profile no longer points at are deleted once the change
has committed; if the bucket does not answer then, they stay behind. Moderators
review new avatars in a queue of their own, `GET /api/users/moderation/avatars`
(in editorial-ui: `/moderation/avatars`),
and pass or take one down; taking one down is not counted against the reader.

Deleting an account finishes out of band: a job passes once a minute over the
accounts on their way out, closing the identity, waiting until a token issued
before that could no longer be good, erasing the trace, and deleting the profile
and the account. Without Keycloak it cannot learn how long a token stays good
and skips the pass rather than guess; without discussion-service the trace stays
and the account is not deleted. It comes back to both next minute, and the
request itself answers 202 either way — the deletion is written down and will
happen. `user.erasure.*` in `application.yaml` holds the intervals.

The request itself wants a recent login: `auth_time` in the token no older than
`user.deletion.login-max-age` (5 minutes), otherwise 401
`REAUTHENTICATION_REQUIRED` with an RFC 9470 `WWW-Authenticate` challenge. A token
without `auth_time` counts as an old login. The site sends the reader through
`/api/auth/login?prompt=login` right before the last button.

Staff are refused before that, with 409 `STAFF_ACCOUNT`: a `/staff/...` group in
the `groups` claim, or no `groups` claim at all. Only `public-web` and `mobile`
map groups, so a `dev-cli` token gets 409 whoever it belongs to; deleting one's
own account is tried from the site, as `reader`. `DELETE /api/users/{id}`
(`admin`) wants the same recent login, which a fresh `dev` token from `dev-cli`
has if sent to user-service on 8092 (the gateway takes only an `editorial-ui`
token there), and asks Keycloak for the target's groups before writing anything:
409 `STAFF_ACCOUNT` for staff, 503 when Keycloak does not answer or does not
know the account.

### Transcription service

```bash
cd transcription-service
cp .env.example .env
uv sync
uv run python -m transcription.main                       # API
uv run arq transcription.worker.tasks.WorkerSettings      # worker
```

Set `WHISPER_DEVICE=cpu` in `.env` on machines without an NVIDIA GPU.

Like the Java services, it validates the token itself against Keycloak
(`KEYCLOAK_ISSUER_URI`), so start Keycloak first; `/api/health` is the only
path that works without it. A job is visible only to the author who started
it, and `GET /api/transcribe/jobs` lists the caller's own.

### Parsing service

```bash
cd parsing-service
cp .env.example .env
uv sync
uv run python -m parsing run-once                       # every enabled source, once, to files
uv run python -m parsing run-once --source bounces --limit 10 --ignore-seen
uv run python -m parsing run-once --to-aggregator       # as the worker does
uv run arq parsing.worker.WorkerSettings                # on schedule, to the aggregator
```

It collects news from the sources in `sources.yaml`
([architecture/aggregator.md](../architecture/aggregator.md)). The worker sends
them to aggregator-service (`AGGREGATOR_URL`, `http://localhost:8095`) under the
collector's own token, which it gets from Keycloak (`KEYCLOAK_ISSUER_URI`,
`CLIENT_ID` `parsing-service`, `CLIENT_SECRET`), so both have to be up. On every
tick it also sends the aggregator its list of sources and, when a source's
health changes, a snapshot. If the aggregator does not answer, runs fail and
nothing is marked seen: the next run takes it all again. `SINK=files` makes the
worker write to files instead.

`run-once` writes to `OUTPUT_DIR` (`out/`) unless told `--to-aggregator`:
`items-<date>.jsonl`, `changes.jsonl`, `runs.jsonl`, and the pages the text came
from under `html/`. That is how a source is checked without the aggregator.

An entry older than its source's `max_age` (12 hours unless the profile says
otherwise) is not news and is not taken; the feed dates it, or the page when the
feed has none. Seen addresses are remembered for a day, only so that a fresh
article in every poll is not fetched again. `--ignore-seen` takes entries of any
age, for checking a source on its last articles.

State — feed validators, articles seen, the schedule, pauses after a block —
lives in Redis database 1, and the worker's jobs in the queue `arq:parsing`. The
transcription worker uses database 0 and arq's default queue, so neither takes
the other's jobs. `run-once` shares the state with the worker: a source run by
hand is not collected again on schedule. `--ignore-seen` collects it anyway, and
with `--limit 10` it is the check of a new source on its last ten articles
(design §4.3). To start from nothing:
`docker compose exec redis redis-cli -n 1 flushdb`.

A tick once a minute enqueues the sources whose `interval` has passed, reading
`sources.yaml` afresh, so an edit applies without a restart. A source that
refuses us (403, 429, an anti-bot page, a consent wall) is paused, from one
minute doubling up to an hour, and its line in `runs.jsonl` says how it was
refused. `BOT_CONTACT` goes into the User-Agent
(`TennisWireBot/0.1.0 (+contact)`) and is filled before deployment.

`uv run python -m parsing health` prints one line per source — last run, last
new item, failures in a row, the share of pages lost — and its problems:
blocked for over an hour, failing in a row, losing pages, gone quiet. The exit
code is 1 when any source has one. The worker logs `source_unhealthy` when a
problem appears and `source_recovered` when it clears (design §4.11).

### Frontends

Each app under `apps/` has its own `package-lock.json` and is installed
separately — there is no workspace root.

```bash
cd apps/editorial-ui && npm ci && npm run dev     # :5173
cd apps/public-web   && npm ci && npm run dev     # :3000
cd apps/mobile       && npm ci && npm start       # Expo
```

`public-web` needs configuration of its own: copy `apps/public-web/.env.example`
to `.env.local` and fill in `SESSION_PASSWORD` with `openssl rand -base64 32`.
The rest of the file has working local defaults. Nothing there is secret except
that password, and `.env.local` is git-ignored anyway.

Signing in needs Keycloak; anything the reader does afterwards needs the gateway
and `user-service` behind it. Article pages read `content-service` through the
gateway, and the comments under them read `discussion-service`, which in turn
needs `user-service` for the names. So the useful local set is `postgres`,
`keycloak` and `redis` in compose plus `api-gateway`, `content-service`,
`user-service` and `discussion-service` from the IDE. Each failure stays where
it happens: with the gateway down the home page still renders and the header
falls back to a sign-in link, an article page answers with Next's error page,
and a comments block shows "не удалось загрузить" with a retry while the article
above it stays put.

The session lives in cookies the browser cannot read and the server never hands
out: `tw_session` holds the tokens, `tw_idt` the id_token for the logout hint,
and `tw_flow` exists only between `/api/auth/login` and the callback. Their
contents and the proxy that uses them are described in `architecture/auth.md`.

Formatting is shared: a single `.prettierrc` at the repository root applies to
all three apps, each of which keeps its own `.prettierignore`. ESLint config is
per app.

`apps/mobile/.npmrc` sets `legacy-peer-deps=true` and is committed on purpose,
so that CI resolves peers the same way a local install does. The reason is
documented in the file itself.

Expo dependencies are updated with `expo install --fix`, never with
`npm update`. Renovate is configured accordingly: mobile packages are grouped
into one PR and majors are disabled, because a major there means an SDK bump.

public-web stays on ESLint 9: `eslint-plugin-react`, which `eslint-config-next`
brings in, crashes on ESLint 10. Renovate does not open that major by itself; it
waits in the Dependency Dashboard, and its checkbox opens the PR once the plugin
supports 10.

#### editorial-ui and Keycloak

Signing in needs the realm running: `docker compose up -d keycloak`. `/desk` and
`/editor` need the `author` role: `dev` / `dev` and `author` / `author` get in.
`admin` / `admin` is the bootstrap admin of the `master` realm and cannot.

Tokens are held in memory, so every reload runs the authorization code flow
again. While the SSO cookie lives that is silent — expect a brief flash, not a
login form. Nothing of the session reaches `localStorage`; the only thing there
is what the editor has not saved to the server yet, keyed by the user's `sub` and
the article.

There are two Vite entry points: `index.html` and `popup-callback.html`. The
second is where Keycloak lands the re-authentication popup, and it is listed in
`build.rollupOptions.input` — the dev server serves any root-level HTML on its
own, but a build only emits what is listed. A third page means editing that
list.

Redirect URIs in the realm are exact paths rather than `http://localhost:5173/*`.
Adding a route Keycloak has to redirect to means editing the realm file and
recreating the container, as above. A rejected URI shows as `Invalid parameter:
redirect_uri` on a Keycloak page.

The editor keeps only pictures from the media bucket: one pasted or dropped
from another site is left out, and content-service refuses a save that has one.
It knows the bucket by `VITE_MEDIA_BASE_URL` (`http://localhost:9000/media` by
default), which has to match content-service's `MEDIA_PUBLIC_BASE_URL` on every
stand. If they differ, the editor drops the pictures it has just uploaded.

Tests run under `vitest`. The request-policy tests need no DOM and use the
default `node` environment; component tests opt into jsdom with a
`// @vitest-environment jsdom` comment on their first line, so there is no
global jsdom cost.

MUI 9 no longer accepts system props on `Stack`: `alignItems="center"` does not
compile and belongs in `sx`.

## Checks

```bash
./gradlew check                       # spotless, PMD, SpotBugs, tests
./gradlew :<module>:build             # the same for one module
./gradlew :<module>:test              # tests only — no PMD, no SpotBugs

cd transcription-service              # and parsing-service: the same four
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest

cd apps/<app>                         # editorial-ui | public-web | mobile
npx prettier . --check
npm run lint
npx tsc -b                            # editorial-ui
npx tsc --noEmit                      # mobile
npm run build                         # editorial-ui, public-web (next build type-checks)
```

## CI

One workflow, `.github/workflows/ci.yml`, running the same checks as above. Its
jobs `java`, `transcription-service`, `parsing-service`, `editorial-ui`,
`public-web` and `mobile` are the required checks on `main`.

On a pull request a first job, `changes`, looks at what the pull request changes
against the base branch as it stands, and each area job runs only if its files
are among them: a pull request that touches only `apps/public-web` waits for
`public-web` and nothing else. The areas, and the files that count for more
than their own directory, are listed in that job; the workflow file counts for
all of them. On `main` everything runs: nobody waits on it, and it is what fills
the Gradle cache that pull requests read.

A job skipped by its `if:` reports as successful and satisfies its required
check. A workflow skipped by a `paths` filter reports nothing, and the pull
request waits forever on a status that never arrives. **Do not add `paths` to
the triggers.** If `changes` itself fails, every area job runs rather than
passing unrun.

The Gradle build cache is on (`gradle.properties`). `setup-gradle` saves the
Gradle home, the local build cache inside it, from `main` and restores it
read-only on pull requests, so a change to one service takes the other
services' compile, test, SpotBugs and PMD results from the cache instead of
running them again.

Supply chain:

- The workflow token is read-only. The one exception is `java-dependency-graph`,
  which needs `contents: write` to submit a graph. Checkouts do not keep the
  token in `.git/config`.
- Actions are pinned to a commit, with the version in a comment. Renovate
  (`helpers:pinGitHubActionDigests`) keeps both current.
- Renovate looks up Maven versions in Maven Central and in Google's unofficial
  mirror of it, because Mend's shared IPs get 429 from Central. Gradle plugins
  are left on the Plugin Portal, where most of them live. The mirror only
  suggests version numbers: Gradle and CI fetch artifacts from Central alone, so
  a version that is not there fails the build.
- `dependency-review` fails a pull request that adds a dependency with a known
  high or critical advisory. It sees npm and Python lock files; Java only as far
  as `java-dependency-graph` has submitted it from `main`, so a Java dependency
  added in the pull request itself goes unjudged.
- Repository settings, outside the code: Dependabot alerts, secret scanning with
  push protection, CodeQL default setup. `setup-gradle` validates the wrapper
  jar on every run.
