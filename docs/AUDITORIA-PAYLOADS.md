# Auditoria dos payloads antigos (pré-reorganização)

Data: 2026-12-18. Autorização específica do mantenedor, após explicação do
risco: "Autorizo decodificar os payloads antigos como dados, sem executar
scripts". Método: os 11 payloads base64/zlib do workflow antigo
(`bootstrap-build.yml`, v0.2.45 Action126) foram decodificados para texto e
inspecionados como dados. **Nenhum script foi executado.**

## Veredito de segurança

Nada malicioso encontrado nos 11 payloads de topo: sem rede, sem subprocesso,
sem download, sem apagar arquivos. São scripts Python de edição de texto
(`replace`/`write_text`) sobre a árvore reconstruída, mais scripts de
verificação (grep/checagens estruturais). Exceções estruturais:

- Payload 01 é um *replay aninhado*: lê o workflow da Phase12 de um commit
  antigo e executa os 4 payloads dele, que por sua vez replayam fases
  anteriores (10/11...). É assim que a árvore "atual" era reconstruída.
- Payload 06 embute 4 arquivos inteiros codificados (`app/build.gradle`,
  `texture_manager.h/.cpp`, doc de auditoria) e os escreve por cima.

Ou seja: o problema nunca foi malware — é auditabilidade. O estado real do
build dependia de uma cadeia de payloads dentro de payloads.

## O que cada payload fazia

| # | Etapa | O que faz |
|---|---|---|
| 01 | Reconstruct Phase12/Action105 | Replay aninhado dos workflows antigos (fases 10–12) para reconstruir a árvore. |
| 02 | Phase13 Renderer Bridge + UI C | EmeraldTextureManager: gerações globais de coerência, `NotifyCpuWrite`, reconciliação de TICs no bind de descritores, invalidação Maxwell adaptativa (`strong-cpu-sync`), UI PT-BR fase C, versionCode 54. |
| 03–04 | Verify/audit Phase13 | Só verificações estruturais. |
| 05 | Phase14 Texture Ecosystem + UI D | ETM vira timeline única de conteúdo/versão (inspirado em Eden/yuzu): ownership de storage, gerações de backing/view, invalidation por registro; UI fase D; versionCode 55. |
| 06 | Structural01 FIX1 | Arquivos inteiros embutidos: identidade passiva de subresource no texture_manager; versionCode 62. |
| 07 | Structural01 FIX2 | Observer passivo de overlap direto na criação de textura (telemetria); versionCode 63. |
| 08 | Structural02 | Observer de coerência por subresource (mip/layer), telemetria; versionCode 64. |
| 09 | Structural02 FIX1 | Hook de observação no caminho real de sample do render pass; versionCode 65. |
| 10 | UI Professional P1 | Layouts/cores novos da interface (XML/Kotlin), sem tocar GPU. |
| 11 | Action126 | Feedback loop: flags Vulkan `VK_PIPELINE_CREATE_*_ATTACHMENT_FEEDBACK_LOOP`, `AddFullBarrier`, ajustes de performance do cache de texturas, UI P2. |

## Por que não viraram patches `.patch` sobre o upstream pinado

Todos os payloads aplicam sobre a árvore **reconstruída** (Phase12+ETM), com
âncoras de texto que **não existem** no upstream Strato pinado
(`ae1566a`). Converter literalmente exigiria replayar a cadeia inteira
(fases 0–12, aninhada em workflows de commits antigos) — exatamente o modelo
opaco que esta reorganização abandona.

Decisão: **descartar a conversão literal** e reimplementar, um por um e como
patches legíveis sobre a base limpa, apenas o que tem valor comprovado:

- ✅ `invalidateTextureDataCache`: já existia na árvore antiga (Phase12/13);
  reimplementado limpo como `patches/0001`.
- ⏳ Flip Y do Fermi2D (corrigiu a inversão dos textos): o código vive na
  cadeia aninhada pré-Phase12. Âncora preservada do audit do workflow:
  `const float esHelperScaleY{dvDy < 0.0f ? -dvDy : dvDy};` em
  `gpu/interconnect/fermi_2d.cpp` — ou seja, magnitude de `dvDy` separada do
  sinal no blit. Reimplementar sobre o upstream pinado é o patch 0002
  candidato, **validando em aparelho** (não copiar às cegas: sem o contexto
  completo, um patch chutado pode inverter o que hoje está certo).
- ⏳ Feedback loop Action126 (flags + barreira completa): conceito válido,
  reimplementar depois do teste do 0001, um passo por build.
- ❌ Observers passivos Structural01/02: telemetria sem efeito no render;
  valor era diagnóstico. Se precisar, instrumentação nova e mínima em
  `FindOrCreate` (log de aliases) substitui melhor.
- ❌ UI PT-BR/Professional: cosmético; pode voltar depois como patch próprio
  de recursos, sem misturar com GPU.
- ❌ EmeraldTextureManager (Phase13/14): reescrita grande e não validada do
  gerenciador; é justamente a área do bug. Não portar em bloco — avançar por
  passos pequenos e testáveis sobre a base limpa.
