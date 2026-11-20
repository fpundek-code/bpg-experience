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
| 1 | ~~Reconectar o Instagram no Metricool~~ Feito em 20/11: Instagram e TikTok `grupo.bpg`, YouTube e Google Meu Negócio conectados | Felipe | OK |
| 2 | Conectar **Facebook (página)** e **LinkedIn (página da empresa)** no Metricool | Felipe | Publicação nessas 2 redes |
| 3 | ~~Confirmar @ dos concorrentes~~ Feito: @exoinvestimentos, @grupopons, @inex.imobiliaria, @calebe_imoveis | OK | OK |
| 4 | ~~Número do CRECI~~ CRECI 12025-J, achado na bio do @grupo.bpg | OK | OK |
| 5 | Logo, cores e fontes da BPG | Felipe | Edição de vídeo |
| 6 | Plano do Metricool tem revisão de equipe? | Felipe | Aprovação dentro do Metricool |
| 7 | WhatsApp Business Platform: número dedicado + Business Manager verificado | Felipe | Aprovação por WhatsApp |
| 8 | Dar acesso do Claude ao repositório GitHub | Felipe | Salvar o projeto na nuvem |

Skills instaladas e revisadas: ver `.claude/skills/README.md`.
