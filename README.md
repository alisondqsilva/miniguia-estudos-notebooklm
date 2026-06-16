# 📘 Miniguia de Estudos: Gestão de Estoque e Logística com NotebookLM

## 🎯 Contexto e Objetivos
Este repositório foi criado como parte de um desafio de projeto na DIO. O objetivo principal é utilizar o **NotebookLM** como uma ferramenta de aprendizagem ativa para aprofundar conhecimentos em **Gestão de Estoque e Logística Inteligente**, focando em como sistemas ERP (como TOTVS) e metodologias ágeis (como Kanban/Trello) otimizam a cadeia de suprimentos moderna.

**Objetivos de Estudo:**
* Compreender as melhores práticas de inventário e acurácia de estoque.
* Analisar o impacto da digitalização e automação nos processos de recebimento e expedição.
* Criar uma base de conhecimento confiável usando IA para consultas rápidas no dia a dia operacional.

---

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM e garantir respostas precisas e sem alucinações, foram selecionadas as seguintes fontes públicas e artigos técnicos:

1. **Artigo 1:** *Introdução à Logística Empresarial e Gestão de Estoques* (Exemplo de link ou PDF público)
2. **Artigo 2:** *O Papel dos Sistemas WMS e ERP (TOTVS) na Acurácia de Inventários* (Referência teórica/prática)
3. **Artigo 3:** *Metodologia Kanban aplicada ao Fluxo de Materiais* (Guia de organização visual de processos)

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Documentação dos testes realizados dentro do NotebookLM para extrair o melhor conhecimento das fontes inseridas.

### Tentativa 1: Prompt Genérico
* **Prompt enviado:** `Me explica como melhorar o estoque.`
* **Resultado:** A IA trouxe uma resposta muito ampla, misturando comércio eletrônico com grandes centros de distribuição, sem focar na realidade de conferência física.
* **Cicatriz/Ajuste:** Fontes amplas exigem prompts mais direcionados ao contexto que você quer resolver.

### Tentativa 2: Prompt Estruturado (Sucesso)
* **Prompt enviado:** `Com base nos documentos inseridos, quais são os 3 principais pontos de atenção durante a conferência física no recebimento de mercadorias para evitar divergências com a nota fiscal? Defina em tópicos curtos.`
* **Resultado:** A IA utilizou os trechos exatos do Artigo 2 e 3, destacando: conferência cega, validação de volumetria e registro imediato de avarias no sistema.

> 💡 **Lição aprendida:** O NotebookLM brilha quando você restringe o escopo dele ("com base nos documentos inseridos") e pede formatos específicos (tópicos, tabelas, resumos).

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumo Estruturado: O Fluxo do Estoque Eficiente
A eficiência de um almoxarifado ou centro de distribuição baseia-se em três pilares extraídos das fontes:
* **Entrada Rígida:** A conferência de materiais é a primeira linha de defesa contra erros de inventário. Divergências de XML de nota fiscal vs. físico geram gargalos em toda a cadeia.
* **Organização Visual e Sistêmica:** O uso de ferramentas visuais (como o modelo Kanban) aliado ao registro em sistemas ERP garante o fluxo *First In, First Out* (FIFO/PEPS), evitando obsolescência.
* **Auditoria Contínua:** Inventários cíclicos (diários ou semanais) são mais eficientes do que grandes inventários anuais para manter a acurácia acima de 95%.

### 2. Glossário de Conceitos-Chave
* **Acurácia de Estoque:** O grau de confiabilidade entre o saldo físico na prateleira e o saldo registrado no sistema (ERP).
* **Conferência Cega:** Processo onde o estoquista conta as mercadorias sem saber a quantidade exata descrita na nota fiscal, evitando vícios ou contagens "por aproximação".
* **ERP (Enterprise Resource Planning):** Sistema de gestão integrado que centraliza as informações de compras, estoque, faturamento e financeiro (Ex: TOTVS).
* **WMS (Warehouse Management System):** Software focado especificamente na gestão de localização e movimentação interna de materiais em um armazém.

### 3. Prompts Reutilizáveis para Revisões Futuras
Copie e cole estes prompts no seu caderno do NotebookLM para revisar os conceitos:

* `Atue como um especialista em logística. Resuma os conceitos de Inventário Cíclico presentes nas fontes e crie um plano de ação em 5 passos para implementá-lo.`
* `Gere 3 perguntas de múltipla escolha com base nos textos fornecidos para que eu possa testar meus conhecimentos sobre divergências de recebimento de materiais.`
* `Crie um modelo de mensagem padrão (template) baseado nas fontes para reportar formalmente à gerência um erro de recebimento (divergência de itens/volumes).`

---
Desenvolvido por Alison Queiroz para o Desafio de Projeto da DIO.
