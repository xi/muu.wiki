<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Registry</h1>
<section>
<header>
<h2>
Registry
</h2>
</header>
<article>
<div class="container-overview">
<h4 class="name" id="Registry"><span class="type-signature"></span>new Registry<span class="signature">(config)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>The config object may have following properties:</p>
<ul>
<li><strong>debug</strong> - <code>{boolean}</code> - Enable debug mode. In debug mode,
directive objects are available as properties from the DOM as
<code>element.directive</code>.</li>
<li><strong>renderer</strong> - <code>{Function(string, object)}</code> - The template renderer
to be used. Defaults to <a href="module-muu-template.html">module:muu-template</a>.</li>
</ul></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu.js.html">muu.js</a>, <a href="muu.js.html#line18">line 18</a>
</li></ul></dd>
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<h4 class="name" id="link"><span class="type-signature"></span>link<span class="signature">(element, type)</span><span class="type-signature"> &rarr; {<a href="Directive.html">Directive</a>}</span></h4>
<div class="description">
<p>Create and initialise a <a href="Directive.html">Directive</a> for <code>element</code>.</p>
</div>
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
<td class="name"><code>element</code></td>
<td class="type">
<span class="param-type">DOMElement</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>type</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu.js.html">muu.js</a>, <a href="muu.js.html#line87">line 87</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Directive.html">Directive</a></span>
</dd>
</dl>
<h4 class="name" id="linkAll"><span class="type-signature"></span>linkAll<span class="signature">(root)</span><span class="type-signature"> &rarr; {Array.&lt;<a href="Directive.html">Directive</a>>}</span></h4>
<div class="description">
<p>Link all directives that can be found inside <code>root</code>.</p>
</div>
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
<td class="name"><code>root</code></td>
<td class="type">
<span class="param-type">DOMElement</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu.js.html">muu.js</a>, <a href="muu.js.html#line121">line 121</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;<a href="Directive.html">Directive</a>></span>
</dd>
</dl>
<h4 class="name" id="registerDirective"><span class="type-signature"></span>registerDirective<span class="signature">(type, template, link)</span><span class="type-signature"> &rarr; {<a href="Registry.html">Registry</a>}</span></h4>
<div class="description">
<p>Register a new type of <a href="Directive.html">Directive</a></p>
</div>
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
<td class="name"><code>type</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>template</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>link</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>The link
function is called with an instance of <a href="Directive.html">Directive</a> and a
DOMElement when <a href="Registry.html#link">Registry#link</a> is executed.</p>
<p>  It is the only place where you can access a directive and
therefore the place where you define its behavior.</p>
<p>  This typically means to make an initial call to <a href="Directive.html#update">Directive#update</a> and to add some event listeners. You should also
return an <em>unlink</em> function that clears all external references in
order to avoid memory leaks.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu.js.html">muu.js</a>, <a href="muu.js.html#line43">line 43</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>this</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Registry.html">Registry</a></span>
</dd>
</dl>
<h4 class="name" id="registerModule"><span class="type-signature"></span>registerModule<span class="signature">(module)</span><span class="type-signature"> &rarr; {<a href="Registry.html">Registry</a>}</span></h4>
<div class="description">
<p>Shortcut for wrapping calls to <a href="Registry.html">Registry</a> in a function.</p>
<p>This can be esepcially helpful if that function is defined in a
different module.</p>
<pre class="prettyprint source lang-js"><code>define('foobar', [], function() {
return function(registry) {
registry
.registerDirective('foo', '...', function() {...})
.registerDirective('bar', '...', function() {...});
};
});
require(['foobar'], function(foobar) {
var registry = new Registry();
registry.registerModule(foobar);
});</code></pre>
</div>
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
<td class="name"><code>module</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu.js.html">muu.js</a>, <a href="muu.js.html#line75">line 75</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>this</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Registry.html">Registry</a></span>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>