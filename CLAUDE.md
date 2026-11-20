# BPG Experience: automação de redes sociais

Sistema de 6 agentes que pesquisa, cria, edita, aprova e publica conteúdo da BPG nas redes sociais. Fase 1: só a marca BPG, para validar o modelo antes de levar para outras marcas.

## Regra de ouro

**Nada é publicado sem aprovação do Felipe.** O agente de publicação só agenda posts com status `APROVADO` no arquivo de pauta. Sem exceção, nem "só esse".

## Onde está cada coisa

| Arquivo | Conteúdo |
|---|---|
| `bpg/marca.md` | Posicionamento, público, tom de voz, regras de compliance |
| `bpg/concorrentes.md` | Perfis monitorados e o que observar |
| `bpg/operacao.md` | Frequência, redes, formatos, horários, fluxo de aprovação |
| `.claude/agents/` | Os 6 agentes |
| `.claude/skills/ciclo-diario/` | Orquestrador: roda o ciclo completo |
| `conteudo/AAAA-MM-DD/` | Saída de cada ciclo (pesquisa, roteiros, vídeos, pauta) |
| `gravacoes/` | Vídeos brutos gravados em lote pelo Felipe |

## Ciclo

1. `pesquisador` → `conteudo/<data>/pesquisa.md`
2. `analista-concorrentes` → `conteudo/<data>/concorrentes.md`
3. `roteirista` → `conteudo/<data>/roteiros.md` (e pedidos de gravação)
4. `editor-video` → vídeos finais em `conteudo/<data>/videos/`
5. `aprovacao` → `conteudo/<data>/pauta.md` + aviso ao Felipe
6. `publicador` → agenda no Metricool só o que estiver `APROVADO`

## Ferramentas

- **Metricool** (marca `grupo.bpg`, blogId `7411749`, fuso `America/Sao_Paulo`): agendamento, melhor horário, métricas.
- **vidIQ**: tendências e outliers de Instagram, TikTok e YouTube; perfis de concorrentes.
- **Descript**: cortes, remoção de vícios de linguagem, legendas.
- **HyperFrames** (skills locais): vinhetas, legendas animadas, cartelas com preço e dados.
- **ElevenLabs / HeyGen**: só se o Felipe liberar avatar ou voz sintética. Padrão é vídeo gravado por ele.

## Estilo de escrita

Português brasileiro, tom do Felipe: direto, seguro, consultivo. Nunca usar travessão. Nada de clichê de corretor ("oportunidade imperdível", "não perca", "sonho da casa própria").
