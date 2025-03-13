<html>
<body>
<h1>📚 Wiki - API Tests Serverest Joab</h1>
<hr>
<h2>🎯 <strong>Objetivo</strong></h2>
<p>Automatizar testes para validar a API REST <a rel="noopener" target="_new" href="https://serverest.dev"><strong>ServeRest</strong></a>, garantindo qualidade, robustez e confiabilidade através de testes automatizados de CRUD para usuários, integrados a um pipeline CI/CD com GitHub Actions.</p>
<hr>
<h2>🚀 <strong>Sobre a API (ServeRest)</strong></h2>
<p>A API pública <a rel="noopener" target="_new" href="https://serverest.dev/#/">ServeRest</a> permite operações CRUD para usuários fictícios, oferecendo endpoints RESTful essenciais:</p>
<div class="overflow-x-auto contain-inline-size">
<table>
<tr><th>Método</th><th>Endpoint</th><th>Descrição</th></tr>
<tr><td>GET</td><td>/usuarios</td><td>Listar todos os usuários</td></tr>
<tr><td>POST</td><td>/usuarios</td><td>Criar um novo usuário</td></tr>
<tr><td>GET</td><td>/usuarios/{id}</td><td>Consultar usuário específico</td></tr>
<tr><td>PUT</td><td>/usuarios/{id}</td><td>Atualizar usuário existente</td></tr>
<tr><td>DELETE</td><td>/usuarios/{id}</td><td>Remover usuário específico</td></tr>
</table>
</div>
<hr>
<h2>🛠️ <strong>Ferramentas e Tecnologias</strong></h2>
<ul>
<li><strong>Postman</strong> - Desenvolvimento da coleção de testes.</li>
<li><strong>Newman</strong> - Execução automatizada via CLI.</li>
<li><strong>GitHub Actions</strong> - Pipeline de integração contínua.</li>
<li><strong>Reporters</strong> - HTML e JUnit/XML para relatórios estruturados.</li>
</ul>
<hr>
<h2>📂 <strong>Estrutura do Projeto</strong></h2>
<pre>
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
</pre>
<hr>
<h2>⚙️ <strong>Execução de Testes</strong></h2>
<p><strong>Pré-requisitos:</strong> Node.js e Newman.</p>
<pre>
npm install -g newman newman-reporter-html
</pre>
<p><strong>Rodar testes:</strong></p>
<pre>
npx newman run postman/Serverest.postman_collection.json \
  --environment postman/Serverest.postman_environment.json \
  --reporters cli,junit,html \
  --reporter-junit-export newman-report.xml \
  --reporter-html-export report.html
</pre>
<p><strong>Arquivos gerados:</strong></p>
<ul>
<li>✅ <code>report.html</code> <em>(relatório visual)</em></li>
<li>✅ <code>newman-report.xml</code> <em>(formato JUnit/XML)</em></li>
</ul>
<hr>
<h2>🧪 <strong>Cenários de Testes Implementados</strong></h2>
<h3>🔑 Autenticação</h3>
<ul>
<li>✅ Login com sucesso</li>
<li>✅ [Negativo] Login com email inválido</li>
<li>✅ [Negativo] Login com senha inválida</li>
</ul>

<h3>👥 Usuários</h3>
<ul>
<li>✅ Listar usuários autenticado (valida status, estrutura e tipos de dados)</li>
<li>✅ [Negativo] Listar usuários sem autenticação (valida status e resposta)</li>
<li>✅ Criar usuário válido (valida mensagem de sucesso e ID gerado)</li>
<li>✅ [Negativo] Criar usuário com email já existente</li>
<li>✅ Atualizar usuário existente (valida mensagem de sucesso)</li>
<li>✅ [Negativo] Atualizar usuário inexistente (valida mensagem apropriada)</li>
<li>✅ Excluir usuário existente (valida mensagem de sucesso)</li>
<li>✅ [Negativo] Excluir usuário já excluído (valida mensagem de erro)</li>
</ul>
<hr>
<h2>🔄 <strong>CI/CD com GitHub Actions</strong></h2>
<p>O pipeline de **CI/CD** do projeto está configurado para executar nos seguintes momentos:

✅ **A cada 1 hora** *(para monitoramento contínuo da API)*  
✅ **Sempre que houver um push na branch `main`** *(validação contínua do código)*  
✅ **Sempre que um pull request for aberto para `main`** *(garantindo qualidade antes do merge)*  
✅ **Manual, via GitHub Actions** *(para execução sob demanda)*  </p>
<p><strong>Artefatos disponíveis após cada execução:</strong></p>
<ul>
<li>Relatório HTML (<code>report.html</code>)</li>
<li>Relatório XML JUnit (<code>newman-report.xml</code>)</li>
</ul>
<hr>
<h2>📊 <strong>Interpretando Relatórios</strong></h2>
<ul>
<li><strong>HTML</strong> (<code>report.html</code>): Visual intuitivo, ideal para gestores e equipes.</li>
<li><strong>JUnit/XML</strong> (<code>newman-report.xml</code>): Integrável com ferramentas externas (GitLab, Jenkins, etc.).</li>
</ul>
<hr>
<h2>📌 <strong>Links Úteis</strong></h2>
<ul>
<li><a rel="noopener" target="_new" href="https://serverest.dev/#/">ServeRest - Documentação Oficial</a></li>
<li><a rel="noopener" target="_new" href="https://www.postman.com/">Postman</a></li>
<li><a rel="noopener" target="_new" href="https://www.npmjs.com/package/newman">Newman</a></li>
<li><a rel="noopener" target="_new" href="https://github.com/features/actions">GitHub Actions</a></li>
</ul>
<hr>
<h2>🙋‍♂️ <strong>Autor</strong></h2>
<p><strong>Joab Cruz</strong></p>
<ul>
<li>GitHub: <a rel="noopener" target="_new" href="https://github.com/joab102011">joab102011</a></li>
<li>Email: <a rel="noopener">joab102011@hotmail.com</a></li>
</ul>
</body>
</html>
