# Perguntas Frequentes (FAQ)

Esta página responde às perguntas mais comuns sobre o ColorStrap, suas funcionalidades e uso.

## Índice

- [[Perguntas Gerais](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#perguntas-gerais)](#perguntas-gerais)
- [[Paletas de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#paletas-de-cores)](#paletas-de-cores)
- [[Conversor de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#conversor-de-cores)](#conversor-de-cores)
- [[Gerador de Gradientes](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#gerador-de-gradientes)](#gerador-de-gradientes)
- [[Esquemas de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#esquemas-de-cores)](#esquemas-de-cores)
- [[Roda de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#roda-de-cores)](#roda-de-cores)
- [[Verificador de Contraste](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#verificador-de-contraste)](#verificador-de-contraste)
- [[Simulador de Daltonismo](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#simulador-de-daltonismo)](#simulador-de-daltonismo)
- [[Temas e Personalização](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#temas-e-personaliza%C3%A7%C3%A3o)](#temas-e-personalização)
- [[Questões Técnicas](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#quest%C3%B5es-t%C3%A9cnicas)](#questões-técnicas)

---

## Perguntas Gerais

### O que é o ColorStrap?

ColorStrap é uma plataforma online que oferece ferramentas para trabalhar com cores no desenvolvimento web e design. Inclui funcionalidades como geração de paletas, conversão de formatos de cores, criação de gradientes, verificação de contraste e simulação de daltonismo.

### O ColorStrap é gratuito?

Sim, o ColorStrap é completamente gratuito e open-source. Você pode usar todas as ferramentas sem qualquer custo ou restrição.

### O ColorStrap funciona offline?

Sim, o ColorStrap é uma Progressive Web App (PWA) que pode ser instalada e usada offline em dispositivos compatíveis.

### Como instalar o ColorStrap no meu dispositivo?

Em navegadores compatíveis, você verá um ícone de instalação na barra de endereço ao visitar [[colorstrap.vercel.app](https://colorstrap.vercel.app/)](https://colorstrap.vercel.app/). Clique neste ícone para instalar a aplicação em seu dispositivo.

### Meus dados são compartilhados com terceiros?

Não, o ColorStrap processa tudo localmente no seu navegador. Nenhum dado é enviado para servidores externos ou compartilhado com terceiros.

### Onde meus dados são armazenados?

Suas paletas e preferências são armazenadas apenas no localStorage do seu navegador. Esses dados permanecem apenas no seu dispositivo.

---

## Paletas de Cores

### Como gerar uma paleta de cores?

Na seção "Paletas", escolha o modo de cor desejado (análogas, complementares, etc.), ajuste o número de cores e clique em "Gerar Nova".

### O que são cores análogas?

Cores análogas são cores adjacentes na roda de cores. Elas criam harmonias suaves e naturais, sendo excelentes para designs coesos.

### O que são cores complementares?

Cores complementares são cores opostas na roda de cores. Elas criam alto contraste e vibração visual, sendo ideais para destaque.

### Como salvar uma paleta?

Após gerar uma paleta que você gosta, clique no botão "Salvar". A paleta será armazenada no seu navegador e aparecerá na seção de paletas salvas.

### Quantas paletas posso salvar?

O ColorStrap armazena até 20 paletas mais recentes. Após esse limite, as paletas mais antigas são automaticamente removidas.

### Como usar uma paleta salva?

Clique na paleta salva que deseja usar para restaurá-la como paleta atual. Você pode então copiar cores individuais ou continuar personalizando-a.

### Como excluir uma paleta salva?

Nas paletas salvas, clique no ícone de lixeira presente em cada paleta para removê-la.

### Como exportar minhas paletas?

Atualmente, você pode copiar cores individuais. No futuro, planejamos adicionar funcionalidades para exportar paletas em diversos formatos.

---

## Conversor de Cores

### Quais formatos de cores o conversor suporta?

O conversor suporta os formatos HEX (#RRGGBB), RGB (Red, Green, Blue) e HSL (Hue, Saturation, Lightness).

### Como inserir um valor de cor?

Você pode usar o seletor visual (color picker) ou digitar o valor de cor diretamente no campo de texto. O conversor aceita formatos como: `#FF0000`, `rgb(255, 0, 0)` ou `hsl(0, 100%, 50%)`.

### Como copiar uma cor convertida?

Clique no ícone de cópia ao lado do formato que deseja copiar. O valor será copiado para a área de transferência.

### Por que os valores RGB ou HSL podem ser ligeiramente diferentes entre navegadores?

Diferentes navegadores podem usar algoritmos de arredondamento diferentes ao converter entre formatos de cores, causando pequenas variações.

---

## Gerador de Gradientes

### Quais tipos de gradientes posso criar?

Você pode criar gradientes lineares, radiais e cônicos.

### Como adicionar mais cores ao gradiente?

Clique no botão "+" ao lado dos seletores de cor para adicionar uma nova cor ao gradiente.

### Como ajustar o ângulo do gradiente?

Para gradientes lineares e cônicos, use o controle deslizante de ângulo para ajustar a direção.

### Como usar o código do gradiente gerado?

Copie o código CSS exibido na parte inferior da ferramenta e cole-o na propriedade `background` do seu CSS.

---

## Esquemas de Cores

### Qual a diferença entre os tipos de esquemas?

- **Monocromático**: Variações de uma única cor
- **Análogo**: Cores adjacentes na roda de cores
- **Complementar**: Uma cor e sua oposta
- **Complementar Dividido**: Uma cor e as duas cores adjacentes à sua complementar
- **Triádico**: Três cores equidistantes na roda
- **Tetrádico**: Quatro cores equidistantes na roda

### Como usar os esquemas de cores em meu projeto?

Selecione uma cor base e um tipo de esquema. O ColorStrap gerará um conjunto de cores harmônicas que você pode copiar individualmente.

### Quais são os melhores esquemas para diferentes tipos de design?

- **Websites**: Esquemas análogos ou complementares divididos oferecem harmonias agradáveis
- **Logos**: Esquemas complementares criam contraste forte
- **UI/UX**: Esquemas monocromáticos são excelentes para interfaces consistentes
- **Infográficos**: Esquemas triádicos ou tetrádicos fornecem variedade visual

---

## Roda de Cores

### Como usar a roda de cores interativa?

Clique ou arraste na roda para selecionar uma cor base. Use os botões abaixo da roda para visualizar diferentes harmonias de cores.

### O que representam os pontos na roda de cores?

O ponto principal representa a cor selecionada. Os pontos adicionais que aparecem ao selecionar uma harmonia representam as cores que fazem parte dessa harmonia.

### Como salvar cores da roda de cores?

Atualmente, você pode visualizar as cores no exemplo de harmonia. No futuro, adicionaremos a capacidade de exportar diretamente da roda de cores.

---

## Verificador de Contraste

### O que significam os resultados de conformidade WCAG AA e AAA?

- **WCAG AA**: Nível mínimo de conformidade recomendado. Requer taxa de contraste de 4.5:1 para texto normal.
- **WCAG AAA**: Nível avançado de conformidade. Requer taxa de contraste de 7:1 para texto normal.

### Que taxa de contraste devo buscar?

- Para texto normal (menor que 18pt), busque pelo menos 4.5:1
- Para texto grande (maior que 18pt ou 14pt em negrito), busque pelo menos 3:1
- Para melhor acessibilidade, busque taxas de 7:1 ou superiores

### Como melhorar o contraste de cores?

- Aumente a diferença de luminosidade entre as cores
- Use cores mais escuras para texto em fundos claros
- Use cores mais claras para texto em fundos escuros
- Evite combinações de cores com matizes similares

---

## Simulador de Daltonismo

### Quais tipos de daltonismo o simulador suporta?

O simulador suporta os principais tipos de daltonismo:
- **Protanopia**: Dificuldade em perceber o vermelho
- **Deuteranopia**: Dificuldade em perceber o verde
- **Tritanopia**: Dificuldade em perceber o azul
- **Achromatopsia**: Ausência total de percepção de cores

### Como usar o simulador de daltonismo?

Faça upload de uma imagem usando o botão de seleção de arquivo. A imagem original será exibida junto com a versão simulada. Você pode alternar entre diferentes tipos de daltonismo usando o menu suspenso.

### Que formatos de imagem são suportados?

O simulador suporta os formatos JPG, PNG, GIF e SVG.

### Existe limite de tamanho para as imagens?

Recomendamos imagens de até 5MB para melhor performance.

---

## Temas e Personalização

### Como alternar entre temas claro e escuro?

Clique no ícone de sol/lua no cabeçalho para alternar entre os temas.

### O ColorStrap salva minha preferência de tema?

Sim, sua preferência de tema é salva no localStorage do navegador e será lembrada em visitas futuras.

### O ColorStrap segue a preferência do sistema?

Sim, por padrão o ColorStrap detecta a preferência de tema do seu sistema operacional (claro/escuro) e aplica-o automaticamente.

---

## Questões Técnicas

### O ColorStrap funciona em todos os navegadores?

O ColorStrap é compatível com todos os navegadores modernos, incluindo Chrome, Firefox, Safari e Edge. Navegadores muito antigos podem não suportar todas as funcionalidades.

### Como reportar um bug ou sugerir uma funcionalidade?

Você pode reportar bugs ou sugerir novas funcionalidades abrindo uma issue no [[repositório GitHub do ColorStrap](https://github.com/LuisT-ls/ColorStrap/issues)](https://github.com/LuisT-ls/ColorStrap/issues).

### Posso contribuir com o desenvolvimento?

Sim, o ColorStrap é um projeto open-source e contribuições são bem-vindas. Consulte nosso [[Guia de Contribuição](https://claude.ai/chat/Contributing-Guide.md)](Contributing-Guide.md) para mais informações.

### Como limpar os dados salvos pelo ColorStrap?

Para limpar todas as paletas salvas e preferências, acesse as configurações do seu navegador, encontre as opções de armazenamento ou site para colorstrap.vercel.app e limpe os dados do site.

### Existe uma API para o ColorStrap?

Atualmente, o ColorStrap não oferece uma API pública. No entanto, você pode usar o código-fonte e adaptar as funções para seu próprio projeto, seguindo os termos da licença MIT.

---

## Outras Perguntas

### Como citar o ColorStrap em trabalhos acadêmicos?

```
Teixeira, L. (2025). ColorStrap: Ferramentas avançadas para trabalhar com cores no desenvolvimento web e design. Disponível em: https://colorstrap.vercel.app/
```

### Existe uma versão desktop do ColorStrap?

Atualmente, o ColorStrap é uma aplicação web, mas pode ser instalada como PWA, oferecendo uma experiência semelhante a aplicativos desktop.

### O ColorStrap está disponível em outros idiomas?

Atualmente, o ColorStrap está disponível apenas em português. Planejamos adicionar suporte a outros idiomas no futuro.

---

Se sua pergunta não foi respondida aqui, sinta-se à vontade para [[abrir uma issue](https://github.com/LuisT-ls/ColorStrap/issues)](https://github.com/LuisT-ls/ColorStrap/issues) ou entrar em contato conosco.