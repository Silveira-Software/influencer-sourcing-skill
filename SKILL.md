---
name: influencer-sourcing
description: Encontra, pontua e classifica candidatos a influenciadores/criadores do Instagram e TikTok para parcerias de marca. Use quando o usuário pedir para "encontrar influenciadores", "buscar criadores", "pesquisa de influenciadores", "sourcing de criadores", "encontrar criadores UGC", "busca de embaixadores" ou fornecer um briefing de marca pedindo recomendações de criadores. Gerencia scraping via Apify, pontuação com IA via Gemini, geração de outreach personalizado e exportação CSV.
metadata:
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

1. **Nicho/palavras-chave** — Que espaço? (ex.: "beleza limpa", "suplementos fitness", "comida para pets")
2. **Plataforma** — Instagram, TikTok ou ambos
3. **Faixa de seguidores** — Mín e máx (ex.: 10K-250K)
4. **Taxa mínima de engajamento** — Em porcentagem (ex.: 2,5%)
5. **Número de resultados** — Quantos criadores retornar (10-50)
6. **Contexto da marca** (opcional mas recomendado) — Nome, demográfico alvo, voz/estética, detalhes do produto, objetivos da campanha. Quanto mais contexto, melhor a pontuação com IA e as mensagens de outreach.

Se o usuário der um briefing vago como "encontre influenciadores de beleza no TikTok", preencha com padrões razoáveis:
- Seguidores: 10.000 - 250.000
- Engajamento mín: 2,0%
- Resultados: 20
- Plataforma: o que foi especificado, ou "ambos"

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

Este script:
- **TikTok**: Usa atores Apify para encontrar criadores postando sobre o nicho. Extrai autores únicos com contagens de seguidores, engajamento, bios.
- **Instagram**: Usa atores Apify para encontrar criadores postando hashtags relevantes, depois obtém dados completos do perfil (seguidores, engajamento, bios, posts recentes).
- Filtra por faixa de seguidores e taxa mínima de engajamento.
- Saída: arquivo JSON em `output/raw_creators.json`.

Saída esperada: um array JSON de objetos de criadores com handle, plataforma, seguidores, taxa de engajamento, bio, URL do perfil, URL do avatar e link de conteúdo de amostra.

Se o script retornar menos resultados que o solicitado, informe o usuário e explique que buscas específicas de nicho podem retornar menos candidatos. Ofereça ampliar a busca (faixa de seguidores mais ampla, engajamento mínimo mais baixo, ou palavras-chave adicionais).

### Passo 3: Pontuação com IA e Geração de Outreach

Execute o script de pontuação com o contexto do briefing:

```bash
python scripts/score_creators.py \
  --input output/raw_creators.json \
  --brand-name "NomeDaMarca" \
  --brand-context "Marca de suplementos de beleza limpa direcionada para mulheres 25-40. Posicionamento premium, focado em bem-estar. Procurando criadores que discutam autenticamente rotinas de skincare, bem-estar e vida limpa." \
  --campaign-goal "Seeding de produto para lançamento de novo suplemento de colágeno"
```

Este script:
- Envia perfis de criadores para Gemini em lotes
- Gemini pontua o fit de nicho de cada criador (1-10) com base no briefing
- Gera uma DM de outreach personalizada para cada criador referenciando seu conteúdo/bio real
- Saída: `output/scored_creators.json`

### Passo 4: Apresentar Resultados

Exiba os criadores pontuados como uma tabela classificada (ordenada por pontuação de fit de nicho, descendente):

| Rank | Handle | Plataforma | Seguidores | Engajamento | Fit de Nicho | Perfil |
|------|--------|-----------|-----------|------------|-----------|---------|
| 1 | @exemplo | TikTok | 85.9K | 4.2% | 9/10 | [link] |

Para cada criador, também mostre:
- **Resumo da bio** (primeiros 100 caracteres)
- **DM de outreach sugerida**

### Passo 5: Exportar

Execute o script de exportação para gerar um CSV:

```bash
python scripts/export_csv.py --input output/scored_creators.json --output output/influencer_report.csv
```

O CSV inclui: rank, handle, plataforma, display_name, follower_count, engagement_rate, niche_fit_score, bio, profile_url, sample_content_link, outreach_message.

Informe ao usuário onde o arquivo foi salvo.

## Exemplos

### Exemplo 1: Busca Rápida no TikTok
Usuário diz: "Encontre 15 criadores TikTok no espaço fitness, 50K-500K seguidores"

Ações:
1. Defina padrões: engajamento mín 2,0%, plataforma TikTok
2. Execute source_creators.py com --niche "fitness" --platform tiktok --min-followers 50000 --max-followers 500000 --max-results 15
3. Execute score_creators.py com contexto de marca fitness genérico
4. Apresente tabela classificada
5. Exporte CSV

### Exemplo 2: Briefing Completo
Usuário diz: "Preciso de influenciadores para uma marca de beleza. Estamos lançando um novo hidratante matificante. Procurando criadores de beleza limpa no Instagram e TikTok, 10K-100K seguidores, pelo menos 3% de engajamento. Encontre 30 candidatos."

Ações:
1. Execute source_creators.py com --niche "beleza limpa maquiagem skincare" --platform both --min-followers 10000 --max-followers 100000 --min-engagement 3.0 --max-results 30
2. Execute score_creators.py com contexto completo da marca, lançamento de hidratante, posicionamento de beleza limpa
3. Apresente tabela classificada com DMs de outreach
4. Exporte CSV

## Resolução de Problemas

### Erro: Ator Apify falhou
Causa: ID de ator inválido ou problema com token de API.
Solução: Verifique se APIFY_TOKEN está definido. Verifique o dashboard Apify para status da conta.

### Erro: Poucos ou nenhum resultado retornado
Causa: Nicho muito específico, faixa de seguidores muito estreita ou limite de engajamento muito alto.
Solução: Amplie a busca — tente faixa de seguidores mais ampla, engajamento mínimo mais baixo ou palavras-chave mais gerais.

### Erro: Falha na pontuação Gemini
Causa: Chave de API inválida ou rate limiting.
Solução: Verifique se GEMINI_API_KEY está definida. Se rate limited, o script tenta novamente automaticamente com backoff.
