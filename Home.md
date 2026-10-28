<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 JDA-ZIP: Wiki</h1>
<blockquote>
<p>[!NOTE]
<strong>Rascunho experimental.</strong> O projeto tem um protótipo pequeno e <strong>nenhum resultado medido ainda</strong>. As páginas desta wiki descrevem uma proposta que ainda precisa de testes e de críticas.</p>
<p><strong>EN:</strong> Experimental draft. One small prototype, no measured results yet.</p>
</blockquote>
<hr>
<h2>💡 O que é</h2>
<p>O JDA-ZIP é uma ideia para <strong>encurtar textos repetidos</strong> que enviamos para IAs. Ele tem duas partes, que podem ser usadas juntas ou separadas:</p>
<ul>
<li><strong>📖 Dicionário de códigos:</strong> frases que se repetem viram códigos curtos (por exemplo, <code>$SYS_1</code>), e quem recebe troca de volta pelo texto completo.</li>
<li><strong>⚓ Âncoras de arquivo:</strong> conteúdos grandes ficam guardados em arquivos, e no contexto da IA fica só uma linha curta com o assunto e o local (por exemplo, <code>@A12</code>).</li>
</ul>
<hr>
<h2>📊 Estado atual</h2>

Item | Estado
-- | --
Troca de frases exatamente iguais por códigos, e volta (jda_zip.py) | ✅ Funciona no protótipo
Dicionário no início do prompt, com cache | 🔬 Ideia, não testada
Modelo treinado para entender os códigos | 🔬 Ideia, não testada
Âncoras de arquivo | 🔬 Conceito, sem código
Modo "semântico" (uma IA escolhendo códigos) | ❌ Não existe
Medição de economia de tokens | ❌ Ainda não feita


<hr>
<h2>🤝 Como ajudar</h2>
<p>Preciso de testes e de críticas. O passo a passo está no <a href="https://github.com/jdavid465/JDA-ZIP-PROTOCOL#readme">README do projeto</a>. Se você acha que a ideia não funciona, abra uma Issue ou uma Discussão e explique o motivo.</p>
<hr>
<h2>📜 Licença e responsável</h2>
<ul>
<li><strong>Licença:</strong> GPL-3.0.</li>
<li><strong>Mantido por:</strong> Jonathan D. Andrade (<a href="https://github.com/jdavid465">@jdavid465</a>).</li>
<li><strong>Contribuições:</strong> Issues, Discussões e Pull Requests são bem-vindos.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🚀 JDA-ZIP: Wiki

> [!NOTE]
> **Rascunho experimental.** O projeto tem um protótipo pequeno e **nenhum resultado medido ainda**. As páginas desta wiki descrevem uma proposta que ainda precisa de testes e de críticas.
>
> **EN:** Experimental draft. One small prototype, no measured results yet.

* * *

## 💡 O que é

O JDA-ZIP é uma ideia para **encurtar textos repetidos** que enviamos para IAs. Ele tem duas partes, que podem ser usadas juntas ou separadas:

- **📖 Dicionário de códigos:** frases que se repetem viram códigos curtos (por exemplo, `$SYS_1`), e quem recebe troca de volta pelo texto completo.
- **⚓ Âncoras de arquivo:** conteúdos grandes ficam guardados em arquivos, e no contexto da IA fica só uma linha curta com o assunto e o local (por exemplo, `@A12`).

* * *

## 📊 Estado atual

| Item | Estado |
|:--|:--|
| Troca de frases exatamente iguais por códigos, e volta (`jda_zip.py`) | ✅ Funciona no protótipo |
| Dicionário no início do prompt, com cache | 🔬 Ideia, não testada |
| Modelo treinado para entender os códigos | 🔬 Ideia, não testada |
| Âncoras de arquivo | 🔬 Conceito, sem código |
| Modo "semântico" (uma IA escolhendo códigos) | ❌ Não existe |
| Medição de economia de tokens | ❌ Ainda não feita |

* * *

## 📚 Páginas da wiki

| Página | O que você encontra |
|:--|:--|
| [[Especificação e formato de dados](Specification-&-Data-Format) | O formato da mensagem e as regras (rascunho v0.1). |
| [[Arquitetura](Architecture) | Como as peças se encaixam e **onde a expansão acontece**, que é o ponto que decide se há economia de tokens. |
| [[Guia para desenvolvedores](Developer-&-Implementation-Guide) | Interface sugerida, testes e como contribuir. |

* * *

## 🔤 Vocabulário rápido

| Termo | Significado |
|:--|:--|
| **Token** | Pedaço de palavra que as IAs contam e cobram. |
| **Código** | Atalho curto que representa uma frase, como `$SYS_1`. |
| **Dicionário** | Lista de códigos e das frases que eles representam. |
| **Legenda** | O dicionário enviado dentro da própria mensagem. |
| **Expansão** | Trocar o código de volta pela frase completa. |
| **Âncora** | Linha curta que aponta para um conteúdo guardado em arquivo (ID, assunto, local e base de referência). |

* * *

## 🤝 Como ajudar

Preciso de testes e de críticas. O passo a passo está no [[README do projeto](https://github.com/jdavid465/JDA-ZIP-PROTOCOL#readme)](https://github.com/jdavid465/JDA-ZIP-PROTOCOL#readme). Se você acha que a ideia não funciona, abra uma Issue ou uma Discussão e explique o motivo.

* * *

## 📜 Autoria, histórico e licenciamento

O **JDA-ZIP-PROTOCOL** é uma proposta concebida, documentada e desenvolvida por **Jonathan D. Andrade**.

O projeto é aberto e permite que qualquer pessoa estude, implemente, adapte, aperfeiçoe e explore comercialmente suas propostas.

A intenção não é reivindicar propriedade exclusiva sobre ideias, conceitos ou métodos, mas preservar o reconhecimento da contribuição original e o registro histórico de sua concepção e publicação.

A utilização ou adaptação da documentação original deve respeitar a atribuição de autoria prevista na licença CC BY 4.0.

### 👤 Autor e idealizador

**Jonathan D. Andrade** — [[@jdavid465](https://github.com/jdavid465)](https://github.com/jdavid465)

### 📄 Licenciamento

- **Código-fonte:** GNU General Public License v3.0 (GPL-3.0).
- **Documentação e materiais autorais:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Uso comercial:** permitido, respeitando os termos das respectivas licenças.

### 🔗 Histórico e referências

[[Repositório oficial do JDA-ZIP-PROTOCOL](https://github.com/jdavid465/JDA-ZIP-PROTOCOL/)](https://github.com/jdavid465/JDA-ZIP-PROTOCOL/)

O conhecimento pode ser compartilhado, aprimorado e transformado. O reconhecimento de sua origem também deve ser preservado.

**Licenças:**
- [[GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)](https://www.gnu.org/licenses/gpl-3.0.html)
- [[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)](https://creativecommons.org/licenses/by/4.0/)