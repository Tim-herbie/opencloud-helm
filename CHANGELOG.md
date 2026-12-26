# Changelog

All notable changes to this project will be documented in this file.

<!-- release-bot:start -->

## [3.4.0] - 2026-12-26

### Breaking Changes
- None

### Features
- [#216](https://github.com/Tim-herbie/opencloud-helm/pull/216) feat(opencloud): add storageUsersEventsNumConsumers value

### Fixes
- [#217](https://github.com/Tim-herbie/opencloud-helm/pull/217) fix(web-extensions): remove duplicate Excalidraw and enable it in flux

### Chore / Docs / CI / Other
- [#219](https://github.com/Tim-herbie/opencloud-helm/pull/219) chore(deps): update docker.io/alpine/openssl docker tag to v3.5.10
- [#222](https://github.com/Tim-herbie/opencloud-helm/pull/222) chore(deps): update docker.io/shumc/imagor docker tag to v1.11.0
- [#221](https://github.com/Tim-herbie/opencloud-helm/pull/221) chore(deps): update docker.io/shumc/imagor docker tag to v1.10.8
- [#220](https://github.com/Tim-herbie/opencloud-helm/pull/220) chore(deps): update docker.io/collabora/code docker tag to v26.04.7.1.1
- [#213](https://github.com/Tim-herbie/opencloud-helm/pull/213) chore(deps): update opencloudeu/web-extensions docker tag to cast-1.1.0
- [#218](https://github.com/Tim-herbie/opencloud-helm/pull/218) chore(deps): update alpine/openssl docker tag to v3.5.10
- [#214](https://github.com/Tim-herbie/opencloud-helm/pull/214) chore(deps): update opencloudeu/web-extensions docker tag
- [#215](https://github.com/Tim-herbie/opencloud-helm/pull/215) chore(deps): update opencloudeu/web-extensions docker tag to draw-io-2.3.0


## [3.3.0] - 2026-12-09

### Breaking Changes
- None

### Features
- [#206](https://github.com/Tim-herbie/opencloud-helm/pull/206) feat(opencloud): add OpenCloud 9 support, ClamAV archive policy and MIME range check

### Fixes
- [#205](https://github.com/Tim-herbie/opencloud-helm/pull/205) fix(clamav): pin two replicas and keep one scanner available

### Chore / Docs / CI / Other
- [#211](https://github.com/Tim-herbie/opencloud-helm/pull/211) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag 9.3.0
- [#156](https://github.com/Tim-herbie/opencloud-helm/pull/156) chore(deps): update opencloudeu/web-extensions docker tag
- [#209](https://github.com/Tim-herbie/opencloud-helm/pull/209) Add proxyRoleMapping for oidc role mapping
- [#208](https://github.com/Tim-herbie/opencloud-helm/pull/208) Add Excalidraw extension


## [3.2.3] - 2026-11-18

### Breaking Changes
- None

### Features
- None

### Fixes
- None

### Chore / Docs / CI / Other
- [#202](https://github.com/Tim-herbie/opencloud-helm/pull/202) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v9.2.0


## [3.2.2] - 2026-11-13

### Breaking Changes
- None

### Features
- None

### Fixes
- [#198](https://github.com/Tim-herbie/opencloud-helm/pull/198) fix(collabora): disable jail tree mounting
- [#199](https://github.com/Tim-herbie/opencloud-helm/pull/199) fix(collabora): probe / instead of /hosting/discovery

### Chore / Docs / CI / Other
- [#196](https://github.com/Tim-herbie/opencloud-helm/pull/196) chore(deps): update docker.io/collabora/code docker tag to v26.04.6.1.1
- [#197](https://github.com/Tim-herbie/opencloud-helm/pull/197) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v9.1.0


## [3.2.1] - 2026-10-28

### Breaking Changes
- None

### Features
- None

### Fixes
- [#190](https://github.com/Tim-herbie/opencloud-helm/pull/190) fix(flux): raise OpenCloud memory defaults and check MIME via 4 KiB range read

### Chore / Docs / CI / Other
- [#181](https://github.com/Tim-herbie/opencloud-helm/pull/181) chore(deps): update opencloudeu/web-extensions docker tag to maps-3.1.1
- [#195](https://github.com/Tim-herbie/opencloud-helm/pull/195) chore(deps): update dependency node to v26
- [#194](https://github.com/Tim-herbie/opencloud-helm/pull/194) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v9
- [#193](https://github.com/Tim-herbie/opencloud-helm/pull/193) chore(deps): update docker.io/opencloudeu/yjs docker tag to v1.1.1
- [#192](https://github.com/Tim-herbie/opencloud-helm/pull/192) chore(deps): update docker.io/collabora/code docker tag to v26.04.5.2.1
- [#189](https://github.com/Tim-herbie/opencloud-helm/pull/189) chore(deps): update docker.io/collabora/code docker tag to v26.04.5.1.1


## [3.2.0] - 2026-10-06

### Breaking Changes
- None

### Features
- [#185](https://github.com/Tim-herbie/opencloud-helm/pull/185) feat(clamav): configure scan limits
- [#180](https://github.com/Tim-herbie/opencloud-helm/pull/180) feat: set default Yjs memory resources

### Fixes
- None

### Chore / Docs / CI / Other
- [#187](https://github.com/Tim-herbie/opencloud-helm/pull/187) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v8.1.0
- [#186](https://github.com/Tim-herbie/opencloud-helm/pull/186) chore(deps): update docker.io/opencloudeu/yjs docker tag to v1.1.0
- [#178](https://github.com/Tim-herbie/opencloud-helm/pull/178) chore(deps): update docker.io/collabora/code docker tag to v26.04.4.2.1
- [#182](https://github.com/Tim-herbie/opencloud-helm/pull/182) chore(deps): update alpine/openssl docker tag to v3.5.9
- [#183](https://github.com/Tim-herbie/opencloud-helm/pull/183) chore(deps): update docker.io/alpine/openssl docker tag to v3.5.9


## [3.1.0] - 2026-09-24

### Breaking Changes
- None

### Features
- [#177](https://github.com/Tim-herbie/opencloud-helm/pull/177) feat: enable Yjs collaboration and improve Collabora defaults
- [#173](https://github.com/Tim-herbie/opencloud-helm/pull/173) feat: expose prometheus metrics for opencloud

### Fixes
- [#170](https://github.com/Tim-herbie/opencloud-helm/pull/170) fix(opencloud): init-container creates and validates IDM LDAP cert/ke…
- [#169](https://github.com/Tim-herbie/opencloud-helm/pull/169) fix(identity): add opencloud.ldap.keepIdm for external OIDC without OpenLDAP

### Chore / Docs / CI / Other
- [#176](https://github.com/Tim-herbie/opencloud-helm/pull/176) chore(deps): update docker.io/collabora/code docker tag to v26.04.4.1.1
- [#175](https://github.com/Tim-herbie/opencloud-helm/pull/175) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v8.0.1
- [#171](https://github.com/Tim-herbie/opencloud-helm/pull/171) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v8
- [#168](https://github.com/Tim-herbie/opencloud-helm/pull/168) chore(ci): package and push every pr change to the registry
- [#163](https://github.com/Tim-herbie/opencloud-helm/pull/163) chore(deps): update docker.io/collabora/code docker tag to v26.04.3.2.1
- [#166](https://github.com/Tim-herbie/opencloud-helm/pull/166) option to use HTTPS protocol when TLS is provided externally
- [#164](https://github.com/Tim-herbie/opencloud-helm/pull/164) Preserve storage users mount ID during legacy migration


## [Unreleased]

### Fixes
- Add `opencloud.ldap.keepIdm` so external OIDC can keep the bundled IDM (LibreIDM) instead of OpenLDAP. Default is unchanged: `excludeServices: [idp]` still points `OC_LDAP_*` at `openldap.openldap.svc`.

### Upgrade notes
- None. Existing OpenLDAP installs that exclude `idp` keep working with no new values. The supported external-LDAP layout excludes both `idp` and `idm`.
- Authentik / Authelia (external OIDC, no OpenLDAP): set `oidc.issuerUrl`, `excludeServices: [idp]`, and `opencloud.ldap.keepIdm: true`. Do **not** exclude `idm`.

## [3.0.0] - 2026-08-30

### Breaking Changes
- The chart no longer ships or manages bundled Keycloak, PostgreSQL, and MinIO resources.
- All internal templates for these components were removed.
- The chart now focuses on OpenCloud itself and expects identity/storage dependencies to be handled externally when needed.
- If you previously relied on bundled Keycloak/PostgreSQL/MinIO, you must migrate your setup before upgrading.

### Migration Notes
- Remove old values related to internal Keycloak/PostgreSQL/MinIO.
- Move to external services or to the current default architecture (integrated IDM and non-bundled dependencies).
- Re-check OIDC and storage values, because configuration structure and defaults changed.
- If you are using the httproutes with one gateway listener for all routes, please take a look on the values file. We added a new parameter to allow one exact listener for all httproutes and one prefix to generate listeners for each route.

### Breaking Changes
- [#107](https://github.com/Tim-herbie/opencloud-helm/pull/107) feat: enable HTTPS, OIDC auth, Collabora, ClamAV, and OPA policies- #107

### Features
- [#162](https://github.com/Tim-herbie/opencloud-helm/pull/162) feat(httproute): allow exact sectionName overrides for external gateways
- [#157](https://github.com/Tim-herbie/opencloud-helm/pull/157) feat: extend csp yaml for epub reader iframe sytle loading

### Fixes
- [#154](https://github.com/Tim-herbie/opencloud-helm/pull/154) fix: add Flux reconciler RBAC for Keycloak
- [#149](https://github.com/Tim-herbie/opencloud-helm/pull/149) fix: preserve proxy policies with role quotas

### Chore / Docs / CI / Other
- [#161](https://github.com/Tim-herbie/opencloud-helm/pull/161) chore(deps): update docker.io/collabora/code docker tag to v26.04.3.1.1
- [#155](https://github.com/Tim-herbie/opencloud-helm/pull/155) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7.5.0
- [#160](https://github.com/Tim-herbie/opencloud-helm/pull/160) chore(deps): update docker.io/alpine/openssl docker tag to v3.5.8
- [#153](https://github.com/Tim-herbie/opencloud-helm/pull/153) chore(deps): update oras-project/setup-oras action to v2
- [#152](https://github.com/Tim-herbie/opencloud-helm/pull/152) chore(ci): package and push every helm chart for the tag latest
- [#150](https://github.com/Tim-herbie/opencloud-helm/pull/150) chore(deps): update opencloudeu/web-extensions docker tag to draw-io-2.2.0
- [#159](https://github.com/Tim-herbie/opencloud-helm/pull/159) Feature: Move collaboration into the opencloud process


## [2.4.7] - 2026-08-09

### Breaking Changes
- None

### Features
- None

### Fixes
- [#129](https://github.com/Tim-herbie/opencloud-helm/pull/129) fix: improve httproute and gateway usability

### Chore / Docs / CI / Other
- [#136](https://github.com/Tim-herbie/opencloud-helm/pull/136) chore(deps): update docker.io/collabora/code docker tag to v26.04.2.4.1
- [#139](https://github.com/Tim-herbie/opencloud-helm/pull/139) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7.4.0
- [#140](https://github.com/Tim-herbie/opencloud-helm/pull/140) chore(deps): update quay.io/keycloak/keycloak docker tag to v26.7.1
- [#135](https://github.com/Tim-herbie/opencloud-helm/pull/135) chore(deps): update opencloudeu/web-extensions docker tag
- [#134](https://github.com/Tim-herbie/opencloud-helm/pull/134) chore(deps): update dependency node to v24
- [#133](https://github.com/Tim-herbie/opencloud-helm/pull/133) chore(deps): update opencloudeu/web-extensions docker tag
- [#131](https://github.com/Tim-herbie/opencloud-helm/pull/131) chore(deps): update actions/upload-artifact action to v7
- [#130](https://github.com/Tim-herbie/opencloud-helm/pull/130) chore(deps): update actions/setup-node action to v7
- [#128](https://github.com/Tim-herbie/opencloud-helm/pull/128) chore(tests): add e2e tests
- [#126](https://github.com/Tim-herbie/opencloud-helm/pull/126) chore(docs): add minimal-setup docs example
- [#124](https://github.com/Tim-herbie/opencloud-helm/pull/124) chore: move set OC_ADMIN_USER_ID always instead only when oidc is ena…
- [#132](https://github.com/Tim-herbie/opencloud-helm/pull/132) Enable Renovate updates for web extension image tags


## [2.4.6] - 2026-07-17

### Breaking Changes
- None

### Features
- None

### Fixes
- [#117](https://github.com/Tim-herbie/opencloud-helm/pull/117) fix: collaboration nats connection to opencloud

### Chore / Docs / CI / Other
- None


## [2.4.5] - 2026-07-14

### Breaking Changes
- None

### Features
- None

### Fixes
- None

### Chore / Docs / CI / Other
- [#114](https://github.com/Tim-herbie/opencloud-helm/pull/114) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7.3.0
- [#111](https://github.com/Tim-herbie/opencloud-helm/pull/111) chore(deps): update quay.io/keycloak/keycloak docker tag to v26.7.0
- [#112](https://github.com/Tim-herbie/opencloud-helm/pull/112) chore(deps): update docker.io/collabora/code docker tag to v26.04.2.1.1


## [2.4.4] - 2026-06-25

### Breaking Changes
- None

### Features
- None

### Fixes
- None

### Chore / Docs / CI / Other
- [#108](https://github.com/Tim-herbie/opencloud-helm/pull/108) chore(deps): update actions/checkout action to v7
- [#104](https://github.com/Tim-herbie/opencloud-helm/pull/104) chore(deps): update docker.io/collabora/code docker tag to v26
- [#105](https://github.com/Tim-herbie/opencloud-helm/pull/105) chore(deps): update quay.io/keycloak/keycloak docker tag to v26.6.3
- [#109](https://github.com/Tim-herbie/opencloud-helm/pull/109) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7.2.0


## [2.4.3] - 2026-06-02

### Breaking Changes
- None

### Features
- None

### Fixes
- None

### Chore / Docs / CI / Other
- [#102](https://github.com/Tim-herbie/opencloud-helm/pull/102) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7.1.0
- [#99](https://github.com/Tim-herbie/opencloud-helm/pull/99) chore(deps): update docker.io/collabora/code docker tag to v25.04.10.3.1


## [2.4.2] - 2026-05-31

### Breaking Changes
- None

### Features
- None

### Fixes
- None

### Chore / Docs / CI / Other
- [#95](https://github.com/Tim-herbie/opencloud-helm/pull/95) chore(deps): update docker.io/library/busybox docker tag to v1.38
- [#96](https://github.com/Tim-herbie/opencloud-helm/pull/96) chore(deps): update docker.io/apache/tika docker tag to v3.3.1.0
- [#98](https://github.com/Tim-herbie/opencloud-helm/pull/98) Make credential migration hook configurable via `opencloud.migration.enabled`


## [2.4.1] - 2026-05-22

### Breaking Changes
- None

### Features
- None

### Fixes
- [#93](https://github.com/Tim-herbie/opencloud-helm/pull/93) fix: idm authentication #92

### Chore / Docs / CI / Other
- None


## [2.4.0] - 2026-05-22

### Breaking Changes
- None

### Features
- [#85](https://github.com/Tim-herbie/opencloud-helm/pull/85) Feature/add init secretes

### Fixes
- None

### Chore / Docs / CI / Other
- [#90](https://github.com/Tim-herbie/opencloud-helm/pull/90) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v7
- [#89](https://github.com/Tim-herbie/opencloud-helm/pull/89) chore(deps): update quay.io/keycloak/keycloak docker tag to v26.6.2
- [#88](https://github.com/Tim-herbie/opencloud-helm/pull/88) Update OpenCloud web extension tags to latest available releases


## [2.3.0] - 2026-05-12

### Breaking Changes
- None

### Features
- [#83](https://github.com/Tim-herbie/opencloud-helm/pull/83) feat: Add helm-unittest pipeline test cases for web extensions, ingress, and gateway HTTPRoutes
- [#80](https://github.com/Tim-herbie/opencloud-helm/pull/80) Add new web extensions: arcade, calculator, cast, maps, pastebin

### Fixes
- None

### Chore / Docs / CI / Other
- [#84](https://github.com/Tim-herbie/opencloud-helm/pull/84) chore(deps): update docker.io/opencloudeu/opencloud-rolling docker tag to v6.2.0
- [#79](https://github.com/Tim-herbie/opencloud-helm/pull/79) chore(deps): update peter-evans/create-pull-request action to v8
- [#77](https://github.com/Tim-herbie/opencloud-helm/pull/77) Add release bot

<!-- release-bot:end -->
