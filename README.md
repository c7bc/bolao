# Bolão Online

Aplicação web para consultar concursos, organizar participações e administrar a operação do bolão. O monorepositório reúne uma interface Next.js e uma API Express.

![Fluxo da aplicação, da consulta à operação.](docs/preview.webp)

<sub>Fluxo da aplicação, da consulta à operação.</sub>

[Estudo de caso](https://www.danielneri.pro/pt/work/bolao-online) · [Frontend](frontend/) · [Backend](backend/)

## Como o sistema se divide

| Área | Escopo |
| --- | --- |
| Interface pública | Concurso, regulamento e perguntas frequentes. |
| Conta e operação | Fluxos separados de participante, colaborador e administração. |
| API | Jogos, usuários, permissões e integração de pagamentos. |

## Execução local

O comando install:all em [package.json](package.json) instala as dependências dos dois serviços. Antes de iniciar a aplicação, configure uma base local e integrações de teste.

~~~sh
npm ci
npm run install:all
npm run dev
~~~

O comando npm run build compila ambos os serviços. A demonstração do portfólio apresenta as telas públicas.
