<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📄 Especificação e formato de dados (rascunho v0.1)</h1>
<blockquote>
<p>[!NOTE]
<strong>Rascunho experimental, não validado.</strong> Itens marcados com <strong>(proposta)</strong> ainda não existem no protótipo e dependem de discussão.</p>
<p><strong>EN:</strong> Experimental draft, not validated. Items marked <em>(proposta)</em> are not in the prototype yet.</p>
</blockquote>
<hr>
<h2>🎯 Escopo</h2>
<p>Esta página define o formato da mensagem para a <strong>Parte 1 (dicionário de códigos)</strong>. A <strong>Parte 2 (âncoras de arquivo)</strong> aparece como rascunho no fim.</p>
<p>O <strong>modo semântico</strong> (uma IA escolhendo códigos) <strong>não está definido</strong> e não faz parte desta versão.</p>
<p>As palavras <strong>DEVE</strong>, <strong>NÃO DEVE</strong>, <strong>PODE</strong> e <strong>RECOMENDADO</strong> indicam o quanto cada regra é obrigatória.</p>
<hr>
<h2>🧱 Formato da mensagem</h2>
<p>Toda mensagem tem três partes: <strong>cabeçalho</strong>, uma linha <code>---</code> e o <strong>corpo</strong>.</p>
<h3>Forma A: dicionário já instalado nos dois lados</h3>
<pre><code>[JDA-ZIP:v0.1]
@dict=arq-v1
---
$SYS_1 Analyze the following architecture and suggest optimization steps. $OUT_JSON
</code></pre>
<p>O cabeçalho só <strong>cita</strong> o dicionário pelo nome e pela versão. As definições <strong>não viajam</strong> na mensagem. É a forma que pode economizar.</p>
<h3>Forma B: legenda dentro da mensagem</h3>
<pre><code>[JDA-ZIP:v0.1]
@legend={
  "$SYS_1": "You are a senior software architect specializing in distributed systems.",
  "$OUT_JSON": "Respond strictly in valid JSON format without markdown formatting."
}
---
$SYS_1 Analyze the following architecture and suggest optimization steps. $OUT_JSON
</code></pre>
<p>Aqui as definições viajam junto. Só vale a pena se a <strong>mesma legenda servir para muitas mensagens</strong> (por exemplo, no início da conversa, de preferência em cache) ou se os códigos se repetirem muito.</p>
<blockquote>
<p>[!WARNING]
Numa mensagem curta e única, a Forma B fica <strong>maior</strong> que o texto original, porque leva as definições <strong>e</strong> os códigos.</p>
</blockquote>
<hr>
<h2>🔑 Regras</h2>
<ol>
<li>
<p><strong>Cabeçalho.</strong> A primeira linha DEVE ser <code>[JDA-ZIP:vX.Y]</code>.</p>
</li>
<li>
<p><strong>Compatibilidade.</strong> Se a primeira linha faltar, ou a versão não for suportada, o programa DEVE tratar a mensagem como texto normal, sem alterá-la.</p>
</li>
<li>
<p><strong>Delimitador (proposta).</strong> Uma linha só com <code>---</code> separa o cabeçalho do corpo. Só a <strong>primeira</strong> ocorrência conta. Qualquer <code>---</code> dentro do corpo é texto comum.</p>
</li>
<li>
<p><strong>Cabeçalhos opcionais.</strong> <code>@dict=nome-versão</code> (Forma A) ou <code>@legend={...}</code> (Forma B). Uma mensagem DEVE usar no máximo um dos dois.</p>
</li>
<li>
<p><strong>Formato dos códigos.</strong> Começam com <code>$</code>, seguido de letras maiúsculas, números e sublinhado (<code>A-Z</code>, <code>0-9</code>, <code>_</code>). Exemplo: <code>$SYS_1</code>.</p>
</li>
<li>
<p><strong>Escape (proposta).</strong> Um <code>$</code> que faça parte do texto original DEVE ser escrito <code>$$</code> no corpo. O decodificador DEVE ler o corpo da esquerda para a direita, em uma única passada, trocando <code>$$</code> por <code>$</code> e cada código pela sua frase. Isso evita que um <code>$OUT_JSON</code> digitado pelo usuário seja expandido sem querer.</p>
</li>
<li>
<p><strong>Ordem das trocas (proposta).</strong> O codificador DEVE trocar primeiro as frases <strong>mais longas</strong>, para que uma frase curta não quebre uma longa.</p>
</li>
<li>
<p><strong>Dicionário com nome e versão (proposta).</strong> Todo dicionário DEVE ter nome e versão (por exemplo, <code>arq-v1</code>). É RECOMENDADO incluir um código de verificação curto (hash) para conferir se os dois lados têm o mesmo conteúdo. Se o dicionário mudar, a versão DEVE mudar.</p>
</li>
<li>
<p><strong>Modo sem perdas.</strong> O codificador troca texto exato por códigos, e o decodificador faz o inverso. O resultado é idêntico ao original <strong>somente se</strong>:</p>
<ul>
<li>quem decodifica é um <strong>programa</strong>;</li>
<li>a regra de escape foi seguida;</li>
<li>os dois lados têm a <strong>mesma versão</strong> do dicionário.</li>
</ul>
<p>Se uma <strong>IA</strong> lê os códigos no lugar de um programa, ela os <strong>interpreta</strong>, e a igualdade exata não é garantida.</p>
</li>
<li>
<p><strong>Modo semântico.</strong> Reservado, não definido. Implementações NÃO DEVEM afirmar que o suportam.</p>
</li>
</ol>
<hr>
<h2>⚓ Âncoras de arquivo (rascunho)</h2>
<p>Uma âncora aponta para um conteúdo guardado fora do contexto da IA.</p>

Campo | Exemplo | Obrigatório
-- | -- | --
ID | @A12 | Sim
Assunto | orçamento de 2026 | Sim
Local do arquivo | notas/reuniao-03.md | Sim
Base de referência | planilha_custos.xlsx | Não
Versão ou data | 2026-10-27 | Não


<hr>
<h2>❓ Questões em aberto</h2>
<ul>
<li>Quantos códigos uma IA consegue seguir bem a partir de uma legenda?</li>
<li>Qual o melhor formato do código de verificação (hash) do dicionário?</li>
<li>Como compartilhar dicionários entre quem envia e quem recebe?</li>
<li>Como a IA pede uma âncora de forma segura e simples?</li>
</ul></body></html><!--EndFragment-->
</body>
</html>