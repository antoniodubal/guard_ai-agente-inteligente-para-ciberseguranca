# Seguindo o roteiro que foi proposto para entrega do projeto

## A especialização que você deu ao agente, e por quê:

A ideia foi implementar mais 3 skills no dio agent, a skill blue-team que é ativada quando algum aluno tiver dúvidas sobre conceitos, analises, elaboração e prática de defesa e mitigação de ataques, ou seja, sempre que o aluno perguntar sobre algo relacionado com a defesa de um sistema ou projetos etc, o agente busca conhecimentos com essa skill e tenta explicar de forma compreensível ao aluno a resposta sempre buscando fazer o aluno entender a resposta. A outra skill criada é a red-team que é ativada sempre que algum aluno tiver dúvidas sobre sobre conceitos, analises, elaboração e prática de ataques, tentando explicar as formas e tipos de ataque (sem mostrar códigos complexos, apenas o mínimo se possivel para o aluno ter a noção e o entendimento da lógica dos ataques), e por último, uma skill um pouco mais específica mas que integra as duas outras, fiz a skil containment, que são as medidas de contenção de danos, sempre que o aluno precisar de orientação após um incidente ou situação de risco já terem acontecido ou quando o aluno precisar minimizar impactos já causados em sistemas, dados ou projetos, etc. 

## Quais arquivos criou ou alterou

foram criados 3 novos arquivos de skill, (além do criado junto das atividades em video), criado 3 arquivos readme.md em cada uma das pastas das novas skills, mais 3 arquivos em knowledge,  e também modificado o arquivo AGENTS, acrecentando as novas skills na tabela

## A melhoria que você escolheu
 
A melhoria foi justamente fazer 3 skills corelacionadas. O porquê fazer logo 3 skills juntas assim?
Para o agente ter mais eficiência e organização na hora de buscar e elaborar as respostas, fazendo com que na teoria, isso gerasse uma economia de tokens, pois delimita mais o agente a procurar sobre o tema de cibersegurança com foco e sabendo o que procurar, sem abranger demais, respostas mais direcionadas (menos "informação solta") , tendo como resposta do próprio agente, algumas comparações de como era antes e como ficou depois das novas skills

![descrição](imagens/Captura de Tela (07)-tabela_dio-agent_confirmando_melhor_eficiencia.png)


## Como rodar o agente no harness

Um mini tutorial de como rodar o agente no harness escolhido (OpenCode)

Para realização desse projeto, Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades, escolhi o harness OpenCode (https://opencode.ai/docs), começando por baixar o .zip do repositório no github.

(print do zip baixado)

Então após a descompactação do arquivo, no harness do opencode, abro uma nova sessão, clico em Chose project (ou pelo atalho ctrl+shift+o), clique em adicionar projeto (ou usando o atalho ctrl+o)

(print de dio agent no opencode 02)

(print abrir projeto 03)

Feito isso, vai abrir uma janela para você selecionar uma pasta para o projeto, vá até onde descompactou a pasta .zip do repositório do github e selecione a pasta dio-agent-main

(print selecionando pasta dio)

Faça uma pergunta para confirmar se realmente localizou o dio-agent

(print confirmando se opecode reconheceu)

Se tudo ocorreu bem, ele responde se apresentando, e confirmando que encontrou

(print reconheceu Dio agent)

