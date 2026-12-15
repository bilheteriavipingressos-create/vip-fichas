# VIP Fichas 1.0

Sistema de venda de fichas virtuais de cerveja e outras bebidas para bar
com bastante movimento. O cliente entra no catálogo, coloca as fichas no
carrinho, paga pelo Pix (QR Code na tela) e retira a bebida no balcão
apresentando o QR Code carteira, que o barman escaneia para liberar e
baixar o saldo (retirada parcial permitida).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Sistema completo (Painel, Catálogo, Caixa, Barman, Bebidas, Categorias, Estoque, Clientes, Pedidos/Carteiras, Resgates, Relatórios, Usuários, Configurações). Pronto para GitHub Pages. |
| `catalogo.html` | Catálogo público do cliente (mesma base, modo cliente: sem Admin/Barman). URL esperada após publicar: https://protecheletricabv.github.io/vip-fichas/catalogo.html |
| `firestore.rules` | Regras de segurança do Firestore (também copiáveis em Configurações → Banco de dados Firestore). |
| `../vip-fichas-apk/VIPFichas.apk` | App Android 1.0 (`br.com.vipfichas.app`), WebView com o sistema embutido nos assets e permissão de câmera para o QR do barman. |

## Como funciona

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
- **Barman:** leitura do QR pela câmera, código manual, busca por
  cliente/código, saldo, liberação parcial/total com transação, sem saldo
  negativo nem baixa duplicada, beep/vibração e últimas liberações.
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

## Banco de dados: modo local e Firestore

Sem `firebaseConfig`, o sistema roda **100% local** no aparelho/navegador
(dados no `localStorage`) — ideal para testar. Para sincronizar entre
celular do cliente, caixa e barman, ligue o Firestore:

1. Entre em **console.firebase.google.com** e crie um projeto novo para o
   VIP Fichas (ex.: `vip-fichas`).
2. **Criação → Firestore Database → Criar banco de dados**: modo de
   **produção**, região **southamerica-east1 (São Paulo)**.
3. **Criação → Authentication → Começar**: ative **E-mail/senha**. Em
   **Configurações → Domínios autorizados**, adicione
   `protecheletricabv.github.io`.
4. Na página inicial do projeto, toque no ícone **`</>` (Web)**, registre
   o app e copie o objeto **firebaseConfig**.
5. No sistema, **Configurações → Banco de dados Firestore**: cole o
   firebaseConfig, ligue a chave "Usar o Firestore", salve e toque em
   **Salvar e testar conexão**.
6. Toque em **Copiar regras de segurança**, abra **Firestore Database →
   Regras** no console, apague tudo, cole e **Publicar** (o mesmo texto
   está em `firestore.rules`).
7. Saia do sistema e, na tela de entrada, use **Criar administrador no
   Firestore e migrar dados** com seu e-mail e senha. Bebidas, categorias,
   clientes, pedidos, estoque e configurações sobem para o Firestore.
8. Depois de criado o projeto, o `firebaseConfig` deve ser embutido no
   `index.html`/`catalogo.html` antes de publicar no GitHub Pages, para o
   catálogo público do cliente enxergar o banco (o firebaseConfig não é
   senha; quem protege os dados são as regras).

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
- Ainda **não publicado** no GitHub (repositório `vip-fichas` a criar na
  publicação) e sem projeto Firebase criado — por isso o Firestore e a
  câmera física só podem ser validados depois, no aparelho.
- Próxima fase sugerida: Pix dinâmico com confirmação automática via
  provedor + webhook, para a ficha liberar sozinha em bar lotado.
