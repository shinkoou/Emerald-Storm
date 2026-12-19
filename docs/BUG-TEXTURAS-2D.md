# Bug: texto/HUD 2D piscando ou ausente (Naruto Storm 4)

## Sintoma

- Texto, legenda, HUD e menus (2D) piscando, oscilando, quebrados ou ausentes.
- O 3D do jogo funciona normalmente.
- Independente de driver e de versão do Skyline/Strato.
- A inversão dos textos já foi corrigida antes (Flip Y); o flicker permaneceu.
  São bugs diferentes: orientação ≠ sincronização.

Por que só o 2D: texturas de cenário/personagem são carregadas uma vez e
ficam estáticas; o atlas de glifos/UI é reescrito todo frame (CPU, DMA, blit
ou render target) e depois amostrado. É exatamente o caminho em que o
gerenciador de texturas do Skyline/Strato é imaturo comparado ao do
yuzu/Ryujinx.

## Causas prováveis (diagnóstico, nesta ordem)

1. **Aliases sem coerência** — `TextureManager::FindOrCreate` pode criar dois
   objetos host para o mesmo endereço guest (views/formatos diferentes) sem
   sincronizar um com o outro; há TODO no código admitindo isso. A escrita
   num alias não aparece no outro → texto pisca/some conforme o alias usado.
2. **Feedback loop RT→sampled só detectado por objeto**, não por endereço
   guest: se RT e textura amostrada são aliases diferentes, o render pass
   não é dividido e o Vulkan lê a imagem enquanto ela é attachment.
3. **`InvalidateTextureDataCache` ausente** no Maxwell3D: o jogo avisa que a
   textura mudou e o emulador ignora. ← primeiro passo implementado
   (`patches/0001-...`, experimental).
4. Agravantes: `SynchronizeHost` desiste se não estiver CPU-dirty;
   `SynchronizeGuest` perde conteúdo em reinterpretação de formato; traps
   com `try_to_lock` + fast-readback hack; barreiras de layout sem access
   masks.

## Plano (um passo por build, testando em aparelho)

1. ✅ Estrutura auditável (upstream pinado + patches legíveis + CI limpo).
2. ✅ Patch 0001: tratar `InvalidateTextureDataCache` (0x3DD/0x4A2).
   Testar flicker + FPS no Storm 4.
3. Instrumentar `FindOrCreate` (log opcional) para confirmar aliases do
   atlas de UI em aparelho.
4. Coerência entre aliases em `FindOrCreate` (sincronizar/marcar replaced).
5. Feedback loop por endereço guest, não por objeto.
6. Não perder conteúdo em `SynchronizeGuest`; barreiras com access masks;
   rever o fast-readback hack para atlas de UI.

Nada disso foi validado em aparelho ainda. Sem NDK/aparelho/jogo no ambiente
de desenvolvimento, cada passo precisa de teste do mantenedor antes de
virar release.
