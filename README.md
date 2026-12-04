# NemyCookies

**Site e painel de gestão de um negócio de cookies artesanais, em uso no dia a dia.**

O site mostra o cardápio e o programa de fidelidade, e os pedidos chegam pelo WhatsApp. O dono controla vendas, fiado, estoque, produção, compras e custos por um painel pensado primeiro para o celular. Começou como loja de delivery com pagamento online; hoje é usado principalmente como ferramenta de gestão (o checkout online está desligado, sem apagar o código, e volta com uma chave de configuração).

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![React](https://img.shields.io/badge/React_18-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-visual-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_+_RLS-3FCF8E?logo=supabase&logoColor=white)
![Pix](https://img.shields.io/badge/Pix-QR_code-32BCAD)

---

## Mapa do negócio

```mermaid
flowchart LR
    subgraph VENDA["Três canais de venda"]
        SITE["WhatsApp\n(cardápio no site)"]
        FIA["Fiado\n(estabelecimentos parceiros)"]
        DIR["Venda direta\n(pedido manual)"]
    end
    subgraph PROD["Produção"]
        COM["Compras de insumos"] --> LOT["Lotes de produção"] --> EST["Estoque"]
    end
    subgraph GEST["Gestão"]
        CUS["Custo real\npor sabor"] --> PRE["Precificação\ne margem"]
        HIS["Histórico\nde vendas"]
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
Cardápio com os sabores e programa de fidelidade: o cliente entra pelo telefone e acompanha os pontos. Os pedidos vão para o WhatsApp. O carrinho e o checkout com Mercado Pago continuam no código, desligados por uma chave, e o servidor recusa pedido enquanto ela estiver desligada.

### Painel do dono
- **Fiado:** caderneta dos estabelecimentos parceiros — quem comprou, quanto deve e quando pagou, com fechamento antecipado ou parcial e mensagem de cobrança com o link do Pix.
- **Pix na rua:** botão por sabor que soma o total e gera um QR code grande, com copia e cola e envio do link.
- **Vendas, pedidos e pedido manual:** os três canais de venda num lugar só.
- **Estoque, produção e compras:** lotes de produção, gastos e o custo real de cada sabor. Cada compra fica "a anotar" até ir para a planilha de gastos, e um botão copia as compras já no formato dela.
- **Precificação e histórico:** margem por sabor e evolução das vendas.
- **Etiquetas:** gera as etiquetas dos produtos em PDF.

---

## Arquitetura

```mermaid
flowchart LR
    C["Cliente\n(site)"] --> WEB
    D["Dono\n(painel no celular)"] --> WEB
    WEB["React + TypeScript\nsite estático em CDN"] --> SB
    subgraph SB["Supabase"]
        DB[("PostgreSQL\ncom RLS")]
        FN["Funções SQL\ne Edge Functions"]
    end
    FN -.->|"checkout desligado"| MP["Mercado Pago"]
```

- **Segurança no banco:** acesso controlado por RLS (cada linha só para quem pode ver) e regras sensíveis em funções do servidor.
- **Política de segurança de conteúdo (CSP)** conferida a cada build.
- **Funções do servidor fechadas:** aceitam chamadas só do próprio site, devolvem erro genérico (sem detalhe do banco) e não guardam telefone no histórico.
- **Celular primeiro:** o painel foi desenhado para ser usado entre uma entrega e outra.

---

## Sobre o código

O código é **privado por ser de um negócio em funcionamento**. Mostro a arquitetura e trechos em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
