# Meu Kit de IA

Desafio de Projeto da DIO: monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

---

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção **Minha Entrega** da sua cópia e entregue o link dela na DIO.

---

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o template de delegação, entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o *Pare, Confira, Use* antes de usar.

---

## O Que Tem no Kit

| Pasta | Para que serve |
| :--- | :--- |
| `01-prompts` | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| `02-templates` | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| `03-checklists` | Revisão de respostas, de textos e de tarefas delegadas |
| `04-skills` | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| `05-delegacao-e-automacao` | Gatilhos de automação, supervisão e checkpoints |

---

## Os Frameworks das Aulas

* **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
* **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
* **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
* **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
* **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
* **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

### Minha Tarefa Real

Escolhi o **saneamento, desmembramento de registros agrupados e cruzamento automatizado de planilhas de inventário patrimonial** contra uma base oficial de referência, gerando planilha consolidada com status de conferência e relatórios de auditoria. Essa tarefa vale a pena porque se repete com frequência na rotina administrativa, consome muito tempo quando feita item a item manualmente e exige alta precisão para manter a rastreabilidade e a integridade dos dados.

---

### Meus Atalhos

Adaptei dois modelos do kit (baseados em `01-prompts` e `02-templates/01-bom-prompt.md`) voltados para padronização de dados e comparação entre bases:

* **O que ficou fixo:** a regra de desmembrar itens agrupados em registros unitários mantendo o vínculo com a linha de origem, a classificação explícita de status na comparação, a exigência de sinalizar casos ambíguos para auditoria humana e o formato estruturado de saída.
* **O que muda a cada uso:** os arquivos e colunas específicas de cada lote de levantamento, os critérios/parâmetros de similaridade textual da rodada e o volume de itens processados.

**Primeiro atalho (saneamento e desmembramento de itens agrupados):**

```text
Contexto: Tenho uma planilha de levantamento de inventário em que vários itens chegam agrupados na mesma linha ou descrição, com indicação de quantidade ou múltiplos bens no mesmo campo.
Instrução: Analise os registros fornecidos, desmembre os itens agrupados em registros unitários (um item por linha), preserve a referência ao registro de origem e sinalize qualquer descrição ambígua ou quantidade incerta para auditoria.
Objetivo: Preparar os dados levantados para cruzamento item a item sem perder a rastreabilidade da origem.
Formato: Tabela estruturada com as colunas [Referencia_Origem | Item_Unitario | Quantidade | Status_Triagem | Observacao_Auditoria].
Limite: Não invente números de patrimônio, códigos, modelos ou quantidades que não estejam explícitos na base de origem.
```

**Segundo atalho (cruzamento com base oficial e relatório de auditoria):**

```text
Contexto: Preciso cruzar uma planilha de levantamento saneada com uma base oficial de referência de inventário para identificar correspondências, divergências e pendências.
Instrução: Compare os registros com base nos campos informados e classifique cada item por status (Conferido, Sugestao_Revisar, Divergente ou Nao_Localizado), gerando um resumo consolidado e uma lista priorizada para auditoria.
Objetivo: Acelerar a conferência entre as duas planilhas e direcionar a validação manual apenas para os casos incertos ou divergentes.
Formato: Resumo quantitativo por status + tabela consolidada com sugestão de correspondência e motivo de auditoria.
Limite: Nunca trate similaridade textual ou correspondência aproximada como confirmação definitiva sem validação humana.
```

---

### Minha Delegação

```text
Objetivo: Estruturar e executar um fluxo de saneamento de registros agrupados e cruzamento automatizado entre a planilha de levantamento de inventário e a base oficial de referência, entregando uma planilha consolidada com status e relatório de auditoria.

Contexto: O processo de inventário envolve grande volume de itens, descrições não padronizadas, registros agrupados e a necessidade de comparar duas planilhas distintas com rastreabilidade. (Dados institucionais reais, tombos e identificadores internos omitidos para publicação neste repositório).

Recursos: Estrutura das colunas das duas planilhas, regras de desmembramento por quantidade/descrição, critérios de similaridade e classificação de status, além de amostras anonimizadas para validação prévia.

Limites: Não sobrescrever as planilhas originais; não confirmar correspondência exata quando houver dúvida ou ambiguidade; não expor dados reais, códigos internos ou informações pessoais no repositório público.

Sucesso: Ter um plano validado antes da execução, critérios transparentes de comparação, planilha consolidada sem perda de rastreabilidade e um relatório de auditoria claro para revisão humana antes do fechamento final.
```

---

### O Plano da IA

*(Cole aqui o print do plano gerado pela IA)*

**O que ajustei antes de a IA começar:**
Antes de autorizar a execução, ajustei o plano para garantir que o desmembramento mantivesse o identificador da linha original em cada item unitário e para que o cruzamento por similaridade textual não aprovasse correspondências automaticamente — separando claramente o que era **confirmado** do que era **sugestão para auditoria humana**.

---

### O Resultado

*(Cole aqui o print do resultado gerado pela IA — lembre-se de ocultar tombos reais ou dados internos)*

**Como conferi antes de usar (Pare → Confira → Use):**
* **Pare:** Evitei aceitar a planilha consolidada apenas pela organização visual ou pelos totais apresentados.
* **Confira:** Revisei uma amostra de itens de cada categoria (*Conferido*, *Sugestao_Revisar*, *Divergente* e *Nao_Localizado*) diretamente contra as planilhas originais, verificando quantidades desmembradas, falsos positivos de similaridade textual e garantindo que nenhum dado institucional sensível aparecesse nos textos ou prints.
* **Use:** Utilizei a planilha consolidada e o relatório de auditoria para focar minha conferência manual exatamente nos itens sinalizados antes de concluir a entrega final.

---

### Como Foi para Você

Aplicar os atalhos e o modelo de delegação transformou uma conferência repetitiva e demorada em um fluxo estruturado, rastreável e muito mais rápido. A IA acelerou o saneamento inicial, o cruzamento das bases e a organização das divergências, enquanto a auditoria dos casos incertos e a responsabilidade pelo resultado final continuaram totalmente sob o meu controle.
