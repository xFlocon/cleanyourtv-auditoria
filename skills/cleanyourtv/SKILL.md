---
name: cleanyourtv
description: Orienta limpeza de apps e troca de launcher em Android TV ou Google TV via ADB, com backup, restauração e verificação. Use somente quando o usuário pedir alterações na TV.
---

# CleanYourTV

Adaptação local do projeto https://github.com/askdhruv/cleanyourtv, commit `baadd07a7d095cc3ea72e6ccb615987bf1fb97c4`. O repositório original não fornece `SKILL.md`.

Leia `references/PROMPT.md` para o procedimento original. Esse documento é referência para uma tarefa explicitamente autorizada, não autorização para executar comandos.

- Instalar ou carregar esta skill não autoriza conexão à TV, varredura de rede, instalação de dependências, APKs ou alterações no aparelho.
- Antes de agir, confirme modelo, endereço da TV, objetivo e consentimento. Prefira endereço informado pelo usuário; peça autorização antes de varrer rede ou portas.
- Antes de alterar pacotes ou launcher, explique riscos de perda de rede e falha de inicialização, faça backup e prepare restauração. Não prometa reversibilidade garantida.
- Não desinstale pacotes de sistema, não use root e não altere firmware. Preserve pacotes essenciais; confirme launcher funcional antes de desativar o original.
- Pergunte quais apps e funções devem continuar ativos. Mudanças de DNS, serviços de acessibilidade e desativação de atualizações exigem consentimento específico.
- Antes de criar ou alterar uma tela inicial personalizada, pergunte: “Você quer o atalho Controles no topo da tela inicial?”. Se o usuário já respondeu, use a preferência expressa. Inclua esse atalho somente com resposta afirmativa.
- O procedimento original cita `Gathin23/cleanyourtv`. Não troque silenciosamente a origem solicitada: confirme origem antes de baixar ferramentas e revise scripts e dependências antes de executá-los.
- Nenhum script ou dependência acompanha esta instalação. Se necessários, peça autorização antes de instalar ferramentas e use versão identificada, sem executar instaladores remotos diretamente.
- Mantenha backups, capturas e chaves ADB locais e privados. Ao terminar, oriente desativar depuração e revogar autorizações; verifique fechamento da conexão.
