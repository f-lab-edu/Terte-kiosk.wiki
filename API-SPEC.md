<h2>Menu</h2>
<h3>GET /menus</h3>
<p>get menus</p>
<p><strong>Request Parameters</strong></p>

Parameter | Type | Required
-- | -- | --
category | string | No


<p><strong>Response</strong></p>
<pre><code class="language-json">[{
	&quot;orderId&quot;: 1
  &quot;menuList&quot;: [
	  {
	    &quot;menuId&quot;: 1,
	    &quot;quantity&quot;: 2,
	    &quot;options&quot;: [
	      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
	    ]
	  },{
	    &quot;menuId&quot;: 12,
	    &quot;quantity&quot;: 1,
	    &quot;options&quot;: [
	      { &quot;name&quot;: &quot;ice&quot;, &quot;choice&quot;: &quot;milk&quot; },
	      { &quot;name&quot;: &quot;addFruit&quot;, &quot;choice&quot;: &quot;Orange&quot; },
	      { &quot;name&quot;: &quot;addFruit&quot;, &quot;choice&quot;: &quot;BlueBerry&quot; },
	    ]
	  }
  ],
  &quot;orderType&quot;:&quot;TO_GO&quot;,
  &quot;status&quot;: &quot;PROGRESS&quot;
  &quot;orderTime&quot;: &quot;2024-12-01 11:11:11&quot;
}]
</code></pre>
<h3>GET /orders/{orderId}</h3>
<p>The table number and phone number will also be selected, which were not shown in the orders endpoint.</p>
<p><strong>Response</strong></p>
<pre><code class="language-json"> {
	 &quot;orderId&quot;: 1
	  &quot;menuList&quot;: [
		  {
		    &quot;menuId&quot;: 1,
		    &quot;quantity&quot;: 2,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  },{
		    &quot;menuId&quot;: 2,
		    &quot;quantity&quot;: 3,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  }
	  ],
	  &quot;orderType&quot;:&quot;TO_GO&quot;,
	  &quot;status&quot;: &quot;COMPLETE&quot;,
	  &quot;orderTime&quot;: &quot;2024-12-01 11:11:11&quot;,
	  &quot;phoneNumber&quot;:&quot;010-8450-1122&quot;,
	  &quot;tableNumber&quot;: 1
	}
</code></pre>
<h3>PATCH /orders/{orderId}</h3>
<p>update order</p>
<p>If there are any omitted or null fields, skip modifying update values.</p>
<p><strong>Request Body</strong></p>
<pre><code class="language-jsx"> {
	 &quot;orderId&quot;: 1
	  &quot;menuList&quot;: [
		  {
		    &quot;menuId&quot;: 1,
		    &quot;quantity&quot;: 2,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  },{
		    &quot;menuId&quot;: 2,
		    &quot;quantity&quot;: 3,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  }
	  ],
	  &quot;orderType&quot;:&quot;TO_GO&quot;,
	  &quot;status&quot;: &quot;COMPLETE&quot;,
	  &quot;phoneNumber&quot;:&quot;010-8450-1122&quot;,
	  &quot;tableNumber&quot;: 1
	}
</code></pre>
<p><strong>Response</strong></p>
<pre><code class="language-json">{
  &quot;orderId&quot;: 1,
  &quot;status&quot;: &quot;success&quot;,
  &quot;message&quot;: &quot;update success&quot;
}
</code></pre>
<h3>POST /orders</h3>
<p>API for creating an order without proceeding with payment</p>
<p><strong>Request Body</strong></p>
<pre><code class="language-json"> {
	  &quot;menuList&quot;: [
		  {
		    &quot;menuId&quot;: 1,
		    &quot;quantity&quot;: 2,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  },{
		    &quot;menuId&quot;: 2,
		    &quot;quantity&quot;: 3,
		    &quot;options&quot;: [
		      { &quot;name&quot;: &quot;Size&quot;, &quot;choice&quot;: &quot;Large&quot; },
		      { &quot;name&quot;: &quot;Sugar Level&quot;, &quot;choice&quot;: &quot;Regular&quot; }
		    ]
		  }
	  ],
	  &quot;orderType&quot;:&quot;FOR_HEAR&quot;,
	  &quot;phoneNumber&quot;: &quot;010-1234-1234&quot;
	  &quot;tableNumber&quot;: 1
	}
</code></pre>
<p><strong>Response</strong></p>
<pre><code class="language-json">{
  &quot;orderId&quot;: 1234,
  &quot;status&quot;: &quot;success&quot;,
  &quot;message&quot;: &quot;success&quot;
}
</code></pre>
<h3>DELETE /orders/{orderId}</h3>
<p>delete Order</p>
<pre><code class="language-json">{
  &quot;orderId&quot;: 1234,
  &quot;status&quot;: &quot;success&quot;,
  &quot;message&quot;: &quot;delete success&quot;
}
</code></pre>
<!-- notionvc: 8851c63c-d5d3-4c38-ac6c-2f2bd37c87fb -->