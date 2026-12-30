# NemyCookies

**Site e painel de gestão de um negócio de cookies artesanais, em uso no dia a dia.**

O site mostra o cardápio, e os pedidos chegam pelo WhatsApp. O dono controla vendas, fiado, estoque, produção, compras e custos por um painel pensado primeiro para o celular. Começou como loja de delivery com pagamento online; hoje é usado principalmente como ferramenta de gestão (o checkout online está desligado, sem apagar o código, e volta com uma chave de configuração).

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![React](https://img.shields.io/badge/React_18-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-visual-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_+_RLS-3FCF8E?logo=supabase&logoColor=white)
![Pix](https://img.shields.io/badge/Pix-QR_code-32BCAD)

---

## Mapa do negócio

```mermaid
flowchart LR
    subgraph VENDA["Três canais de venda"]
        SITE["WhatsApp<br/>(cardápio no site)"]
        FIA["Fiado<br/>(estabelecimentos parceiros)"]
        DIR["Venda direta<br/>(pedido manual)"]
    end
    subgraph PROD["Produção"]
        COM["Compras de insumos"] --> LOT["Lotes de produção"] --> EST["Estoque"]
    end
    subgraph GEST["Gestão"]
        CUS["Custo real<br/>por sabor"] --> PRE["Precificação<br/>e margem"]
        HIS["Histórico<br/>de vendas"]
    end
    SITE --> HIS
    FIA --> HIS
    DIR --> HIS
    EST --> SITE
    EST --> FIA
    EST --> DIR
    LOT --> CUS
```

---

## O que faz

### Site do cliente
Cardápio com os sabores, pedido pelo WhatsApp e uma página de privacidade que diz o que é guardado e por quanto tempo.

O que o negócio não usa agora fica **desligado por chave, sem apagar código nem dados**: o carrinho com checkout do Mercado Pago e a área da cliente com programa de pontos. Enquanto a chave está desligada, o servidor também recusa o pedido, não só a tela.

### Painel do dono
- **Fiado:** caderneta dos estabelecimentos parceiros — quem comprou, quanto deve e quando pagou, com fechamento antecipado ou parcial e mensagem de cobrança com o link do Pix. Quem atrasou pode juntar o fechamento vencido com o próximo numa cobrança só.
- **Pix na rua:** botão por sabor que soma o total e gera um QR code grande, com copia e cola e envio do link.
- **Levei para vender:** o que saiu para a rua, o que vendeu e o que voltou, com o resultado guardado no fechamento. Se um sabor vendido não estava na lista do dia, o painel pergunta de onde ele saiu, para o estoque não mentir.
- **Vendas, pedidos e pedido manual:** os três canais de venda num lugar só, com a taxa do cartão em porcentagem ou pelo valor que de fato caiu.
- **Estoque, produção e compras:** lotes de produção, gastos e o custo real de cada sabor. Cada compra fica "a anotar" até ir para a planilha de gastos, e um botão copia as compras já no formato dela. Uma nota mista é separada por categoria.
- **Precificação e histórico:** margem por sabor e evolução das vendas.
- **Etiquetas:** gera as etiquetas dos produtos em PDF.

---

## Arquitetura

```mermaid
flowchart LR
    C["Cliente<br/>(site)"] --> WEB
    D["Dono<br/>(painel no celular)"] --> WEB
    WEB["React + TypeScript<br/>site estático em CDN"] --> SB
    subgraph SB["Supabase"]
        DB[("PostgreSQL<br/>com RLS")]
        FN["Funções SQL<br/>e Edge Functions"]
    end
    FN -.->|"checkout desligado"| MP["Mercado Pago"]
```

- **Login do painel em sessões no banco:** mostra os aparelhos conectados, permite sair de todos e trava tentativas repetidas sem trancar o dono do lado de fora.
- **Pix conferido no servidor:** a página de pagamento só mostra o QR code se ele for mesmo o da loja, e o painel avisa quando a chave mudou.
- **Dado só enquanto serve (LGPD):** uma rotina diária apaga os dados pessoais de quem não compra há 2 anos e não deve nada.
- **Segurança no banco:** acesso controlado por RLS (cada linha só para quem pode ver) e regras sensíveis em funções do servidor.
- **Política de segurança de conteúdo (CSP)** conferida a cada build.
- **Funções do servidor fechadas:** aceitam chamadas só do próprio site, devolvem erro genérico (sem detalhe do banco) e não guardam telefone no histórico.
- **Site no ar igual ao build:** depois de publicar, um script compara arquivo por arquivo.
- **Falha nunca é calada:** se a internet cai no meio de uma baixa, o painel avisa em vez de fingir que gravou.
- **Celular primeiro:** o painel foi desenhado para ser usado entre uma entrega e outra.

---

## Sobre o código

O código é **privado por ser de um negócio em funcionamento**. Mostro a arquitetura e trechos em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
