## Testes em Staging

### Pré Requisitos

Tendo em vista que o telefone de staging (+5511970721044) está cadastrado em um único branch_id (01GFPBDTDN6ZY0YEZSH8VFHPA4), criamos
uma rota que troca o branch ao enviar/receber mensagens desse telefone:

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#put-/ms-erp-gateway/v1/messages/replace-branch

```jsonc
{
  "business_branch_id": "01GFPBDTDN6ZY0YEZSH8VFHPA4", // branch id do telefone 5511970721044
  "business_phone_number": "5511970721044",
  "business_store_id": "01EM2CNQFJG4VWS5BMT8B2H6YF", // store id do telefone 5511970721044
  "client_branch_id": "01GQ7XWCC2QK3RMJ10ATGRNMDG", // branch id da filial/matriz da farmacia
  "client_phone_number": "XXYYZZZZZZZZZ" // telefone do cliente teste
}
```

![image](https://github.com/pedidopago/wabaman-contrib/assets/1563110/a513a74f-20ea-4deb-ab9d-fd1998a8f18f)
No exemplo acima, eu cadastrei para toda vez que mensagens sejam trocadas com o meu telefone, estas mensagens estarão na API no branch_id `01GQ7XWCC2QK3RMJ10ATGRNMDG` (que o meu token tem acesso).

### Enviar Mensagens

O Meta tem uma regra para iniciar conversas com um cliente. Caso a conversa não tenha sido iniciada pelo cliente (nas últimas 24h),
só será possível enviar mensagens de template. Em nossa implementação, criamos um safe degradation para este caso, que envia um template antes da mensagem de texto|documento|imagem para o cliente.

Exemplo de Envio de Mensagem:

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#post-/ms-erp-gateway/v1/message

![image](https://github.com/pedidopago/wabaman-contrib/assets/1563110/90f81bed-c8e4-485c-86cc-c6eaf62fe5b5)

Exemplo de template simples:
```jsonc
{
  "to": "XXYYZZZZZZZZZ",
  "type": "template",
  "read_messages": true, // automaticamente marcar mensagens anteriores que o cliente enviou como lidas
  "agent_name": "John Doe", // é possível enviar o nome do colaborador que enviou esta mensagem
  "template": {
    "name": "boas_vindas",
    "language": {
      "code": "pt_BR"
    }
  }
}
```

### Receber Mensagens

Uma informação detalhada da estrutura de resposta das mensagens está em:

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#get-/ms-erp-gateway/v1/messages/sync

`GET /ms-erp-gateway/v1/messages/sync`

![image](https://github.com/pedidopago/wabaman-contrib/assets/1563110/c4a0f6a8-b686-4d84-bb51-db749839bf50)

### Remover mensagens já lidas

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#delete-/ms-erp-gateway/v1/messages/sync

![image](https://github.com/pedidopago/wabaman-contrib/assets/1563110/fc6fe3c6-93e1-457a-91b3-03cf1b531650)

### Criar/Atualizar o ERP ID de uma Inquiry

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#put-/ms-erp-gateway/v1/inquiry/erpid

POST  https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/v1/inquiry/erpid
```json
{
  "inquiry_id": "01H1MEMX6S9Q0EB6YWAT66NT1B",
  "erp_id": "123456A"
}
```

### Criar/atualizar orçamentos

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#put-/ms-erp-gateway/v1/inquiry/quotation
