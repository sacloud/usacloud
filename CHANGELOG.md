# Changelog

## [v1.22.14](https://github.com/sacloud/usacloud/compare/v1.22.13...v1.22.14) - 2026-12-18

### 🚀 Changes
- Potential fix for code scanning alert no. 15: Workflow does not contain permissions by @tokuhirom in https://github.com/sacloud/usacloud/pull/1381
- Potential fix for code scanning alert no. 3: Workflow does not contain permissions by @tokuhirom in https://github.com/sacloud/usacloud/pull/1383

## [v1.22.13](https://github.com/sacloud/usacloud/compare/v1.22.12...v1.22.13) - 2026-12-10

### 📦 Dependency Updates
- go: bump golang.org/x/crypto from 0.58.0 to 0.60.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1374
- ci: bump actions/setup-go from 7.0.0 to 7.1.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1369
- ci: bump actions/create-github-app-token from 3.3.0 to 3.4.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1370
- go: bump github.com/huandu/xstrings from 1.6.3 to 1.6.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1373

## [v1.22.12](https://github.com/sacloud/usacloud/compare/v1.22.11...v1.22.12) - 2026-11-12

### 🚀 Changes
- ci: resolve GoReleaser to the latest 2.x release by @tokuhirom in https://github.com/sacloud/usacloud/pull/1366

## [v1.22.11](https://github.com/sacloud/usacloud/compare/v1.22.10...v1.22.11) - 2026-11-12

### 🚀 Changes
- fix: generate Homebrew casks with structured install steps by @csenet in https://github.com/sacloud/usacloud/pull/1363
### 📦 Dependency Updates
- go: bump github.com/mattn/go-colorable from 0.1.15 to 0.1.16 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1364

## [v1.22.10](https://github.com/sacloud/usacloud/compare/v1.22.9...v1.22.10) - 2026-11-11

### 🚀 Changes
- Fix REST method help consistency on regeneration by @tokuhirom in https://github.com/sacloud/usacloud/pull/1358
- wait-until-shutdownの挙動を修正 by @kamijin-fanta in https://github.com/sacloud/usacloud/pull/1352
### 📦 Dependency Updates
- go: Bump github.com/sacloud/packages-go from 0.1.0 to 0.1.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1323
- go: Bump github.com/sacloud/iaas-service-go from 1.25.1 to 1.25.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1324
- go: bump github.com/sacloud/webaccel-api-go from 1.5.0 to 1.5.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1351
- go: bump github.com/sacloud/api-client-go from 0.3.5 to 0.3.6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1347
- go: bump github.com/sacloud/saclient-go from 0.4.0 to 0.4.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1356
- go: bump github.com/sacloud/iaas-api-go from 1.29.2 to 1.29.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1350
- ci: bump actions/create-github-app-token from 3.2.0 to 3.3.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1344
- ci: bump docker/setup-qemu-action from 4.2.0 to 4.4.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1345
- ci: bump goreleaser/goreleaser-action from 7.2.3 to 7.3.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1346
- go: bump golang.org/x/crypto from 0.54.0 to 0.58.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1349
- ci: bump Songmu/tagpr from 1.21.0 to 1.21.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1353
- ci: bump docker/login-action from 4.6.0 to 4.7.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1354
- ci: bump Songmu/tagpr from 1.21.4 to 1.22.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1360
- ci: bump docker/login-action from 4.7.0 to 4.8.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1359
- go: bump github.com/go-playground/validator/v10 from 10.30.3 to 10.30.6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1357
- go: bump github.com/itchyny/gojq from 0.12.19 to 0.12.20 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1361
- go: bump github.com/huandu/xstrings from 1.5.0 to 1.6.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1355
- go: bump github.com/spf13/pflag from 1.0.10 to 1.1.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1362

## [v1.22.9](https://github.com/sacloud/usacloud/compare/v1.22.8...v1.22.9) - 2026-10-22

### 🚀 Changes
- Fix compatibility with latest golangci-lint by @tokuhirom in https://github.com/sacloud/usacloud/pull/1328
- Improve REST command help by @tokuhirom in https://github.com/sacloud/usacloud/pull/1327
- docs: add repository agent instructions by @tokuhirom in https://github.com/sacloud/usacloud/pull/1326
- release.yml に categories 指定を追加 by @tokuhirom in https://github.com/sacloud/usacloud/pull/1332
- bump to go 1.27.1, golangci-lint v2.13.2 by @tokuhirom in https://github.com/sacloud/usacloud/pull/1335
- Bump Go version to 1.27.3 by @tokuhirom in https://github.com/sacloud/usacloud/pull/1342
### 📦 Dependency Updates
- ci: Bump docker/login-action from 4.4.0 to 4.6.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1322
- go: Bump golang.org/x/crypto from 0.53.0 to 0.54.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1302
- ci: Bump docker/build-push-action from 7.3.0 to 7.4.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1337
- ci: Bump Songmu/tagpr from 1.20.1 to 1.21.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1338
- go: Bump github.com/stretchr/testify from 1.11.1 to 1.12.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1339
- ci: Bump actions/setup-go from 6.5.0 to 7.0.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1308
- ci: Bump actions/checkout from 7.0.0 to 7.0.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1309
- ci: Bump docker/setup-buildx-action from 4.2.0 to 4.4.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1340
- go: Bump github.com/mattn/go-isatty from 0.0.22 to 0.0.24 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1315

## [v1.22.8](https://github.com/sacloud/usacloud/compare/v1.22.7...v1.22.8) - 2026-07-24

- [CI] explicit grant to sacloud bot for homebrew-usacloud by @shyouhei in https://github.com/sacloud/usacloud/pull/1318

## [v1.22.7](https://github.com/sacloud/usacloud/compare/v1.22.6...v1.22.7) - 2026-07-24

- [CI] use app token for release workflow by @shyouhei in https://github.com/sacloud/usacloud/pull/1316

## [v1.22.6](https://github.com/sacloud/usacloud/compare/v1.22.5...v1.22.6) - 2026-07-23

- (empty commit to trigger CI) by @shyouhei in https://github.com/sacloud/usacloud/pull/1312

## [v1.22.5](https://github.com/sacloud/usacloud/compare/v1.22.4...v1.22.5) - 2026-07-23

- test: make config command tests portable on Windows by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1299
- ghcr.io now accepts GITHUB_TOKEN by @shyouhei in https://github.com/sacloud/usacloud/pull/1303
- [CI] pinact by @shyouhei in https://github.com/sacloud/usacloud/pull/1304
- [CI] migrate to homebrew_casks by @shyouhei in https://github.com/sacloud/usacloud/pull/1307
- Make it possible to suppress new release alert by @shyouhei in https://github.com/sacloud/usacloud/pull/1310
- [CI] SACLOUD_BOT_PRIVATE_KEY by @shyouhei in https://github.com/sacloud/usacloud/pull/1311

## [v1.22.4](https://github.com/sacloud/usacloud/compare/v1.22.3...v1.22.4) - 2026-06-24

- fix(profile): reset current to default when deleting current profile by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1295
- chore: update saclient-go to v0.4.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1296
- fix(config): skip profile loading and tolerate client populate errors by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1298
- ci: Bump actions/checkout from 6 to 7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1280
- go: Bump github.com/sacloud/iaas-service-go from 1.25.0 to 1.25.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1291
- go: Bump github.com/mattn/go-colorable from 0.1.14 to 0.1.15 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1293
- go: Bump github.com/sacloud/iaas-api-go from 1.29.1 to 1.29.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1294

## [v1.22.3](https://github.com/sacloud/usacloud/compare/v1.22.2...v1.22.3) - 2026-06-19

- Revert "fix: populate saclient after DupWith in NewCLIContext" by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1287
- revert: downgrade saclient-go to v0.3.7 with dependent iaas packages by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1290

## [v1.22.2](https://github.com/sacloud/usacloud/compare/v1.22.1...v1.22.2) - 2026-06-19

- deprecate: mark container registry access-level as deprecated by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1278
- go: bump golang.org/x/crypto from 0.50.0 to 0.52.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1276
- go: bump github.com/sacloud/iaas-service-go from 1.24.0 to 1.25.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1273
- go: bump github.com/sacloud/saclient-go from 0.3.7 to 0.4.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1277
- go: Bump golang.org/x/crypto from 0.52.0 to 0.53.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1284
- go: Bump github.com/sacloud/iaas-api-go from 1.29.0 to 1.29.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1283
- go: Bump github.com/go-playground/validator/v10 from 10.30.2 to 10.30.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1282
- go: Bump github.com/sacloud/iaas-service-go from 1.25.0 to 1.25.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1281
- fix: populate saclient after DupWith in NewCLIContext by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1285

## [v1.22.1](https://github.com/sacloud/usacloud/compare/v1.22.0...v1.22.1) - 2026-04-28
- chore: update iaas-service-go to v1.24.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1271
- go: bump github.com/itchyny/gojq from 0.12.18 to 0.12.19 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1268
- go: bump github.com/sacloud/webaccel-api-go from 1.4.1 to 1.5.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1267
- go: bump github.com/mattn/go-isatty from 0.0.20 to 0.0.22 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1266

## [v1.22.0](https://github.com/sacloud/usacloud/compare/v1.21.0...v1.22.0) - 2026-04-21
- docs: remove usacloud logo by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1260
- ci: bump docker/setup-buildx-action from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1259
- ci: bump docker/login-action from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1258
- ci: bump docker/setup-qemu-action from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1257
- ci: bump crazy-max/ghaction-import-gpg from 6 to 7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1256
- go: bump github.com/cloudflare/circl from 1.6.1 to 1.6.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1254
- ci: bump goreleaser/goreleaser-action from 6 to 7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1253
- feat: add auth context support for bill and coupon commands by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1262
- ci: bump docker/build-push-action from 6 to 7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1264
- ci: bump docker/metadata-action from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1263
- go: bump github.com/sacloud/saclient-go from 0.2.7 to 0.3.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1249
- sacloud/packages-go v0.0.13 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1265

## [v1.21.0](https://github.com/sacloud/usacloud/compare/v1.20.1...v1.21.0) - 2026-01-28
- considerations for when the command invocated at the first time by @shyouhei in https://github.com/sacloud/usacloud/pull/1236
- go: bump github.com/sacloud/webaccel-api-go from 1.3.0 to 1.4.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1234
- delete unused file by @shyouhei in https://github.com/sacloud/usacloud/pull/1238
- fix unused variable by @shyouhei in https://github.com/sacloud/usacloud/pull/1239
- go: bump github.com/sacloud/saclient-go from 0.2.6 to 0.2.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1235
- go: bump github.com/sacloud/iaas-service-go from 1.20.1 to 1.21.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1233
- Fix nil client when httpClient is provided on initialization by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1244
- go: bump golang.org/x/crypto from 0.46.0 to 0.47.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1243
- go: bump github.com/go-playground/validator/v10 from 10.30.0 to 10.30.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1242
- go: bump github.com/sacloud/api-client-go from 0.3.4 to 0.3.5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1241

## [v1.20.1](https://github.com/sacloud/usacloud/compare/v1.20.0...v1.20.1) - 2025-12-22
- Use golang:1.25 as the base image by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1229
- go: bump github.com/go-playground/validator/v10 from 10.29.0 to 10.30.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1231

## [v1.20.0](https://github.com/sacloud/usacloud/compare/v1.19.3...v1.20.0) - 2025-12-18
- [config] use `sacloud/saclient-go` by @shyouhei in https://github.com/sacloud/usacloud/pull/1210
- ci: bump actions/checkout from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1212
- go: bump github.com/sacloud/iaas-api-go from 1.21.1 to 1.22.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1209
- go: bump github.com/sacloud/iaas-service-go from 1.18.1 to 1.19.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1208
- go: bump golang.org/x/crypto from 0.43.0 to 0.45.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1211
- go: bump github.com/itchyny/gojq from 0.12.17 to 0.12.18 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1215
- Enable usacloud config to run in non-TTY environments by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1219
- feat: SAKURA_* env vars by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1222
- Revert "feat: SAKURA_* env vars" by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1223
- feat: SAKURA_* env vars by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1224
- Fix config loading: prefer environment variables even when fields are already set by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1225
- go: bump github.com/spf13/cobra from 1.10.1 to 1.10.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1218
- go: bump github.com/hashicorp/go-version from 1.7.0 to 1.8.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1217
- go: bump github.com/sacloud/iaas-service-go from 1.19.0 to 1.20.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1220
- go: bump github.com/sacloud/saclient-go from 0.2.2 to 0.2.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1226
- go: bump github.com/sacloud/api-client-go from 0.3.3 to 0.3.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1227
- go: bump github.com/go-playground/validator/v10 from 10.28.0 to 10.29.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1228

## [v1.19.3](https://github.com/sacloud/usacloud/compare/v1.19.2...v1.19.3) - 2025-11-06
- go: bump github.com/sacloud/iaas-service-go from 1.17.0 to 1.18.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1203

## [v1.19.2](https://github.com/sacloud/usacloud/compare/v1.19.1...v1.19.2) - 2025-10-29
- config: remove zone validation from config commands by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1201

## [v1.19.1](https://github.com/sacloud/usacloud/compare/v1.19.0...v1.19.1) - 2025-10-27
- fix(config): ensure SAKURACLOUD_ZONES env var is respected by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1199

## [v1.19.0](https://github.com/sacloud/usacloud/compare/v1.18.0...v1.19.0) - 2025-10-24
- iaas-service-go v1.17.0 - update ostype by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1197

## [v1.18.0](https://github.com/sacloud/usacloud/compare/v1.17.0...v1.18.0) - 2025-10-14
- feat: ディスク暗号化機能 KMSキー/BYOK 対応 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1194

## [v1.17.0](https://github.com/sacloud/usacloud/compare/v1.16.2...v1.17.0) - 2025-10-14
- Push Docker image with both latest and release tag by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1186
- feat: koukaryoku VRT - added GPUModel field by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1193

## [v1.16.2](https://github.com/sacloud/usacloud/compare/v1.16.1...v1.16.2) - 2025-10-08
- go: bump github.com/sacloud/iaas-api-go from 1.17.2 to 1.17.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1183
- go: bump github.com/go-playground/validator/v10 from 10.27.0 to 10.28.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1182
- go: bump github.com/spf13/cobra from 1.9.1 to 1.10.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1181
- iaas-service-go v1.14.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1185
- go: bump github.com/spf13/pflag from 1.0.6 to 1.0.10 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1180

## [v1.16.1](https://github.com/sacloud/usacloud/compare/v1.16.0...v1.16.1) - 2025-09-26
- fixes broken build by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1178

## [v1.16.0](https://github.com/sacloud/usacloud/compare/v1.15.0...v1.16.0) - 2025-09-26
- リポジトリ独自のIssueテンプレートを廃止 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1154
- SSH公開鍵生成機能の取り下げ by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1161
- golangci-lint v2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1173
- tagpr by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1174
- ci: bump actions/setup-go from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1171
- go: bump github.com/ulikunitz/xz from 0.5.9 to 0.5.14 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1170
- go: bump github.com/sacloud/api-client-go from 0.3.0 to 0.3.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1169
- go: bump github.com/go-playground/validator/v10 from 10.26.0 to 10.27.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1162
- go: bump github.com/sacloud/webaccel-api-go from 1.2.0 to 1.3.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1152
- go: bump github.com/cloudflare/circl from 1.3.7 to 1.6.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1160
- ci: bump actions/checkout from 4 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1168
- go: bump golang.org/x/oauth2 from 0.0.0-20211104180415-d3ed0bb246c8 to 0.27.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1166
- iaas-service-go v1.14.0 - is1c対応 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1176
- sacloud/textlint-action:v0.1.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1177

## [v1.15.0](https://github.com/sacloud/usacloud/compare/v1.14.1...v1.15.0) - 2025-05-15
- Copyright 2025 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1138
- go: bump github.com/spf13/cobra from 1.8.0 to 1.8.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1133
- Improve workflows by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1139
- go: bump github.com/sacloud/webaccel-api-go from 1.1.6 to 1.2.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1134
- go: bump github.com/itchyny/gojq from 0.12.15 to 0.12.17 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1135
- go: bump github.com/hashicorp/go-retryablehttp from 0.7.5 to 0.7.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1137
- go: bump github.com/fatih/color from 1.17.0 to 1.18.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1143
- go: bump golang.org/x/crypto from 0.24.0 to 0.38.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1142
- go: bump golang.org/x/net from 0.23.0 to 0.38.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1141
- go: bump github.com/mattn/go-colorable from 0.1.13 to 0.1.14 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1144
- go: bump github.com/stretchr/testify from 1.9.0 to 1.10.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1145
- go: bump github.com/sacloud/packages-go from 0.0.10 to 0.0.11 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1146
- go: bump github.com/sacloud/iaas-api-go from 1.12.0 to 1.15.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1147
- go: bump github.com/go-playground/validator/v10 from 10.23.0 to 10.26.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1150
- Docker: use golang:1.24 & alpine:3.18 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1151

## [v1.14.1](https://github.com/sacloud/usacloud/compare/v1.14.0...v1.14.1) - 2024-06-20
- 20GBのISOイメージ作成機能 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1129
- ci: bump goreleaser/goreleaser-action from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1125
- GoReleaser v2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1131
- ci: bump docker/build-push-action from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1128
- go: bump github.com/go-playground/validator/v10 from 10.19.0 to 10.22.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1127
- go: bump golang.org/x/crypto from 0.22.0 to 0.24.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1124
- go: bump github.com/fatih/color from 1.16.0 to 1.17.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1121
- go: bump golang.org/x/net from 0.21.0 to 0.23.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1118
- go: bump github.com/hashicorp/go-version from 1.6.0 to 1.7.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1122
- 公式ツールであることを明示 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1130
- WebAccel配下のリソースでシェル補完用のLabel抽出処理を実装 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1136

## [v1.14.0](https://github.com/sacloud/usacloud/compare/v1.13.3...v1.14.0) - 2024-04-08
- go: bump golang.org/x/crypto from 0.21.0 to 0.22.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1115
- ディスク暗号化機能 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1116
- Linuxにinstall.shを実行してインストールする時に適切なアーキテクチャを選択する by @ophum in https://github.com/sacloud/usacloud/pull/1117

## [v1.13.3](https://github.com/sacloud/usacloud/compare/v1.13.2...v1.13.3) - 2024-04-02
- update dependencies by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1110
- go: bump golang.org/x/crypto from 0.16.0 to 0.21.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1109
- go: bump github.com/stretchr/testify from 1.8.4 to 1.9.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1108
- go: bump github.com/go-playground/validator/v10 from 10.16.0 to 10.19.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1107
- go: bump github.com/cloudflare/circl from 1.3.3 to 1.3.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1101
- Fix: VPCルータ更新時にruntime errorが発生する問題を修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1114
- go: bump github.com/itchyny/gojq from 0.12.14 to 0.12.15 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1113
- go: bump google.golang.org/protobuf from 1.27.1 to 1.33.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1111

## [v1.13.2](https://github.com/sacloud/usacloud/compare/v1.13.1...v1.13.2) - 2023-12-12
- go: bump golang.org/x/crypto from 0.12.0 to 0.15.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1083
- go: bump github.com/go-playground/validator/v10 from 10.15.1 to 10.16.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1082
- ci: bump docker/setup-buildx-action from 2 to 3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1074
- ci: bump docker/login-action from 2 to 3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1073
- ci: bump goreleaser/goreleaser-action from 4 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1072
- ci: bump crazy-max/ghaction-import-gpg from 5 to 6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1071
- ci: bump actions/checkout from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1070
- ci: bump docker/setup-qemu-action from 2 to 3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1086
- ci: bump docker/build-push-action from 4 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1085
- ci: bump docker/metadata-action from 4 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1084
- go: bump github.com/sacloud/go-http from 0.1.6 to 0.1.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1078
- ci: bump actions/setup-go from 4 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1090
- go: bump github.com/mattn/go-isatty from 0.0.19 to 0.0.20 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1089
- go: bump github.com/fatih/color from 1.15.0 to 1.16.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1088
- go: bump github.com/spf13/cobra from 1.7.0 to 1.8.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1087
- go: bump golang.org/x/net from 0.10.0 to 0.17.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1081
- go: bump github.com/sacloud/api-client-go from 0.2.8 to 0.2.9 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1077
- go: bump github.com/sacloud/api-client-go from 0.2.9 to 0.2.10 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1095
- go: bump golang.org/x/crypto from 0.15.0 to 0.16.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1092
- go: bump github.com/itchyny/gojq from 0.12.13 to 0.12.14 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1091
- go: bump github.com/sacloud/iaas-service-go from 1.9.2-0.20230818023506-330d2e92b643 to 1.9.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1098
- go: bump github.com/sacloud/webaccel-api-go from 1.1.5 to 1.1.6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1096
- go: bump github.com/sacloud/go-http from 0.1.7 to 0.1.8 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1093

## [v1.13.1](https://github.com/sacloud/usacloud/compare/v1.13.0...v1.13.1) - 2023-08-31
- go: bump github.com/stretchr/testify from 1.8.3 to 1.8.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1050
- go: bump github.com/itchyny/gojq from 0.12.12 to 0.12.13 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1051
- go: bump github.com/go-playground/validator/v10 from 10.14.0 to 10.14.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1052
- go: bump github.com/sacloud/iaas-service-go from 1.9.0 to 1.9.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1054
- AMDプラン by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1059
- go: bump golang.org/x/crypto from 0.9.0 to 0.12.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1057
- go: bump github.com/go-playground/validator/v10 from 10.14.1 to 10.15.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1058
- 逆引き登録/削除がエラーになっていた問題を修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1062
- go 1.21 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1063
- go: bump github.com/go-playground/validator/v10 from 10.15.0 to 10.15.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1061
- Update golangci-lint setting by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1065
- Fix: inactive-secが未指定の場合に400エラーとなる問題を修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1066
- Fix: mapconvでポインタを受け取る箇所でのdereferenceフィルタ指定誤りを修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1068
- GitHub ActionsでのCIパフォーマンスの改善 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1069

## [v1.13.0](https://github.com/sacloud/usacloud/compare/v1.12.3...v1.13.0) - 2023-05-25
- go: bump github.com/go-playground/validator/v10 from 10.12.0 to 10.13.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1043
- sacloud/iaas-service-go@v1.9.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1049
- go: bump github.com/mattn/go-isatty from 0.0.18 to 0.0.19 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1046

## [v1.12.3](https://github.com/sacloud/usacloud/compare/v1.12.2...v1.12.3) - 2023-04-20
- go: bump github.com/spf13/cobra from 1.6.1 to 1.7.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1036
- go: bump golang.org/x/crypto from 0.7.0 to 0.8.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1038
- sacloud/iaas-service-go@v1.8.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1041
- go: bump github.com/sacloud/iaas-service-go from 1.8.0 to 1.8.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1042

## [v1.12.2](https://github.com/sacloud/usacloud/compare/v1.12.1...v1.12.2) - 2023-03-30
- go: bump github.com/stretchr/testify from 1.8.1 to 1.8.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1018
- go: bump github.com/itchyny/gojq from 0.12.11 to 0.12.12 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1019
- go: bump golang.org/x/net from 0.5.0 to 0.7.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1023
- go: bump golang.org/x/crypto from 0.5.0 to 0.7.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1020
- go 1.20 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1025
- ci: bump actions/setup-go from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1026
- go: bump github.com/go-playground/validator/v10 from 10.11.2 to 10.12.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1027
- go: bump github.com/mattn/go-isatty from 0.0.17 to 0.0.18 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1028
- go: bump github.com/fatih/color from 1.14.1 to 1.15.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1024
- iaas-api-go v1.9 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1033
- go: bump github.com/sacloud/iaas-api-go from 1.9.0 to 1.9.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1035
- go: bump github.com/sacloud/webaccel-api-go from 1.1.4 to 1.1.5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1034

## [v1.12.1](https://github.com/sacloud/usacloud/compare/v1.12.0...v1.12.1) - 2023-03-06
- go: bump github.com/fatih/color from 1.13.0 to 1.14.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1010
- go: bump github.com/fatih/color from 1.14.0 to 1.14.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1011
- go: bump github.com/sacloud/iaas-api-go from 1.8.1 to 1.8.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1013
- go: bump github.com/go-playground/validator/v10 from 10.11.1 to 10.11.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1014
- ci: bump docker/build-push-action from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1016
- sacloud/iaas-service-go@v1.6.1 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1022

## [v1.12.0](https://github.com/sacloud/usacloud/compare/v1.11.0...v1.12.0) - 2023-01-18
- go: bump github.com/sacloud/iaas-api-go from 1.7.0 to 1.7.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1002
- go: bump github.com/itchyny/gojq from 0.12.10 to 0.12.11 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1003
- go: bump github.com/mattn/go-isatty from 0.0.16 to 0.0.17 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/1004
- copyright 2023 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1005
- ELB: SourceIPs by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1008
- VPCルータ: ping by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1009

## [v1.11.0](https://github.com/sacloud/usacloud/compare/v1.10.2...v1.11.0) - 2022-12-20
- go: bump github.com/sacloud/packages-go from 0.0.6 to 0.0.7 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/997
- ci: bump goreleaser/goreleaser-action from 3 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/998
- iaas-service-go v1.5.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/1001

## [v1.10.2](https://github.com/sacloud/usacloud/compare/v1.10.1...v1.10.2) - 2022-12-04
- go: bump github.com/sacloud/api-client-go from 0.2.3 to 0.2.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/991
- go: bump github.com/sacloud/iaas-api-go from 1.6.0 to 1.6.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/992
- iaas-api-go v1.6.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/996
- go: bump github.com/itchyny/gojq from 0.12.9 to 0.12.10 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/993
- go: bump github.com/huandu/xstrings from 1.3.3 to 1.4.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/994

## [v1.10.1](https://github.com/sacloud/usacloud/compare/v1.10.0...v1.10.1) - 2022-11-04
- WASM関連コードの除去 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/989
- noteのデフォルト出力にClass列を追加 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/990
- go: bump github.com/huandu/xstrings from 1.3.2 to 1.3.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/988

## [v1.10.0](https://github.com/sacloud/usacloud/compare/v1.9.1...v1.10.0) - 2022-10-26
- go: bump github.com/sacloud/iaas-api-go from 1.4.1 to 1.5.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/983
- go: bump github.com/spf13/cobra from 1.5.0 to 1.6.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/981
- iaas-serivce-go v1.4.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/985
- go: bump github.com/stretchr/testify from 1.8.0 to 1.8.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/987
- go: bump github.com/spf13/cobra from 1.6.0 to 1.6.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/986

## [v1.9.1](https://github.com/sacloud/usacloud/compare/v1.9.0...v1.9.1) - 2022-10-06
- Go 1.19 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/972
- sacloud/makefile v0.0.7 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/973
- go: bump github.com/sacloud/api-client-go from 0.2.1 to 0.2.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/974
- go: bump github.com/sacloud/packages-go from 0.0.5 to 0.0.6 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/975
- go: bump github.com/sacloud/go-http from 0.1.2 to 0.1.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/976
- github.com/sacloud/iaas-service-go v1.3.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/980
- go: bump github.com/sacloud/webaccel-api-go from 1.1.3 to 1.1.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/978

## [v1.9.0](https://github.com/sacloud/usacloud/compare/v1.8.1...v1.9.0) - 2022-09-30
- sacloud/go-template@v0.0.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/927
- Dockerfile更新 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/938
- ci: bump docker/build-push-action from 2 to 3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/928
- ci: bump actions/checkout from 2 to 3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/929
- ci: bump crazy-max/ghaction-docker-meta from 1 to 4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/930
- ci: bump crazy-max/ghaction-import-gpg from 3 to 5 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/931
- ci: bump docker/setup-buildx-action from 1 to 2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/933
- go: bump github.com/hashicorp/terraform-exec from 0.16.1 to 0.17.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/932
- go: bump github.com/itchyny/gojq from 0.12.6 to 0.12.8 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/935
- go: bump github.com/go-playground/validator/v10 from 10.10.1 to 10.11.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/936
- go: bump github.com/huandu/xstrings from 1.3.0 to 1.3.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/937
- sacloud/go-template@v0.0.5 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/947
- go: bump github.com/stretchr/testify from 1.7.1 to 1.8.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/941
- go: bump github.com/hashicorp/go-version from 1.5.0 to 1.6.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/939
- go: bump github.com/hashicorp/terraform-exec from 0.17.1 to 0.17.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/943
- go: bump github.com/spf13/cobra from 1.3.0 to 1.5.0 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/940
- iaas-api-go v1.2でのVPCルータサイト間接続VPNのパラメータ構造変更対応 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/949
- ワークフローファイルの誤り修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/950
- go: bump github.com/sacloud/packages-go from 0.0.3 to 0.0.4 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/952
- crazy-max/ghaction-import-gpg@v5でのパラメータ名変更対応  by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/954
- sacloud/packages-goのe2eパッケージへ切り替え by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/955
- go: bump github.com/sacloud/webaccel-api-go from 1.1.2 to 1.1.3 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/956
- go: bump github.com/mattn/go-colorable from 0.1.12 to 0.1.13 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/960
- iaas-api-go@v1.3.1 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/965
- go: bump github.com/sacloud/iaas-api-go from 1.3.1 to 1.3.2 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/966
- リリース時のgo-versionを1.18へ by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/968
- go: bump github.com/itchyny/gojq from 0.12.8 to 0.12.9 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/967
- go: bump github.com/go-playground/validator/v10 from 10.11.0 to 10.11.1 by @dependabot[bot] in https://github.com/sacloud/usacloud/pull/969
- iaas-api-go v1.4.0 - ostype更新 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/971

## [v1.8.1](https://github.com/sacloud/usacloud/compare/v1.8.0...v1.8.1) - 2022-06-16
- デフォルトの全リソース取得funcで入力中のパラメータを反映しないように修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/926

## [v1.8.0](https://github.com/sacloud/usacloud/compare/v1.7.1...v1.8.0) - 2022-06-09
- Update os-type item in the help by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/886
- libsacloudからiaas-service-goへの切り替え by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/888
- CHANGELOGをGoReleaserで出力する方式に変更 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/889
- misc: textlint/go-license-check by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/890
- e2eテストの枠組み追加, minimumテストケース追加 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/892
- 既存コマンドをiaasサブコマンド配下に移動&エイリアス設定 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/891
- ctx.Client()の戻り値をinterface{}に修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/893
- core.Resourceとcli.Contextにプラットフォーム名を保持する by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/894
- サービス呼び出しコードの生成先をプラットフォームごとに分離 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/895
- コード生成でのプラットフォームごとのAPIクライアント処理対応 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/896
- コマンドのソースファイルをiaas配下に移動 & 汎用APIクライアント対応 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/897
- パッケージ構造の整理 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/898
- importの記載誤りを修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/900
- IaaSコマンド向けカテゴリーを切り出し by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/901
- CLIで扱うIDの型をIaaS独自の型からstringへ変更 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/902
- CLIでのID/Name/Tags処理をIaaSに依存しないように修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/903
- リソース定義で子リソースを持てるように by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/905
- コマンド組み立て処理を各プラットフォームごとに行うように修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/906
- github.com/hashicorp/hc-install v0.3.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/909
- import誤り修正 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/910
- iaasサブコマンド省略時の警告表示を抑制 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/912
- iaas-service-go v1.1.2 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/915
- iaas autoscaleコマンド by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/913
- iaasサブコマンド省略時でもシェル補完を機能させる by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/918
- コード生成時に生成されたコードへの依存を不要に by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/919
- インストールスクリプトの改善 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/920
- インストールスクリプトの汎用化 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/923

## [v1.7.1](https://github.com/sacloud/usacloud/compare/v1.7.0...v1.7.1) - 2022-01-26
- Annual update of the copyright notice by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/881
- libsacloud v2.32.1 - Removed some os-types: freebsd and coreos by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/883
- Upgrade dependenceis by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/884
- Upgrade dependencies - github.com/spf13/cobra v1.3.0 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/885

## [v1.7.0](https://github.com/sacloud/usacloud/compare/v1.6.2...v1.7.0) - 2021-12-27
- libsacloud v2.30.0 - PostgreSQL 13 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/877
- libsacloud v2.31.1 by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/878
- VPCRouter: DNS forwarding by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/879
- SimpleMonitor: retry by @yamamoto-febc in https://github.com/sacloud/usacloud/pull/880
