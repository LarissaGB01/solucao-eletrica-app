# Teste fechado e acesso à produção (Google Play)

Plano para sair do teste fechado e publicar o app. Situação em 2026-12-09: a versão de teste
fechado está publicada e há **0 de 12** testadores inscritos. Produção: inativa.

A regra do Google (contas pessoais criadas depois de 13/11/2023): **pelo menos 12 testadores
inscritos, sem interrupção, por 14 dias seguidos**; depois disso o botão "Apply for production"
fica ativo. O Google também olha se os testadores **usaram** o app, não só se se inscreveram.

Estratégia: serviço pago (GetAppTesters) para garantir o número + 3 a 5 pessoas conhecidas para ter
feedback real, que é o que sustenta as respostas do pedido de produção.

Calendário estimado (se tudo começar em 10/12):

| Data          | Marco                                                       |
| ------------- | ----------------------------------------------------------- |
| 09–10/12      | Parte 1: preparação (≈ 1 h)                                 |
| 10–11/12      | 12+ testadores inscritos → começa a contar                  |
| até 24–25/12  | 14 dias de teste (Parte 2)                                  |
| 25–26/12      | Pedido de acesso à produção (Parte 3)                       |
| início de jan | Resposta do Google (até ~7 dias; pode atrasar pelas festas) |
| depois        | Versão de produção publicada (Parte 4)                      |

---

## Parte 1: preparação (hoje, ≈ 1 h)

### 1.1 Declarar o status de comerciante (≈ 10 min)

- [x] Play Console → faixa azul "Declare your trader status" → **View details**.
- [x] Responda se você atua como comerciante (regra da União Europeia). Para app gratuito, sem
      anúncios nem compras, normalmente se declara **não comerciante** (decisão sua).
- [x] Salve e confira se a faixa sumiu.

Feito: em **Manage account → Developer account**, "Trader status" aparece como **Non-trader**
(conferido em 2026-12-09).

### 1.2 Conferir a faixa de teste fechado (≈ 10 min)

Play Console → **Test and release → Testing → Closed testing** → abra a faixa.

- [ ] **Releases:** a versão ativa é a **1.0.1** (a mesma da App Store). Se for uma mais antiga,
      gere uma nova com `versionCode` maior (ver `README.md`, seção de atualizações:
      `VERSION_CODE=<número maior> npm run android:bundle`) e publique nesta faixa.
- [ ] **Countries / regions:** marque **todos os países**. Os testadores do serviço não são do
      Brasil; se o país deles não estiver marcado, a loja mostra "item não disponível".
- [ ] **Testers → Feedback URL or email address:** coloque o seu e-mail. É por onde os
      testadores mandam feedback, e isso ajuda no pedido de produção.

### 1.3 Criar o seu Google Group para os conhecidos (≈ 10 min)

- [ ] groups.google.com → **Criar grupo**.
  - Nome: `solucao-eletrica-testers` → e-mail `solucao-eletrica-testers@googlegroups.com`.
  - Quem pode pesquisar: **qualquer pessoa na web**.
  - Quem pode participar: **qualquer pessoa pode participar** (sem aprovação).
- [ ] Na faixa de teste fechado → **Testers** → **Google Groups** → adicione o e-mail do grupo →
      **Save**.
- [ ] Copie o **link de inscrição** ("Join on the web"), parecido com
      `https://play.google.com/apps/testing/com.larissagb.solucaoeletrica`.
- [ ] Teste o caminho você mesma (ou alguém de confiança): entrar no grupo → abrir o link →
      "Become a tester" → instalar pela Play Store.

### 1.4 Contratar o GetAppTesters (≈ 20 min)

Antes de pagar:

- [ ] Leia no site a **política de reembolso** e os **termos**: em que casos devolvem o dinheiro,
      em quanto tempo, e se a "garantia de re-teste" vale para recusa por falta de engajamento.
- [ ] Confira se o plano inclui **testadores reserva** (o site fala em 12 + 3) e **16 dias**.
- [ ] Tire print da página de preços e da garantia, com data (prova se precisar contestar).

Ao contratar:

- [ ] Pague com **cartão de crédito ou PayPal** (permitem contestar a cobrança).
- [ ] Envie **só** o que eles pedirem entre: link de inscrição, e-mail do Google Group deles para
      você adicionar em Testers, ou o link da Play Store. Se eles mandarem um e-mail de grupo, adicione
      na mesma tela de 1.3 (pode ter mais de um grupo).
- [ ] **Nunca** passe senha da conta Google, acesso ao Play Console ou a chave de upload
      (`upload-keystore.jks`). Se pedirem, desista e peça reembolso.
- [ ] Anote o número do pedido e o contato do suporte.

### 1.5 Convidar 3 a 5 pessoas reais (≈ 10 min)

Colegas da faculdade, orientador ou professores do TCC, eletricistas ou engenheiros conhecidos.
Basta ter um celular Android (qualquer marca).

- [ ] Envie a mensagem abaixo (troque o link):

> Oi! Estou publicando meu app **Solução Elétrica** (dimensiona cabos, disjuntores e eletrodutos
> pela NBR 5410) e o Google exige testadores por 14 dias. Leva 2 minutos, só precisa de um Android:
>
> 1. Entre no grupo: groups.google.com/g/solucao-eletrica-testers
> 2. Aceite o teste: [link de inscrição]
> 3. Instale pela Play Store e **não desinstale por 14 dias**.
>
> Use a mesma conta Google nos 3 passos. Se puder, faça um cálculo e me conte o que achou
> (o que ficou confuso, o que faltou). Obrigada! ⚡

- [ ] Se alguém vir "item não encontrado": entrou no grupo com uma conta Google diferente da que
      usa na Play Store. Peça para entrar com a conta da Play Store.

---

## Parte 2: durante os 14 dias

### Todos os dias (≈ 2 min)

- [ ] Play Console → **Dashboard** → anote "X testers currently opted-in" na tabela abaixo.
- [ ] Se cair **abaixo de 12**, fale com o suporte do serviço **no mesmo dia** (é para isso que
      servem os reservas). Se o número ficar abaixo de 12, a contagem dos 14 dias pode reiniciar.

| Dia | Data | Inscritos | Observação |
| --- | ---- | --------- | ---------- |
| 1   |      |           |            |
| 2   |      |           |            |
| 3   |      |           |            |
| 4   |      |           |            |
| 5   |      |           |            |
| 6   |      |           |            |
| 7   |      |           |            |
| 8   |      |           |            |
| 9   |      |           |            |
| 10  |      |           |            |
| 11  |      |           |            |
| 12  |      |           |            |
| 13  |      |           |            |
| 14  |      |           |            |

### Ao longo do teste

- [ ] **Guarde todo feedback** (WhatsApp, e-mail, painel do serviço, **Play Console → Testing →
      Closed testing → Feedback**): quem, o quê, data. Vai virar as respostas da Parte 3.
- [ ] Veja **Play Console → Monitor and improve → Android vitals** (falhas e ANRs). Se aparecer
      algo, anote e me passe para corrigir.
- [ ] **Opcional, mas ajuda:** publique uma atualização na faixa de teste fechado com alguma
      melhoria vinda do feedback (ex.: a revisão de acessibilidade). Isso mostra ao Google que o
      teste serviu para alguma coisa. Lembre do `versionCode` maior. Faça isso **no meio** do teste,
      não no último dia, e confira no Dashboard se a contagem de testadores continua igual.
- [ ] **Não** pause nem feche a faixa de teste fechado, e **não** remova os grupos de testadores.

### Em paralelo (iOS, prazos de janeiro)

- [ ] App Store Connect → **Informações do app → Classificação etária**: responder as perguntas
      novas (compartilhamento de localização e encontros: o app não tem nenhum dos dois).
      Prazo: **15/01/2027** ou na próxima atualização.
- [ ] App Store Connect → **Preço e disponibilidade**: tirar a **China continental** da lista de
      países (mais simples que mandar a avaliação de segurança e a declaração de IA).
      Prazo: **31/01/2027**.

---

## Parte 3: pedir acesso à produção (dia 15)

- [ ] Dashboard → **Apply for production** (fica ativo quando os 14 dias com 12+ testadores fecham).
- [ ] Responda às perguntas com sinceridade e detalhes. O Google costuma perguntar (os textos
      exatos aparecem no formulário; dá para ver antes em "Preview questions" no Dashboard):

| Tema da pergunta                | Rascunho de resposta (ajuste com o que aconteceu)                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Como recrutou os testadores     | Colegas de engenharia elétrica e contatos do TCC, mais um serviço de testadores para completar o número mínimo.                                             |
| Foi fácil recrutar?             | Difícil entre conhecidos, porque muitos usam iPhone; completei com um serviço de testadores.                                                                |
| Engajamento durante o teste     | Os testadores fizeram dimensionamentos de cabos, disjuntores e eletrodutos e abriram a Base Teórica. [cite o que viu no feedback]                           |
| Resumo do feedback              | [3 a 5 pontos concretos do que recebeu]                                                                                                                     |
| Público-alvo                    | Estudantes de engenharia elétrica, eletricistas e técnicos no Brasil que dimensionam instalações de baixa tensão pela NBR 5410.                             |
| Como o app gera valor           | Faz o dimensionamento de condutores, disjuntores e eletrodutos pela NBR 5410, offline, mostrando cada passo do cálculo com as fórmulas e as tabelas usadas. |
| Instalações esperadas no 1º ano | Estimativa honesta (ex.: algumas centenas a poucos milhares).                                                                                               |
| O que mudou com o teste         | [mudanças feitas a partir do feedback; ex.: acessibilidade, textos, correções]                                                                              |
| Por que o app está pronto       | 270 testes automatizados, testes de ponta a ponta em Android e iOS, já publicado na App Store sem problemas, cálculos conferidos com o sistema original.    |

- [ ] Envie. A resposta costuma levar **até 7 dias** (pode demorar mais no fim do ano).
- [ ] **Se recusar:** leia o motivo no e-mail e no Play Console. Se for falta de engajamento,
      acione a garantia de re-teste do serviço, peça mais uso real aos conhecidos e repita a Parte 2.

---

## Parte 4: publicar em produção (depois da aprovação)

- [ ] Play Console → **Test and release → Production → Create new release**.
- [ ] **Promova** a versão do teste fechado (ou envie o mesmo `.aab`), com as notas da versão em
      pt-BR (ex.: "Primeira versão: dimensionamento de cabos, disjuntores e eletrodutos pela NBR 5410").
- [ ] **Countries / regions** da produção: escolha os países (pode ser só o **Brasil**; a
      escolha do teste fechado não vale aqui).
- [ ] Opcional: **lançamento gradual** (ex.: 20 % → 100 %) para pegar problemas cedo.
- [ ] Confira **Policy and programs → App content**: todos os formulários com ✓ (respostas em
      `README.md` desta pasta).
- [ ] **Send for review**. A primeira revisão de produção leva de horas a alguns dias.
- [ ] Quando aparecer na loja, abra o link público
      (`https://play.google.com/store/apps/details?id=com.larissagb.solucaoeletrica`) num Android e
      instale.

### Depois de publicar

- [ ] Agradeça aos testadores conhecidos (e peça uma avaliação na loja, se quiserem).
- [ ] Atualizar `STATUS.md` e `PLAN.md` (Fase 7 concluída).
- [ ] Próximos de desenvolvimento: revisão de acessibilidade (Fase 6); CI que gera o `.aab` assinado
      com `versionCode` automático (Fase 7, opcional).
