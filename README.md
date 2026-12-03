# TP3 – Interação Humano-Computador (IHC)
# Lab Manager
<img height="340" alt="Banner Profissional de Gestão Laboratorial" src="https://github.com/user-attachments/assets/76216478-f521-437b-9c9f-af283156924f" />


**Instituição:** Universidade Federal do Amazonas (UFAM) – Instituto de Ciências Exatas e Tecnologia (ICET)  
**Disciplina:** Interação Humano-Computador (IHC)  
**Trabalho:** Trabalho Prático 3 (TP3)  
**Ano:** 2026

## Integrantes

- Bruno Gomes
- Davi Marques
- Emanuel Queiroz
- Guilherme Alencar
- Kairlly Magalhães
- Sergio Roberto

---


## Sumnários


- [1.Mural de Inspiração](https://github.com/kurenai-shu/TP3-Interacao-Humano-Computador/blob/main/Design-interface/1-mural-de-inspiracao/mural-de-inspiracao.md)
- [2.Paleta Tipografia](https://github.com/kurenai-shu/TP3-Interacao-Humano-Computador/blob/main/Design-interface/2-paleta-tipografia/paleta-tipografia.md)
- [3.Icones Ilustrativos]()
- [4.Design Final]()
- [5.Micro interações]()
- [6.Heurísticas ux]()



---

## 📌 Sobre o trabalho

Este repositório reúne o **design completo da interface** do aplicativo proposto pela equipe, com foco na **qualidade de uso**. O protótipo interativo representa não só o visual, mas também os principais fluxos de interação e as respostas do sistema, mostrando como o usuário realiza suas principais tarefas.

O protótipo é coerente com os artefatos das etapas anteriores do projeto (HTAs, diagramas MoLIC e sketches).

**Etapas:** 1. Identidade e Inspiração → 2. Direção Visual → 3. Prototipação Interativa → 4. Apresentação e Discussão

---

## 📂 Estrutura do repositório

```
TP3-Interacao-Humano-Computador/
├── README.md
├── LICENSE
└── Design-interface/
    ├── 1-mural-de-inspiracao/   → imagens e fontes de referência
    ├── 2-paleta-tipografia/     → cores, fontes e justificativas
    ├── 3-icones-ilustracoes/    → exemplos e explicações
    ├── 4-design-final/          → telas exportadas e link para o protótipo
    ├── 5-microinteracoes/       → vídeos ou GIFs de microanimações
    └── 6-heuristicas-ux/        → telas e explicação dos critérios
```

---

## 1️⃣ Mural de Inspiração

📁 [`Design-interface/1-mural-de-inspiracao`](./Design-interface/1-mural-de-inspiracao)

Referências visuais que orientam o estilo e o clima do aplicativo.

![Mural de inspiração](./Design-interface/1-mural-de-inspiracao/mural.png)

**Conceito e experiência que queremos transmitir:**
`[Descreva o clima do app: acolhedor, moderno, divertido, confiável…]`

**Referências utilizadas:**
- `[Referência 1 – o que inspirou]`
- `[Referência 2 – o que inspirou]`
- `[Referência 3 – o que inspirou]`
- Estilos de design: [Material Design 3](https://m3.material.io/)

---

## 2️⃣ Paleta de Cores e Tipografia

📁 [`Design-interface/2-paleta-tipografia`](./Design-interface/2-paleta-tipografia)

### 🎨 Paleta de cores

![Paleta de cores](./paleta-de-cores.png)

| Papel | Cor | HEX | Significado e propósito |
|---|---|---|---|
| Primária | `[nome]` | `#______` | `[psicologia da cor + identidade da marca]` |
| Secundária | `[nome]` | `#______` | `[…]` |
| Destaque | `[nome]` | `#______` | `[…]` |
| Texto | `[nome]` | `#______` | `[…]` |
| Fundo | `[nome]` | `#______` | `[…]` |
| Feedback (sucesso/erro/alerta) | `[nome]` | `#______` | `[cores que comunicam estado do sistema]` |

**Justificativa (psicologia das cores e identidade da marca):**
`[Explique por que essas cores combinam com a proposta do app.]`

**Acessibilidade – testes de contraste** (via [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)):

| Combinação (texto / fundo) | Razão de contraste | WCAG AA (4.5:1) | WCAG AAA (7:1) |
|---|---|---|---|
| `#______` / `#______` | `__:1` | ✅ / ❌ | ✅ / ❌ |
| `#______` / `#______` | `__:1` | ✅ / ❌ | ✅ / ❌ |
| `#______` / `#______` | `__:1` | ✅ / ❌ | ✅ / ❌ |

### 🔤 Tipografia

| Uso | Fonte | Justificativa |
|---|---|---|
| Primária (títulos) | **Poppins** | `[legibilidade e identidade visual]` |
| Secundária (corpo de texto) | **Inter** | `[legibilidade em tamanhos pequenos, telas]` |

![Fonte primária – Poppins](./fonte-primaria-poppins.png)
![Fonte secundária – Inter](./fonte-secundaria-inter.png)

**Hierarquia tipográfica:**

![Hierarquia tipográfica](./hierarquia-tipografica.png)

Fontes: [Google Fonts](https://fonts.google.com/) · [Material Design Typography](https://m3.material.io/styles/typography/overview)

---

## 3️⃣ Ícones e Ilustrações

📁 [`Design-interface/3-icones-ilustracoes`](./Design-interface/3-icones-ilustracoes)

**Estilo adotado:** `[ex.: ícones de contorno (outline), traço de 2px, cantos arredondados]`
**Biblioteca(s):** `[Material Symbols / Phosphor Icons / Undraw]`

![Ícones e ilustrações](./Design-interface/3-icones-ilustracoes/icones.png)

**Consistência semântica** – o mesmo ícone comunica a mesma ação em todas as telas:

| Ícone | Significado / ação | Telas em que aparece |
|---|---|---|
| `[ícone]` | `[ex.: voltar]` | `[…]` |
| `[ícone]` | `[ex.: adicionar]` | `[…]` |
| `[ícone]` | `[ex.: confirmar / sucesso]` | `[…]` |

**Comunicabilidade:** `[Quais signos foram escolhidos e como expressam intenções e feedbacks.]`

---

## 4️⃣ Nome e Logotipo

![Logotipo](./Design-interface/4-design-final/logotipo.png)

**Nome:** `[NOME DO APP]`
**Conceito semântico:** `[Por que esse nome? O que ele significa?]`
**Conceito visual:** `[Formas, símbolo e ideia por trás do logotipo.]`
**Como cor, forma e tipografia comunicam a proposta:** `[…]`

---

## 5️⃣ Tutorial (Onboarding)

Apresentado no **primeiro acesso**, introduz de forma breve as principais funcionalidades e formas de interação do app. No Figma, o fluxo está em uma seção separada, com a sequência completa de telas e interações.

🔗 [Ver fluxo de onboarding no Figma](COLE_O_LINK_AQUI)

| Passo | Tela | O que apresenta |
|---|---|---|
| 1 | `[Boas-vindas]` | `[…]` |
| 2 | `[…]` | `[…]` |
| 3 | `[…]` | `[…]` |
| 4 | `[…]` | `[…]` |

![Fluxo de onboarding](./Design-interface/4-design-final/onboarding.png)

---

## 6️⃣ Design Final e Protótipo Interativo

📁 [`Design-interface/4-design-final`](./Design-interface/4-design-final)

🔗 **[Abrir protótipo no Figma](COLE_O_LINK_AQUI)**

### Principais fluxos de uso

| Fluxo / tarefa | Descrição | Artefato relacionado (HTA / MoLIC / sketch) |
|---|---|---|
| `[Tarefa 1]` | `[…]` | `[…]` |
| `[Tarefa 2]` | `[…]` | `[…]` |
| `[Tarefa 3]` | `[…]` | `[…]` |

### Telas

| Tela | Preview |
|---|---|
| `[Home]` | ![Home](./Design-interface/4-design-final/home.png) |
| `[Tela 2]` | ![Tela 2](./Design-interface/4-design-final/tela2.png) |
| `[Tela 3]` | ![Tela 3](./Design-interface/4-design-final/tela3.png) |

---

## 7️⃣ Microinterações

📁 [`Design-interface/5-microinteracoes`](./Design-interface/5-microinteracoes)

| Microinteração | Onde ocorre | Objetivo / feedback ao usuário | Arquivo |
|---|---|---|---|
| `[ex.: botão muda de estado ao tocar]` | `[tela]` | `[…]` | `[gif/vídeo]` |
| `[ex.: animação de sucesso]` | `[tela]` | `[…]` | `[gif/vídeo]` |

---

## 8️⃣ Heurísticas, UX, Comunicabilidade e Acessibilidade

📁 [`Design-interface/6-heuristicas-ux`](./Design-interface/6-heuristicas-ux)

### Heurísticas de Nielsen aplicadas

| Heurística | Onde e como se manifesta |
|---|---|
| 1 – Visibilidade do estado do sistema | `[ex.: loading spinner e feedback visual ao enviar formulário]` |
| 2 – Correspondência entre o sistema e o mundo real | `[…]` |
| 3 – Controle e liberdade do usuário | `[…]` |
| 4 – Consistência e padrões | `[…]` |
| 5 – Prevenção de erros | `[…]` |
| 6 – Reconhecimento em vez de memorização | `[…]` |
| 7 – Flexibilidade e eficiência de uso | `[…]` |
| 8 – Design estético e minimalista | `[…]` |
| 9 – Ajudar a reconhecer, diagnosticar e corrigir erros | `[…]` |
| 10 – Ajuda e documentação | `[…]` |

### Acessibilidade

- **Contraste:** `[…]`
- **Tamanho de toque:** `[ex.: alvos de no mínimo 48×48 dp]`
- **Texto alternativo:** `[…]`
- **Legibilidade:** `[tamanhos mínimos de fonte, espaçamento]`

### Comunicabilidade – signos metalinguísticos

Evidências de ícones que explicam ou reforçam mensagens, feedbacks e cores que comunicam o estado do sistema:

| Signo | Tela | O que comunica |
|---|---|---|
| `[ex.: ✔ verde]` | `[…]` | `[sucesso na ação]` |
| `[ex.: ícone de alerta]` | `[…]` | `[…]` |

---

## 👥 Equipe

| Nome | GitHub | Contribuição |
|---|---|---|
|
