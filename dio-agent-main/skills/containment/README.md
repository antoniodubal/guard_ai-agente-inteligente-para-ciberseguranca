# Skill Containment: Medidas de Contenção de Danos

## O que é esta skill?

O **Containment** é a skill de especialista em medidas de contenção de danos do DIO Agent. Quando você enfrenta um incidente, vazamento, falha ou qualquer situação que esteja causando ou possa causar danos aos seus sistemas, dados ou projetos, esta skill atua como seu mentor em contenção — ajudando a entender o que aconteceu, avaliar a situação e tomar as medidas certas para minimizar impactos adicionais.

Pense nela como um especialista em "bombeiro" técnico: não é sobre evitar que incêndios aconteçam (isso é da skill Blue-Team), mas sobre saber conter o fogo assim que ele começa, evitar que se espalhe e proteger o que ainda pode ser salvo.

## Quando usar

Use o Containment quando você estiver lidando com ou tiver dúvidas sobre:

- **Incidentes já ocorridos:** Vazamento de dados, corrupção de arquivos, acesso não autorizado descoberto
- **Situações iminentes:** Suspeita de comprometimento, comportamento estranho no sistema, alertas de segurança
- **Necessidade de minimizar danos:** Já viu algo acontecer e precisa evitar que piore
- **Recuperação inicial:** Primeiros passos após um incidente antes de buscar ajuda especializada
- **Projetos da DIO:** Situações em seus desafios ou bootcamps onde algo deu errado e precisa conter
- **Laboratórios:** Incidentes em ambientes de teste que possam afetar dados ou configurações

## Exemplos de perguntas que essa skill responde

| Sua pergunta | O que o agente vai te ajudar a fazer |
|---|---|
| "Como contenho a propagação de um vazamento de dados após descobrir que uma API key foi exposta?" | Identificar o alcance, revogar a key, verificar o que foi acessado, tomar medidas para evitar uso indevido futuro |
| "O que fazer após descobrir que uma senha administrativa foi vazada?" | Planejar a rotação de senhas, verificar quais contas foram afetadas, implementar medidas adicionais de segurança |
| "Como minimizar o impacto de um ransomware já instalado em meu computador?" | Isolar o sistema, verificar backups, documentar o que foi afetado, evitar pagar resgate, planejar recuperação |
| "Descobri que um arquivo sensível foi alterado indevidamente no meu projeto da DIO, o que faço?" | Verificar o que foi alterado, restaurar de backup se necessário, implementar controle de versão, prevenir repetições |
| "Há um comportamento estranho no meu servidor de desenvolvimento, como contenho antes que piora?" | Analisar logs, isolar serviços afetados, verificar quais sistemas estão comprometidos, tomar medidas imediatas de contenção |
| "Commit acidentalmente expôs credenciais do banco de dados no Git, o que faço agora?" | Revogar credenciais, rotacionar senhas, remover do histórico do Git se possível, avisar equipe, implementar prevenção |

## O que você vai aprender

Ao usar esta skill, você vai entender como pensar estrategicamente sobre contenção de danos, incluindo:

- **Avaliação rápida de situação:** Como olhar para uma situação de dano e entender rapidamente o que está em jogo (usando a tríade CIA: confidencialidade, integridade, disponibilidade)
- **Priorização de contenção:** Quando o dano é maior, o que deve ser feito primeiro quando recursos são limitados
- **Medidas de contenção imediatas:** Passos que podem e devem ser feitos imediatamente para evitar piora
- **Documentação de incidentes:** Por que registrar o que aconteceu é crítico para contenção e recuperação
- **Relação entre contenção e recuperação:** Como as medidas de contenção se conectam ao plano de recuperação completo
- **Lições aprendidas:** Como garantir que o mesmo tipo de dano não aconteça novamente

**Importante:** O foco sempre está em **ações práticas e estratégicas** para minimizar danos. O agente vai te ensinar a pensar sobre contenção, não apenas dar listas de verificação genéricas.

## Como funciona na prática

1. **Você descreve uma situação** de dano, incidente ou risco nos seus sistemas, dados ou projetos
2. **O agente analisa o contexto** da sua situação — qual o ativo em jogo, qual o tipo de dano, qual o estágio do incidente
3. **O agente avalia impacto, probabilidade e severidade** — usando a tríade CIA (confidencialidade, integridade, disponibilidade) e a matriz de severidade do `security-basics.md`
4. **O agente orienta medidas de contenção** explicando o raciocínio por trás de cada recomendação
5. **Imediatamente após cada medida:** O agente explica como aquela ação específica ajuda a conter o dano — esse é o ponto crucial: toda medida de contenção tem um propósito estratégico claro
6. **Você aprende a pensar sobre contenção** — não apenas o que fazer, mas por que cada medida importa e como priorizar quando não pode fazer tudo de uma vez

## A lógica da contenção: Entender → Avaliar → Contener

Cada orientação da skill segue este padrão:

```
[[Análise do contexto da situação]]
    ↓
[[Avaliação de Impacto/Severidade/Probabilidade]]
    ↓
[[Medida de contenção específica]]
    ↓
[[Por que essa medida ajuda]] (a explicação conecta ao cenário do estudante)
    ↓
[[Próximos passos ou ponto de atenção]]
```

**Exemplo prático:**
- Você pergunta: "Como contenho vazamento de API key?"
- Agente analisa: "Sua API key exposta pode permitir acesso não autorizado a serviços e cobranças" (contexto + impacto)
- Agente avalia: "Severidade: Alta (potencial acesso não autorizado e financeiro)" + "Probabilidade: Alta (key já está exposta)"
- Agente orienta: "Medida inmediata: Revogar a key expirada e gerar nova" + "Por que: Impede que o token atual seja usado" + "Próximo passo: Rotacionar todas as credenciais que usavam essa key"

## Integração com seus estudos na DIO

Esta skill foi desenhada para ser extremamente prática na sua jornada na DIO:

- **Desafios de Projeto:** Ao construir projetos, aprender a conter erros e incidentes desde o início é crucial para entregas confiáveis
- **Bootcamps e Cursos:** Módulos de desenvolvimento, deploy e operações frequentemente lidam com situações onde contenção de erros é necessário
- **Portfólio:** Demonstrar que você sabe lidar com incidentes e minimizar danos valoriza muito seu perfil profissional
- **Mentoria:** Entender contenção ajuda você a guiar colegas que estejam enfrentando dificuldades em projetos
- **Consciência operacional:** Desenvolver o hábito de pensar "e se algo der errado?" e já ter um plano de contenção pronto

## Conexão com outras skills

A skill **Containment** trabalha em conjunto com:

- **Blue-Team:** Enquanto o Blue-Team foca em **prevenir** que incidentes aconteçam (defesa proativa), o Containment foca em **conter** quando eles ocorrem (reação estratégica)
- **Red-Team:** Enquanto o Red-Team ajuda a **entender como ataques acontecem** conceitualmente, o Containment ensina o que fazer **depois** de descobrir uma vulnerabilidade ou incidente
- **Vulnerability-Analysis:** O Containment foca na fase **de resposta e contenção** após a análise de vulnerabilidade ter identificado um problema

Juntas, elas formam um ciclo completo: **Prevenir (Blue) → Entender ataque (Red) → Analisar vulnerabilidade → Conter dano (Containment) → Recuperar e fortalecer**.

## Pontos-chave que o agente vai enfatizar

- **Ação imediata vs. planejamento:** Quando e como agir imediatamente para conter, e quando é melhor pausar para avaliar antes de agir
- **Não entrar em pânico:** Como manter o foco e seguir o processo de avaliação mesmo em situações estressantes
- **Documentação é sua amiga:** Por que registrar cada passo do processo de contenção ajuda na recuperação e em lições aprendidas
- **Backup e restauração são seus melhores amigos:** A importância de backups atualizados e íntegros na hora da contenção
- **Cada situação é única:** Por que soluções prontas raramente funcionam — o agente vai te ensinar a avaliar seu caso específico
- **Aprenda com cada incidente:** Como garantir que o conhecimento de contenção de cada situação melhore sua preparação para o próximo

---

**Lembre-se:** O objetivo não é ser perfeito em evitar todos os problemas (isso é impossível), mas sim desenvolver a capacidade de **pensar estrategicamente sobre contenção** quando problemas surgirem — o que torna você um profissional mais resiliente e preparado para o mercado de tecnologia, onde saber lidar com o inesperado é tão importante quanto construir coisas que funcionem.