# Skills instaladas

Todas revisadas antes da instalação (código lido, rede e scripts auditados). Copiadas direto do GitHub, sem rodar `npx skills`.

| Skill | Origem | Commit | Observação |
|---|---|---|---|
| find-skills | vercel-labs/skills | 57217cf | Só instruções |
| grill-me | mattpocock/skills | abeeaf9 | Atalho para `grilling` |
| grilling | mattpocock/skills | abeeaf9 | Dependência do grill-me |
| frontend-design | anthropics/skills | e4bb5d9 | Só instruções |
| hyperframes | heygen-com/hyperframes | 468ab90 | Roda o CLI via `npx hyperframes` |
| hyperframes-cli | heygen-com/hyperframes | 468ab90 | Dependência |
| hyperframes-registry | heygen-com/hyperframes | 468ab90 | Dependência |
| media-use | heygen-com/hyperframes | 468ab90 | Dependência (voz, música, avatar) |

**Não instalada:** agent-browser (vercel-labs). A skill é só um atalho para um binário externo em Rust que baixa o próprio Chrome. O ambiente já tem Playwright + browser-use cobrindo a mesma função.

**Privacidade:** a família hyperframes envia telemetria ao PostHog. Desligada em `.claude/settings.json` (`HYPERFRAMES_NO_TELEMETRY=1`, `DO_NOT_TRACK=1`).
