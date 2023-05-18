## Testes em Staging

### Pré Requisitos

Tendo em vista que o telefone de staging (+5511970721044) está cadastrado em um único branch_id (01GFPBDTDN6ZY0YEZSH8VFHPA4), criamos
uma rota que troca o branch ao enviar/receber mensagens desse telefone:

https://api.staging.v2.pedidopago.com.br/ms-erp-gateway/docs#put-/ms-erp-gateway/v1/messages/replace-branch

![image](https://github.com/pedidopago/wabaman-contrib/assets/1563110/4c9f9d31-0358-48d0-90f8-06bca3da25f3)
No exemplo acima, eu cadastrei para toda vez que mensagens sejam trocadas com o meu telefone, estas mensagens estarão na API no branch_id `01EM2CNQFTXQVBBRXZPZJAV3RT`.

### Enviar Mensagens

O Meta tem uma regra para iniciar conversas com um cliente. Caso a conversa não tenha sido iniciada pelo cliente (nas últimas 24h),
só será possível enviar mensagens de template. Em nossa implementação, criamos um safe degradation para este caso, que envia um template antes da mensagem de texto|documento|imagem para 