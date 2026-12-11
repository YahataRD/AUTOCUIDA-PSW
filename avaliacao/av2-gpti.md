# AV2 de GPTI

Repositório: https://github.com/YahataRD/AUTOCUIDA-PSW

A nota abaixo soma os três relatórios e o termo de encerramento. A nota é do grupo.

| Aluno | Nota |
| --- | ---: |
| Patrick Cruz Azevedo | 89/100 |
| Hugo Lima de Almeida Antunes Aguiar | 89/100 |
| Ronald Teixeira de Assis | 89/100 |
| Rodrigo Americo Nascimento D'Icarahy | 89/100 |
| Thiago Souza da Silva | 89/100 |

| Relatório | Arquivo | Nota |
| --- | --- | ---: |
| Status Report 1 | `docs/GPTI/05-relatório-de-verificacao-de-escopo.md` | 23/25 |
| Status Report 2 | `docs/GPTI/Status Report 2.md` | 22/25 |
| Status Report 3 | `docs/GPTI/Status Report 3.md` | 24/25 |
| Termo de encerramento | `docs/GPTI/Relatório Final.md` | 20/25 |

A planilha da conta está em `docs/GPTI/planilha-horas-valor-agregado.md` e em `docs/GPTI/AutoCUIDA_Horas_e_Valor_Agregado.xlsx`.

## Status Report 1 — 23/25

**O que custou pontos.** Escopo do marco 1, 2 pontos. A tabela da §3 marca como "Passou" o pacote de responsividade e o de testes ("6.1 Interface Responsiva e Roteamento" e "7.1 Testes Automatizados e Mock Backend"). A evidência que vocês apresentam é a suíte de 56 testes e a execução local. O dicionário pede outra coisa para acessibilidade e responsividade: telas sem rolagem horizontal em 360, 768 e 1280 px, operação por Tab, Shift+Tab, Enter e Espaço, foco visível e devolvido ao fechar diálogo, e zoom de 200% sem perda. Nada disso aparece executado no relatório, e o próprio `docs/cronograma.md` registra "teclado/zoom completos não homologados". Teria ficado certo com o pacote marcado como não verificado, ou com o registro de cada uma dessas execuções: largura, tecla e resultado.

**O que ficou bom.** Vocês rodaram o software e olharam o código. Por isso pegaram o `alert` na exclusão de custos, que contraria a orientação do professor. A recomendação de aceite e os pedidos ao patrocinador têm prazo (16/10). O ISS-01 já antecipa a falta do apontamento de horas que o Report 2 ia precisar.

**Para melhorar.** A lista de pacotes da §3 não é a do dicionário da EAP. No dicionário, o 2.1 é "Kit visual, tema, navegação e painel base", e o aceite dele é o kit registrado, componentes do kit sem `style` inline solto e `npm run build` sem erro. No relatório, o 2.1 virou "Painel de Desgaste e Alertas", verificado contra um critério de percentual de desgaste. Esse critério pertence ao 6.1 do dicionário. Com isso, o critério real do 2.1 (o estilo inline) nunca foi conferido. Além disso, os pacotes 2.2, 7.2, 7.3 e 7.4 não aparecem na tabela, e a §4 diz que foram "7 pacotes previstos" quando o dicionário tem 11 no desenvolvimento. Vocês mesmos registraram isso na ISS-02 do Report 2. A regra é copiar os IDs, os nomes e o aceite do dicionário linha a linha e só depois dizer o que observaram. Se um pacote não foi verificado, ele continua na tabela com essa marcação. Pacote que some sem registro não aparece para o patrocinador.

Três pontos menores. A matriz da §4 fecha requisitos inteiros como "Atendido", incluindo "REQ-12 a REQ-16". No marco 1, diga só a parte do requisito coberta por esse marco. A §5 afirma que não houve mudança de escopo, mas o modo demo publicado no GitHub Pages (`e87b48a`) não está no dicionário. Isso é acréscimo e precisa ser registrado, como vocês fizeram depois na ISS-15. Por fim, a ressalva do `alert` deveria virar uma questão com dono e data, e não ficar só na justificativa da cor.

## Status Report 2 — 22/25

**O que custou pontos.** Custo, 3 pontos. O CR do projeto (57,0 h) soma 23,0 h da gestão marcadas como "(est.)". Pela própria premissa do relatório, essas horas são estimativas por alocação: "nenhum deles confirmou o número". As horas de Gabriel e Voigt depois de 06/10 entram como "0 h assumidas, a confirmar", e o documento ainda tem itens `[CONFIRMAR]`. O IDC do projeto (0,62 "est."), o VC e o ENT de 68,0 h foram calculados sobre esses números no lugar de hora apontada. Teria ficado certo com o CR feito só de horas registradas pelos próprios integrantes. A hora anterior à medição seria reconstituída como o planejado, dito no texto. Estimativa da gerência fica fora da conta ou só num cenário à parte.

**O que ficou bom.** É um relatório de controle de verdade. O VA usa uma única regra (0/100) por atividade, com verificação por quem não executou. Há memória de cálculo do CR commit a commit, três fórmulas de ENT com a premissa adotada justificada e uma tabela de sensibilidade. Também ficou bom o reconhecimento de que o SR1 tinha creditado 2.1 e 7.1 sem cumprir o critério. As decisões D1 a D4 mostram ao patrocinador o efeito de cada opção em horas.

**Para melhorar.** O semáforo de prazo está só no painel geral. Na tabela da seção C, cada atividade tem "Situação" mas não tem cor, e o vermelho precisa vir com o motivo na própria linha. O texto entregue ainda tem a seção "Pendências do grupo antes de entregar (remover antes do envio)", com orientações como "As leituras dos índices e as decisões pedidas são de vocês". Revisem o documento antes de entregar: um relatório ao patrocinador não pode carregar instruções internas.

## Status Report 3 — 24/25

**O que custou pontos.** Escopo, prazo e custo, 1 ponto. A previsão do Marco 2 e o ENT adotado (premissa 3, 90,5 h / 99,0 h) dependem de um ETC de 19,0 h que continua marcado "(est.)". O próprio relatório chama esse número de "estimativa preliminar da GPTI ... a validar pelos donos (A-14)", e a A-03 do Report 2 ainda aparece como "Parcial". A data prevista do Marco 2 e a resposta "cabe no orçamento" se apoiam nesse dado não validado. Teria ficado certo com o restante confirmado por cada dono de pacote antes do corte, ou com a projeção apresentada só como cenário, sem virar conclusão.

**O que ficou bom.** O relatório mede contra o plano e não esconde o que vai mal. O engajamento (G.1) é individual, inclusive da gerência, com evidência e ação com dono e data. As comunicações (G.2) admitem que só 2 de 5 têm prova. Os riscos (G.3) separam resposta executada, com commit, de resposta ainda planejada, e a G.4 mostra reserva usada e saldo. A verificação de qualidade (ISS-10: autenticação que não roda num clone limpo) é o tipo de achado que o patrocinador precisa ver.

**Para melhorar.** O VA da Entrega 1 vai de 35,3 h para 67,6 h com base em "informado pelo grupo em 16/11". O relatório não diz quem reverificou 2.1, 7.1, 2.2, 7.2, 7.3 e 7.4 nem contra qual critério. Na regra 0/100 que vocês adotaram, o crédito depende dessa evidência: link do PR, ata, roteiro executado. O mesmo vale para "CR-02 aprovado pelo professor". Do mesmo modo, as horas estimadas da gestão passaram a "reais por decisão do grupo". Decisão não transforma estimativa em medição. Escrevam que é premissa.

Sobre comunicações: a recepção pelo patrocinador ("Sim: ... aprovados") não cita documento, e os relatos da PSW vêm de mensagens do grupo ("print anexado"). Print de WhatsApp é último recurso e exige autorização de todos. Prefiram ata, e-mail, issue ou comentário em PR. Faltou também registrar se houve mentoria e com que evidência.

## Termo de encerramento — 20/25

**Portas.** Lição aprendida: presente (§7.3, tabela "Sucesso / Sem sucesso", e "Comentários gerais sobre a gestão"). Campo de assinatura do patrocinador: ausente. O único campo sobre o patrocinador é a linha da §1, "| Patrocinador | Prof. Diogo Silveira Mendonça |". O arquivo termina com "**Próximo passo final:** realização da apresentação e obtenção do aceite formal do Marco 2 junto ao patrocinador ... na aula do dia **30/11/2026**." Na aula de 16/11 foi pedido um campo que diga explicitamente que é para o patrocinador assinar para encerrar o projeto, algo como "Assine aqui para encerrar o projeto: ____ Data: ____". Ele pode ficar em branco, mas tem que existir. Sem ele, o termo é um relatório, não um pedido de encerramento, e a falta dele custa 5 pontos.

São 5 pontos do termo de abertura, 6 das seis áreas, 4 do que ficou de fora, 5 de desempenho e arquivo e 5 de lições, 25 no total, menos os 5 do campo de assinatura.

**O que ficou bom.** Os objetivos O1 a O4 do Termo de Abertura estão confrontados um a um, com evidência (clone limpo `6f3d94c`, `git shortlog`). As seis áreas estão cobertas: custo e escopo na §4, tempo na §5, qualidade na §6, comunicações na §7.1 e riscos na §7.2. Há previsto × realizado por pacote. As ações do Report 3 estão fechadas uma a uma, e o arquivo corrige o hash da Entrega 1 (ISS-14).

**Para melhorar.** Além do campo de assinatura, quatro pontos.

- **Riscos.** R4, R5, R10 e R11 terminam como "Mitigado". No encerramento, cada risco tem que estar encerrado, com a causa. Risco que segue aberto precisa dizer quem fica com ele.
- **Linha de base.** O prazo do Marco 2 passou de 02/11 para 30/11 "dispensando CR-03", e o IDP do projeto virou 1,00 por causa disso. A linha de base só muda com solicitação de mudança aprovada. Sem ela, o termo deveria mostrar o atraso contra 02/11 e a causa.
- **O que ficou de fora.** Faltou uma seção para isso. As horas de D1 de 16/11 e 23/11, a suíte de autenticação pulada e as 10,0 h de correção não apontadas aparecem espalhadas. Também há "4 questões ... encerradas administrativamente". Cada item precisa sair por mudança aprovada ou ser cancelado no termo, com a condição e a causa.
- **Números e documentos.** A §4 diz que as horas da gerência foram "assumidas conforme o planejado", mas elas somam 26,0 h contra 22,6 h planejadas. Os documentos vivos precisam estar linkados e atualizados no GitHub.

As lições da §7.3 trazem fatos do grupo, como ISS-02, ISS-08 e a concentração de horas em D1, e os comentários gerais dizem como usá-las. Ficariam melhores com a causa explícita em cada linha: por que o SR1 divergiu do dicionário, por que as horas não foram apontadas. Uma lição ensina quando liga o fato à causa e ao que fazer diferente.
