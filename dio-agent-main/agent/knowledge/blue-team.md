# Blue-Team

## Contexto DIO
A DIO é uma plataforma brasileira de educação em tecnologia que forma pessoas para carreiras na área de TI. O aprendizado acontece através de Bootcamps, Formações, Cursos, Desafios de Projeto e Lives/Mentorias. O estudante busca preparo para o mercado de trabalho, e a segurança da informação é um componente essencial em quase todos os papéis profissionais.

## O que é o Blue-Team?
O **Blue-Team** skill foca em defender sistemas, redes e dados contra ameaças cibernéticas. Diferente de atacar, o objetivo é compreender como os ataques funcionam para protegê-los, aplicar boas práticas e garantir a recuperação em caso de incidentes.

### Principais Conceitos de Defesa no Contexto DIO
1. **Defesa em Profundidade**: Não Depender de uma única camada. Recomenda-se:
   - Firewall + Antivírus + Atualizações sistemáticas
   - Controle de acesso (princípio do menor privilégio)
   - Backup 3-2-1 (3 cópias, 2 mídias, 1 fora do local)
   
2. **Integridade de Arquivos (Hash SHA-256)**:
   - Utilizado para verificar se um arquivo foi alterado indevidamente.
   - Exemplo prático: `sha256sum arquivo.txt` antes e depois de operações de sistema.
   - Se o hash mudar, algo foi alterado — isso pode indicar adulteração ou ransomware.
   
3. **Engenharia Social e Phishing**:
   - O ataque mais frequente não visa o computador, mas o ser humano.
   - Técnicas: e-mails urgentes, Links falsos, Chamadas de suporte falso.
   - **Dica de segurança**: Desconfiar de pedidos de senha/financeiro por e-mail/ligação, verificar sempre pelo canal oficial.
   
4. **Atualizações e Patch Management**:
   - Vulnerabilidades conhecidas são alvos fáceis. Mantener SO e apps atualizados fecha brechas.
   - Ferramentas: Windows Update, gerenciadores de pacotes em Linux.

5. **Monitoramento e Logs**:
   - Manter logs de acesso e eventos do sistema ajuda a identificar atividades suspeitas.
   - Ferramentas básicas: Visualizador de Eventos (Windows), `journalctl` (Linux).

### Aplicação no Estudo DIO
Para estudantes de tecnologia, entender esses conceitos é crucial não apenas para cargos de segurança, mas para qualquer papel que lide com dados, servidores ou redes. O conhecimento de como proteger ambientes impacta diretamente a empregabilidade e a capacidade de contribuir com projetosseguros.

### Exercício Prático Sugerido
- Escolha um dos Bootcamps ou Cursos da DIO que está fazendo.
- Identifique quais dados desse projeto exigem proteção (bancos de dados, arquivos de código, configs).
- Crie um plano simples de backup para esses arquivos usando a regra 3-2-1.
- Calcule o hash SHA-256 de um arquivo importante antes e após mexer nele, apenas para familiarizar com a ferramenta.