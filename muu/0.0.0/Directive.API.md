<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Directive</h1>
<section>
<header>
<h2>
Directive
</h2>
</header>
<article>
<div class="container-overview">
<h4 class="name" id="Directive"><span class="type-signature"></span>new Directive<span class="signature">(root, template, registry)</span><span class="type-signature"></span></h4>
<div class="description">
<p>A directive is linked to a DOMElement and manages the DOM tree below
that element (excluding any isolated subtrees, e.g. those managed by
subdirectives).</p>
<p>It provides a set of methods to interact with the managed part of the
DOM. This is separated into three distinct parts:</p>
<ul>
<li>You can push data to the DOM using the <a href="Directive.html#update">Directive#update</a>
method. The DOM will than be updated using the template that was
provided at construction.</li>
<li>You can get data from the DOM using the <a href="Directive.html#getModel">Directive#getModel</a>
method. This is however restricted to form field by design.</li>
<li>You can react to DOM events by specifying an alias for them. In the
template, you might for example add the attribute
<code>data-onclick=&quot;custom&quot;</code> to an element. When there is <code>click</code> event on
that element, a <code>muu-custom</code> event will be triggered on the
directive's root element.</li>
</ul>
<p>Directives are typically not created directly but via <a href="Registry.html#link">Registry#link</a>.</p>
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
<tr>
<td class="name"><code>template</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>registry</code></td>
<td class="type">
<span class="param-type">Muu</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-directive.js.html">muu-directive.js</a>, <a href="muu-directive.js.html#line35">line 35</a>
</li></ul></dd>
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<h4 class="name" id="getModel"><span class="type-signature"></span>getModel<span class="signature">()</span><span class="type-signature"> &rarr; {Object.&lt;string, (string|number|boolean)>}</span></h4>
<div class="description">
<p>Get all model data as a flat object.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-directive.js.html">muu-directive.js</a>, <a href="muu-directive.js.html#line132">line 132</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object.&lt;string, (string|number|boolean)></span>
</dd>
</dl>
<h4 class="name" id="getModel"><span class="type-signature"></span>getModel<span class="signature">(name, _default<span class="signature-attributes">opt</span>)</span><span class="type-signature"> &rarr; {string|number|boolean|*}</span></h4>
<div class="description">
<p>Get the value of a form input by name.</p>
<p>In case of a checkbox, returns <code>boolean</code>.
In case of radioboxes, returns the value of the selected box.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Attributes</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>_default</code></td>
<td class="type">
<span class="param-type">*</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-directive.js.html">muu-directive.js</a>, <a href="muu-directive.js.html#line132">line 132</a>
</li></ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
|
<span class="param-type">number</span>
|
<span class="param-type">boolean</span>
|
<span class="param-type">*</span>
</dd>
</dl>
<h4 class="name" id="setModel"><span class="type-signature"></span>setModel<span class="signature">(name, value)</span><span class="type-signature"></span></h4>
<div class="description">
<p>Set the value of a form input by name.</p>
<p>In case of a checkbox, sets <code>element.checked</code>.
In case of radioboxes, selects the box with matching value.</p>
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
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>value</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">number</span>
|
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-directive.js.html">muu-directive.js</a>, <a href="muu-directive.js.html#line163">line 163</a>
</li></ul></dd>
</dl>
<h4 class="name" id="update"><span class="type-signature"></span>update<span class="signature">(data)</span><span class="type-signature"></span></h4>
<div class="description">
<p>Rerender <code>template</code> with <code>data</code> and push the changes to the DOM.</p>
<p>See <a href="module-muu-update-dom.html">module:muu-update-dom</a> for details. The templating system
can be defined in the <a href="Registry.html">Registry</a>.</p>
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
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">Object.&lt;string, *></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="muu-directive.js.html">muu-directive.js</a>, <a href="muu-directive.js.html#line57">line 57</a>
</li></ul></dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>