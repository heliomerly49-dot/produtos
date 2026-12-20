# App de mensagens para conquista — Desenho

Data: 2026-12-20
Status: aguardando aprovação do dono

## 1. Intenção e o porquê

Um mini aplicativo, vendido por assinatura na Hotmart, que ajuda homens a se
comunicar melhor com uma mulher que querem conhecer ou com a ex que querem
reconquistar. O cliente preenche uma vez um perfil sobre si mesmo (trabalho,
hobbies, qualidades, jeito de conversar) e, no dia a dia, envia prints —
da conversa ou do perfil dela no Instagram — e recebe mensagens prontas para
copiar, com charme e confiança, no jeito dele.

O valor que justifica o preço é a **personalização**: as mensagens partem de
algo real (o que ela escreveu, o que aparece no perfil dela) e soam como ele.
Por isso o app usa IA com leitura de imagem, e não modelos fixos.

## 2. Objetivos

- Responder uma conversa em andamento a partir de um print, em segundos.
- Criar uma primeira mensagem para alguém novo, opcionalmente a partir do print
  do perfil dela no Instagram.
- Criar uma mensagem para reabrir contato com a ex, levando em conta o término.
- Vender por assinatura na Hotmart, com acesso liberado, renovado e encerrado
  automaticamente conforme a assinatura.
- Funcionar bem no celular, pelo navegador, sem instalar nada.

## 3. Fora do escopo (agora)

- App nas lojas (App Store / Google Play).
- Histórico de conversas ou de mensagens geradas.
- Login com senha, recuperação de senha, cadastro fora da Hotmart.
- Painel administrativo (o dono acompanha vendas pela própria Hotmart).
- Outros idiomas além do português do Brasil.

## 4. Anti-objetivos (o que tornaria o produto um fracasso, mesmo funcionando)

- **Manipulação.** O app não sugere pressão, chantagem emocional, provocar
  ciúme, insistência após um "não", nem técnicas para "quebrar resistência".
  Sedução, sim: charme, humor, confiança, interesse genuíno.
- **Desrespeito a limites.** Se o print ou o contexto mostram que ela pediu
  para não ser contatada, bloqueou, ou não respondeu a várias mensagens, o app
  não gera mais mensagens de investida: orienta a respeitar o espaço dela.
- **Menores de idade.** Se o print sugerir que a pessoa é menor de 18 anos, o
  app recusa e não gera nada.
- **Guardar dados de terceiros.** Prints contêm nome, foto e mensagens de
  outra pessoa. Eles nunca são gravados (nem em banco, nem em log).
- **Mensagens genéricas.** Se as respostas parecerem "oi, tudo bem?" com
  enfeite, o cliente pede reembolso.

## 5. Quem usa e como

### 5.1 Compra e acesso

1. O cliente compra na Hotmart um dos dois planos de assinatura:

   | Plano      | Preço | Gerações por ciclo | Renovação       |
   |------------|-------|--------------------|-----------------|
   | Mensal     | R$ 27 | 100                | a cada 30 dias  |
   | Trimestral | R$ 47 | 300                | a cada 90 dias  |

2. A Hotmart avisa o servidor do app (webhook) e o servidor cria o acesso,
   ligado ao e-mail do comprador, válido até o fim do ciclo pago.
3. A página de entrega do produto na Hotmart aponta para o link do app.
4. **Entrar no app (decisão do construtor, proposta):** o cliente digita o
   e-mail da compra e o código da transação Hotmart (o código "HP..." que vem
   no comprovante de compra). O servidor confere e devolve uma sessão que fica
   salva no celular. Isso evita montar um serviço de envio de e-mail.
   Se houver forma mais simples e segura, o construtor pode trocar.

### 5.2 Primeiro acesso: perfil (uma vez, editável)

Perguntas em formato de conversa, uma por tela:

- Nome (como quer ser chamado)
- Idade aproximada
- Trabalho / o que faz
- O que gosta de fazer para se divertir
- Uma qualidade que os amigos veem nele
- O que valoriza numa relação
- Jeito de conversar: mais engraçado, romântico, direto ou tranquilo
- (Opcional) algo que ele não gosta de fazer em conversa (ex.: emojis demais)

O perfil fica guardado no servidor, ligado ao acesso, para funcionar em mais
de um aparelho. Dá para editar a qualquer momento.

### 5.3 Tela inicial: responder conversa (uso principal)

```
┌──────────────────────────────┐
│  💬 Responder conversa        │
│  [ 📷 Enviar print ]          │
│  Com quem? ( ) Nova ( ) Ex    │
│  O que você quer? (opcional)  │
│  [ chamar pra sair ______ ]   │
│  [ Gerar respostas ]          │
│                              │
│  ✨ Primeira mensagem         │
│  💔 Mensagem para a ex        │
│  ⚙️ Meu perfil · 87 restantes │
└──────────────────────────────┘
```

Resultado: 3 respostas em tons diferentes — 😏 Charmosa, 😂 Engraçada,
❤️ Romântica — cada uma com **[Copiar]** e **[Outra]**, mais **uma dica curta**
sobre a conversa (ex.: "ela fez uma pergunta no fim, responda antes de puxar
outro assunto").

### 5.4 Primeira mensagem (alguém novo)

- Print do perfil dela (opcional).
- Onde vai mandar: Direct do Instagram, WhatsApp ou app de namoro.
- Resultado: 3 mensagens de abertura que puxam assunto a partir de algo
  visível no perfil (bio, fotos, posts) e do jeito dele. Sem print, a IA usa
  o que ele contar num campo de texto.
- Dica fixa: mandar uma mensagem só e esperar; sem resposta, seguir em frente.
- A IA usa **apenas o que está no print**. Não busca a pessoa em outro lugar.

### 5.5 Mensagem para a ex

- Contexto em poucos campos: quanto tempo faz, por que terminaram, se ainda
  conversam, o que ele mudou desde então, e (opcional) print da última conversa.
- Resultado: 3 mensagens sinceras para reabrir contato (sem cobrança, sem
  culpa, sem pressão) e uma dica.
- Se o contexto indicar que ela pediu para não ter contato, o app não gera a
  mensagem e explica por quê, com tom acolhedor.

### 5.6 Contagem de uso

- Cada toque em **Gerar** (3 mensagens) conta 1 geração.
- Cada **Outra** (refazer um tom) conta 1 geração.
- O saldo aparece na tela inicial. Ao zerar, o app mostra quando o ciclo
  renova e, para quem está no mensal, sugere o trimestral.
- Recusas por segurança (menor de idade, pedido de não contato) não contam.

## 6. Assinatura e Hotmart

Eventos do webhook da Hotmart que o servidor trata:

| Evento                               | Efeito no acesso                                      |
|--------------------------------------|-------------------------------------------------------|
| Compra aprovada (inclui renovação)   | cria ou estende o acesso por mais um ciclo; zera o contador |
| Assinatura cancelada                 | acesso continua até o fim do ciclo já pago            |
| Reembolso / chargeback               | acesso encerra na hora                                |
| Cobrança atrasada / não paga         | acesso encerra no fim do ciclo pago                   |

- O servidor confere o token de segurança (hottok) de cada aviso e ignora
  avisos repetidos.
- Troca de plano (mensal ↔ trimestral) é tratada como nova assinatura.
- **Duas assinaturas no mesmo e-mail (decisão do construtor):** o acesso é
  guardado **por assinatura**, não por e-mail. Se houver duas ativas, os
  saldos somam e o app gasta primeiro a que vence antes. Reembolso de uma não
  afeta a outra. Ao detectar duas ativas, o app avisa o cliente para cancelar
  a antiga na Hotmart, se a troca foi intencional.

## 7. Restrições

- **Chave da IA nunca no navegador.** A página é pública; a chamada à IA passa
  sempre pelo servidor.
- **Prints não são gravados.** São recebidos, enviados à IA e descartados na
  mesma requisição. Nada de logs com imagem ou texto do print.
- **Custo.** A IA deve ter custo por geração baixo o bastante para que um
  cliente que usa todo o limite custe no máximo ~R$ 5 por ciclo mensal.
  Isso dá um teto de **~R$ 0,05 por geração**, valendo igual para o plano
  trimestral (~R$ 15 por ciclo) e para o botão **Outra** (decisão do
  construtor).
  As imagens são reduzidas no celular antes do envio.
- **Celular primeiro.** Tela pensada para iPhone e Android, telas pequenas.
- **Português do Brasil**, linguagem simples e natural, com gírias leves
  quando combinarem com o perfil.
- **LGPD.** Página curta de privacidade dizendo o que é guardado (e-mail,
  dados da assinatura, perfil dele, contador) e o que não é (prints).
- **Marca separada (decisão do dono).** O app não tem ligação visível com a
  Merli Cosméticos: endereço próprio, fora do site da Merli, e não aparece na
  lista de produtos dela. Começa num endereço gratuito próprio (ex.:
  `nomedoapp.pages.dev`) e migra para um domínio próprio (ex.:
  `nomedoapp.com.br`) quando o nome do produto for definido.
- **Código em repositório próprio (proposta).** Como a marca é separada, o
  código fica num repositório novo, não neste da Merli. Este repositório guarda
  só este documento de desenho até o novo existir.

## 8. Abordagens consideradas

| Abordagem | Resumo | Prós | Contras |
|---|---|---|---|
| **A — Página + servidor pequeno com IA + Hotmart** ✅ escolhida | Página estática no celular; servidor sem estado pesado chama a IA; Hotmart cuida da venda e avisa o servidor | Mensagens personalizadas com leitura de print; pouca infraestrutura; venda, nota e reembolso com a Hotmart | Custo de IA por uso; exige limite de gerações |
| B — Só modelos, sem IA | Tudo numa página, preenchendo modelos com as respostas | Custo zero | Não lê prints; mensagens genéricas; fácil de piratear |
| C — App completo com login próprio e cobrança própria | Cadastro, senha, cobrança recorrente própria, histórico | Mais controle e recursos | Muito mais trabalho; faz sentido só depois de validar as vendas |

Escolhida a **A** porque entrega o que justifica o preço (leitura de prints,
personalização) com o mínimo de estrutura, e pode evoluir para a C depois sem
jogar nada fora. A **B** ficou inviável quando a leitura de prints virou o
uso principal.

## 9. Decisões já tomadas pelo dono

- Produto pago, por assinatura com renovação automática.
- Dois planos: mensal R$ 27 (100 gerações) e trimestral R$ 47 (300 gerações).
- Venda pela Hotmart (o dono já tem conta).
- Marca separada da Merli Cosméticos (endereço próprio).
- Uso principal: responder conversa a partir de print.
- Primeira mensagem pode partir do print do perfil dela no Instagram.
- Três usos: responder conversa, primeira mensagem, mensagem para a ex.
- Tom: sedução e charme, para deixar a pessoa mais receptiva — dentro dos
  anti-objetivos da seção 4.

## 10. Deixado para o construtor

- Hospedagem da página e do servidor (sugestão: Cloudflare Pages + Workers com
  banco D1, que têm plano gratuito suficiente para começar; a página pode
  continuar no GitHub Pages).
- Qual modelo de IA com visão usar, respeitando o teto de custo da seção 7.
- Formato exato do login (seção 5.1 é proposta).
- Redação das instruções para a IA, desde que cumpram as seções 4 e 5.
- Nome do produto, identidade visual e textos da página de entrega
  (ficam como provisórios até o dono escolher).
- Detalhes de segurança da sessão e de limite de requisições por acesso.

## 11. O que o dono vai precisar providenciar

- Cadastro de produtor na Hotmart (verificação de documentos e conta
  bancária) e criação do produto com os dois planos de assinatura.
- Conta na API da Anthropic (chave de API) com crédito.
- Conta no serviço de hospedagem escolhido.
- Conferir na Hotmart se o nome de vendedor exibido no produto pode ser
  diferente de "Merli"; se não puder, decidir entre aceitar ou usar outra conta.
- Mais tarde: escolher o nome do app e comprar o domínio.
