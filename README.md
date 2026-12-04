# Próximo Passo

Um assistente de planejamento para quem precisa decidir o que fazer no próximo horário livre. O Notion guarda o objetivo, as ações e o histórico. Cinco habilidades ajudam a transformar uma intenção em entregas, distribuir o trabalho e rever o plano quando a semana muda.

Na demonstração, a **Biblioteca Ipê** perde uma sessão de quinta-feira. No sábado, há um roteiro parcialmente escrito e 40 minutos de trabalho a recuperar. A revisão mostra qual tarefa retomar na terça, quanto tempo reservar e por que o prazo continua viável. Todos os dados da biblioteca são fictícios.

## Como experimentar

1. Baixe e importe o [modelo de Planner](planner-notion.zip) pelo Notion em **Configurações → Importar → ZIP**. Ele contém as cinco bases preenchidas e um guia para religar os registros. A importação de CSV converte linhas em páginas. As relações nativas e as visualizações são configuradas depois da importação. [Ajuda do Notion sobre importação](https://www.notion.com/help/import-data-into-notion)
2. Abra as [cinco instruções reutilizáveis](habilidades.md). Na versão do projeto criada no Notion, elas são habilidades habilitadas e aparecem com os nomes da tabela abaixo. Para usar a cópia portátil no ChatGPT, anexe o arquivo uma vez e informe a habilidade e o objetivo.
3. Experimente **“Revisar o progresso da oficina. Perdi a sessão de quinta e escrevi 40 minutos do roteiro no sábado. Qual é meu primeiro bloco de terça?”** Compare a resposta com o teste 5.

## O que cada ferramenta faz

| Recurso usado | Escolha de projeto |
| --- | --- |
| Bases e relações do Notion | Uma ação pertence a um objetivo e pode ocupar vários blocos. Assim, uma remarcação preserva a ação, o critério de conclusão e a sessão perdida. |
| Quadro **Por estado** e **Calendário dos blocos** | O quadro expõe o trabalho em andamento. O calendário mostra em qual dia ele cabe. |
| Habilidades do Notion | Cada etapa tem nome, gatilho, procedimento e destino próprios. As instruções ficam disponíveis para outras conversas. |
| Assistente no Codex com o Notion conectado | O assistente carregou as instruções salvas, aplicou as cinco ao caso e consultou os registros depois de gravá-los. O mesmo método pode ser usado no ChatGPT com o arquivo de habilidades. |

## Estrutura do Planner

| Base | Propriedades principais e tipos | Como se relaciona |
| --- | --- | --- |
| Objetivos | Objetivo (título), prazo (data), critério de sucesso (texto), situação (seleção) | Reúne suas ações e revisões por relações de mão dupla. |
| Plano de ação | Ação (título), quando está pronta e depende de (texto), minutos previstos (número), estado (seleção) | Cada ação aponta para seu objetivo. O campo de dependência usa o identificador curto da ação anterior. |
| Rotina | Bloco (título), dia (data), início (texto), minutos e realizados (números), estado (seleção) | Liga o bloco ao objetivo e, quando houver trabalho de execução, a uma ação. |
| Obstáculos | Obstáculo (título), sinal e alternativa (texto) | Aponta para o objetivo e para uma ou mais ações afetadas. |
| Revisões | Revisão (título), dia (data), ações prontas e total de ações (números), evidência e decisão (texto) | Liga o balanço ao objetivo e à próxima ação. |

## Cinco habilidades em uso

| Peça pelo nome | Quando acionar | O que você recebe |
| --- | --- | --- |
| Esclarecer o objetivo | A ideia ainda admite várias interpretações. | Uma pergunta que resolve a ambiguidade ou uma meta com critério de sucesso. |
| Montar o plano | A entrega já está definida. | Ações com dependências, estimativas e definição de pronto. |
| Encaixar na rotina | Você já sabe o que fazer e conhece suas janelas de tempo. | Blocos com início, fim e folga. |
| Preparar alternativas | Um obstáculo pode comprometer uma entrega. | Um sinal observável e uma decisão que cabe no tempo disponível. |
| Revisar o progresso | Um período terminou ou o plano mudou. | Entregas verificadas, desvio e próximo bloco. |

## Demonstração · uma oficina na Biblioteca Ipê

O cenário cobre duas semanas de dezembro de 2026. A equipe fictícia dispõe do acervo da biblioteca e de até 45 minutos às terças e quintas, a partir das 19h, e aos sábados, a partir das 10h. Os registros de execução são simulados. Os testes abaixo mostram como o assistente respondeu e como cada resposta se reflete no Planner.

### 1. Esclarecer o objetivo

**Pedido.** “Queremos fazer uma oficina de leitura. Por onde começamos?”

**Resposta.** “O que precisa estar pronto no fim do prazo para vocês considerarem a oficina preparada?”

A equipe fixou o prazo em 19/12 e informou que a oficina seria para leitores iniciantes. Pediu roteiro, ficha e ensaio, usando os materiais que a biblioteca já tem.

**Meta registrada.** Até 19/12, preparar a oficina *Como escolher a próxima leitura*. O roteiro deve prever 5 minutos de abertura, 20 de prática e 5 de fechamento. A ficha deve ter três perguntas. O último critério é um ensaio cronometrado de até 30 minutos. Realizar a oficina com público fica para outra etapa.

### 2. Montar o plano

**Pedido.** “Que ações produzem essas três entregas e em que ordem podemos fazê-las?”

**Resposta.** “Comecem escolhendo os dois livros. O roteiro usa esses exemplos e a ficha acompanha a atividade do roteiro. O ensaio vem depois dos dois materiais.”

| Ação | Evidência para concluir | Depende de | Estimativa |
| --- | --- | --- | ---: |
| A1 · Selecionar os livros | Dois títulos do acervo e uma pergunta de abertura registrados | Pode começar | 30 min |
| A2 · Escrever o roteiro | Três etapas descritas com duração de 5, 20 e 5 min | A1 | 60 min |
| A3 · Montar a ficha | Uma página com três perguntas legíveis e espaço para responder | A2 | 40 min |
| A4 · Ensaiar e ajustar | Ensaio de até 30 min registrado e roteiro final conferido com a ficha | A2 e A3 | 45 min |

**Esforço total estimado** · 175 minutos de preparação. Os 30 minutos da oficina são a duração da atividade para os leitores.

### 3. Encaixar na rotina

**Pedido.** “Distribua as ações nas nossas seis janelas. Separe cinco minutos no primeiro sábado para revisão.”

**Resposta inicial.** “Dividam os 60 minutos do roteiro entre quinta e sábado. Deixem o último sábado livre para absorver imprevistos.”

| Data | Blocos propostos | Folga da janela |
| --- | --- | ---: |
| Ter 08/12 | 19h00–19h30 · A1, escolher os títulos e a abertura | 15 min |
| Qui 10/12 | 19h00–19h40 · A2, esboçar a sequência | 5 min |
| Sáb 12/12 | 10h00–10h20 · A2, fechar tempos. 10h20–10h40 · A3, redigir perguntas. 10h40–10h45 · revisão | 0 min |
| Ter 15/12 | 19h00–19h20 · A3, concluir e conferir a ficha | 25 min |
| Qui 17/12 | 19h00–19h45 · A4, fazer o ensaio e ajustar | 0 min |
| Sáb 19/12 | 10h00–10h45 · reserva | 45 min |

Há 270 minutos disponíveis. O plano ocupa 175 de execução e 5 de revisão, deixando 90 de folga ao longo das duas semanas.

### 4. Preparar alternativas

**Pedido.** “O atendimento pode tomar a quinta inteira, e a impressora às vezes falha. O que fazemos se isso acontecer?”

**Resposta para a sessão perdida.** “Se o atendimento ocupar 10/12, usem 10h00–10h40 de sábado para o esboço de A2 e preservem os cinco minutos da revisão. Ainda faltarão 20 minutos de roteiro e os 40 da ficha. A revisão remarca esses blocos antes do ensaio.”

**Resposta para a impressão, após remarcar a ficha.** “Se a impressão falhar em 17/12, usem os 20 minutos de conferência de A3 para testar a leitura do PDF. Exibam as três perguntas e distribuam papel reaproveitado para as respostas.” A alternativa preserva a atividade e usa materiais já disponíveis.

### 5. Revisar o progresso

**Pedido.** “Escolhemos os livros e registramos a pergunta na terça. Perdemos a quinta. No sábado, fizemos 40 minutos de roteiro e cinco de revisão. A ficha e o ensaio ainda não começaram. Como fica a próxima semana?”

**Resposta.** “Uma de quatro ações está pronta. Foram 70 minutos de preparação, diante de 110 previstos na primeira semana, mais 5 minutos de revisão. O roteiro continua em andamento. Na terça, das 19h00 às 19h20, fechem as três etapas de 5, 20 e 5 minutos. A ficha começa às 19h20.”

| Data | Plano após a revisão | Uso da janela |
| --- | --- | ---: |
| Ter 15/12 | 19h00–19h20 · concluir A2. 19h20–19h40 · iniciar A3 | 40 de 45 min |
| Qui 17/12 | 19h00–19h20 · conferir A3 | 20 de 45 min |
| Sáb 19/12 | 10h00–10h45 · ensaiar e ajustar A4 | 45 de 45 min |

O saldo de **105 minutos** cabe nos 135 disponíveis. Ações concluídas medem entregas. Minutos realizados medem esforço. Os 40 minutos do roteiro dão crédito ao trabalho feito e mantêm A2 aberta até o texto atender ao critério.

![Distribuição dos 105 minutos restantes nas três janelas da segunda semana](semana-replanejada.png)

*Visualização gerada a partir dos registros de Plano de ação e Rotina.*

## O que o teste mudou

A revisão do sábado continha o bloco inicialmente previsto, o bloco de reposição e o tempo da própria revisão. Para evitar dupla contagem, a instrução de revisão passou a exigir que a IA considere o estado do bloco, use a duração realizada no histórico e separe o tempo de revisão. Aplicada novamente ao caso, a habilidade retornou **70 minutos de execução, 5 de revisão e 105 de execução futura**. As cinco bases foram consultadas após a gravação. O [registro de conferência](conferencia.md) mostra o que ficou no Notion.

## Usar com outro objetivo

Troque a entrega, o prazo e as janelas. Por exemplo, para preparar uma apresentação de carreira, comece com “Esclarecer o objetivo: quero apresentar um projeto em uma entrevista”. A primeira habilidade identifica o que falta para definir sucesso. As mesmas quatro etapas seguintes transformam a resposta em ações, horários, alternativas e revisão.
