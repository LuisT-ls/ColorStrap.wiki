<html><head></head><body><h1>Guia de Configuração do Wiki do ColorStrap</h1>
<p>Este guia explica passo a passo como configurar o wiki do ColorStrap no GitHub.</p>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#vis%C3%A3o-geral">Visão Geral</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#habilitando-o-wiki">Habilitando o Wiki</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrutura-de-p%C3%A1ginas">Estrutura de Páginas</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#formata%C3%A7%C3%A3o-e-estilo">Formatação e Estilo</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#publica%C3%A7%C3%A3o-de-p%C3%A1ginas">Publicação de Páginas</a></li>
<li><a href="https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#manuten%C3%A7%C3%A3o-do-wiki">Manutenção do Wiki</a></li>
</ul>
<hr>
<h2>Visão Geral</h2>
<p>O wiki do GitHub é uma ferramenta embutida nos repositórios que permite criar documentação colaborativa usando a sintaxe Markdown. É ideal para documentar projetos de forma organizada e acessível.</p>
<p><strong>Vantagens do Wiki do GitHub:</strong></p>
<ul>
<li>Integrado com o repositório do projeto</li>
<li>Suporte a formatação Markdown</li>
<li>Histórico de versões</li>
<li>Colaboração fácil</li>
<li>Barra lateral de navegação personalizável</li>
</ul>
<hr>
<h2>Habilitando o Wiki</h2>
<ol>
<li>Acesse o repositório <a href="https://github.com/LuisT-ls/ColorStrap">ColorStrap</a> no GitHub</li>
<li>Clique na aba "Settings" (configurações)</li>
<li>Role até a seção "Features" (recursos)</li>
<li>Marque a caixa "Wikis" para habilitar o recurso</li>
<li>Volte à página principal do repositório e você verá uma nova aba "Wiki"</li>
</ol>
<p><img src="https://via.placeholder.com/800x400?text=Enabling+Wiki+Screenshot" alt="Habilitando o Wiki"></p>
<hr>
<h2>Estrutura de Páginas</h2>
<p>Recomendamos a seguinte estrutura para o wiki do ColorStrap:</p>
<h3>1. Página Inicial (Home)</h3>
<p>Copie o conteúdo do arquivo <code>wiki-home.md</code> para a página inicial do wiki. Esta será a página de entrada e deverá conter:</p>
<ul>
<li>Breve descrição do ColorStrap</li>
<li>Links de navegação rápida</li>
<li>Visão geral dos recursos</li>
</ul>
<h3>2. Páginas Principais</h3>
<p>Configure as seguintes páginas principais:</p>

Nome do Arquivo | Título da Página | Descrição
-- | -- | --
Getting-Started.md | Guia de Início Rápido | Instruções para começar a usar o ColorStrap
Tools-Overview.md | Visão Geral das Ferramentas | Detalhes sobre cada ferramenta disponível
Color-Theory.md | Teoria das Cores | Fundamentos de teoria das cores
Color-API.md | API de Cores | Documentação da API de cores para desenvolvedores
Project-Architecture.md | Arquitetura do Projeto | Detalhes técnicos sobre a estrutura do código
FAQ.md | Perguntas Frequentes | Respostas para perguntas comuns


<h3>3. Barra Lateral (_Sidebar.md)</h3>
<p>Crie um arquivo chamado <code>_Sidebar.md</code> com o seguinte conteúdo:</p>
<pre><code class="language-markdown">### ColorStrap Wiki

**Para Usuários**
* [Home](Home)
* [Guia de Início Rápido](Getting-Started)
* [Visão Geral das Ferramentas](Tools-Overview)
* [Teoria das Cores](Color-Theory)
* [FAQ](FAQ)

**Para Desenvolvedores**
* [API de Cores](Color-API)
* [Arquitetura do Projeto](Project-Architecture)
* [Guia de Contribuição](Contributing-Guide)

**Links Externos**
* [Website](https://colorstrap.vercel.app/)
* [Repositório GitHub](https://github.com/LuisT-ls/ColorStrap)
</code></pre>
<h3>4. Rodapé (_Footer.md)</h3>
<p>Crie um arquivo chamado <code>_Footer.md</code> com o seguinte conteúdo:</p>
<pre><code class="language-markdown">---

ColorStrap © 2025 [Luis Teixeira](https://github.com/LuisT-ls) • [Licença MIT](https://github.com/LuisT-ls/ColorStrap/blob/main/LICENSE)
</code></pre>
<hr>
<h2>Formatação e Estilo</h2>
<h3>Diretrizes de Markdown</h3>
<p>Para manter consistência no wiki, siga estas diretrizes:</p>
<ul>
<li>Use <code>#</code> para títulos principais (H1)</li>
<li>Use <code>##</code> para seções (H2)</li>
<li>Use <code>###</code> para subseções (H3)</li>
<li>Use listas com marcadores (<code>*</code> ou <code>-</code>) para itens não ordenados</li>
<li>Use listas numeradas (<code>1.</code>, <code>2.</code>, etc.) para passos sequenciais</li>
<li>Use blocos de código cercados por três crases (```) para código</li>
<li>Use citações (&gt;) para notas importantes</li>
<li>Use <strong>negrito</strong> para termos importantes</li>
<li>Use <em>itálico</em> para ênfase</li>
</ul>
<h3>Exemplo de Formatação</h3>
<pre><code class="language-markdown"># Título Principal

Parágrafo introdutório explicando o conceito.

## Primeira Seção

Conteúdo detalhado sobre o assunto.

### Subseção

* Item de lista um
* Item de lista dois
* Item de lista três

## Segunda Seção

1. Primeiro passo a seguir
2. Segundo passo a seguir
3. Terceiro passo a seguir

&gt; **Nota:** Informação importante a ser destacada.

```javascript
// Exemplo de código
function exemplo() {
  console.log("Isso é um exemplo");
}
</code></pre>
<pre><code>
### Imagens

Para imagens, recomendamos:

1. Armazenar as imagens na pasta `assets/wiki/` no repositório principal
2. Referenciá-las usando URLs absolutas:

```markdown
![Descrição da Imagem](https://github.com/LuisT-ls/ColorStrap/raw/main/assets/wiki/nome-da-imagem.png)
</code></pre>
<p>Ou usar URLs de serviços de hospedagem de imagens como o Imgur.</p>
<hr>
<h2>Publicação de Páginas</h2>
<h3>Criando uma Nova Página</h3>
<ol>
<li>Acesse a aba "Wiki" do repositório</li>
<li>Clique no botão "New Page" (Nova Página)</li>
<li>Dê um título à página</li>
<li>Cole o conteúdo Markdown preparado</li>
<li>Adicione uma breve descrição da edição no campo "Edit message"</li>
<li>Clique em "Save Page" (Salvar Página)</li>
</ol>
<h3>Editando uma Página Existente</h3>
<ol>
<li>Navegue até a página que deseja editar</li>
<li>Clique no botão "Edit" (Editar) no canto superior direito</li>
<li>Faça suas alterações</li>
<li>Adicione uma descrição da edição</li>
<li>Clique em "Save Page" (Salvar Página)</li>
</ol>
<h3>Linkando entre Páginas</h3>
<p>Para criar links entre as páginas do wiki, use a seguinte sintaxe:</p>
<pre><code class="language-markdown">[Texto do Link](Nome-da-Página)
</code></pre>
<p>Por exemplo:</p>
<pre><code class="language-markdown">Para mais informações, consulte o [Guia de Início Rápido](Getting
</code></pre>
</body></html># Guia de Configuração do Wiki do ColorStrap

Este guia explica passo a passo como configurar o wiki do ColorStrap no GitHub.

## Índice

- [[Visão Geral](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#vis%C3%A3o-geral)](#visão-geral)
- [[Habilitando o Wiki](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#habilitando-o-wiki)](#habilitando-o-wiki)
- [[Estrutura de Páginas](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#estrutura-de-p%C3%A1ginas)](#estrutura-de-páginas)
- [[Formatação e Estilo](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#formata%C3%A7%C3%A3o-e-estilo)](#formatação-e-estilo)
- [[Publicação de Páginas](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#publica%C3%A7%C3%A3o-de-p%C3%A1ginas)](#publicação-de-páginas)
- [[Manutenção do Wiki](https://claude.ai/chat/822cca7a-8139-4250-af70-3deeee307141#manuten%C3%A7%C3%A3o-do-wiki)](#manutenção-do-wiki)

---

## Visão Geral

O wiki do GitHub é uma ferramenta embutida nos repositórios que permite criar documentação colaborativa usando a sintaxe Markdown. É ideal para documentar projetos de forma organizada e acessível.

**Vantagens do Wiki do GitHub:**
- Integrado com o repositório do projeto
- Suporte a formatação Markdown
- Histórico de versões
- Colaboração fácil
- Barra lateral de navegação personalizável

---

## Habilitando o Wiki

1. Acesse o repositório [[ColorStrap](https://github.com/LuisT-ls/ColorStrap)](https://github.com/LuisT-ls/ColorStrap) no GitHub
2. Clique na aba "Settings" (configurações)
3. Role até a seção "Features" (recursos)
4. Marque a caixa "Wikis" para habilitar o recurso
5. Volte à página principal do repositório e você verá uma nova aba "Wiki"

![Habilitando o Wiki](https://via.placeholder.com/800x400?text=Enabling+Wiki+Screenshot)

---

## Estrutura de Páginas

Recomendamos a seguinte estrutura para o wiki do ColorStrap:

### 1. Página Inicial (Home)

Copie o conteúdo do arquivo `wiki-home.md` para a página inicial do wiki. Esta será a página de entrada e deverá conter:

- Breve descrição do ColorStrap
- Links de navegação rápida
- Visão geral dos recursos

### 2. Páginas Principais

Configure as seguintes páginas principais:

| Nome do Arquivo | Título da Página | Descrição |
|-----------------|------------------|-----------|
| Getting-Started.md | Guia de Início Rápido | Instruções para começar a usar o ColorStrap |
| Tools-Overview.md | Visão Geral das Ferramentas | Detalhes sobre cada ferramenta disponível |
| Color-Theory.md | Teoria das Cores | Fundamentos de teoria das cores |
| Color-API.md | API de Cores | Documentação da API de cores para desenvolvedores |
| Project-Architecture.md | Arquitetura do Projeto | Detalhes técnicos sobre a estrutura do código |
| FAQ.md | Perguntas Frequentes | Respostas para perguntas comuns |

### 3. Barra Lateral (\_Sidebar.md)

Crie um arquivo chamado `_Sidebar.md` com o seguinte conteúdo:

```markdown
### ColorStrap Wiki

**Para Usuários**
* [Home](Home)
* [Guia de Início Rápido](Getting-Started)
* [Visão Geral das Ferramentas](Tools-Overview)
* [Teoria das Cores](Color-Theory)
* [FAQ](FAQ)

**Para Desenvolvedores**
* [API de Cores](Color-API)
* [Arquitetura do Projeto](Project-Architecture)
* [Guia de Contribuição](Contributing-Guide)

**Links Externos**
* [Website](https://colorstrap.vercel.app/)
* [Repositório GitHub](https://github.com/LuisT-ls/ColorStrap)
```

### 4. Rodapé (\_Footer.md)

Crie um arquivo chamado `_Footer.md` com o seguinte conteúdo:

```markdown
---

ColorStrap © 2025 [Luis Teixeira](https://github.com/LuisT-ls) • [Licença MIT](https://github.com/LuisT-ls/ColorStrap/blob/main/LICENSE)
```

---

## Formatação e Estilo

### Diretrizes de Markdown

Para manter consistência no wiki, siga estas diretrizes:

- Use `#` para títulos principais (H1)
- Use `##` para seções (H2)
- Use `###` para subseções (H3)
- Use listas com marcadores (`*` ou `-`) para itens não ordenados
- Use listas numeradas (`1.`, `2.`, etc.) para passos sequenciais
- Use blocos de código cercados por três crases (```) para código
- Use citações (>) para notas importantes
- Use **negrito** para termos importantes
- Use *itálico* para ênfase

### Exemplo de Formatação

```markdown
# Título Principal

Parágrafo introdutório explicando o conceito.

## Primeira Seção

Conteúdo detalhado sobre o assunto.

### Subseção

* Item de lista um
* Item de lista dois
* Item de lista três

## Segunda Seção

1. Primeiro passo a seguir
2. Segundo passo a seguir
3. Terceiro passo a seguir

> **Nota:** Informação importante a ser destacada.

```javascript
// Exemplo de código
function exemplo() {
  console.log("Isso é um exemplo");
}
```
```

### Imagens

Para imagens, recomendamos:

1. Armazenar as imagens na pasta `assets/wiki/` no repositório principal
2. Referenciá-las usando URLs absolutas:

```markdown
![Descrição da Imagem](https://github.com/LuisT-ls/ColorStrap/raw/main/assets/wiki/nome-da-imagem.png)
```

Ou usar URLs de serviços de hospedagem de imagens como o Imgur.

---

## Publicação de Páginas

### Criando uma Nova Página

1. Acesse a aba "Wiki" do repositório
2. Clique no botão "New Page" (Nova Página)
3. Dê um título à página
4. Cole o conteúdo Markdown preparado
5. Adicione uma breve descrição da edição no campo "Edit message"
6. Clique em "Save Page" (Salvar Página)

### Editando uma Página Existente

1. Navegue até a página que deseja editar
2. Clique no botão "Edit" (Editar) no canto superior direito
3. Faça suas alterações
4. Adicione uma descrição da edição
5. Clique em "Save Page" (Salvar Página)

### Linkando entre Páginas

Para criar links entre as páginas do wiki, use a seguinte sintaxe:

```markdown
[Texto do Link](Nome-da-Página)
```

Por exemplo:

```markdown
Para mais informações, consulte o [Guia de Início Rápido](Getting-Started).
```

### Organização da Ordem das Páginas

O GitHub Wiki lista as páginas em ordem alfabética por padrão. Para controlar a ordem de exibição:

1. Use prefixos numéricos nos nomes dos arquivos (não visíveis nos links)
   - `01-Getting-Started.md`
   - `02-Tools-Overview.md`
   
2. Ou organize a navegação através do arquivo `_Sidebar.md`, que substituirá a navegação padrão.

---

## Manutenção do Wiki

### Versionamento e Histórico

Cada edição no wiki é registrada com:
- Quem fez a edição
- Quando a edição foi feita
- Mensagem descrevendo a alteração

Para visualizar o histórico de uma página:
1. Navegue até a página
2. Clique em "Page History" no canto superior direito
3. Compare versões clicando em "Compare Revisions"

### Clonando o Wiki Localmente

O wiki do GitHub é um repositório Git separado que você pode clonar localmente:

```bash
git clone https://github.com/LuisT-ls/ColorStrap.wiki.git
```

Isso permite editar as páginas em seu editor favorito e usar o controle de versão Git.

### Atualizações em Massa

Para fazer atualizações em várias páginas:

1. Clone o repositório do wiki localmente
2. Faça as alterações necessárias
3. Commit as mudanças
4. Push para o repositório remoto:

```bash
cd ColorStrap.wiki
git add .
git commit -m "Atualização da documentação sobre X"
git push origin master
```

### Backup do Wiki

Recomendamos fazer backups regulares do conteúdo do wiki:

1. Clone o repositório wiki localmente
2. Inclua este clone em sua rotina de backup
3. Considere também exportar as páginas principais em formato PDF ou HTML para arquivamento

---

## Gerenciamento de Colaboração

### Permissões

Por padrão, qualquer pessoa com acesso de escrita ao repositório pode editar o wiki. Para controlar o acesso:

1. Acesse o repositório e vá para "Settings"
2. Acesse "Manage Access"
3. Ajuste as permissões dos colaboradores conforme necessário

### Diretrizes para Colaboradores

Estabeleça diretrizes claras para contribuidores do wiki:

1. Sempre verificar se a informação está atualizada
2. Manter o estilo e formatação consistentes
3. Incluir descrições claras ao fazer edições
4. Evitar remover conteúdo sem discussão prévia
5. Notificar a equipe sobre mudanças estruturais importantes

---

## Melhorias Avançadas

### Incorporando Iframes e HTML

O GitHub Wiki suporta HTML limitado, permitindo:

```html
<details>
  <summary>Clique para expandir</summary>
  Conteúdo detalhado que aparece quando expandido.
</details>

<div align="center">
  <img src="https://exemplo.com/imagem.png" alt="Imagem centralizada" width="500">
</div>
```

### Tabelas Avançadas

Tabelas mais sofisticadas podem ser criadas com:

```markdown
| Ferramenta | Descrição | Recursos Principais |
|:-----------|:----------|:-------------------|
| **Paletas** | Gerador de paletas de cores | <ul><li>Modos de cor</li><li>Salvar paletas</li></ul> |
| **Conversor** | Conversor de formatos de cores | <ul><li>RGB</li><li>HEX</li><li>HSL</li></ul> |
```

### Redirecionamento de Páginas

Para manter links funcionando após renomear páginas:

1. Crie uma nova página com o novo nome
2. Na página antiga, substitua todo o conteúdo por:

```markdown
#redirect [Novo Nome da Página](Novo-Nome-da-Página)
```

---

## Próximos Passos

Depois de configurar o wiki:

1. **Revisar Todo o Conteúdo**: Verifique se as páginas estão corretas e completas
2. **Solicitar Feedback**: Peça a outros membros da equipe para revisar
3. **Anunciar o Wiki**: Mencione o wiki em:
   - README do projeto
   - Página inicial do site
   - Canais de comunicação da equipe
4. **Monitorar Uso**: Observe quais páginas são mais acessadas
5. **Atualizar Regularmente**: Estabeleça um cronograma para revisões periódicas

---

## Solução de Problemas Comuns

### Imagens Não Aparecem

**Problema**: Imagens não são exibidas no wiki.

**Solução**:
- Verifique se a URL da imagem está correta
- Certifique-se que a imagem existe no local referenciado
- Use URLs absolutas em vez de relativas

### Formatação Incorreta

**Problema**: A formatação Markdown não aparece como esperado.

**Solução**:
- Verifique a sintaxe Markdown
- Certifique-se de que há espaços após os marcadores (#, *, -)
- Verifique se há linhas em branco antes e depois de listas e blocos de código

### Conflitos de Edição

**Problema**: Conflitos ao tentar salvar alterações.

**Solução**:
- Faça um refresh da página antes de editar
- Clone o wiki localmente para trabalhar em alterações maiores
- Coordene edições com outros colaboradores

---

## Recursos Adicionais

- [[Sintaxe Markdown do GitHub](https://docs.github.com/pt/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)](https://docs.github.com/pt/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [[Documentação do GitHub Wiki](https://docs.github.com/pt/communities/documenting-your-project-with-wikis)](https://docs.github.com/pt/communities/documenting-your-project-with-wikis)
- [[Guia de Boas Práticas para Documentação](https://guides.github.com/features/wikis/)](https://guides.github.com/features/wikis/)

---

Esperamos que este guia o ajude a configurar e manter um wiki eficiente e útil para o projeto ColorStrap. Uma boa documentação é fundamental para a adoção e o sucesso do projeto!