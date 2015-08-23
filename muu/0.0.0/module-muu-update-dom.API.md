<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Module: muu-update-dom</h1>
<section>
<header>
</header>
<article>
<div class="container-overview">
<div class="description"><p>Recreate DOM <code>source</code> in <code>target</code> by making only small adjustments.</p>
<p><em>The following section explains details about the current implementation.
These are likely to change in the future.</em></p>
<p>The algorithms is relatively simple. It just iterates through all top level
nodes. If a node has a different <code>nodeType</code> (e.g. text or element) or a
different <code>nodeName</code> (e.g. div or ul) it is replaced completely and the
algorithm proceeds with the node's children recursively.  Otherwise, only
the nodes's attributes are updated.</p>
<p>Note that non-attribute properties (e.g. value) are lost in the first case
and preserved in the second.</p>
<p>If the algorithm encounters an element with the class <code>muu-isolate</code> it does
not recurse into its children. This way, you can protect dynamically
generated content from being overwritten.</p></div>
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
<td class="name"><code>target</code></td>
<td class="type">
<span class="param-type">DOMElement</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>source</code></td>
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
<a href="muu-update-dom.js.html">muu-update-dom.js</a>, <a href="muu-update-dom.js.html#line1">line 1</a>
</li></ul></dd>
</dl>
</div>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>