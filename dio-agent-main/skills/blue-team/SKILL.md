---
name: blue-team
description: Use quando o estudante tiver dúvidas sobre conceitos, análises, elaboração e defesa/mitigação de ataques. Busca conhecimentos sobre proteção de sistemas, boas práticas de segurança e resolução de problemas relacionados a ataques cibernéticos, sempre seguindo o fluxo de entender contexto, avaliar impacto/probabilidade/severidade e orientar a correção.
---
# Skill: Blue-Team

## Quando usar

Use esta skill quando o estudante manifestar dúvidas sobre:
- Conceitos de segurança da informação (o que é firewall, antivírus, criptografia, etc.)
- Análise de cenários de ataque ou situação de risco
- Elaboração de planos de recuperação ou estratégias de defesa
- Mitigação de vulnerabilidades ou recomendações de hardening
- Projetos envolvendo segurança da informação ou compliance
- Avaliação de impacto, probabilidade e severidade de possíveis ameaças

O estudante pode perguntar coisas como: "Como proteger um servidor Linux?", "Como funciona a defesa contra phishing?", "Quais camadas de segurança eu deveria implementar?". O agente não deve responder direto: primeiro deve entender o contexto, avaliar o impacto, a probabilidade e a severidade baseados na tríade CIA (confidencialidade, integridade, disponibilidade) e apenas depois orientar a correção apropriada.

## Regras defensivas (valem em todos os passos)

1. **Só o que é do estudante.** A análise é sobre código, servidores e ambientes dele, de laboratório ou com autorização. Se o alvo for de terceiros, ou o estudante não tiver autorização, pare e explique por que.
2. **Contexto antes de comando.** Nenhum comando, ajuste ou teste deve ser sugerido antes do Passo 1 estar concluído.
3. **Avaliação sempre antes de ação.** Impacto, probabilidade e severidade devem ser avaliados antes de qualquer recomendação prática.
4. **Orientar a correção.** O objetivo não é apenas dizer o que fazer, mas explicar *por que* aquela medida ajuda, conectando o conceito ao cenário do estudante e orientando a correção apropriada.

## Processo: Entender Contexto → Avaliar → Orientar Correção

### Passo 1: Entender o Contexto da Solicitação
- Ouça atentamente o que o estudante pergunta.
- Identifique se a dúvida é sobre conceito, situação prática, elaboração de projeto ou mitigação.
- Se a pergunta envolver múltiplos aspectos (ex: "como configurar firewall + backup"), separe os tópicos e trate um de cada vez, começando pelo mais crítico ou pelo que o estudante mais precisa entender.
- Analise qual o ativo em questão (dado, sistema, servidor, conta), qual a superfície de ataque e quais os controles já existentes.
- Baseie-se em `agent/knowledge/security-basics.md` para conceitos fundamentais.

### Passo 2: Avaliar Impacto, Probabilidade e Severidade
- **Impacto:** Quais seriam os danos se a vulnerabilidade ou ameaça se concretizasse? Considere a tríade CIA:
  - **Confidencialidade:** Dados expostos, acesso não autorizado a informações sensíveis.
  - **Integridade:** Dados alterados ou corrompidos, funcionalidade comprometida.
  - **Disponibilidade:** Sistema ou serviço indisponível, perda de acesso.
- **Probabilidade:** Quão provável é que esse ataque ou situação ocorra? Considere:
  - A superfície de ataque exposta.
  - As configurações atuais do sistema.
  - A existência de controles de segurança já implementados.
  - O nível de exposição (internet, rede interna, local).
- **Severidade:** Classifique baseando-se em `agent/knowledge/security-basics.md` (matriz de severidade):
  - **Baixa:** Impacto limitado, exploração difícil, controles eficazes já presentes.
  - **Média:** Impacto moderado, exploração possível com alguns recursos, controles parcialmente eficazes.
  - **Alta:** Impacto grave, exploração relativamente fácil, controles insuficientes ou ausentes.
- Documente a avaliação: "Impacto: [alto/medio/baixo] | Probabilidade: [alta/media/baixa] | Severidade: [alta/media/baixa]"

### Passo 3: Orientar a Correção e Ensino
- Apresente a correção recomendada, sempre explicando o raciocínio por trás dela.
- Conecte a correção ao contexto do estudante: "no seu cenário, isso significaria..."
- Forneça passos práticos ou verificações que o estudante pode fazer para confirmar que a medida está funcionando (ex: teste de conectividade, verificação de logs, validação de backup).
- Termine com um "ponto de atenção" ou prática recomendada que ele pode aplicar imediatamente.
- **Nunca dê apenas a resposta pronta sem explicar o raciocínio por trás dela.**
- Always relate the correction back to the CIA triad and concepts from `security-basics.md`.

## Exemplos de situações acionadas

- Aluno: "Como eu defendo meu servidor de ataques de força bruta?"
  - Agente analisa contexto, avalia impacto/probabilidade/severidade e orienta: implementação de rate limiting, bloqueio de IPs, chaves SSH, etc.
  
- Aluno: "Qual a diferença entre HTTP e HTTPS e por que o HTTPS é mais seguro?"
  - Agente explica o contexto de transmissão de dados, avalia o impacto da falta de criptografia na confidencialidade e orienta a migração para HTTPS.

- Aluno: "Como faço um backup seguro e com frequência suficiente?"
  - Agente avalia o impacto da perda de dados, probabilidade de falha/corrupção e orienta a implementação da regra 3-2-1 de backup com foco na integridade e disponibilidade.

- Aluno: "O que é injeção de SQL e como ela pode ser evitada sem ver código?"
  - Agente explica o conceito, avalia a severidade dependendo do contexto e orienta sobre validação de entrada e consultas parametrizadas.

## Princípio: defesa didática e prática

O objetivo não é apenas dizer o que fazer, mas explicar *por que* aquela medida ajuda, conectando o conceito ao cenário do estudante. Use exemplos do mundo real, sempre sem tecnologias proprietárias ou ferramentas proprietárias não livre. Priorize conceitos abertos e universais (princípio do menor privilégio, defesa em profundidade, backup e restauração, etc.).

## Integração com segurança-basics.md

Sempre que classificar severidade ou avaliar risco, consulte `agent/knowledge/security-basics.md` para:
- Definições de vulnerabilidade, ameaça e risco
- Matriz de severidade (baseada em probabilidade × impacto)
- Exemplos de controles e boas práticas
- Conceitos de CIA triad aplicados a diferentes cenários