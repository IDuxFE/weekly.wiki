## ECMAScript 相关术语

<table role="table">
<thead>
<tr>
<th>序号</th>
<th>英文</th>
<th>中文</th>
<th>解释</th>
<th>例句</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>clause</td>
<td>条</td>
<td>规范文本的划分，类似章节</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>host environment</td>
<td>宿主环境</td>
<td>ECMAScript程序的运行环境，比如浏览器、Node.js；规范本身没有定义获取外部数据和输出计算结果的能力，因此宿主需要提供环境特有的对象，包括属性和函数，供ECMAScript程序访问和调用。宿主经常是外部的规范，如HTML规范，因此宿主定义的机能经常会在外部规范中进一步定义。</td>
<td>A <a href="https://tc39.es/ecma262/multipage/overview.html#host-environment" rel="nofollow">host environment</a> is a particular choice of definition for all host-defined facilities. A host environment typically includes objects or functions which allow obtaining input and providing output as host-defined properties of the global object./宿主环境是包含所有宿主定义机能的一种特定选择。宿主环境通常包含对象和函数等全局对象的宿主定义属性，用于获取输入和提供输出。</td>
</tr>
<tr>
<td></td>
<td>facility</td>
<td>机能</td>
<td>规范指称的特性、能力或机制</td>
<td>A <em>scripting language</em> is a programming language that is used to manipulate, customize, and automate the facilities of an existing system./脚本语言是用于操作、定制和自动化已有系统机能的编程语言。</td>
</tr>
<tr>
<td></td>
<td><em>host hook</em></td>
<td>宿主挂钩</td>
<td>全部或部分由外部来源定义的抽象操作</td>
<td></td>
</tr>
<tr>
<td></td>
<td>defers</td>
<td>推迟</td>
<td>推迟某些机能的定义</td>
<td></td>
</tr>
<tr>
<td></td>
<td>deferrals</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>indexed collections</td>
<td>索引存取集合</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>keyed collections</td>
<td>键存取集合</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>implementation-approximated</td>
<td>实现近似的</td>
<td>由外部资源全部或部分定义的功能，但规范给出了建议的理想行为</td>
<td></td>
</tr>
<tr>
<td></td>
<td>implementation-defined</td>
<td>实现定义的</td>
<td>由本规范的外部资源全部或部分定义的功能</td>
<td></td>
</tr>
<tr>
<td></td>
<td>host-defined</td>
<td>宿主定义的</td>
<td>由本规范的外部资源全部或部分定义的功能（同上）</td>
<td></td>
</tr>
<tr>
<td></td>
<td>primitive value</td>
<td>原始值</td>
<td>第6条定义的Undefined、Null、Boolean、BigInt、Symbol或String值语言实现直接在最底层表示的数据（datum）</td>
<td></td>
</tr>
<tr>
<td></td>
<td>ordinary object</td>
<td>普通对象</td>
<td>基本内部方法（essential internal method）都具有默认行为的对象</td>
<td></td>
</tr>
<tr>
<td></td>
<td>exotic object</td>
<td>异质对象</td>
<td>一个或多个基本内部方法不具有默认行为的对象（一个对象要么是普通对象，要么是异质对象）</td>
<td></td>
</tr>
<tr>
<td></td>
<td>essential internal method</td>
<td>基本内部方法</td>
<td>普通对象11个内部方法，函数对象2个内部方法（在JavaScript中，可以通过Reflect API访问。——译者注）</td>
<td></td>
</tr>
<tr>
<td></td>
<td>standard object</td>
<td>标准对象</td>
<td>语义由本规范定义的对象</td>
<td></td>
</tr>
<tr>
<td></td>
<td>build-in object</td>
<td>内置对象</td>
<td>ECMAScript实现规定并提供的对象</td>
<td></td>
</tr>
<tr>
<td></td>
<td>property</td>
<td>属性</td>
<td>对象的组成部分，关联一个键（字符串或符号）和一个值</td>
<td></td>
</tr>
<tr>
<td></td>
<td>attribute</td>
<td>特性</td>
<td>用于定义属性性质的内部值</td>
<td></td>
</tr>
<tr>
<td></td>
<td>own property</td>
<td>自有属性</td>
<td>对象直接包含的属性</td>
<td></td>
</tr>
<tr>
<td></td>
<td>inherited property</td>
<td>继承属性</td>
<td>非自有属性，是对象原型（自有或继承）的属性</td>
<td></td>
</tr>
<tr>
<td>5</td>
<td>production</td>
<td>产生式</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>alternative</td>
<td>代换式</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>left-hand side</td>
<td>产生式左端</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>right-hand side</td>
<td>产生式右端</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>chain production</td>
<td>链式产生式</td>
<td>产生式右端是一个非终结符和零或多个终结符</td>
<td></td>
</tr>
<tr>
<td></td>
<td>goal symbol</td>
<td>目标符</td>
<td>以唯一非终结符开始的定义</td>
<td></td>
</tr>
<tr>
<td></td>
<td>terminator (symbol)</td>
<td>终结符</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>nonterminator (symbol)</td>
<td>非终结符</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>Input element</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td><em>tokens</em></td>
<td></td>
<td>These tokens are the reserved words, identifiers, literals, and punctuators of the ECMAScript language.</td>
<td></td>
</tr>
<tr>
<td></td>
<td><em>supplemental grammar</em></td>
<td>补充文法</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>early error</td>
<td>先验错误</td>
<td>对代码求值前，必须先行验证并报告的错误；发现先验错误，意味着不再求值</td>
<td></td>
</tr>
<tr>
<td></td>
<td>syntactic grammer</td>
<td>语法文法</td>
<td>:</td>
<td></td>
</tr>
<tr>
<td></td>
<td>lexical and RegExp grammer</td>
<td>词法正则文法</td>
<td>::</td>
<td></td>
</tr>
<tr>
<td></td>
<td>number string grammer</td>
<td>数值字符串文法</td>
<td>:::</td>
<td></td>
</tr>
<tr>
<td></td>
<td>syntactic acceptability</td>
<td>语法接受度</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>“Let x be someValue”</td>
<td>“令x为someValue”</td>
<td>These aliases are reference-like in that both x and someValue refer to the same underlying data and modifications to either are visible to both.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>abstract operations</td>
<td>抽象操作</td>
<td>In order to facilitate their use in multiple parts of this specification, some algorithms, called abstract operations, are named and written in parameterized functional form so that they may be referenced by name from within other algorithms.</td>
<td></td>
</tr>
<tr>
<td></td>
<td><em>syntax-directed operation</em></td>
<td>语法导向操作</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td><em>runtime semantics</em></td>
<td>运行时语义</td>
<td>
<strong>Algorithms</strong> which specify semantics that must be called at runtime <strong>are called runtime semantics</strong>.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>normal completion</td>
<td>正常完成</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td>abrupt completion</td>
<td>硬性完成</td>
<td></td>
<td></td>
</tr>
<tr>
<td>12</td>
<td><em>offending token</em></td>
<td>反常标记</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

## 通用术语
<table role="table">
<thead>
<tr>
<th>序号</th>
<th>英文</th>
<th>中文</th>
<th>单词数</th>
<th>理由</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>Introduction</td>
<td>前言</td>
<td>1353</td>
<td>位于正文之前，而且完整介绍了每个历史版本；符合“前言”的惯例</td>
</tr>
<tr>
<td>1</td>
<td>Scope</td>
<td>范围</td>
<td>12</td>
<td>定义了本规范所要涉及的范围</td>
</tr>
<tr>
<td>2</td>
<td>Conformance</td>
<td>符合性</td>
<td>303</td>
<td>即实现是否符合规范，一般说<a href="http://std.samr.gov.cn/gb/search/gbDetailed?id=7A83E944083AD2FEE05397BE0A0A92EF" rel="nofollow">符合性测试</a>
</td>
</tr>
<tr>
<td>3</td>
<td>Normative References</td>
<td>规范性参考</td>
<td>83</td>
<td>其实就是其他参考性规范；相应地，non-normative xx翻译为“非规范性的xx”</td>
</tr>
<tr>
<td>4</td>
<td>Overview</td>
<td>概述</td>
<td>3661</td>
<td>语言起源及宿主、实现，还有术语定义</td>
</tr>
<tr>
<td>5</td>
<td>Notational Conventions</td>
<td>表示法约定</td>
<td>5301</td>
<td>包含语法、记法文法、算法相关的表示法</td>
</tr>
<tr>
<td>6</td>
<td>ECMAScript Data Types and Values</td>
<td>ECMAScript数据类型和值</td>
<td>14882</td>
<td>执行环境</td>
</tr>
<tr>
<td>7</td>
<td>Abstract Operations</td>
<td>抽象操作</td>
<td>9113</td>
<td></td>
</tr>
<tr>
<td>8</td>
<td>Syntax-Directed Operations</td>
<td>语法导向操作</td>
<td>9229</td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>Executable Code and Execution Contexts</td>
<td>可执行代码与执行上下文</td>
<td>12776</td>
<td></td>
</tr>
<tr>
<td>10</td>
<td>Ordinary and Exotic Objects Behaviours</td>
<td>普通与异质对象的行为</td>
<td>16995</td>
<td></td>
</tr>
<tr>
<td>11</td>
<td>ECMAScript Language: Source Code</td>
<td>ECMAScript语言：源代码</td>
<td>2103</td>
<td>ECMAScript编程语言，包括语法编码和所有语言特性的执行语义</td>
</tr>
<tr>
<td>12</td>
<td>ECMAScript Language: Lexical Grammar</td>
<td>ECMAScript语言：词法文法</td>
<td>7984</td>
<td></td>
</tr>
<tr>
<td>13</td>
<td>ECMAScript Language: Expressions</td>
<td>ECMAScript语言：表达式</td>
<td>12262</td>
<td></td>
</tr>
<tr>
<td>14</td>
<td>ECMAScript Language: Statements and Declarations</td>
<td>ECMAScript语言：语句和声明</td>
<td>8289</td>
<td></td>
</tr>
<tr>
<td>15</td>
<td>ECMAScript Language: Functions and Classes</td>
<td>ECMAScript语言：函数和类</td>
<td>8924</td>
<td></td>
</tr>
<tr>
<td>16</td>
<td>ECMAScript Language: Scripts and Modules</td>
<td>ECMAScript语言：脚本和模块</td>
<td>9525</td>
<td></td>
</tr>
<tr>
<td>17</td>
<td>Error Handling and Language Extensions</td>
<td>错误处理和语言扩展</td>
<td>703</td>
<td></td>
</tr>
<tr>
<td>18</td>
<td>ECMAScript Standard Built-in Objects</td>
<td>ECMAScript标准内置对象</td>
<td>968</td>
<td>ECMAScript标准库，包括ECMAScript程序执行时可用的所有标准对象的定义</td>
</tr>
<tr>
<td>19</td>
<td>The Global Object</td>
<td>全局对象</td>
<td>4764</td>
<td></td>
</tr>
<tr>
<td>20</td>
<td>Fundamental Objects</td>
<td>基本对象</td>
<td>8218</td>
<td></td>
</tr>
<tr>
<td>21</td>
<td>Numbers and Dates</td>
<td>数值和日期</td>
<td>15877</td>
<td></td>
</tr>
<tr>
<td>22</td>
<td>Text Processing</td>
<td>文本处理</td>
<td>22851</td>
<td></td>
</tr>
<tr>
<td>23</td>
<td>Indexed Collections</td>
<td>索引存取集合</td>
<td>19633</td>
<td></td>
</tr>
<tr>
<td>24</td>
<td>Keyed Collections</td>
<td>键存取集合</td>
<td>5836</td>
<td></td>
</tr>
<tr>
<td>25</td>
<td>Structured Data</td>
<td>结构化数据</td>
<td>12190</td>
<td></td>
</tr>
<tr>
<td>26</td>
<td>Managing Memory</td>
<td>管理内存</td>
<td>1175</td>
<td></td>
</tr>
<tr>
<td>27</td>
<td>Control Abstraction Objects</td>
<td>控制抽象对象</td>
<td>14163</td>
<td></td>
</tr>
<tr>
<td>28</td>
<td>Reflection</td>
<td>反射</td>
<td>1193</td>
<td></td>
</tr>
<tr>
<td>29</td>
<td>Memory Model</td>
<td>内存模型</td>
<td>4487</td>
<td>基于SharedArrayBuffer的内存访问一致性模型和Atomics对象的方法</td>
</tr>
<tr>
<td>A</td>
<td>Grammar Summary</td>
<td>文法小结</td>
<td>4138</td>
<td></td>
</tr>
<tr>
<td>B</td>
<td>Additional ECMAScript Features for Web Browsers</td>
<td>针对浏览器的ECMAScript特性</td>
<td>7551</td>
<td></td>
</tr>
<tr>
<td>C</td>
<td>The Strict Mode of ECMAScript</td>
<td>ECMAScript严格模式</td>
<td>600</td>
<td></td>
</tr>
<tr>
<td>D</td>
<td>Host Layering Points</td>
<td>宿主分层点</td>
<td>166</td>
<td></td>
</tr>
<tr>
<td>E</td>
<td>Corrections and Clarifications in ECMAScript 2015 with Possible Compatibility Impact</td>
<td>ECMAScript 2015？？</td>
<td>447</td>
<td></td>
</tr>
<tr>
<td>F</td>
<td>Additions and Changes That Introduce Incompatibilities with Prior Editions</td>
<td>之前版本引入不兼容性的增补与修改</td>
<td>1822</td>
<td></td>
</tr>
<tr>
<td>G</td>
<td>Colophon</td>
<td>特别说明</td>
<td>126</td>
<td></td>
</tr>
<tr>
<td>H</td>
<td>Bibliography</td>
<td>参考文献</td>
<td>192</td>
<td></td>
</tr>
<tr>
<td>I</td>
<td>Copyright &amp; Software License</td>
<td>版权与软件许可</td>
<td>550</td>
<td></td>
</tr>
</tbody>
</table>

> 参考链接：[掘金翻译计划](https://github.com/xitu/gold-miner/wiki)