# Datazo · Fluxo de conteúdo para clientes

O [fluxo de prompts](prompts/README.md) organiza briefing, marca, pesquisa, planejamento, produção, revisão e resultados. Use os prompts correspondentes às peças de cada campanha.

O [modelo de cliente](clients/_template/brief.md) reúne o briefing, as diretrizes de marca e o briefing de campanha. Use uma cópia local para cada cliente e registre no briefing as pastas e os arquivos editáveis no Canva.

| Pasta local | Conteúdo |
| --- | --- |
| `clients/<cliente>/brand/` | Diretrizes e arquivos aprovados da marca |
| `clients/<cliente>/campaigns/AAAA-MM-tema/` | Plano, copy, links dos designs, mídia, arquivos editáveis e exports |
| `clients/<cliente>/research/AAAA-MM-DD/` | Relatório de tendências e referências, quando houver |

As skills `$datazo-create-client-content` e `$datazo-creative-trend-research` dão suporte aos prompts no Codex. Este repositório público guarda os prompts e modelos em branco. Mantenha os arquivos dos clientes no espaço de trabalho autorizado.
