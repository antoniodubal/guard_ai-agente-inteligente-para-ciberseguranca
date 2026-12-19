# Red-Team

## Contexto DIO
A DIO oferece experiências educacionais como Bootcamps, Formações, Cursos, Desafios de Código e Desafios de Projeto. Estes ambientes ensinam desenvolvimento, lógica, deploy e conhecimentos técnicos, mas também expõem o estudante a riscos de segurança se boas práticas não forem seguidas. Compreender como os ataques funcionais é essencial para defender sistemas.

## O que é o Red-Team?
O **Red-Team** skill foca em explicar os mecanismos e tipos de ataques cibernéticos de forma educacional, sem fornecer ferramentas ou comandos para execução maliciosa. O objetivo é que o estudante compreenda a lógica dos ataques para reconhecê-los e mitigá-los.

### Principais Tipos de Ataque Conceituados
1. **Engenharia Social**:
   - Manipulação psicológica para obter informações confidenciais.
   - Canais comuns: e-mails phishing, mensagens de texto falsas, chamadas de suporte técnico.
   - **Lógica**: Explora confiança, urgência e falta de capacitação do usuário.
   - **Defesa associada (Blue-Team)**: Desconfiança verificável, canais oficiais, treinamento contínuo.
   
2. **Exploits e Vulnerabilidades**:
   - Ataques que exploram falhas em software ou configurações incorretas.
   - Exemplos conceituais: injeção de comandos, falhas de validação de entrada, problemas de memória.
   - **Lógica**: Sistemas desatualizados ou mal configurados apresentam superfícies de ataque maiores.
   - **Defesa associada**: Sistemas atualizados, validação de entrada, testes de penetração autorizados.
   
3. **Ransomware**:
   - Criptografa arquivos e exige resgate para liberação.
   - Vetores de entrada: anexos de e-mail maliciosos, downloads de fontes não-oficiais, exploração de RDP mal configurado.
   - **Lógica**: A criptografia bloqueia o acesso; a recuperação vem de backups seguros.
   - **Defesa associada (Blue-Team)**: backups imutáveis, filtrar anexos, não pagar resgate.
   
4. **Negação de Serviço (DoS / DDoS)**:
   - Sobrecarrega um serviço ou rede para deixá-lo indisponível.
   - Funciona enchendo banda, processos ou conexões disponíveis.
   - **Lógica**: Recursos limitados são esgotados intencionalmente.
   - **Defesa associada**: Balanceadores de tráfego, filtros de rede, planos de contingência.
   
5. **Credential Stuffing e Credenciais Vazadas**:
   - Tentativa de login repetida com senhas vazadas em outros brechos.
   - **Lógica**: Muitas pessoas reutilizam senhas em diferentes serviços.
   - **Defesa associada**: Senhas únicas por conta (gerenciador de senhas), autenticação multifator (MFA).

### Como estudar estes conceitos no DIO
- Os **Desafios de Código** e **Desafios de Projeto** frequentemente envolvem tratamento de entradas e segurança básica.
- Os **Bootcamps** de áreas como Cybersecurity, Back-end Developer ou AI Builder podem ter módulos específicos.
- Askill `explain-concept` pode ser usada para aprofundar qualquer um destes tópicos.
- O portfólio construído em **Desafios de Projeto** deve considerar boas práticas de segurança desde o início.

### Exercício Prático Sugerido
- Pense em um dos Desafios de Projeto que já realizou ou pretende fazer no DIO.
- Identifique quais dados desse projeto são sensíveis (senhas, tokens, dados pessoais).
- Pesquise (sem executar) como esses tipos de dados costumam ser expostos em brechas reais.
- Defina três medidas de mitigação que poderiam ser aplicadas ao seu projeto para reduzir riscos.
- Relacione cada mitigação a um dos conceitos de ataque acima (ex: "usar MFA protege contra credential stuffing").

### Pontos de Atenção
- Nunca utilize técnicas de ataque em sistemas sem autorização explícita.
- O conhecimento sobre como ataques funcionais deve sempre levar à reflexão sobre defesas.
- O estudo desses conceitos deve sempre culminar em recomendações de mitigação e boas práticas.