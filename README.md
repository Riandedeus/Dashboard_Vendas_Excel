# 📊 Sales Dashboard

Este projeto é um **Dashboard de Vendas Interativo** desenvolvido em Excel, focado na análise de indicadores-chave de desempenho (KPIs) para suporte à tomada de decisão estratégica. O projeto utiliza uma arquitetura separada por camadas para garantir escalabilidade e fácil manutenção.

---

## 🏗️ Arquitetura do Projeto

O arquivo foi estruturado seguindo as melhores práticas de design de planilhas:

* **`D̳ashboard`**: A camada de apresentação. Contém os gráficos, segmentadores de dados (filtros) e os principais indicadores visuais.
* **`C̳álculos`**: A camada de inteligência. Onde os dados brutos são transformados em tabelas dinâmicas e fórmulas de resumo que alimentam o visual.
* **`B̳ases`**: A camada de dados. Contém o histórico bruto de vendas, cadastros de produtos, clientes e vendedores.
* **`A̳ssets`**: A camada de design. Armazena elementos visuais, ícones, paleta de cores e configurações de interface que compõem a identidade visual do dashboard.

---

## 📈 Indicadores Analisados (KPIs)

O painel foi projetado para responder perguntas críticas de negócio, como:

1. **Faturamento Total:** Valor bruto acumulado no período selecionado.
2. **Volume de Vendas:** Quantidade de itens ou pedidos realizados.
3. **Ticket Médio:** Valor médio gasto por venda.
4. **Desempenho por Categoria/Vendedor:** Comparativo de performance entre diferentes segmentos ou membros da equipe.
5. **Tendência Temporal:** Evolução mensal das vendas para identificação de sazonalidade.

---

## 🛠️ Funcionalidades e Recursos

* **Filtros Dinâmicos (Slicers):** Permite filtrar todo o relatório por Data, Região, Categoria ou Vendedor com apenas um clique.
* **Atualização de Dados:** Estrutura pronta para receber novos dados na aba `Bases` e atualizar todos os gráficos automaticamente (Dados > Atualizar Tudo).
* **Design Clean:** Interface focada em experiência do usuário (UX), evitando poluição visual e destacando o que realmente importa.

---

## 📋 Requisitos

* Microsoft Excel 2013 ou superior (Recomendado Office 2019/365 para suporte total a segmentadores).
* Resolução de tela sugerida: 1920x1080 (Full HD).

---

---

**Dica Extra:** Se você planeja compartilhar esse projeto em um portfólio, seria interessante adicionar um print da tela do Dashboard para que as pessoas vejam o design que você criou na aba `Dashboard`! 🚀
