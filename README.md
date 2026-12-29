# 📋 Painel Felipe Atendimento — OAB Santana de Parnaíba

> Ferramenta interna de uso diário para a equipe de Assistência Judiciária Gratuita da 247ª Subseção OAB — Santana de Parnaíba/SP.

🔗 **[Acessar o painel ao vivo](https://cassiakelly995-lab.github.io/respostaemail/)**

---

## O que é

**Painel Felipe Atendimento** é um sistema web de apoio ao atendimento jurídico gratuito. Centraliza em um único painel tudo que a equipe precisa durante o dia: mensagens padronizadas, fluxos de atendimento, ramais, endereços e diretrizes operacionais — sem depender de papel, planilhas ou memória.

Construído por necessidade real: antes deste painel, as informações estavam espalhadas em documentos físicos, e-mails e anotações avulsas.

---

## Funcionalidades

| Módulo | Descrição |
|---|---|
| 💬 Mensagens de Atendimento | Templates prontos por tipo de situação — copia e envia |
| ⚖️ Reclamação de Advogado | Protocolo passo a passo com orientações e bloqueios legais |
| 📄 Controle de Ofícios | Resposta padrão para ofícios recebidos do fórum |
| 📲 Encaminhamento | Mensagens para direcionar o assistido à secretaria |
| 🛡️ Assistido Exaltado | Respostas firmes e profissionais para situações de tensão |
| 🗓️ Agendamento | Link para o painel administrativo da subseção, sem login ou senha gravados |
| 🏛️ CIC Pirapora | Informações e documentação para atendimento presencial |
| 📨 Contato com Advogado | 5 abordagens institucionais graduadas por formalidade |
| 📞 Ramais OAB SP | Ramais internos por setor com cópia rápida |
| 🏛️ Telefones do Fórum | Todos os ramais do Fórum da Comarca organizados por vara |
| 📍 Endereços Úteis | Órgãos de Santana de Parnaíba e Pirapora do Bom Jesus |

---

## Por que foi construído

A equipe de AJ recebia diariamente demandas repetitivas com variações de contexto: assistidos exaltados, advogados sem contato, ofícios do fórum, encaminhamentos para o CIC. Cada situação exigia uma resposta específica e juridicamente correta.

Este painel elimina o tempo gasto procurando textos, discando ramais errados e consultando documentos físicos. Tudo está a um clique, padronizado e pronto para uso.

---

## Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Sem dependências externas no painel: fonte do sistema, sem Google Fonts, sem backend e sem gravar CPF ou dados do caso no aparelho.

Horários exibidos: Santana de Parnaíba, segunda a sexta, das 9h às 18h; CIC Pirapora do Bom Jesus, somente às sextas-feiras, das 9h às 12h.

Segurança aplicada: CSP, `referrer` desligado, `noindex`, links externos com `noopener noreferrer` e nenhuma credencial de agendamento no código. Como o repositório/link podem ser públicos, não coloque dados sigilosos, login ou senha neste projeto.

Design Premium local e fácil de navegar: foto da subseção no hero, fundo branco, marinho/cobalto/Microsoft, busca grande “O que você precisa?”, início com 4 botões grandes (Atender pessoa, Reclamação advogado, Falar advogado, Telefones/endereços), menu com nomes curtos, botão “← Início” visível fora da tela inicial e botões de copiar grandes. As 38 mensagens estão em tom humano, acolhedor e formal, preservando fatos, horários, endereços e telefones.

Privacidade no aparelho: aviso de dados sigilosos, campos do caso sanitizados e nunca gravados, CPF removido dos campos de nome/relato, botão para limpar o caso, cortina de bloqueio de privacidade (não é login), links validados e impressão sem os dados do caso.

---

## Como usar

1. Acesse **[cassiakelly995-lab.github.io/respostaemail](https://cassiakelly995-lab.github.io/respostaemail/)**
2. Navegue pelas abas conforme o tipo de atendimento
3. Clique em **Copiar** para copiar a mensagem ou informação desejada
4. Cole diretamente no WhatsApp, e-mail ou sistema interno

---

## Contexto

Desenvolvido por **Cássia Kelly Lins Reis** — Assistente Administrativa da 247ª Subseção OAB Santana de Parnaíba, com mais de 10 anos na equipe de Assistência Judiciária Gratuita. Projeto 100% autodidata, construído para resolver um problema real do dia a dia operacional.

---

*Este repositório faz parte de um ecossistema de ferramentas internas desenvolvidas para a OAB Santana de Parnaíba.*
