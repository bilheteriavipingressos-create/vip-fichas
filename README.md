# VIP Fichas 1.17

Sistema de venda de fichas virtuais de cerveja e outras bebidas para bar
com bastante movimento. O cliente entra no catálogo, coloca as fichas no
carrinho, paga pelo Pix (QR Code na tela) e retira a bebida no balcão
apresentando o QR Code carteira, que o barman escaneia para liberar e
baixar o saldo (retirada parcial permitida).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Sistema completo (Painel, Catálogo, Caixa, Barman, Bebidas, Categorias, Estoque, Clientes, Pedidos/Carteiras, Resgates, Relatórios, Usuários, Configurações). Pronto para GitHub Pages. |
| `catalogo.html` | Catálogo público do cliente (mesma base, modo cliente: sem Admin/Barman). Publicado em https://bilheteriavipingressos-create.github.io/vip-fichas/catalogo.html (sistema em https://bilheteriavipingressos-create.github.io/vip-fichas/) |
| `firestore.rules` | Regras de segurança do Firestore (também copiáveis em Configurações → Banco de dados Firestore). |
| `../vip-fichas-apk/VIPFichas.apk` | App Android 1.17 (`br.com.vipfichas.app`), WebView com o sistema embutido nos assets e permissão de câmera para o QR do barman. |

## Segurança (1.15, mantida na 1.17 — auditoria de 16/12/2026)

- **1.17 (regras publicáveis, 16/12/2026):** o console do Firebase
  recusou as regras da 1.16 (`Invalid regular expression pattern` nas
  linhas de `photoOk`/`logoOk`): a repetição `{1,2000}` passa do limite
  de 1000 do RE2 do Firestore. Trocado por tamanho explícito
  (`size() <= 2000`) + padrão `^https://[^ ]+$` (idem `catalogUrl`,
  `size() <= 500`); nenhuma trava enfraquecida.
- **1.16 (correção urgente, 16/12/2026):** um comentário JS continha o
  literal de fechamento de script, que encerrava o script principal no
  parser HTML e despejava código cru na tela (web e APK 1.15). Trocado
  por texto sem a tag; nenhum comportamento nem regra mudou (só o
  cabeçalho de versão das regras).

- Pedido público não executa código na tela do caixa (escape em todo
  `onclick`/atributo) e não nasce com preço/saldo adulterado: na
  confirmação do Pix, preço, quantidade, total e saldo são recalculados
  a partir do cadastro de bebidas e divergência bloqueia com mensagem.
- Regras do Firestore por transição/campo (confirmar, cancelar, renovar,
  baixar/fila), campos fechados, token = id em formato fechado e preço
  conferido contra `bebidas` na criação. **As regras novas só valem
  depois de republicadas no console** (Configurações → Copiar regras →
  Firestore Database → Regras → Publicar). O app novo funciona com as
  regras antigas e o app antigo continua vendendo/baixando com as novas.
- Sincronização pontual: só sobe o documento que mudou neste aparelho
  (nada de reenviar todos os pedidos/bebidas do cache).
- CSP por meta + SRI nos CDNs, foto só `https://`/`data:image`, backup
  sem senha/token/CPF, CPF não é mais coletado, sessão expira (nuvem
  7 dias, local 12 h), logout limpa o cache de pedidos/clientes e o
  Android usa `allowBackup=false` com WebView restrita ao próprio app.
- App Check, backup automático (PITR) e alertas de cota são passos do
  dono no console Firebase (instruções em Configurações → Segurança);
  o código do App Check vem desligado, sem fiscalização.

## Como funciona

- **Login:** tela limpa só com Usuário (e-mail), Senha, Entrar e
  Recuperar senha (link de redefinição enviado pelo Firebase Authentication
  para o e-mail digitado).
- **Ícones e simplicidade (1.4):** todos os ícones da interface são SVG
  inline (zero emoji, inclusive logo, bebidas/categorias sem foto, botões
  e favicon); bebidas/categorias guardam o nome do ícone (ex.: `cerveja`)
  e valores antigos em emoji vindos do Firestore são convertidos na
  exibição pela categoria/nome. Menu agrupado (Dia a dia / Cadastros /
  Gestão), botões e áreas de toque maiores (48px+), passos numerados no
  Caixa e no catálogo, botão Adicionar direto nos cards, nome do cliente
  opcional no caixa, Barman com "Ler QR Code" grande, código de 6 dígitos
  em destaque e botão Liberar com a quantidade, Painel com ações rápidas
  (Vender ficha / Liberar bebida / Conferir Pix) e números essenciais
  primeiro, tela **Como usar** no menu (Caixa, Barman e Cliente em 3
  passos) e LED discreto só com "Conectado"/"Sem conexão" (detalhes
  técnicos ficam em Configurações).
- **Layout acessível (1.11):** revisão visual de todo o sistema sem
  mudar nenhuma regra — alvos de toque de 48px ou mais (botões, chips,
  menu, −/+ de 54px), texto base maior, contraste forte nos temas claro
  e escuro (inclusive textos secundários), foco visível para teclado,
  rótulos ARIA nos botões de ícone, diálogos e interruptores, e cores
  com função (laranja = ação principal, verde = liberar, vermelho =
  cancelar/erro). A aba **Barman** foi despoluída: uma ação principal
  gigante ("Ler QR Code do cliente" ou a câmera aberta no Balcão
  Rápido), interruptor logo abaixo, código de 6 dígitos/busca por nome
  recolhível em "Sem QR?", fila de preparo discreta quando vazia e em
  destaque com contador quando há drink esperando, e últimas
  liberações fechadas por padrão. Caixa com total sempre visível numa
  barra fixa, catálogo com cards/preço/Adicionar grandes e carrinho
  fixo legível, Painel com números grandes primeiro.

- **Acesso rápido e foto da bebida (1.12):** no celular, uma barra
  fixa no rodapé leva direto para **Painel, Caixa, Barman e Pedidos**
  (só as telas que o cargo do operador pode abrir; o botão **Mais**
  abre o menu lateral completo, que continua agrupado e recolhível).
  No computador ela não aparece, porque o menu lateral já dá o acesso.
  A **foto de cada bebida** é cadastrada em **Bebidas → Editar (ou Nova
  bebida) → Adicionar foto**: área tracejada grande para escolher da
  galeria ou tirar foto (com prévia e botão Remover foto), ou colar o
  link (URL) de uma imagem. A foto é comprimida no próprio aparelho
  para uma miniatura leve (até 320px, JPEG) antes de salvar na base de
  dados, e sincroniza para o catálogo público. Com a foto cadastrada,
  ela aparece automaticamente — buscando a foto atual da bebida na
  base, sem cópia dentro de cada pedido — nos **cards do catálogo e do
  Caixa**, no resumo da venda e do checkout, nos **Pedidos** (cards
  limpos com foto + nome + quantidade/saldo em destaque), nas
  **Saídas** (Resgates e Últimas liberações do Barman), na caixa de
  diálogo **Itens do cliente**, nas carteiras do Barman e do cliente,
  na fila de preparo, nos últimos pedidos e bebidas mais vendidas do
  Painel, no histórico do cliente, no estoque e nas movimentações, e
  nos relatórios por bebida. Bebida sem foto continua com o ícone SVG,
  e item já retirado mostra a foto esmaecida com o selo Retirado.

- **Venda no Caixa sem corrida com a nuvem (1.14):** corrigido o erro
  "Pedido não encontrado no Firestore" ao confirmar venda em
  dinheiro/cartão. A causa: o pedido era criado só no aparelho, entrava
  no envio em lote 600ms depois, e a confirmação imediata procurava no
  banco um documento que ainda não existia (e o carrinho já tinha sido
  limpo). Agora a venda grava o pedido na nuvem e aguarda antes de
  confirmar/ativar as fichas e baixar o estoque; se gravar falhar
  (permissão/regras/internet), a mensagem explica e o carrinho fica
  intacto para tentar de novo no mesmo pedido, sem duplicar. Clique
  duplo não duplica venda nem baixa de estoque. O mesmo cuidado vale
  para confirmar Pix do catálogo, cancelar/estornar, renovar validade
  e liberar no Barman. O envio em lote também não é mais derrubado por
  documento que o cargo não pode gravar (configuração pública,
  resgates/movimentações existentes). Não exige republicar as regras
  além das da 1.13.

- **Cadastro de usuários consistente (1.13):** criar usuário em
  **Usuários → Novo usuário** cria o login (Firebase Authentication) e o
  perfil (coleção `usuarios`) juntos, sem derrubar a sessão do
  administrador e sem precisar criar nada no console: a pessoa já entra
  com o e-mail/senha cadastrados, em qualquer aparelho. Se uma metade
  falhar, a outra é desfeita. E-mail é normalizado (sem espaços, em
  minúsculas) e duplicado é barrado com mensagem clara. Editar
  nome/cargo/permissões/ativo salva na nuvem e vale no próximo login
  (e na hora, se for o próprio usuário); o e-mail de login não muda
  pela tela (crie outro usuário e desative o antigo) e a senha de
  outro usuário só muda pelo link de recuperação enviado ao e-mail
  dele — a própria senha pode ser trocada na edição do próprio
  cadastro. Usuário desativado ou excluído não entra mais; ninguém
  desativa, rebaixa ou exclui a si mesmo nem o último administrador
  ativo. Login com conta sem perfil, perfil sem cargo/permissões ou
  e-mail com maiúsculas é normalizado ou barrado com mensagem simples,
  sem menu vazio. **Importante:** as regras do Firestore mudaram nesta
  versão (o administrador passou a poder criar o perfil de outro
  operador) — publique as regras novas no console (Configurações →
  Banco de dados → Copiar regras de segurança → Firestore Database →
  Regras → Publicar) para o cadastro de usuários funcionar na nuvem.

- **Cliente:** categorias, busca, cards com foto/ícone, preço e selo
  ESGOTADO, carrinho, checkout (nome, WhatsApp, mesa, CPF opcional),
  aviso +18, tela Pix com QR Code (BR Code válido, valor exato,
  descrição com itens e bar, copia e cola), botão "Já paguei" e carteira
  **Minhas Fichas** com QR único (token forte) + código de 6 dígitos,
  saldo por bebida, histórico, validade configurável e envio no WhatsApp.
- **Pagamento (esta fase):** Pix **estático** com confirmação manual pelo
  Caixa/Admin no backend. As fichas só ativam e o estoque só baixa após a
  confirmação. Não há confirmação automática ainda — isso entra numa fase
  futura com provedor Pix (Mercado Pago/Efí/Asaas + webhook). No modo
  local de demonstração há um botão claramente identificado para simular
  a confirmação e testar.
- **Barman:** leitura do QR pela câmera, código manual e busca por nome
  abrem todos a mesma **caixa de diálogo central com os itens do
  cliente** (ver abaixo), com **bip de leitura** ao ler o QR/código, bip
  de sucesso ao liberar e bip grave em erro (sem saldo/não pago/QR
  inválido), além de vibração e últimas liberações. Liberação
  parcial/total com transação, sem saldo negativo nem baixa duplicada.
- **Modo Balcão Rápido (1.5, confirmação na 1.8, diálogo de itens na
  1.9, mesmo diálogo + bip no escaneamento normal na 1.10):**
  interruptor na tela do Barman (preferência lembrada no aparelho).
  Ligado, a câmera fica aberta continuamente e ao ler o QR
  (ou digitar o código de 6 dígitos) abre uma **caixa de diálogo no
  centro da tela com todos os itens do cliente** — nome, código, saldo
  de cada item e botões grandes **− / quantidade / +** para escolher
  quantos retirar de cada um (0 até o saldo; drink de preparo desconta
  o que já está na fila; item zerado sem botões, selo Retirado, no fim
  da lista). **1 bebida pronta de maior saldo (cerveja primeiro) já vem
  marcada**, então o caso comum é só tocar em **Liberar**. O rodapé do
  diálogo mostra o resumo ("Retirar: 2x Long Neck, 1x Caipirinha
  (fila)") e os botões **Liberar** (verde, desabilitado se nada foi
  escolhido) e **Cancelar** (vermelho). A caixa **fica na tela, sem
  sumir sozinha, sem fechar tocando fora e com a câmera pausada**, até
  o atendente decidir; nada baixa antes do Liberar. Ao liberar, os
  itens prontos baixam as fichas e os de preparo entram na fila, numa
  transação só (idempotente, sem saldo negativo), com tela "Liberado!",
  bip e vibração, voltando para a câmera; **Desfazer** estorna a
  liberação inteira (devolve as fichas e tira da fila os drinks
  enfileirados nessa ação, se ainda estiverem na fila) e a barra por
  10s mantém **+1**, **Desfazer** e **Ver saldo**. **Cancelar** fecha
  sem baixar/enfileirar nada e **não cancela o pedido do cliente**;
  mostrar o QR de novo reabre a caixa. Leitura repetida com a caixa
  aberta não empilha nem libera; mesmo QR relido em menos de 3s
  **depois de liberar** não baixa outra. Sem saldo/não pago/vencido/
  inválido: caixa central fixa com o motivo e os itens da carteira,
  até tocar em Cancelar. **Desligado (escaneamento normal), o
  comportamento é o mesmo:** tocar em "Ler QR Code do cliente" (ou
  digitar o código de 6 dígitos, ou buscar pelo nome e tocar em "Abrir
  itens") abre a mesma caixa de diálogo, com bip curto de leitura ao
  ler o QR/código; ao liberar, a tela "Liberado!" volta para a tela do
  Barman (botão "Voltar ao Barman") em vez de reabrir a câmera sozinha,
  e a barra de 10s com +1/Desfazer/Ver saldo também aparece. O bip usa
  um único AudioContext desbloqueado no gesto de abrir a câmera/ligar o
  modo rápido/buscar, para o navegador não bloquear o som.
- **Cerveja x drink (1.5):** bebida e categoria têm o campo **Precisa
  preparar** (padrão: Drinks/Destilados sim; Cervejas/Sem álcool/Combos
  não; dados antigos usam o padrão da categoria). O Balcão Rápido nunca
  libera drink de preparo sozinho: no diálogo ele é marcado **Precisa
  preparar** e a quantidade escolhida vai para a fila ao tocar em
  Liberar, sem baixar a ficha na hora. A **fila de preparo** fica na tela do Barman (ordem de
  chegada, tempo esperando, **Pronto — entregar** baixa a ficha) e
  sincroniza entre aparelhos dentro do próprio pedido
  (`pedidos.prepQueue`) — sem coleção nova e sem mudar as regras.
- **Cliente pronto (1.5):** botão **Vou retirar agora** na carteira abre
  o QR em tela cheia (fundo branco, código de 6 dígitos grande, saldo) e
  mantém a tela ligada (Wake Lock, quando o navegador permite).
- **Menu recolhível (1.5):** o botão hambúrguer abre e recolhe o menu —
  no celular, gaveta que fecha ao tocar no botão de novo, fora, num item
  ou Escape; em tela larga, recolhe para faixa só de ícones SVG (com
  título ao passar o mouse) lembrando a preferência.
- **Carteira arrumada (1.6):** na tela do Barman (e na carteira do
  cliente), item com saldo zero perde os botões de quantidade, ganha o
  selo **Retirado**, fica esmaecido e desce para o fim da lista —
  primeiro os itens com saldo (prontos antes de preparo). Vale logo
  após a liberação que zera o item, e a quantidade selecionada dele é
  limpa para não liberar fantasma.
- **Mais recente no topo (1.7):** Pedidos (com qualquer filtro/busca),
  Últimas liberações do Barman, Resgates, histórico do cliente,
  histórico da carteira, Últimos pedidos do Painel e movimentações de
  estoque listam do mais recente para o mais antigo (estornos na posição
  cronológica deles; item sem data vai para o fim). A fila de preparo
  continua mais antigo primeiro (quem espera há mais tempo) e a carteira
  mantém saldo primeiro/zerado no fim.
- **Caixa:** venda presencial (Pix com QR na tela, dinheiro com troco,
  cartão), gera a carteira/QR e imprime cupom 80mm/58mm (com reimpressão
  em Pedidos).
- **Backend/Admin:** painel com indicadores e gráficos, CRUD de bebidas
  (categoria, descrição, preço, custo opcional, foto, ativo), categorias,
  estoque com mínimo/entrada/saída/ajuste/histórico/alertas, clientes com
  busca/histórico/total gasto/fichas pendentes/bloqueio, pedidos com
  confirmar Pix/cancelar/estornar devolvendo estoque, resgates,
  relatórios/fechamento do dia (WhatsApp e impressão), usuários com
  cargos Administrador/Caixa/Barman e permissões por módulo, e
  configurações completas (bar, logo, WhatsApp, endereço, Pix, validade,
  impressão, tema claro/escuro, backup JSON, limpar dados de teste).

## Banco de dados: Firestore (projeto vipfichas-990f4 embutido)

A configuração pública do projeto Firebase **vipfichas-990f4** já vem
embutida no `index.html` e no `catalogo.html` (o firebaseConfig não é
senha; quem protege os dados são as regras) — sistema e catálogo abrem
ligados a ele, sem colar código. Em **Configurações → Banco de dados
Firestore** dá para trocar de projeto ou voltar à configuração padrão.
Se banco/Auth/regras ainda não estiverem prontos, o guia fica em
Configurações e o modo local de teste continua acessível.

Passos que faltam no console (conta bilheteriavipingressos@gmail.com):

1. **console.firebase.google.com** → projeto **vipfichas-990f4**.
2. **Criação → Firestore Database → Criar banco de dados**: modo de
   **produção**, região **southamerica-east1 (São Paulo)**.
3. **Criação → Authentication → Começar**: ative **E-mail/senha**. Em
   **Configurações → Domínios autorizados**, adicione
   `bilheteriavipingressos-create.github.io`.
4. No sistema, em Configurações, **Copiar regras de segurança**, abra
   **Firestore Database → Regras** no console, apague tudo, cole e
   **Publicar** (o mesmo texto está em `firestore.rules`).
5. Crie o administrador e migre os dados (feito em 2026-12-15).
   Bebidas, categorias, clientes, pedidos, estoque e configurações
   sincronizam pelo Firestore.

Coleções sincronizadas: `configuracoes`, `categorias`, `bebidas`,
`catalogoPublico` (sem custo e sem estoque exato), `configPublica`,
`clientes`, `pedidos` (id = token da carteira), `movimentacoes`,
`resgates` e `usuarios`. Pelas regras, o público só lê o catálogo
público, cria cliente/pedido aguardando pagamento, marca "já paguei" e lê
a própria carteira pelo token (sem listagem); confirmar Pix, baixar
fichas, estoque e configurações são só de operador autenticado com
permissão.

## APK Android

Fonte em `~/workspace/android-build/vip-fichas/` (build com `./build.sh`,
reaproveitando JDK/SDK de `~/workspace/android-build/`). O app abre o
sistema embutido nos assets (`appassets.androidplatform.net/assets/index.html`,
mesmo padrão da Bilheteria VIP), então funciona mesmo antes da publicação
no GitHub e sem depender do site no ar; a sincronização entre aparelhos
vem do Firestore quando ligado. Para atualizar o sistema dentro do APK,
copie o novo `index.html` para `app/assets/index.html` e rode o build.
Keystore própria do VIP Fichas em
`~/workspace/android-build/vip-fichas-release.keystore` (senha fora do
repositório, em arquivo local protegido).

## Estado atual / pendências

- Bebidas e preços ainda são os de exemplo do MVP aprovado (editáveis no
  Admin); falta Jackson mandar o cardápio/preços reais e o nome do bar
  (hoje "Meu Bar", Pix padrão `protech.eletricabv@gmail.com`).
- Publicado no GitHub na conta **bilheteriavipingressos-create**
  (repositório `vip-fichas`); a versão 1.3 (login limpo) foi publicada e
  verificada no ar em 2026-12-15, assim como a 1.4 (ícones SVG e
  simplificação) e a 1.5 (Balcão Rápido, fila de preparo, carteira em
  tela cheia e menu recolhível), a 1.6 (item zerado sem botões e no fim
  da carteira) e a 1.7 (pedidos e liberações mais recentes no topo).
  A versão 1.8 (Balcão Rápido com aviso fixo de confirmação: Liberar ou
  Cancelar) foi publicada e verificada no ar em 2026-12-15. A versão
  1.9 (diálogo central com todos os itens do cliente e quantidades
  selecionáveis para retirada) foi publicada e verificada no ar em
  2026-12-15. A versão 1.10 (mesmo diálogo de itens no escaneamento
  normal do Barman, código de 6 dígitos e busca por nome, com bip de
  leitura nos dois modos) foi publicada e verificada no ar em
  2026-12-15. A versão 1.11 (layout acessível em todo o sistema e aba
  Barman despoluída, sem mudar regras) foi publicada e verificada no
  ar em 2026-12-15. A versão 1.12 (barra de acesso rápido no rodapé do
  celular respeitando permissões, Pedidos e Saídas em cards limpos e
  foto da bebida da base de dados em pedidos, saídas e demais listas)
  está pronta localmente (sistema, catálogo e APK) aguardando
  republicação pelo agente principal.
- Em produção desde 2026-12-15: Firestore `vipfichas-990f4` criado,
  Authentication e-mail/senha ativo, domínio autorizado, regras
  publicadas, administrador criado e dados migrados (catálogo público
  lendo do Firestore). Câmera física só no aparelho.
- Versão 1.17 (regras publicáveis; conteúdo igual ao da 1.15 além do
  padrão de URL): republicar as regras novas no console
  Firebase é o passo que falta para as travas valerem no banco; depois
  testar no aparelho login, venda Pix, câmera do barman e fila.
- Próxima fase sugerida: Pix dinâmico com confirmação automática via
  provedor + webhook, para a ficha liberar sozinha em bar lotado.
