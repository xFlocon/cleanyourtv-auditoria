# CleanYourTV com auditoria

Skill para OpenCode que complementa o CleanYourTV com inventário e auditoria defensiva de Android TV e Google TV, limpeza autorizada, diagnóstico de streaming e configuração da Home. O roteiro inclui edição de favoritos, efeitos do dock e menus de toque longo.

## Créditos

**CleanYourTV é obra de [Gathin](https://github.com/Gathin23) e dos [colaboradores do projeto original](https://github.com/Gathin23/cleanyourtv/graphs/contributors).** Consulte [o repositório original](https://github.com/Gathin23/cleanyourtv) para o launcher, ferramentas e documentação. Esta é uma adaptação independente para OpenCode. O procedimento base veio da [revisão `baadd07`](https://github.com/askdhruv/cleanyourtv/tree/baadd07a7d095cc3ea72e6ccb615987bf1fb97c4). A licença e o aviso de copyright originais estão em [LICENSE](LICENSE).

## Uso no OpenCode

Clone este repositório e copie as pastas [`skills/cleanyourtv`](skills/cleanyourtv) e [`skills/cleanyourtv-auditoria`](skills/cleanyourtv-auditoria) para `~/.config/opencode/skills/`. Se já houver uma instalação, revise as diferenças antes de substituir arquivos. Em uma nova sessão, invoque `@cleanyourtv-auditoria`.

Para análise de APKs, binários ou imagens, o roteiro usa a skill `reverse-engineer-anything` e o [REA](https://github.com/morluto/rea), instalados separadamente. As skills são instruções; este repositório não inclui instaladores, APKs ou ferramentas ADB.
