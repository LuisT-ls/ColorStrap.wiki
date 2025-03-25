<html><head></head><body><h1>API de Cores - Documentação Técnica</h1>
<p>A API de Cores do ColorStrap fornece funções para manipulação e transformação de cores em JavaScript. Esta documentação é destinada a desenvolvedores que desejam integrar as funcionalidades do ColorStrap em seus próprios projetos.</p>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#instala%C3%A7%C3%A3o">Instalação</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#conceitos-b%C3%A1sicos">Conceitos Básicos</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#convers%C3%A3o-de-cores">Conversão de Cores</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#manipula%C3%A7%C3%A3o-de-cores">Manipulação de Cores</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#gera%C3%A7%C3%A3o-de-paletas">Geração de Paletas</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#verifica%C3%A7%C3%A3o-de-contraste">Verificação de Contraste</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#exemplos-de-uso">Exemplos de Uso</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#refer%C3%AAncia-completa-da-api">Referência Completa da API</a></li>
</ul>
<hr>
<h2>Instalação</h2>
<p>A API de Cores do ColorStrap atualmente está disponível diretamente no site do ColorStrap. Você pode incluí-la em seu projeto via CDN:</p>
<pre><code class="language-html">&lt;script src="https://colorstrap.vercel.app/assets/js/color-api.min.js"&gt;&lt;/script&gt;
</code></pre>
<p>Ou baixar o arquivo <code>color-api.js</code> e incluí-lo em seu projeto:</p>
<pre><code class="language-html">&lt;script src="path/to/color-api.js"&gt;&lt;/script&gt;
</code></pre>
<p>Isto irá criar o objeto global <code>ColorStrap</code> que contém todas as funções da API.</p>
<blockquote>
<p><strong>Nota</strong>: Como alternativa, o ColorStrap utiliza internamente a biblioteca Chroma.js, que você pode usar diretamente em seus projetos para funcionalidades similares: <a href="https://gka.github.io/chroma.js/">Chroma.js</a></p>
</blockquote>
<hr>
<h2>Conceitos Básicos</h2>
<p>A API do ColorStrap trabalha com os seguintes formatos de cores:</p>
<ul>
<li><strong>HEX</strong>: Exemplos: <code>#FF0000</code>, <code>#F00</code></li>
<li><strong>RGB</strong>: Exemplo: <code>rgb(255, 0, 0)</code></li>
<li><strong>HSL</strong>: Exemplo: <code>hsl(0, 100%, 50%)</code></li>
</ul>
<p>A maioria das funções aceita qualquer um desses formatos como entrada e permite especificar o formato desejado para a saída.</p>
<hr>
<h2>Conversão de Cores</h2>
<h3>Conversão entre Formatos</h3>
<pre><code class="language-javascript">// HEX para RGB
const rgb = ColorStrap.hexToRgb('#FF0000');  // retorna "rgb(255, 0, 0)"

// RGB para HEX
const hex = ColorStrap.rgbToHex('rgb(255, 0, 0)');  // retorna "#FF0000"

// HEX para HSL
const hsl = ColorStrap.hexToHsl('#FF0000');  // retorna "hsl(0, 100%, 50%)"

// HSL para HEX
const hex2 = ColorStrap.hslToHex('hsl(0, 100%, 50%)');  // retorna "#FF0000"

// RGB para HSL
const hsl2 = ColorStrap.rgbToHsl('rgb(255, 0, 0)');  // retorna "hsl(0, 100%, 50%)"

// HSL para RGB
const rgb2 = ColorStrap.hslToRgb('hsl(0, 100%, 50%)');  // retorna "rgb(255, 0, 0)"
</code></pre>
<h3>Parseamento de Cores</h3>
<pre><code class="language-javascript">// Detecta e converte qualquer formato para o formato especificado
const color = ColorStrap.parseColor('#FF0000', 'rgb');  // retorna "rgb(255, 0, 0)"

// Valida se uma string é uma cor válida
const isValid = ColorStrap.isValidColor('#XYZ123');  // retorna false
</code></pre>
<hr>
<h2>Manipulação de Cores</h2>
<h3>Ajuste de Cores</h3>
<pre><code class="language-javascript">// Clarear uma cor (aumentar luminosidade)
const lighter = ColorStrap.lighten('#3498db', 0.2);  // retorna "#7cb9e8"

// Escurecer uma cor (diminuir luminosidade)
const darker = ColorStrap.darken('#3498db', 0.2);  // retorna "#2070b0"

// Saturar uma cor (aumentar saturação)
const saturated = ColorStrap.saturate('#3498db', 0.2);  // retorna "#0e9fff"

// Dessaturar uma cor (diminuir saturação)
const desaturated = ColorStrap.desaturate('#3498db', 0.2);  // retorna "#5998c7"
</code></pre>
<h3>Mistura de Cores</h3>
<pre><code class="language-javascript">// Misturar duas cores com proporção específica
const mixed = ColorStrap.mix('#ff0000', '#0000ff', 0.5);  // retorna "#800080" (roxo)

// Misturar com o branco (clarear)
const tint = ColorStrap.tint('#ff0000', 0.5);  // retorna "#ff8080"

// Misturar com o preto (escurecer)
const shade = ColorStrap.shade('#ff0000', 0.5);  // retorna "#800000"
</code></pre>
<h3>Inversão de Cores</h3>
<pre><code class="language-javascript">// Inverter uma cor
const inverted = ColorStrap.invert('#ff0000');  // retorna "#00ffff"
</code></pre>
<hr>
<h2>Geração de Paletas</h2>
<h3>Paletas Harmônicas</h3>
<pre><code class="language-javascript">// Gerar paleta de cores análogas
const analogous = ColorStrap.generateAnalogousPalette('#3498db', 5);
// retorna um array de 5 cores análogas

// Gerar paleta de cores complementares
const complementary = ColorStrap.generateComplementaryPalette('#3498db', 4);
// retorna um array de cores incluindo original, complementar e intermediárias

// Gerar paleta de cores triádicas
const triadic = ColorStrap.generateTriadicPalette('#3498db');
// retorna um array de 3 cores em harmonia triádica

// Gerar paleta de cores tetrádicas
const tetradic = ColorStrap.generateTetradicPalette('#3498db');
// retorna um array de 4 cores em harmonia tetrádica

// Gerar paleta de cores monocromáticas
const monochromatic = ColorStrap.generateMonochromaticPalette('#3498db', 5);
// retorna um array de 5 tons da mesma cor
</code></pre>
<h3>Paletas Aleatórias</h3>
<pre><code class="language-javascript">// Gerar uma paleta de cores aleatórias
const random = ColorStrap.generateRandomPalette(5);
// retorna um array de 5 cores aleatórias

// Gerar uma paleta de cores aleatórias dentro de uma harmonia específica
const randomHarmonic = ColorStrap.generateRandomPalette(5, 'analogous');
// retorna um array de 5 cores aleatórias em harmonia análoga
</code></pre>
<hr>
<h2>Verificação de Contraste</h2>
<pre><code class="language-javascript">// Calcular a taxa de contraste entre duas cores
const ratio = ColorStrap.calculateContrastRatio('#000000', '#ffffff');
// retorna 21 (taxa de contraste máxima)

// Verificar conformidade com WCAG AA para texto normal
const isAACompliant = ColorStrap.isWCAGAACompliant('#000000', '#cccccc');
// retorna true se a taxa de contraste for &gt;= 4.5:1

// Verificar conformidade com WCAG AAA para texto normal
const isAAACompliant = ColorStrap.isWCAGAAACompliant('#000000', '#cccccc');
// retorna true se a taxa de contraste for &gt;= 7:1

// Encontrar cor de texto legível para um fundo específico
const textColor = ColorStrap.getReadableTextColor('#3498db');
// retorna cor de texto legível (preto ou branco)
</code></pre>
<hr>
<h2>Exemplos de Uso</h2>
<h3>Criar um Seletor de Cores com Prévia</h3>
<pre><code class="language-javascript">// HTML
// &lt;input type="color" id="colorPicker"&gt;
// &lt;div id="colorPreview"&gt;&lt;/div&gt;
// &lt;div id="colorInfo"&gt;&lt;/div&gt;

// JavaScript
const colorPicker = document.getElementById('colorPicker');
const colorPreview = document.getElementById('colorPreview');
const colorInfo = document.getElementById('colorInfo');

colorPicker.addEventListener('input', (e) =&gt; {
  const color = e.target.value;
  
  // Atualizar prévia
  colorPreview.style.backgroundColor = color;
  
  // Mostrar informações
  const rgb = ColorStrap.hexToRgb(color);
  const hsl = ColorStrap.hexToHsl(color);
  
  colorInfo.innerHTML = `
    &lt;p&gt;HEX: ${color}&lt;/p&gt;
    &lt;p&gt;RGB: ${rgb}&lt;/p&gt;
    &lt;p&gt;HSL: ${hsl}&lt;/p&gt;
  `;
  
  // Determinar cor de texto legível
  colorPreview.style.color = ColorStrap.getReadableTextColor(color);
  colorPreview.textContent = 'Texto de exemplo';
});
</code></pre>
<h3>Gerar e Exibir uma Paleta de Cores</h3>
<pre><code class="language-javascript">// HTML
// &lt;button id="generateBtn"&gt;Gerar Paleta&lt;/button&gt;
// &lt;div id="paletteContainer"&gt;&lt;/div&gt;

// JavaScript
const generateBtn = document.getElementById('generateBtn');
const paletteContainer = document.getElementById('paletteContainer');

generateBtn.addEventListener('click', () =&gt; {
  // Gerar cor base aleatória
  const baseColor = ColorStrap.getRandomColor();
  
  // Gerar paleta de cores análogas
  const palette = ColorStrap.generateAnalogousPalette(baseColor, 5);
  
  // Limpar container
  paletteContainer.innerHTML = '';
  
  // Adicionar cores à paleta
  palette.forEach(color =&gt; {
    const colorSwatch = document.createElement('div');
    colorSwatch.className = 'color-swatch';
    colorSwatch.style.backgroundColor = color;
    colorSwatch.textContent = color;
    colorSwatch.style.color = ColorStrap.getReadableTextColor(color);
    paletteContainer.appendChild(colorSwatch);
  });
});
</code></pre>
<hr>
<h2>Referência Completa da API</h2>
<h3>Conversão</h3>

Método | Descrição | Parâmetros | Retorno
-- | -- | -- | --
hexToRgb(hex) | Converte HEX para RGB | hex: string | string (formato rgb)
rgbToHex(rgb) | Converte RGB para HEX | rgb: string | string (formato hex)
hexToHsl(hex) | Converte HEX para HSL | hex: string | string (formato hsl)
hslToHex(hsl) | Converte HSL para HEX | hsl: string | string (formato hex)
rgbToHsl(rgb) | Converte RGB para HSL | rgb: string | string (formato hsl)
hslToRgb(hsl) | Converte HSL para RGB | hsl: string | string (formato rgb)
parseColor(color, format) | Converte para formato específico | color: string, format: string | string (no formato especificado)
isValidColor(color) | Verifica se é uma cor válida | color: string | boolean


<hr>
<h2>Suporte e Contribuição</h2>
<p>Para reportar problemas ou contribuir com a API de Cores do ColorStrap, visite nosso <a href="https://github.com/LuisT-ls/ColorStrap">repositório no GitHub</a> e abra uma issue.</p>
<hr>
<h2>Próximas Páginas Sugeridas</h2>
<ul>
<li><a href="https://claude.ai/chat/Project-Architecture.md">Arquitetura do Projeto</a> - Detalhes sobre a implementação da API de Cores</li>
<li><a href="https://claude.ai/chat/Advanced-Examples.md">Exemplos Avançados</a> - Exemplos mais complexos de uso da API</li>
<li><a href="https://claude.ai/chat/Contributing-Guide.md">Guia de Contribuição</a> - Como contribuir com melhorias para a API</li>
</ul></body></html># API de Cores - Documentação Técnica

A API de Cores do ColorStrap fornece funções para manipulação e transformação de cores em JavaScript. Esta documentação é destinada a desenvolvedores que desejam integrar as funcionalidades do ColorStrap em seus próprios projetos.

## Índice

- [[Instalação](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#instala%C3%A7%C3%A3o)](#instalação)
- [[Conceitos Básicos](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#conceitos-b%C3%A1sicos)](#conceitos-básicos)
- [[Conversão de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#convers%C3%A3o-de-cores)](#conversão-de-cores)
- [[Manipulação de Cores](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#manipula%C3%A7%C3%A3o-de-cores)](#manipulação-de-cores)
- [[Geração de Paletas](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#gera%C3%A7%C3%A3o-de-paletas)](#geração-de-paletas)
- [[Verificação de Contraste](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#verifica%C3%A7%C3%A3o-de-contraste)](#verificação-de-contraste)
- [[Exemplos de Uso](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#exemplos-de-uso)](#exemplos-de-uso)
- [[Referência Completa da API](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#refer%C3%AAncia-completa-da-api)](#referência-completa-da-api)

---

## Instalação

A API de Cores do ColorStrap atualmente está disponível diretamente no site do ColorStrap. Você pode incluí-la em seu projeto via CDN:

```html
<script src="https://colorstrap.vercel.app/assets/js/color-api.min.js"></script>
```

Ou baixar o arquivo `color-api.js` e incluí-lo em seu projeto:

```html
<script src="path/to/color-api.js"></script>
```

Isto irá criar o objeto global `ColorStrap` que contém todas as funções da API.

> **Nota**: Como alternativa, o ColorStrap utiliza internamente a biblioteca Chroma.js, que você pode usar diretamente em seus projetos para funcionalidades similares: [[Chroma.js](https://gka.github.io/chroma.js/)](https://gka.github.io/chroma.js/)

---

## Conceitos Básicos

A API do ColorStrap trabalha com os seguintes formatos de cores:

- **HEX**: Exemplos: `#FF0000`, `#F00`
- **RGB**: Exemplo: `rgb(255, 0, 0)`
- **HSL**: Exemplo: `hsl(0, 100%, 50%)`

A maioria das funções aceita qualquer um desses formatos como entrada e permite especificar o formato desejado para a saída.

---

## Conversão de Cores

### Conversão entre Formatos

```javascript
// HEX para RGB
const rgb = ColorStrap.hexToRgb('#FF0000');  // retorna "rgb(255, 0, 0)"

// RGB para HEX
const hex = ColorStrap.rgbToHex('rgb(255, 0, 0)');  // retorna "#FF0000"

// HEX para HSL
const hsl = ColorStrap.hexToHsl('#FF0000');  // retorna "hsl(0, 100%, 50%)"

// HSL para HEX
const hex2 = ColorStrap.hslToHex('hsl(0, 100%, 50%)');  // retorna "#FF0000"

// RGB para HSL
const hsl2 = ColorStrap.rgbToHsl('rgb(255, 0, 0)');  // retorna "hsl(0, 100%, 50%)"

// HSL para RGB
const rgb2 = ColorStrap.hslToRgb('hsl(0, 100%, 50%)');  // retorna "rgb(255, 0, 0)"
```

### Parseamento de Cores

```javascript
// Detecta e converte qualquer formato para o formato especificado
const color = ColorStrap.parseColor('#FF0000', 'rgb');  // retorna "rgb(255, 0, 0)"

// Valida se uma string é uma cor válida
const isValid = ColorStrap.isValidColor('#XYZ123');  // retorna false
```

---

## Manipulação de Cores

### Ajuste de Cores

```javascript
// Clarear uma cor (aumentar luminosidade)
const lighter = ColorStrap.lighten('#3498db', 0.2);  // retorna "#7cb9e8"

// Escurecer uma cor (diminuir luminosidade)
const darker = ColorStrap.darken('#3498db', 0.2);  // retorna "#2070b0"

// Saturar uma cor (aumentar saturação)
const saturated = ColorStrap.saturate('#3498db', 0.2);  // retorna "#0e9fff"

// Dessaturar uma cor (diminuir saturação)
const desaturated = ColorStrap.desaturate('#3498db', 0.2);  // retorna "#5998c7"
```

### Mistura de Cores

```javascript
// Misturar duas cores com proporção específica
const mixed = ColorStrap.mix('#ff0000', '#0000ff', 0.5);  // retorna "#800080" (roxo)

// Misturar com o branco (clarear)
const tint = ColorStrap.tint('#ff0000', 0.5);  // retorna "#ff8080"

// Misturar com o preto (escurecer)
const shade = ColorStrap.shade('#ff0000', 0.5);  // retorna "#800000"
```

### Inversão de Cores

```javascript
// Inverter uma cor
const inverted = ColorStrap.invert('#ff0000');  // retorna "#00ffff"
```

---

## Geração de Paletas

### Paletas Harmônicas

```javascript
// Gerar paleta de cores análogas
const analogous = ColorStrap.generateAnalogousPalette('#3498db', 5);
// retorna um array de 5 cores análogas

// Gerar paleta de cores complementares
const complementary = ColorStrap.generateComplementaryPalette('#3498db', 4);
// retorna um array de cores incluindo original, complementar e intermediárias

// Gerar paleta de cores triádicas
const triadic = ColorStrap.generateTriadicPalette('#3498db');
// retorna um array de 3 cores em harmonia triádica

// Gerar paleta de cores tetrádicas
const tetradic = ColorStrap.generateTetradicPalette('#3498db');
// retorna um array de 4 cores em harmonia tetrádica

// Gerar paleta de cores monocromáticas
const monochromatic = ColorStrap.generateMonochromaticPalette('#3498db', 5);
// retorna um array de 5 tons da mesma cor
```

### Paletas Aleatórias

```javascript
// Gerar uma paleta de cores aleatórias
const random = ColorStrap.generateRandomPalette(5);
// retorna um array de 5 cores aleatórias

// Gerar uma paleta de cores aleatórias dentro de uma harmonia específica
const randomHarmonic = ColorStrap.generateRandomPalette(5, 'analogous');
// retorna um array de 5 cores aleatórias em harmonia análoga
```

---

## Verificação de Contraste

```javascript
// Calcular a taxa de contraste entre duas cores
const ratio = ColorStrap.calculateContrastRatio('#000000', '#ffffff');
// retorna 21 (taxa de contraste máxima)

// Verificar conformidade com WCAG AA para texto normal
const isAACompliant = ColorStrap.isWCAGAACompliant('#000000', '#cccccc');
// retorna true se a taxa de contraste for >= 4.5:1

// Verificar conformidade com WCAG AAA para texto normal
const isAAACompliant = ColorStrap.isWCAGAAACompliant('#000000', '#cccccc');
// retorna true se a taxa de contraste for >= 7:1

// Encontrar cor de texto legível para um fundo específico
const textColor = ColorStrap.getReadableTextColor('#3498db');
// retorna cor de texto legível (preto ou branco)
```

---

## Exemplos de Uso

### Criar um Seletor de Cores com Prévia

```javascript
// HTML
// <input type="color" id="colorPicker">
// <div id="colorPreview"></div>
// <div id="colorInfo"></div>

// JavaScript
const colorPicker = document.getElementById('colorPicker');
const colorPreview = document.getElementById('colorPreview');
const colorInfo = document.getElementById('colorInfo');

colorPicker.addEventListener('input', (e) => {
  const color = e.target.value;
  
  // Atualizar prévia
  colorPreview.style.backgroundColor = color;
  
  // Mostrar informações
  const rgb = ColorStrap.hexToRgb(color);
  const hsl = ColorStrap.hexToHsl(color);
  
  colorInfo.innerHTML = `
    <p>HEX: ${color}</p>
    <p>RGB: ${rgb}</p>
    <p>HSL: ${hsl}</p>
  `;
  
  // Determinar cor de texto legível
  colorPreview.style.color = ColorStrap.getReadableTextColor(color);
  colorPreview.textContent = 'Texto de exemplo';
});
```

### Gerar e Exibir uma Paleta de Cores

```javascript
// HTML
// <button id="generateBtn">Gerar Paleta</button>
// <div id="paletteContainer"></div>

// JavaScript
const generateBtn = document.getElementById('generateBtn');
const paletteContainer = document.getElementById('paletteContainer');

generateBtn.addEventListener('click', () => {
  // Gerar cor base aleatória
  const baseColor = ColorStrap.getRandomColor();
  
  // Gerar paleta de cores análogas
  const palette = ColorStrap.generateAnalogousPalette(baseColor, 5);
  
  // Limpar container
  paletteContainer.innerHTML = '';
  
  // Adicionar cores à paleta
  palette.forEach(color => {
    const colorSwatch = document.createElement('div');
    colorSwatch.className = 'color-swatch';
    colorSwatch.style.backgroundColor = color;
    colorSwatch.textContent = color;
    colorSwatch.style.color = ColorStrap.getReadableTextColor(color);
    paletteContainer.appendChild(colorSwatch);
  });
});
```

---

## Referência Completa da API

### Conversão

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `hexToRgb(hex)` | Converte HEX para RGB | hex: string | string (formato rgb) |
| `rgbToHex(rgb)` | Converte RGB para HEX | rgb: string | string (formato hex) |
| `hexToHsl(hex)` | Converte HEX para HSL | hex: string | string (formato hsl) |
| `hslToHex(hsl)` | Converte HSL para HEX | hsl: string | string (formato hex) |
| `rgbToHsl(rgb)` | Converte RGB para HSL | rgb: string | string (formato hsl) |
| `hslToRgb(hsl)` | Converte HSL para RGB | hsl: string | string (formato rgb) |
| `parseColor(color, format)` | Converte para formato específico | color: string, format: string | string (no formato especificado) |
| `isValidColor(color)` | Verifica se é uma cor válida | color: string | boolean |

### Manipulação

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `lighten(color, amount)` | Clareia uma cor | color: string, amount: number (0-1) | string (formato da entrada) |
| `darken(color, amount)` | Escurece uma cor | color: string, amount: number (0-1) | string (formato da entrada) |
| `saturate(color, amount)` | Aumenta saturação | color: string, amount: number (0-1) | string (formato da entrada) |
| `desaturate(color, amount)` | Diminui saturação | color: string, amount: number (0-1) | string (formato da entrada) |
| `mix(color1, color2, ratio)` | Mistura duas cores | color1: string, color2: string, ratio: number (0-1) | string (formato hex) |
| `tint(color, amount)` | Mistura com branco | color: string, amount: number (0-1) | string (formato da entrada) |
| `shade(color, amount)` | Mistura com preto | color: string, amount: number (0-1) | string (formato da entrada) |
| `invert(color)` | Inverte uma cor | color: string | string (formato da entrada) |
| `getRandomColor()` | Gera cor aleatória | nenhum | string (formato hex) |

### Paletas

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `generateAnalogousPalette(baseColor, count)` | Gera paleta análoga | baseColor: string, count: number | array de strings |
| `generateComplementaryPalette(baseColor, count)` | Gera paleta complementar | baseColor: string, count: number | array de strings |
| `generateTriadicPalette(baseColor)` | Gera paleta triádica | baseColor: string | array de strings |
| `generateTetradicPalette(baseColor)` | Gera paleta tetrádica | baseColor: string | array de strings |
| `generateMonochromaticPalette(baseColor, count)` | Gera paleta monocromática | baseColor: string, count: number | array de strings |
| `generateRandomPalette(count, harmonyType)` | Gera paleta aleatória | count: number, harmonyType?: string | array de strings |

### Contraste e Acessibilidade

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `calculateContrastRatio(color1, color2)` | Calcula contraste | color1: string, color2: string | number |
| `isWCAGAACompliant(textColor, bgColor)` | Verifica WCAG AA | textColor: string, bgColor: string | boolean |
| `isWCAGAAACompliant(textColor, bgColor)` | Verifica WCAG AAA | textColor: string, bgColor: string | boolean |
| `getReadableTextColor(bgColor)` | Encontra texto legível | bgColor: string | string (formato hex) |

---

## Suporte e Contribuição

Para reportar problemas ou contribuir com a API de Cores do ColorStrap, visite nosso [[repositório no GitHub](https://github.com/LuisT-ls/ColorStrap)](https://github.com/LuisT-ls/ColorStrap) e abra uma issue.

---

## Próximas Páginas Sugeridas

- [[Arquitetura do Projeto](https://claude.ai/chat/Project-Architecture.md)](Project-Architecture.md) - Detalhes sobre a implementação da API de Cores
- [[Exemplos Avançados](https://claude.ai/chat/Advanced-Examples.md)](Advanced-Examples.md) - Exemplos mais complexos de uso da API
- [[Guia de Contribuição](https://claude.ai/chat/Contributing-Guide.md)](Contributing-Guide.md) - Como contribuir com melhorias para a API