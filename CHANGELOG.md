# Changelog



## [3.9.0](https://github.com/ppat/coder/compare/v3.8.0...v3.9.0) (2026-12-29)


### ✨ Features

* **template:** update coder/coder (2.19.0 -&gt; 2.20.0) ([#1011](https://github.com/ppat/coder/issues/1011)) ([3b9811f](https://github.com/ppat/coder/commit/3b9811f7e60addafb8f29bfc1b205adceaacfc04))
* **template:** update hashicorp/kubernetes (3.4.0 -&gt; 3.6.0) ([#1032](https://github.com/ppat/coder/issues/1032)) ([1049429](https://github.com/ppat/coder/commit/104942925ddb48a6cbeca2daa0f2ab5ac01fd958))


### 🐛 Enhancements + Bug Fixes

* **image:** update digest ubuntu (d66b366 -&gt; a8417de) ([#1016](https://github.com/ppat/coder/issues/1016)) ([ce97d18](https://github.com/ppat/coder/commit/ce97d18c5c1d645e10699f91fa5c170a469f9296))

## [3.8.0](https://github.com/ppat/coder/compare/v3.7.0...v3.8.0) (2026-12-14)


### ✨ Features

* **image:** update upx/upx (v5.2.1 -&gt; v5.3.0) ([#992](https://github.com/ppat/coder/issues/992)) ([c6f1006](https://github.com/ppat/coder/commit/c6f10064e5aad743576c793927a1a88f50fb4c3b))


### 🐛 Enhancements + Bug Fixes

* **image:** update digest ubuntu (6a06111 -&gt; d66b366) ([#1001](https://github.com/ppat/coder/issues/1001)) ([0e000fb](https://github.com/ppat/coder/commit/0e000fb3bab471bd90aebedc7cb8ae7f9f373b7b))
* **image:** update upx/upx (v5.3.0 -&gt; v5.3.1) ([#1012](https://github.com/ppat/coder/issues/1012)) ([002b907](https://github.com/ppat/coder/commit/002b907e306f7a3349077383e5986f75befc4baf))

## [3.7.0](https://github.com/ppat/coder/compare/v3.6.0...v3.7.0) (2026-11-09)


### ✨ Features

* **template:** update hashicorp/kubernetes (3.2.1 -&gt; 3.4.0) ([#965](https://github.com/ppat/coder/issues/965)) ([748fc4f](https://github.com/ppat/coder/commit/748fc4f9be59e78c861bed784f5e8d0f148a987f))


### 🐛 Enhancements + Bug Fixes

* **image:** update digest ubuntu (c098726 -&gt; 6a06111) ([#980](https://github.com/ppat/coder/issues/980)) ([a4d60ed](https://github.com/ppat/coder/commit/a4d60ed6e46ac7cfb739560b7f778acce1bf3075))
* **image:** update digest ubuntu (da6fc2b -&gt; c098726) ([#958](https://github.com/ppat/coder/issues/958)) ([2740279](https://github.com/ppat/coder/commit/2740279a639d56c854573b7a190e7476ae2c3458))
* **template:** refactor template tests, ci workflows and introduce a preset for workspace template test cfg ([#985](https://github.com/ppat/coder/issues/985)) ([48ae072](https://github.com/ppat/coder/commit/48ae072c64bea9a6479fd5137403e3cf5452c338))

## [3.6.0](https://github.com/ppat/coder/compare/v3.5.2...v3.6.0) (2026-10-12)


### ✨ Features

* **template:** bound home-directory tool caches with an hourly cache GC ([#954](https://github.com/ppat/coder/issues/954)) ([7c3a1b1](https://github.com/ppat/coder/commit/7c3a1b1bf7db487eac63d732a412c0fe7bf81afc))

## [3.5.2](https://github.com/ppat/coder/compare/v3.5.1...v3.5.2) (2026-10-01)


### 🐛 Enhancements + Bug Fixes

* **image:** update digest ubuntu (2260313 -&gt; da6fc2b) ([#944](https://github.com/ppat/coder/issues/944)) ([03d49e0](https://github.com/ppat/coder/commit/03d49e004016309abb202dff39d5592d30927b00))
* **template:** drop broken file browser ([#950](https://github.com/ppat/coder/issues/950)) ([483981a](https://github.com/ppat/coder/commit/483981a4a5179879edee8a118bdaa6b44176d6e0))
* **template:** fix dotfiles script ([#948](https://github.com/ppat/coder/issues/948)) ([6204e8e](https://github.com/ppat/coder/commit/6204e8e374d490b7b6e3539450ddea7e13e22fff))

## [3.5.1](https://github.com/ppat/coder/compare/v3.5.0...v3.5.1) (2026-09-17)


### 🐛 Enhancements + Bug Fixes

* **template:** fix coder pod env var ([#942](https://github.com/ppat/coder/issues/942)) ([d045bf0](https://github.com/ppat/coder/commit/d045bf03abb03dbe7fad33973f64868a3f230ca4))

## [3.5.0](https://github.com/ppat/coder/compare/v3.4.2...v3.5.0) (2026-09-17)


### ✨ Features

* **template:** load coder agent env vars from k8s secret if available ([#940](https://github.com/ppat/coder/issues/940)) ([27ce30c](https://github.com/ppat/coder/commit/27ce30cf838428b5b6877903fc14ee13308a2a45))

## [3.4.2](https://github.com/ppat/coder/compare/v3.4.1...v3.4.2) (2026-09-17)


### 🐛 Enhancements + Bug Fixes

* **template:** fix startup scripts ([#938](https://github.com/ppat/coder/issues/938)) ([a344d53](https://github.com/ppat/coder/commit/a344d5335dce0318ba28c21ce864d502f589ef9b))

## [3.4.1](https://github.com/ppat/coder/compare/v3.4.0...v3.4.1) (2026-09-17)


### 🐛 Enhancements + Bug Fixes

* **template:** support explicit in-cluster authentication ([#934](https://github.com/ppat/coder/issues/934)) ([c03da50](https://github.com/ppat/coder/commit/c03da50c6c6b565582e75621300c521811e2c961))

## [3.4.0](https://github.com/ppat/coder/compare/v3.3.0...v3.4.0) (2026-09-17)


### ✨ Features

* **template:** add File Browser workspace app ([#928](https://github.com/ppat/coder/issues/928)) ([4ee1905](https://github.com/ppat/coder/commit/4ee19050ac06254a82f3e0d81edce839156bf6b8))
* **template:** add workspace-owned home storage ([#923](https://github.com/ppat/coder/issues/923)) ([e5d5743](https://github.com/ppat/coder/commit/e5d5743ec962639eddad9debebaa665fea90b054))


### 🐛 Enhancements + Bug Fixes

* simplify template storage and runtime tests ([#925](https://github.com/ppat/coder/issues/925)) ([c0a2247](https://github.com/ppat/coder/commit/c0a224744987f3be85cf43a4f09df2e423d46e1a))
* **template:** organize runtime assets into subdirectories ([#926](https://github.com/ppat/coder/issues/926)) ([5c42f5b](https://github.com/ppat/coder/commit/5c42f5b5abfd762741c9f6deb7cc29bd454b0113))

## [3.3.0](https://github.com/ppat/coder/compare/v3.2.0...v3.3.0) (2026-09-16)


### ✨ Features

* supervise user-defined workspace services ([#921](https://github.com/ppat/coder/issues/921)) ([0329913](https://github.com/ppat/coder/commit/03299138223c45f7a6963d2d8ba417c25b9b9cf6))

## [3.2.0](https://github.com/ppat/coder/compare/v3.1.0...v3.2.0) (2026-09-14)


### ✨ Features

* apply and test optional dotfiles on workspace start ([#915](https://github.com/ppat/coder/issues/915)) ([f42c36a](https://github.com/ppat/coder/commit/f42c36a64febddcdaf5ebae830a57696caaf4caa))

## [3.1.0](https://github.com/ppat/coder/compare/v3.0.0...v3.1.0) (2026-09-11)


### ✨ Features

* **template:** add dynamic workspace controls ([#912](https://github.com/ppat/coder/issues/912)) ([fc0f589](https://github.com/ppat/coder/commit/fc0f5891140b28fa6ecff1ffca3c3d251c353176))
* **template:** update coder/coder (2.18.0 -&gt; 2.19.0) ([#902](https://github.com/ppat/coder/issues/902)) ([aff6a09](https://github.com/ppat/coder/commit/aff6a097bde3c7a3672cc4d1646725a70134f133))


### 🐛 Enhancements + Bug Fixes

* **image:** update upx/upx (v5.2.0 -&gt; v5.2.1) ([#904](https://github.com/ppat/coder/issues/904)) ([3890d64](https://github.com/ppat/coder/commit/3890d6489e0dd8f52e8e68d8e103816d1ef160ee))
* **template:** restore sticky bit on workspace tmp ([#908](https://github.com/ppat/coder/issues/908)) ([8d1fe2a](https://github.com/ppat/coder/commit/8d1fe2a653f2cd653abf81d6527620f417aeab42))

## [3.0.0](https://github.com/ppat/coder/compare/v2.28.0...v3.0.0) (2026-09-01)


### ⚠ BREAKING CHANGES

* the template's authoring and CI toolchain is now OpenTofu, not Terraform - anyone working on templates/kubernetes/homelab-workspace needs `tofu` (via `mise install`) rather than `terraform` on PATH, and Renovate/commitlint commit scopes for provider/tool-version bumps are now opentofu-provider/opentofu-version instead of terraform-provider/ terraform-version.

### ✨ Features

* migrate homelab-workspace template toolchain to OpenTofu ([#898](https://github.com/ppat/coder/issues/898)) ([d464a67](https://github.com/ppat/coder/commit/d464a678fe3a6d328e9fc252db8ed30fcac80afe))

## [2.28.0](https://github.com/ppat/coder/compare/v2.27.1...v2.28.0) (2026-08-31)


### 🐛 Enhancements + Bug Fixes

* add annotation on coder workspace pods to tell descheduler to not evict them ([#894](https://github.com/ppat/coder/issues/894)) ([6ee84db](https://github.com/ppat/coder/commit/6ee84db71591a2043aa8547a266cd73a171eb17a))
* **dev-tools:** update bun (non-major) ([#890](https://github.com/ppat/coder/issues/890)) ([f6a347b](https://github.com/ppat/coder/commit/f6a347b7347a3ed87059e640b773381cfc4b198b))
* **dev-tools:** update tailscale/tailscale (v1.102.2 -&gt; v1.102.3) ([#885](https://github.com/ppat/coder/issues/885)) ([02cdea3](https://github.com/ppat/coder/commit/02cdea3ea9add2660e07bc38d500b5ea2cdaf497))
* **github-actions:** update ppat/github-workflows (v4.4.0 -&gt; v5.0.1) ([#877](https://github.com/ppat/coder/issues/877)) ([68cd8e7](https://github.com/ppat/coder/commit/68cd8e7649c60ecad8fc0acfbb374ff308c2fb6a))
* **github-actions:** update ppat/github-workflows (v5.0.1 -&gt; v6.0.0) ([#880](https://github.com/ppat/coder/issues/880)) ([a652150](https://github.com/ppat/coder/commit/a652150744dd5f6e5add70e4db8fb97498736055))
* govern the in-tree helpers the watchdog could not name ([#881](https://github.com/ppat/coder/issues/881)) ([d349321](https://github.com/ppat/coder/commit/d3493219aa1d5d7c0a7b7fe31e5ba9bfd7870268))
* **release:** add release please configuration ([#892](https://github.com/ppat/coder/issues/892)) ([7f1bc0b](https://github.com/ppat/coder/commit/7f1bc0b900b9e2c14b7ea80893be48e4c6b87ecf))
* **terraform-version:** update terraform (non-major) ([#889](https://github.com/ppat/coder/issues/889)) ([ea81c25](https://github.com/ppat/coder/commit/ea81c25431a2966ea29de0c9120d6fabae38edfe))
* update digest ubuntu (678c655 -&gt; 2260313) ([#879](https://github.com/ppat/coder/issues/879)) ([2c1f767](https://github.com/ppat/coder/commit/2c1f767e42e5192bc0a918dd5e46929fadae3236))


### 🛠 Improvements

* correct and evidence the memory watchdog's kill-path claims ([#882](https://github.com/ppat/coder/issues/882)) ([b4d2c47](https://github.com/ppat/coder/commit/b4d2c475ff75ffa3e450d377dc401bd3fbde93e2))
* state why the heap ceiling is not ordered ahead of the share ([#886](https://github.com/ppat/coder/issues/886)) ([5c1f6da](https://github.com/ppat/coder/commit/5c1f6da162e04e846fe7f27da5047f4a302d8b31))


### ✨ Features

* **github-actions:** publish coder-workspace images to GHCR on release ([#878](https://github.com/ppat/coder/issues/878)) ([41c71c1](https://github.com/ppat/coder/commit/41c71c10dfa0eba2d01054dfe707d4c83ef2d7de))
* give the VS Code tree one memory envelope and shares of it ([#884](https://github.com/ppat/coder/issues/884)) ([f8cc458](https://github.com/ppat/coder/commit/f8cc4583af52bcc4de531e6911339f25b30a96bd))
* update ppat/renovate-presets (v0.2.1 -&gt; v0.3.0) ([#888](https://github.com/ppat/coder/issues/888)) ([f3364d6](https://github.com/ppat/coder/commit/f3364d6612b2d893a93927d7e6e6b855006cdfcf))

## [2.27.1](https://github.com/ppat/coder/compare/v2.27.0...v2.27.1) (2026-08-19)

## [2.27.0](https://github.com/ppat/coder/compare/v2.26.0...v2.27.0) (2026-08-18)

## [2.26.0](https://github.com/ppat/coder/compare/v2.25.0...v2.26.0) (2026-08-18)

## [2.25.0](https://github.com/ppat/coder/compare/v2.24.0...v2.25.0) (2026-08-17)

## [2.24.0](https://github.com/ppat/coder/compare/v2.23.0...v2.24.0) (2026-08-02)

## [2.23.0](https://github.com/ppat/coder/compare/v2.22.0...v2.23.0) (2026-05-19)

### ✨ Features

* **terraform-provider:** update coder/coder (2.13.1 -> 2.15.0) ([#798](https://github.com/ppat/coder/issues/798)) ([25ceef1](https://github.com/ppat/coder/commit/25ceef1043ac387cc6ed8e1c7c0d905764bd11c2))
* **terraform-provider:** update hashicorp/kubernetes (3.0.1 -> 3.1.0) ([#817](https://github.com/ppat/coder/issues/817)) ([416d145](https://github.com/ppat/coder/commit/416d1456e05da6c66ee645bce83f7d2c2baeca45))
* update suzuki-shunsuke/renovate-config (3.3.1 -> 4.0.0) ([#797](https://github.com/ppat/coder/issues/797)) ([b185427](https://github.com/ppat/coder/commit/b185427e9ea761ab91a196d87fca68d1a6c2760f))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** drop aqua based installation of cli-tools as they are now installed by homebrew at runtime ([#821](https://github.com/ppat/coder/issues/821)) ([7ce8211](https://github.com/ppat/coder/commit/7ce8211e7900ac41c39d734c46b668c10016af5e))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.492.0 -> v4.493.0) ([#800](https://github.com/ppat/coder/issues/800)) ([adb3d61](https://github.com/ppat/coder/commit/adb3d61577f407ccf08026246b6f7526e36c3a66))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.493.0 -> v4.494.1) ([#801](https://github.com/ppat/coder/issues/801)) ([ef59f15](https://github.com/ppat/coder/commit/ef59f154ecee0fb5e7a6dba240048c60b427c9a3))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.494.1 -> v4.495.0) ([#802](https://github.com/ppat/coder/issues/802)) ([f5f26dd](https://github.com/ppat/coder/commit/f5f26dd338dfaffa29b502be8d3fe3511c1a7d68))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.495.0 -> v4.496.0) ([#803](https://github.com/ppat/coder/issues/803)) ([fffcfba](https://github.com/ppat/coder/commit/fffcfba6f547f3509a7277d1ba30f97335499e02))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.496.0 -> v4.497.0) ([#806](https://github.com/ppat/coder/issues/806)) ([6f86fe3](https://github.com/ppat/coder/commit/6f86fe3e05f3d1beece824ac1ff538d30a54a5c2))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.497.0 -> v4.499.0) ([#808](https://github.com/ppat/coder/issues/808)) ([ed40ba3](https://github.com/ppat/coder/commit/ed40ba3bfd94d09fa62275f3f3bfd47abb932c88))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.499.0 -> v4.500.0) ([#810](https://github.com/ppat/coder/issues/810)) ([5565c77](https://github.com/ppat/coder/commit/5565c776f427aa61245024db5f050d2d975bf991))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.500.0 -> v4.503.0) ([#811](https://github.com/ppat/coder/issues/811)) ([74b32ce](https://github.com/ppat/coder/commit/74b32ce375d6a2276cbb7955cf78db20af2c0180))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.503.0 -> v4.505.0) ([#812](https://github.com/ppat/coder/issues/812)) ([5f22791](https://github.com/ppat/coder/commit/5f227910053aa09775879c0a8140bd8861c15b1b))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.505.0 -> v4.510.0) ([#813](https://github.com/ppat/coder/issues/813)) ([53901fa](https://github.com/ppat/coder/commit/53901faa41c9f06f36251fe2fa5c9b08f5deb1ac))
* **cli-tools:** update aquaproj/aqua (v2.57.1 -> v2.57.2) ([#809](https://github.com/ppat/coder/issues/809)) ([20707a6](https://github.com/ppat/coder/commit/20707a6a76ae88e05a6b89858b8e0c3d3e1eb68d))
* **cli-tools:** update cli-tools ([#799](https://github.com/ppat/coder/issues/799)) ([4d4c224](https://github.com/ppat/coder/commit/4d4c2241896231a6345314228ac29cdd8051a777))
* **cli-tools:** update cli-tools ([#807](https://github.com/ppat/coder/issues/807)) ([6eb4895](https://github.com/ppat/coder/commit/6eb489568ed8fba673220c451852d470a3642bf5))
* **cli-tools:** update cli-tools ([#814](https://github.com/ppat/coder/issues/814)) ([7844543](https://github.com/ppat/coder/commit/7844543a403f0ab9037986df1c8df5b5ba9b4d31))
* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (non-major) ([#815](https://github.com/ppat/coder/issues/815)) ([51ecdc5](https://github.com/ppat/coder/commit/51ecdc5e121e4da3287b4bc400bfd3fb02e6e654))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#804](https://github.com/ppat/coder/issues/804)) ([9c84de5](https://github.com/ppat/coder/commit/9c84de5cf54dd7c8ad3580b390d90d23440c568f))
* **terraform-version:** update terraform (non-major) ([#805](https://github.com/ppat/coder/issues/805)) ([013a23b](https://github.com/ppat/coder/commit/013a23bdd500ff58f9828c08b79c3f2092a9969a))
* **terraform-version:** update terraform (non-major) ([#816](https://github.com/ppat/coder/issues/816)) ([642ab2c](https://github.com/ppat/coder/commit/642ab2cee08967e5ff1397915a82916790d1ab48))

## [2.22.0](https://github.com/ppat/coder/compare/v2.21.0...v2.22.0) (2026-04-18)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.56.7 -> v2.57.0) ([#785](https://github.com/ppat/coder/issues/785)) ([2481566](https://github.com/ppat/coder/commit/2481566b6a41e74d422b163d5c226eae9ef08749))
* **cli-tools:** update bitwarden/clients (v2025.12.1 -> v2026.1.0) ([#792](https://github.com/ppat/coder/issues/792)) ([f4dae7e](https://github.com/ppat/coder/commit/f4dae7ec5daf4ffaa7c084cfa2e5545e068267d3))
* update aquaproj/aqua-renovate-config (2.10.0 -> 2.11.0) ([#779](https://github.com/ppat/coder/issues/779)) ([fa43cb3](https://github.com/ppat/coder/commit/fa43cb37edce9fa76549b79bc519fa39315008e2))
* update aquaproj/aqua-renovate-config (2.11.0 -> 2.12.0) ([#793](https://github.com/ppat/coder/issues/793)) ([5e100da](https://github.com/ppat/coder/commit/5e100da24b2f8f91bfbc6c98adc43eacb05a16bf))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.464.0 -> v4.466.0) ([#766](https://github.com/ppat/coder/issues/766)) ([373371f](https://github.com/ppat/coder/commit/373371f68602ef73ef422a9ccf16ee01756ff022))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.466.0 -> v4.468.0) ([#767](https://github.com/ppat/coder/issues/767)) ([5ef6cd2](https://github.com/ppat/coder/commit/5ef6cd266de26b21b6a0b276df3e299d1b145a95))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.468.0 -> v4.470.0) ([#771](https://github.com/ppat/coder/issues/771)) ([a1769b0](https://github.com/ppat/coder/commit/a1769b0cb099c24a816a86fbee198bd1e498f8c4))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.470.0 -> v4.478.0) ([#772](https://github.com/ppat/coder/issues/772)) ([ae5d0be](https://github.com/ppat/coder/commit/ae5d0be854602dbd47b860e9193ddf49e5cc7637))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.478.0 -> v4.486.0) ([#781](https://github.com/ppat/coder/issues/781)) ([2c981f3](https://github.com/ppat/coder/commit/2c981f39ee4e02c3b6a257ce83e45fd2b440974e))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.486.0 -> v4.487.0) ([#790](https://github.com/ppat/coder/issues/790)) ([5ac7a32](https://github.com/ppat/coder/commit/5ac7a32b6dfd392a56766f2834c9e5cd1c379d40))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.487.0 -> v4.489.0) ([#791](https://github.com/ppat/coder/issues/791)) ([a7d1b87](https://github.com/ppat/coder/commit/a7d1b876df2da75703a272522b12812e50f2db67))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.489.0 -> v4.491.0) ([#794](https://github.com/ppat/coder/issues/794)) ([815fd52](https://github.com/ppat/coder/commit/815fd5267d04a597a2b615b1fda587a30ec7c556))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.491.0 -> v4.492.0) ([#795](https://github.com/ppat/coder/issues/795)) ([059e2b0](https://github.com/ppat/coder/commit/059e2b04bd1a19adc39452f57cfb5b9541bcdba1))
* **cli-tools:** update aquaproj/aqua (v2.56.5 -> v2.56.6) ([#765](https://github.com/ppat/coder/issues/765)) ([50fb985](https://github.com/ppat/coder/commit/50fb985e5ad20f513af85117610544d9d33f547d))
* **cli-tools:** update aquaproj/aqua (v2.56.6 -> v2.56.7) ([#776](https://github.com/ppat/coder/issues/776)) ([9fcd4cb](https://github.com/ppat/coder/commit/9fcd4cbab67c5c5e456b64b6c66a0f3fcab906d0))
* **cli-tools:** update aquaproj/aqua (v2.57.0 -> v2.57.1) ([#786](https://github.com/ppat/coder/issues/786)) ([874508d](https://github.com/ppat/coder/commit/874508d3924c05cbe79785a936604768d5449180))
* **cli-tools:** update cli-tools ([#777](https://github.com/ppat/coder/issues/777)) ([7d12b0a](https://github.com/ppat/coder/commit/7d12b0a975bb4c0b4d684489befc5b76ac0dffad))
* **cli-tools:** update cli-tools ([#780](https://github.com/ppat/coder/issues/780)) ([d5b8aa4](https://github.com/ppat/coder/commit/d5b8aa402c8159ce0cc8140b84de6c2519b734c3))
* **cli-tools:** update cli-tools ([#796](https://github.com/ppat/coder/issues/796)) ([51f16ad](https://github.com/ppat/coder/commit/51f16adfe1f81d7afd0f033e0553464322be6722))
* **cli-tools:** update jdx/mise (v2026.3.9 -> v2026.3.17) ([#789](https://github.com/ppat/coder/issues/789)) ([14362c1](https://github.com/ppat/coder/commit/14362c180c7a44073862565df892c4a096718465))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#775](https://github.com/ppat/coder/issues/775)) ([6af606e](https://github.com/ppat/coder/commit/6af606ec51928f365068c56d864192b08774a682))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#788](https://github.com/ppat/coder/issues/788)) ([d30b45f](https://github.com/ppat/coder/commit/d30b45fb8b14d87f3b186dadc27f7056381717e0))
* **dev-tools:** update tailscale/tailscale (v1.94.1 -> v1.94.2) ([#773](https://github.com/ppat/coder/issues/773)) ([4ee9f59](https://github.com/ppat/coder/commit/4ee9f5994b1b4ab2f3e537599584dd1fa74eff70))
* **dev-tools:** update tailscale/tailscale (v1.94.2 -> v1.96.4) ([#784](https://github.com/ppat/coder/issues/784)) ([1e32237](https://github.com/ppat/coder/commit/1e32237a4372f8f3b5220b32310c60f7df4d1c50))
* **terraform-version:** update terraform (non-major) ([#768](https://github.com/ppat/coder/issues/768)) ([4787858](https://github.com/ppat/coder/commit/4787858f7cc077a9f4a027461b2eee364db78669))
* **terraform-version:** update terraform (non-major) ([#774](https://github.com/ppat/coder/issues/774)) ([ac238cb](https://github.com/ppat/coder/commit/ac238cbcd005c84ce6bf7be5044b7dc4037d1cc8))
* **terraform-version:** update terraform (non-major) ([#778](https://github.com/ppat/coder/issues/778)) ([f560a13](https://github.com/ppat/coder/commit/f560a13d319cc2a47b9a23e8d32a48e3b8d43855))
* **terraform-version:** update terraform (non-major) ([#787](https://github.com/ppat/coder/issues/787)) ([94704f4](https://github.com/ppat/coder/commit/94704f4bb57139c6936e11e2fed8d36bf30cfc05))
* update digest ubuntu (cd1dba6 -> d1e2e92) ([#770](https://github.com/ppat/coder/issues/770)) ([246edd0](https://github.com/ppat/coder/commit/246edd0b6f47399a5f44dc82fa04b21ccb55fc4b))
* update digest ubuntu (d1e2e92 -> c4a8d55) ([#782](https://github.com/ppat/coder/issues/782)) ([bcabebe](https://github.com/ppat/coder/commit/bcabebe95729a0643331587a6e7728923e5c8131))
* update ppat/renovate-presets (v0.1.0 -> v0.1.1) ([#783](https://github.com/ppat/coder/issues/783)) ([cac887b](https://github.com/ppat/coder/commit/cac887b1d3a8fa4efbbba5a04fbaef9b25d84007))

## [2.21.0](https://github.com/ppat/coder/compare/v2.20.0...v2.21.0) (2026-01-30)

### ✨ Features

* **cli-tools:** update jdx/mise (v2025.12.13 -> v2026.1.1) ([#744](https://github.com/ppat/coder/issues/744)) ([d9a26f8](https://github.com/ppat/coder/commit/d9a26f81911c45cc21c7e559b87a6772077fcb93))
* update aquaproj/aqua-renovate-config (2.9.0 -> 2.10.0) ([#760](https://github.com/ppat/coder/issues/760)) ([dc70425](https://github.com/ppat/coder/commit/dc7042537d468ba3ce57f1658d756239bf0d3200))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.447.1 -> v4.448.0) ([#736](https://github.com/ppat/coder/issues/736)) ([c18bc94](https://github.com/ppat/coder/commit/c18bc94f699f077786e7e88ed2e8897f91cfae84))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.448.0 -> v4.448.1) ([#738](https://github.com/ppat/coder/issues/738)) ([4707fdd](https://github.com/ppat/coder/commit/4707fdd507d15764e3b25798e9864775086d4fa4))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.448.1 -> v4.449.0) ([#739](https://github.com/ppat/coder/issues/739)) ([dc505c1](https://github.com/ppat/coder/commit/dc505c19866024527f36b2e3600e59c774781053))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.449.0 -> v4.451.0) ([#740](https://github.com/ppat/coder/issues/740)) ([54800d1](https://github.com/ppat/coder/commit/54800d115b605571f6d2b12d9abdd936b550b62a))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.451.0 -> v4.451.1) ([#742](https://github.com/ppat/coder/issues/742)) ([1b1b29f](https://github.com/ppat/coder/commit/1b1b29f91cbba55d6a1c9252d11c5f08d5f53072))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.451.1 -> v4.454.0) ([#746](https://github.com/ppat/coder/issues/746)) ([dceb43e](https://github.com/ppat/coder/commit/dceb43e03d5cd2157d4c1890ce0cfd0f99e062ba))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.454.0 -> v4.456.0) ([#752](https://github.com/ppat/coder/issues/752)) ([47f2ef3](https://github.com/ppat/coder/commit/47f2ef3e18035a8b116524a2ab2a104a9b18282d))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.456.0 -> v4.458.0) ([#754](https://github.com/ppat/coder/issues/754)) ([abfa585](https://github.com/ppat/coder/commit/abfa5850f54052d7ca9c1a225f5155d67252ccc3))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.458.0 -> v4.459.0) ([#755](https://github.com/ppat/coder/issues/755)) ([e3fae3c](https://github.com/ppat/coder/commit/e3fae3cbfd6576e96ae3686cca99d0fb6a3a36a5))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.459.0 -> v4.461.0) ([#758](https://github.com/ppat/coder/issues/758)) ([9076620](https://github.com/ppat/coder/commit/9076620500f673d217cbd3e713cfd39ebdd2d2f5))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.461.0 -> v4.462.0) ([#761](https://github.com/ppat/coder/issues/761)) ([b523e5c](https://github.com/ppat/coder/commit/b523e5cdc622bc64a4bdd5255134725bad251c57))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.462.0 -> v4.464.0) ([#764](https://github.com/ppat/coder/issues/764)) ([c0aa58d](https://github.com/ppat/coder/commit/c0aa58dee2cc3d25e9b505d8a179e620172e2264))
* **cli-tools:** update aquaproj/aqua (v2.56.1 -> v2.56.2) ([#743](https://github.com/ppat/coder/issues/743)) ([54826ba](https://github.com/ppat/coder/commit/54826ba1262c025ebfc93c8e51ab3192ec5bc3c8))
* **cli-tools:** update aquaproj/aqua (v2.56.2 -> v2.56.3) ([#750](https://github.com/ppat/coder/issues/750)) ([9022e8f](https://github.com/ppat/coder/commit/9022e8fee4accdfe42757fe26e8d3eecf6aa3998))
* **cli-tools:** update aquaproj/aqua (v2.56.3 -> v2.56.5) ([#753](https://github.com/ppat/coder/issues/753)) ([ff13e55](https://github.com/ppat/coder/commit/ff13e55a2c32080425d61f9b13453ab595203846))
* **cli-tools:** update cli-tools ([#751](https://github.com/ppat/coder/issues/751)) ([956331d](https://github.com/ppat/coder/commit/956331d8532ef779cfacdcf57f6a51f5317a6398))
* **cli-tools:** update jdx/mise (v2026.1.3 -> v2026.1.6) ([#756](https://github.com/ppat/coder/issues/756)) ([a82abd2](https://github.com/ppat/coder/commit/a82abd2769378bf95b6ee3f35c94087c43ad0bd4))
* **cli-tools:** update jdx/mise (v2026.1.6 -> v2026.1.11) ([#762](https://github.com/ppat/coder/issues/762)) ([ea6f2b4](https://github.com/ppat/coder/commit/ea6f2b489f2d690225f3f964da87a13408902f5f))
* **cli-tools:** update twpayne/chezmoi (v2.68.1 -> v2.69.0) ([#745](https://github.com/ppat/coder/issues/745)) ([7953065](https://github.com/ppat/coder/commit/7953065746d92e0b88609a587f5d6c753405424c))
* **cli-tools:** update twpayne/chezmoi (v2.69.0 -> v2.69.1) ([#749](https://github.com/ppat/coder/issues/749)) ([403537c](https://github.com/ppat/coder/commit/403537c7d0268de20303f5848b60105746d36057))
* **cli-tools:** update upx/upx (v5.0.2 -> v5.1.0) ([#747](https://github.com/ppat/coder/issues/747)) ([aa19f19](https://github.com/ppat/coder/commit/aa19f19fb420d8dbd4018fd64c5791f9963ae802))
* **dev-tools:** update pre-commit packages (non-major) ([#757](https://github.com/ppat/coder/issues/757)) ([4d88bd4](https://github.com/ppat/coder/commit/4d88bd4c4a50f93db96a0bc809be28b8f86ec78a))
* **dev-tools:** update tailscale/tailscale (v1.92.3 -> v1.92.5) ([#741](https://github.com/ppat/coder/issues/741)) ([4606d66](https://github.com/ppat/coder/commit/4606d6656aaa08dbeadb2880349e6cf2e670f424))
* **dev-tools:** update tailscale/tailscale (v1.92.5 -> v1.94.1) ([#763](https://github.com/ppat/coder/issues/763)) ([e702c35](https://github.com/ppat/coder/commit/e702c3502705f5966d93e59f3ba41e5cfd12e10b))
* **terraform-version:** update terraform (non-major) ([#759](https://github.com/ppat/coder/issues/759)) ([e665f56](https://github.com/ppat/coder/commit/e665f56ccf1eaa681f9abc2326b57ab14c3dab52))
* update digest ubuntu (c35e29c -> cd1dba6) ([#748](https://github.com/ppat/coder/issues/748)) ([010259d](https://github.com/ppat/coder/commit/010259d19d9b7c408071f1ffedfce64a8219f1a7))

## [2.20.0](https://github.com/ppat/coder/compare/v2.19.0...v2.20.0) (2026-01-02)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.55.3 -> v2.56.1) ([#735](https://github.com/ppat/coder/issues/735)) ([addfaa1](https://github.com/ppat/coder/commit/addfaa170b5d6cfaf764aa4e585937b7909f5429))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.444.2 -> v4.445.0) ([#727](https://github.com/ppat/coder/issues/727)) ([d36c4d8](https://github.com/ppat/coder/commit/d36c4d885bd42120d23dcae8773b41a7d9c46d70))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.445.0 -> v4.446.0) ([#730](https://github.com/ppat/coder/issues/730)) ([17410ed](https://github.com/ppat/coder/commit/17410ed99eba927eeb4953e8952b0d531f2e720c))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.446.0 -> v4.447.0) ([#732](https://github.com/ppat/coder/issues/732)) ([4cfdee3](https://github.com/ppat/coder/commit/4cfdee3b705753b1ea8a686f8e81c8aa27445ca8))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.447.0 -> v4.447.1) ([#733](https://github.com/ppat/coder/issues/733)) ([b6f4fff](https://github.com/ppat/coder/commit/b6f4fff80405551120ac9d4f0e6ca58c9199b110))
* **cli-tools:** update cli-tools ([#729](https://github.com/ppat/coder/issues/729)) ([47483e0](https://github.com/ppat/coder/commit/47483e015226def0af2a1a43563767ef03a3ed2d))
* **cli-tools:** update cli-tools ([#734](https://github.com/ppat/coder/issues/734)) ([7350f70](https://github.com/ppat/coder/commit/7350f7001c4011982f69603b3f73d1c330246ca6))
* **dev-tools:** update tailscale/tailscale (v1.90.9 -> v1.92.3) ([#728](https://github.com/ppat/coder/issues/728)) ([49ba4f8](https://github.com/ppat/coder/commit/49ba4f81d5b1b3293e11cedc283aa5a0264bd596))
* **terraform-version:** update terraform (non-major) ([#731](https://github.com/ppat/coder/issues/731)) ([ce484d8](https://github.com/ppat/coder/commit/ce484d852e126d6539571b0d568c57878ac9ce74))
* update k8s resources to v1 terraform resource types in workspace template ([#726](https://github.com/ppat/coder/issues/726)) ([37f150f](https://github.com/ppat/coder/commit/37f150f282b2aea7c5fccdef1c296b7e2f4e09c2))

## [2.19.0](https://github.com/ppat/coder/compare/v2.18.0...v2.19.0) (2025-12-16)

### ✨ Features

* **terraform-provider:** update coder/coder (2.11.0 -> 2.12.0) ([#701](https://github.com/ppat/coder/issues/701)) ([f4e8318](https://github.com/ppat/coder/commit/f4e83187acd0336593b1bc4a763e25b5ce7e1764))
* **terraform-provider:** update coder/coder (2.12.0 -> 2.13.1) ([#717](https://github.com/ppat/coder/issues/717)) ([6f750d6](https://github.com/ppat/coder/commit/6f750d6017aff7d2c35766100e6c18029134bdb3))
* **terraform-provider:** update hashicorp/kubernetes (2.38.0 -> 3.0.0) ([#718](https://github.com/ppat/coder/issues/718)) ([c9d81b5](https://github.com/ppat/coder/commit/c9d81b50c53c5d12a5e2f0b9f628bbdab0f9c5f9))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.427.0 -> v4.428.0) ([#692](https://github.com/ppat/coder/issues/692)) ([6633c6c](https://github.com/ppat/coder/commit/6633c6c71065067e555d152446b8c40dcf0913cf))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.428.0 -> v4.430.0) ([#697](https://github.com/ppat/coder/issues/697)) ([e119a1f](https://github.com/ppat/coder/commit/e119a1ffe7d95be95fa9431531e659600becf7c0))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.430.0 -> v4.432.0) ([#699](https://github.com/ppat/coder/issues/699)) ([65de51d](https://github.com/ppat/coder/commit/65de51d0fdfedcd79f037ed081b06379271ea1a0))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.432.0 -> v4.433.0) ([#702](https://github.com/ppat/coder/issues/702)) ([1328de5](https://github.com/ppat/coder/commit/1328de5d7e52c3cf6b07b091cf8f8462fa765825))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.433.0 -> v4.435.0) ([#706](https://github.com/ppat/coder/issues/706)) ([60b3f1f](https://github.com/ppat/coder/commit/60b3f1f1a86b319b53263c058141a204d6b852a6))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.435.0 -> v4.444.0) ([#709](https://github.com/ppat/coder/issues/709)) ([c388122](https://github.com/ppat/coder/commit/c388122ed535cf2e1e8996772edda1cb70d8a9c9))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.444.0 -> v4.444.2) ([#721](https://github.com/ppat/coder/issues/721)) ([ffa4b6a](https://github.com/ppat/coder/commit/ffa4b6abec673a8bfd309b7226f1268bf2735235))
* **cli-tools:** update aquaproj/aqua (v2.55.0 -> v2.55.1) ([#698](https://github.com/ppat/coder/issues/698)) ([68e4db3](https://github.com/ppat/coder/commit/68e4db3e9d510892e949f906a5e5fae29af2c94d))
* **cli-tools:** update aquaproj/aqua (v2.55.1 -> v2.55.3) ([#716](https://github.com/ppat/coder/issues/716)) ([12bc7cd](https://github.com/ppat/coder/commit/12bc7cda0c21e1b14f7e32f32a9f009a253ee6dc))
* **cli-tools:** update cli-tools ([#691](https://github.com/ppat/coder/issues/691)) ([ca3045d](https://github.com/ppat/coder/commit/ca3045d369a166eeaaddf75224114c5ccfdd8a6f))
* **cli-tools:** update cli-tools ([#693](https://github.com/ppat/coder/issues/693)) ([b641eee](https://github.com/ppat/coder/commit/b641eee425884995689a99b186e3d14c74572999))
* **cli-tools:** update cli-tools ([#708](https://github.com/ppat/coder/issues/708)) ([eee90ed](https://github.com/ppat/coder/commit/eee90ed4501cc53e9856eec72e5f3b6524714fca))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#712](https://github.com/ppat/coder/issues/712)) ([52dee06](https://github.com/ppat/coder/commit/52dee06042830d0b2a3a5d6840d45e9f6c7701d0))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#723](https://github.com/ppat/coder/issues/723)) ([48b71b3](https://github.com/ppat/coder/commit/48b71b391d60caae764a38d517be7765b42873e3))
* **dev-tools:** update node (major) ([#714](https://github.com/ppat/coder/issues/714)) ([8a2584e](https://github.com/ppat/coder/commit/8a2584e47c4f91300010ef543ed6137d051e5af5))
* **dev-tools:** update tailscale/tailscale (v1.88.3 -> v1.90.4) ([#696](https://github.com/ppat/coder/issues/696)) ([6000929](https://github.com/ppat/coder/commit/6000929839976437a608f4bcfb2f6bd4c9e466dc))
* **dev-tools:** update tailscale/tailscale (v1.90.4 -> v1.90.6) ([#700](https://github.com/ppat/coder/issues/700)) ([7c2bb41](https://github.com/ppat/coder/commit/7c2bb41af65b7dbb39718024069247b11fcd5140))
* **dev-tools:** update tailscale/tailscale (v1.90.6 -> v1.90.8) ([#707](https://github.com/ppat/coder/issues/707)) ([91b07e6](https://github.com/ppat/coder/commit/91b07e6a4cd86d5d0235d751066fe002495bdf3a))
* **dev-tools:** update tailscale/tailscale (v1.90.8 -> v1.90.9) ([#710](https://github.com/ppat/coder/issues/710)) ([6af02d9](https://github.com/ppat/coder/commit/6af02d950f432b8d79e36d8bd6439d7f100a0ebb))
* **github-actions:** update digest actions/checkout (08eba0b -> 34e1148) ([#711](https://github.com/ppat/coder/issues/711)) ([e054ffa](https://github.com/ppat/coder/commit/e054ffac5dbfdf0247a0258a0df3cff3b4162de8))
* **github-actions:** update ppat/github-workflows (v3.0.0 -> v3.0.1) ([#695](https://github.com/ppat/coder/issues/695)) ([817ba17](https://github.com/ppat/coder/commit/817ba175001b32d1363e6d1b0b2f5889d902a5f4))
* **github-actions:** update ppat/github-workflows (v3.0.1 -> v3.1.0) ([#719](https://github.com/ppat/coder/issues/719)) ([613f639](https://github.com/ppat/coder/commit/613f639f1d8f33ce2e1e12a66d8dccb797f6f38d))
* **github-actions:** update ppat/github-workflows (v3.1.0 -> v3.2.0) ([#724](https://github.com/ppat/coder/issues/724)) ([9538b51](https://github.com/ppat/coder/commit/9538b51dd634aebf78ff4754c064e1ec43aa02e5))
* **terraform-provider:** update hashicorp/kubernetes (3.0.0 -> 3.0.1) ([#722](https://github.com/ppat/coder/issues/722)) ([8478a6b](https://github.com/ppat/coder/commit/8478a6b5c806e2b6d16748c4bfed06222546b8e7))
* **terraform-version:** update terraform (non-major) ([#694](https://github.com/ppat/coder/issues/694)) ([8179ef7](https://github.com/ppat/coder/commit/8179ef7d3a7cd69676be130ff0c09b5774f7b326))
* **terraform-version:** update terraform (non-major) ([#705](https://github.com/ppat/coder/issues/705)) ([17570aa](https://github.com/ppat/coder/commit/17570aa3a1e7afe0b567acc15eb043baf989c0a1))
* **terraform-version:** update terraform (non-major) ([#713](https://github.com/ppat/coder/issues/713)) ([2251cac](https://github.com/ppat/coder/commit/2251cac3c2a3a9499134f16c6b2a9144fc7edce8))
* **terraform-version:** update terraform (non-major) ([#720](https://github.com/ppat/coder/issues/720)) ([076796d](https://github.com/ppat/coder/commit/076796d9ef18265e75f5bdcf2904cdc62589dfdc))
* update digest ubuntu (66460d5 -> e96e81f) ([#703](https://github.com/ppat/coder/issues/703)) ([2bc3436](https://github.com/ppat/coder/commit/2bc34360d7642a5e7d2bf1be53f1fde6498af952))
* update digest ubuntu (e96e81f -> c35e29c) ([#704](https://github.com/ppat/coder/issues/704)) ([3727b82](https://github.com/ppat/coder/commit/3727b824834708d25ce96cd7da2778c3c5892cd2))

## [2.18.0](https://github.com/ppat/coder/compare/v2.17.0...v2.18.0) (2025-10-21)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.54.1 -> v2.55.0) ([#678](https://github.com/ppat/coder/issues/678)) ([7762fa1](https://github.com/ppat/coder/commit/7762fa1c0d445675ecb868c1eb53415c31c5fa53))
* update ppat/renovate-presets (v0.0.4 -> v0.1.0) ([#687](https://github.com/ppat/coder/issues/687)) ([1fd7767](https://github.com/ppat/coder/commit/1fd7767b3c010860b9c868edf94bb67716c32f0a))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.417.0 -> v4.418.0) ([#677](https://github.com/ppat/coder/issues/677)) ([8dc0bed](https://github.com/ppat/coder/commit/8dc0bedc92b12fdd0e135c020979422d2b5974f2))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.418.0 -> v4.419.0) ([#680](https://github.com/ppat/coder/issues/680)) ([1a2288b](https://github.com/ppat/coder/commit/1a2288b35484aca8eacd6f7a995f1554142e0c0f))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.419.0 -> v4.426.0) ([#682](https://github.com/ppat/coder/issues/682)) ([cb3c2fc](https://github.com/ppat/coder/commit/cb3c2fc7bc2f6c8cd62ebc3d585715aae1e1d693))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.426.0 -> v4.427.0) ([#688](https://github.com/ppat/coder/issues/688)) ([507b873](https://github.com/ppat/coder/commit/507b87398010a0c2134b5821bde68b2c18184247))
* **cli-tools:** update cli-tools ([#684](https://github.com/ppat/coder/issues/684)) ([c3dc581](https://github.com/ppat/coder/commit/c3dc5813a2f7293773f80e819c474e5ca8a72c3a))
* **cli-tools:** update jdx/mise (v2025.10.7 -> v2025.10.8) ([#689](https://github.com/ppat/coder/issues/689)) ([860e13e](https://github.com/ppat/coder/commit/860e13e16f7fa0cdae7b0ddf7d4bd87be7915eb6))
* **cli-tools:** update jdx/mise (v2025.9.20 -> v2025.9.24) ([#679](https://github.com/ppat/coder/issues/679)) ([d12d679](https://github.com/ppat/coder/commit/d12d679f0469a85ad199150c543278aba6be8c1e))
* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (non-major) ([#685](https://github.com/ppat/coder/issues/685)) ([d74befc](https://github.com/ppat/coder/commit/d74befc7d65a29dab322fd3d9773504dfcaa1da5))
* **github-actions:** update ppat/github-workflows (v2.1.1 -> v3.0.0) ([#690](https://github.com/ppat/coder/issues/690)) ([bc3ba0d](https://github.com/ppat/coder/commit/bc3ba0d801b8c40581eb84c3c4f72c8fbad19b80))
* update digest ubuntu (59a458b -> 66460d5) ([#683](https://github.com/ppat/coder/issues/683)) ([8e122a8](https://github.com/ppat/coder/commit/8e122a820a6d91dff8eb2a650f14310e9443445f))
* update digest ubuntu (728785b -> 59a458b) ([#681](https://github.com/ppat/coder/issues/681)) ([0114956](https://github.com/ppat/coder/commit/0114956de5792e83c85abedf967855fcc361826b))

## [2.17.0](https://github.com/ppat/coder/compare/v2.16.0...v2.17.0) (2025-10-04)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.53.11 -> v2.54.1) ([#665](https://github.com/ppat/coder/issues/665)) ([4f1b6b0](https://github.com/ppat/coder/commit/4f1b6b0f5378401ed88a3ab7ce85c96cd77bb25d))
* **terraform-provider:** update coder/coder (2.10.1 -> 2.11.0) ([#676](https://github.com/ppat/coder/issues/676)) ([427fcc5](https://github.com/ppat/coder/commit/427fcc5dace750df14ce5a10c5d7fc664323d112))
* update aquaproj/aqua-renovate-config (2.8.2 -> 2.9.0) ([#662](https://github.com/ppat/coder/issues/662)) ([fc34763](https://github.com/ppat/coder/commit/fc34763a5dfcf9fda8d293563ce33eca6c2ff5f9))
* update suzuki-shunsuke/renovate-config (3.2.2 -> 3.3.0) ([#650](https://github.com/ppat/coder/issues/650)) ([fc82398](https://github.com/ppat/coder/commit/fc82398f93109f8e74a7915ff45c46b02a8b9e66))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.406.0 -> v4.407.2) ([#644](https://github.com/ppat/coder/issues/644)) ([0f8eb9d](https://github.com/ppat/coder/commit/0f8eb9dee0ddaf70b73e48c5f95cd35905210462))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.407.2 -> v4.407.3) ([#647](https://github.com/ppat/coder/issues/647)) ([abed607](https://github.com/ppat/coder/commit/abed6070ff58069093d9f1bd89312893b96785d6))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.407.3 -> v4.409.0) ([#648](https://github.com/ppat/coder/issues/648)) ([e86698f](https://github.com/ppat/coder/commit/e86698f7d0ca740598b246fd07742f6c6c5a01f0))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.409.0 -> v4.409.1) ([#656](https://github.com/ppat/coder/issues/656)) ([2658059](https://github.com/ppat/coder/commit/265805980a0ed9e879940da18acb4cedb5c9751a))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.409.1 -> v4.411.0) ([#658](https://github.com/ppat/coder/issues/658)) ([8484231](https://github.com/ppat/coder/commit/84842319e41ecc5e43fc992d3df62520acdd48e5))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.411.0 -> v4.411.1) ([#661](https://github.com/ppat/coder/issues/661)) ([990a329](https://github.com/ppat/coder/commit/990a3297260e9295c442f97b73c0f13d42563b50))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.411.1 -> v4.414.0) ([#666](https://github.com/ppat/coder/issues/666)) ([16d61c9](https://github.com/ppat/coder/commit/16d61c9f590c054ff923b9c79665554aecae9398))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.414.0 -> v4.417.0) ([#674](https://github.com/ppat/coder/issues/674)) ([f106b6d](https://github.com/ppat/coder/commit/f106b6d0bce8b518d2a16136e5e929743b6130b0))
* **cli-tools:** update aquaproj/aqua (v2.53.9 -> v2.53.11) ([#649](https://github.com/ppat/coder/issues/649)) ([e32434b](https://github.com/ppat/coder/commit/e32434b03449b922c6a84852f3310d40f502e87d))
* **cli-tools:** update cli-tools ([#657](https://github.com/ppat/coder/issues/657)) ([e7b8db2](https://github.com/ppat/coder/commit/e7b8db2c8145423a49fbf5da5e6927b37bbcacfd))
* **cli-tools:** update cli-tools ([#667](https://github.com/ppat/coder/issues/667)) ([eb39fbb](https://github.com/ppat/coder/commit/eb39fbbc6acd99e55985c2b8c86f4549d1a49b73))
* **cli-tools:** update cli-tools ([#672](https://github.com/ppat/coder/issues/672)) ([e97174d](https://github.com/ppat/coder/commit/e97174d9c911caa5af71143eaed7d370711a6485))
* **cli-tools:** update jdx/mise (v2025.9.15 -> v2025.9.16) ([#671](https://github.com/ppat/coder/issues/671)) ([a6445b1](https://github.com/ppat/coder/commit/a6445b1ade4a32e16eff44556428c73b8366a4da))
* **cli-tools:** update jdx/mise (v2025.9.9 -> v2025.9.12) ([#663](https://github.com/ppat/coder/issues/663)) ([481a282](https://github.com/ppat/coder/commit/481a2821a1d94f007b166017702c5ae039c7561b))
* **dev-tools:** update hadolint/hadolint (non-major) ([#652](https://github.com/ppat/coder/issues/652)) ([7195b16](https://github.com/ppat/coder/commit/7195b16a9055087c353fb0c6a65012dab00c7db2))
* **dev-tools:** update hadolint/hadolint (non-major) ([#673](https://github.com/ppat/coder/issues/673)) ([7471ca4](https://github.com/ppat/coder/commit/7471ca462fa87fda14b95299ddb874b525737d35))
* **dev-tools:** update pre-commit/pre-commit-hooks (major) ([#653](https://github.com/ppat/coder/issues/653)) ([d386beb](https://github.com/ppat/coder/commit/d386beb66c13587f93f7e6e85caaa9580e6a5b5a))
* **dev-tools:** update tailscale/tailscale (v1.86.2 -> v1.88.1) ([#659](https://github.com/ppat/coder/issues/659)) ([4132474](https://github.com/ppat/coder/commit/4132474e7b7495fa5f70a92aa38104648170f49c))
* **dev-tools:** update tailscale/tailscale (v1.88.1 -> v1.88.3) ([#668](https://github.com/ppat/coder/issues/668)) ([36e71b0](https://github.com/ppat/coder/commit/36e71b01f22b1e81088df531c4c50398c7b0953b))
* **github-actions:** update digest tailscale/github-action (84a3f23 -> 6cae46e) ([#669](https://github.com/ppat/coder/issues/669)) ([8f2608d](https://github.com/ppat/coder/commit/8f2608d789af0a12611765cf54867d53badf97d6))
* **github-actions:** update ppat/github-workflows (v2.0.3 -> v2.1.1) ([#664](https://github.com/ppat/coder/issues/664)) ([cd7aec2](https://github.com/ppat/coder/commit/cd7aec2993215f4e30ee39b6314bb18251c2f7a6))
* **terraform-version:** update terraform (non-major) ([#651](https://github.com/ppat/coder/issues/651)) ([36d716c](https://github.com/ppat/coder/commit/36d716c2ac4a8ae8191943bed41a3cc239af24cc))
* **terraform-version:** update terraform (non-major) ([#670](https://github.com/ppat/coder/issues/670)) ([d6d25e0](https://github.com/ppat/coder/commit/d6d25e0ce9b903c9ba9b52451337d1f2ffde3448))
* update digest ubuntu (353675e -> 728785b) ([#675](https://github.com/ppat/coder/issues/675)) ([19915f2](https://github.com/ppat/coder/commit/19915f2c13266fbe5327bdf86bec5d69473fd681))
* update digest ubuntu (9cbed75 -> 353675e) ([#655](https://github.com/ppat/coder/issues/655)) ([9c2b1b7](https://github.com/ppat/coder/commit/9c2b1b7c873a5fad6e4dcfa0e552e72c6dfecb6f))
* update suzuki-shunsuke/renovate-config (3.3.0 -> 3.3.1) ([#660](https://github.com/ppat/coder/issues/660)) ([ff4097d](https://github.com/ppat/coder/commit/ff4097de8f28a07721f2d8351cb996fbf4aa9921))

## [2.16.0](https://github.com/ppat/coder/compare/v2.15.0...v2.16.0) (2025-09-08)

### ✨ Features

* schedule coder workspace on preferred nodes when possible ([#645](https://github.com/ppat/coder/issues/645)) ([a96a5ed](https://github.com/ppat/coder/commit/a96a5edd02a1affdeb30d8145de4160755660577))
* **terraform-provider:** update coder/coder (2.9.0 -> 2.10.0) ([#636](https://github.com/ppat/coder/issues/636)) ([cd0ac75](https://github.com/ppat/coder/commit/cd0ac75a7e4528ec6db79334201eec897b9970f3))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.404.0 -> v4.406.0) ([#641](https://github.com/ppat/coder/issues/641)) ([158c302](https://github.com/ppat/coder/commit/158c302d3fa5cd60e9eb9f93d3175f1368a8a4fb))
* **cli-tools:** update cli-tools ([#642](https://github.com/ppat/coder/issues/642)) ([82cd523](https://github.com/ppat/coder/commit/82cd523ae636fa582fcf4ad7398bf1ee4a440795))
* coder requires agent init script requires /tmp to be writable ([320a9c8](https://github.com/ppat/coder/commit/320a9c826bacc519ef2e049fa9f34c89368174df))
* ensure system wide path for all users includes brew path ([#646](https://github.com/ppat/coder/issues/646)) ([f64f39b](https://github.com/ppat/coder/commit/f64f39bffea5f06c69e54d027c91503a0ae2f928))
* fix coder user home directory permissions ([#634](https://github.com/ppat/coder/issues/634)) ([a9a3608](https://github.com/ppat/coder/commit/a9a3608ebec961c7660436047ae5f1c4226ee510))
* **terraform-provider:** update coder/coder (2.10.0 -> 2.10.1) ([#637](https://github.com/ppat/coder/issues/637)) ([dbb6b9a](https://github.com/ppat/coder/commit/dbb6b9a0c998e5a36765e7d31ce42e10b13edb9c))
* **terraform-version:** update terraform (non-major) ([#635](https://github.com/ppat/coder/issues/635)) ([93257f7](https://github.com/ppat/coder/commit/93257f7736fd6ae9f1021b4ce947ff64391c0ef9))
* **terraform-version:** update terraform (non-major) ([#639](https://github.com/ppat/coder/issues/639)) ([3e3df05](https://github.com/ppat/coder/commit/3e3df0514144e754614196a119d9528b0f3bbb66))
* update digest ubuntu (7c06e91 -> f3b7f1b) ([#640](https://github.com/ppat/coder/issues/640)) ([ae26866](https://github.com/ppat/coder/commit/ae26866ea5e04dbac1ed3585069de92eaa36a128))
* update digest ubuntu (f3b7f1b -> 9cbed75) ([#643](https://github.com/ppat/coder/issues/643)) ([6f7c225](https://github.com/ppat/coder/commit/6f7c22506d30b4143307fd4656a4c7578f628bfc))

## [2.15.0](https://github.com/ppat/coder/compare/v2.14.2...v2.15.0) (2025-08-24)

### ✨ Features

* **terraform-provider:** update hashicorp/kubernetes (2.37.1 -> 2.38.0) ([#626](https://github.com/ppat/coder/issues/626)) ([ed1829d](https://github.com/ppat/coder/commit/ed1829d8d75e92913ae5161de7ed52e7ec126dbd))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.399.0 -> v4.400.0) ([#625](https://github.com/ppat/coder/issues/625)) ([043c87d](https://github.com/ppat/coder/commit/043c87d335a0d7fd2166e07d03e6684d0ef45dbf))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.400.0 -> v4.402.0) ([#627](https://github.com/ppat/coder/issues/627)) ([12a2821](https://github.com/ppat/coder/commit/12a282192f9a3d7ea86c7c82ba8fa92ab3cd62bd))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.402.0 -> v4.403.0) ([#628](https://github.com/ppat/coder/issues/628)) ([6016850](https://github.com/ppat/coder/commit/6016850c1be469f81957bc6dd40418e6ce910352))
* **cli-tools:** update aqua registry: aquaproj/aqua-registry (v4.403.0 -> v4.404.0) ([#632](https://github.com/ppat/coder/issues/632)) ([fa71c5d](https://github.com/ppat/coder/commit/fa71c5d65168b94c377b3e1b1ac37a8e52b0ff50))
* **cli-tools:** update aquaproj/aqua (v2.53.8 -> v2.53.9) ([#623](https://github.com/ppat/coder/issues/623)) ([45b6d78](https://github.com/ppat/coder/commit/45b6d78fb601713fd122930e24dab8d0aa039dc3))
* **cli-tools:** update cli-tools ([#624](https://github.com/ppat/coder/issues/624)) ([2713409](https://github.com/ppat/coder/commit/2713409ed5cfe958f1a4f2d403ec1e42ccad2d96))
* **cli-tools:** update cli-tools ([#633](https://github.com/ppat/coder/issues/633)) ([3d0930b](https://github.com/ppat/coder/commit/3d0930b4c6ed857468770e3457e2469f4df26e4c))
* **cli-tools:** update jdx/mise (v2025.7.31 -> v2025.8.4) ([#619](https://github.com/ppat/coder/issues/619)) ([704592b](https://github.com/ppat/coder/commit/704592b8f29e3b91f36675d3e72e4aa4f8933cf4))
* **cli-tools:** update jdx/mise (v2025.8.8 -> v2025.8.11) ([#631](https://github.com/ppat/coder/issues/631)) ([841de5f](https://github.com/ppat/coder/commit/841de5fcafe9b4674bcc7fb4865055a7733eecae))
* update @semantic-release/github (11.0.3 -> 11.0.4) ([#618](https://github.com/ppat/coder/issues/618)) ([179ac22](https://github.com/ppat/coder/commit/179ac22b2ff6b052e428f493c6e367a7a760d436))
* update digest ubuntu (a08e551 -> 7c06e91) ([#620](https://github.com/ppat/coder/issues/620)) ([b2d9bb7](https://github.com/ppat/coder/commit/b2d9bb7b07c55dd13ac2032afb1c77bbea8bc234))
* update ppat/renovate-presets (v0.0.3 -> v0.0.4) ([#630](https://github.com/ppat/coder/issues/630)) ([c20d0a8](https://github.com/ppat/coder/commit/c20d0a88a7a172b4b20f1b002f0bc32b84a160dd))

### 🛠 Improvements

* fix misc formatting issues ([#617](https://github.com/ppat/coder/issues/617)) ([aeb8163](https://github.com/ppat/coder/commit/aeb81634a38754b9f3cdc7dda308b8c8dc6f3f43))

## [2.14.2](https://github.com/ppat/coder/compare/v2.14.1...v2.14.2) (2025-08-11)

### 🐛 Enhancements + Bug Fixes

* fix homebrew installation issues ([ececff8](https://github.com/ppat/coder/commit/ececff84d801cec75cb81738a0071fbfb0ab02dc))

## [2.14.1](https://github.com/ppat/coder/compare/v2.14.0...v2.14.1) (2025-08-11)

### 🐛 Enhancements + Bug Fixes

* fix first homebrew install errors ([85aa2d3](https://github.com/ppat/coder/commit/85aa2d3520450bed053e24aff24c9f23255903b0))

## [2.14.0](https://github.com/ppat/coder/compare/v2.13.0...v2.14.0) (2025-08-11)

### ✨ Features

* install homebrew within workspace on start up ([#614](https://github.com/ppat/coder/issues/614)) ([9dbef74](https://github.com/ppat/coder/commit/9dbef74978dfe1effefa127fad5ab16ad9d8cdb3))
* **terraform-provider:** update coder/coder (2.8.0 -> 2.9.0) ([#610](https://github.com/ppat/coder/issues/610)) ([9c51cf5](https://github.com/ppat/coder/commit/9c51cf5f12948706ae7283b68ec39ac1eac12665))

### 🐛 Enhancements + Bug Fixes

* **aqua-registry:** update aqua registry: aquaproj/aqua-registry (v4.396.0 -> v4.397.0) ([#609](https://github.com/ppat/coder/issues/609)) ([d397013](https://github.com/ppat/coder/commit/d3970135085e43a65fe06960166d40ee4bf5321d))
* **cli-tools:** update aquaproj/aqua (v2.53.6 -> v2.53.7) ([#604](https://github.com/ppat/coder/issues/604)) ([819179c](https://github.com/ppat/coder/commit/819179c0be4538b777958e554b9bcdd8b8b0fc61))
* **cli-tools:** update aquaproj/aqua (v2.53.7 -> v2.53.8) ([#607](https://github.com/ppat/coder/issues/607)) ([fb6c134](https://github.com/ppat/coder/commit/fb6c13492464cac1257bfc520371c21acf09220d))
* **cli-tools:** update cli-tools ([#600](https://github.com/ppat/coder/issues/600)) ([0fe6ac3](https://github.com/ppat/coder/commit/0fe6ac379a066e38bcb7a6ece0cb7b2e5c25a9d2))
* fix aqua checksums and prune ([#612](https://github.com/ppat/coder/issues/612)) ([03fef23](https://github.com/ppat/coder/commit/03fef233ba447eeea5491e59f1a00083f6117973))
* streamline + tune coder workspace image ([#613](https://github.com/ppat/coder/issues/613)) ([19f3c0c](https://github.com/ppat/coder/commit/19f3c0cd4e4e9f511d2d63a7a4aad16c68256c3c))
* **terraform-version:** update terraform-1.12.2 (1.12.1 -> 1.12.2) ([#608](https://github.com/ppat/coder/issues/608)) ([c69561a](https://github.com/ppat/coder/commit/c69561a4aadbf90e57d28caa7c70157473919cbe))
* update aqua registry: aquaproj/aqua-registry (v4.391.0 -> v4.396.0) ([#599](https://github.com/ppat/coder/issues/599)) ([bea171f](https://github.com/ppat/coder/commit/bea171f0273cd73dfe5495967c2ea1776d4f0574))
* update aqua registry: aquaproj/aqua-registry (v4.397.0 -> v4.399.0) ([#616](https://github.com/ppat/coder/issues/616)) ([acbbd1f](https://github.com/ppat/coder/commit/acbbd1fe39fa4d15ebf18e55d40247c74adb1b39))

## [2.13.0](https://github.com/ppat/coder/compare/v2.12.0...v2.13.0) (2025-07-30)

### ✨ Features

* update conventional-changelog-conventionalcommits (8.0.0 -> 9.0.0) ([#587](https://github.com/ppat/coder/issues/587)) ([cf95476](https://github.com/ppat/coder/commit/cf95476a22a649cc7f85a4d076a11138f5c03061))
* update conventional-changelog-conventionalcommits (9.0.0 -> 9.1.0) ([#590](https://github.com/ppat/coder/issues/590)) ([5969bb7](https://github.com/ppat/coder/commit/5969bb74804dcdf8b205f6ed99194e252775465c))

### 🐛 Enhancements + Bug Fixes

* **aqua-registry:** update aqua registry: aquaproj/aqua-registry (v4.373.0 -> v4.391.0) ([#584](https://github.com/ppat/coder/issues/584)) ([5dd9a91](https://github.com/ppat/coder/commit/5dd9a91c7274aef897931bd8cbeadf96740ffe9b))
* **cli-tools:** update aquaproj/aqua (v2.53.3 -> v2.53.4) ([#571](https://github.com/ppat/coder/issues/571)) ([eb4ad7d](https://github.com/ppat/coder/commit/eb4ad7dcc4aa15a8f428fe0a9c2f65ae28837690))
* **cli-tools:** update aquaproj/aqua (v2.53.4 -> v2.53.5) ([#573](https://github.com/ppat/coder/issues/573)) ([62be419](https://github.com/ppat/coder/commit/62be419045c24eb17eb8a40972b04ad4f208b95e))
* **cli-tools:** update aquaproj/aqua (v2.53.5 -> v2.53.6) ([#576](https://github.com/ppat/coder/issues/576)) ([cd97000](https://github.com/ppat/coder/commit/cd97000bcf309111799854fe8b9fd756b16c5d16))
* **cli-tools:** update cli-tools ([#594](https://github.com/ppat/coder/issues/594)) ([5fe8925](https://github.com/ppat/coder/commit/5fe89255601e2aeadf856f633e9335f68c6b74c1))
* **cli-tools:** update upx/upx (v5.0.1 -> v5.0.2) ([#574](https://github.com/ppat/coder/issues/574)) ([5ebe435](https://github.com/ppat/coder/commit/5ebe4355031cb2135bba7ee1ff8e8f5d255ee6c0))
* improve docker image build ([#596](https://github.com/ppat/coder/issues/596)) ([2ad9cd7](https://github.com/ppat/coder/commit/2ad9cd75c6f7664c70540a5880cb99764195617a))
* update digest ubuntu (440dcf6 -> c4570d2) ([#569](https://github.com/ppat/coder/issues/569)) ([a8c2e5b](https://github.com/ppat/coder/commit/a8c2e5b345dd94ae510eff1713777290c03ee7ae))
* update digest ubuntu (c4570d2 -> a08e551) ([#570](https://github.com/ppat/coder/issues/570)) ([c318a65](https://github.com/ppat/coder/commit/c318a651f517499a9911953bda41592701ba4c31))
* update ppat/renovate-presets (v0.0.2 -> v0.0.3) ([#581](https://github.com/ppat/coder/issues/581)) ([f4dcf29](https://github.com/ppat/coder/commit/f4dcf295cddc4dab644ac0079ccdc03cc5987821))
* update semantic-release (24.2.5 -> 24.2.7) ([#583](https://github.com/ppat/coder/issues/583)) ([872cdf4](https://github.com/ppat/coder/commit/872cdf435c9769e2173767401bde097219612ba5))

## [2.12.0](https://github.com/ppat/coder/compare/v2.11.1...v2.12.0) (2025-07-06)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.51.2 -> v2.53.3) ([#554](https://github.com/ppat/coder/issues/554)) ([7601376](https://github.com/ppat/coder/commit/7601376fa5bf520c4a80d669a0d4798556544eff))
* **cli-tools:** update upx/upx (v4.2.4 -> v5.0.1) ([#555](https://github.com/ppat/coder/issues/555)) ([7574b55](https://github.com/ppat/coder/commit/7574b552b735e5ef156e9c64d6a3b5f1c6d08ef0))
* **terraform-provider:** update coder/coder (2.4.2 -> 2.5.2) ([#522](https://github.com/ppat/coder/issues/522)) ([5b8071a](https://github.com/ppat/coder/commit/5b8071a7f95c2250c0577f0ed3f32ca630d282e0))
* **terraform-provider:** update coder/coder (2.5.3 -> 2.7.0) ([#542](https://github.com/ppat/coder/issues/542)) ([ddf8b1b](https://github.com/ppat/coder/commit/ddf8b1b64d88d66cecac9159396a0369d5b1907d))
* **terraform-provider:** update coder/coder (2.7.0 -> 2.8.0) ([#559](https://github.com/ppat/coder/issues/559)) ([8b935b1](https://github.com/ppat/coder/commit/8b935b1853ce6192eea0ab5790c6bdaa1ad3a361))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aquaproj/aqua-installer (v4.0.0 -> v4.0.2) ([#552](https://github.com/ppat/coder/issues/552)) ([e616c83](https://github.com/ppat/coder/commit/e616c834ac8ad095df2126e9154e3fd0f1c900bd))
* **terraform-provider:** update coder/coder (2.5.2 -> 2.5.3) ([#533](https://github.com/ppat/coder/issues/533)) ([19028b5](https://github.com/ppat/coder/commit/19028b52f88a3f85da20b5d1b6627d7f43e73162))
* update digest ubuntu (6015f66 -> b59d215) ([#534](https://github.com/ppat/coder/issues/534)) ([05e99b8](https://github.com/ppat/coder/commit/05e99b8ae715432f18b929642f830f88d55ed71c))
* update digest ubuntu (b59d215 -> 440dcf6) ([#550](https://github.com/ppat/coder/issues/550)) ([9c94b83](https://github.com/ppat/coder/commit/9c94b832981645fb13afb9e6de593cb5cf0101e4))

## [2.11.1](https://github.com/ppat/coder/compare/v2.11.0...v2.11.1) (2025-06-01)

### 🐛 Enhancements + Bug Fixes

* do not mount workspace secrets and set defaults for system packages parameter ([#532](https://github.com/ppat/coder/issues/532)) ([a650020](https://github.com/ppat/coder/commit/a65002024caddcee0f31eb6125b651d47bc1fbc2))

## [2.11.0](https://github.com/ppat/coder/compare/v2.10.2...v2.11.0) (2025-06-01)

### ✨ Features

* **terraform-version:** update terraform-1.12.1 (1.11.1 -> 1.12.1) ([#527](https://github.com/ppat/coder/issues/527)) ([438bbe6](https://github.com/ppat/coder/commit/438bbe6edbdeb09aeee706b8af8ad9e812c4a8e0))

### 🐛 Enhancements + Bug Fixes

* relocate mounted secrets ([#531](https://github.com/ppat/coder/issues/531)) ([759b7d9](https://github.com/ppat/coder/commit/759b7d9ba456316cd4f577b1025f85a083447709))

## [2.10.2](https://github.com/ppat/coder/compare/v2.10.1...v2.10.2) (2025-05-29)

### 🐛 Enhancements + Bug Fixes

* use aqua to install necessary binaries in coder image ([#523](https://github.com/ppat/coder/issues/523)) ([3f4828a](https://github.com/ppat/coder/commit/3f4828a972d0b0ee83561523ec0d0dc812efe000))

## [2.10.1](https://github.com/ppat/coder/compare/v2.10.0...v2.10.1) (2025-05-26)

### 🐛 Enhancements + Bug Fixes

* remove coder agent start up script as fetching dotfiles is now done by chezmoi ([#521](https://github.com/ppat/coder/issues/521)) ([d4b21eb](https://github.com/ppat/coder/commit/d4b21eba1bc3ab3ecd023b328890a85f0b0cb624))

## [2.10.0](https://github.com/ppat/coder/compare/v2.9.0...v2.10.0) (2025-05-26)

### ✨ Features

* add chezmoi to coder image ([#519](https://github.com/ppat/coder/issues/519)) ([f26ad96](https://github.com/ppat/coder/commit/f26ad96cfe42e906e6e41be968842bc4455f8ca5))
* add system package - tree ([#520](https://github.com/ppat/coder/issues/520)) ([4ba7df3](https://github.com/ppat/coder/commit/4ba7df3c95363257a5a8e58da3fe53c22562ad8c))

## [2.9.0](https://github.com/ppat/coder/compare/v2.8.1...v2.9.0) (2025-05-26)

### ✨ Features

* mount a subpath of home volume to coder home directory ([#518](https://github.com/ppat/coder/issues/518)) ([33ae588](https://github.com/ppat/coder/commit/33ae58859a59d520745ab1bc9405235dd3144022))

## [2.8.1](https://github.com/ppat/coder/compare/v2.8.0...v2.8.1) (2025-05-25)

### 🐛 Enhancements + Bug Fixes

* **terraform-provider:** update coder/coder (2.4.1 -> 2.4.2) ([#514](https://github.com/ppat/coder/issues/514)) ([4933170](https://github.com/ppat/coder/commit/49331701ca27076820cdb39472dd0c530c30864a))
* **terraform-provider:** update hashicorp/kubernetes (2.37.0 -> 2.37.1) ([#515](https://github.com/ppat/coder/issues/515)) ([8397dcf](https://github.com/ppat/coder/commit/8397dcf771908d1fd8ec5967c29f012e27570224))

## [2.8.0](https://github.com/ppat/coder/compare/v2.7.0...v2.8.0) (2025-05-25)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.44.1 -> v2.45.0) ([#474](https://github.com/ppat/coder/issues/474)) ([9a533ba](https://github.com/ppat/coder/commit/9a533ba8a7230610fe1a9a3b8b390fca2c281607))
* **cli-tools:** update aquaproj/aqua (v2.45.0 -> v2.51.1) ([#484](https://github.com/ppat/coder/issues/484)) ([e91091f](https://github.com/ppat/coder/commit/e91091fc0f7a59d2b9fd0454773fa759eb7c8998))
* **cli-tools:** update jdx/mise (v2025.2.8 -> v2025.5.3) ([#483](https://github.com/ppat/coder/issues/483)) ([0a22e5d](https://github.com/ppat/coder/commit/0a22e5d8a5eee8d6cda36fdbd2c5382d0d75a4ec))
* **cli-tools:** update starship/starship (v1.22.1 -> v1.23.0) ([#503](https://github.com/ppat/coder/issues/503)) ([8d3ca4d](https://github.com/ppat/coder/commit/8d3ca4d32ac147395972c8e4cadee1e45b5a4e56))
* **terraform-provider:** update coder/coder (2.1.3 -> 2.4.1) ([#504](https://github.com/ppat/coder/issues/504)) ([beb86b1](https://github.com/ppat/coder/commit/beb86b112a708a64e361214eae06fb83201b4bca))
* **terraform-provider:** update hashicorp/kubernetes (2.35.1 -> 2.37.0) ([#511](https://github.com/ppat/coder/issues/511)) ([4de2de3](https://github.com/ppat/coder/commit/4de2de3e3bdc8215555484458bdd75bf96a17533))
* **terraform-version:** update terraform-1.11.0 (1.10.5 -> 1.11.0) ([#472](https://github.com/ppat/coder/issues/472)) ([39d0a84](https://github.com/ppat/coder/commit/39d0a84b2c6d1ce2090b86dd4339b3786d195355))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aquaproj/aqua (v2.51.1 -> v2.51.2) ([#512](https://github.com/ppat/coder/issues/512)) ([e94d545](https://github.com/ppat/coder/commit/e94d5451bcc50b3a0cedaf6f8333001f0ad4a939))
* **cli-tools:** update jdx/mise (v2025.2.6 -> v2025.2.8) ([#470](https://github.com/ppat/coder/issues/470)) ([fee9293](https://github.com/ppat/coder/commit/fee9293fa9e9838f86bf8859de5e55745c1acbe1))
* **terraform-version:** update terraform-1.11.1 (1.11.0 -> 1.11.1) ([#473](https://github.com/ppat/coder/issues/473)) ([8716689](https://github.com/ppat/coder/commit/871668943945260384dd30e236d772562c325c7a))
* update digest ubuntu (7229784 -> 6015f66) ([#493](https://github.com/ppat/coder/issues/493)) ([d8dfe8c](https://github.com/ppat/coder/commit/d8dfe8c430b1aae66788d5ac20aa7881360d8960))

## [2.7.0](https://github.com/ppat/coder/compare/v2.6.0...v2.7.0) (2025-02-28)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.42.2 -> v2.43.0) ([#445](https://github.com/ppat/coder/issues/445)) ([e4b1564](https://github.com/ppat/coder/commit/e4b156475be7c8f1e31d0a6156a1d19a7b0e8dc4))
* **cli-tools:** update aquaproj/aqua (v2.43.3 -> v2.44.0) ([#462](https://github.com/ppat/coder/issues/462)) ([dbeadd4](https://github.com/ppat/coder/commit/dbeadd43fa96268d50e94d249bd43d2d8f1fdbcf))
* **cli-tools:** update jdx/mise (v2025.1.17 -> v2025.2.0) ([#456](https://github.com/ppat/coder/issues/456)) ([f27f8cb](https://github.com/ppat/coder/commit/f27f8cb208275e71325a3a525c5d7b4e4e40214c))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update aquaproj/aqua (v2.43.0 -> v2.43.1) ([#447](https://github.com/ppat/coder/issues/447)) ([1e0acbc](https://github.com/ppat/coder/commit/1e0acbc4709b8edb091e17e52023e922020784fe))
* **cli-tools:** update aquaproj/aqua (v2.43.1 -> v2.43.2) ([#448](https://github.com/ppat/coder/issues/448)) ([39f4b1c](https://github.com/ppat/coder/commit/39f4b1cf9de4cde801d98f51666adb98848ad69d))
* **cli-tools:** update aquaproj/aqua (v2.43.2 -> v2.43.3) ([#458](https://github.com/ppat/coder/issues/458)) ([cbae327](https://github.com/ppat/coder/commit/cbae32760765fb7d17f4c998289e5bfbe99152b3))
* **cli-tools:** update aquaproj/aqua (v2.44.0 -> v2.44.1) ([#464](https://github.com/ppat/coder/issues/464)) ([33ea096](https://github.com/ppat/coder/commit/33ea09642cfb94daad896deaae7ebc817ae2e34a))
* **cli-tools:** update jdx/mise (v2025.1.13 -> v2025.1.14) ([#432](https://github.com/ppat/coder/issues/432)) ([1142d2e](https://github.com/ppat/coder/commit/1142d2e941fff0cad47bf8905ff389db7da3a8e0))
* **cli-tools:** update jdx/mise (v2025.1.14 -> v2025.1.15) ([#433](https://github.com/ppat/coder/issues/433)) ([6ff4c80](https://github.com/ppat/coder/commit/6ff4c809ea36262a20c15a54649bdcaf25def1ad))
* **cli-tools:** update jdx/mise (v2025.1.15 -> v2025.1.16) ([#443](https://github.com/ppat/coder/issues/443)) ([0cb6fb6](https://github.com/ppat/coder/commit/0cb6fb619086672b29fdf9ceb6896db8f0f2d5ac))
* **cli-tools:** update jdx/mise (v2025.1.16 -> v2025.1.17) ([#444](https://github.com/ppat/coder/issues/444)) ([3021e94](https://github.com/ppat/coder/commit/3021e942d5730551b30d8d192be931deae37465c))
* **cli-tools:** update jdx/mise (v2025.1.9 -> v2025.1.13) ([#431](https://github.com/ppat/coder/issues/431)) ([70c95f7](https://github.com/ppat/coder/commit/70c95f78dee525677f9f702c5046625fa7e5491a))
* **cli-tools:** update jdx/mise (v2025.2.0 -> v2025.2.3) ([#457](https://github.com/ppat/coder/issues/457)) ([a55e460](https://github.com/ppat/coder/commit/a55e460bd7c01c7ea92bb4c5b82e93f571460491))
* **cli-tools:** update jdx/mise (v2025.2.3 -> v2025.2.4) ([#459](https://github.com/ppat/coder/issues/459)) ([d0fd675](https://github.com/ppat/coder/commit/d0fd6757bdaf6e080842d05d7ece248a775dbc41))
* **cli-tools:** update jdx/mise (v2025.2.4 -> v2025.2.5) ([#460](https://github.com/ppat/coder/issues/460)) ([abe5d6d](https://github.com/ppat/coder/commit/abe5d6d37e51fbaffa17950b6cfe42a6d5f9d0c5))
* **cli-tools:** update jdx/mise (v2025.2.5 -> v2025.2.6) ([#461](https://github.com/ppat/coder/issues/461)) ([44d2b49](https://github.com/ppat/coder/commit/44d2b49568005151b6f83c0b4d3358afa5a7f2e6))
* **terraform-provider:** update coder/coder (2.1.0 -> 2.1.2) ([#421](https://github.com/ppat/coder/issues/421)) ([ad6b721](https://github.com/ppat/coder/commit/ad6b7211a3f3a915792649adf35449bcd11004b8))
* **terraform-provider:** update coder/coder (2.1.2 -> 2.1.3) ([#446](https://github.com/ppat/coder/issues/446)) ([3b61a30](https://github.com/ppat/coder/commit/3b61a3017b225c80d808eade892274854c1b7c1d))
* **terraform-version:** update terraform-1.10.5 (1.10.4 -> 1.10.5) ([#430](https://github.com/ppat/coder/issues/430)) ([067f42f](https://github.com/ppat/coder/commit/067f42f4b608c8c3bde2217edd9f66825d72e65c))
* update digest ubuntu (80dd3c3 -> 7229784) ([#442](https://github.com/ppat/coder/issues/442)) ([1c17aec](https://github.com/ppat/coder/commit/1c17aeccd7427b7afd029e5d51edcc194752f394))

## [2.6.0](https://github.com/ppat/coder/compare/v2.5.1...v2.6.0) (2025-01-23)

### ✨ Features

* coder deployment's system-init container can install additional user specified system packages ([#426](https://github.com/ppat/coder/issues/426)) ([a7182b6](https://github.com/ppat/coder/commit/a7182b64d58d7b544aa3902be6d64e5fb73493f0))

### 🐛 Enhancements + Bug Fixes

* drop unnecessary packages from workspace image ([#427](https://github.com/ppat/coder/issues/427)) ([3ee63c1](https://github.com/ppat/coder/commit/3ee63c1cf662b6bd8b3b975eab15d4ab83bf39c7))
* re-enable building arm64 workspace images ([#428](https://github.com/ppat/coder/issues/428)) ([82512fd](https://github.com/ppat/coder/commit/82512fd4a70961b03a7f0e5f2744c8658958dd8a))
* set default system packages to empty list ([#429](https://github.com/ppat/coder/issues/429)) ([a5fb5c4](https://github.com/ppat/coder/commit/a5fb5c4968825af7bfef68f8659a6b5b505d58a4))

## [2.5.1](https://github.com/ppat/coder/compare/v2.5.0...v2.5.1) (2025-01-23)

### 🐛 Enhancements + Bug Fixes

* set fsGroupChangePolicy to OnRootMismatch to speed up workspace start up ([#425](https://github.com/ppat/coder/issues/425)) ([2c5a111](https://github.com/ppat/coder/commit/2c5a11111e306e219c2670b58ef27bda3f606a2e))

## [2.5.0](https://github.com/ppat/coder/compare/v2.4.1...v2.5.0) (2025-01-22)

### ✨ Features

* add an init-container to workspace pod to initialize apt-cache ([#424](https://github.com/ppat/coder/issues/424)) ([d3605dc](https://github.com/ppat/coder/commit/d3605dcf920f7345662d815aba1cada33ed94c22))

### 🐛 Enhancements + Bug Fixes

* add more apt packages to workspace image ([#423](https://github.com/ppat/coder/issues/423)) ([e379526](https://github.com/ppat/coder/commit/e379526f24388b6524e9e24fd27ec63fa88f8dfa))

## [2.4.1](https://github.com/ppat/coder/compare/v2.4.0...v2.4.1) (2025-01-22)

### 🐛 Enhancements + Bug Fixes

* streamline the workspace image by dropping unnecessarily large packages (incl. of their transitive dependencies) ([#422](https://github.com/ppat/coder/issues/422)) ([37cf0b8](https://github.com/ppat/coder/commit/37cf0b83605969b23704f3051b17370b4e83dcf6))

## [2.4.0](https://github.com/ppat/coder/compare/v2.3.0...v2.4.0) (2025-01-22)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.41.0 -> v2.42.2) ([#407](https://github.com/ppat/coder/issues/407)) ([ff9e595](https://github.com/ppat/coder/commit/ff9e595135f01f2d742ec21edf5afb058468d980))
* **cli-tools:** update starship/starship (v1.21.1 -> v1.22.1) ([#419](https://github.com/ppat/coder/issues/419)) ([e5fed54](https://github.com/ppat/coder/commit/e5fed543594881051ef3b9ef21780544ef2517ba))
* **terraform-provider:** update coder/coder (2.0.2 -> 2.1.0) ([#373](https://github.com/ppat/coder/issues/373)) ([f0faa83](https://github.com/ppat/coder/commit/f0faa833349cf97d0466c94d8fc281045aff9b8a))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update jdx/mise (v2025.1.2 -> v2025.1.3) ([#406](https://github.com/ppat/coder/issues/406)) ([8927559](https://github.com/ppat/coder/commit/8927559058803aaadd69032239526dfd865cad64))
* **cli-tools:** update jdx/mise (v2025.1.3 -> v2025.1.4) ([#410](https://github.com/ppat/coder/issues/410)) ([83f8722](https://github.com/ppat/coder/commit/83f8722394159786fe259116bfa896fb2abb22ee))
* **cli-tools:** update jdx/mise (v2025.1.4 -> v2025.1.5) ([#411](https://github.com/ppat/coder/issues/411)) ([ffb59dc](https://github.com/ppat/coder/commit/ffb59dc459e63196c2b1a970c2c2d9f38a9eb78e))
* **cli-tools:** update jdx/mise (v2025.1.5 -> v2025.1.7) ([#417](https://github.com/ppat/coder/issues/417)) ([d9fe381](https://github.com/ppat/coder/commit/d9fe3810d2b7e1b65124e70b35ce94c6fe1e4daa))
* **cli-tools:** update jdx/mise (v2025.1.7 -> v2025.1.9) ([#418](https://github.com/ppat/coder/issues/418)) ([7cb9206](https://github.com/ppat/coder/commit/7cb9206660895287d7974e268473aceb2f41b907))
* **github-actions:** switch coder image build workflow to be from github-workflows repo ([#420](https://github.com/ppat/coder/issues/420)) ([474ddf3](https://github.com/ppat/coder/commit/474ddf3dbc75e0ab925fd3370ae5a82132fb05b4))

## [2.3.0](https://github.com/ppat/coder/compare/v2.2.0...v2.3.0) (2025-01-10)

### ✨ Features

* **terraform-version:** update terraform-1.10.3 (1.9.8 -> 1.10.3) ([#396](https://github.com/ppat/coder/issues/396)) ([0b37773](https://github.com/ppat/coder/commit/0b37773d837af03546f4caf740a3ba2884e764b3))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update jdx/mise (v2025.1.0 -> v2025.1.1) ([#398](https://github.com/ppat/coder/issues/398)) ([bad47a8](https://github.com/ppat/coder/commit/bad47a8e1590a4ce2c7a044eb84f66f1319b8e85))
* **cli-tools:** update jdx/mise (v2025.1.1 -> v2025.1.2) ([#401](https://github.com/ppat/coder/issues/401)) ([49eafb7](https://github.com/ppat/coder/commit/49eafb7e4e43211543f356f8ad30f572f912cdb1))
* drop unused packages from workspace image ([#402](https://github.com/ppat/coder/issues/402)) ([ab22004](https://github.com/ppat/coder/commit/ab2200409d32af288ce237e2c26a374d47420687))
* **terraform-version:** update terraform (1.10.3 -> 1.10.4) ([#400](https://github.com/ppat/coder/issues/400)) ([2082570](https://github.com/ppat/coder/commit/20825700ee599be201fce241b7fe4c69dfeae52a))
* update registry.coder.com/modules/coder-login/coder (v1.0.26 -> v1.0.27) ([#399](https://github.com/ppat/coder/issues/399)) ([0441193](https://github.com/ppat/coder/commit/0441193e1ec27ecdea13edf829bbeeca2c794580))

### 🛠 Improvements

* fix formatting ([4e291f1](https://github.com/ppat/coder/commit/4e291f11f7a39bfa365d44c2c7c3a895f7e9c19f))

## [2.2.0](https://github.com/ppat/coder/compare/v2.1.2...v2.2.0) (2025-01-04)

### ✨ Features

* **cli-tools:** update aquaproj/aqua (v2.40.0 -> v2.41.0) ([#389](https://github.com/ppat/coder/issues/389)) ([1a2561e](https://github.com/ppat/coder/commit/1a2561e62af2fc56dc67a1981b0adb86fd916155))
* **cli-tools:** update jdx/mise (v2024.12.24 -> v2025.1.0) ([#390](https://github.com/ppat/coder/issues/390)) ([1b596f8](https://github.com/ppat/coder/commit/1b596f8f611eda28435403cf9e5c0b21b1946343))

### 🐛 Enhancements + Bug Fixes

* clean up coder agent startup script ([#391](https://github.com/ppat/coder/issues/391)) ([d7328b3](https://github.com/ppat/coder/commit/d7328b30bdb4f461151e877359f076c4380b7858))
* **cli-tools:** update jdx/mise (v2024.12.21 -> v2024.12.22) ([#381](https://github.com/ppat/coder/issues/381)) ([8a28915](https://github.com/ppat/coder/commit/8a28915e50e5675186a4e7edda6c940864981931))
* **cli-tools:** update jdx/mise (v2024.12.22 -> v2024.12.24) ([#386](https://github.com/ppat/coder/issues/386)) ([afdd4a1](https://github.com/ppat/coder/commit/afdd4a1d9762feb8dd17cdabc9b2e13de7b4ca62))

## [2.1.2](https://github.com/ppat/coder/compare/v2.1.1...v2.1.2) (2024-12-28)

### 🐛 Enhancements + Bug Fixes

* fix ownership for mise-en-place cli tool ([#380](https://github.com/ppat/coder/issues/380)) ([bae0533](https://github.com/ppat/coder/commit/bae053313772b4fe0f70697cc960381f2bb59e3e))

## [2.1.1](https://github.com/ppat/coder/compare/v2.1.0...v2.1.1) (2024-12-28)

### 🐛 Enhancements + Bug Fixes

* drop fnm and tfenv from image as part of switch to mise-en-place ([#379](https://github.com/ppat/coder/issues/379)) ([511e73c](https://github.com/ppat/coder/commit/511e73c024b9f0e3d4a7d777fd6961bf9e04c850))
* only retain cli-tools needed for baseline workspace (upx, starship, aqua, mise-en-place) ([#378](https://github.com/ppat/coder/issues/378)) ([89b6457](https://github.com/ppat/coder/commit/89b64572dcb4495d1f7aa5a07f7df74f4ba8176b))
* remove __pycache__ directories from docker image ([#377](https://github.com/ppat/coder/issues/377)) ([ec3296b](https://github.com/ppat/coder/commit/ec3296bb53adf89f2cc7fe5f898cbab2c9216e2c))

## [2.1.0](https://github.com/ppat/coder/compare/v2.0.3...v2.1.0) (2024-12-28)

### ✨ Features

* **cli-tools:** switch to using aqua for managing most CLI tools instead of baking them into image ([#376](https://github.com/ppat/coder/issues/376)) ([8c119c3](https://github.com/ppat/coder/commit/8c119c3da7bce07d356b4178369e77b24e6efebf))

## [2.0.3](https://github.com/ppat/coder/compare/v2.0.2...v2.0.3) (2024-12-26)

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update helm/helm (v3.16.3 -> v3.16.4) ([#369](https://github.com/ppat/coder/issues/369)) ([e9d24be](https://github.com/ppat/coder/commit/e9d24be9d4287cd07d219025ef4be7433dbad6f3))
* drop unused packages from image ([#372](https://github.com/ppat/coder/issues/372)) ([9890e5f](https://github.com/ppat/coder/commit/9890e5fd38e9a648e9af5d30032d88fcf756cee6))
* **terraform-provider:** update hashicorp/kubernetes (2.35.0 -> 2.35.1) ([#371](https://github.com/ppat/coder/issues/371)) ([46e4668](https://github.com/ppat/coder/commit/46e4668c7d2b2ccb4a3a324e9a991cf20e03751e))
* update registry.coder.com/modules/coder-login/coder (v1.0.25 -> v1.0.26) ([#370](https://github.com/ppat/coder/issues/370)) ([43a01bf](https://github.com/ppat/coder/commit/43a01bfc89d2ce83d5b7ec514d27e85061f5463f))

## [2.0.2](https://github.com/ppat/coder/compare/v2.0.1...v2.0.2) (2024-12-16)

### 🐛 Enhancements + Bug Fixes

* secret should be readable by fs_group id ([#365](https://github.com/ppat/coder/issues/365)) ([70edc4a](https://github.com/ppat/coder/commit/70edc4ab08fb414a285250904a3e9a6f72c28d71))
* streamline image by moving additionals installs to dotfiles scripts ([#366](https://github.com/ppat/coder/issues/366)) ([5d12648](https://github.com/ppat/coder/commit/5d12648fb304dc509c6dd2c660bac337e3b1aac1))

## [2.0.1](https://github.com/ppat/coder/compare/v2.0.0...v2.0.1) (2024-12-16)

### 🐛 Enhancements + Bug Fixes

* update registry.coder.com/modules/coder-login/coder (v1.0.15 -> v1.0.25) ([#362](https://github.com/ppat/coder/issues/362)) ([f8c64e4](https://github.com/ppat/coder/commit/f8c64e47aca19a507788538afa25170fc0f9781c))
* update script-agent-startup.sh ([#364](https://github.com/ppat/coder/issues/364)) ([461de2b](https://github.com/ppat/coder/commit/461de2b74988a57e1e78473709ce4a0f49fd4a01))

## [2.0.0](https://github.com/ppat/coder/compare/v1.15.0...v2.0.0) (2024-12-14)

### ⚠ BREAKING CHANGES

* switch from docker based coder templates to kubernetes based coder template (#361)

### ✨ Features

* switch from docker based coder templates to kubernetes based coder template ([#361](https://github.com/ppat/coder/issues/361)) ([5c4c3a3](https://github.com/ppat/coder/commit/5c4c3a346184841edfb7a93fd4b4b96fc3ab7964))

## [1.15.0](https://github.com/ppat/coder/compare/v1.14.0...v1.15.0) (2024-12-14)

### ✨ Features

* create coder user within image ([#360](https://github.com/ppat/coder/issues/360)) ([b746075](https://github.com/ppat/coder/commit/b7460755a12de4f21c3716d5d6bb333c70ad9598))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update kubernetes/kubernetes (v1.31.3 -> v1.31.4) ([#354](https://github.com/ppat/coder/issues/354)) ([517c6a7](https://github.com/ppat/coder/commit/517c6a7a00e60cadbe9e166fdd9e7e4c59a83173))
* fix dotfiles fetch ([f5c36e3](https://github.com/ppat/coder/commit/f5c36e30cb1fcf9ec1a335a3f6ecd63dcc75291b))

## [1.14.0](https://github.com/ppat/coder/compare/v1.13.0...v1.14.0) (2024-12-11)

### ✨ Features

* **cli-tools:** update cli/cli (v2.62.0 -> v2.63.0) ([#338](https://github.com/ppat/coder/issues/338)) ([5de42fc](https://github.com/ppat/coder/commit/5de42fccd309262e8a27f665c22114a548db51b4))
* **galaxy-collection:** update community.general (10.0.1 -> 10.1.0) ([#334](https://github.com/ppat/coder/issues/334)) ([57e2a53](https://github.com/ppat/coder/commit/57e2a530ff20b05186dab9e1a19e1601e8fb35ca))
* **npm-tools:** update renovate (39.31.3 -> 39.33.0) ([#329](https://github.com/ppat/coder/issues/329)) ([a1e7601](https://github.com/ppat/coder/commit/a1e7601f7679166b555c90352f1811ff1e7b10c5))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update mikefarah/yq (v4.44.5 -> v4.44.6) ([#342](https://github.com/ppat/coder/issues/342)) ([edf79f7](https://github.com/ppat/coder/commit/edf79f7cb2015e699f59556251d4282bb73de6ff))
* **cli-tools:** update nektos/act (v0.2.69 -> v0.2.70) ([#332](https://github.com/ppat/coder/issues/332)) ([a84975d](https://github.com/ppat/coder/commit/a84975d2dfb397e9b3b95a073585932592938fe9))
* **cli-tools:** update starship/starship (v1.21.0 -> v1.21.1) ([#351](https://github.com/ppat/coder/issues/351)) ([92faec5](https://github.com/ppat/coder/commit/92faec5a3955970a93aafcf0dc38fa4bc1ca5a20))
* fix agent startup script ([#352](https://github.com/ppat/coder/issues/352)) ([9e3d280](https://github.com/ppat/coder/commit/9e3d280bd82ca2619e7c4df25b458521db6195fa))
* **lang-sdk:** update golang (1.23.3 -> 1.23.4) ([#345](https://github.com/ppat/coder/issues/345)) ([ab37445](https://github.com/ppat/coder/commit/ab37445108d878b4066c28a1851a3c1d781f5bac))
* move init-scripts from coder image to dotfiles ([#350](https://github.com/ppat/coder/issues/350)) ([2256e79](https://github.com/ppat/coder/commit/2256e799eea8f457d51d29ae1eda53f30f432f21))
* **npm-tools:** update renovate (39.33.0 -> 39.33.1) ([#343](https://github.com/ppat/coder/issues/343)) ([610a3d1](https://github.com/ppat/coder/commit/610a3d182b96cac127f567bf9b93f7fc0e24eae8))
* **pypi-tools:** update ansible-core (2.18.0 -> 2.18.1) ([#346](https://github.com/ppat/coder/issues/346)) ([34a0cce](https://github.com/ppat/coder/commit/34a0cceb73e39838fddeee4692e471e18bb16486))
* update digest ubuntu (278628f -> 80dd3c3) ([#336](https://github.com/ppat/coder/issues/336)) ([f09d457](https://github.com/ppat/coder/commit/f09d457418e9c69133630b59fe75b72462775d9e))

### 🛠 Improvements

* fix test ([#353](https://github.com/ppat/coder/issues/353)) ([afabed2](https://github.com/ppat/coder/commit/afabed2a0f1a9c5c8a72094c1522671193f8c997))

## [1.13.0](https://github.com/ppat/coder/compare/v1.12.1...v1.13.0) (2024-11-27)

### ✨ Features

* **lang-sdk:** update node (v20.18.1 -> v22.11.0) ([#325](https://github.com/ppat/coder/issues/325)) ([513d803](https://github.com/ppat/coder/commit/513d8031b57a5c06857471e317724240323e422d))
* **pypi-tools:** update pip_requirements ([#330](https://github.com/ppat/coder/issues/330)) ([06cece0](https://github.com/ppat/coder/commit/06cece034c2e1600a703f7c9a171d47812a98441))

### 🐛 Enhancements + Bug Fixes

* fix typos in init scripts ([#327](https://github.com/ppat/coder/issues/327)) ([4f8eb5e](https://github.com/ppat/coder/commit/4f8eb5eb03c4372b40f69b9817f08ed3ced667d8))

## [1.12.1](https://github.com/ppat/coder/compare/v1.12.0...v1.12.1) (2024-11-26)

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** move installation of various packages from image to init scripts ([#323](https://github.com/ppat/coder/issues/323)) ([ee12fb7](https://github.com/ppat/coder/commit/ee12fb7bc3a5a11329e1fd9d84e01038f095a0ef))

## [1.12.0](https://github.com/ppat/coder/compare/v1.11.0...v1.12.0) (2024-11-26)

### ✨ Features

* **cli-tools:** update cli/cli (v2.59.0 -> v2.60.1) ([#273](https://github.com/ppat/coder/issues/273)) ([ac7f0c6](https://github.com/ppat/coder/commit/ac7f0c6e9e2f5db9f3ef2e6458422d8ff6777711))
* **cli-tools:** update cli/cli (v2.60.1 -> v2.61.0) ([#293](https://github.com/ppat/coder/issues/293)) ([6da892a](https://github.com/ppat/coder/commit/6da892a0a6f655227b0e2c55eaf1870b9b4040cf))
* **cli-tools:** update cli/cli (v2.61.0 -> v2.62.0) ([#307](https://github.com/ppat/coder/issues/307)) ([2b74e7b](https://github.com/ppat/coder/commit/2b74e7bbc7d9cef5b6bff3bd0cea43433e620d0a))
* **cli-tools:** update kubernetes-sigs/kind (v0.24.0 -> v0.25.0) ([#285](https://github.com/ppat/coder/issues/285)) ([a82b08a](https://github.com/ppat/coder/commit/a82b08a411bbc7c45d51e99b36a0216b3baa9148))
* **cli-tools:** update qarmin/czkawka (7.0.0 -> 8.0.0) ([#282](https://github.com/ppat/coder/issues/282)) ([8bfb791](https://github.com/ppat/coder/commit/8bfb7916fa0bf66be02badea8d7c2d1b98a71ca6))
* **cli-tools:** update schniz/fnm (v1.37.2 -> v1.38.0) ([#308](https://github.com/ppat/coder/issues/308)) ([4b97081](https://github.com/ppat/coder/commit/4b97081fe11a06c64a49512db5b8334e6d483f2a))
* **cli-tools:** update terraform-linters/tflint (v0.53.0 -> v0.54.0) ([#300](https://github.com/ppat/coder/issues/300)) ([a6cd082](https://github.com/ppat/coder/commit/a6cd082fa8a1c3f170f68231f9dd663a591fa706))
* **cli-tools:** update wilfred/difftastic (0.60.0 -> 0.61.0) ([#272](https://github.com/ppat/coder/issues/272)) ([3655fd9](https://github.com/ppat/coder/commit/3655fd923623052e367e9f45dc68d49f5ec3f60c))
* **galaxy-collection:** update community.docker (4.0.1 -> 4.1.0) ([#313](https://github.com/ppat/coder/issues/313)) ([ce331fc](https://github.com/ppat/coder/commit/ce331fc734efa134c417dfbfc90f4c3c0466d763))
* **galaxy-collection:** update community.general (9.5.1 -> 10.0.1) ([#280](https://github.com/ppat/coder/issues/280)) ([9b23a7a](https://github.com/ppat/coder/commit/9b23a7a5af93ef173f6d5023919338e7df755d35))
* **lang-sdk:** update node (v20.17.0 -> v20.18.0) ([#275](https://github.com/ppat/coder/issues/275)) ([0b012e9](https://github.com/ppat/coder/commit/0b012e9174cb4e03d1262d13f77385d2ed0a9dcb))
* **lang-sdk:** update rust-lang/rust (1.81.0 -> 1.82.0) ([#301](https://github.com/ppat/coder/issues/301)) ([8241a3b](https://github.com/ppat/coder/commit/8241a3beacb7775183009213cf651a79f28dc943))
* **npm-tools:** update npm ([#305](https://github.com/ppat/coder/issues/305)) ([3acfe5e](https://github.com/ppat/coder/commit/3acfe5eabaece399a0622eb7bfcb1d564096a2d7))
* **npm-tools:** update npm ([#314](https://github.com/ppat/coder/issues/314)) ([86ea700](https://github.com/ppat/coder/commit/86ea700d0a22a3ab166c7cfb327d2f3862847a0b))
* **npm-tools:** update renovate (38.1.0 -> 38.119.0) ([#270](https://github.com/ppat/coder/issues/270)) ([fa83b97](https://github.com/ppat/coder/commit/fa83b97adc21cd5bc59213df375cde2c0cf13056))
* **npm-tools:** update renovate (38.119.0 -> 38.127.0) ([#297](https://github.com/ppat/coder/issues/297)) ([92ee995](https://github.com/ppat/coder/commit/92ee99555c6d986230920cf21649f2bb0fc682ef))
* **npm-tools:** update renovate (38.119.0 -> 39.19.1) ([#286](https://github.com/ppat/coder/issues/286)) ([6217dee](https://github.com/ppat/coder/commit/6217dee06193429cf8b9fbbd57129e297dc26517))
* **pypi-tools:** update ipython (8.27.0 -> 8.28.0) ([#274](https://github.com/ppat/coder/issues/274)) ([dec2b1d](https://github.com/ppat/coder/commit/dec2b1d7be36436cf14f4c61ff9c297e86a60a18))
* **pypi-tools:** update ipython (8.28.0 -> 8.29.0) ([#315](https://github.com/ppat/coder/issues/315)) ([70c4ad4](https://github.com/ppat/coder/commit/70c4ad4d5f8972f554f7b82e9f30babaed35f69f))
* **pypi-tools:** update pre-commit (3.8.0 -> 4.0.1) ([#287](https://github.com/ppat/coder/issues/287)) ([5daa9ec](https://github.com/ppat/coder/commit/5daa9ec3a36dd281036c2c1a44e3192c0fa8895d))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update derailed/k9s (v0.32.5 -> v0.32.6) ([#290](https://github.com/ppat/coder/issues/290)) ([5ec9e66](https://github.com/ppat/coder/commit/5ec9e6676d97d8a459cf4d519b42ed26292dc3ae))
* **cli-tools:** update derailed/k9s (v0.32.6 -> v0.32.7) ([#303](https://github.com/ppat/coder/issues/303)) ([e1099df](https://github.com/ppat/coder/commit/e1099dfb8f07c6caf2db6b9a958ad83a43b71f71))
* **cli-tools:** update helm/helm (v3.16.2 -> v3.16.3) ([#296](https://github.com/ppat/coder/issues/296)) ([904ce0d](https://github.com/ppat/coder/commit/904ce0d9e238ca48357412efde6319849ca2eda0))
* **cli-tools:** update kubernetes/kubernetes (v1.31.1 -> v1.31.2) ([#269](https://github.com/ppat/coder/issues/269)) ([e7b587e](https://github.com/ppat/coder/commit/e7b587e2879cdb54689782050c5a53605cef545a))
* **cli-tools:** update kubernetes/kubernetes (v1.31.2 -> v1.31.3) ([#309](https://github.com/ppat/coder/issues/309)) ([6169909](https://github.com/ppat/coder/commit/616990993f2840f703d5d35d28bed9f224ffd65f))
* **cli-tools:** update mikefarah/yq (v4.44.3 -> v4.44.5) ([#302](https://github.com/ppat/coder/issues/302)) ([5a165f7](https://github.com/ppat/coder/commit/5a165f77081500c8b867388067b34814dcd2c23a))
* **cli-tools:** update nektos/act (v0.2.68 -> v0.2.69) ([#276](https://github.com/ppat/coder/issues/276)) ([8239bd3](https://github.com/ppat/coder/commit/8239bd34699abcc7f1847ad824473942612291ec))
* **cli-tools:** update rhysd/actionlint (v1.7.3 -> v1.7.4) ([#281](https://github.com/ppat/coder/issues/281)) ([b923a5b](https://github.com/ppat/coder/commit/b923a5bdb01b41c530384164d4c54d7c5e41a359))
* **cli-tools:** update schniz/fnm (v1.38.0 -> v1.38.1) ([#310](https://github.com/ppat/coder/issues/310)) ([36a6413](https://github.com/ppat/coder/commit/36a6413b8d037bdfb99a0987ce9471cac92ab5d3))
* **galaxy-collection:** update galaxy-collection ([#277](https://github.com/ppat/coder/issues/277)) ([9f73e07](https://github.com/ppat/coder/commit/9f73e07c3c8a48d0caecaf0e23546c8d9818b9af))
* **lang-sdk:** update golang (1.23.2 -> 1.23.3) ([#284](https://github.com/ppat/coder/issues/284)) ([174ac44](https://github.com/ppat/coder/commit/174ac44a053a858c794901c23ac34291552d22d1))
* **lang-sdk:** update node (v20.18.0 -> v20.18.1) ([#312](https://github.com/ppat/coder/issues/312)) ([04bbb1e](https://github.com/ppat/coder/commit/04bbb1e4ddf729a02261eb0c181432defc7be55f))
* **pypi-tools:** update ansible-core (2.17.5 -> 2.17.6) ([#291](https://github.com/ppat/coder/issues/291)) ([529c8a8](https://github.com/ppat/coder/commit/529c8a878622fa40d79a50627d5f3ef2d3a4b942))

## [1.11.0](https://github.com/ppat/coder/compare/v1.10.0...v1.11.0) (2024-10-23)

### ✨ Features

* **cli-tools:** update cli/cli (v2.56.0 -> v2.57.0) ([#205](https://github.com/ppat/coder/issues/205)) ([c1e253d](https://github.com/ppat/coder/commit/c1e253dafcd196da856fae9e4a819727b2fe5d15))
* **cli-tools:** update cli/cli (v2.57.0 -> v2.58.0) ([#233](https://github.com/ppat/coder/issues/233)) ([a2411c2](https://github.com/ppat/coder/commit/a2411c21493061a2655daca45d25a124a792430c))
* **cli-tools:** update cli/cli (v2.58.0 -> v2.59.0) ([#262](https://github.com/ppat/coder/issues/262)) ([eb83392](https://github.com/ppat/coder/commit/eb83392a5ced55e718c634d1c5f8cdd50a86d7c9))
* **cli-tools:** update fluxcd/flux2 (v2.3.0 -> v2.4.0) ([#250](https://github.com/ppat/coder/issues/250)) ([b460f7c](https://github.com/ppat/coder/commit/b460f7cd0ea5fbf6638ac56dc716577aa5cec849))
* **cli-tools:** update kubernetes-sigs/kustomize (v5.4.3 -> v5.5.0) ([#251](https://github.com/ppat/coder/issues/251)) ([4022921](https://github.com/ppat/coder/commit/4022921ee2fde97ebc86dc111b752fb73ef82b18))
* **cli-tools:** update kubernetes/kubernetes (v1.30.5 -> v1.31.1) ([#252](https://github.com/ppat/coder/issues/252)) ([a9102dd](https://github.com/ppat/coder/commit/a9102dd5fe7fc2d499d0bbdff26613353a798a47))
* **galaxy-collection:** update community.docker (3.12.2 -> 3.13.0) ([#225](https://github.com/ppat/coder/issues/225)) ([b514655](https://github.com/ppat/coder/commit/b5146552513bca5cc5b92768a37cb5a79905b926))
* **galaxy-collection:** update community.docker (3.13.1 -> 4.0.0) ([#256](https://github.com/ppat/coder/issues/256)) ([7edf35b](https://github.com/ppat/coder/commit/7edf35bb0e461d123e250493503c328f681bac55))
* **galaxy-collection:** update community.general (9.4.0 -> 9.5.0) ([#231](https://github.com/ppat/coder/issues/231)) ([2dd7610](https://github.com/ppat/coder/commit/2dd76102ff8f190189f9db5ebb891df616422aa5))
* **lang-sdk:** update rust-lang/rust (1.80.1 -> 1.81.0) ([#227](https://github.com/ppat/coder/issues/227)) ([061d936](https://github.com/ppat/coder/commit/061d9363b4c8a42c3fbe57c7b2b97a32d949e079))
* **npm-tools:** update @bitwarden/cli (2024.7.2 -> 2024.8.0) ([#203](https://github.com/ppat/coder/issues/203)) ([93f9b6a](https://github.com/ppat/coder/commit/93f9b6ac664046da80d69049d205916b22d68713))
* **npm-tools:** update @bitwarden/cli (2024.8.2 -> 2024.9.0) ([#255](https://github.com/ppat/coder/issues/255)) ([3039ad2](https://github.com/ppat/coder/commit/3039ad2d651a59c5970239e48c6ee63512548195))
* **npm-tools:** update release-please (16.12.2 -> 16.13.0) ([#245](https://github.com/ppat/coder/issues/245)) ([5d3ae56](https://github.com/ppat/coder/commit/5d3ae5644e25b773bdb5dd7b90f0e95437c30fdc))
* **npm-tools:** update release-please (16.13.0 -> 16.14.0) ([#248](https://github.com/ppat/coder/issues/248)) ([90a3e29](https://github.com/ppat/coder/commit/90a3e2961785eef6789850034a5a8921522002ae))
* **npm-tools:** update renovate (37.440.7 -> 38.1.0) ([#263](https://github.com/ppat/coder/issues/263)) ([09ecf7e](https://github.com/ppat/coder/commit/09ecf7ecb2689e0b5d20041507ec34b2821dc979))
* **pypi-tools:** update ipython (8.26.0 -> 8.27.0) ([#211](https://github.com/ppat/coder/issues/211)) ([a6ed81d](https://github.com/ppat/coder/commit/a6ed81df3b8e1e651f4122003de4b82ab8595cd7))
* **pypi-tools:** update kubernetes (30.1.0 -> 31.0.0) ([#253](https://github.com/ppat/coder/issues/253)) ([e905c2d](https://github.com/ppat/coder/commit/e905c2d9037ed2e8686a2f4532427a083e6c4ec1))
* **pypi-tools:** update pip_requirements (24.7.0 -> 24.9.0) ([#238](https://github.com/ppat/coder/issues/238)) ([433f396](https://github.com/ppat/coder/commit/433f3969cb5ef81d3479169f33a30e17e50fac0b))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update hashicorp/terraform (v1.9.6 -> v1.9.7) ([#222](https://github.com/ppat/coder/issues/222)) ([eb11b41](https://github.com/ppat/coder/commit/eb11b41249b37621d31cc86c700b05c4d34d1ee3))
* **cli-tools:** update hashicorp/terraform (v1.9.7 -> v1.9.8) ([#247](https://github.com/ppat/coder/issues/247)) ([d4e047f](https://github.com/ppat/coder/commit/d4e047f28ebbb3322d19ffb32f880f012e2c59b7))
* **cli-tools:** update helm/helm (v3.16.1 -> v3.16.2) ([#234](https://github.com/ppat/coder/issues/234)) ([1699cd0](https://github.com/ppat/coder/commit/1699cd0460c188b076c03321a3566703f7bd3ed4))
* **cli-tools:** update nektos/act (v0.2.67 -> v0.2.68) ([#218](https://github.com/ppat/coder/issues/218)) ([1368797](https://github.com/ppat/coder/commit/1368797e0920e15b4a5bef5c49091ea23fef6c25))
* **cli-tools:** update rhysd/actionlint (v1.7.1 -> v1.7.2) ([#206](https://github.com/ppat/coder/issues/206)) ([4361aaf](https://github.com/ppat/coder/commit/4361aaffa5a1cbac14f3f222ab972db0716b86d8))
* **cli-tools:** update rhysd/actionlint (v1.7.2 -> v1.7.3) ([#215](https://github.com/ppat/coder/issues/215)) ([cbaf960](https://github.com/ppat/coder/commit/cbaf96098c72b15f1f2b9dad247f494c2852c39a))
* **cli-tools:** update schniz/fnm (v1.37.1 -> v1.37.2) ([#228](https://github.com/ppat/coder/issues/228)) ([df603be](https://github.com/ppat/coder/commit/df603be662a65f36cb25904a4162a04d126a792c))
* **galaxy-collection:** update ansible.posix (1.6.0 -> 1.6.1) ([#236](https://github.com/ppat/coder/issues/236)) ([28e99e8](https://github.com/ppat/coder/commit/28e99e873c1758cb579961ac6c6fa59ad90f75bb))
* **galaxy-collection:** update ansible.posix (1.6.1 -> 1.6.2) ([#264](https://github.com/ppat/coder/issues/264)) ([e82439f](https://github.com/ppat/coder/commit/e82439f9e1c826d974065400139efb7daabe777b))
* **galaxy-collection:** update ansible.utils (5.1.1 -> 5.1.2) ([#212](https://github.com/ppat/coder/issues/212)) ([328235e](https://github.com/ppat/coder/commit/328235ee1b27e6d63284a3a068a402cfe9751de1))
* **galaxy-collection:** update community.docker (3.13.0 -> 3.13.1) ([#243](https://github.com/ppat/coder/issues/243)) ([d8a73a7](https://github.com/ppat/coder/commit/d8a73a7cfbb62b43c1fdf358bd37e697b9609751))
* **lang-sdk:** update golang (1.23.1 -> 1.23.2) ([#230](https://github.com/ppat/coder/issues/230)) ([a6f4847](https://github.com/ppat/coder/commit/a6f484777910deb70208d74e7ef1726cc19023af))
* **npm-tools:** update @bitwarden/cli (2024.8.0 -> 2024.8.2) ([#204](https://github.com/ppat/coder/issues/204)) ([87a37bc](https://github.com/ppat/coder/commit/87a37bc0d1d4d278c656ff8baaa74855ad58ff1b))
* **npm-tools:** update release-please (16.14.0 -> 16.14.2) ([#249](https://github.com/ppat/coder/issues/249)) ([60ab925](https://github.com/ppat/coder/commit/60ab925e4355bb7503fde3f9fc82172a97e49e7e))
* **npm-tools:** update release-please (16.14.2 -> 16.14.3) ([#260](https://github.com/ppat/coder/issues/260)) ([8cd5632](https://github.com/ppat/coder/commit/8cd5632118e6baac576fccc32db5bdc35ce7cfc1))
* **pypi-tools:** update ansible-core (2.17.4 -> 2.17.5) ([#241](https://github.com/ppat/coder/issues/241)) ([390f189](https://github.com/ppat/coder/commit/390f18989e32fb561676a5c2a91411434d3d8037))
* **pypi-tools:** update ansible-lint (24.9.0 -> 24.9.2) ([#239](https://github.com/ppat/coder/issues/239)) ([4ec3aa8](https://github.com/ppat/coder/commit/4ec3aa83e71a658af84afcd9b3c7b20bff4766f1))
* **pypi-tools:** update poetry (1.8.3 -> 1.8.4) ([#261](https://github.com/ppat/coder/issues/261)) ([4e5c9d7](https://github.com/ppat/coder/commit/4e5c9d7dadcd5cdb4904567ce27e23ae69cc1f41))
* **terraform-provider:** update coder/coder (1.0.2 -> 1.0.3) ([#216](https://github.com/ppat/coder/issues/216)) ([ad3fb1f](https://github.com/ppat/coder/commit/ad3fb1f87c3b90da3e3b4ecd4c6b27269f0ed7b6))
* **terraform-provider:** update coder/coder (1.0.3 -> 1.0.4) ([#244](https://github.com/ppat/coder/issues/244)) ([84f6ad4](https://github.com/ppat/coder/commit/84f6ad453474c407c35cc8094bf89828d4bd6b9d))

## [1.10.0](https://github.com/ppat/coder/compare/v1.9.0...v1.10.0) (2024-09-21)

### ✨ Features

* add release-please npm package ([#191](https://github.com/ppat/coder/issues/191)) ([ea65dfd](https://github.com/ppat/coder/commit/ea65dfdef37adb4ea06f9042b129a03d0fbd78a0))
* **cli-tools:** update cli/cli (v2.55.0 -> v2.56.0) ([#188](https://github.com/ppat/coder/issues/188)) ([c858fa9](https://github.com/ppat/coder/commit/c858fa9b825eeee1cd6d624175a96079c1d44d11))
* **cli-tools:** update helm/helm (v3.15.4 -> v3.16.0) ([#195](https://github.com/ppat/coder/issues/195)) ([1ee7749](https://github.com/ppat/coder/commit/1ee77497bdfa20e8e42f713e3a748e03cc50c5d2))
* **lang-sdk:** update node (v20.16.0 -> v20.17.0) ([#200](https://github.com/ppat/coder/issues/200)) ([bee63fc](https://github.com/ppat/coder/commit/bee63fc9f34f6b3edf4e839bd08732d6539aef0f))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update ajeetdsouza/zoxide (v0.9.5 -> v0.9.6) ([#201](https://github.com/ppat/coder/issues/201)) ([0b61491](https://github.com/ppat/coder/commit/0b6149184e193f0165fcc7a83f605cdb28a4a486))
* **cli-tools:** update hashicorp/terraform (v1.9.5 -> v1.9.6) ([#197](https://github.com/ppat/coder/issues/197)) ([9d39270](https://github.com/ppat/coder/commit/9d392701f3d12d245ab4f5ff58302eecf4b33c98))
* **cli-tools:** update helm/helm (v3.16.0 -> v3.16.1) ([#198](https://github.com/ppat/coder/issues/198)) ([05f0e59](https://github.com/ppat/coder/commit/05f0e591309031627ce1fb3a113d11b1476ced3d))
* **galaxy-collection:** update community.docker (3.12.1 -> 3.12.2) ([#192](https://github.com/ppat/coder/issues/192)) ([d3b96a2](https://github.com/ppat/coder/commit/d3b96a22c0912aa9ad1ed2006ed9c9413f22bdc7))
* **pypi-tools:** update ansible-core (2.17.3 -> 2.17.4) ([#189](https://github.com/ppat/coder/issues/189)) ([395baaa](https://github.com/ppat/coder/commit/395baaa8ba5316c3154304569df6506c5a3172e2))

## [1.9.0](https://github.com/ppat/coder/compare/v1.8.1...v1.9.0) (2024-09-16)

### ✨ Features

* **cli-tools:** update cli/cli (v2.53.0 -> v2.55.0) ([#169](https://github.com/ppat/coder/issues/169)) ([fe3fb4d](https://github.com/ppat/coder/commit/fe3fb4dcd4f82492105763f4cb2a12d9c9711361))
* **cli-tools:** update hashicorp/packer (v1.10.3 -> v1.11.0) ([#157](https://github.com/ppat/coder/issues/157)) ([1a30811](https://github.com/ppat/coder/commit/1a3081110851b794da47dff851daded7b28e2f5a))
* **cli-tools:** update kubernetes-sigs/kustomize (v5.2.1 -> v5.4.2) ([#162](https://github.com/ppat/coder/issues/162)) ([cd65576](https://github.com/ppat/coder/commit/cd6557653c94375a9a4da9c89d5bf1e96f351cb8))
* **galaxy-collection:** update ansible.posix (1.5.4 -> 1.6.0) ([#179](https://github.com/ppat/coder/issues/179)) ([8f0ac6c](https://github.com/ppat/coder/commit/8f0ac6c5ae02029e13a1ab67410f987c182caba0))
* **galaxy-collection:** update community.general (9.3.0 -> 9.4.0) ([#173](https://github.com/ppat/coder/issues/173)) ([05f9476](https://github.com/ppat/coder/commit/05f9476e5a10a778ef77b0979c9ac83d0adb401f))
* **lang-sdk:** update golang (1.22.7 -> 1.23.0) ([#177](https://github.com/ppat/coder/issues/177)) ([b0b267f](https://github.com/ppat/coder/commit/b0b267f9e78e6cc6c9c2f2ff23076ecfc626ba5c))
* **npm-tools:** update npm ([#151](https://github.com/ppat/coder/issues/151)) ([5db0d5e](https://github.com/ppat/coder/commit/5db0d5eca9aca38354fe89e16123c9c909157eec))
* **pypi-tools:** update molecule (24.7.0 -> 24.8.0) ([#186](https://github.com/ppat/coder/issues/186)) ([25fa46d](https://github.com/ppat/coder/commit/25fa46d14388293bf33b0be3b1323424a811bfd2))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** update ajeetdsouza/zoxide (v0.9.4 -> v0.9.5) ([#184](https://github.com/ppat/coder/issues/184)) ([4e0b215](https://github.com/ppat/coder/commit/4e0b215f349f999acb84a811386aef174a23d867))
* **cli-tools:** update dandavison/delta (0.18.1 -> 0.18.2) ([#180](https://github.com/ppat/coder/issues/180)) ([a4216ba](https://github.com/ppat/coder/commit/a4216bab5f20d838a2abf94c5140f51dec1f1635))
* **cli-tools:** update hashicorp/packer (v1.11.0 -> v1.11.2) ([#168](https://github.com/ppat/coder/issues/168)) ([44aa93f](https://github.com/ppat/coder/commit/44aa93f1624d019ada39af7bd4f7272d5ae46568))
* **cli-tools:** update hashicorp/terraform (v1.9.1 -> v1.9.5) ([#159](https://github.com/ppat/coder/issues/159)) ([acbcb82](https://github.com/ppat/coder/commit/acbcb824bd8f894f2dd7980bad6597cc44ef73bf))
* **cli-tools:** update kubernetes-sigs/kustomize (v5.4.2 -> v5.4.3) ([#165](https://github.com/ppat/coder/issues/165)) ([1fd67ad](https://github.com/ppat/coder/commit/1fd67adcc244e6e65da0fe0da430fe5d523de2d9))
* **cli-tools:** update kubernetes/kubernetes (v1.30.4 -> v1.30.5) ([#181](https://github.com/ppat/coder/issues/181)) ([c8aeb7a](https://github.com/ppat/coder/commit/c8aeb7a8968a0b869bd20a138de01f68ab415c16))
* **cli-tools:** update nektos/act (v0.2.65 -> v0.2.66) ([#160](https://github.com/ppat/coder/issues/160)) ([ca55223](https://github.com/ppat/coder/commit/ca55223a847a43e25ae4505bb19804de956344ca))
* **cli-tools:** update nektos/act (v0.2.66 -> v0.2.67) ([#175](https://github.com/ppat/coder/issues/175)) ([76a70d6](https://github.com/ppat/coder/commit/76a70d6f7875b2c2e18b8c4bb5417b2ba1dcaee2))
* **galaxy-collection:** update ansible.utils (5.1.0 -> 5.1.1) ([#167](https://github.com/ppat/coder/issues/167)) ([18199fb](https://github.com/ppat/coder/commit/18199fb49c5b99240c68de848102074d7eff47d0))
* **lang-sdk:** update golang (1.22.6 -> 1.22.7) ([#176](https://github.com/ppat/coder/issues/176)) ([d34b768](https://github.com/ppat/coder/commit/d34b768beb4f3339c670d2b1290faa4c2c217f0e))
* **lang-sdk:** update golang (1.23.0 -> 1.23.1) ([#183](https://github.com/ppat/coder/issues/183)) ([fedc335](https://github.com/ppat/coder/commit/fedc33574e9012d5cfbd0b9e7b861e7503b35eb2))
* **lang-sdk:** update rust-lang/rust (1.80.0 -> 1.80.1) ([#178](https://github.com/ppat/coder/issues/178)) ([ea4e606](https://github.com/ppat/coder/commit/ea4e6065804bcaeb2a5bd9d2b719f700cd89388c))
* **terraform-provider:** update coder/coder (1.0.1 -> 1.0.2) ([#174](https://github.com/ppat/coder/issues/174)) ([9fa74ad](https://github.com/ppat/coder/commit/9fa74ade58d5a7df23259b84bdf3634d9b140f65))

## [1.8.1](https://github.com/ppat/coder/compare/v1.8.0...v1.8.1) (2024-09-03)

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** fix github-releases install at agent-startup ([#163](https://github.com/ppat/coder/issues/163)) ([aaa9162](https://github.com/ppat/coder/commit/aaa9162b7a30487d4e5eb407b622e7b3a490af8e))

## [1.8.0](https://github.com/ppat/coder/compare/v1.7.6...v1.8.0) (2024-09-03)

### ✨ Features

* **cli-tools:** update dandavison/delta (0.17.0 -> 0.18.0) ([#147](https://github.com/ppat/coder/issues/147)) ([415b7da](https://github.com/ppat/coder/commit/415b7da19dad45256c735572d58bcf3e505a6560))
* **cli-tools:** update hashicorp/terraform (v1.8.5 -> v1.9.1) ([#152](https://github.com/ppat/coder/issues/152)) ([ce5343c](https://github.com/ppat/coder/commit/ce5343c030553337913950f5ad3305de72b0ba90))
* **cli-tools:** update kubernetes-sigs/kind (v0.23.0 -> v0.24.0) ([#145](https://github.com/ppat/coder/issues/145)) ([c7983ce](https://github.com/ppat/coder/commit/c7983ceaf80453097adee9cb40c6e5766ff431fc))
* **cli-tools:** update terraform-linters/tflint (v0.52.0 -> v0.53.0) ([#149](https://github.com/ppat/coder/issues/149)) ([42be84a](https://github.com/ppat/coder/commit/42be84a46676a985f3461d988b9a04cc7596d3ec))
* **cli-tools:** update wilfred/difftastic (0.58.0 -> 0.59.0) ([#126](https://github.com/ppat/coder/issues/126)) ([6c7ba0d](https://github.com/ppat/coder/commit/6c7ba0d6fa224db2ee5cdb3b2463ed680bb38385))
* **cli-tools:** update wilfred/difftastic (0.59.0 -> 0.60.0) ([#135](https://github.com/ppat/coder/issues/135)) ([77b8478](https://github.com/ppat/coder/commit/77b8478a8c5061cbeaffba47f7a282394e3af4bf))
* **galaxy-collection:** update galaxy-collection ([#132](https://github.com/ppat/coder/issues/132)) ([ba65beb](https://github.com/ppat/coder/commit/ba65bebe6ea0ee8f678da628452f1e4cf189ee97))
* **lang-sdk:** update node (v20.15.1 -> v20.16.0) ([#146](https://github.com/ppat/coder/issues/146)) ([a9a02b0](https://github.com/ppat/coder/commit/a9a02b0cc5c1deccb004df005600d4e21ea9b859))
* **lang-sdk:** update rust-lang/rust (1.79.0 -> 1.80.0) ([#150](https://github.com/ppat/coder/issues/150)) ([fdc3a9a](https://github.com/ppat/coder/commit/fdc3a9aede61e37a638281bc1c8b84aca392e06c))
* **npm-tools:** update renovate (37.413.5 -> 37.414.1) ([#121](https://github.com/ppat/coder/issues/121)) ([36eaba8](https://github.com/ppat/coder/commit/36eaba8cb46c8b9622b3037bb658c47dfff550e1))
* **npm-tools:** update renovate (37.414.1 -> 37.440.6) ([#127](https://github.com/ppat/coder/issues/127)) ([be2eb90](https://github.com/ppat/coder/commit/be2eb90db8fce4844554ef5cb581ebbc7beefb37))
* **pypi-tools:** update pre-commit (3.7.1 -> 3.8.0) ([#155](https://github.com/ppat/coder/issues/155)) ([90be31d](https://github.com/ppat/coder/commit/90be31d0880cd50e723bf2bfcee03194b8b32fc5))

### 🐛 Enhancements + Bug Fixes

* **cli-tools:** install critical cli-tools at image build time + rest at agent-startup ([#161](https://github.com/ppat/coder/issues/161)) ([452e01c](https://github.com/ppat/coder/commit/452e01c33bbb1a027212acea880d76bd1b807b9f))
* **cli-tools:** update dandavison/delta (0.18.0 -> 0.18.1) ([#153](https://github.com/ppat/coder/issues/153)) ([e49e62a](https://github.com/ppat/coder/commit/e49e62ae008627a7b1264102edbab453c381d272))
* **cli-tools:** update helm/helm (v3.15.3 -> v3.15.4) ([#140](https://github.com/ppat/coder/issues/140)) ([0f6781c](https://github.com/ppat/coder/commit/0f6781cefd2d10b5843bf3348d957701134a5ccc))
* **cli-tools:** update kubernetes/kubernetes (v1.30.2 -> v1.30.3) ([#120](https://github.com/ppat/coder/issues/120)) ([53854b7](https://github.com/ppat/coder/commit/53854b7394fd3a8dd85a8f6c8235deadd49c854a))
* **cli-tools:** update kubernetes/kubernetes (v1.30.3 -> v1.30.4) ([#141](https://github.com/ppat/coder/issues/141)) ([8066ad3](https://github.com/ppat/coder/commit/8066ad3c56b42c73795aeff352ec33d617e08293))
* **cli-tools:** update mikefarah/yq (v4.44.2 -> v4.44.3) ([#133](https://github.com/ppat/coder/issues/133)) ([937452f](https://github.com/ppat/coder/commit/937452fdf5a5a77445041f353044697d00360786))
* **cli-tools:** update nektos/act (v0.2.64 -> v0.2.65) ([#131](https://github.com/ppat/coder/issues/131)) ([2db844a](https://github.com/ppat/coder/commit/2db844ab2a72eb040f61b41fe6782d8710ddf011))
* **cli-tools:** update yannh/kubeconform (v0.6.6 -> v0.6.7) ([#130](https://github.com/ppat/coder/issues/130)) ([3d77dc8](https://github.com/ppat/coder/commit/3d77dc8281382b64886b3b274d0aeed10e945327))
* **lang-sdk:** update golang (1.22.5 -> 1.22.6) ([#138](https://github.com/ppat/coder/issues/138)) ([91ea8bb](https://github.com/ppat/coder/commit/91ea8bb5e24f57925ec74359ef6ff7726ddcdfce))
* **npm-tools:** update npm ([#117](https://github.com/ppat/coder/issues/117)) ([793d30d](https://github.com/ppat/coder/commit/793d30d2719a50ea99f6fa5149e495635a1f59d0))
* **pypi-tools:** update ansible-core (2.17.1 -> 2.17.2) ([#123](https://github.com/ppat/coder/issues/123)) ([0f7e6de](https://github.com/ppat/coder/commit/0f7e6de99b66977ebed601ac2ad571e6d8befabe))
* **pypi-tools:** update ansible-core (2.17.2 -> 2.17.3) ([#144](https://github.com/ppat/coder/issues/144)) ([1d9ed68](https://github.com/ppat/coder/commit/1d9ed68a8ca1dff101d99e1a5e29f330970f8374))

### 📌 Dependencies

* **deps:** update dependency renovate to v37.413.2 ([#103](https://github.com/ppat/coder/issues/103)) ([2664136](https://github.com/ppat/coder/commit/266413615920e4893b34f267c6b3a3fc4ecc6631))
* **deps:** update tj-actions/changed-files digest to 6b2903b ([#102](https://github.com/ppat/coder/issues/102)) ([1b2d0cf](https://github.com/ppat/coder/commit/1b2d0cff65529f84697c33dcfe80d77803032667))

## [1.7.6](https://github.com/ppat/coder/compare/v1.7.5...v1.7.6) (2024-07-19)

### 🐛 Enhancements + Bug Fixes

* extract out workspace template entrypoint into its own file ([#112](https://github.com/ppat/coder/issues/112)) ([9785eed](https://github.com/ppat/coder/commit/9785eede5bb80fe0e1d2e1a148cae7cf4170487b))

### 🛠 Improvements

* fix image test so that agent-startup script can be tested ([#111](https://github.com/ppat/coder/issues/111)) ([3b7749e](https://github.com/ppat/coder/commit/3b7749efd30c95eca2ad3e31788b286b61116aff))

## [1.7.5](https://github.com/ppat/coder/compare/v1.7.4...v1.7.5) (2024-07-19)

### 🐛 Enhancements + Bug Fixes

* fix user creation during workspace startup ([#110](https://github.com/ppat/coder/issues/110)) ([3c3f0ea](https://github.com/ppat/coder/commit/3c3f0ea03a0526d9f964ceba0ff5cd0ba7b03c39))

## [1.7.4](https://github.com/ppat/coder/compare/v1.7.3...v1.7.4) (2024-07-19)

### 🐛 Enhancements + Bug Fixes

* fix workspace initialization scripts ([#108](https://github.com/ppat/coder/issues/108)) ([51dc6b3](https://github.com/ppat/coder/commit/51dc6b3a78b5c45400f70df6e36e26ca5735dac3))

### 🛠 Improvements

* use base ubuntu:noble image for testing template ([#109](https://github.com/ppat/coder/issues/109)) ([06b7f9e](https://github.com/ppat/coder/commit/06b7f9eecb35adfcb4087b3798e0e7a1614303c7))

### 📌 Dependencies

* **deps:** update dependency bootandy/dust to v1.1.0 ([#106](https://github.com/ppat/coder/issues/106)) ([f8e8966](https://github.com/ppat/coder/commit/f8e89664888d1da74ab54da15ded7daaf24d263f))
* **deps:** update github-release non-major dependencies ([#107](https://github.com/ppat/coder/issues/107)) ([7fb736b](https://github.com/ppat/coder/commit/7fb736b71890cccc9f0767a4e1e3d0ee560c9c9a))

## [1.7.3](https://github.com/ppat/coder/compare/v1.7.2...v1.7.3) (2024-07-16)

### 🐛 Enhancements + Bug Fixes

* various fixes to workspace initialization scripts ([#105](https://github.com/ppat/coder/issues/105)) ([41367a7](https://github.com/ppat/coder/commit/41367a7b7c3c633889c22ba165591f0acde0e1a0))

### 📌 Dependencies

* **deps:** update dependency community.general to v9.2.0 ([#101](https://github.com/ppat/coder/issues/101)) ([893cfc7](https://github.com/ppat/coder/commit/893cfc72ab55326f65a91a48c39b2b30f6adc493))

## [1.7.2](https://github.com/ppat/coder/compare/v1.7.1...v1.7.2) (2024-07-14)

### 🐛 Enhancements + Bug Fixes

* run workspace initialization scripts in background when possible to speed up start up ([#100](https://github.com/ppat/coder/issues/100)) ([4f582c6](https://github.com/ppat/coder/commit/4f582c6080251240ea31a1441a0a04f5e6ee4e09))

## [1.7.1](https://github.com/ppat/coder/compare/v1.7.0...v1.7.1) (2024-07-14)

### 🐛 Enhancements + Bug Fixes

* fix workspace entrypoint script ([#99](https://github.com/ppat/coder/issues/99)) ([c58479a](https://github.com/ppat/coder/commit/c58479accc4ef607b5114cf13490e793c1c2b671))

## [1.7.0](https://github.com/ppat/coder/compare/v1.6.0...v1.7.0) (2024-07-14)

### ✨ Features

* replace systemd with supervisord in coder image ([#98](https://github.com/ppat/coder/issues/98)) ([02b1759](https://github.com/ppat/coder/commit/02b17599ffebab12d60439ce98464e844a6af961))

### 📌 Dependencies

* **deps:** update terraform coder to v1.0.1 ([#96](https://github.com/ppat/coder/issues/96)) ([e89b8c7](https://github.com/ppat/coder/commit/e89b8c744d7d0eb8f7cb500ac3e14546b914ed5f))

## [1.6.0](https://github.com/ppat/coder/compare/v1.5.2...v1.6.0) (2024-07-13)

### ✨ Features

* update coder workspace images to ubuntu:noble ([#95](https://github.com/ppat/coder/issues/95)) ([976b4f5](https://github.com/ppat/coder/commit/976b4f560e77b95bdafae5fa4c0b1b9fb7f5a95b))

### 🐛 Enhancements + Bug Fixes

* drop tfsec from coder workspace image ([#90](https://github.com/ppat/coder/issues/90)) ([973f6e9](https://github.com/ppat/coder/commit/973f6e9ae79caef21613fc0f8b24b1557f0cd565))

### 📌 Dependencies

* **deps:** lock file maintenance ([#94](https://github.com/ppat/coder/issues/94)) ([1e96f97](https://github.com/ppat/coder/commit/1e96f979616562b633c828d8d17f01a5e10a9e2c))
* **deps:** update github-action dependencies ([#91](https://github.com/ppat/coder/issues/91)) ([eb4f1fe](https://github.com/ppat/coder/commit/eb4f1feb4dcbcd15607b217d7a79d0d321714772))
* **deps:** update terraform coder to v1 ([#92](https://github.com/ppat/coder/issues/92)) ([b4b48f8](https://github.com/ppat/coder/commit/b4b48f856cf6c17f53bc4b73d401391e6e296776))

## [1.5.2](https://github.com/ppat/coder/compare/v1.5.1...v1.5.2) (2024-07-12)

### 📌 Dependencies

* **deps:** update dependency community.docker to v3.11.0 ([#80](https://github.com/ppat/coder/issues/80)) ([11f7742](https://github.com/ppat/coder/commit/11f7742e14a4baf9fe75ac784c39122e3d616ad7))
* **deps:** update dependency helm/helm to v3.15.3 ([#81](https://github.com/ppat/coder/issues/81)) ([8f0b412](https://github.com/ppat/coder/commit/8f0b412a88bd0355b76fb70db5b5d9c5f317bb8e))
* **deps:** update dependency molecule to v24.6.1 ([#75](https://github.com/ppat/coder/issues/75)) ([3da462b](https://github.com/ppat/coder/commit/3da462b71284850fa6f6d331fbd48e842769c0e6))
* **deps:** update dependency node to v20.15.1 ([#86](https://github.com/ppat/coder/issues/86)) ([cd05606](https://github.com/ppat/coder/commit/cd05606159fbd134ed2be45c4f968feff183a087))
* **deps:** update dependency terraform-linters/tflint to v0.52.0 ([#77](https://github.com/ppat/coder/issues/77)) ([21d7f42](https://github.com/ppat/coder/commit/21d7f428c9681293ebc7ff26b00566e2b03448c3))
* **deps:** update postgres:16.3 docker digest to 0aafd2a ([#84](https://github.com/ppat/coder/issues/84)) ([e3bdd02](https://github.com/ppat/coder/commit/e3bdd020dbe731eda8b6d8cd157c1fdd62bd2f71))
* **deps:** update python non-major dependencies ([#74](https://github.com/ppat/coder/issues/74)) ([d9be3f3](https://github.com/ppat/coder/commit/d9be3f3e1d3e5555b8dde70535d86ddd9435e744))
* **deps:** update python non-major dependencies to v24.7.0 ([#82](https://github.com/ppat/coder/issues/82)) ([4b76bb1](https://github.com/ppat/coder/commit/4b76bb18c050409ca3e0c4218afe5357b6d2bedf))
* **deps:** update ubuntu:jammy docker digest to 340d9b0 ([#85](https://github.com/ppat/coder/issues/85)) ([3a8e2d1](https://github.com/ppat/coder/commit/3a8e2d1936101df0f2a922ad1e8d6f7a6abae68f))

## [1.5.1](https://github.com/ppat/coder/compare/v1.5.0...v1.5.1) (2024-07-05)

### 🐛 Enhancements + Bug Fixes

* fix up some misc bugs in workspace template and image ([#72](https://github.com/ppat/coder/issues/72)) ([fff57a3](https://github.com/ppat/coder/commit/fff57a33259d3a322eced36d892cf6a3e14c13ef))
* improve workspace image build performance ([#71](https://github.com/ppat/coder/issues/71)) ([a568b74](https://github.com/ppat/coder/commit/a568b742b51e5e2794c7e4d531a4724257619255))

## [1.5.0](https://github.com/ppat/coder/compare/v1.4.1...v1.5.0) (2024-07-05)

### ✨ Features

* install and upgrade kubectl plugins ([#67](https://github.com/ppat/coder/issues/67)) ([9ee80c3](https://github.com/ppat/coder/commit/9ee80c3e3e35c66282d95a6a4b9fecd0db52e9a2))

### 🐛 Enhancements + Bug Fixes

* optimize the order of sys package installation ([#69](https://github.com/ppat/coder/issues/69)) ([a71a6af](https://github.com/ppat/coder/commit/a71a6af9631d6fe77c6e8fbfc4164fef68082ece))
* re-use docker image build workflow from ppat/images ([#66](https://github.com/ppat/coder/issues/66)) ([bea2e38](https://github.com/ppat/coder/commit/bea2e38e623dc59a7e6788d4605115ed027f2e6c))
* temporarily drop exa support ([#68](https://github.com/ppat/coder/issues/68)) ([34249db](https://github.com/ppat/coder/commit/34249db5843565b1613c12fb0f42a30294165f94))

### 📌 Dependencies

* **deps:** update dependency golang to v1.22.5 ([#65](https://github.com/ppat/coder/issues/65)) ([61b59ef](https://github.com/ppat/coder/commit/61b59efbf489342cbaa331957bf1daf4069ea10d))
* **deps:** update dependency ipython to v8.26.0 ([#47](https://github.com/ppat/coder/issues/47)) ([0389e99](https://github.com/ppat/coder/commit/0389e99b585c3181248838e8ae7d0e91b0cb367c))
* **deps:** update github-release non-major dependencies ([#55](https://github.com/ppat/coder/issues/55)) ([76773da](https://github.com/ppat/coder/commit/76773dadb018af6c4376a9d043f33608920cc048))
* **deps:** update python major dependencies to v24 (major) ([#62](https://github.com/ppat/coder/issues/62)) ([373310c](https://github.com/ppat/coder/commit/373310c01de76306961cebca251559017cc4d57f))

## [1.4.1](https://github.com/ppat/coder/compare/v1.4.0...v1.4.1) (2024-06-30)

### 🐛 Enhancements + Bug Fixes

* update shell configurations - autocompletions, alias and environment ([#61](https://github.com/ppat/coder/issues/61)) ([16aa034](https://github.com/ppat/coder/commit/16aa0349d25fae866e41cb793a545cb44ddb689e))

## [1.4.0](https://github.com/ppat/coder/compare/v1.3.0...v1.4.0) (2024-06-30)

### ✨ Features

* add github-cli to coder image ([#57](https://github.com/ppat/coder/issues/57)) ([7196078](https://github.com/ppat/coder/commit/71960788873d60b752239165d0ab6a7112979364))

### 🐛 Enhancements + Bug Fixes

* do not add RUSTUP_HOME to image, add it at workspace start up ([#59](https://github.com/ppat/coder/issues/59)) ([2844099](https://github.com/ppat/coder/commit/284409938342c60d0d81f88897db3e4a83ef06a9))
* refactor to ensure that docker build cache id's are unique ([#60](https://github.com/ppat/coder/issues/60)) ([91b19d8](https://github.com/ppat/coder/commit/91b19d86dce0e110737eff572a59d89ad31f306d))

## [1.3.0](https://github.com/ppat/coder/compare/v1.2.0...v1.3.0) (2024-06-30)

### ✨ Features

* add rust/cargo sdk and some rust cli tools ([#52](https://github.com/ppat/coder/issues/52)) ([fc271b9](https://github.com/ppat/coder/commit/fc271b9043e02ee223eb29025c649a6bfac336ac))
* add various new CLI tools to coder image ([#54](https://github.com/ppat/coder/issues/54)) ([135eb03](https://github.com/ppat/coder/commit/135eb03b2880bd8fc2a5ebac58cb17826debb23b))

### 🐛 Enhancements + Bug Fixes

* move python packages + ansible collections in coder image into its own build stage ([#53](https://github.com/ppat/coder/issues/53)) ([f047731](https://github.com/ppat/coder/commit/f0477312c2b3ce507a604f34df4ce4c48d767771))
* temporarily remove rust-compiled binaries from coder image ([#56](https://github.com/ppat/coder/issues/56)) ([4250a68](https://github.com/ppat/coder/commit/4250a68237b03f96434e28fd4c24d998bc68433c))

## [1.2.0](https://github.com/ppat/coder/compare/v1.1.2...v1.2.0) (2024-06-29)

### ✨ Features

* add kind cli to coder image ([#51](https://github.com/ppat/coder/issues/51)) ([cc67aec](https://github.com/ppat/coder/commit/cc67aecd34a7e32569620e3bbc905bbd3cdd4475))

### 🐛 Enhancements + Bug Fixes

* fix installation of starship from agent-startup-script ([#50](https://github.com/ppat/coder/issues/50)) ([1b5d818](https://github.com/ppat/coder/commit/1b5d818c9d86a702628225f082503f3ae46352cf))
* various image updates ([#49](https://github.com/ppat/coder/issues/49)) ([52f337c](https://github.com/ppat/coder/commit/52f337cf1a0d64b4402b21dc40a5d213b9150c5a))

## [1.1.2](https://github.com/ppat/coder/compare/v1.1.1...v1.1.2) (2024-06-29)

### 📌 Dependencies

* **deps:** update dependency ansible-core to v2.17.1 ([#43](https://github.com/ppat/coder/issues/43)) ([9f3fdb5](https://github.com/ppat/coder/commit/9f3fdb58dccaa3cfd29a5a0f5cc518e7fc8c747f))
* **deps:** update dependency aquasecurity/tfsec to v1.28.9 ([#46](https://github.com/ppat/coder/issues/46)) ([475675f](https://github.com/ppat/coder/commit/475675fb9132e333c93f6ea393ded75ccc61b3aa))

## [1.1.1](https://github.com/ppat/coder/compare/v1.1.0...v1.1.1) (2024-06-24)

### 🐛 Enhancements + Bug Fixes

* fix issue where node, terraform and golang sdk were not available ([#42](https://github.com/ppat/coder/issues/42)) ([1bac177](https://github.com/ppat/coder/commit/1bac177f3f2279f232adf2237bf19f8a8b23980f))

## [1.1.0](https://github.com/ppat/coder/compare/v1.0.1...v1.1.0) (2024-06-24)

### ✨ Features

* add minio-cli to coder image ([#39](https://github.com/ppat/coder/issues/39)) ([73e138b](https://github.com/ppat/coder/commit/73e138b8d499b1c5e3e328a994237b92b0a355e7))
* multi-arch builds for coder workspace images ([#40](https://github.com/ppat/coder/issues/40)) ([4c0ef3f](https://github.com/ppat/coder/commit/4c0ef3f329c2b0dafca432d8ca27abf434fc58be))

### 🐛 Enhancements + Bug Fixes

* fix workspace image build for arm64 ([#41](https://github.com/ppat/coder/issues/41)) ([492c303](https://github.com/ppat/coder/commit/492c3033272437faaaa40ef40372a77083e619e9))

### 📌 Dependencies

* **deps:** pin dependencies ([#37](https://github.com/ppat/coder/issues/37)) ([a7b112c](https://github.com/ppat/coder/commit/a7b112c246ac62b5089ad068100d41a7dfa52aaf))
* **deps:** update ghcr.io/coder/coder docker tag to v2.12.2 ([#30](https://github.com/ppat/coder/issues/30)) ([aeb4fb7](https://github.com/ppat/coder/commit/aeb4fb772a7a21f75bbe11a2a5d203297c8486dc))
* **deps:** update github-action dependencies (major) ([#38](https://github.com/ppat/coder/issues/38)) ([9b89b84](https://github.com/ppat/coder/commit/9b89b844eb8226fe14a322103e110df290da4507))

## [1.0.1](https://github.com/ppat/coder/compare/v1.0.0...v1.0.1) (2024-06-22)

### 🐛 Enhancements + Bug Fixes

* remove debug env variable as it results in extraneous output from kubectl ([#31](https://github.com/ppat/coder/issues/31)) ([5e5605a](https://github.com/ppat/coder/commit/5e5605a37abb536f0dbf4d7ef7427703e8abab15))
* **deps:** update dependency renovate to v37.406.2 ([#27](https://github.com/ppat/coder/issues/27)) ([854f87f](https://github.com/ppat/coder/commit/854f87f6a5024d4b53584c4940b94bcc040f8ed7))
* **deps:** update npm major dependencies (major) ([#33](https://github.com/ppat/coder/issues/33)) ([bad6f50](https://github.com/ppat/coder/commit/bad6f500d8e002d92e9b23c5556f145345054d3f))

### ⚙️ Other

* add release notes link during template publish ([#16](https://github.com/ppat/coder/issues/16)) ([b4c444b](https://github.com/ppat/coder/commit/b4c444b9e80ef3591f4e18aecce65df8deccd6d0))
* gate action-lint and renovate-lint linting steps to only run if their corresponding files changed ([#32](https://github.com/ppat/coder/issues/32)) ([b5621fc](https://github.com/ppat/coder/commit/b5621fc615b25864de23d2fc7b88caffd1b6c13d))
* test updates to semantic release configuration or versions ([#17](https://github.com/ppat/coder/issues/17)) ([f3d9a0a](https://github.com/ppat/coder/commit/f3d9a0af42fac5ac9cb92002984f105f0e144ffa))


### 📌 Dependencies

* **deps:** pin dependencies ([#21](https://github.com/ppat/coder/issues/21)) ([52460ac](https://github.com/ppat/coder/commit/52460ac862bcc16d3bfa2e23e072db62f6ab24a0))
* **deps:** update dependency ansible-core to v2.16.7 ([#25](https://github.com/ppat/coder/issues/25)) ([169afc3](https://github.com/ppat/coder/commit/169afc3ecd6c39e1f098273e5bfe1fb0252229e9))
* **deps:** update dependency ansible-core to v2.17.0 ([#28](https://github.com/ppat/coder/issues/28)) ([1b5dfff](https://github.com/ppat/coder/commit/1b5dfffea415ae963ec0b218bd08bcd1d968bf00))
* **deps:** update dependency community.docker to v3.10.4 ([#18](https://github.com/ppat/coder/issues/18)) ([693a067](https://github.com/ppat/coder/commit/693a067166a0bcc854d3034451581de2818978f0))
* **deps:** update dependency community.general to v8.6.2 ([#20](https://github.com/ppat/coder/issues/20)) ([9bf12d2](https://github.com/ppat/coder/commit/9bf12d22ef26f31f4040fd45764cb78538b4cdb0))
* **deps:** update dependency kubernetes/kubernetes to v1.30.2 ([#26](https://github.com/ppat/coder/issues/26)) ([d34c1e5](https://github.com/ppat/coder/commit/d34c1e5e7f8d467a8103d2b66659d6212cd9e0fd))
* **deps:** update dependency node to v20.15.0 ([#29](https://github.com/ppat/coder/issues/29)) ([48b308d](https://github.com/ppat/coder/commit/48b308d7ca624c6f49c884cd819efb27a77dd36d))
* **deps:** update galaxy-collection major dependencies (major) ([#23](https://github.com/ppat/coder/issues/23)) ([5ec3c6b](https://github.com/ppat/coder/commit/5ec3c6b708baf3de591cd03816905707f831d430))
* **deps:** update github-release non-major dependencies ([#10](https://github.com/ppat/coder/issues/10)) ([2896cfa](https://github.com/ppat/coder/commit/2896cfab7859061f346e9bc1ccf6d3e1e65faa8e))
* **deps:** update github-release non-major dependencies ([#19](https://github.com/ppat/coder/issues/19)) ([9107163](https://github.com/ppat/coder/commit/9107163f15bc419a3f807cd0a93142f223b3c151))
* **deps:** update npm major dependencies (major) ([#24](https://github.com/ppat/coder/issues/24)) ([b17a66a](https://github.com/ppat/coder/commit/b17a66a36efdf6df30dbac2b82b9320af438fea3))
* **deps:** update python non-major dependencies ([#22](https://github.com/ppat/coder/issues/22)) ([697f789](https://github.com/ppat/coder/commit/697f78942a06a6c259b084e185da04288921ff31))



## 1.0.0 (2024-06-15)


### ✨ Features

* coder workspace image for homelab workspaces ([#1](https://github.com/ppat/coder/issues/1)) ([6238914](https://github.com/ppat/coder/commit/6238914b3bf4bf21233b117c6844234e92b1584b))
* coder workspace template for homelab-workspaces ([#6](https://github.com/ppat/coder/issues/6)) ([d7c8f1d](https://github.com/ppat/coder/commit/d7c8f1db65c9433ba3336fa0cb84d3c148567989))
* release workflow to publish workspace image to registry and template to coder ([#7](https://github.com/ppat/coder/issues/7)) ([db9e5c7](https://github.com/ppat/coder/commit/db9e5c7ff9b5d432057e8174646c394277218ec8))


### 🐛 Enhancements + Bug Fixes

* only release workflow testing runs should publish w/ suffix '-test' ([#15](https://github.com/ppat/coder/issues/15)) ([3ef10e7](https://github.com/ppat/coder/commit/3ef10e7f7d4ac6e7219a25a19f41fb1a2fe12a77))


### 🛠 Improvements

* change the build of workspace image steps ([#12](https://github.com/ppat/coder/issues/12)) ([de1cb72](https://github.com/ppat/coder/commit/de1cb72f7751450f67753acdf225d7d8f99c7350))
* fix testing of release workflow ([#13](https://github.com/ppat/coder/issues/13)) ([a44b67d](https://github.com/ppat/coder/commit/a44b67d25bf5b6ba0312adbe0edbb92a788551ea))


### ⚙️ Other

* add renovate config package rule upgrading ubuntu major versions ([#8](https://github.com/ppat/coder/issues/8)) ([8c19dbe](https://github.com/ppat/coder/commit/8c19dbe0852ed27b03fa8bb44d20060c1c700b91))
* first commit ([e27a8a5](https://github.com/ppat/coder/commit/e27a8a5f325a1678212a38a7d117c93be072bc94))
* fix release workflow by adding missing required file ([#14](https://github.com/ppat/coder/issues/14)) ([29373a7](https://github.com/ppat/coder/commit/29373a7be8b4cc14b0e8e8354dca2e75b17503c0))


### 📌 Dependencies

* **deps:** update github-release non-major dependencies ([#2](https://github.com/ppat/coder/issues/2)) ([a678a1e](https://github.com/ppat/coder/commit/a678a1e21235c45f641faf56b85b2bc3db0ca2b9))
* **deps:** update npm non-major dependencies ([#3](https://github.com/ppat/coder/issues/3)) ([d40e121](https://github.com/ppat/coder/commit/d40e121a4bbb78afaa5aabea6d8df893606df939))
* **deps:** update postgres docker tag to v16 ([#11](https://github.com/ppat/coder/issues/11)) ([0a6b3d4](https://github.com/ppat/coder/commit/0a6b3d4d10bc6d85955e2da2c407a8ec9a91d5c2))
