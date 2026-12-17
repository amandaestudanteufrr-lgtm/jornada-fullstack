# Evidência 02 — GitHub (Minha Jornada Full Stack)

- Data: 17/12/2026
- Repositório: https://github.com/amandaestudanteufrr-lgtm/jornada-fullstack

## 1. Inicialização, commit e remoto
- Comandos executados: git init -b main, git add ., git diff --cached --stat, git commit -m "feat: adiciona jornada fullstack dockerizada", git remote add origin https://github.com/amandaestudanteufrr-lgtm/jornada-fullstack.git, git remote -v, git push -u origin main e git log --oneline.
- Resultado: commit inicial 9d9b911 registrado com 13 arquivos (273 inserções) e branch main enviada com sucesso para origin/main.
- Verificação visual: repositório público jornada-fullstack no GitHub exibindo os arquivos do projeto e o commit na branch main (anexar print aqui).

## 2. Explicações
- Por que não versionar node_modules nem dist: node_modules ocupa muito espaço e é reproduzível de forma determinística via package.json e package-lock.json (com npm ci); já dist/ é um artefato gerado no build, então versionar o código-fonte evita conflitos e mantém o histórico limpo.
- Diferença entre repositório local e remoto: o repositório local fica na máquina (~/jornada-fullstack/.git) onde você faz commits no dia a dia; o repositório remoto fica hospedado no GitHub (origin), servindo para backup, colaboração, revisão e acionamento de workflows como o GitHub Actions.
