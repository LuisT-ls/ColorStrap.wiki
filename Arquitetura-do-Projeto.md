<html><head></head><body><h1>Arquitetura do Projeto</h1>
<p>Esta página detalha a estrutura e organização do código do ColorStrap, fornecendo uma visão geral para desenvolvedores que desejam entender ou contribuir com o projeto.</p>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#vis%C3%A3o-geral">Visão Geral</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrutura-de-diret%C3%B3rios">Estrutura de Diretórios</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#fluxo-de-dados">Fluxo de Dados</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#bibliotecas-principais">Bibliotecas Principais</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#m%C3%B3dulos-do-sistema">Módulos do Sistema</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#padr%C3%B5es-de-c%C3%B3digo">Padrões de Código</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrat%C3%A9gia-de-testes">Estratégia de Testes</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#modelo-de-contribui%C3%A7%C3%A3o">Modelo de Contribuição</a></li>
</ul>
<hr>
<h2>Visão Geral</h2>
<p>ColorStrap é uma aplicação web front-end construída com HTML, CSS e JavaScript vanilla. O projeto adota uma arquitetura modular para facilitar a manutenção e a escalabilidade.</p>
<p><strong>Princípios de Design</strong>:</p>
<ul>
<li><strong>Modularidade</strong>: Código organizado em módulos independentes</li>
<li><strong>Responsividade</strong>: Interface adaptável a diferentes tamanhos de tela</li>
<li><strong>Acessibilidade</strong>: Conformidade com padrões WCAG</li>
<li><strong>Performance</strong>: Operações realizadas localmente no navegador</li>
<li><strong>Escalabilidade</strong>: Facilidade para adicionar novas funcionalidades</li>
</ul>
<p><strong>Arquitetura de Alto Nível</strong>:</p>
<pre><code>+-------------------------+
|      Interface (UI)     |
+-------------------------+
           |
+-------------------------+
|     Módulos JS Core     |
+-------------------------+
           |
+-------------------------+
|   Utilitários e APIs    |
+-------------------------+
           |
+-------------------------+
|   Bibliotecas Externas  |
+-------------------------+
</code></pre>
<hr>
<h2>Estrutura de Diretórios</h2>
<p>O projeto segue uma estrutura de diretórios organizada por função:</p>
<pre><code>.
├── ./assets
│   ├── ./assets/css
│   │   ├── ./assets/css/abstracts      # Variáveis, mixins, etc.
│   │   ├── ./assets/css/base           # Estilos base e reset
│   │   ├── ./assets/css/components     # Componentes reutilizáveis
│   │   ├── ./assets/css/layout         # Estruturas de layout
│   │   ├── ./assets/css/themes         # Temas (claro/escuro)
│   │   └── ./assets/css/tools          # Estilos específicos para ferramentas
│   │
│   ├── ./assets/img                    # Imagens e recursos visuais
│   │
│   └── ./assets/js
│       ├── ./assets/js/modules         # Módulos de funcionalidade
│       ├── ./assets/js/services        # Serviços (ex: localStorage)
│       └── ./assets/js/utils           # Funções utilitárias
│
├── ./index.html                        # Página principal
├── ./pages                             # Páginas adicionais
│   ├── ./pages/privacy-policy.html
│   └── ./pages/terms-of-service.html
│
└── ./README.md                         # Documentação
</code></pre>
<h3>Organização CSS</h3>
<p>O CSS segue a metodologia <strong>SMACSS</strong> (Scalable and Modular Architecture for CSS) combinada com BEM (Block, Element, Modifier) para nomes de classes.</p>
<h4>Categorias CSS:</h4>
<ul>
<li><strong>Abstracts</strong>: Variáveis, funções e mixins</li>
<li><strong>Base</strong>: Estilos globais e resets</li>
<li><strong>Components</strong>: Componentes UI independentes</li>
<li><strong>Layout</strong>: Estruturas de posicionamento maiores</li>
<li><strong>Themes</strong>: Variações de tema (claro/escuro)</li>
<li><strong>Tools</strong>: Estilos específicos para cada ferramenta</li>
</ul>
<h3>Organização JavaScript</h3>
<p>O JavaScript é organizado em módulos funcionais, seguindo princípios de programação modular.</p>
<h4>Categorias JS:</h4>
<ul>
<li><strong>Modules</strong>: Implementações de funcionalidades específicas</li>
<li><strong>Services</strong>: Serviços compartilhados (ex: localStorage)</li>
<li><strong>Utils</strong>: Funções utilitárias compartilhadas</li>
</ul>
<hr>
<h2>Fluxo de Dados</h2>
<p>O ColorStrap utiliza um fluxo de dados unidirecional para a maioria das operações:</p>
<pre><code>+-------------+    +------------+    +-------------+
| Entrada do  |    | Processado |    |  Resultado  |
|  Usuário    | -&gt; | por Módulo | -&gt; |  Exibido    |
+-------------+    +------------+    +-------------+
                         |
                         v
                  +--------------+
                  | Persistência |
                  |  (Opcional)  |
                  +--------------+
</code></pre>
<h3>Exemplos de Fluxo</h3>
<p><strong>Conversor de Cores</strong>:</p>
<ol>
<li>Usuário insere um valor de cor</li>
<li>O módulo <code>color-picker.js</code> valida e normaliza a entrada</li>
<li>O módulo chama funções utilitárias do <code>color-utils.js</code> para conversão</li>
<li>Os resultados convertidos são exibidos na interface</li>
</ol>
<p><strong>Gerador de Paletas</strong>:</p>
<ol>
<li>Usuário seleciona modo de cor e número de cores</li>
<li>O módulo <code>color-palette.js</code> solicita ação</li>
<li>Utilitários em <code>color-utils.js</code> geram cores apropriadas</li>
<li>Paleta é renderizada na interface</li>
<li>Se salva, o serviço <code>local-storage-service.js</code> armazena a paleta</li>
</ol>
<hr>
<h2>Bibliotecas Principais</h2>
<p>O ColorStrap utiliza poucas dependências externas para manter o código leve e de fácil manutenção:</p>

Biblioteca | Versão | Propósito
-- | -- | --
Bootstrap | 5.3.0 | Framework CSS para UI responsiva
Chroma.js | 2.4.2 | Manipulação avançada de cores
Font Awesome | 6.4.0 | Ícones para a interface


<hr>
<h2>Padrões de Código</h2>
<h3>JavaScript</h3>
<p>O código JavaScript segue as seguintes convenções:</p>
<ul>
<li><strong>ES6+</strong>: Utiliza recursos modernos do JavaScript</li>
<li><strong>Módulos</strong>: Cada funcionalidade em seu próprio módulo</li>
<li><strong>Namespaces</strong>: Funções relacionadas agrupadas em objetos</li>
<li><strong>Eventos Delegados</strong>: Uso de delegação de eventos para elementos dinâmicos</li>
</ul>
<h4>Exemplo de Módulo:</h4>
<pre><code class="language-javascript">// color-palette.js
const ColorPalette = (function() {
  // Variáveis privadas
  const palettes = [];
  
  // Funções privadas
  function generateRandomColor() {
    // Implementação...
  }
  
  // API pública
  return {
    generatePalette: function(mode, count) {
      // Implementação...
    },
    
    savePalette: function(palette) {
      // Implementação...
    }
  };
})();

export default ColorPalette;
</code></pre>
<h3>CSS</h3>
<p>O CSS segue a metodologia BEM (Block Element Modifier) para nomenclatura de classes:</p>
<pre><code class="language-css">/* Bloco */
.color-palette {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(60px, 1fr));
  gap: 10px;
}

/* Elemento */
.color-palette__swatch {
  height: 60px;
  border-radius: var(--border-radius);
</code></pre>
</body></html># Arquitetura do Projeto

Esta página detalha a estrutura e organização do código do ColorStrap, fornecendo uma visão geral para desenvolvedores que desejam entender ou contribuir com o projeto.

## Índice

- [[Visão Geral](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#vis%C3%A3o-geral)](#visão-geral)
- [[Estrutura de Diretórios](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrutura-de-diret%C3%B3rios)](#estrutura-de-diretórios)
- [[Fluxo de Dados](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#fluxo-de-dados)](#fluxo-de-dados)
- [[Bibliotecas Principais](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#bibliotecas-principais)](#bibliotecas-principais)
- [[Módulos do Sistema](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#m%C3%B3dulos-do-sistema)](#módulos-do-sistema)
- [[Padrões de Código](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#padr%C3%B5es-de-c%C3%B3digo)](#padrões-de-código)
- [[Estratégia de Testes](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrat%C3%A9gia-de-testes)](#estratégia-de-testes)
- [[Modelo de Contribuição](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#modelo-de-contribui%C3%A7%C3%A3o)](#modelo-de-contribuição)

---

## Visão Geral

ColorStrap é uma aplicação web front-end construída com HTML, CSS e JavaScript vanilla. O projeto adota uma arquitetura modular para facilitar a manutenção e a escalabilidade.

**Princípios de Design**:

- **Modularidade**: Código organizado em módulos independentes
- **Responsividade**: Interface adaptável a diferentes tamanhos de tela
- **Acessibilidade**: Conformidade com padrões WCAG
- **Performance**: Operações realizadas localmente no navegador
- **Escalabilidade**: Facilidade para adicionar novas funcionalidades

**Arquitetura de Alto Nível**:

```
+-------------------------+
|      Interface (UI)     |
+-------------------------+
           |
+-------------------------+
|     Módulos JS Core     |
+-------------------------+
           |
+-------------------------+
|   Utilitários e APIs    |
+-------------------------+
           |
+-------------------------+
|   Bibliotecas Externas  |
+-------------------------+
```

---

## Estrutura de Diretórios

O projeto segue uma estrutura de diretórios organizada por função:

```
.
├── ./assets
│   ├── ./assets/css
│   │   ├── ./assets/css/abstracts      # Variáveis, mixins, etc.
│   │   ├── ./assets/css/base           # Estilos base e reset
│   │   ├── ./assets/css/components     # Componentes reutilizáveis
│   │   ├── ./assets/css/layout         # Estruturas de layout
│   │   ├── ./assets/css/themes         # Temas (claro/escuro)
│   │   └── ./assets/css/tools          # Estilos específicos para ferramentas
│   │
│   ├── ./assets/img                    # Imagens e recursos visuais
│   │
│   └── ./assets/js
│       ├── ./assets/js/modules         # Módulos de funcionalidade
│       ├── ./assets/js/services        # Serviços (ex: localStorage)
│       └── ./assets/js/utils           # Funções utilitárias
│
├── ./index.html                        # Página principal
├── ./pages                             # Páginas adicionais
│   ├── ./pages/privacy-policy.html
│   └── ./pages/terms-of-service.html
│
└── ./README.md                         # Documentação
```

### Organização CSS

O CSS segue a metodologia **SMACSS** (Scalable and Modular Architecture for CSS) combinada com BEM (Block, Element, Modifier) para nomes de classes.

#### Categorias CSS:

- **Abstracts**: Variáveis, funções e mixins
- **Base**: Estilos globais e resets
- **Components**: Componentes UI independentes
- **Layout**: Estruturas de posicionamento maiores
- **Themes**: Variações de tema (claro/escuro)
- **Tools**: Estilos específicos para cada ferramenta

### Organização JavaScript

O JavaScript é organizado em módulos funcionais, seguindo princípios de programação modular.

#### Categorias JS:

- **Modules**: Implementações de funcionalidades específicas
- **Services**: Serviços compartilhados (ex: localStorage)
- **Utils**: Funções utilitárias compartilhadas

---

## Fluxo de Dados

O ColorStrap utiliza um fluxo de dados unidirecional para a maioria das operações:

```
+-------------+    +------------+    +-------------+
| Entrada do  |    | Processado |    |  Resultado  |
|  Usuário    | -> | por Módulo | -> |  Exibido    |
+-------------+    +------------+    +-------------+
                         |
                         v
                  +--------------+
                  | Persistência |
                  |  (Opcional)  |
                  +--------------+
```

### Exemplos de Fluxo

**Conversor de Cores**:
1. Usuário insere um valor de cor
2. O módulo `color-picker.js` valida e normaliza a entrada
3. O módulo chama funções utilitárias do `color-utils.js` para conversão
4. Os resultados convertidos são exibidos na interface

**Gerador de Paletas**:
1. Usuário seleciona modo de cor e número de cores
2. O módulo `color-palette.js` solicita ação
3. Utilitários em `color-utils.js` geram cores apropriadas
4. Paleta é renderizada na interface
5. Se salva, o serviço `local-storage-service.js` armazena a paleta

---

## Bibliotecas Principais

O ColorStrap utiliza poucas dependências externas para manter o código leve e de fácil manutenção:

| Biblioteca | Versão | Propósito |
|------------|--------|-----------|
| Bootstrap | 5.3.0 | Framework CSS para UI responsiva |
| Chroma.js | 2.4.2 | Manipulação avançada de cores |
| Font Awesome | 6.4.0 | Ícones para a interface |

### Razões para Escolha das Bibliotecas

- **Bootstrap**: Fornece componentes UI responsivos e sistema de grid
- **Chroma.js**: Oferece funções avançadas de manipulação de cores sem precisar reimplementá-las
- **Font Awesome**: Fornece ícones consistentes e acessíveis

---

## Módulos do Sistema

### Módulos Core

| Módulo | Arquivo | Descrição |
|--------|---------|-----------|
| **Paleta de Cores** | `color-palette.js` | Gerencia geração e manipulação de paletas |
| **Seletor de Cores** | `color-picker.js` | Manipula interações com seletores de cores |
| **Roda de Cores** | `color-wheel.js` | Implementa a roda de cores interativa |
| **Verificador de Contraste** | `contrast-checker.js` | Calcula e verifica contraste WCAG |
| **Gerador de Gradientes** | `gradient-generator.js` | Cria e renderiza gradientes CSS |
| **Simulador de Daltonismo** | `color-vision-simulator.js` | Simula diferentes tipos de daltonismo |
| **Paletas Salvas** | `saved-palettes.js` | Gerencia armazenamento de paletas |

### Serviços

| Serviço | Arquivo | Descrição |
|---------|---------|-----------|
| **Armazenamento Local** | `local-storage-service.js` | Gerencia interações com localStorage |

### Utilitários

| Utilitário | Arquivo | Descrição |
|------------|---------|-----------|
| **Utilitários de Cores** | `color-utils.js` | Funções de manipulação de cores |
| **Utilitários de Clipboard** | `clipboard-utils.js` | Funções para copiar para clipboard |
| **Utilitários de Tema** | `theme-utils.js` | Gerencia alternância de tema claro/escuro |

---

## Padrões de Código

### JavaScript

O código JavaScript segue as seguintes convenções:

- **ES6+**: Utiliza recursos modernos do JavaScript
- **Módulos**: Cada funcionalidade em seu próprio módulo
- **Namespaces**: Funções relacionadas agrupadas em objetos
- **Eventos Delegados**: Uso de delegação de eventos para elementos dinâmicos

#### Exemplo de Módulo:

```javascript
// color-palette.js
const ColorPalette = (function() {
  // Variáveis privadas
  const palettes = [];
  
  // Funções privadas
  function generateRandomColor() {
    // Implementação...
  }
  
  // API pública
  return {
    generatePalette: function(mode, count) {
      // Implementação...
    },
    
    savePalette: function(palette) {
      // Implementação...
    }
  };
})();

export default ColorPalette;
```

### CSS

O CSS segue a metodologia BEM (Block Element Modifier) para nomenclatura de classes:

```css
/* Bloco */
.color-palette {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(60px, 1fr));
  gap: 10px;
}

/* Elemento */
.color-palette__swatch {
  height: 60px;
  border-radius: var(--border-radius);