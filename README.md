# Mariana Silva Estética: site-modelo

Modelo de demonstração criado por Jhonatan Zampieri para o Espaço Mariana Silva, em Amparo, SP. **Ainda não é o site oficial.**

- No ar: https://zampierijhonatan.github.io/Espaco-Mariana-Silva/
- Publicação: GitHub Pages, branch `main`. Cada `git push` atualiza o site em cerca de 1 minuto.

## Para continuar com o Claude

Comece a conversa com algo assim:

> Leia o README.md e o index.html deste repositório antes de mexer. Faça um `git pull` primeiro. Me mostre como ficou no celular antes de publicar.

## Como é feito

Um arquivo só: `index.html`, com HTML, CSS e JavaScript juntos. Não tem framework, instalação nem build. Para ver no computador, basta abrir o arquivo no navegador. De fora vêm só as fontes do Google Fonts e o mapa do Google.

### Onde mudar cada coisa

| O que | Onde |
|---|---|
| Número do WhatsApp | `WHATSAPP`, no começo do `<script>`, e também nos links `wa.me` e no texto da seção `#onde` |
| Serviços e descrições | lista `CUIDADOS`, no `<script>` |
| Turnos | `PERIODOS`, no `<script>` |
| Horário de funcionamento | `HORARIO`, no `<script>`, e também nos textos da seção `#horarios` e da abertura |
| Cores e fontes | `:root`, no começo do `<style>` |
| Avaliações | seção `#avaliacoes`. Se mudar a quantidade, ajuste o contador inicial `01 / 02` |
| Fotos | seção `#espaco`, hoje com espaços reservados |

## Identidade visual

A base é a marca que ela já usa: flor de lótus, cobre, café e bege.

- **Cores:** café `#3E2A22`, cobre `#B67D58`, cobre claro `#E6BC98`, areia `#E9D6C1`, verde folha `#2F5140`. O verde é reservado para ações e itens escolhidos.
- **Letras:** Marcellus nos títulos e Figtree nos textos.
- **Lótus:** abre na entrada do site. A pétala dela marca os serviços escolhidos.
- **Tom:** acolhedor e direto. A cliente fala com "a Mary".

### Evitar, para não ficar com cara de template

- Caixa dentro de caixa e vários cartões iguais
- Botões ovais misturados com botões quadrados
- Numeração 01, 02, 03 onde não existe ordem
- Faixa colorida na lateral de cartões
- Rótulos pequenos em maiúsculas acima dos títulos

A seção "Como você quer se cuidar hoje?" já segue isso e serve de referência para o resto.

## Como funciona o pedido

A cliente escolhe os serviços e o turno, e a função `atualizar()` escreve a mensagem e monta o link do WhatsApp. Nada é gravado nem enviado pelo site: quem envia é a própria cliente, no WhatsApp dela.

## Regras de conteúdo

- Só usar avaliação verdadeira, com o nome de quem escreveu e o texto igual ao do Google. Nunca inventar.
- Não prometer resultado, cura nem segurança em nenhum serviço.
- Não usar foto sem autorização.
- Instagram certo: [@mary__estetica](https://www.instagram.com/mary__estetica/), com dois underlines. O perfil `marianasilvaestetica` é de outra pessoa.

## O que falta

### No visual
- [ ] Passar "Antes de vir" para o estilo da seção de cuidados (hoje são quatro cartões numerados)
- [ ] Simplificar o painel de horários no mesmo caminho

### Antes de virar site oficial
- [ ] Aprovação da Mariana nos serviços e textos
- [ ] Conferir as duas avaliações, palavra por palavra, com as do Google
- [ ] Fotos reais e logotipo original no lugar da flor provisória
- [ ] Domínio próprio, registrado no nome dela, e hospedagem que aceite uso comercial
- [ ] Remover a linha `<meta name="robots" content="noindex">`, que esconde o site do Google
- [ ] Remover o aviso de demonstração do rodapé

## Antes de publicar, conferir

1. Larguras de 320, 375, 393 e 1280 px, sem rolagem para o lado.
2. Escolher serviços em categorias diferentes e ver se a mensagem sai certa.
3. Abrir no celular os links de WhatsApp, rota e Instagram.

O mapa pode aparecer cortado no simulador de celular do Chrome com "Fit to window". Nos testes foi falha do simulador, não do site.
