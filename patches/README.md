# Patches

Aplicados em ordem numérica sobre o upstream pinado (ver `../UPSTREAM.md`).

| Patch | O que faz | Estado |
|---|---|---|
| `0001-maxwell3d-invalidate-texture-data-cache.patch` | Trata os métodos Maxwell `InvalidateTextureDataCache` (0x3DD) e `InvalidateTextureDataCacheNoWfi` (0x4A2) no Maxwell3D, submetendo o trabalho GPU pendente em vez de ignorar o método. Primeiro passo contra o flicker de texto/HUD 2D. | Experimental, não validado em aparelho |

## Patches antigos (pré-reorganização) — auditados

Os 11 payloads base64/zlib do workflow antigo foram decodificados como dados
(sem executar scripts) e auditados em 2026-12-18. Nada malicioso: edição de
texto sobre a árvore reconstruída + verificações. Detalhes, tabela payload a
payload e decisões de manter/descartar em `../docs/AUDITORIA-PAYLOADS.md`.

Resumo: os payloads aplicam sobre a árvore reconstruída (Phase12 +
EmeraldTextureManager), com âncoras que não existem no upstream pinado, então
não são convertíveis literalmente. O que tinha valor está sendo
reimplementado um por um sobre a base limpa: o `invalidateTextureDataCache`
virou o patch 0001; o Flip Y do Fermi2D (âncora preservada no doc de
auditoria) é candidato a patch 0002 com validação em aparelho; observers
passivos, UI cosmética e o ETM em bloco foram descartados com justificativa
no doc.

O build desta estrutura = upstream pinado + patches acima. Ele **não**
contém as mudanças antigas em bloco. Isso é intencional: melhor uma base
limpa e auditável do que reproduzir um estado que ninguém consegue revisar.
