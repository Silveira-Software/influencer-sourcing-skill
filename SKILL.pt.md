---
name: influencer-sourcing
description: Encontra, pontua e classifica candidatos a influenciadores/criadores do Instagram e TikTok para parcerias de marca. Use quando o usuário pedir para "encontrar influenciadores", "buscar criadores", "pesquisa de influenciadores", "sourcing de criadores", "encontrar criadores UGC", "busca de embaixadores" ou fornecer um briefing de marca pedindo recomendações de criadores. Gerencia scraping via Apify, pontuação com IA via Gemini, geração de outreach personalizado e exportação CSV.
metadata:
  author: mikefutia
  version: 1.0.0
---

# Sourcing de Influenciadores

Encontra, pontua e classifica candidatos a influenciadores/criadores do Instagram e TikTok com base em um briefing de marca.

## Pré-requisitos

Variáveis de ambiente necessárias:
- `APIFY_TOKEN` — chave de API do Apify para scraping de perfis Instagram/TikTok
- `GEMINI_API_KEY` — chave de API do Google Gemini para pontuação com IA e geração de outreach

Instale dependências uma vez:
```bash
pip install requests
```

## Instruções

### Passo 1: Coletar o Briefing da Marca

Peça ao usuário (se ainda não fornecido):
1. **Nicho/palavras-chave** — Que espaço? (ex.: "beleza limpa", "suplementos fitness")
2. **Plataforma** — Instagram, TikTok ou ambos
3. **Faixa de seguidores** — Mín e máx (ex.: 10K-250K)
4. **Taxa mínima de engajamento** — Em porcentagem (ex.: 2,5%)
5. **Número de resultados** — Quantos criadores retornar (10-50)
6. **Contexto da marca** (opcional mas recomendado) — Nome, demográfico alvo, voz/estética, detalhes do produto, objetivos da campanha.

### Passo 2: Buscar Criadores via Apify

Execute o script de sourcing:
```bash
python scripts/source_creators.py \
  --niche "beleza limpa skincare" \
  --platform both \
  --min-followers 10000 \
  --max-followers 250000 \
  --min-engagement 2.0 \
  --max-results 20
```

### Passo 3: Pontuação com IA e Geração de Outreach

Execute o script de pontuação com o contexto do briefing:
```bash
python scripts/score_creators.py \
  --input output/raw_creators.json \
  --brand-name "NomeDaMarca" \
  --brand-context "Descrição da marca e público-alvo" \
  --campaign-goal "Objetivo da campanha"
```

### Passo 4: Exportar para CSV

```bash
python scripts/export_csv.py --input output/scored_creators.json
```

### Passo 5: Apresentar Resultados

Apresente uma tabela classificada com: rank, handle, plataforma, seguidores, engajamento, pontuação de fit, justificativa. Para cada criador top, mostre: resumo completo do perfil, raciocínio da pontuação, DM personalizada de outreach.
