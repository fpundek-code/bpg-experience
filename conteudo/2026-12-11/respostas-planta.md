# Respostas para quem comentar PLANTA (C001, post de 14/12)

**Regra:** responder no mesmo dia. Comentário respondido em até 1h ajuda o alcance do post.
**Quem responde:** conta grupo.bpg (voz "nós"). Na simulação, quem assina é o corretor.

---

## 1. Resposta pública no comentário

Alterne entre as três. Se a mesma frase se repetir muitas vezes, o Instagram pode tratar como spam.

- Te mandamos no direct agora. 📩
- Já está no seu direct, dá uma olhada.
- Enviado no direct! Lá a gente monta com os seus números.

---

## 2. Primeira mensagem no direct

> Oi, [nome]! Aqui é da BPG, obrigado pelo comentário.
>
> Para montar a simulação com os seus números, preciso de 3 respostas rápidas:
>
> *1.* Quanto você pensa em investir no imóvel? Pode ser uma faixa.
> *2.* Quanto teria de entrada hoje?
> *3.* O objetivo é morar, alugar ou revender na entrega?
>
> Com isso eu te mostro, lado a lado, como fica comprando pronto e comprando na planta.

**Se responder só o valor:** "Perfeito. E de entrada, mais ou menos quanto?"
**Se não quiser dizer valores:** "Sem problema. Te mando uma simulação com um valor de exemplo de Porto Belo e você ajusta depois."

---

## 3. Mensagem com a simulação

Preencher os campos entre colchetes. Na tabela, a fonte é a do C001.

> [Nome], segue a sua simulação ilustrativa:
>
> *Imóvel de R$ [valor]*, entrada de R$ [entrada]
>
> *Comprando pronto*
> Financiamento de R$ [saldo] desde o primeiro mês, a [taxa]% a.a.
> Parcela estimada: R$ [parcela]
>
> *Comprando na planta*
> Entrada parcelada direto com a construtora
> Mensais de R$ [mensal] durante a obra, com reajuste de [CUB ou INPC + 1%, conforme o contrato deste empreendimento]
> Na entrega, você escolhe: quitar, financiar o saldo, alugar ou vender
>
> Enquanto a obra anda, o dinheiro das parcelas futuras pode ficar rendendo na renda fixa até cada vencimento.
>
> _Simulação ilustrativa, sem TR, seguro e tarifas. Valorização não é garantida e depende do mercado. CRECI 12025-J._
>
> Quer que eu te mostre os empreendimentos que se encaixam nesses números?

**Antes de enviar, confira:**
- O índice de reajuste é o do contrato do empreendimento (CUB ou INPC + 1%). Nunca generalizar.
- Usar taxa de banco com fonte e data.
- Não prometer valorização nem dizer que "o aluguel paga a parcela". O certo é "ajuda a pagar".

---

## 4. Lembrete se não responder (48h depois, uma única vez)

> Oi, [nome]! Conseguiu ver a simulação? Se quiser, a gente marca uma visita ao decorado ou uma chamada de 15 minutos para ver as opções em Porto Belo.

Se continuar sem resposta, encerrar. Nada de terceira mensagem.

---

## 5. Dúvidas que costumam aparecer

**"Não tenho entrada."**
> Na planta, a entrada costuma ser parcelada direto com a construtora. Me diz quanto conseguiria por mês que eu vejo o que se encaixa.

**"E a segurança de comprar na planta?"**
> Antes de assinar, a gente te mostra o registro de incorporação no cartório, o histórico de entregas da incorporadora e o contrato com o índice de reajuste. Comprar na planta com tudo isso em mãos é comprar com segurança.

**"Qual a rentabilidade?"**
> Não trabalhamos com promessa de rentabilidade. O que dá para te mostrar é o preço de lançamento hoje, a tabela por etapa da obra e o aluguel de temporada da região, sempre com fonte.

---

## Montagem no ManyChat (copiar e colar)

**Gatilho:** Instagram, "Comentários no post". Escolher o post do C001 depois que ele publicar (14/12, 10h). Palavra-chave: `PLANTA`, sem diferenciar maiúscula e minúscula.

**Resposta pública:** ligar "responder comentário" com as 3 variações do item 1. O ManyChat sorteia entre elas.

**Mensagem 1 (DM de abertura):**
> Oi, {{first_name}}! Aqui é da BPG, obrigado pelo comentário. Para montar a simulação com os seus números, preciso de 3 respostas rápidas. Pode ser?

Botão: `Bora` (segue para as perguntas)

**Perguntas** (bloco "User Input", cada resposta salva num campo personalizado):
1. "Quanto você pensa em investir no imóvel? Pode ser uma faixa." → campo `valor_imovel`
2. "E de entrada, quanto teria hoje?" → campo `entrada`
3. "O objetivo é morar, alugar ou revender na entrega?" → botões `Morar` / `Alugar` / `Revender` → campo `objetivo`

**Fechamento:**
> Perfeito, {{first_name}}! Um corretor da BPG vai montar a sua simulação e te responde aqui ainda hoje.

**Ações no fim do fluxo:**
- Tag `lead_planta_c001`
- Notificar a equipe (e-mail ou app do ManyChat) com nome, @ e os 3 campos

**Sem resposta em 48h:** sequência de 1 mensagem só, com o texto do item 4. Depois disso, parar.

A simulação (item 3) é enviada por uma pessoa, não pelo robô. Ela depende do empreendimento e do índice de reajuste, então precisa de conferência.

---

## Registro dos leads

Anotar cada lead (nome, @, valor, entrada, objetivo, data) para medir quantos contatos o post gerou.
