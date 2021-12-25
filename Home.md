<!DOCTYPE html><html><head>
      <title>nginx</title>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      
      <link rel="stylesheet" href="file:///c:\Users\Jam\.vscode\extensions\shd101wyy.markdown-preview-enhanced-0.6.1\node_modules\@shd101wyy\mume\dependencies\katex\katex.min.css">
      
      
      
      
      
      
      
      
      
      <style>
      /**
 * prism.js Github theme based on GitHub's theme.
 * @author Sam Clarke
 */
code[class*="language-"],
pre[class*="language-"] {
  color: #333;
  background: none;
  font-family: Consolas, "Liberation Mono", Menlo, Courier, monospace;
  text-align: left;
  white-space: pre;
  word-spacing: normal;
  word-break: normal;
  word-wrap: normal;
  line-height: 1.4;

  -moz-tab-size: 8;
  -o-tab-size: 8;
  tab-size: 8;

  -webkit-hyphens: none;
  -moz-hyphens: none;
  -ms-hyphens: none;
  hyphens: none;
}

/* Code blocks */
pre[class*="language-"] {
  padding: .8em;
  overflow: auto;
  /* border: 1px solid #ddd; */
  border-radius: 3px;
  /* background: #fff; */
  background: #f5f5f5;
}

/* Inline code */
:not(pre) > code[class*="language-"] {
  padding: .1em;
  border-radius: .3em;
  white-space: normal;
  background: #f5f5f5;
}

.token.comment,
.token.blockquote {
  color: #969896;
}

.token.cdata {
  color: #183691;
}

.token.doctype,
.token.punctuation,
.token.variable,
.token.macro.property {
  color: #333;
}

.token.operator,
.token.important,
.token.keyword,
.token.rule,
.token.builtin {
  color: #a71d5d;
}

.token.string,
.token.url,
.token.regex,
.token.attr-value {
  color: #183691;
}

.token.property,
.token.number,
.token.boolean,
.token.entity,
.token.atrule,
.token.constant,
.token.symbol,
.token.command,
.token.code {
  color: #0086b3;
}

.token.tag,
.token.selector,
.token.prolog {
  color: #63a35c;
}

.token.function,
.token.namespace,
.token.pseudo-element,
.token.class,
.token.class-name,
.token.pseudo-class,
.token.id,
.token.url-reference .token.variable,
.token.attr-name {
  color: #795da3;
}

.token.entity {
  cursor: help;
}

.token.title,
.token.title .token.punctuation {
  font-weight: bold;
  color: #1d3e81;
}

.token.list {
  color: #ed6a43;
}

.token.inserted {
  background-color: #eaffea;
  color: #55a532;
}

.token.deleted {
  background-color: #ffecec;
  color: #bd2c00;
}

.token.bold {
  font-weight: bold;
}

.token.italic {
  font-style: italic;
}


/* JSON */
.language-json .token.property {
  color: #183691;
}

.language-markup .token.tag .token.punctuation {
  color: #333;
}

/* CSS */
code.language-css,
.language-css .token.function {
  color: #0086b3;
}

/* YAML */
.language-yaml .token.atrule {
  color: #63a35c;
}

code.language-yaml {
  color: #183691;
}

/* Ruby */
.language-ruby .token.function {
  color: #333;
}

/* Markdown */
.language-markdown .token.url {
  color: #795da3;
}

/* Makefile */
.language-makefile .token.symbol {
  color: #795da3;
}

.language-makefile .token.variable {
  color: #183691;
}

.language-makefile .token.builtin {
  color: #0086b3;
}

/* Bash */
.language-bash .token.keyword {
  color: #0086b3;
}

/* highlight */
pre[data-line] {
  position: relative;
  padding: 1em 0 1em 3em;
}
pre[data-line] .line-highlight-wrapper {
  position: absolute;
  top: 0;
  left: 0;
  background-color: transparent;
  display: block;
  width: 100%;
}

pre[data-line] .line-highlight {
  position: absolute;
  left: 0;
  right: 0;
  padding: inherit 0;
  margin-top: 1em;
  background: hsla(24, 20%, 50%,.08);
  background: linear-gradient(to right, hsla(24, 20%, 50%,.1) 70%, hsla(24, 20%, 50%,0));
  pointer-events: none;
  line-height: inherit;
  white-space: pre;
}

pre[data-line] .line-highlight:before, 
pre[data-line] .line-highlight[data-end]:after {
  content: attr(data-start);
  position: absolute;
  top: .4em;
  left: .6em;
  min-width: 1em;
  padding: 0 .5em;
  background-color: hsla(24, 20%, 50%,.4);
  color: hsl(24, 20%, 95%);
  font: bold 65%/1.5 sans-serif;
  text-align: center;
  vertical-align: .3em;
  border-radius: 999px;
  text-shadow: none;
  box-shadow: 0 1px white;
}

pre[data-line] .line-highlight[data-end]:after {
  content: attr(data-end);
  top: auto;
  bottom: .4em;
}html body{font-family:"Helvetica Neue",Helvetica,"Segoe UI",Arial,freesans,sans-serif;font-size:16px;line-height:1.6;color:#333;background-color:#fff;overflow:initial;box-sizing:border-box;word-wrap:break-word}html body>:first-child{margin-top:0}html body h1,html body h2,html body h3,html body h4,html body h5,html body h6{line-height:1.2;margin-top:1em;margin-bottom:16px;color:#000}html body h1{font-size:2.25em;font-weight:300;padding-bottom:.3em}html body h2{font-size:1.75em;font-weight:400;padding-bottom:.3em}html body h3{font-size:1.5em;font-weight:500}html body h4{font-size:1.25em;font-weight:600}html body h5{font-size:1.1em;font-weight:600}html body h6{font-size:1em;font-weight:600}html body h1,html body h2,html body h3,html body h4,html body h5{font-weight:600}html body h5{font-size:1em}html body h6{color:#5c5c5c}html body strong{color:#000}html body del{color:#5c5c5c}html body a:not([href]){color:inherit;text-decoration:none}html body a{color:#08c;text-decoration:none}html body a:hover{color:#00a3f5;text-decoration:none}html body img{max-width:100%}html body>p{margin-top:0;margin-bottom:16px;word-wrap:break-word}html body>ul,html body>ol{margin-bottom:16px}html body ul,html body ol{padding-left:2em}html body ul.no-list,html body ol.no-list{padding:0;list-style-type:none}html body ul ul,html body ul ol,html body ol ol,html body ol ul{margin-top:0;margin-bottom:0}html body li{margin-bottom:0}html body li.task-list-item{list-style:none}html body li>p{margin-top:0;margin-bottom:0}html body .task-list-item-checkbox{margin:0 .2em .25em -1.8em;vertical-align:middle}html body .task-list-item-checkbox:hover{cursor:pointer}html body blockquote{margin:16px 0;font-size:inherit;padding:0 15px;color:#5c5c5c;background-color:#f0f0f0;border-left:4px solid #d6d6d6}html body blockquote>:first-child{margin-top:0}html body blockquote>:last-child{margin-bottom:0}html body hr{height:4px;margin:32px 0;background-color:#d6d6d6;border:0 none}html body table{margin:10px 0 15px 0;border-collapse:collapse;border-spacing:0;display:block;width:100%;overflow:auto;word-break:normal;word-break:keep-all}html body table th{font-weight:bold;color:#000}html body table td,html body table th{border:1px solid #d6d6d6;padding:6px 13px}html body dl{padding:0}html body dl dt{padding:0;margin-top:16px;font-size:1em;font-style:italic;font-weight:bold}html body dl dd{padding:0 16px;margin-bottom:16px}html body code{font-family:Menlo,Monaco,Consolas,'Courier New',monospace;font-size:.85em !important;color:#000;background-color:#f0f0f0;border-radius:3px;padding:.2em 0}html body code::before,html body code::after{letter-spacing:-0.2em;content:"\00a0"}html body pre>code{padding:0;margin:0;font-size:.85em !important;word-break:normal;white-space:pre;background:transparent;border:0}html body .highlight{margin-bottom:16px}html body .highlight pre,html body pre{padding:1em;overflow:auto;font-size:.85em !important;line-height:1.45;border:#d6d6d6;border-radius:3px}html body .highlight pre{margin-bottom:0;word-break:normal}html body pre code,html body pre tt{display:inline;max-width:initial;padding:0;margin:0;overflow:initial;line-height:inherit;word-wrap:normal;background-color:transparent;border:0}html body pre code:before,html body pre tt:before,html body pre code:after,html body pre tt:after{content:normal}html body p,html body blockquote,html body ul,html body ol,html body dl,html body pre{margin-top:0;margin-bottom:16px}html body kbd{color:#000;border:1px solid #d6d6d6;border-bottom:2px solid #c7c7c7;padding:2px 4px;background-color:#f0f0f0;border-radius:3px}@media print{html body{background-color:#fff}html body h1,html body h2,html body h3,html body h4,html body h5,html body h6{color:#000;page-break-after:avoid}html body blockquote{color:#5c5c5c}html body pre{page-break-inside:avoid}html body table{display:table}html body img{display:block;max-width:100%;max-height:100%}html body pre,html body code{word-wrap:break-word;white-space:pre}}.markdown-preview{width:100%;height:100%;box-sizing:border-box}.markdown-preview .pagebreak,.markdown-preview .newpage{page-break-before:always}.markdown-preview pre.line-numbers{position:relative;padding-left:3.8em;counter-reset:linenumber}.markdown-preview pre.line-numbers>code{position:relative}.markdown-preview pre.line-numbers .line-numbers-rows{position:absolute;pointer-events:none;top:1em;font-size:100%;left:0;width:3em;letter-spacing:-1px;border-right:1px solid #999;-webkit-user-select:none;-moz-user-select:none;-ms-user-select:none;user-select:none}.markdown-preview pre.line-numbers .line-numbers-rows>span{pointer-events:none;display:block;counter-increment:linenumber}.markdown-preview pre.line-numbers .line-numbers-rows>span:before{content:counter(linenumber);color:#999;display:block;padding-right:.8em;text-align:right}.markdown-preview .mathjax-exps .MathJax_Display{text-align:center !important}.markdown-preview:not([for="preview"]) .code-chunk .btn-group{display:none}.markdown-preview:not([for="preview"]) .code-chunk .status{display:none}.markdown-preview:not([for="preview"]) .code-chunk .output-div{margin-bottom:16px}.scrollbar-style::-webkit-scrollbar{width:8px}.scrollbar-style::-webkit-scrollbar-track{border-radius:10px;background-color:transparent}.scrollbar-style::-webkit-scrollbar-thumb{border-radius:5px;background-color:rgba(150,150,150,0.66);border:4px solid rgba(150,150,150,0.66);background-clip:content-box}html body[for="html-export"]:not([data-presentation-mode]){position:relative;width:100%;height:100%;top:0;left:0;margin:0;padding:0;overflow:auto}html body[for="html-export"]:not([data-presentation-mode]) .markdown-preview{position:relative;top:0}@media screen and (min-width:914px){html body[for="html-export"]:not([data-presentation-mode]) .markdown-preview{padding:2em calc(50% - 457px + 2em)}}@media screen and (max-width:914px){html body[for="html-export"]:not([data-presentation-mode]) .markdown-preview{padding:2em}}@media screen and (max-width:450px){html body[for="html-export"]:not([data-presentation-mode]) .markdown-preview{font-size:14px !important;padding:1em}}@media print{html body[for="html-export"]:not([data-presentation-mode]) #sidebar-toc-btn{display:none}}html body[for="html-export"]:not([data-presentation-mode]) #sidebar-toc-btn{position:fixed;bottom:8px;left:8px;font-size:28px;cursor:pointer;color:inherit;z-index:99;width:32px;text-align:center;opacity:.4}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] #sidebar-toc-btn{opacity:1}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc{position:fixed;top:0;left:0;width:300px;height:100%;padding:32px 0 48px 0;font-size:14px;box-shadow:0 0 4px rgba(150,150,150,0.33);box-sizing:border-box;overflow:auto;background-color:inherit}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc::-webkit-scrollbar{width:8px}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc::-webkit-scrollbar-track{border-radius:10px;background-color:transparent}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc::-webkit-scrollbar-thumb{border-radius:5px;background-color:rgba(150,150,150,0.66);border:4px solid rgba(150,150,150,0.66);background-clip:content-box}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc a{text-decoration:none}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc ul{padding:0 1.6em;margin-top:.8em}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc li{margin-bottom:.8em}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .md-sidebar-toc ul{list-style-type:none}html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .markdown-preview{left:300px;width:calc(100% -  300px);padding:2em calc(50% - 457px -  150px);margin:0;box-sizing:border-box}@media screen and (max-width:1274px){html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .markdown-preview{padding:2em}}@media screen and (max-width:450px){html body[for="html-export"]:not([data-presentation-mode])[html-show-sidebar-toc] .markdown-preview{width:100%}}html body[for="html-export"]:not([data-presentation-mode]):not([html-show-sidebar-toc]) .markdown-preview{left:50%;transform:translateX(-50%)}html body[for="html-export"]:not([data-presentation-mode]):not([html-show-sidebar-toc]) .md-sidebar-toc{display:none}
/* Please visit the URL below for more information: */
/*   https://shd101wyy.github.io/markdown-preview-enhanced/#/customize-css */

      </style>
    </head>
    <body for="html-export">
      <div class="mume markdown-preview  ">
      <h1 class="mume-header" id="1-%E5%AE%89%E8%A3%85nginx">1&#x3001;&#x5B89;&#x88C5;Nginx</h1>

<h2 class="mume-header" id="1%E5%AE%89%E8%A3%85pcre">1.&#x5B89;&#x88C5;pcre</h2>

<ol>
<li>
<p>wget <a href="http://downloads.sourceforge.net/project/pcre/pcre/8.45/pcre-8.45.tar.gz">http://downloads.sourceforge.net/project/pcre/pcre/8.45/pcre-8.45.tar.gz</a></p>
<p>&#x5C06;pcre&#x6587;&#x4EF6;&#x4E0B;&#x8F7D;&#x81F3;/usr/src&#x76EE;&#x5F55;&#x4E0B;</p>
<p><img src="imgs/image-20211220125606984.png" alt="image-20211220125606984"></p>
<p><img src="imgs/image-20211220125848916.png" alt="image-20211220125848916"></p>
</li>
<li>
<p>&#x89E3;&#x538B;&#x538B;&#x7F29;&#x6587;&#x4EF6;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token function">tar</span> -xvf pcre-8.45.tar.gz
</pre><p><img src="imgs/image-20211220130007092.png" alt="image-20211220130007092"></p>
<p><img src="imgs/image-20211220130032575.png" alt="image-20211220130032575"></p>
</li>
<li>
<p>&#x8FDB;&#x5165;&#x89E3;&#x538B;&#x540E;&#x7684;&#x76EE;&#x5F55; pcre-8.45&#xFF0C;&#x6267;&#x884C;&#x547D;&#x4EE4;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token builtin class-name">cd</span> prce-8.45
./configure
</pre><blockquote>
<p>&#x5982;&#x679C;configure&#x4E4B;&#x540E;&#x62A5;&#x9519;&#xFF1A;error: You need a C++ compiler for C++ support.</p>
<p>&#x9700;&#x8981;&#x5148;&#x5B89;&#x88C5;gcc&#x7F16;&#x8BD1;&#x5668;&#x3002;</p>
<p>yum install -y gcc gcc-c++</p>
</blockquote>
<p><img src="imgs/image-20211220130150881.png" alt="image-20211220130150881"></p>
<p><img src="imgs/image-20211220130209844.png" alt="image-20211220130209844"></p>
</li>
<li>
<p>&#x5B89;&#x88C5;&#x547D;&#x4EE4;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token function">make</span> <span class="token operator">&amp;&amp;</span> <span class="token function">make</span> <span class="token function">install</span>
</pre><p><img src="imgs/image-20211220130516905.png" alt="image-20211220130516905"></p>
<p><img src="imgs/image-20211220130545654.png" alt="image-20211220130545654"></p>
</li>
</ol>
<h2 class="mume-header" id="2%E5%AE%89%E8%A3%85%E5%85%B6%E4%BB%96%E7%9A%84%E4%BE%9D%E8%B5%96">2.&#x5B89;&#x88C5;&#x5176;&#x4ED6;&#x7684;&#x4F9D;&#x8D56;</h2>

<pre data-role="codeBlock" data-info="shell" class="language-shell">yum -y <span class="token function">install</span> <span class="token function">make</span> zlib zlib-devel gcc-c++ libtool openssl openssl-devel
</pre><p><img src="imgs/image-20211220130818416.png" alt="image-20211220130818416"></p>
<h2 class="mume-header" id="3%E5%AE%89%E8%A3%85nginx">3.&#x5B89;&#x88C5;nginx</h2>

<ol>
<li>
<p>&#x4E0B;&#x8F7D;nginx&#x538B;&#x7F29;&#x5305;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token function">wget</span> http://nginx.org/download/nginx-1.21.4.tar.gz
</pre></li>
<li>
<p>&#x89E3;&#x538B;&#x538B;&#x7F29;&#x5305;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token function">tar</span> -xvf nginx-1.21.4.tar.gz 
</pre><p><img src="imgs/image-20211220131527934.png" alt="image-20211220131527934"></p>
</li>
<li>
<p>&#x8FDB;&#x5165;&#x538B;&#x7F29;&#x7684;&#x76EE;&#x5F55;&#xFF0C;&#x5E76;&#x6267;&#x884C;&#x68C0;&#x67E5;&#x3001;&#x5B89;&#x88C5;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token builtin class-name">cd</span> nginx-1.21.4/
./configure
</pre><p><img src="imgs/image-20211220131804829.png" alt="image-20211220131804829"></p>
<p>&#x6267;&#x884C;&#x5B89;&#x88C5;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token function">make</span> <span class="token operator">&amp;&amp;</span> <span class="token function">make</span> <span class="token function">install</span>
</pre><p><img src="imgs/image-20211220131921094.png" alt="image-20211220131921094"></p>
</li>
<li>
<p>&#x68C0;&#x67E5;&#x662F;&#x5426;&#x5B89;&#x88C5;&#x6210;&#x529F;&#x3002;</p>
<p>&#x8FDB;&#x5165;/usr/local&#x76EE;&#x5F55;&#xFF0C;&#x662F;&#x5426;&#x6709;nginx&#x76EE;&#x5F55;&#x3002;</p>
<pre data-role="codeBlock" data-info="shell" class="language-shell"><span class="token builtin class-name">cd</span> /usr/local
</pre><p><img src="imgs/image-20211220132027273.png" alt="image-20211220132027273"></p>
</li>
<li>
<p>&#x8FD0;&#x884C;nginx</p>
<p>&#x5B89;&#x88C5;&#x6210;&#x529F;&#x4E4B;&#x540E;&#xFF0C;&#x5728;/usr/local/nginx&#x4E2D;&#x6709;sbin&#x76EE;&#x5F55;&#x8FDB;&#x5165;&#x540E;&#x542F;&#x52A8;nginx</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/sbin/
<span class="token function">ls</span>
./nginx <span class="token comment"># &#x542F;&#x52A8;&#x547D;&#x4EE4;</span>
<span class="token function">ps</span> -ef <span class="token operator">|</span> <span class="token function">grep</span> nginx <span class="token comment"># &#x67E5;&#x770B;nginx&#x662F;&#x5426;&#x542F;&#x52A8;</span>
</pre><p><img src="imgs/image-20211220152620625.png" alt="image-20211220152620625"></p>
</li>
<li>
<p>&#x67E5;&#x770B;&#x914D;&#x7F6E;&#x6587;&#x4EF6;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/conf
<span class="token function">vim</span> nginx.conf
</pre><p>&#x9ED8;&#x8BA4;&#x4E3A;80&#x7AEF;&#x53E3;&#x3002;&#x5F00;&#x542F;&#x76F4;&#x63A5;&#x53EF;&#x4EE5;&#x901A;&#x8FC7;ip&#x5730;&#x5740;&#x8BBF;&#x95EE;&#x3002;</p>
<p><img src="imgs/image-20211220152855350.png" alt="image-20211220152855350"></p>
<p>&#x8F93;&#x5165;q&#x9000;&#x51FA;vim&#x3002;</p>
</li>
<li>
<p>&#x67E5;&#x770B;linux&#x7684;ip&#x5730;&#x5740;&#x5E76;&#x8BBF;&#x95EE;&#x3002;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token function">ifconfig</span>
</pre><p><img src="imgs/image-20211220153939632.png" alt="image-20211220153939632"></p>
<p>&#x6B63;&#x5E38;&#x8BBF;&#x95EE;</p>
<blockquote>
<p>&#x5982;&#x679C;&#x8BBF;&#x95EE;&#x4E0D;&#x4E86;&#xFF0C;&#x8BF7;&#x5F00;&#x653E;&#x7AEF;&#x53E3;&#x6216;&#x8005;&#x5173;&#x95ED;&#x9632;&#x706B;&#x5899;</p>
</blockquote>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token function">sudo</span> firewall-cmd --add-port<span class="token operator">=</span><span class="token number">80</span>/tcp --permanent <span class="token comment">#&#x5F00;&#x653E;80&#x7AEF;&#x53E3;</span>
<span class="token function">service</span> firewalld stop <span class="token comment"># &#x5173;&#x95ED;&#x9632;&#x706B;&#x5899;</span>
<span class="token comment">#&#x4FEE;&#x6539;&#x5B8C;&#x540E;&#x9700;&#x8981;&#x91CD;&#x542F;&#x9632;&#x706B;&#x5899;</span>
firewall-cmd --reload
</pre><p><img src="imgs/image-20211220153949745.png" alt="image-20211220153949745"></p>
</li>
</ol>
<h1 class="mume-header" id="2-nginx%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4">2&#x3001;Nginx&#x5E38;&#x7528;&#x547D;&#x4EE4;</h1>

<h2 class="mume-header" id="1nginx%E5%91%BD%E4%BB%A4%E5%89%8D%E6%8F%90">1.nginx&#x547D;&#x4EE4;&#x524D;&#x63D0;</h2>

<p>&#x4F7F;&#x7528;nginx&#x64CD;&#x4F5C;&#x547D;&#x4EE4;&#x4E4B;&#x524D;&#x9700;&#x8981;&#x8FDB;&#x5165;/usr/local/nginx/sbin&#x76EE;&#x5F55;</p>
<h2 class="mume-header" id="2%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4">2.&#x5E38;&#x7528;&#x547D;&#x4EE4;</h2>

<h3 class="mume-header" id="1%E6%9F%A5%E7%9C%8B%E7%89%88%E6%9C%AC%E5%8F%B7">1.&#x67E5;&#x770B;&#x7248;&#x672C;&#x53F7;</h3>

<pre data-role="codeBlock" data-info="sh" class="language-bash">./nginx -v
</pre><h3 class="mume-header" id="2%E5%90%AF%E5%8A%A8nginx">2.&#x542F;&#x52A8;nginx</h3>

<pre data-role="codeBlock" data-info="sh" class="language-bash">./nginx
</pre><h3 class="mume-header" id="3%E5%85%B3%E9%97%ADnginx">3.&#x5173;&#x95ED;nginx</h3>

<pre data-role="codeBlock" data-info="sh" class="language-bash">./nginx -s stop
</pre><h3 class="mume-header" id="4%E9%87%8D%E6%96%B0%E5%8A%A0%E8%BD%BDnginx">4.&#x91CD;&#x65B0;&#x52A0;&#x8F7D;nginx</h3>

<pre data-role="codeBlock" data-info="sh" class="language-bash">./nginx -s reload
</pre><h1 class="mume-header" id="3-nginx%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6">3&#x3001;Nginx&#x914D;&#x7F6E;&#x6587;&#x4EF6;</h1>

<h2 class="mume-header" id="1%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E4%BD%8D%E7%BD%AE">1.&#x914D;&#x7F6E;&#x6587;&#x4EF6;&#x4F4D;&#x7F6E;</h2>

<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/conf/nginx.conf
</pre><h2 class="mume-header" id="2%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E7%BB%84%E6%88%90">2.&#x914D;&#x7F6E;&#x6587;&#x4EF6;&#x7EC4;&#x6210;</h2>

<ol>
<li>
<p>&#x7B2C;&#x4E00;&#x90E8;&#x5206;&#xFF1A;&#x5168;&#x5C40;&#x5757;</p>
<p>&#x200B;		&#x4ECE;&#x914D;&#x7F6E;&#x6587;&#x4EF6;&#x5230;events&#x5757;&#x4E4B;&#x95F4;&#x7684;&#x5185;&#x5BB9;&#xFF0C;&#x4E3B;&#x8981;&#x4F1A;&#x8BBE;&#x7F6E;&#x4E00;&#x4E9B;&#x5F71;&#x54CD;nginx&#x670D;&#x52A1;&#x5668;&#x6574;&#x4F53;&#x8FD0;&#x884C;&#x7684;&#x914D;&#x7F6E;&#x6307;&#x4EE4;&#xFF0C;&#x4E3B;&#x8981;&#x5305;&#x62EC;&#x914D;&#x7F6E;&#x8FD0;&#x884C;nginx&#x670D;&#x52A1;&#x5668;&#x7684;&#x7528;&#x6237;&#xFF08;&#x7EC4;&#xFF09;&#x3001;&#x5141;&#x8BB8;&#x751F;&#x6210;&#x7684;worker process&#x6570;&#xFF0C;&#x8FDB;&#x7A0B;PID&#x5B58;&#x653E;&#x8DEF;&#x5F84;&#x3001;&#x65E5;&#x5FD7;&#x5B58;&#x653E;&#x8DEF;&#x5F84;&#x548C;&#x7C7B;&#x578B;&#x4EE5;&#x53CA;&#x914D;&#x7F6E;&#x6587;&#x4EF6;&#x7684;&#x5F15;&#x5165;&#x7B49;&#x3002;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">worker_processes <span class="token number">1</span><span class="token punctuation">;</span>
</pre><p>&#x200B;		&#x8868;&#x793A;Nginx&#x670D;&#x52A1;&#x5668;&#x5E76;&#x53D1;&#x5904;&#x7406;&#x670D;&#x52A1;&#x7684;&#x5173;&#x952E;&#x914D;&#x7F6E;&#xFF0C;worker_processes&#x503C;&#x8D8A;&#x5927;&#xFF0C;&#x53EF;&#x4EE5;&#x652F;&#x6301;&#x7684;&#x5E76;&#x53D1;&#x5904;&#x7406;&#x91CF;&#x4E5F;&#x8D8A;&#x591A;&#xFF0C;&#x4F46;&#x662F;&#x4F1A;&#x53D7;&#x5230;&#x786C;&#x4EF6;&#x3001;&#x8F6F;&#x4EF6;&#x7B49;&#x8BBE;&#x5907;&#x7684;&#x5236;&#x7EA6;&#x3002;</p>
</li>
<li>
<p>&#x7B2C;&#x4E8C;&#x90E8;&#x5206;&#xFF1A;events&#x5757;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">events <span class="token punctuation">{</span>
    worker_connections  <span class="token number">1024</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</pre><p>&#x200B;		events &#x5757;&#x6D89;&#x53CA;&#x7684;&#x6307;&#x4EE4;&#x4E3B;&#x8981;&#x5F71;&#x54CD; Nginx &#x670D;&#x52A1;&#x5668;&#x4E0E;&#x7528;&#x6237;&#x7684;&#x7F51;&#x7EDC;&#x8FDE;&#x63A5;&#xFF0C;&#x5E38;&#x7528;&#x7684;&#x8BBE;&#x7F6E;&#x5305;&#x62EC;&#x662F;&#x5426;&#x5F00;&#x542F;&#x5BF9;&#x591A; work_processes&#x4E0B;&#x7684;&#x7F51;&#x7EDC;&#x8FDE;&#x63A5;&#x8FDB;&#x884C;&#x5E8F;&#x5217;&#x5316;&#xFF0C;&#x662F;&#x5426;&#x5141;&#x8BB8;&#x540C;&#x65F6;&#x63A5;&#x6536;&#x591A;&#x4E2A;&#x7F51;&#x7EDC;&#x8FDE;&#x63A5;&#xFF0C;&#x9009;&#x53D6;&#x54EA;&#x79CD;&#x4E8B;&#x4EF6;&#x9A71;&#x52A8;&#x6A21;&#x578B;&#x6765;&#x5904;&#x7406;&#x8FDE;&#x63A5;&#x8BF7;&#x6C42;&#xFF0C;&#x6BCF;&#x4E2A; word_process &#x53EF;&#x4EE5;&#x540C;&#x65F6;&#x652F;&#x6301;&#x7684;&#x6700;&#x5927;&#x8FDE;&#x63A5;&#x6570;&#x7B49;&#x3002;&#x4E0A;&#x8FF0;&#x4F8B;&#x5B50;&#x5C31;&#x8868;&#x793A;&#x6BCF;&#x4E2A; work_process &#x652F;&#x6301;&#x7684;&#x6700;&#x5927;&#x8FDE;&#x63A5;&#x6570;&#x4E3A; 1024&#x3002;</p>
<p>&#x200B;		&#x8FD9;&#x90E8;&#x5206;&#x7684;&#x914D;&#x7F6E;&#x5BF9;Nginx&#x7684;&#x6027;&#x80FD;&#x5F71;&#x54CD;&#x8F83;&#x5927;&#xFF0C;&#x5728;&#x5B9E;&#x9645;&#x4E2D;&#x5E94;&#x8BE5;&#x7075;&#x6D3B;&#x914D;&#x7F6E;&#x3002;</p>
</li>
<li>
<p>&#x7B2C;&#x4E09;&#x90E8;&#x5206;&#xFF1A;http&#x5757;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">http <span class="token punctuation">{</span>
    include       mime.types<span class="token punctuation">;</span>
    default_type  application/octet-stream<span class="token punctuation">;</span>

    sendfile        on<span class="token punctuation">;</span>
    <span class="token comment">#tcp_nopush     on;</span>

    <span class="token comment">#keepalive_timeout  0;</span>
    keepalive_timeout  <span class="token number">65</span><span class="token punctuation">;</span>

    server <span class="token punctuation">{</span>
        listen       <span class="token number">80</span><span class="token punctuation">;</span>
        server_name  localhost<span class="token punctuation">;</span>

        location / <span class="token punctuation">{</span>
            root   html<span class="token punctuation">;</span>
            index  index.html index.htm<span class="token punctuation">;</span>
        <span class="token punctuation">}</span>

        error_page   <span class="token number">500</span> <span class="token number">502</span> <span class="token number">503</span> <span class="token number">504</span>  /50x.html<span class="token punctuation">;</span>
        location <span class="token operator">=</span> /50x.html <span class="token punctuation">{</span>
            root   html<span class="token punctuation">;</span>
        <span class="token punctuation">}</span>
    <span class="token punctuation">}</span>
<span class="token punctuation">}</span>
</pre><p>&#x200B;		&#x8FD9;&#x7B97;&#x662F;Nginx&#x670D;&#x52A1;&#x5668;&#x914D;&#x7F6E;&#x4E2D;&#x6700;&#x9891;&#x7E41;&#x7684;&#x90E8;&#x5206;&#xFF0C;&#x4EE3;&#x7406;&#x3001;&#x7F13;&#x5B58;&#x548C;&#x65E5;&#x5FD7;&#x5B9A;&#x4E49;&#x7B49;&#x7EDD;&#x5927;&#x591A;&#x6570;&#x529F;&#x80FD;&#x548C;&#x7B2C;&#x4E09;&#x65B9;&#x6A21;&#x5757;&#x7684;&#x914D;&#x7F6E;&#x90FD;&#x5728;&#x8FD9;&#x91CC;&#x3002;</p>
<p>&#x200B;		&#x9700;&#x8981;&#x6CE8;&#x610F;&#x7684;&#x662F;http&#x5757;&#x4E5F;&#x53EF;&#x4EE5;&#x5305;&#x62EC;http&#x5168;&#x5C40;&#x5757;&#x3001;server&#x5757;&#x3002;</p>
<ul>
<li>
<p>http&#x5757;</p>
<p>&#x200B;		http&#x5168;&#x5C40;&#x5757;&#x914D;&#x7F6E;&#x7684;&#x6307;&#x4EE4;&#x5305;&#x62EC;&#x6587;&#x4EF6;&#x5F15;&#x5165;&#x3001;MIME-TYPE&#x5B9A;&#x4E49;&#x3001;&#x65E5;&#x5FD7;&#x81EA;&#x5B9A;&#x4E49;&#x3001;&#x8FDE;&#x63A5;&#x8D85;&#x65F6;&#x65F6;&#x95F4;&#x3001;&#x5355;&#x94FE;&#x63A5;&#x8BF7;&#x6C42;&#x6570;&#x4E0A;&#x9650;&#x7B49;&#x3002;</p>
</li>
<li>
<p>server&#x5757;</p>
<p>&#x200B;		&#x8FD9;&#x5757;&#x548C;&#x865A;&#x62DF;&#x4E3B;&#x673A;&#x6709;&#x5BC6;&#x5207;&#x5173;&#x7CFB;&#xFF0C;&#x865A;&#x62DF;&#x4E3B;&#x673A;&#x4ECE;&#x7528;&#x6237;&#x89D2;&#x5EA6;&#x770B;&#xFF0C;&#x548C;&#x4E00;&#x53F0;&#x72EC;&#x7ACB;&#x7684;&#x786C;&#x4EF6;&#x4E3B;&#x673A;&#x662F;&#x5B8C;&#x5168;&#x4E00;&#x6837;&#x7684;&#xFF0C;&#x8BE5;&#x6280;&#x672F;&#x7684;&#x4EA7;&#x751F;&#x662F;&#x4E3A;&#x4E86;&#x8282;&#x7701;&#x4E92;&#x8054;&#x7F51;&#x670D;&#x52A1;&#x5668;&#x786C;&#x4EF6;&#x6210;&#x672C;&#x3002;</p>
<p>&#x200B;		&#x6BCF;&#x4E2A; http &#x5757;&#x53EF;&#x4EE5;&#x5305;&#x62EC;&#x591A;&#x4E2A;server&#x5757;&#xFF0C;&#x800C;&#x6BCF;&#x4E2A;server&#x5757;&#x5C31;&#x76F8;&#x5F53;&#x4E8E;&#x4E00;&#x4E2A;&#x865A;&#x62DF;&#x4E3B;&#x673A;&#x3002;</p>
<p>&#x200B;		&#x800C;&#x6BCF;&#x4E2A; server &#x5757;&#x4E5F;&#x5206;&#x4E3A;&#x5168;&#x5C40;server&#x5757;&#xFF0C;&#x4EE5;&#x53CA;&#x53EF;&#x4EE5;&#x540C;&#x65F6;&#x5305;&#x542B;&#x591A;&#x4E2A;location&#x5757;&#x3002;</p>
</li>
</ul>
</li>
</ol>
<h1 class="mume-header" id="4-nginx%E9%85%8D%E7%BD%AE%E5%AE%9E%E4%BE%8B-%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%861">4&#x3001;Nginx&#x914D;&#x7F6E;&#x5B9E;&#x4F8B;-&#x53CD;&#x5411;&#x4EE3;&#x7406;1</h1>

<h2 class="mume-header" id="1%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C">1.&#x51C6;&#x5907;&#x5DE5;&#x4F5C;</h2>

<ul>
<li>
<p>&#x8FDB;&#x5165;/usr/src&#x76EE;&#x5F55;&#x4E0B;&#x8F7D;tomcat</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token function">wget</span> http://dlcdn.apache.org/tomcat/tomcat-10/v10.0.14/bin/apache-tomcat-10.0.14.tar.gz
<span class="token comment">#&#x89E3;&#x538B;</span>
<span class="token function">tar</span> -xvf apache-tomcat-10.0.14.tar.gz
</pre><p>&#x8FDB;&#x5165;tomcat&#x76EE;&#x5F55;&#x4E2D;&#x7684;bin&#x76EE;&#x5F55;&#x4E2D;&#xFF0C;&#x542F;&#x52A8;tomcat</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">./startup.sh
</pre></li>
<li>
<p>&#x5F00;&#x653E;&#x7AEF;&#x53E3;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">firewall-cmd --add-port<span class="token operator">=</span><span class="token number">8080</span>/tcp --permanent
<span class="token comment">#&#x91CD;&#x542F;&#x670D;&#x52A1;</span>
firewall-cmd --reload
</pre></li>
<li>
<p>&#x67E5;&#x770B;&#x5DF2;&#x7ECF;&#x5F00;&#x653E;&#x7684;&#x7AEF;&#x53E3;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">firewall-cmd --list-all
</pre></li>
</ul>
<h2 class="mume-header" id="2%E9%85%8D%E7%BD%AEnginx">2.&#x914D;&#x7F6E;nginx</h2>

<ul>
<li>
<p>&#x8FDB;&#x5165;/usr/local/nginx/conf&#x6587;&#x4EF6;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/conf
</pre></li>
<li>
<p>&#x7528;vi/vim&#x7F16;&#x8F91;&#x5668;&#x6253;&#x5F00;nginx.conf</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token function">vi</span> nginx.conf
</pre><p>&#x5728;server&#x7684;location&#x4E2D;&#x914D;&#x7F6E;</p>
<pre data-role="codeBlock" data-info="conf" class="language-conf"><code>proxy_pass http://127.0.0.1:8080;
</code></pre><pre data-role="codeBlock" data-info="conf" class="language-conf"><code>http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  localhost;

        location / {
            root   html;
            proxy_pass http://127.0.0.1:8080;
            index  index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
</code></pre></li>
</ul>
<h1 class="mume-header" id="5-nginx%E9%85%8D%E7%BD%AE%E5%AE%9E%E4%BE%8B-%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%862">5&#x3001;Nginx&#x914D;&#x7F6E;&#x5B9E;&#x4F8B;-&#x53CD;&#x5411;&#x4EE3;&#x7406;2</h1>

<h2 class="mume-header" id="1-%E5%8A%9F%E8%83%BD%E5%AE%9E%E7%8E%B0%E8%A6%81%E6%B1%82">1&#x3001;&#x529F;&#x80FD;&#x5B9E;&#x73B0;&#x8981;&#x6C42;</h2>

<p>&#x8BBF;&#x95EE;http://127.0.0.1:9001/edu/ &#x8F6C;&#x8DF3;&#x5230;127.0.0.1:8080</p>
<p>&#x8BBF;&#x95EE;http://127.0.0.1:9001/vod/ &#x8F6C;&#x8DF3;&#x5230;127.0.0.1:8081</p>
<h2 class="mume-header" id="2-%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C">2&#x3001;&#x51C6;&#x5907;&#x5DE5;&#x4F5C;</h2>

<ol>
<li>
<p>&#x51C6;&#x5907;&#x4E24;&#x4E2A;tomcat&#x670D;&#x52A1;&#x5668;&#xFF0C;&#x4E00;&#x4E2A;8080&#x7AEF;&#x53E3;&#xFF0C;&#x4E00;&#x4E2A;8081&#x7AEF;&#x53E3;&#x3002;</p>
</li>
<li>
<p>&#x62F7;&#x8D1D;&#x4E00;&#x4EFD;tomcat&#xFF0C;&#x5E76;&#x4FEE;&#x6539;&#x8BE5;tomcat&#x7AEF;&#x53E3;</p>
<pre data-role="codeBlock" data-info class="language-"><code>cd /usr/src/

#&#x521B;&#x5EFA;&#x6587;&#x4EF6;&#x5939;tomcat8081
mkdir tomcat8081

#&#x590D;&#x5236;&#x4E00;&#x4EFD;tomcat&#x5230;tomcat8081&#x76EE;&#x5F55;&#x4E0B;
cp apache-tomcat-10.0.14.tar.gz ./tomcat8081
cd /tomcat8081

#&#x89E3;&#x538B;
tar -xvf apache-tomcat-10.0.14.tar.gz

#&#x8FDB;&#x5165;conf&#x6587;&#x4EF6;&#x5939;
cd conf/

#&#x4FEE;&#x6539;server.xml
vi server.xml
</code></pre><p>&#x4FEE;&#x6539;server.xml</p>
<pre data-role="codeBlock" data-info="xml" class="language-xml"><span class="token comment">&lt;!-- 1&#x3001;&#x4FEE;&#x6539;shutdown&#x5C06;8005&#x6539;&#x4E3A;8015 --&gt;</span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>server</span> <span class="token attr-name">port</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>8015<span class="token punctuation">&quot;</span></span> <span class="token attr-name">shutdown</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>SHUTDOWN<span class="token punctuation">&quot;</span></span> <span class="token punctuation">/&gt;</span></span>

<span class="token comment">&lt;!-- 2&#x3001;&#x4FEE;&#x6539;Connector&#x5C06;8080&#x6539;&#x4E3A;8081 --&gt;</span>
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>Connector</span> <span class="token attr-name">port</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>8081<span class="token punctuation">&quot;</span></span> <span class="token attr-name">protocol</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>HTTP/1.1<span class="token punctuation">&quot;</span></span>
               <span class="token attr-name">connectionTimeout</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>20000<span class="token punctuation">&quot;</span></span>
               <span class="token attr-name">redirectPort</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>8443<span class="token punctuation">&quot;</span></span> <span class="token attr-name">URIEncoding</span><span class="token attr-value"><span class="token punctuation attr-equals">=</span><span class="token punctuation">&quot;</span>UTF-8<span class="token punctuation">&quot;</span></span><span class="token punctuation">/&gt;</span></span>
</pre><p>&#x4FDD;&#x5B58;&#x9000;&#x51FA;&#xFF0C;&#x5E76;&#x8FD4;&#x56DE;&#x4E0A;&#x7EA7;&#x76EE;&#x5F55;&#xFF0C;&#x5E76;&#x8FDB;&#x5165;bin&#x76EE;&#x5F55;&#x542F;&#x52A8;tomcat</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> <span class="token punctuation">..</span>
<span class="token builtin class-name">cd</span> bin
./startup.sh
<span class="token comment">#&#x5F00;&#x653E;8081&#x7AEF;&#x53E3;</span>
firewall-cmd --add-port<span class="token operator">=</span><span class="token number">8081</span>/tcp --permanent
<span class="token comment">#&#x91CD;&#x542F;&#x9632;&#x706B;&#x5899;</span>
firewall-cmd --reload
</pre><p>&#x51C6;&#x5907;&#x4E24;&#x4E2A;html&#x6587;&#x4EF6;&#x5206;&#x522B;&#x653E;&#x5165;&#x4E24;&#x4E2A;tomcat&#x7684;webapps&#x6587;&#x4EF6;&#x5939;&#x4E2D;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/src/apache-tomcat-10.0.14/webapps
<span class="token comment">#&#x521B;&#x5EFA;&#x6587;&#x4EF6;&#x5939;</span>
<span class="token function">mkdir</span> edu
<span class="token builtin class-name">cd</span> edu
<span class="token function">vi</span> a.html
</pre><pre data-role="codeBlock" data-info="html" class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>h1</span><span class="token punctuation">&gt;</span></span>8080!!<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>h1</span><span class="token punctuation">&gt;</span></span>
</pre><p>&#x8FDB;&#x5165;tomcat8081</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/src/tomcat8081/apache-tomcat-10.0.14/webapps

<span class="token comment">#&#x521B;&#x5EFA;&#x6587;&#x4EF6;&#x5939;</span>
<span class="token function">mkdir</span> vod
<span class="token builtin class-name">cd</span> vod
<span class="token function">vi</span> a.html
</pre><pre data-role="codeBlock" data-info="html" class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>h1</span><span class="token punctuation">&gt;</span></span>8081!!<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>h1</span><span class="token punctuation">&gt;</span></span>
</pre><p>&#x8BBF;&#x95EE;&#x6D4B;&#x8BD5;</p>
<p>ip&#x5730;&#x5740;:&#x7AEF;&#x53E3;/&#x76EE;&#x5F55;/a.html</p>
<blockquote>
<p><a href="http://192.168.43.239:8080/edu/a.html">192.168.43.239:8080/edu/a.html</a></p>
<p><a href="http://192.168.43.239:8081/vod/a.html">192.168.43.239:8081/vod/a.html</a></p>
</blockquote>
</li>
</ol>
<h2 class="mume-header" id="3-%E9%85%8D%E7%BD%AEnginx">3&#x3001;&#x914D;&#x7F6E;nginx</h2>

<ol>
<li>
<p>&#x8FDB;&#x5165;nginx&#x76EE;&#x5F55;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/conf
<span class="token function">vi</span> nginx.conf
</pre><p>&#x589E;&#x52A0;server&#x914D;&#x7F6E;</p>
<pre data-role="codeBlock" data-info="conf" class="language-conf"><code>server{
	listen 9001;
	server_name localhost;
	
	location ~ /edu/ {
		proxy_pass http://localhost:8080;
	}
	location ~ /vod/ {
		proxy_pass http://localhost:8081;
	}
	
}
</code></pre><p>&#x5F00;&#x653E;&#x7AEF;&#x53E3;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">firewall-cmd --add-port<span class="token operator">=</span><span class="token number">9001</span>/tcp --permanent
<span class="token comment">#&#x91CD;&#x542F;&#x9632;&#x706B;&#x5899;</span>
firewall-cmd --reload
<span class="token comment">#&#x67E5;&#x770B;&#x5DF2;&#x5F00;&#x653E;&#x7AEF;&#x53E3;</span>
firewall-cmd --list-all
</pre><p>&#x6700;&#x7EC8;&#x6D4B;&#x8BD5;</p>
<blockquote>
<p><a href="http://192.168.43.239:9001/edu/a.html">192.168.43.239:9001/edu/a.html</a></p>
<p><a href="http://192.168.43.239:9001/vod/a.html">192.168.43.239:9001/vod/a.html</a></p>
</blockquote>
</li>
</ol>
<h1 class="mume-header" id="6-location%E6%8C%87%E4%BB%A4%E8%AF%B4%E6%98%8E">6&#x3001;location&#x6307;&#x4EE4;&#x8BF4;&#x660E;</h1>

<pre data-role="codeBlock" data-info="conf" class="language-conf"><code>location [ = | ~ | ~* | ^~] uri{

}
</code></pre><ol>
<li>
<p>=&#xFF1A;&#x7528;&#x4E8E;&#x4E0D;&#x542B;&#x6B63;&#x5219;&#x8868;&#x8FBE;&#x5F0F;&#x5F97;&#x5230;uri&#x524D;&#xFF0C;&#x8981;&#x6C42;&#x8BF7;&#x6C42;&#x5B57;&#x7B26;&#x4E32;&#x4E0E;uri&#x4E25;&#x683C;&#x5339;&#x914D;&#xFF0C;&#x5982;&#x679C;&#x5339;&#x914D;&#x6210;&#x529F;&#xFF0C;&#x5C31;&#x505C;&#x6B62;&#x7EE7;&#x7EED;&#x5411;&#x4E0B;&#x641C;&#x7D22;&#x5E76;&#x7ACB;&#x5373;&#x5904;&#x7406;&#x8BE5;&#x8BF7;&#x6C42;&#x3002;</p>
</li>
<li>
<p>~&#xFF1A;&#x7528;&#x4E8E;&#x8868;&#x793A;uri&#x5305;&#x542B;&#x6B63;&#x5219;&#x8868;&#x8FBE;&#x5F0F;&#xFF0C;&#x5E76;&#x4E14;<strong>&#x533A;&#x5206;&#x5927;&#x5C0F;&#x5199;</strong>&#x3002;</p>
</li>
<li>
<p>~*&#xFF1A;&#x7528;&#x4E8E;&#x8868;&#x793A;uri&#x5305;&#x542B;&#x6B63;&#x5219;&#x8868;&#x8FBE;&#x5F0F;&#xFF0C;&#x5E76;&#x4E14;<strong>&#x4E0D;&#x533A;&#x5206;&#x5927;&#x5C0F;&#x5199;</strong>&#x3002;</p>
</li>
<li>
<p>^~&#xFF1A;&#x7528;&#x4E8E;&#x4E0D;&#x542B;&#x6B63;&#x5219;&#x8868;&#x8FBE;&#x5F0F;&#x7684;uri&#x524D;&#xFF0C;&#x8981;&#x6C42;Nginx&#x670D;&#x52A1;&#x5668;&#x627E;&#x5230;&#x8868;&#x793A;uri&#x548C;&#x8BF7;&#x6C42;&#x5B57;&#x7B26;&#x5339;&#x914D;&#x5EA6;&#x6700;&#x9AD8;&#x7684;location&#x540E;&#xFF0C;&#x7ACB;&#x5373;&#x4F7F;&#x7528;&#x6B64;location&#x5904;&#x7406;&#x8BF7;&#x6C42;&#xFF0C;&#x800C;&#x4E0D;&#x518D;&#x4F7F;&#x7528;location&#x5757;&#x4E2D;&#x7684;&#x6B63;&#x5219;uri&#x548C;&#x8BF7;&#x6C42;&#x5B57;&#x7B26;&#x4E32;&#x505A;&#x5339;&#x914D;&#x3002;</p>
<p>&#x6CE8;&#x610F;&#xFF1A;&#x5982;&#x679C;uri&#x5305;&#x542B;&#x6B63;&#x5219;&#x8868;&#x8FBE;&#x5F0F;&#xFF0C;&#x5219;&#x5FC5;&#x987B;&#x8981;&#x6709;~&#x6216;&#x8005;</p>
<p>~*&#x6807;&#x8BC6;</p>
</li>
</ol>
<h1 class="mume-header" id="7-nginx%E9%85%8D%E7%BD%AE%E5%AE%9E%E4%BE%8B-%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1">7&#x3001;Nginx&#x914D;&#x7F6E;&#x5B9E;&#x4F8B;-&#x8D1F;&#x8F7D;&#x5747;&#x8861;</h1>

<h2 class="mume-header" id="1-%E5%8A%9F%E8%83%BD%E8%A6%81%E6%B1%82">1. &#x529F;&#x80FD;&#x8981;&#x6C42;</h2>

<p>&#x6D4F;&#x89C8;&#x5668;&#x8F93;&#x5165;&#x57DF;&#x540D;&#x540E;&#xFF0C;&#x5E73;&#x5747;&#x5206;&#x914D;&#x5230;8080&#x3001;8081&#x7AEF;&#x53E3;&#x4E2D;&#x3002;</p>
<h2 class="mume-header" id="2%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C">2.&#x51C6;&#x5907;&#x5DE5;&#x4F5C;</h2>

<p>&#x5728;tomcat8081&#x7684;webapps&#x4E2D;&#x521B;&#x5EFA;edu&#x6587;&#x4EF6;&#x5939;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/src/tomcat8081/apache-tomcat-10.0.14/webapps

<span class="token comment">#&#x521B;&#x5EFA;&#x6587;&#x4EF6;&#x5939;</span>
<span class="token function">mkdir</span> edu
<span class="token builtin class-name">cd</span> edu
<span class="token function">vi</span> a.html
</pre><pre data-role="codeBlock" data-info="html" class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>h1</span><span class="token punctuation">&gt;</span></span>8081!!<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>h1</span><span class="token punctuation">&gt;</span></span>
</pre><h2 class="mume-header" id="3%E9%85%8D%E7%BD%AEnginx">3.&#x914D;&#x7F6E;Nginx</h2>

<ol>
<li>
<p>&#x8FDB;&#x5165;nginx&#x7684;conf&#x76EE;&#x5F55;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /usr/local/nginx/conf
<span class="token function">vi</span> nginx.conf
</pre></li>
<li>
<p>&#x914D;&#x7F6E;&#x6587;&#x4EF6;</p>
<pre data-role="codeBlock" data-info="conf" class="language-conf"><code>upstream myserver{
	server localhost:8080 weight=1;
	server localhost:8081 weight=1;
}
server{
	listen 80;
	server_name localhost;
	
	location / {
		root html;
		proxy_pass http://myserver;
		index index.html index.htm;
	}
	
}
</code></pre></li>
</ol>
<h2 class="mume-header" id="4%E5%88%86%E9%85%8D%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AD%96%E8%B6%8A%E9%87%8D%E7%82%B9">4.&#x5206;&#x914D;&#x670D;&#x52A1;&#x5668;&#x7B56;&#x8D8A;&#xFF08;&#x91CD;&#x70B9;&#xFF09;</h2>

<h3 class="mume-header" id="1%E7%AC%AC%E4%B8%80%E7%A7%8D%E8%BD%AE%E8%AF%A2%E9%BB%98%E8%AE%A4">1.&#x7B2C;&#x4E00;&#x79CD;&#xFF1A;&#x8F6E;&#x8BE2;&#xFF08;&#x9ED8;&#x8BA4;&#xFF09;</h3>

<p>&#x6BCF;&#x4E2A;&#x8BF7;&#x6C42;&#x6309;&#x65F6;&#x95F4;&#x987A;&#x5E8F;&#x9010;&#x4E00;&#x5206;&#x914D;&#x5230;&#x4E0D;&#x540C;&#x7684;&#x540E;&#x7AEF;&#x670D;&#x52A1;&#x5668;&#xFF0C;&#x5982;&#x679C;&#x540E;&#x7AEF;&#x670D;&#x52A1;&#x5668;&#x5173;&#x6389;&#xFF0C;&#x80FD;&#x81EA;&#x52A8;&#x5254;&#x9664;&#x3002;</p>
<h3 class="mume-header" id="2%E7%AC%AC%E4%BA%8C%E7%A7%8Dweight">2.&#x7B2C;&#x4E8C;&#x79CD;&#xFF1A;weight</h3>

<p>weight &#x4EE3;&#x8868;&#x6743;&#x91CD;&#x9ED8;&#x8BA4;&#x4E3A;1,&#x6743;&#x91CD;&#x8D8A;&#x9AD8;&#x88AB;&#x5206;&#x914D;&#x7684;&#x5BA2;&#x6237;&#x7AEF;&#x8D8A;&#x591A;&#x3002;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">upstream myserver<span class="token punctuation">{</span>
	server localhost:8080 <span class="token assign-left variable">weight</span><span class="token operator">=</span><span class="token number">1</span><span class="token punctuation">;</span>
	server localhost:8081 <span class="token assign-left variable">weight</span><span class="token operator">=</span><span class="token number">1</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</pre><h3 class="mume-header" id="3%E7%AC%AC%E4%B8%89%E7%A7%8Dip_hash">3.&#x7B2C;&#x4E09;&#x79CD;&#xFF1A;ip_hash</h3>

<p>&#x6BCF;&#x4E2A;&#x8BF7;&#x6C42;&#x6309;&#x8BBF;&#x95EE;ip&#x7684;hash&#x7ED3;&#x679C;&#x5206;&#x914D;&#xFF0C;&#x8FD9;&#x6837;&#x6BCF;&#x4E2A;&#x8BBF;&#x5BA2;&#x56FA;&#x5B9A;&#x8BBF;&#x95EE;&#x4E00;&#x4E2A;&#x540E;&#x7AEF;&#x670D;&#x52A1;&#x5668;&#x3002;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">upstream myserver<span class="token punctuation">{</span>
	ip_hash<span class="token punctuation">;</span>
	server localhost:8080<span class="token punctuation">;</span>
	server localhost:8081<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</pre><h3 class="mume-header" id="4%E7%AC%AC%E5%9B%9B%E7%A7%8Dfair%E7%AC%AC%E4%B8%89%E6%96%B9">4.&#x7B2C;&#x56DB;&#x79CD;&#xFF1A;fair&#xFF08;&#x7B2C;&#x4E09;&#x65B9;&#xFF09;</h3>

<p>&#x6309;&#x7167;&#x540E;&#x7AEF;&#x54CD;&#x5E94;&#x65F6;&#x95F4;&#x5206;&#x914D;&#x8BF7;&#x6C42;&#xFF0C;&#x54CD;&#x5E94;&#x65F6;&#x95F4;&#x8D8A;&#x77ED;&#x8D8A;&#x4F18;&#x5148;&#x5206;&#x914D;&#x3002;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash">upstream myserver<span class="token punctuation">{</span>
	server localhost:8080<span class="token punctuation">;</span>
	server localhost:8081<span class="token punctuation">;</span>
	fair<span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</pre><h1 class="mume-header" id="8-nginx%E9%85%8D%E7%BD%AE%E5%AE%9E%E4%BE%8B-%E5%8A%A8%E9%9D%99%E5%88%86%E7%A6%BB">8&#x3001;Nginx&#x914D;&#x7F6E;&#x5B9E;&#x4F8B;-&#x52A8;&#x9759;&#x5206;&#x79BB;</h1>

<h2 class="mume-header" id="1%E4%BB%80%E4%B9%88%E6%98%AF%E5%8A%A8%E9%9D%99%E5%88%86%E7%A6%BB">1.&#x4EC0;&#x4E48;&#x662F;&#x52A8;&#x9759;&#x5206;&#x79BB;</h2>

<p>Nginx&#x52A8;&#x9759;&#x5206;&#x79BB;&#x7B80;&#x5355;&#x6765;&#x8BF4;&#x5C31;&#x662F;&#x628A;&#x52A8;&#x6001;&#x8DDF;&#x9759;&#x6001;&#x8BF7;&#x6C42;&#x5206;&#x5F00;&#xFF0C;&#x4E0D;&#x80FD;&#x7406;&#x89E3;&#x6210;&#x53EA;&#x662F;&#x5355;&#x7EAF;&#x7684;&#x628A;&#x52A8;&#x6001;&#x9875;&#x9762;&#x548C;&#x9759;&#x6001;&#x9875;&#x9762;&#x7269;&#x7406;&#x5206;&#x79BB;&#x3002;&#x4E25;&#x683C;&#x610F;&#x4E49;&#x4E0A;&#x8BF4;&#x5E94;&#x8BE5;&#x662F;&#x52A8;&#x6001;&#x8BF7;&#x6C42;&#x8DDF;&#x9759;&#x6001;&#x8BF7;&#x6C42;&#x5206;&#x5F00;&#xFF0C;&#x53EF;&#x4EE5;&#x7406;&#x89E3;&#x6210;&#x4F7F;&#x7528;Nginx&#x5904;&#x7406;&#x9759;&#x6001;&#x9875;&#x9762;&#xFF0C;Tomcat&#x5904;&#x7406;&#x52A8;&#x6001;&#x9875;&#x9762;&#x3002;</p>
<p>&#x52A8;&#x9759;&#x5206;&#x79BB;&#x4ECE;&#x76EE;&#x524D;&#x5B9E;&#x73B0;&#x89D2;&#x5EA6;&#x6765;&#x8BB2;&#x5927;&#x81F4;&#x5206;&#x4E3A;&#x4E24;&#x79CD;&#xFF0C;&#x4E00;&#x79CD;&#x662F;&#x7EAF;&#x7CB9;&#x628A;&#x9759;&#x6001;&#x6587;&#x4EF6;&#x72EC;&#x7ACB;&#x6210;&#x5355;&#x72EC;&#x7684;&#x57DF;&#x540D;&#xFF0C;&#x653E;&#x5728;&#x72EC;&#x7ACB;&#x7684;&#x670D;&#x52A1;&#x5668;&#x4E0A;&#xFF0C;&#x4E5F;&#x662F;&#x76EE;&#x524D;&#x4E3B;&#x6D41;&#x63A8;&#x5D07;&#x7684;&#x65B9;&#x6848;&#xFF1B;&#x53E6;&#x5916;&#x4E00;&#x79CD;&#x65B9;&#x6CD5;&#x5C31;&#x662F;&#x52A8;&#x6001;&#x8DDF;&#x9759;&#x6001;&#x6587;&#x4EF6;&#x6DF7;&#x5408;&#x5728;&#x4E00;&#x8D77;&#x53D1;&#x5E03;&#xFF0C;&#x901A;&#x8FC7;nginx&#x6765;&#x5206;&#x5F00;&#x3002; &#x901A;&#x8FC7;location&#x6307;&#x5B9A;&#x4E0D;&#x540C;&#x7684;&#x540E;&#x7F00;&#x540D;&#x5B9E;&#x73B0;&#x4E0D;&#x540C;&#x7684;&#x8BF7;&#x6C42;&#x8F6C;&#x53D1;&#x3002;</p>
<p>&#x901A;&#x8FC7;expires&#x53C2;&#x6570;&#x8BBE;&#x7F6E;&#xFF0C;&#x53EF;&#x4EE5;&#x4F7F;&#x6D4F;&#x89C8;&#x5668;&#x7F13;&#x5B58;&#x8FC7;&#x671F;&#x65F6;&#x95F4;&#xFF0C;&#x51CF;&#x5C11;&#x4E0E;&#x670D;&#x52A1;&#x5668;&#x4E4B;&#x524D;&#x7684;&#x8BF7;&#x6C42;&#x548C;&#x6D41;&#x91CF;&#x3002;&#x5177;&#x4F53;Expires&#x5B9A;&#x4E49;&#xFF1A;&#x662F;&#x7ED9;&#x4E00;&#x4E2A;&#x8D44;&#x6E90;&#x8BBE;&#x5B9A;&#x4E00;&#x4E2A;&#x8FC7;&#x671F;&#x65F6;&#x95F4;&#xFF0C;&#x4E5F;&#x5C31;&#x662F;&#x8BF4;&#x65E0;&#x9700;&#x53BB;&#x670D;&#x52A1;&#x7AEF;&#x9A8C;&#x8BC1;&#xFF0C;&#x76F4;&#x63A5;&#x901A;&#x8FC7;&#x6D4F;&#x89C8;&#x5668;&#x81EA;&#x8EAB;&#x786E;&#x8BA4;&#x662F;&#x5426;&#x8FC7;&#x671F;&#x5373;&#x53EF;&#xFF0C;&#x6240;&#x4EE5;&#x4E0D;&#x4F1A;&#x4EA7;&#x751F;&#x989D;&#x5916;&#x7684;&#x6D41;&#x91CF;&#x3002;&#x6B64;&#x79CD;&#x65B9;&#x6CD5;&#x975E;&#x5E38;&#x9002;&#x5408;&#x4E0D;&#x7ECF;&#x5E38;&#x53D8;&#x52A8;&#x7684;&#x8D44;&#x6E90;&#x3002;&#xFF08;&#x5982;&#x679C;&#x7ECF;&#x5E38;&#x66F4;&#x65B0;&#x7684;&#x6587;&#x4EF6;&#xFF0C;&#x4E0D;&#x5EFA;&#x8BAE;&#x4F7F;&#x7528;Expires&#x6765;&#x7F13;&#x5B58;&#xFF09;&#xFF0C;&#x6211;&#x8FD9;&#x91CC;&#x8BBE;&#x7F6E;3d&#xFF0C;&#x8868;&#x793A;&#x5728;&#x8FD9; 3 &#x5929;&#x4E4B;&#x5185;&#x8BBF;&#x95EE;&#x8FD9;&#x4E2A;URL&#xFF0C;&#x53D1;&#x9001;&#x4E00;&#x4E2A;&#x8BF7;&#x6C42;&#xFF0C;&#x6BD4;&#x5BF9;&#x670D;&#x52A1;&#x5668;&#x8BE5;&#x6587;&#x4EF6;&#x6700;&#x540E;&#x66F4;&#x65B0;&#x65F6;&#x95F4;&#x6CA1;&#x6709;&#x53D8;&#x5316;&#xFF0C;&#x5219;&#x4E0D;&#x4F1A;&#x4ECE;&#x670D;&#x52A1;&#x5668;&#x6293;&#x53D6;&#xFF0C;&#x8FD4;&#x56DE;&#x72B6;&#x6001;&#x7801;304&#xFF0C;&#x5982;&#x679C;&#x6709;&#x4FEE;&#x6539;&#xFF0C;&#x5219;&#x76F4;&#x63A5;&#x4ECE;&#x670D;&#x52A1;&#x5668;&#x91CD;&#x65B0;&#x4E0B;&#x8F7D;&#xFF0C;&#x8FD4;&#x56DE;&#x72B6;&#x6001;&#x7801;200&#x3002;</p>
<h2 class="mume-header" id="2%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C-1">2.&#x51C6;&#x5907;&#x5DE5;&#x4F5C;</h2>

<p>&#x5728;&#x4E3B;&#x76EE;&#x5F55;&#x4E2D;&#x521B;&#x5EFA;date&#x76EE;&#x5F55;</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> /
<span class="token comment">#&#x521B;&#x5EFA;data&#x6587;&#x4EF6;&#x5939;</span>
<span class="token function">mkdir</span> data
<span class="token comment">#&#x8FDB;&#x5165;data</span>
<span class="token builtin class-name">cd</span> data
<span class="token comment">#&#x5728;data&#x91CC;&#x521B;&#x5EFA;</span>
<span class="token function">mkdir</span> www
<span class="token function">mkdir</span> image
</pre><p>&#x8FDB;&#x5165;www&#x6587;&#x4EF6;&#x5939;&#x4E2D;&#x521B;&#x5EFA;&#x4E00;&#x4E2A;a.html</p>
<pre data-role="codeBlock" data-info="sh" class="language-bash"><span class="token builtin class-name">cd</span> www
<span class="token function">vi</span> a.html
</pre><pre data-role="codeBlock" data-info="html" class="language-html"><span class="token tag"><span class="token tag"><span class="token punctuation">&lt;</span>h1</span><span class="token punctuation">&gt;</span></span>
    test html
<span class="token tag"><span class="token tag"><span class="token punctuation">&lt;/</span>h1</span><span class="token punctuation">&gt;</span></span>
</pre><p>&#x62F7;&#x8D1D;&#x4E00;&#x4E2A;&#x56FE;&#x7247;&#x8FDB;image&#x6587;&#x4EF6;&#x5939;&#x3002;</p>
<h2 class="mume-header" id="3%E9%85%8D%E7%BD%AEnginx-1">3.&#x914D;&#x7F6E;Nginx</h2>

<p>&#x8FDB;&#x5165;/usr/local/nginx/conf&#xFF0C;&#x7F16;&#x8F91;nginx.conf</p>
<pre data-role="codeBlock" data-info="conf" class="language-conf"><code>server{
	listen 80;
	server_name localhost;
	
	location /www/ {
		root /data/;
		index index.html index.htm;
	}
	location /image/ {
		root /data/;
		#&#x5F53;&#x6CA1;&#x6709;&#x5177;&#x4F53;&#x6587;&#x4EF6;&#x65F6;&#xFF0C;&#x663E;&#x793A;&#x76EE;&#x5F55;&#x6587;&#x4EF6;&#x3002;
		autoindex on;
	}
}
</code></pre>
      </div>
      
      
    
    
    
    
    
    
    
    
  
    </body></html>