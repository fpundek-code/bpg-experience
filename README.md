# BPG Experience

Automação de redes sociais da BPG com 6 agentes de IA. Fase 1: validar com a marca BPG em Porto Belo.

```
                 ┌──────────────────────┐
                 │  ciclo-diario        │  orquestrador
                 └──────────┬───────────┘
   1 pesquisador ──┐        │
                   ├──> 3 roteirista ──> [Felipe grava em lote] ──> 4 editor-video
   2 analista ─────┘                                                     │
     concorrentes                                                        v
                         6 publicador <── APROVADO <── 5 aprovacao <─────┘
                         (Metricool)          (Felipe)
```

Como usar: peça "roda o ciclo", "lote 30" ou "publica o que aprovei".

## Pendências para ligar tudo

| # | O quê | Quem | Bloqueia |
|---|---|---|---|
| 1 | **Reconectar o Instagram no Metricool.** A marca `grupo.bpg` está ligada a `@evelynbertoldoimoveis`; precisa ser `@grupo.bpg`. O publicador está travado até isso mudar. | Felipe | Publicação |
| 2 | Conectar TikTok, YouTube, LinkedIn (página) e Facebook (página) na marca `grupo.bpg` do Metricool | Felipe | Publicação |
| 3 | Confirmar @ da Exo Investimentos e do Grupo Pons (busca pública não achou) | Felipe | Análise de concorrentes |
| 4 | Número do CRECI-SC da BPG | Felipe | Qualquer post de oferta |
| 5 | Logo, cores e fontes da BPG | Felipe | Edição de vídeo |
| 6 | Plano do Metricool tem revisão de equipe? | Felipe | Aprovação dentro do Metricool |
| 7 | WhatsApp Business Platform: número dedicado + Business Manager verificado | Felipe | Aprovação por WhatsApp |
| 8 | Dar acesso do Claude ao repositório GitHub | Felipe | Salvar o projeto na nuvem |

Skills instaladas e revisadas: ver `.claude/skills/README.md`.
