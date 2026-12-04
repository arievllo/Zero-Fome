# Zero Fome — Dashboard Analítico de Marketplace Gastronômico

Solução interativa de Business Intelligence e Análise Exploratória de Dados desenvolvida em Python e Streamlit para apoiar a tomada de decisão executiva de um marketplace global de restaurantes.

* **Aplicação Online (Streamlit Cloud):** [Acessar Dashboard Zero Fome](https://yuric-zerofome.streamlit.app)

---

## 1. Contexto e Objetivo

A **Zero Fome** conecta clientes a restaurantes em diversos países. Para orientar a expansão comercial, a precificação e o controle de qualidade da plataforma, o painel consolida indicadores estratégicos que respondem a quatro frentes principais de negócio:

* **Cobertura e Expansão:** Volume de restaurantes cadastrados, países atendidos e cidades operantes.
* **Desempenho por País:** Comparativo de avaliações médias, volume de avaliações e distribuição de unidades.
* **Desempenho por Cidade:** Identificação de polos com maior concentração de parceiros e oportunidades de crescimento.
* **Análise de Culinárias e Ticket Médio:** Ranking das categorias gastronômicas mais bem avaliadas e custo médio de refeição para duas pessoas.

---

## 2. Principais Insights Extraídos

* **Concentração vs. Dispersão de Preços:** A Inglaterra concentra o maior volume de restaurantes cadastrados na base, enquanto o Brasil apresenta alta variabilidade no ticket médio para duas pessoas entre diferentes praças.
* **Polos Urbanos:** Cidades como **Birmingham** e **Brasília** lideram o volume de registros na plataforma.
* **Qualidade Gastronômica:** As culinárias **BBQ** e **Japanese** figuram entre as mais bem avaliadas pelos usuários do marketplace.

---

## 3. Stack Tecnológica

* **Manipulação e Saneamento de Dados:** `pandas`, `numpy`, `inflection`
* **Visualização de Dados:** `plotly` (`plotly.express`)
* **Geolocalização e Mapas Interativos:** `folium`, `streamlit-folium`
* **Aplicação Web e Interface:** `streamlit`

---

## 4. Estrutura do Repositório

```text
Zero-Fome/
├── Data/                  # Base de dados tratada utilizada pelo painel
├── Pages/                 # Módulos multipágina do Streamlit (Países, Cidades, Culinárias)
├── Src/                   # Scripts auxiliares de limpeza, transformação e métricas
├── main.py                # Ponto de entrada da aplicação (Visão Geral)
├── requirements.txt       # Dependências do projeto
└── README.md              # Documentação do projeto
