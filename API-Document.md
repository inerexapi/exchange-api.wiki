<h1>General API Information</h1>

<ul>
	<li>The base endpoint is: <strong>http://interex.stage02.obdemo.com:3007/</strong></li>
	<li>All endpoints return either a JSON object or array.</li>
	<li>Data is returned in <strong>ascending</strong> order. Oldest first, newest last.</li>
	<li>All time and timestamp related fields are in milliseconds.</li>
	<li>HTTP <code>4XX</code> return codes are used for for malformed requests;
	the issue is on the sender's side.</li>
	<li>Any endpoint can return an ERROR; the error payload is as follows:</li>
</ul>
<div class="highlight highlight-source-js"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>status<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-k"></span><span class="pl-c1">error</span>,
  <span class="pl-s"><span class="pl-pds">"</span>description<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>Invalid symbol.<span class="pl-pds">"</span></span>
}</pre></div>
<ul>
<li>Specific error codes and messages defined in another document.</li>
<li>For <code>GET</code> endpoints, parameters must be sent as a <code>query string</code>.</li>
<li>For <code>POST</code>, <code>PUT</code>, and <code>DELETE</code> endpoints, the parameters may be sent as a
<code>query string</code> or in the <code>request body</code> with content type
<code>application/x-www-form-urlencoded</code>. You may mix parameters between both the
<code>query string</code> and <code>request body</code> if you wish to do so.</li>
<li>Parameters may be sent in any order.</li>
<li>If a parameter sent in both the <code>query string</code> and <code>request body</code>, the
<code>query string</code> parameter will be used.</li>
</ul>

<h1>Endpoint security type</h1>
<ul>
<li>Each endpoint has a security type that determines the how you will
interact with it.</li>
<li>API-keys and secret-keys <strong>are case sensitive</strong>.</li>
<li>API-keys can be configured to only access certain types of secure endpoints.
For example, one API-key could be used for TRADE only, while another API-key
can access everything except for TRADE routes.</li>
<li>By default, API-keys can access all secure routes.</li>
</ul>

## Verification
<a href="https://github.com/inerexapi/exchange-api/wiki/Sign-Verification" target="_blank" >Sign Verification</a>

## Inerex API
<a href="https://github.com/inerexapi/exchange-api/wiki/Rest-Api" target="_blank" >REST API</a>