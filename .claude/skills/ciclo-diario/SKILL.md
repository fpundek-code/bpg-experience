---
name: ciclo-diario
description: Orquestrador da automação de redes da BPG. Roda o ciclo de conteúdo com os 6 agentes (pesquisa, concorrentes, roteiro, edição, aprovação, publicação). Use quando o Felipe pedir "roda o ciclo", "pauta de hoje", "lote de roteiros" ou "publica o que aprovei".
---

# Ciclo diário BPG

Data do ciclo: hoje, formato `AAAA-MM-DD`, fuso America/Sao_Paulo. Pasta: `conteudo/<data>/`.

## Modos

**`ciclo` (padrão):** pesquisa até a aprovação. **Executar, não relatar:** os relatórios de pesquisa e concorrentes são internos. O Felipe não lê relatório; ele recebe só a pauta pronta, já ajustada ao que está em alta.
1. Rode em paralelo `pesquisador` (com o Radar de todas as plataformas) e `analista-concorrentes`.
2. Rode `roteirista` aplicando o Radar direto na pauta do dia:
   - **Peça do dia (sem gravação):** reage à tendência no mesmo dia (carrossel ou imagem sobre o tema quente, no formato que está performando).
   - **Vídeo do dia:** escolha, entre os roteiros já gravados (Drive, pasta Prontos) ou do lote, o que mais conversa com a tendência; reescreva legenda, título e capa para surfar o tema; sugira áudio em alta quando couber.
   - **Tendência forte sem vídeo gravado:** escreva o roteiro novo e coloque no topo da fila da próxima gravação.
   Na pauta, cada post leva uma linha curta "Por que hoje: <sinal + métrica>".
3. Se houver gravação para o roteiro, rode `editor-video`.
4. Rode `aprovacao`. Pare aqui e espere o Felipe.

**`lote N`:** `pesquisador` + `analista-concorrentes`, depois `roteirista` em modo lote com N roteiros e o roteiro de gravação. Para em `RASCUNHO` para o Felipe revisar antes de gravar.

**`editar`:** `editor-video` em tudo que estiver em `gravacoes/` sem vídeo final, depois `aprovacao`.

**`publicar`:** `publicador` para todos os posts `APROVADO` em qualquer pauta.

**`metricas`:** `publicador` só na etapa de métricas.

## Regras do orquestrador

- Entre etapas, confira que o arquivo de saída existe e não está vazio. Se uma etapa falhar, pare e diga ao Felipe qual e por quê.
- Nunca pule a etapa de aprovação, nem no modo automático agendado.
- Resposta final ao Felipe: curta, numerada, pensada para leitura no celular. O que foi feito, o que precisa da decisão dele, próximo passo.
