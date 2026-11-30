# Dashboards (carteira de investimentos) — regras fixas

## Sincronização (não quebrar)
- Firebase projeto `ajuste-financeiro`. Este app grava SÓ em `dashboard_usuarios/{uid}` (campos: categories, data, settings, wealthHistory, updatedAt).
- O app de contas (repo `gastos-mensais`, "Gestão Financeira") grava em `gastosmensais_usuarios/{uid}`, campo `gestaoFinanceira`. O Dashboards **só lê** essa coleção, nunca grava.
- Fonte dos gastos (`gastosFonte`): nuvem do app de contas + cópia local (`gf_state_v2`); vale a mais recente (`atualizadoEm`). Se a nuvem falhar, usa a cópia local e mostra o motivo na guia Custo de vida.
- Atualiza sozinho: ouvinte `ouvirGastos` (com espera de ~1 s), ao voltar para o app (a cada 2 min no máximo) e ao entrar.
- Nunca enviar dados para a nuvem antes de confirmar o que existe lá (`nuvemOk`). Falha de leitura NÃO é "nuvem vazia". `buscarDaNuvem` só devolve `null` quando o documento realmente não existe; em dúvida, lança erro.
- Um envio por vez (`pushing`), com nova tentativa em 5/10/20/40/60 s. Gravação com `mergeFields` de nível superior (troca cada campo inteiro, sem mesclar por dentro).
- O ouvinte `ouvirMudancas` ignora cópias antigas do aparelho (`fromCache`) e o eco do próprio salvamento.
- Se a leitura do app de contas der "sem permissão", é regra do Firestore: a regra de `gastosmensais_usuarios/{uid}` precisa permitir leitura para o mesmo usuário logado.

## Publicação
- Sempre subir o número do cache em `sw.js` (`carteira-vN`, hoje v33) quando mudar o código.
- Ao pedir mudança, incluir só o que foi pedido: não substituir nem esconder cálculos e informações que já existiam.
- Visual: tudo com o mesmo alinhamento e blocos simétricos. Em dúvida, mostrar prévia antes de publicar.

## Dados que NÃO vão para a nuvem
- Tudo que é lido do app de contas (`gHist`, `gCart`, `gAt`, `gBills`, `gCards`, `gDiv`, `gCampos`) é recalculado em cada aparelho e fica fora do envio (`paraNuvem`). Motivo: `gHist.ri` tem lista dentro de lista, que o Firestore recusa (`invalid-argument`) e fazia toda edição falhar ao sincronizar. Nunca gravar arrays aninhados no documento; se precisar, usar lista de objetos.
- Preferências do usuário (`gExcl`, `gJan`, `custoAuto`...) continuam sincronizando.
- Login obrigatório (30/11/2026): `portao.js` cobre o app até entrar na conta (base comum de todos os apps). Não há mais botão de conta no topo; o "Sair" fica em Ajustes › Conta. No celular, ao rolar, o botão de ajustes some e o olho e o + diminuem juntos.
- Guias no celular (30/11/2026): ficam dentro do `main` (`#tabsHost`) e sobem junto com o conteúdo ao rolar; no PC o `render()` devolve o `nav#tabs` para o cabeçalho (menu lateral).
- Aba Cenários (30/11/2026, `vCen`): (1) casa — continuar pagando x quitar com FGTS na liberação (2 em 2 anos) x quitar agora com dinheiro próprio, simulação mês a mês até o fim do financiamento (dívida `casa` lida do Contas em `gDiv`, FGTS desta carteira, CDI das taxas, TR e saque-aniversário nas premissas) + checklist pós-quitação (termo de quitação, averbação do cancelamento da alienação fiduciária); (2) saída do emprego — sem justa causa, acordo 484-A, pedido e justa causa, com aviso proporcional, projeção do aviso no 13º/férias, multa sobre o valor para fins rescisórios e seguro-desemprego (teto 2026 R$ 2.518,65). Premissas em `S.settings.cen`. Juros das dívidas do Contas vêm em % ao ano (convertidos para % ao mês em `lerContas`); saldo das dívidas = valor de quitação.
- Onde fica cada dado (30/11/2026): dívidas e parcelas no Contas (o Patrimônio só lê, saldo = valor de quitação); investimentos, FGTS (saldo e valor para fins rescisórios no item do FGTS) e bens (`S.settings.bens`, editados em Ajustes, só no patrimônio líquido do Diagnóstico) no Patrimônio; salário/remuneração do mês no Holerite (resumo traz `salarioBase`, `bruto`, `fgts`). Nos Cenários, Holerite e FGTS têm prioridade; `S.settings.cen` só cobre o que faltar.
- A Receber (aluguel, empréstimos, mensais): a fonte é o app A Receber. O Contas lança na renda pelo card "Do A Receber" (origem `areceber-<id>`); no Diagnóstico, o que já está na renda do Contas não soma de novo (`gHist[mes].ra`). Empréstimos e avulsos em aberto entram como ativo no patrimônio líquido.
- Pacote de dados (30/11/2026, `aplicarPacotePat`): o Importar aceita `tipo: "pacote-patrimonio"` e atualiza só o que vem no arquivo — carteira por categoria (`acoes`, `fiis`, `rf`; com `substituir` remove só ativos BRL com código da B3/Tesouro que não vieram), item do FGTS (por nome), contas de saldo em `saldos` (previdência: saldo + um aporte com o valor aplicado), bens (por id/nome), `cen` (mescla), `proventos` e `settings` (só renda, aliq e pgblAporte). `reserva: true` marca a posição como reserva de emergência. Não apaga metas, chaves da brapi, outras categorias nem ativos em dólar. Depois chama `atualizar()` para buscar cotações.
- Ações alugadas (BTC): `p.alugadas` só informa quantas estão emprestadas; continuam na quantidade do ativo.
- Renda passiva no Diagnóstico (`rendaPassivaHtml`): lê `S.settings.proventos` ({fonte, ate, mes:{AAAA-MM: valor}, ativo12m}) vindo do extrato da B3. Duas listas de 12 linhas lado a lado (resumo + 9 maiores pagadores | 12 meses).
- PACK Klabin (30/11/2026): itens da Previdência com `pack: "sua"` (resgate livre) ou `pack: "empresa"` (com `vest: {inicio, de, ate}`: 0% antes de 5 anos, depois anos/10, 100% em 10 anos; só sai no desligamento). `vestPct` calcula sozinho o % que conta no total; `packInf(D)` leva sua parte + parte adquirida da empresa para cada tipo de saída nos Cenários (linha fora do total das verbas) e a "Melhor estratégia" mostra quanto cada aniversário do plano libera.
