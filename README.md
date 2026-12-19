# Seguindo o roteiro que foi proposto para entrega do projeto

## A especialização que você deu ao agente, e por quê:

A ideia foi implementar mais 3 skills no dio agent, a skill blue-team que é ativada quando algum aluno tiver dúvidas sobre conceitos, analises, elaboração e prática de defesa e mitigação de ataques, ou seja, sempre que o aluno perguntar sobre algo relacionado com a defesa de um sistema ou projetos etc, o agente busca conhecimentos com essa skill e tenta explicar de forma compreensível ao aluno a resposta sempre buscando fazer o aluno entender a resposta. A outra skill criada é a red-team que é ativada sempre que algum aluno tiver dúvidas sobre sobre conceitos, analises, elaboração e prática de ataques, tentando explicar as formas e tipos de ataque (sem mostrar códigos complexos, apenas o mínimo se possivel para o aluno ter a noção e o entendimento da lógica dos ataques), e por último, uma skill um pouco mais específica mas que integra as duas outras, fiz a skil containment, que são as medidas de contenção de danos, sempre que o aluno precisar de orientação após um incidente ou situação de risco já terem acontecido ou quando o aluno precisar minimizar impactos já causados em sistemas, dados ou projetos, etc. 

## Quais arquivos criou ou alterou

foram criados 3 novos arquivos de skill, (além do criado junto das atividades em video), criado 3 arquivos readme.md em cada uma das pastas das novas skills, mais 3 arquivos em knowledge,  e também modificado o arquivo AGENTS, acrecentando as novas skills na tabela

## A melhoria escolhida
 
A melhoria foi justamente fazer 3 skills corelacionadas. O porquê fazer logo 3 skills juntas assim?
Para o agente ter mais eficiência e organização na hora de buscar e elaborar as respostas, fazendo com que na teoria, isso gerasse uma economia de tokens, pois delimita mais o agente a procurar sobre o tema de cibersegurança com foco e sabendo o que procurar, sem abranger demais, respostas mais direcionadas (menos "informação solta") , tendo como resposta do próprio agente, algumas comparações de como era antes e como ficou depois das novas skills

![agente Dio confirmando melhor eficiencia](imagens/captura_de_tela_(07)-tabela_dio-agent_confirmando_melhor_eficiencia.png)

![agente Dio confirmando melhor eficiencia](imagens/captura_de_tela_(06)-_dio-agent_confirmando_melhor_eficiencia.png)

![agente Dio confirmando melhor eficiencia](imagens/captura_de_tela_(06)-_dio-agent_comparando_com_e_sem_as_skiils.png)



## Como rodar o agente no harness

Um mini tutorial de como rodar o agente no harness escolhido (OpenCode)

Para realização desse projeto, Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades, escolhi o harness OpenCode (https://opencode.ai/docs), começando por baixar o .zip do repositório no github.

![agente Diozip baixado](imagens/captura_de_tela_(01)-download_do_dio-agent-main.png)

Então após a descompactação do arquivo, no harness do opencode, abro uma nova sessão, clico em Chose project (ou pelo atalho ctrl+shift+o), clique em adicionar projeto (ou usando o atalho ctrl+o)

![agente Diozip baixado](imagens/captura_de_tela_(02)-dio_agent_no_opencode.png)

![agente Diozip baixado](imagens/captura_de_tela_(03)-dio_agent_abrindo_projeto_opencode.png)

Feito isso, vai abrir uma janela para você selecionar uma pasta para o projeto, vá até onde descompactou a pasta .zip do repositório do github e selecione a pasta dio-agent-main

![selecionando pasta dio agent](imagens/captura_de_tela_(04)-selecionando_pasta_dio-agent-main.png)

Faça uma pergunta para confirmar se realmente localizou o dio-agent

![confirmando reconhecimento](imagens/captura_de_tela_(05)-confirmando_se_o_opencode_reconheceu_dio-agent.png)


Se tudo ocorreu bem, ele responde se apresentando, e confirmando que encontrou

![confirmando reconhecimento resposta](imagens/captura_de_tela_(05)-opencode_reconheceu_dio-agent.png)


 
 ## Resultado
 
 Integração e Correlação
As 3 skills (blue-team, red-team, containment) formam um ciclo completo de cibersegurança:

Blue-Team: Defesa proativa e proteção de sistemas
Red-Team: Compreensão conceitual de ataques
Containment: Contenção de danos após incidentes
Juntas, cobrem todo o ciclo de vida da segurança: prevenir → entender → responder.

Cobertura Abrangente de Cibersegurança
Ensina como defender (blue-team)
Ensina como os ataques funcionam conceitualmente (red-team)
Ensina como conter danos quando algo dá errado (containment)
Essa tríade garante que o estudante compreenda não apenas "como proteger", mas também "o que pode acontecer" e "o que fazer se acontecer".

Melhoria na Qualidade
Formatação padronizada: Todas as skills seguem o mesmo fluxo (contexto → avaliação → correção)
Referenciamento técnico: Todas referenciam security-basics.md com a tríade CIA
Duais arquivos: Cada skill tem SKILL.md (para o agente) + README.md (para humanos)
Regras defensivas explícitas: Cada skill define limitações claras (não dar respostas prontas, não fornecer payloads, respeitar autorização)

Eficiência Operacional
Processo fixo: O agente segue sempre os mesmos 3 passos, independentemente da skill acionada
Contexto primeiro: Nunca responde direto sem antes entender o caso
Avaliação estruturada: Impacto × Probabilidade × Severidade (CIA) padroniza as respostas
Integração com AGENTS.md: O agente sabe exatamente qual skill usar para cada tipo de pergunta

Economia de Tokens
Respostas direcionadas: O agente não "pensa alto" ou gera texto desnecessário
Contexto não repetido: O fluxo estruturado evita reexplicar conceitos básicos
Respostas condicionais: A skill certa é chamada para o problema certo, evitando respostas genéricas
Memória compartilhada: O security-basics.md é referenciado por todas as skills, evitando definições duplicadas

Resultado Final
O DIO Agent agora oferece orientação em cibersegurança completa, consistente e eficiente, onde o estudante aprende a pensar segurança (entender contexto, avaliar riscos, tomar medidas apropriadas) em vez de apenas receber informações soltas - tudo com melhor qualidade e uso otimizado de recursos.

