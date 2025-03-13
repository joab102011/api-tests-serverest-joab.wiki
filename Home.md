<html>
<body>
<!--StartFragment--><h1 data-start="114" data-end="150">📚 Wiki - API Tests Serverest Joab</h1>
<hr data-start="152" data-end="155">
<h2 data-start="157" data-end="175">🎯 <strong data-start="163" data-end="175">Objetivo</strong></h2>
<p data-start="177" data-end="413">Automatizar testes para validar a API REST <a data-start="220" data-end="258" rel="noopener" target="_new" href="https://serverest.dev"><strong data-start="221" data-end="234">ServeRest</strong></a>, garantindo qualidade, robustez e confiabilidade através de testes automatizados de CRUD para usuários, integrados a um pipeline CI/CD com GitHub Actions.</p>
<hr data-start="415" data-end="418">
<h2 data-start="420" data-end="453">🚀 <strong data-start="426" data-end="453">Sobre a API (ServeRest)</strong></h2>
<p data-start="455" data-end="595">A API pública <a data-start="469" data-end="506" rel="noopener" target="_new" href="https://serverest.dev/#/">ServeRest</a> permite operações CRUD para usuários fictícios, oferecendo endpoints RESTful essenciais:</p>
<div class="overflow-x-auto contain-inline-size">
Método | Endpoint | Descrição
-- | -- | --
GET | /usuarios | Listar todos os usuários
POST | /usuarios | Criar um novo usuário
GET | /usuarios/{id} | Consultar usuário específico
PUT | /usuarios/{id} | Atualizar usuário existente
DELETE | /usuarios/{id} | Remover usuário específico

</div>
<hr data-start="1130" data-end="1133">
<h2 data-start="1135" data-end="1171">🛠️ <strong data-start="1142" data-end="1171">Ferramentas e Tecnologias</strong></h2>
<ul data-start="1173" data-end="1393">
<li data-start="1173" data-end="1226"><strong data-start="1175" data-end="1186">Postman</strong> - Desenvolvimento da coleção de testes.</li>
<li data-start="1227" data-end="1272"><strong data-start="1229" data-end="1239">Newman</strong> - Execução automatizada via CLI.</li>
<li data-start="1273" data-end="1328"><strong data-start="1275" data-end="1293">GitHub Actions</strong> - Pipeline de integração contínua.</li>
<li data-start="1329" data-end="1393"><strong data-start="1331" data-end="1344">Reporters</strong> - HTML e JUnit/XML para relatórios estruturados.</li>
</ul>
<hr data-start="1395" data-end="1398">
<h2 data-start="1400" data-end="1430">📂 <strong data-start="1406" data-end="1430">Estrutura do Projeto</strong></h2>
<pre class="!overflow-visible" data-start="1432" data-end="1718"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">pgsql</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre"><span><span>api-tests-serverest-joab
├── postman
│   ├── Serverest.postman_collection.json
│   └── Serverest.postman_environment.json
│
├── scripts
│   └── run_tests.sh
│
├── .github
│   └── workflows
│       └── ci.yml
│
├── report.html
├── newman-report.xml
├── README.md
└── package.json
</span></span></code></div></div></pre>
<hr data-start="1720" data-end="1723">
<h2 data-start="1725" data-end="1761">⚙️ <strong data-start="1731" data-end="1761">Executar Testes Localmente</strong></h2>
<p data-start="1763" data-end="1800"><strong data-start="1763" data-end="1782">Pré-requisitos:</strong> Node.js e Newman.</p>
<pre class="!overflow-visible" data-start="1802" data-end="1856"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-bash"><span><span>npm install -g newman newman-reporter-html
</span></span></code></div></div></pre>
<p data-start="1858" data-end="1875"><strong data-start="1858" data-end="1875">Rodar testes:</strong></p>
<pre class="!overflow-visible" data-start="1877" data-end="2122"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-bash"><span><span>npx newman run postman/Serverest.postman_collection.json \
  --environment postman/Serverest.postman_environment.json \
  --reporters cli,junit,html \
  --reporter-junit-export newman-report.xml \
  --reporter-html-export report.html
</span></span></code></div></div></pre>
<p data-start="2124" data-end="2147"><strong data-start="2124" data-end="2145">Arquivos gerados:</strong></p>
<ul data-start="2149" data-end="2235">
<li data-start="2149" data-end="2189">✅ <code data-start="2153" data-end="2166">report.html</code> <em data-start="2167" data-end="2187">(relatório visual)</em></li>
<li data-start="2190" data-end="2235">✅ <code data-start="2194" data-end="2213">newman-report.xml</code> <em data-start="2214" data-end="2235">(formato JUnit/XML)</em></li>
</ul>
<hr data-start="2237" data-end="2240">
<h2 data-start="2242" data-end="2276">🔄 <strong data-start="2248" data-end="2276">CI/CD com GitHub Actions</strong></h2>
<p data-start="2278" data-end="2365">O projeto roda automaticamente testes no GitHub Actions após cada push ou pull request.</p>
<p data-start="2367" data-end="2412"><strong data-start="2367" data-end="2412">Artefatos disponíveis após cada execução:</strong></p>
<ul data-start="2414" data-end="2490">
<li data-start="2414" data-end="2446">Relatório HTML (<code data-start="2432" data-end="2445">report.html</code>)</li>
<li data-start="2447" data-end="2490">Relatório XML JUnit (<code data-start="2470" data-end="2489">newman-report.xml</code>)</li>
</ul>
<hr data-start="2492" data-end="2495">
<h2 data-start="2497" data-end="2531">📊 <strong data-start="2503" data-end="2531">Interpretando Relatórios</strong></h2>
<ul data-start="2533" data-end="2709">
<li data-start="2533" data-end="2609"><strong data-start="2535" data-end="2543">HTML</strong> (<code data-start="2545" data-end="2558">report.html</code>): Visual intuitivo, ideal para gestores e equipes.</li>
<li data-start="2610" data-end="2709"><strong data-start="2612" data-end="2625">JUnit/XML</strong> (<code data-start="2627" data-end="2646">newman-report.xml</code>): Integrável com ferramentas externas (GitLab, Jenkins, etc.).</li>
</ul>
<hr data-start="2711" data-end="2714">
<h2 data-start="2716" data-end="2737">📌 <strong data-start="2722" data-end="2737">Links Úteis</strong></h2>
<ul data-start="2739" data-end="2944">
<li data-start="2739" data-end="2801"><a data-start="2741" data-end="2801" rel="noopener" target="_new" href="https://serverest.dev/#/">ServeRest - Documentação Oficial</a></li>
<li data-start="2802" data-end="2839"><a data-start="2804" data-end="2839" rel="noopener" target="_new" href="https://www.postman.com/">Postman</a></li>
<li data-start="2840" data-end="2888"><a data-start="2842" data-end="2888" rel="noopener" target="_new" href="https://www.npmjs.com/package/newman">Newman</a></li>
<li data-start="2889" data-end="2944"><a data-start="2891" data-end="2944" rel="noopener" target="_new" href="https://github.com/features/actions">GitHub Actions</a></li>
</ul>
<hr data-start="2946" data-end="2949">
<h2 data-start="2951" data-end="2969">🙋‍♂️ <strong data-start="2960" data-end="2969">Autor</strong></h2>
<p data-start="2971" data-end="2986"><strong data-start="2971" data-end="2984">Joab Cruz</strong></p>
<ul data-start="2987" data-end="3076">
<li data-start="2987" data-end="3042">GitHub: <a data-start="2997" data-end="3040" rel="noopener" target="_new" href="https://github.com/joab102011">joab102011</a></li>
<li data-start="3043" data-end="3076">Email: <a data-start="3052" data-end="3074" rel="noopener">joab102011@hotmail.com</a></li></ul><!--EndFragment-->
</body>
</html>📚 Wiki - API Tests Serverest Joab
🎯 Objetivo
Automatizar testes para validar a API REST [ServeRest](https://serverest.dev/), garantindo qualidade, robustez e confiabilidade através de testes automatizados de CRUD para usuários, integrados a um pipeline CI/CD com GitHub Actions.

🚀 Sobre a API (ServeRest)
A API pública [ServeRest](https://serverest.dev/#/) permite operações CRUD para usuários fictícios, oferecendo endpoints RESTful essenciais:

Método	Endpoint	Descrição
GET	/usuarios	Listar todos os usuários
POST	/usuarios	Criar um novo usuário
GET	/usuarios/{id}	Consultar usuário específico
PUT	/usuarios/{id}	Atualizar usuário existente
DELETE	/usuarios/{id}	Remover usuário específico
🛠️ Ferramentas e Tecnologias
Postman - Desenvolvimento da coleção de testes.
Newman - Execução automatizada via CLI.
GitHub Actions - Pipeline de integração contínua.
Reporters - HTML e JUnit/XML para relatórios estruturados.
📂 Estrutura do Projeto
pgsql
Copiar
Editar
api-tests-serverest-joab
├── postman
│   ├── Serverest.postman_collection.json
│   └── Serverest.postman_environment.json
│
├── scripts
│   └── run_tests.sh
│
├── .github
│   └── workflows
│       └── ci.yml
│
├── report.html
├── newman-report.xml
├── README.md
└── package.json
⚙️ Executar Testes Localmente
Pré-requisitos: Node.js e Newman.

bash
Copiar
Editar
npm install -g newman newman-reporter-html
Rodar testes:

bash
Copiar
Editar
npx newman run postman/Serverest.postman_collection.json \
  --environment postman/Serverest.postman_environment.json \
  --reporters cli,junit,html \
  --reporter-junit-export newman-report.xml \
  --reporter-html-export report.html
Arquivos gerados:

✅ report.html (relatório visual)
✅ newman-report.xml (formato JUnit/XML)
🔄 CI/CD com GitHub Actions
O projeto roda automaticamente testes no GitHub Actions após cada push ou pull request.

Artefatos disponíveis após cada execução:

Relatório HTML (report.html)
Relatório XML JUnit (newman-report.xml)
📊 Interpretando Relatórios
HTML (report.html): Visual intuitivo, ideal para gestores e equipes.
JUnit/XML (newman-report.xml): Integrável com ferramentas externas (GitLab, Jenkins, etc.).
📌 Links Úteis
[ServeRest - Documentação Oficial](https://serverest.dev/#/)
[Postman](https://www.postman.com/)
[Newman](https://www.npmjs.com/package/newman)
[GitHub Actions](https://github.com/features/actions)
🙋‍♂️ Autor
Joab Cruz

GitHub: [joab102011](https://github.com/joab102011)
Email: joab102011@hotmail.com