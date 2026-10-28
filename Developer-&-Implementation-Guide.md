<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛠️ Guia para desenvolvedores</h1>
<blockquote>
<p>[!NOTE]
<strong>Rascunho experimental.</strong> Serve para quem quiser implementar ou testar a <a href="https://claude.ai/chat/Specification-&amp;-Data-Format">especificação v0.1</a>.</p>
<p><strong>EN:</strong> Experimental draft. For anyone who wants to implement or test spec v0.1.</p>
</blockquote>
<hr>
<h2>✅ Ponto de partida</h2>
<p>O protótipo é o arquivo <code>jda_zip.py</code> (Python, cerca de 49 linhas). Ele tem uma classe <code>JDAZipEngine</code> com <code>compress</code> e <code>decompress</code>, que fazem <strong>troca exata de texto</strong> com um dicionário fixo no código.</p>
<p>Sugestão: evoluir a partir dele antes de criar versões em outras linguagens. Uma implementação só, bem testada, vale mais do que várias incompletas.</p>
<hr>
<h2>🔄 Diferenças entre o protótipo e a especificação v0.1</h2>
<p>Itens a corrigir no protótipo:</p>

Item | Protótipo hoje | Especificação v0.1
-- | -- | --
Versão no cabeçalho | v1.0 | v0.1
Escape de $ | Não existe | $$
Delimitador --- | Usa o último | Só o primeiro conta
Ordem das trocas | Ordem do dicionário | Frases mais longas primeiro
Cabeçalho @dict | Não existe | Opcional
Validação de versão e fallback | Não existe | Obrigatória
Dicionário | Fixo no código | Nome, versão e hash recomendado


<hr>
<h2>📏 Como medir a economia</h2>
<ol>
<li>Escolha um texto longo com instruções que se repetem.</li>
<li>Conte os tokens com o contador do <strong>modelo que você usa</strong> (use <code>measure</code>).</li>
<li>Aplique o JDA-ZIP e conte de novo.</li>
<li>Mande para a IA e compare a qualidade das respostas.</li>
<li>Se puder, repita com o cache de prompt do serviço ligado.</li>
</ol>
<p>Para relatar, abra uma Issue com os dados pedidos no README. <strong>Não afirme economia sem números</strong>, e não publique dados pessoais ou confidenciais.</p>
<hr>
<h2>🤝 Como contribuir</h2>
<ol>
<li>Escolha uma <a href="https://github.com/jdavid465/JDA-ZIP-PROTOCOL/issues">Issue aberta</a>. Se nenhuma servir, abra uma descrevendo o que você quer fazer.</li>
<li>Faça um fork do repositório e crie uma branch (<code>git checkout -b feature/minha-implementacao</code>).</li>
<li>Siga a <a href="https://claude.ai/chat/Specification-&amp;-Data-Format">especificação</a>.</li>
<li>Inclua testes de codificação e decodificação, usando os vetores de teste.</li>
<li>Abra um Pull Request para a branch <code>main</code>.</li>
</ol>
<p>Críticas e testes que mostrem que algo <strong>não</strong> funciona também são contribuições valiosas.</p>
<hr>
<h2>📜 Licença e responsável</h2>
<ul>
<li><strong>Licença:</strong> GPL-3.0. Trabalhos derivados também precisam seguir a GPL-3.0.</li>
<li><strong>Mantido por:</strong> Jonathan D. Andrade (<a href="https://github.com/jdavid465">@jdavid465</a>).</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🛠️ Guia para desenvolvedores

> [!NOTE]
> **Rascunho experimental.** Serve para quem quiser implementar ou testar a [[especificação v0.1](https://claude.ai/chat/Specification-&-Data-Format)](Specification-&-Data-Format).
>
> **EN:** Experimental draft. For anyone who wants to implement or test spec v0.1.

* * *

## ✅ Ponto de partida

O protótipo é o arquivo `jda_zip.py` (Python, cerca de 49 linhas). Ele tem uma classe `JDAZipEngine` com `compress` e `decompress`, que fazem **troca exata de texto** com um dicionário fixo no código.

Sugestão: evoluir a partir dele antes de criar versões em outras linguagens. Uma implementação só, bem testada, vale mais do que várias incompletas.

* * *

## 🔄 Diferenças entre o protótipo e a especificação v0.1

Itens a corrigir no protótipo:

| Item | Protótipo hoje | Especificação v0.1 |
|:--|:--|:--|
| Versão no cabeçalho | `v1.0` | `v0.1` |
| Escape de `$` | Não existe | `$$` |
| Delimitador `---` | Usa o **último** | Só o **primeiro** conta |
| Ordem das trocas | Ordem do dicionário | Frases mais longas primeiro |
| Cabeçalho `@dict` | Não existe | Opcional |
| Validação de versão e fallback | Não existe | Obrigatória |
| Dicionário | Fixo no código | Nome, versão e hash recomendado |

* * *

## 📐 Interface sugerida (pseudocódigo)

```
interface JdaZipOptions {
  version?: string;                     // versão do protocolo, ex.: "0.1"
  dictionaryName?: string;              // nome e versão do dicionário, ex.: "arq-v1"
  dictionary?: Record<string, string>;  // código → frase
  mode?: 'lossless';                    // 'semantic' está reservado e ainda não existe
}

class JdaZip {
  constructor(options?: JdaZipOptions);

  // Troca frases por códigos e monta a mensagem
  compress(input: string): string;

  // Expande a mensagem de volta para o texto completo
  decompress(payload: string): string;

  // Registra um código novo no dicionário
  registerCode(code: string, text: string): void;

  // Mede o efeito em tokens, usando o contador do modelo que você escolher
  measure(
    input: string,
    countTokens: (text: string) => number
  ): { before: number; after: number };
}
```

Mudanças em relação à versão anterior:

- `registerAnchor` virou `registerCode`, porque "âncora" agora significa o ponteiro para arquivo.
- O modo `'semantic'` saiu das opções, até ser definido.
- `measure` é novo e permite que qualquer pessoa confira a economia.

* * *

## 🧪 Testes

Todo implementador DEVE passar nos **vetores de teste**: um arquivo com entradas e saídas esperadas, que serve para qualquer linguagem.

Formato sugerido (um caso por item):

```json
{
  "nome": "escape-do-cifrao",
  "dicionario": { "$OUT_JSON": "Responda somente em JSON válido." },
  "entrada": "Custa $5. O texto $OUT_JSON aqui é literal.",
  "payload_esperado": "[JDA-ZIP:v0.1]\n---\nCusta $$5. O texto $$OUT_JSON aqui é literal.",
  "decodificado_esperado": "Custa $5. O texto $OUT_JSON aqui é literal."
}
```

Casos mínimos:

| # | Caso |
|:-:|:--|
| 1 | Texto sem nenhuma frase do dicionário: volta idêntico. |
| 2 | Uma frase do dicionário. |
| 3 | Várias frases, incluindo repetidas. |
| 4 | Frase curta dentro de uma frase longa (ordem das trocas). |
| 5 | `$` literal e texto igual a um código (escape). |
| 6 | Linha `---` dentro do corpo. |
| 7 | Mensagem sem cabeçalho (deve ser tratada como texto normal). |
| 8 | Versão não suportada (deve ser tratada como texto normal). |
| 9 | Ida e volta: `decompress(compress(x)) == x` para todos os casos acima. |

* * *

## 📏 Como medir a economia

1. Escolha um texto longo com instruções que se repetem.
2. Conte os tokens com o contador do **modelo que você usa** (use `measure`).
3. Aplique o JDA-ZIP e conte de novo.
4. Mande para a IA e compare a qualidade das respostas.
5. Se puder, repita com o cache de prompt do serviço ligado.

Para relatar, abra uma Issue com os dados pedidos no README. **Não afirme economia sem números**, e não publique dados pessoais ou confidenciais.

* * *

## 🤝 Como contribuir

1. Escolha uma [[Issue aberta](https://github.com/jdavid465/JDA-ZIP-PROTOCOL/issues)](https://github.com/jdavid465/JDA-ZIP-PROTOCOL/issues). Se nenhuma servir, abra uma descrevendo o que você quer fazer.
2. Faça um fork do repositório e crie uma branch (`git checkout -b feature/minha-implementacao`).
3. Siga a [[especificação](https://claude.ai/chat/Specification-&-Data-Format)](Specification-&-Data-Format).
4. Inclua testes de codificação e decodificação, usando os vetores de teste.
5. Abra um Pull Request para a branch `main`.

Críticas e testes que mostrem que algo **não** funciona também são contribuições valiosas.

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