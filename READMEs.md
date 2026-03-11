#Estudos: Inteligência Artificial Aplicada ao Varejo

> Projeto prático desenvolvido para o desafio da DIO — uso do NotebookLM como ferramenta de aprendizagem ativa sobre IA no setor varejista.

## Contexto e Objetivos

### Tema Escolhido
inteligência Artificial aplicada ao Varejo (RetailTech)

O varejo está passando por uma transformação acelerada impulsionada pela IA. Ferramentas como sistemas de recomendação, análise preditiva de estoque, caixas inteligentes e atendimento automatizado estão redefinindo a experiência do consumidor e a eficiência operacional das empresas.

### Objetivos de Estudo
- Compreender os principais casos de uso de IA no varejo moderno
- Entender como funcionam sistemas de recomendação e análise preditiva
- Identificar os desafios éticos e técnicos da adoção de IA no setor
- Construir vocabulário técnico sólido sobre o tema
- Criar prompts reutilizáveis para revisões futuras

---

## Curadoria de Fontes

As fontes abaixo foram selecionadas por relevância, confiabilidade e disponibilidade aberta, e utilizadas como base no NotebookLM:

| # | Título | Tipo | Link |
|---|--------|------|------|
| 1 | AI in Retail – McKinsey Global Institute | Artigo/Relatório PDF | (https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) |
| 2 | Artificial Intelligence for Retail: An Overview – OECD | Relatório aberto | (https://www.oecd.org/digital/artificial-intelligence/) |
| 3 | Machine Learning for Retail Demand Forecasting – arXiv | Paper científico | (https://arxiv.org/abs/2008.09545) |
| 4 | Recommendation Systems: Principles, Methods and Evaluation – ElSevier | Artigo acadêmico | (https://www.sciencedirect.com/science/article/pii/S1110866515000341) |
| 5 | Google Cloud – Retail AI Solutions Overview | Documentação técnica | (https://cloud.google.com/solutions/retail) |

> Todas as fontes foram enviadas ao NotebookLM em formato PDF ou como links diretos para leitura e análise.

---

## Engenharia de Prompts e "Cicatrizes"

### Prompts Iniciais (Exploração)

Prompt 1 — Visão Geral:
> *"Com base nas fontes carregadas, quais são os principais casos de uso de IA no varejo? Liste com exemplos reais."*

Resposta obtida: O NotebookLM listou 7 casos de uso com citações diretas dos documentos: recomendação de produtos, previsão de demanda, precificação dinâmica, detecção de fraude, atendimento via chatbot, gestão de estoque e análise de sentimento do cliente.

Funcionou bem: Respostas bem referenciadas, com indicação das fontes.

---

Prompt 2 — Aprofundamento técnico:
>"Explique como funcionam os sistemas de recomendação colaborativa mencionados nas fontes. Quais são as limitações técnicas mais citadas?"

Resposta obtida: Boa explicação sobre filtragem colaborativa e baseada em conteúdo, com menção ao "cold start problem" e escalabilidade.

Dificuldade encontrada: A resposta foi longa e pouco estruturada. Precisei reformular:

>"Reformule a explicação anterior em tópicos: 1) Como funciona, 2) Vantagens, 3) Limitações."

Lição aprendida: Pedir estrutura explícita desde o início economiza tempo de refinamento.

---

Prompt 3 — Geração de glossário:
>"Com base nas fontes, crie um glossário com os 10 termos técnicos mais importantes sobre IA no varejo, com definições simples."

Resposta obtida: Glossário bem formatado e preciso. Essa foi a melhor resposta da sessão.

Funcionou muito bem: O NotebookLM é excelente para síntese de glossários.

---

Prompt 4 — Desafio ético:
"Quais são os principais riscos éticos do uso de IA no varejo mencionados nas fontes? Como as empresas estão respondendo a esses desafios?"

Problema: Apenas 2 das 5 fontes tinham conteúdo sobre ética. A resposta foi superficial.

Solução: Adicionei um novo documento (relatório OECD sobre ética em IA) e repeti o prompt.

Lição aprendida: A qualidade da resposta depende diretamente da qualidade e do tanto de abrangência das fontes.

---

Prompt 5 — Resumo para revisão:
"Crie um resumo de estudo com os pontos mais importantes de todas as fontes, organizado por subtema, para eu revisar em 10 minutos."

Resposta obtida: Resumo excelente, dividido em 4 blocos temáticos com bullet points. Salvei como entrega final (ver abaixo).

---

## Entrega Final

### 1. Resumos Estruturados

#### IA no Varejo: Panorama Geral
A Inteligência Artificial está transformando o varejo em múltiplas frentes. As principais aplicações incluem sistemas de recomendação personalizada (responsáveis por até 35% das receitas do e-commerce, segundo McKinsey), previsão de demanda com machine learning, precificação dinâmica em tempo real e automação de atendimento ao cliente via NLP.

#### Sistemas de Recomendação
Funcionam principalmente por dois métodos:
- Filtragem Colaborativa: Recomenda com base no comportamento de usuários similares
- Filtragem Baseada em Conteúdo: Recomenda com base nas características dos itens consumidos anteriormente

Principais limitações: cold start problem (usuários novos sem histórico), escalabilidade e bolha de filtro.

#### Previsão de Demanda e Gestão de Estoque
Modelos de ML (LSTM, XGBoost, Prophet) são amplamente usados para prever demanda com base em histórico de vendas, sazonalidade, clima e eventos externos. Reduzem rupturas de estoque e desperdício.

#### Desafios Éticos
Os principais pontos de atenção incluem: viés algorítmico em sistemas de preço e crédito, privacidade de dados de consumidores, falta de transparência nos modelos (caixa-preta) e impacto no emprego no setor.

---

### 2. Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| Machine Learning (ML) | Subcampo da IA onde sistemas aprendem padrões a partir de dados sem serem explicitamente programados |
| Filtragem Colaborativa | Técnica de recomendação baseada no comportamento coletivo de usuários similares |
| Cold Start Problem | Dificuldade de fazer recomendações para novos usuários/produtos sem histórico |
| NLP (Processamento de Linguagem Natural) | Capacidade da IA de entender e gerar linguagem humana |
| Previsão de Demanda | Uso de modelos preditivos para estimar a quantidade futura de vendas |
| Precificação Dinâmica | Ajuste automático de preços em tempo real com base em oferta, demanda e concorrência |
| Viés Algorítmico | Quando um modelo de IA replica ou amplifica preconceitos presentes nos dados de treinamento |
| LSTM | Tipo de rede neural recorrente, eficaz para dados sequenciais como séries temporais de vendas |
| Chatbot | Sistema de diálogo automatizado, usado em atendimento ao cliente no varejo |
| Retailtech | Termo que designa o uso de tecnologia avançada (incluindo IA) no setor varejista |

---

### 3. Prompts Reutilizáveis para Revisão Futura

```
# REVISÃO RÁPIDA
"Faça um quiz com 5 perguntas sobre [tema] com base nas fontes carregadas."

# APROFUNDAMENTO
"Explique o conceito de [termo] com um exemplo prático do varejo, em linguagem simples."

# COMPARAÇÃO
"Compare as abordagens de [empresa/método A] e [empresa/método B] descritas nas fontes."

# IDENTIFICAÇÃO DE LACUNAS
"O que as fontes não cobrem sobre [tema]? Quais aspectos ficaram em aberto?"

# APLICAÇÃO PRÁTICA
"Como um pequeno varejista poderia aplicar [conceito] com recursos limitados?"

# SÍNTESE PARA APRESENTAÇÃO
"Crie 5 bullet points sobre [tema] que eu possa usar em uma apresentação executiva."

# GLOSSÁRIO SOB DEMANDA
"Liste os 5 termos técnicos mais importantes de XXXXXXXXX (subtema) com definições de até 2 linhas."
```

---

##Ferramentas Utilizadas

- [NotebookLM](https://notebooklm.google.com/) — Curadoria, análise e síntese das fontes
- GitHub — Documentação e portfólio do projeto
- Claude (Anthropic) — Apoio na estruturação do miniguia e revisão de conceitos

---

## Conclusões e Aprendizados

1. NotebookLM é mais eficaz com fontes diversificadas — quanto mais ângulos cobertos pelas fontes, mais ricas são as respostas
2. Prompts estruturados > prompts vagos — pedir formato explícito (tópicos, tabelas, glossários) melhora muito a qualidade da saída
3. IA é uma ferramenta de validação, não de substituição — o pensamento crítico do estudante é insubstituível
4. Documentar erros e ajustes é tão valioso quanto documentar acertos — as "cicatrizes" mostram maturidade no uso da ferramenta

