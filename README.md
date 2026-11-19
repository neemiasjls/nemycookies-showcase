# NemyCookies

**Site de pedidos e painel de gestão de um delivery de cookies artesanais, em uso no dia a dia do negócio.**

O cliente faz o pedido pelo site; o dono controla vendas, fiado, estoque, produção e custos por um painel pensado primeiro para o celular. Começou como loja de delivery e hoje é usado principalmente como ferramenta de gestão.

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![React](https://img.shields.io/badge/React_18-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-visual-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_+_RLS-3FCF8E?logo=supabase&logoColor=white)
![Mercado Pago](https://img.shields.io/badge/Mercado_Pago-pagamento-00B1EA)

---

## Mapa do negócio

```mermaid
flowchart LR
    subgraph VENDA["Três canais de venda"]
        SITE["Site\n(pedido online)"]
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
Cardápio com os sabores, carrinho e checkout com entrega ou retirada, pagamento pelo Mercado Pago e programa de fidelidade: o cliente entra pelo telefone e acompanha os pontos.

### Painel do dono
- **Fiado:** caderneta dos estabelecimentos parceiros — quem comprou, quanto deve e quando pagou.
- **Vendas, pedidos e pedido manual:** os três canais de venda num lugar só.
- **Estoque, produção e compras:** lotes de produção, gastos e o custo real de cada sabor.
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
    FN --> MP["Mercado Pago"]
```

- **Segurança no banco:** acesso controlado por RLS (cada linha só para quem pode ver) e regras sensíveis em funções do servidor.
- **Política de segurança de conteúdo (CSP)** conferida a cada build.
- **Celular primeiro:** o painel foi desenhado para ser usado entre uma entrega e outra.

---

## Sobre o código

O código é **privado por ser de um negócio em funcionamento**. Mostro a arquitetura e trechos em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
