# NemyCookies

**Site e painel de gestão de um negócio de cookies artesanais, em uso no dia a dia.**

Os pedidos chegam pelo WhatsApp, e o site leva a cliente até lá. O dono controla vendas, fiado, estoque, produção, compras e custos por um painel pensado primeiro para o celular.

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![React](https://img.shields.io/badge/React_18-telas-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-visual-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_+_RLS-3FCF8E?logo=supabase&logoColor=white)
![Pix](https://img.shields.io/badge/Pix-QR_code-32BCAD)

---

## Números

| | |
|---|---|
| **160+** regras de negócio escritas | mais de 110 confirmadas com o dono |
| **100** operações entre a tela e o servidor | vendas, fiado, produção, compras, custos e Pix |
| **48** mudanças de banco versionadas | guardadas em ordem, uma por assunto |
| **190** envios de código | desde junho de 2026 |

---

## Mapa do negócio

```mermaid
flowchart LR
    subgraph VENDA["Três canais de venda"]
        SITE["Pedido<br/>pelo WhatsApp"]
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

**Site:** leva quem quer comprar para o WhatsApp e abre a cobrança por Pix.

**Painel do dono**, feito para ser usado no celular entre uma entrega e outra:

| Parte | Para que serve |
|---|---|
| Vendas | junta os três canais num lugar só |
| Fiado | quem comprou, quanto deve e a cobrança com Pix |
| Pix na rua | soma o pedido e mostra o QR code na hora |
| Produção e estoque | lotes, o que saiu para vender e o que voltou |
| Compras e custos | custo real de cada sabor |
| Preços e histórico | margem por sabor e evolução das vendas |

---

## Estrutura

```mermaid
flowchart LR
    C["Cliente<br/>(site)"] --> WEB
    D["Dono<br/>(painel no celular)"] --> WEB
    WEB["React + TypeScript<br/>site estático em CDN"] --> SB
    subgraph SB["Supabase"]
        DB[("PostgreSQL<br/>com RLS")]
        FN["Funções SQL<br/>e Edge Functions"]
    end
```

- **Telas:** um site só, com a parte da cliente e o painel do dono.
- **Regras no servidor:** o que envolve dinheiro e permissão é conferido no banco, não só na tela.
- **Dado pessoal só enquanto serve:** uma rotina apaga o que não é mais necessário (LGPD).

---

## Do cookie anotado ao dinheiro recebido

```mermaid
sequenceDiagram
    actor P as Quem compra
    actor D as Dono
    participant S as Sistema
    participant B as Banco de dados
    P->>D: leva os cookies e anota
    D->>S: registra a venda, sabor por sabor
    S->>B: grava a venda e acerta o estoque juntos
    B-->>S: confirma, ou recusa tudo
    Note over S,B: no fim do mês, as compras viram um fechamento
    D->>S: abre a cobrança da pessoa
    S-->>P: mensagem pronta no WhatsApp com o link do Pix
    P->>S: abre o link
    S->>B: este código é mesmo da loja?
    B-->>S: sim
    S-->>P: mostra o QR code
    P->>D: paga
    D->>S: dá baixa
    S->>B: a venda passa a contar como dinheiro recebido
```

**O que esse desenho garante:** fiado não aparece como dinheiro antes de ser pago, e venda e estoque nunca ficam um sem o outro.

### Por onde passa um lote de produção

```mermaid
stateDiagram-v2
    state "Produzido" as A
    state "Levado para vender" as B
    state "Conferência" as C
    state "Ajuste" as R
    state "Encerrado" as E
    [*] --> A
    A --> B: sai do estoque
    B --> C: vendas abatidas do lote
    C --> R: a conta não bate
    R --> C: diz de onde saiu cada cookie
    C --> E: tudo explicado
    E --> [*]
```

### Como os dados se ligam

```mermaid
erDiagram
    ESTABELECIMENTO["Estabelecimento"]
    CLIENTE["Cliente"]
    VENDA["Venda"]
    FECHAMENTO["Fechamento"]
    ITEM["Item da venda"]
    SABOR["Sabor"]
    RECEITA["Receita"]
    INGREDIENTE["Ingrediente"]
    COMPRA["Compra"]
    ESTABELECIMENTO ||--o{ CLIENTE : tem
    CLIENTE ||--o{ VENDA : faz
    CLIENTE ||--o{ FECHAMENTO : recebe
    FECHAMENTO ||--o{ VENDA : junta
    VENDA ||--|{ ITEM : "contém"
    SABOR ||--o{ ITEM : aparece
    SABOR ||--o{ RECEITA : usa
    INGREDIENTE ||--o{ RECEITA : entra
    COMPRA ||--o{ INGREDIENTE : abastece
```

Visão simplificada: mostra as ligações, não o banco inteiro.

---

## Problemas reais e como resolvi

| Problema | Decisão | Por quê |
|---|---|---|
| A internet cai na rua, no meio de uma baixa | O painel avisa que não gravou, em vez de seguir como se tivesse dado certo | Uma venda que some em silêncio vira dívida errada na caderneta |
| Um sabor vendido não estava na lista do dia | O sistema pergunta de onde ele saiu antes de fechar | Estoque que aceita qualquer número para de servir |
| Quem atrasou o fiado volta a comprar | O fechamento vencido se junta ao próximo numa cobrança só | Duas cobranças confundem o parceiro e atrasam as duas |
| QR code de Pix pode ser adulterado | A página só mostra o código depois de o servidor confirmar que ele é da loja | O dinheiro iria para outra conta sem ninguém perceber |
| O pagamento online deixou de ser usado | Ficou desligado por chave, na tela e no servidor, sem apagar nada | Volta quando o negócio precisar, sem refazer |
| Publicação que parece ter dado certo | Um script compara o site no ar com o que foi gerado, arquivo por arquivo | "Publicado" passa a ser fato conferido |

---

## O que eu fiz

Tudo, do começo ao fim: entender como o negócio vende, desenhar as telas para o celular, modelar o banco, escrever as regras de dinheiro e estoque, cuidar da segurança e da privacidade, publicar e manter em uso.

---

## Sobre o código

O código é **privado por ser de um negócio em funcionamento**. Em entrevista, mostro o sistema funcionando, a arquitetura e trechos do código.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
