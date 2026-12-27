# Biblioteca de Templates em LaTeX

Modelos prontos em LaTeX para relatórios de laboratório, listas de exercícios, provas e atividades investigativas.

## Modelos disponíveis (futuramente)

| Modelo | Motor | Descrição | Pasta |
|---|---|---|---|
| Relatório de Laboratório | XeLaTeX | Estrutura completa com resumo, metodologia, tabelas e referências | `relatorio-laboratorio/` |
| Lista de Exercícios | LuaLaTeX | Layout limpo com numeração automática e espaço opcional para gabarito | `lista-exercicios/` |
| Roteiro Investigativo | XeLaTeX | Dossiê didático estruturado para atividades em sala de aula | `roteiro-investigativo/` |

## Como usar

### No Overleaf
1. Baixe o repositório (ou uma versão específica na aba **Releases**).
2. Suba o arquivo `.zip` da pasta do modelo desejado no Overleaf.
3. Em **Menu > Compiler**, selecione o motor indicado na tabela acima (ex.: **XeLaTeX**).

### Localmente
```powershell
cd relatorio-laboratorio
latexmk -xelatex main.tex
