## Paleta de Cores
 
A paleta do **Lab Manager** foi definida para transmitir confiança e organização, combinando com o contexto de um laboratório de biologia universitário, e para garantir legibilidade e contraste adequados a todos os usuários, inclusive à persona com necessidades de acessibilidade. Todas as cores foram testadas quanto ao contraste (ver [Teste de contraste](#teste-de-contraste)).
 
<p align="center"><img src="imagens/paleta-de-cores.png" alt="Paleta de cores do Lab Manager" height="520" /></p>
<p align="center"><em>Figura 1 — Paleta de cores do Lab Manager</em></p>

### Cores principais
 
| Cor | HEX | RGB | Significado | Propósito no sistema |
|-----|:---:|:---:|-------------|----------------------|
| **Verde-lab** | `#0F766E` | 15, 118, 110 | Natureza, vida e ciência; um verde-azulado que une a vitalidade do verde à calma do azul | Cor de identidade: botões principais, links, ícones ativos e destaques de navegação |
| **Verde escuro** | `#115E59` | 17, 94, 89 | Solidez e seriedade | Estados de interação (hover e pressionado) e textos de destaque sobre fundo claro |
| **Verde claro** | `#E6F4F1` | 230, 244, 241 | Leveza e acolhimento | Fundos de cartões em destaque, itens selecionados e avisos suaves |
 
### Cores secundárias
 
| Cor | HEX | RGB | Significado | Propósito no sistema |
|-----|:---:|:---:|-------------|----------------------|
| **Azul-marinho** | `#1E3A5F` | 30, 58, 95 | Autoridade, confiança e caráter institucional | Barra superior, rodapé e botões secundários |
| **Ardósia escuro** | `#1E293B` | 30, 41, 59 | Sobriedade e clareza | Texto principal e títulos |
| **Ardósia médio** | `#475569` | 71, 85, 105 | Neutralidade | Texto secundário e ícones inativos |
| **Ardósia claro** | `#64748B` | 100, 116, 139 | Discrição | Texto auxiliar (dicas, legendas) e bordas de campos de formulário |
 
### Cores neutras
 
| Cor | HEX | RGB | Propósito no sistema |
|-----|:---:|:---:|----------------------|
| **Branco** | `#FFFFFF` | 255, 255, 255 | Superfícies de cartões, formulários e áreas de leitura |
| **Fundo** | `#F8FAFC` | 248, 250, 252 | Fundo geral das telas, que reduz o brilho em relação ao branco puro |
| **Borda** | `#E2E8F0` | 226, 232, 240 | Divisores e contornos decorativos (nunca como único indicador de informação) |
 
### Cores semânticas
 
| Mensagem | HEX | RGB | Propósito no sistema |
|-----|:---:|:---:|----------------------|
| **Sucesso** | `#15803D` | 21, 128, 61 | Solicitação aprovada, material disponível, agendamento confirmado |
| **Alerta** | `#B45309` | 180, 83, 9 | Estoque baixo, prazo de 48 horas próximo, pendência de reposição |
| **Erro** | `#B91C1C` | 185, 28, 28 | Material indisponível, solicitação recusada, falha de preenchimento |
| **Informação** | `#1D4ED8` | 29, 78, 216 | Notificações e mensagens neutras do sistema |
 
### Justificativa: psicologia das cores e identidade da marca
 
- **Verde-azulado como cor de marca:** o verde é amplamente associado à natureza, à vida e à saúde, o que dialoga diretamente com o Laboratório de Biologia. O tom com base azulada acrescenta a sensação de calma, precisão e confiabilidade, adequada a um sistema que lida com materiais, equipamentos e prazos.
- **Azul-marinho como apoio:** o azul escuro é comumente associado a seriedade e confiança institucional. Ele dá estrutura às telas (barra superior e rodapé) e equilibra o verde, evitando um visual excessivamente "infantil" ou informal para um ambiente acadêmico.
- **Neutros em tons de ardósia:** os cinzas azulados mantêm o texto sóbrio e legível e não competem com as informações do laboratório, como quantidades, datas e status.
- **Cores semânticas convencionais:** verde para sucesso, âmbar para alerta, vermelho para erro e azul para informação seguem convenções que os usuários já reconhecem em outros sistemas, reduzindo o esforço de aprendizagem. Os tons foram escurecidos em relação aos "puros" para manter contraste adequado com texto branco.
- **Uso moderado da cor de destaque:** o Verde-lab aparece apenas nos elementos de ação e de identidade, de modo que o usuário identifique rapidamente onde clicar.
### Acessibilidade: contraste e legibilidade
 
O sistema deve atender ao nível **AA** das WCAG 2.2, que exige contraste mínimo de **4,5:1** para texto normal e **3:1** para texto grande e componentes de interface. Sempre que possível, o texto principal busca o nível **AAA** (7:1).
 
#### Teste de contraste
 
As razões abaixo foram calculadas com a fórmula de luminância relativa das WCAG, a mesma usada pelo [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Os resultados dos pares mais importantes podem ser conferidos diretamente na ferramenta.
 
| Combinação (texto sobre fundo) | Cores | Contraste | Nível (texto normal) |
|--------------------------------|:-----:|:---------:|:--------------------:|
| Texto principal sobre branco | `#1E293B` / `#FFFFFF` | 14,63:1 | AAA |
| Texto principal sobre fundo geral | `#1E293B` / `#F8FAFC` | 13,98:1 | AAA |
| Texto secundário sobre branco | `#475569` / `#FFFFFF` | 7,58:1 | AAA |
| Texto auxiliar sobre branco | `#64748B` / `#FFFFFF` | 4,76:1 | AA |
| Texto auxiliar sobre fundo geral | `#64748B` / `#F8FAFC` | 4,55:1 | AA |
| Texto branco no botão principal | `#FFFFFF` / `#0F766E` | 5,47:1 | AA |
| Link ou texto verde sobre branco | `#0F766E` / `#FFFFFF` | 5,47:1 | AA |
| Texto branco no estado hover do botão | `#FFFFFF` / `#115E59` | 7,58:1 | AAA |
| Texto verde sobre fundo claro | `#0F766E` / `#E6F4F1` | 4,84:1 | AA |
| Texto verde escuro sobre fundo claro | `#115E59` / `#E6F4F1` | 6,71:1 | AA |
| Texto branco na barra azul-marinho | `#FFFFFF` / `#1E3A5F` | 11,50:1 | AAA |
| Texto branco em mensagem de sucesso | `#FFFFFF` / `#15803D` | 5,02:1 | AA |
| Texto branco em mensagem de alerta | `#FFFFFF` / `#B45309` | 5,02:1 | AA |
| Texto branco em mensagem de erro | `#FFFFFF` / `#B91C1C` | 6,47:1 | AA |
| Texto branco em mensagem informativa | `#FFFFFF` / `#1D4ED8` | 6,70:1 | AA |
 
Todas as combinações de texto da paleta atingem pelo menos o nível AA. A cor de **Borda** (`#E2E8F0`) tem contraste de apenas 1,23:1 com o branco, por isso é usada somente como elemento decorativo. Os contornos de campos de formulário usam o **Ardósia claro** (`#64748B`), que atinge 3:1 ou mais, como exigem as WCAG para componentes de interface.
 
#### Como as cores favorecem a acessibilidade
 
- **Não depender só da cor:** status como "disponível", "pendente" ou "recusado" aparecem com ícone e texto, além da cor, para usuários com daltonismo ou baixa visão.
- **Hierarquia por peso e tamanho:** títulos e textos se diferenciam também pela tipografia (ver seção abaixo), e não apenas por variações de cor.
- **Fundo levemente acinzentado:** o fundo `#F8FAFC` suaviza o contraste excessivo do branco puro em telas, reduzindo o cansaço visual em leituras longas.
- **Foco visível:** a navegação por teclado usa um contorno de foco em Verde escuro, com contraste suficiente sobre todos os fundos da interface.
- **Compatibilidade com ampliação:** como as cores mantêm contraste adequado, o texto ampliado continua legível sem necessidade de ajustes.
Referência de princípios: [Material Design — Accessibility](https://m3.material.io/foundations/overview/principles).
 
---
 
## Tipografia
 
A tipografia do **Lab Manager** foi definida para atender a dois objetivos: **legibilidade** em telas de computador e celular, e **identidade visual** coerente com um sistema acadêmico, confiável e acolhedor para professores e técnicos do Laboratório de Biologia da UFAM. As duas fontes são do [Google Fonts](https://fonts.google.com/), têm licença livre (SIL Open Font License) e suportam os caracteres do português.
 
### Fontes escolhidas
 
| Função | Fonte | Pesos utilizados | Uso no sistema |
|:------:|:-----:|:----------------:|----------------|
| **Primária** | [Poppins](https://fonts.google.com/specimen/Poppins) | SemiBold (600) e Bold (700) | Títulos de telas, cabeçalhos de seções e títulos de cartões |
| **Secundária** | [Inter](https://fonts.google.com/specimen/Inter) | Regular (400), Medium (500) e SemiBold (600) | Corpo de texto, formulários, tabelas, botões, rótulos e mensagens do sistema |
 
---
 
### Fonte primária: Poppins (títulos)
 
<p align="center"><img src="imagens/fonte-primaria-poppins.png" alt="Especímen da fonte Poppins" height="320" /></p>
<p align="center"><em>Figura 2 — Fonte primária: Poppins</em></p>
A Poppins é uma fonte sem serifa de construção geométrica, com formas abertas e regulares e vários pesos disponíveis.
 
**Justificativa**
 
- **Legibilidade:** as letras têm desenhos simples e bem diferenciados, o que facilita a leitura rápida de títulos curtos, como "Agendar aula prática" ou "Meus pedidos". Nos pesos SemiBold e Bold, os títulos se destacam do corpo de texto sem depender apenas do tamanho, o que ajuda a organizar a hierarquia da tela.
- **Identidade visual:** o traço geométrico e arredondado transmite modernidade e organização, sem a rigidez de uma fonte puramente institucional. Isso combina com a proposta de substituir planilhas, e-mails e mensagens soltas por um sistema centralizado, amigável e fácil de usar.
- **Uso restrito a títulos:** a Poppins tem letras largas, por isso não é usada em textos longos, onde ocuparia muito espaço e cansaria a leitura.
---
 
### Fonte secundária: Inter (corpo de texto)
 
<p align="center"><img src="imagens/fonte-secundaria-inter.png" alt="Especímen da fonte Inter" height="320" /></p>
<p align="center"><em>Figura 3 — Fonte secundária: Inter</em></p>
A Inter é uma fonte sem serifa desenhada especificamente para interfaces em tela.
 
**Justificativa**
 
- **Legibilidade em tamanhos pequenos:** a altura-x grande e as aberturas amplas das letras mantêm o texto nítido em 14 px e 16 px, inclusive em celulares, que foram citados como forma de acesso pelos professores na pesquisa com usuários.
- **Caracteres distinguíveis:** letras e números que costumam se confundir (como "I", "l" e "1", ou "O" e "0") têm desenhos diferentes, o que reduz erros de leitura em códigos, quantidades e datas.
- **Dados do laboratório:** a Inter oferece números tabulares (alinhados em colunas), úteis para listas de materiais, quantidades disponíveis, horários e prazos, como a regra de antecedência mínima de 48 horas.
- **Acessibilidade:** o texto se mantém legível quando ampliado, o que atende à necessidade de ampliação de texto da persona com requisitos de acessibilidade.
- **Identidade visual:** o aspecto neutro e limpo deixa a Inter em segundo plano, de modo que o foco fique nas informações e nas ações do usuário, e combina bem com os títulos mais expressivos da Poppins.
---
 
### Escala tipográfica
 
A escala segue a organização de papéis do [Material Design Typography](https://m3.material.io/styles/typography/overview) (Display, Headline, Title, Body e Label). Nesse sistema, a fonte de marca fica nos níveis de maior destaque e uma fonte neutra nos demais, que é a mesma divisão adotada aqui entre Poppins e Inter.
 
| Papel | Fonte | Peso | Tamanho / altura de linha | Aplicação no Lab Manager |
|-------|:-----:|:----:|:-------------------------:|--------------------------|
| Headline | Poppins | Bold (700) | 32 / 40 px | Título principal da tela (ex.: "Agendar aula prática") |
| Title Large | Poppins | SemiBold (600) | 22 / 28 px | Seções e cartões (ex.: "Materiais solicitados") |
| Title Medium | Inter | Medium (500) | 16 / 24 px | Nome de item em listas (ex.: "Microscópio óptico") |
| Body Large | Inter | Regular (400) | 16 / 24 px | Texto principal, formulários e instruções |
| Body Medium | Inter | Regular (400) | 14 / 20 px | Informações complementares (datas, local, observações) |
| Label Large | Inter | SemiBold (600) | 14 / 20 px | Botões e rótulos de ação (ex.: "Confirmar agendamento") |
 
<p align="center"><img src="imagens/hierarquia-tipografica.png" alt="Hierarquia tipográfica aplicada ao Lab Manager" height="380" /></p>
<p align="center"><em>Figura 4 — Hierarquia tipográfica aplicada a uma tela do Lab Manager (exibida em escala ampliada)</em></p>
---
 
### Boas práticas de legibilidade e acessibilidade
 
- **Tamanho mínimo:** o corpo de texto usa 16 px, e 14 px apenas para informações secundárias.
- **Ampliação:** os tamanhos são definidos em unidades relativas (`rem`), permitindo ampliar o texto em até 200% sem perder conteúdo, conforme o critério 1.4.4 da WCAG.
- **Contraste:** o texto segue os contrastes mínimos da seção de cores (4,5:1 ou mais) e a hierarquia é marcada pelo peso e pelo tamanho da fonte, e não apenas pela cor.
- **Espaçamento:** a altura de linha de 1,4 a 1,5 vezes o tamanho da fonte mantém o texto arejado.
- **Fontes de reserva:** caso as fontes não carreguem, o sistema usa `font-family: 'Poppins', 'Segoe UI', sans-serif;` nos títulos e `font-family: 'Inter', 'Segoe UI', Roboto, sans-serif;` no corpo do texto.
---
 
### Referências
 
- Google Fonts: <https://fonts.google.com/>
- Material Design 3 — Typography: <https://m3.material.io/styles/typography/overview>
- Material Design 3 — Accessibility: <https://m3.material.io/foundations/overview/principles>
- WebAIM Contrast Checker: <https://webaim.org/resources/contrastchecker/>
- WCAG 2.2 — Web Content Accessibility Guidelines: <https://www.w3.org/TR/WCAG22/>
 
