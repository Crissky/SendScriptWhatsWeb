# Enviar mensagens automaticamente no WhatsApp Web

O script permite enviar várias mensagens automaticamente na conversa que estiver aberta no WhatsApp Web.

> **Aviso:** Utilize este código com responsabilidade. O envio excessivo de mensagens pode violar os Termos de Serviço do WhatsApp e resultar em limitações temporárias da sua conta.

## Pré-requisitos

- Um navegador moderno (Google Chrome, Microsoft Edge, Firefox, etc.).
- Acesso ao WhatsApp Web.
- Uma conversa aberta.

## Como usar

### 1. Abra o WhatsApp Web

Acesse:

https://web.whatsapp.com/

Faça login normalmente e abra a conversa para a qual deseja enviar as mensagens.

### 2. Abra o Console do navegador

Pressione:

- **Chrome / Edge**
  - `F12`
  - ou `Ctrl + Shift + J`
  - ou `Ctrl + Shift + I` → aba **Console**

- **Firefox**
  - `F12`
  - ou `Ctrl + Shift + K`

### 3. Cole a função

Copie todo o conteúdo do arquivo js e cole no Console.

Pressione **Enter** para enviar cada linha como uma mensagem separada.

## Interrompendo o envio

Caso seja necessário interromper a execução, basta atualizar a página (`F5`). O script será interrompido imediatamente.

## Possíveis erros

### "Não há uma conversa aberta"

Abra uma conversa antes de executar o script.

### "Campo de mensagem não encontrado"

O WhatsApp Web pode ter alterado sua interface. Nesse caso, o script precisará ser atualizado.

### O botão de enviar não aparece

Espere o WhatsApp terminar de carregar a conversa e execute novamente.

## Observações

- O script envia uma mensagem por linha.
- Linhas vazias são ignoradas.
- O envio ocorre com um pequeno intervalo entre as mensagens.
- Não feche nem troque de conversa durante a execução.
