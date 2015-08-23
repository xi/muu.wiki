<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Module: muu-template</h1>
<section>
<header>
</header>
<article>
<div class="container-overview">
<div class="description"><p>minimal mustache insipred templating</p>
<h2>Variables</h2><p>Variables are created with a <code>{{name}}</code> tag. These are always escaped.</p>
<h2>Loops</h2><p>Loops render blocks of text a number of times, depending on the value of
the key in the current context.</p>
<p>A loop begins with a pound and ends with a slash. That is, {{#person}}
begins a &quot;person&quot; section while {{/person}} ends it.</p>
<p>If the value is an array, the block is repeated for each item in that array.
In any other case, the block is rendered with the outer scope, but only if
the value is truthy.</p>
<h2>Comments</h2><p>Comments begin with a bang and are ignored.</p>
<h2>Pairs</h2><p>Pairs look like JSON objects. The result is a space separated list of all
keys with truthy values.</p>
<pre class="prettyprint source"><code>muuTemplate('{{foo: var1, bar: var2, baz: var3}}', {
var1: true,
var2: false,
var3: true
});  // 'foo baz'</code></pre></div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>template</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-template.js.html">muu-template.js</a>, <a href="muu-template.js.html#line1">line 1</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</div>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>