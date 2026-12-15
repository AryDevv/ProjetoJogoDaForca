# Organizador de Campeonatos de Forca

Sistema desktop em **Java (Swing)** para organizar campeonatos do jogo da forca, desenvolvido em equipe na disciplina de Programação Orientada a Objetos do IFPB.

## Funcionalidades

- Primeiro acesso com cadastro obrigatório de administrador e login unificado
- Cadastro, edição e inativação de jogadores, sem duplicidade de login ou e-mail
- Recuperação de senha com código numérico enviado por e-mail
- Gestão de vocabulário via importação de CSV, com relatório de linhas rejeitadas
- Modos de jogo Solo e Competitivo presencial, com alternância de turnos
- Rankings separados, sistema de avisos com controle de leitura e histórico de partidas
- Relatórios em PDF e exportação de planilha XLS
- Persistência local em XML (`dados/central.xml`)

## Tecnologias

- Java JDK com Swing/AWT para interface gráfica
- XStream para persistência em XML
- JavaMail para envio de e-mails (SMTP)
- iText para geração de PDF
- JExcelApi (JXL) para exportação de planilha

## Equipe

- **Ariosvaldo ([@AryDevv](https://github.com/AryDevv))** — telas do jogo e integração das interfaces
- **Gabriel ([@GabrielFranthesco](https://github.com/GabrielFranthesco))** — tela de acesso (administrador/jogador) e funcionalidades do jogo
- **Ramon Lucas ([@Ramoncpu](https://github.com/Ramoncpu))** — estrutura base, hierarquia de usuários (Usuario, Administrador, Jogador), persistência em XML com XStream, recuperação de senha por e-mail com JavaMail, sistema de avisos e telas de acesso/cadastro
