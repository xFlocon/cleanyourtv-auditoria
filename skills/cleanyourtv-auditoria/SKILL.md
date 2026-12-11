---
name: cleanyourtv-auditoria
description: Audita firmware e possíveis malwares em Android TV e Google TV com REA; combina CleanYourTV com contenção, Home sem anúncios, diagnóstico de streaming, testes de controle IR e verificação após reiniciar.
---

# CleanYourTV com auditoria

1. Carregue a skill `cleanyourtv` pelo ID exato, salvo se já estiver no contexto. Leia o `references/PROMPT.md` dessa skill para o procedimento original. Aplique suas regras de consentimento, preservação e restauração. A menção desta skill não autoriza conectar, instalar nem alterar um aparelho.
2. Leia `references/prompt-cleanyourtv-auditoria-firmware.txt`, relativo a esta skill. Use as seções de inventário, contenção, Home e streaming conforme o pedido. Trate os casos MXQ e BTV como histórico e exemplos; não reutilize destinos, decisões de remoção ou resultados sem confirmar o aparelho e seu estado atual.
3. Para análise de APKs, binários ou imagens, carregue `reverse-engineer-anything` e use as ferramentas REA disponíveis. Registre cobertura e dependências que falharam. Complemente com ferramentas locais já instaladas. Examine artefatos sem executá-los; compare hashes, assinaturas, permissões, persistência e atividade observada. Diferencie malware confirmado, indícios e configuração insegura.
4. Se o pedido for só auditoria, fique na coleta somente leitura. Se houver autorização para intervir, preserve apps e funções solicitados, faça backup e prepare restauração. Não desinstale pacotes de sistema, não use root, não grave firmware. Guarde amostras suspeitas localmente. Remova componentes de terceiros apenas com autorização específica; verifique pacote, processo, porta associada e funções essenciais após o reboot autorizado.
5. Entregue achados com evidências, alterações, testes e lacunas. Home sem anúncios, atualização de app e remoção de um pacote não comprovam integridade do firmware. Confirme estado do ADB e oriente revogar autorizações quando terminar.
6. Ao criar ou atualizar a Home personalizada, siga os testes da seção 2: navegação, edição do dock, brilho por ícone e atualização automática da lista de apps após o desbloqueio do Android ou mudanças de pacote.
7. Após mudanças, teste a abertura de cada app preservado conforme a seção 3. Se houver autorização para reiniciar, repita os testes e execute a verificação pós-boot da seção 2. Registre os testes que não puder executar.
8. Para manter apps opcionais disponíveis sob demanda, avalie a restrição reversível de atividade em segundo plano da seção 2. Aplique só aos pacotes autorizados, após confirmar que não sustentam funções do aparelho ou do cliente.
