# Análise gráfica semanal do WDO com Claude

Estrutura para organizar relatórios e estudos semanais do mini dólar (WDO) e orientar o Claude em análises top-down. O conteúdo é educacional: não constitui recomendação de investimento nem substitui gestão de risco.

## Como começar

1. No Claude, crie um Project chamado **Análise Gráfica WDO**.
2. Copie `INSTRUCOES_CLAUDE.md` para as instruções do Project.
3. Adicione como conhecimento do Project os arquivos de `referencias/` e, a cada semana, os novos gráficos/relatórios e o script NTSL vigente.
4. Use `modelos/template-analise-semanal.md` para pedir uma análise nova.
5. Salve cada análise em `analises/AAAA-MM-DD.md` e registre as operações/resultados em `registro/`.

> Este repositório não está conectado automaticamente ao Claude. Para disponibilizar os arquivos, faça upload no Project do Claude. Os anexos enviados na conversa original não foram copiados para o GitHub; veja `referencias/README.md`.

## Estrutura

- `INSTRUCOES_CLAUDE.md` — instruções para o Project Claude.
- `referencias/` — materiais-fonte e resumo do relatório-base.
- `modelos/` — template reutilizável de análise semanal.
- `analises/` — análises datadas, uma por semana.
- `registro/` — diário de operações e revisão dos cenários.
