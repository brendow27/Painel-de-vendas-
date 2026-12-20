SISTEMA DE VENDAS INTEGRAL — PACOTE ZIP

CONTEÚDO
- index.html: aplicação em arquivo único, responsiva.
- manifest.json e sw.js: base PWA/offline.
- icons/: ícones PWA.
- package.json e capacitor.config.json: configuração inicial para empacotamento Android via Capacitor.

USO LOCAL
1. Extraia o ZIP.
2. Abra index.html em um navegador moderno.
3. Para PWA instalável com cache offline, sirva a pasta em HTTPS e instale pelo Chrome (o Service Worker não é ativado em file://).
4. Faça backups pela aba Backup. O armazenamento local é específico do navegador/aparelho.

EMBALAGEM APK (requer Node.js, Android Studio e SDK Android)
1. npm install
2. npx cap add android
3. npx cap sync android
4. npx cap open android
5. No Android Studio, gere o APK assinado ou de teste.

REGRAS IMPLEMENTADAS
- Cadastros de produtos e clientes; entradas de estoque; vendas com vários produtos; baixa de estoque em vendas e resgates.
- Vendas à vista e a crédito; pagamentos por cliente com alocação automática ou manual por venda; pagamentos parciais; excedente registrado como não alocado.
- Créditos, pontos por valores pagos, resgates em estoque, clientes ativos/inativos, contas a receber, fluxo de caixa, metas, cobrança, histórico e backup JSON.
- Edição/exclusão com confirmação e justificativa configurável (obrigatória por padrão); bloqueio de exclusão de clientes/produtos com histórico.
- Valores monetários aceitam vírgula ou ponto.

LIMITES TÉCNICOS IMPORTANTES
- O APK não está compilado: o ZIP contém o projeto web e a configuração inicial Capacitor. A compilação requer ambiente Android.
- Para preservar a integridade contábil, operações históricas devem ser corrigidas com cuidado. Esta versão mantém pagamentos alocados por ID de venda; ao editar/excluir vendas ou pagamentos, revise os saldos.
- A regra de fidelidade contabiliza venda à vista e pagamentos registrados; os resgates são controlados por pontos e estoque. Expiração de pontos foi mantida desativada por padrão (0 meses), podendo ser definida na base JSON, mas ainda não há tela de configuração de expiração.
- Não há autenticação multiusuário, sincronização em nuvem nem banco remoto. A persistência é localStorage, conforme requisito de uso offline/local.
- O ZIP inclui os requisitos operacionais solicitados, mas nenhum software pode ser garantido como “sem falhas” sem testes no aparelho, navegadores e cenários reais. Valide com dados de teste e backup antes de uso comercial.
