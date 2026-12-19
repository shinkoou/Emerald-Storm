# Emerald-Storm

Fork experimental do Strato/Skyline (emulador de Nintendo Switch para Android,
NCE ARM64 + Vulkan), mantido por Nunes (shinkoou).

## Estrutura auditável (nova)

Este repositório **não** vendora a árvore inteira do emulador. Em vez disso:

- `UPSTREAM.md` — upstream pinado por commit exato.
- `patches/` — patches `.patch` legíveis, numerados, aplicados em ordem sobre
  o upstream pinado. Um patch = uma mudança revisável.
- `.github/workflows/build.yml` — CI legível: faz checkout do upstream
  pinado, aplica os patches em ordem e builda o APK. Sem payloads opacos,
  sem base64, sem ZIP de fontes.
- `docs/` — diagnóstico e plano do bug de texturas 2D.

Regras:

1. Nada de código embutido em base64/zlib ou ZIP. Se não dá para ler no diff,
   não entra.
2. Patch novo entra separado, com cabeçalho explicando o quê, por quê e como
   testar. Fix experimental é marcado como experimental.
3. Releases só após revisão do mantenedor.

## Estado do bug principal (Naruto Storm 4)

Sintoma: texto/HUD/legenda (2D) piscando, oscilando ou ausente; o 3D funciona
normalmente. Independente de driver e de versão do Skyline. A inversão dos
textos já foi corrigida antes (Flip Y); o flicker é outro bug.

Diagnóstico (detalhes em `docs/BUG-TEXTURAS-2D.md`): incoerência do
gerenciador de texturas herdado do Skyline/Strato — aliases host do mesmo
endereço guest sem sincronização, feedback loop render-target→sampled não
detectado entre aliases e ausência do método Maxwell
`InvalidateTextureDataCache`.

Primeiro passo implementado como patch experimental separado:
`patches/0001-maxwell3d-invalidate-texture-data-cache.patch`.
**Não validado em aparelho ainda.**

## Como buildar

Via CI: disparar o workflow `build.yml` manualmente (workflow_dispatch).

Localmente (resumo): clonar o upstream no commit pinado em `UPSTREAM.md`,
aplicar `patches/*.patch` em ordem com `git apply`, e buildar com o Gradle
do próprio upstream (Java 17 + Android SDK/NDK conforme o upstream pede).

## Licença

O upstream Strato/Skyline é MPL-2.0 (arquivos com
`SPDX-License-Identifier: MPL-2.0`); partes mais novas do Strato podem ser
GPL-3.0 — conferir o arquivo de licença do commit pinado antes de
redistribuir. Os patches deste repositório seguem a licença dos arquivos que
modificam. Nenhum código do yuzu (GPL-3.0-or-later) foi copiado; referências
ao yuzu são apenas conceituais (nome/semântica de registro de hardware).
