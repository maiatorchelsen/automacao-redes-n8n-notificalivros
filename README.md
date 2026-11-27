# Notificações de lançamentos de livros

Automação em n8n que consulta a Google Books API e envia pelo Telegram os livros em português que correspondem a uma lista de autores e aos critérios de publicação configurados no fluxo.

## 1. Sobre o projeto e problema resolvido

Acompanhar lançamentos de vários autores manualmente exige consultar diferentes fontes com frequência. Este workflow reúne as buscas em uma única execução e envia uma mensagem no Telegram quando encontra livros que atendem aos filtros definidos.

O ganho prático é centralizar a consulta e receber os resultados em um canal de fácil acesso. O workflow pode ser executado manualmente ou por um agendamento semanal.

## 2. Arquitetura e fluxo de funcionamento

```mermaid
flowchart LR
    A["Execução manual<br/>Execute workflow"] --> C["Lista de autores"]
    S["Schedule Trigger<br/>Sábados às 10h"] --> C
    C --> B["Google Books API"]
    B --> D["Separar resultados"]
    D --> E{"Autor informado?<br/>Publicação em 2025/2026?<br/>Idioma pt?"}
    E -- Sim --> F["Enviar detalhes pelo Telegram"]
    E -- Não --> G["Descartar resultado"]
```

O workflow tem dois triggers: **When clicking ‘Execute workflow’** inicia uma execução manual, e **Schedule Trigger** inicia uma execução automática todos os sábados às 10h, no fuso horário configurado na instância do n8n. O agendamento só funciona quando o workflow está ativo. O arquivo exportado está inativo inicialmente; ative-o no n8n para habilitar as execuções agendadas.

Em cada execução, o workflow consulta até 40 resultados por autor, restringindo a busca ao idioma português. Para cada resultado, verifica se há autor, se a data de publicação corresponde a 2025 ou 2026 e se o idioma começa com `pt`. Os resultados aprovados são enviados como mensagem HTML com título, autor, editora, data, trecho da descrição e link.

Os autores configurados atualmente são Stephen King, Ali Hazelwood, Freida McFadden, Raphael Montes e Alice Feeney. A lista pode ser alterada no nó **Code in JavaScript** do workflow.

## 3. Tecnologias e APIs utilizadas

- **n8n** — criação e execução do workflow.
- **JavaScript** — geração das consultas por autor.
- **Google Books API** — busca de livros e metadados.
- **Telegram Bot API** — envio das notificações.
- **HTTP/HTTPS** — comunicação com as APIs.

## 4. Pré-requisitos e como executar

1. Tenha acesso a uma instância do n8n e a um bot do Telegram.
2. No n8n, importe o arquivo [`livros notificacao.json`](./livros%20notificacao.json).
3. Configure as credenciais usadas pelo workflow:
   - **Google Books:** crie uma credencial de autenticação por consulta HTTP (*HTTP Query Auth*) com sua chave da API, usando o parâmetro `key`.
   - **Telegram:** crie uma credencial do Telegram com o token do bot.
4. No nó **Send a text message**, configure o `Chat ID` de destino. Não compartilhe o token do bot nem chaves de API.
5. Salve o workflow e clique em **Execute workflow** para testar manualmente. Para habilitar o agendamento semanal, ative o workflow no n8n; a execução ocorrerá aos sábados às 10h, conforme o fuso horário configurado na instância.

Este projeto não usa um arquivo `.env`: as credenciais são cadastradas e armazenadas no gerenciador de credenciais do n8n. Não inclua tokens ou chaves no arquivo exportado nem no repositório.

## 5. Demonstração

Após executar o workflow, registre uma captura da mensagem recebida no Telegram e, se possível, do fluxo no n8n. Adicione as imagens ao repositório e atualize os caminhos abaixo:

- **Mensagem no Telegram:** `docs/imagens/notificacao-telegram.png`
- **Workflow no n8n:** `docs/imagens/workflow-n8n.png`

As imagens ainda precisam ser adicionadas; não há capturas de execução neste repositório.

## 6. Melhorias futuras

- Registrar livros já notificados para evitar mensagens repetidas.
- Permitir configurar autores e período de publicação sem editar o código do workflow.
