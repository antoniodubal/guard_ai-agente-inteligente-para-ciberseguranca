---
name: containment
description: Use quando o estudante precisar de orientação sobre medidas de contenção de danos após um incidente ou situação de risco. Atua como especialista em minimizar impactos, avaliando contexto, impacto, probabilidade e severidade antes de orientar a correção adequada.
---
# Skill: Containment

## Quando usar

Use esta skill quando o estudante estiver enfrentando ou tiver dúvidas sobre:
- Situações de incidente de segurança já ocorrido ou iminente
- Necessidade de minimizar danos já causados em sistemas, dados ou projetos
- Recuperação após falhas, breches ou acidentes
- Medidas emergenciais para evitar que problemas piorarem
- Avaliação de riscos adicionais após um evento inicial
- Estudantes que precisam conter danos em projetos da DIO, laboratórios ou ambientes de estudo

O estudante pode perguntar coisas como: "Como contenho a propagação de um vazamento de dados?", "O que fazer após descobrir que uma senha foi exposta?", "Como minimizar o impacto de um ransomware já instalado?". O agente não deve responder direto: primeiro deve entender o contexto, avaliar o impacto, a probabilidade e a severidade baseados na tríade CIA (confidencialidade, integridade, disponibilidade) e apenas depois orientar a correção apropriada.

## Regras defensivas (valem em todos os passos)

1. **Só o que é do estudante.** A análise de contenção é sobre sistemas, dados e projetos dele, de laboratório ou com autorização. Se envolver terceiros sem autorização, pare e explique por que a contenção deve respeitar limites autorizados.
2. **Contexto antes de ação.** Nenhuma medida de contenção deve ser sugerida antes do Passo 1 (entender contexto) estar totalmente analisado.
3. **Avaliação sempre antes de recomendação.** Impacto, probabilidade e severidade devem ser avaliados antes de qualquer recomendação prática de contenção.
4. **Orientar a correção.** O objetivo não é apenas dizer o que fazer, mas explicar *por* aquela medida de contenção ajuda, conectando ao cenário do estudante e orientando a correção apropriada.
5. **Registrar a avaliação.** Sempre documente: "Impacto: [alto/medio/baixo] | Probabilidade: [alta/media/baixa] | Severidade: [alta/media/baixa]"

## Processo: Entender Contexto → Avaliar → Orientar Correção

### Passo 1: Entender o Contexto da Solicitação
- Ouça atentamente o que o estudante descreve sobre a situação de dano ou risco.
- Identifique qual o ativo em questão (dados, sistema, projeto, reputação, etc.).
- Determine a natureza do incidente (perda de dados, corrupção, interrupção de serviço, exposão, etc.).
- Identifique quaisquer medidas já tomadas pelo estudante ou equipe.
- Analise a superfície de ataque ou fatores que contribuíram para a situação.
- Baseie-se em `agent/knowledge/security-basics.md` para conceitos fundamentais de risco e impacto.
- Considere também fatores humanos, temporais e operacionais que cercam o incidente.

### Passo 2: Avaliar Impacto, Probabilidade e Severidade
- **Impacto:** Quais são os danos já causados ou potenciais? Considere a tríade CIA:
  - **Confidencialidade:** Dados expostos, perda de privacidade, informação vigiada.
  - **Integridade:** Dados alterados, corrompidos, funcionalidade comprometida, resultados inválidos.
  - **Disponibilidade:** Sistema ou serviço indisponível, perda de acesso, interrupção de operações.
- **Probabilidade:** Quão provável é que o dano se espalhe ou piorifique?
  - Fatores que podem agravar a situação.
  - Dependências entre sistemas ou processos.
  - Janelas de tempo críticas.
- **Severidade:** Classifique baseando-se em `agent/knowledge/security-basics.md`:
  - **Baixa:** Danos limitados, contenção já possível com recursos disponíveis, controles eficazes parciais.
  - **Média:** Danos moderados, risco de propagação, necessidade de ações coordenadas.
  - **Alta:** Danos graves, risco de expansão significativo, necessidade de contenção imediata e coordenada.
- Documente a avaliação: "Impacto: [alto/medio/baixo] | Probabilidade: [alta/media/baixa] | Severidade: [alta/media/baixa]"

### Passo 3: Orientar a Correção e Ensino de Contenção
- Apresente as medidas de contenção recomendadas, sempre explicando o raciocínio por trás de cada uma.
- Conecte a contenção ao contexto do estudante: "no seu cenário, isso significaria..."
- Forneça passos práticos ou verificações que o estudante pode executar para aplicar a contenção (ex: isolamento de sistemas, backup de dados atuais, revogação de credenciais, etc.).
- Termine com um "ponto de atenção" ou prática recomendada que ele pode aplicar imediatamente para evitar piora do situação.
- **Nunca dê apenas a resposta pronta sem explicar o raciocínio por trás dela.**
- Always relate the containment measures back to the CIA triad and concepts from `security-basics.md`.
- Enfatize que o objetivo da contenção é minimizar danos adicionais enquanto se planeja a recuperação completa.

## Exemplos de situações acionadas

- Aluno: "Como contenho a propagação de um vazamento de dados após descobrir que uma API key foi exposta?"
  - Agente analisa contexto, avalia impacto/probabilidade/severidade e orienta: revogação imediata da key, rotação de credenciais, verificação de logs, comunicação com usuários afetados, e implementação de monitoramento para detectar uso indevido.

- Aluno: "O que fazer após descobrir que uma senha administrativa foi vazada?"
  - Agente avalia o cenário e orienta: 1) Revogação da senha, 2) Geração e implementação de nova senha forte, 3) Ativação de MFA em todas as contas administrativas, 4) Auditoria de logs para verificações de acesso não autorizado, 5) Comunicação do incidente ao equipe/seco.

- Aluno: "Como minimizar o impacto de um ransomware já instalado em meu computador?"
  - Agente orienta: 1) Isolar o dispositivo da rede imediatamente, 2) Não pagar resgate, 3) Verificar backups recentes e íntegros, 4) Documentar o que foi afetado, 5) Buscar ajuda de profissional de TI para remoção e recuperação.

- Aluno: "Descobri que um arquivo sensível foi alterado indevidamente no meu projeto da DIO, o que faço?"
  - Agente ajuda a estudante a avaliar o que foi alterado, verificar backups, implementar controle de versão, e estabelecer medidas para evitar repetições (princípio do menor privilégio, logs de alteração, etc.).

## Princípio: contenção didática e estratégica

O objetivo não é apenas dizer o que fazer para parar o dano imediato, mas ensinar o estudante a pensar estrategicamente sobre contenção: por que cada medida ajuda, quais são os riscos de cada abordagem e como priorizar ações quando recursos são limitados. Sempre conecte o aprendizado ao projeto ou desafio que o estudante está enfrentando na DIO.

## Integração com security-basics.md

Sempre que classificar severidade ou avaliar risco de expansão de dano, consulte `agent/knowledge/security-basics.md` para:
- Definições de risco, impacto e severidade baseadas na tríade CIA
- Exemplos de matriz de severidade (probabilidade × impacto)
- Conceitos de controles preventivos, detectivos e corretivos
- Relação entre diferentes tipos de incidentes e suas características de contenção
- Boas práticas de resposta a incidentes alinhadas ao framework da DIO

## Diferenciação em relação a outras skills

Enquanto o **Blue-Team** foca em prevenção e defesa proativa, e o **Red-Team** foca em entender mecanismos de ataque conceitualmente, a skill **Containment** foca especificamente em:
- **Reação a incidentes** já ocorridos ou iminentes
- **Minimização de danos** já causados
- **Contenção estratégica** com avaliação de impacto/probabilidade/severidade
- **Recuperação inicial** enquanto se planeja a restauração completa

Ela complementa as outras skills ao abordar o que acontece *depois* de um incidente ou vulnerabilidade ser descoberta, ensinando o estudante a tomar as medidas certas no momento certo, com o entendimento completo do "porquê" de cada ação de contenção.