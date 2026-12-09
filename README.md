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

Escolhi o **saneamento, desmembramento de registros agrupados e cruzamento automatizado de planilhas de inventário patrimonial** contra uma base oficial de referência, gerando planilha consolidada com status de conferência e relatórios de auditoria. Essa tarefa seria extremamente complexa de ser realizada por mim  pois o número de registros é extremamente grande e levaria muito tempo para que conseguisse comparar tudo na mão. Além disso a chance de erro seria enorme.
---

### Meus Atalhos

Adaptei dois modelos do kit (baseados em `01-prompts` e `02-templates/01-bom-prompt.md`) voltados para padronização de dados e comparação entre bases:

* **O que ficou fixo:** a regra de desmembrar itens agrupados em registros unitários mantendo o vínculo com a linha de origem, a classificação explícita de status na comparação, a exigência de sinalizar casos ambíguos para comparação humana e o formato estruturado de saída.
* **O que muda a cada uso:** os arquivos e colunas específicas de cada lote de levantamento, os critérios/parâmetros de similaridade textual da rodada e o volume de itens processados.

**Primeiro atalho (saneamento e desmembramento de itens agrupados):**

```text
Contexto: Tenho uma planilha de levantamento de inventário em que vários itens chegam agrupados na mesma linha ou descrição, com indicação de quantidade ou múltiplos bens no mesmo campo.
Instrução: Atue como um engenheiro de dados especializado em saneamento de inventário patrimonial. Como a planilha anexa possui mais de 300 linhas, **utilize obrigatoriamente Python (biblioteca `pandas`)** para ler, processar e gerar o arquivo final para download.

Siga rigorosamente estas etapas:
### Etapa 1: Varredura e Identificação de Candidatos
Analise a coluna **Descrição** (e a coluna de **Quantidade**, se houver) procurando textos que indiquem múltiplas unidades no mesmo registro (exemplos: iniciados por números como `"10 cadeiras"`, `"05 mesas"`, `"2 armários"`, ou expressões como `"lote com 4..."`).
**Regra de Exceção (Kits e Conjuntos):** Não desmembre componentes de um mesmo kit funcional (exemplos: `"Computador com teclado e mouse"`, `"CPU + monitor + teclado"`, `"Estação de trabalho completa"`). Se houver múltiplos kits (ex: `"5 computadores com teclado e mouse"`), separe em 5 linhas de `"01 computador com teclado e mouse"`, mantendo os periféricos juntos em cada linha.
Antes de replicar cegamente com Regex, avalie semanticamente os padrões de descrição encontrados na planilha para garantir que medidas técnicas (ex: `"Mesa 120 cm"`, `"Monitor 24 polegadas"`, `"Cabo 2 metros"`, `"Estabilizador 1000VA"`) **não** sejam confundidas com quantidade de itens.

### Etapa 2: Processamento e Replicação via Python

Para cada linha validada com quantidade $N > 1$:

Replique a linha original **$N$ vezes**, mantendo todos os demais campos originais idênticos (setor, tombamento, estado, localização, etc.).
Altere a coluna **Descrição** de cada nova linha para o singular (ex: `"10 cadeiras giratórias"` $\rightarrow$ `"01 cadeira giratória"` ou `"Cadeira giratória"`, seguindo o padrão adotado nas linhas unitárias da própria planilha). Se existir uma coluna numérica de quantidade, atualize o valor dela para `1`.
Mantenha a ordem original das linhas da planilha.


### Etapa 3: Entrega e Relatório de Auditoria

Salve o resultado em um novo arquivo Excel (`.xlsx`) e **disponibilize o link para download**.
Exiba no chat um relatório de validação contendo:
Total de linhas antes e depois do processamento.
Uma amostra (tabela com até 10 exemplos) de como as descrições foram convertidas (*Antes $\rightarrow$ Depois*).
A lista completa das descrições que continham números mas foram **ignoradas/mantidas intactas** por serem identificadas como kits ou medidas técnicas, para minha conferência final.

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
<img width="787" height="827" alt="Captura de tela 2026-12-09 204859" src="https://github.com/user-attachments/assets/1c5383b5-b280-43ce-a80b-a5817c3b70ec" />


**O que ajustei antes de a IA começar:**
Antes de autorizar a execução, ajustei o plano para garantir que o desmembramento mantivesse o identificador da linha original em cada item unitário e para que o cruzamento por similaridade textual não aprovasse correspondências automaticamente — separando claramente o que era **confirmado** do que era **sugestão para auditoria humana**.

---

### O Resultado
<img width="1223" height="854" alt="Captura de tela 2026-12-09 204926" src="https://github.com/user-attachments/assets/8a6abd23-5a3e-4811-821f-d7a95475b566" />

<img width="844" height="815" alt="Captura de tela 2026-12-09 204945" src="https://github.com/user-attachments/assets/720b7aac-e6fe-467b-a258-cc3ce4af5ba0" />

<img width="884" height="522" alt="Captura de tela 2026-12-09 205017" src="https://github.com/user-attachments/assets/60ceaddb-ff0c-4305-9e28-ecc1d2723fc8" />


**Como conferi antes de usar (Pare → Confira → Use):**
* **Pare:** Evitei aceitar a planilha consolidada apenas pela organização visual ou pelos totais apresentados.
* **Confira:** Revisei uma amostra de itens de cada categoria (*Conferido*, *Sugestao_Revisar*, *Divergente* e *Nao_Localizado*) diretamente contra as planilhas originais, verificando quantidades desmembradas, falsos positivos de similaridade textual e garantindo que nenhum dado institucional sensível aparecesse nos textos ou prints.
* **Use:** Utilizei a planilha consolidada e o relatório de auditoria para focar minha conferência manual exatamente nos itens sinalizados antes de concluir a entrega final.

---

### Como Foi para Você

Para mim foi excelente pois facilitou demais o trabalho meu e da comissão de inventário de bens. A planilha tinha 13770 itens. Após a separação o pessoal lançou alguns itens agrupados e ainda consegui separar, sobrando tempo para gerir as coisas, adaptar os trabalhos e procurar os bens físicos.
