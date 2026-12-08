# Cuida+ – Agendamento de consultas

Site de uma clínica fictícia (Cuida+) desenvolvido em grupo para o Desafio Extensionista do curso de Análise e Desenvolvimento de Sistemas da Unisinos. O layout foi feito a partir de um protótipo no Figma.

Este repositório é um fork do projeto do grupo: [beferrasso-dev/CuidaMais](https://github.com/beferrasso-dev/CuidaMais).

## Minha parte

Fiquei com a tela de **agendamento e confirmação de consulta**:

- calendário do mês, com navegação entre meses e bloqueio de dias passados e fins de semana
- lista de horários livres do médico escolhido
- escolha da modalidade (presencial ou telemedicina)
- resumo da consulta com local, forma de pagamento e valor
- confirmação do agendamento e redirecionamento para o histórico

Arquivos:

| Arquivo | O que faz |
| --- | --- |
| `agenda.html` | Estrutura da página |
| `agenda.css` | Estilos da página |
| `agenda.js` | Classe `AgendaPage`: monta a tela e trata as ações do usuário |
| `Calendario.js` | Classe `Calendario`: lógica das datas (grade do mês, dias disponíveis, formatação) |

O restante do site (login, lista de médicos, histórico, avaliações) foi feito pelos outros integrantes e está na pasta `cuida-mais`.

## Tecnologias

HTML, CSS e JavaScript, sem frameworks. Protótipo no Figma.

## Como rodar

No projeto do grupo, os arquivos da agenda ficam dentro de `cuida-mais`:

- `agenda.html` na raiz de `cuida-mais`
- `agenda.css` em `cuida-mais/css/`
- `agenda.js` em `cuida-mais/js/pages/`
- `Calendario.js` em `cuida-mais/js/utils/`

Depois é só abrir o `cuida-mais/index.html` no navegador (ou usar a extensão Live Server do VS Code).
