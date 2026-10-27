<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Arquitetura (visão geral)</h1>
<blockquote>
<p>[!NOTE]
<strong>Rascunho experimental.</strong> Descreve como as peças poderiam se encaixar. Só a troca exata de frases existe no protótipo.</p>
<p><strong>EN:</strong> Experimental draft. Only exact phrase swapping exists in the prototype.</p>
</blockquote>
<hr>
<h2>🧭 Resumo</h2>
<p>O JDA-ZIP tem duas peças: um <strong>dicionário de códigos</strong> e <strong>âncoras de arquivo</strong>. A pergunta que decide se há economia de <strong>tokens</strong> é:</p>
<blockquote>
<p><strong>Onde a expansão acontece?</strong> Antes de a IA ler, ou dentro da própria IA?</p>
</blockquote>
<p>Se a expansão acontece <strong>antes</strong> da IA, a IA lê o texto completo e os tokens cobrados <strong>não diminuem</strong>. A economia fica só na rede.</p>
<hr>
<h2>🔀 Os três cenários</h2>

Cenário | Onde fica o dicionário | Quem expande | Economiza rede? | Economiza tokens? | O que exige
-- | -- | -- | -- | -- | --
A. Transporte | Num programa, nos dois lados | O programa, antes da IA ler | ✅ | ❌ | Controlar os dois programas.
B. Legenda no prompt | No início do prompt, de preferência em cache | A própria IA, lendo a legenda | ✅ | ✅ depois da 1ª vez (a medir) | A IA seguir a legenda sem errar.
C. Modelo treinado | Dentro do modelo | A própria IA | ✅ | ✅ | Um modelo que você controla e treino.


<blockquote>
<p>Hoje o codificador e o decodificador são só <strong>troca de textos iguais</strong>. Não há análise de significado nem nada mais sofisticado do que isso.</p>
</blockquote>
<hr>
<h2>⚠️ Limites e riscos</h2>
<ul>
<li><strong>Tokens não são caracteres.</strong> Trocar cada palavra por 1 ou 2 caracteres quase não reduz tokens, e códigos estranhos podem até gastar mais. Palavras <strong>longas ou raras que se repetem muito</strong> são o melhor alvo.</li>
<li><strong>A IA pode errar</strong> ao interpretar códigos (cenários B e C). O programa decodificador, no cenário A, não erra.</li>
<li><strong>Âncoras podem trazer o trecho errado</strong> ou deixar passar algo importante.</li>
<li><strong>O cache de prompt já cobre parte do problema</strong> das instruções repetidas. É preciso comparar.</li>
<li><strong>Memória:</strong> texto de conversa ocupa pouco espaço. O que pesa em IA local são os pesos do modelo e o KV cache. Âncoras só ajudam se de fato reduzirem os tokens no contexto.</li>
</ul>
<hr>
<h2>🔎 Já existe algo parecido</h2>
<ul>
<li><strong>Cache de prompt</strong>, oferecido por alguns serviços de IA.</li>
<li><strong>zstd e Brotli</strong>, compressão com dicionário compartilhado.</li>
<li><strong>LLMLingua</strong>, que corta partes do texto, com perdas.</li>
<li><strong>SemanticZip</strong> e outros estudos sobre dicionários compartilhados entre IAs.</li>
<li><strong>RAG e memória externa</strong> (como MemGPT), que guardam o histórico fora e trazem só os trechos necessários.</li>
</ul>
<p>O JDA-ZIP não pretende substituir nenhuma delas. A pergunta é se há algum caso em que um dicionário simples e versionado, junto com âncoras, ajuda.</p>
<hr>
<h2>🧪 O que falta medir</h2>
<p>Veja a seção "O que medir" na <a href="https://claude.ai/chat/Specification-&amp;-Data-Format">Especificação</a> e o guia de testes no <a href="https://claude.ai/chat/Developer-&amp;-Implementation-Guide">Guia para desenvolvedores</a>.</p></body></html><!--EndFragment-->
</body>
</html># 🏗️ Arquitetura (visão geral)

> [!NOTE]
> **Rascunho experimental.** Descreve como as peças poderiam se encaixar. Só a troca exata de frases existe no protótipo.
>
> **EN:** Experimental draft. Only exact phrase swapping exists in the prototype.

* * *

## 🧭 Resumo

O JDA-ZIP tem duas peças: um **dicionário de códigos** e **âncoras de arquivo**. A pergunta que decide se há economia de **tokens** é:

> **Onde a expansão acontece?** Antes de a IA ler, ou dentro da própria IA?

Se a expansão acontece **antes** da IA, a IA lê o texto completo e os tokens cobrados **não diminuem**. A economia fica só na rede.

* * *

## 🔀 Os três cenários

| Cenário | Onde fica o dicionário | Quem expande | Economiza rede? | Economiza tokens? | O que exige |
|:--|:--|:--|:-:|:-:|:--|
| **A. Transporte** | Num programa, nos dois lados | O programa, antes da IA ler | ✅ | ❌ | Controlar os dois programas. |
| **B. Legenda no prompt** | No início do prompt, de preferência em cache | A própria IA, lendo a legenda | ✅ | ✅ depois da 1ª vez (a medir) | A IA seguir a legenda sem errar. |
| **C. Modelo treinado** | Dentro do modelo | A própria IA | ✅ | ✅ | Um modelo que você controla e treino. |

- O **cenário A** é o que o protótipo faz hoje.
- Serviços de terceiros (como OpenAI, Anthropic e Google) **não têm** nenhum componente do JDA-ZIP no servidor deles. Com eles, a economia de tokens só é possível no **cenário B**.

* * *

## 🔄 Fluxos

**Cenário A: transporte**

```
Texto → [codificador] → rede → [decodificador] → texto completo → IA
                    (menos bytes)              (a IA lê tudo: mesmos tokens)
```

**Cenário B: legenda no prompt**

```
Legenda (1ª vez, depois em cache) ──┐
Texto → [codificador] → mensagem com códigos ──► IA lê códigos + legenda
```

**Cenário C: modelo treinado**

```
Texto → [codificador] → mensagem com códigos ──► IA treinada (já conhece os códigos)
```

**Âncoras de arquivo**

```
Conteúdo grande → salvo em arquivo → registro (ID, assunto, local, base)
No contexto da IA: só "@A12 orçamento de 2026"
IA pede "@A12" → programa carrega o trecho → entra na conversa → sai depois
```

* * *

## 🧩 Componentes

| Componente | O que faz | Estado |
|:--|:--|:--|
| Leitor de cabeçalho | Confere a versão e trata como texto normal se faltar ou não for suportada. | 🔬 Parcial: o protótipo escreve o cabeçalho, mas não valida a versão. |
| Registro de dicionário | Guarda a lista de código e frase. | ✅ Simples (fixo no código). |
| Codificador | Troca frases por códigos. | ✅ Troca exata. |
| Decodificador | Troca os códigos de volta pelas frases. | ✅ Troca exata. |
| Carregador de âncoras | Busca o trecho no arquivo quando a IA pede. | 🔬 Só conceito. |

> Hoje o codificador e o decodificador são só **troca de textos iguais**. Não há análise de significado nem nada mais sofisticado do que isso.

* * *

## ⚠️ Limites e riscos

- **Tokens não são caracteres.** Trocar cada palavra por 1 ou 2 caracteres quase não reduz tokens, e códigos estranhos podem até gastar mais. Palavras **longas ou raras que se repetem muito** são o melhor alvo.
- **A IA pode errar** ao interpretar códigos (cenários B e C). O programa decodificador, no cenário A, não erra.
- **Âncoras podem trazer o trecho errado** ou deixar passar algo importante.
- **O cache de prompt já cobre parte do problema** das instruções repetidas. É preciso comparar.
- **Memória:** texto de conversa ocupa pouco espaço. O que pesa em IA local são os pesos do modelo e o KV cache. Âncoras só ajudam se de fato reduzirem os tokens no contexto.

* * *

## 🔎 Já existe algo parecido

- **Cache de prompt**, oferecido por alguns serviços de IA.
- **zstd e Brotli**, compressão com dicionário compartilhado.
- **LLMLingua**, que corta partes do texto, com perdas.
- **SemanticZip** e outros estudos sobre dicionários compartilhados entre IAs.
- **RAG e memória externa** (como MemGPT), que guardam o histórico fora e trazem só os trechos necessários.

O JDA-ZIP não pretende substituir nenhuma delas. A pergunta é se há algum caso em que um dicionário simples e versionado, junto com âncoras, ajuda.

* * *

## 🧪 O que falta medir

Veja a seção "O que medir" na [[Especificação](https://claude.ai/chat/Specification-&-Data-Format)](Specification-&-Data-Format) e o guia de testes no [[Guia para desenvolvedores](https://claude.ai/chat/Developer-&-Implementation-Guide)](Developer-&-Implementation-Guide).