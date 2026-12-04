# Questões da Prova P4

## Questões subjetivas

## Fundamentos e integração

### 1. Percurso dos dados

Considere a consulta de um registro pelo identificador:

```php
$route->group("/records");
$route->get("/{recordId}", "Records:show");
$route->group(null);
```

Descreva o percurso dos dados desde a interação no frontend até a exibição dos detalhes. Inclua o método e caminho HTTP (protocolo usado para a comunicação entre cliente e servidor), o Router (componente que associa a URL à ação do servidor), o Controller (camada que coordena a requisição), o Model (camada de dados e persistência), a resposta JSON e o tratamento no JavaScript.

// RESPOSTA: O processo começa quando o usuário interage com o frontend, por exemplo, clicando em um registro para visualizar seus detalhes. 

1. O JavaScript realiza uma requisição HTTP GET para /api/records/6.
2. O Router recebe a requisição e identifica que ela pertence ao grupo /records, com o parâmetro recordId.
3. O Router encaminha a requisição para o método show do Controller Records.
4. Controller recebe o identificador e solicita ao Model que busque o registro no banco de dados.
5. O Model realiza a consulta e retorna os dados encontrados.
6. O Controller organiza a resposta em JSON e envia ao frontend.
7. O JavaScript recebe o JSON, acessa a propriedade data e atualiza a interface, exibindo os detalhes do registro.

### 2. Requisição assíncrona e estados da interface

Escreva uma função JavaScript assíncrona (que pode aguardar operações sem bloquear a interface) ou pseudocódigo equivalente para buscar `GET /api/records` e renderizar a lista. Considere que a resposta contém uma lista na propriedade `data`. A solução deve prever:

- estado de carregamento;
- verificação de falha HTTP ou de rede;
- leitura do JSON e acesso à lista em `data`;
- estado de lista vazia e atualização da interface em caso de sucesso.

//RESPOSTA: 
async function loadRecords() {
    try {
        state.loading = true;
        renderLoading();

        const response = await fetch("/api/records");

        if (!response.ok) {
            throw new Error("Erro ao buscar registros");
        }

        const result = await response.json();

        if (!Array.isArray(result.data)) {
            throw new Error("Resposta inválida");
        }

        state.records = result.data;

        if (state.records.length === 0) {
            renderEmpty();
        } else {
            renderRecords();
        }

    } catch (error) {
        renderError("Não foi possível carregar os registros.");
    } finally {
        state.loading = false;
    }
}

### 3. Contrato do endpoint

Considere um Controller PHP (componente que processa a requisição) que cria um registro, verifica autenticação e valida os campos recebidos:

```php
if (!$this->authToken($requiredRoleId)) {
    $this->call(401, "unauthorized", "Não autenticado", "error")->back();
    return;
}

if (empty($data["title"]) || empty($data["description"])) {
    $this->call(400, "bad_request", "Campos obrigatórios", "error")->back();
    return;
}

$this->call(201, "created", "Registro criado", "success")->back($response);
```

Indique:

1. quais campos principais o frontend deve enviar; RESPOSTA: title e description
2. qual método HTTP e caminho de endpoint são adequados; --RESPOSTA:POST/api/records
3. qual status de sucesso é esperado na criação; --RESPOSTA: 201 created
4. o que representam os status `400` e `401` mostrados no código. 
--RESPOSTA: 400- os dados enviados estão incorretos ou faltam campos obrigatórios. 
401- o usuário não está autenticado ou o token é inválido.

### 4. Diagnóstico de erro no consumo da API

Uma chamada com `fetch` (função do navegador para fazer requisições HTTP) executa o código abaixo. Quando a API responde com erro, a interface tenta executar `forEach` (método que percorre os itens de uma lista) e apresenta uma mensagem genérica:

```javascript
const response = await fetch(url);
const result = await response.json();
result.data.forEach(renderRecord);
```

Explique por que esse código pode falhar mesmo que `response.json()` funcione. Indique duas verificações ou tratamentos que tornariam o fluxo mais robusto. 

--RESPOSTA: O problema é que response.json() apenas converte o corpo da resposta para um objeto JavaScript. Isso não significa que a requisição teve sucesso. Quando a API retorna um erro, ela pode não enviar a propriedade data. Assim, result.data.forEach() tenta percorrer algo que não existe. 
Duas melhorias:
1. Verificar response.ok antes de tratar a resposta como sucesso.
2. Verificar se result.data existe e se é um array usando Array.isArray().

### 5. Cliente HTTP reutilizável

Uma aplicação tem uma classe base `HttpClientBase` (cliente reutilizável que centraliza a comunicação HTTP) com o método `get(endpoint, params)`. Escreva um método `findById(recordId)` de um serviço de domínio que use esse método para chamar `/records/:recordId`. Descreva o caminho final para `recordId = 6` e explique por que a chamada deve ficar no serviço, e não espalhada pelo código da tela.

--RESPOSTA:

async findById(recordId) {
    return this.get("/records/:recordId", { recordId });
}

Para recordId = 6, o caminho final será:

/api/records/6

A chamada deve ficar no serviço porque ele centraliza a comunicação com a API. Isso evita repetir requisições nas telas e facilita a manutenção e a reutilização do código.
### 6. Autenticação e autorização

Descreva o fluxo de uma operação protegida no frontend: obtenção do JWT (token assinado que representa informações de autenticação) após o login, armazenamento/recuperação da sessão e envio do token no cabeçalho `Authorization` com o esquema `Bearer` (indica que o portador apresenta o token como credencial). Explique também por que um bloqueio de tela no frontend não substitui a validação do token e do perfil no backend. Diferencie `401` (não autenticado) de `403` (autenticado, mas sem permissão).

1. O usuário realiza o login informando suas credenciais.
2. O backend verifica os dados e retorna um JWT.
3. O frontend armazena o token na sessão, conforme a estratégia de segurança da aplicação.
4. Quando precisa acessar uma rota protegida, recupera o token.
5. Envia o token no cabeçalho:

Authorization: Bearer token 

6. O backend valida o token e verifica se o perfil possui permissão para executar a operação.

Um bloqueio no frontend não é suficiente porque o usuário pode tentar acessar a API diretamente, sem passar pela tela.

Diferença:
- 401: usuário não autenticado ou token inválido.
- 403: usuário autenticado, mas sem permissão para realizar a operação.

### 7. Planejamento de CRUD

Considere a entidade principal do SaaS da sua equipe. Descreva como o frontend realizaria o CRUD (Create, Read, Update, Delete: criar, consultar, atualizar e excluir/inativar). Para cada operação, indique o método HTTP e onde ficam os dados necessários (rota/parâmetro ou corpo da requisição). Dê exemplos de caminhos coerentes com a entidade escolhida.

-RESPOSTA: 

Operação	Método HTTP	Endpoint	Dados
Create	POST	/api/records	Corpo: title e description
Read	GET	/api/records	Consulta a lista
Read individual	GET	/api/records/6	ID na rota
Update	PUT	/api/records/6	ID na rota e dados no corpo
Delete	DELETE	/api/records/6	ID na rota

O frontend envia as requisições ao serviço HTTP, que se comunica com a API. O backend valida os dados e realiza as operações no banco.

### 8. Dados de demonstração versus API

Considere que uma página recebe registros da API e depois permite filtrá-los localmente na memória do navegador:

```javascript
const visibleRecords = state.records.filter(record =>
    record.title.toLowerCase().includes(state.searchTerm.toLowerCase())
);
renderRecords(visibleRecords);
```

Explique quais responsabilidades permanecem no frontend mesmo quando a origem dos registros é uma API. Diferencie o filtro visual em memória da persistência de uma alteração feita pelo usuário.
RESPOSTA-- 

Mesmo utilizando dados de uma API, o frontend continua responsável por:
- Exibir os registros.
- Criar filtros e pesquisas.
- Ordenar informações.
- Atualizar a interface.
- Controlar estados de carregamento e erro.
- Validar informações antes do envio.
O filtro em memória modifica apenas quais registros aparecem na tela. Ele não altera os dados salvos no banco.

Para persistir uma alteração, o frontend precisa enviar uma requisição à API, como PUT ou POST, e o backend precisa atualizar o banco de dados.

### 9. CORS, rota e diagnóstico

Uma tela aberta no navegador não consegue carregar dados da API. Descreva uma sequência de verificações usando o console e a aba Network (ferramenta do navegador que exibe requisições e respostas) para diferenciar:

- erro de CORS (política do navegador para requisições entre origens diferentes) ou de preflight (requisição preliminar `OPTIONS` para verificar se a chamada será permitida);
- URL ou rota inexistente;
- erro interno do backend.
--RESPOSTA 

A primeira etapa é abrir o console do navegador e a aba Network.

Erro de CORS ou preflight:
- Verificar se aparece uma requisição OPTIONS.
- Conferir se a resposta possui os cabeçalhos Access-Control-Allow-Origin, Access-Control-Allow-Methods e Access-Control-Allow-Headers.
- Uma mensagem de bloqueio CORS no console também é uma evidência.
URL ou rota inexistente:
- Verificar a URL solicitada.
- Conferir se o método HTTP está correto.
- Um status 404 Not Found indica que a rota ou recurso não foi encontrado.
Erro interno do backend:
- Verificar se a requisição chegou ao servidor.
- Procurar um status 500 Internal Server Error.
- Conferir a resposta e os logs do PHP para identificar o problema.

Indique pelo menos uma evidência que você procuraria em cada caso.

### 10. Renderização segura e experiência do usuário

Os campos `title` e `description` vêm da API e serão exibidos no DOM (estrutura de elementos da página manipulada por JavaScript). Explique o risco de inserir esses valores diretamente em `innerHTML` (que interpreta o conteúdo como marcação HTML) e proponha uma forma mais segura de renderizar o texto. Cite também dois estados ou recursos de acessibilidade/usabilidade, como `aria-live` (região que anuncia atualizações a tecnologias assistivas).

---REPOSTA: 
Inserir diretamente dados da API usando innerHTML pode permitir ataques XSS, pois o navegador interpreta o conteúdo como HTML e pode executar códigos maliciosos.

Uma forma mais segura é utilizar textContent:

const paragraph = document.createElement("p");
paragraph.textContent = record.title;

## Novas questões com análise de código

### 11. Inicialização de uma lista a partir da API

Considere uma inicialização que atualmente usa dados locais (mock: valores de demonstração que não são carregados do servidor):

```javascript
function initialize() {
    state.records = localRecords.map(data => new Record(data));
    renderFilters();
    renderRecords();
}
```

Explique como adaptar essa inicialização para carregar registros de um endpoint (caminho da API que oferece uma operação) HTTP. Apresente uma versão em JavaScript ou pseudocódigo que preserve a criação de instâncias `Record` e trate carregamento, resposta inválida, falha de rede e lista vazia.

--RESPOSTA: 
É necessário substituir os dados locais (localRecords) por uma requisição HTTP.

async function initialize() {
    state.loading = true;
    renderLoading();

    try {
        const response = await fetch("/api/records");

        if (!response.ok) {
            throw new Error("Erro na requisição");
        }

        const result = await response.json();

        if (!Array.isArray(result.data)) {
            throw new Error("Dados inválidos");
        }

        state.records = result.data.map(data => new Record(data));

        renderFilters();

        if (state.records.length === 0) {
            renderEmpty();
        } else {
            renderRecords();
        }

    } catch (error) {
        renderError("Falha ao carregar os registros.");
    } finally {
        state.loading = false;
    }
}

### 12. Identificando divergência entre rota e cliente

O backend de uma aplicação registra a rota desta forma, dentro do grupo `/records`:

```php
$route->get("/{recordId}", "Records:findById");
```

O cliente JavaScript foi escrito assim:

```javascript
async findById(recordId) {
    return this.get("/records/items/:recordId", { recordId });
}
```

Identifique a divergência entre o caminho esperado pelo backend e o caminho produzido pelo cliente. Reescreva o método para que uma chamada com `recordId = 6` atinja a rota registrada. O parâmetro de caminho é um valor inserido na URL no lugar de um marcador entre chaves.


--RESPOSTA: 

O backend espera:

/api/records/{recordId}

Mas o cliente está enviando:

/api/records/items/:recordId

O problema é a palavra items, que não existe na rota do backend.

async findById(recordId) {
    return this.get("/records/:recordId", { recordId });
}


### 13. Validação e respostas do controller

Analise este trecho simplificado de um controller PHP:

```php
if (!$this->authToken($requiredRoleId)) {
    $this->call(401, "unauthorized", "Token ausente ou inválido", "error")->back();
    return;
}

if (empty($data["title"]) || empty($data["description"])) {
    $this->call(400, "bad_request", "Campos obrigatórios", "error")->back();
    return;
}

// Persistência concluída com sucesso.
$this->call(201, "created", "Registro criado", "success")->back($response);
```

Explique os três caminhos possíveis mostrados no código. Para cada status (`401`, `400` e `201`), descreva o que o frontend deve comunicar ou fazer. Por que o `return` após uma resposta de erro é importante?
--RESPOSTA

O código apresenta três caminhos:
- 401 Unauthorized: o token está ausente ou é inválido. O frontend deve informar que o usuário precisa realizar o login novamente.
- 400 Bad Request: os campos title ou description estão faltando. O frontend deve solicitar que o usuário preencha os campos.
- 201 Created: o registro foi criado com sucesso. O frontend pode apresentar uma mensagem de confirmação e atualizar a lista.
O return é importante porque interrompe a execução do método após uma resposta de erro. Assim, o sistema não continua executando a operação de cadastro indevidamente.

### 14. Corpo JSON ou `FormData`

Considere este método do cliente HTTP:

```javascript
async post(endpoint, data = {}) {
    return this.#fetchWithConfig(endpoint, {
        method: "POST",
        body: JSON.stringify(data)
    });
}
```

//RESPOSTA

O JSON.stringify(data) transforma um objeto JavaScript em texto no formato JSON, permitindo que ele seja enviado no corpo da requisição.

O cabeçalho necessário é:
``"Content-Type": "application/json"`´

Já o FormData é utilizado principalmente para enviar arquivos, como imagens.

Nesse caso, o navegador deve definir automaticamente o cabeçalho Content-Type: multipart/form-data e o boundary, que separa as partes do conteúdo enviado.

Se definirmos esse cabeçalho manualmente, podemos impedir que o navegador configure o boundary corretamente.

Explique por que o objeto é convertido com `JSON.stringify` (serialização de um valor JavaScript para texto JSON). Que cabeçalho deve acompanhar esse corpo JSON? Compare com o envio de `FormData` (estrutura do navegador para campos e arquivos) e explique por que, nesse segundo caso, o código normalmente deixa o navegador definir o cabeçalho `Content-Type` e o boundary (delimitador das partes do multipart).

### 15. Corrigindo o acesso ao envelope JSON

A API de um sistema retorna:

```json
{
  "code": 200,
  "type": "success",
  "status": "success",
  "message": "Lista de registros",
  "data": [
    { "id": 16, "title": "Primeiro registro", "description": "Descrição." }
  ]
}
```

O frontend usa este código:

```javascript
const result = await response.json();
result.records.forEach(record => renderRecord(record));
```

Explique por que o acesso provavelmente falha e reescreva o trecho para iterar sobre a lista correta recebida em `data`, verificando também que a propriedade usada é um array (lista em JavaScript).

--RESPOSTA: 
O erro acontece porque a resposta possui a propriedade data, e não records.

Código corrigido:
const result = await response.json();

if (Array.isArray(result.data)) {
    result.data.forEach(record => renderRecord(record));
}
O Array.isArray() verifica se data realmente é uma lista antes de executar o forEach().

### 16. Rastreamento de URL com parâmetros

O cliente base substitui marcadores de caminho por valores recebidos em `params`:

```javascript
let url = `${this.#baseUrl}${endpoint}`;
for (const [key, value] of Object.entries(params)) {
    if (url.includes(`/:${key}`)) {
        url = url.replace(`:${key}`, value);
    }
}
```

Um serviço de registros chama:

```javascript
this.get("/records/page/:page/size/:per_page", {
    page: 2,
    per_page: 10
});
```

Considerando uma base `/api`, escreva a URL de caminho resultante e explique como a substituição de parâmetros de caminho (valores inseridos no segmento da URL) se diferencia de parâmetros de consulta (pares chave/valor após `?`).

//RESPOSTA: 
/api/records/page/2/size/10

A diferença é:
- Parâmetros de caminho: fazem parte da própria URL, como /records/6.
- Parâmetros de consulta: aparecem depois de ?, como /records?page=2&per_page=10.

### 17. Autorização por perfil

Um controller pode restringir uma ação a um perfil exigido:

```php
if (!$this->authToken($requiredRoleId)) {
    $this->call(401, "unauthorized", "Não autorizado", "error")->back();
    return;
}
```

O frontend envia o token assim:

```javascript
this.#defaultHeaders["Authorization"] = `Bearer ${token}`;
```

Explique a função do cabeçalho `Authorization`, como o backend pode usar o perfil esperado para autorizar a operação e por que a API precisa validar o token mesmo que a tela correspondente esteja protegida por um guard JavaScript.

//RESPOSTA

O cabeçalho Authorization envia as credenciais utilizadas para autenticar o usuário.

Exemplo:
Authorization: Bearer token

O backend recebe o token, verifica sua validade e identifica o usuário e seu perfil. Depois, compara o perfil com a permissão exigida pela operação.

Mesmo que exista um guard JavaScript protegendo a tela, o backend precisa validar o token porque as requisições podem ser realizadas diretamente por outras ferramentas, sem utilizar a interface.

### 18. Análise do preflight CORS

O ponto de entrada PHP de uma API pode possuir um tratamento semelhante a este:

```php
header("Access-Control-Allow-Origin: *");
header("Access-Control-Allow-Headers: *");
header("Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS");

if ($_SERVER["REQUEST_METHOD"] === "OPTIONS") {
    http_response_code(200);
    exit();
}
```

//RESPSOTA
O navegador pode enviar uma requisição OPTIONS antes da requisição principal para verificar se o servidor permite a comunicação entre origens diferentes.

O bloco:
if ($_SERVER["REQUEST_METHOD"] === "OPTIONS") {
    http_response_code(200);
    exit();
}

Identifica a requisição preliminar, responde com status 200 e encerra sua execução, permitindo que o navegador avalie as permissões CORS antes de enviar a requisição principal.
Na aba Network, devemos verificar:
1. Se a requisição OPTIONS recebeu uma resposta bem-sucedida.
2. Se a resposta possui os cabeçalhos Access-Control-Allow-Origin, Access-Control-Allow-Methods e Access-Control-Allow-Headers adequados.

Explique por que um navegador pode enviar `OPTIONS` antes da requisição principal e qual é a função do bloco condicional. Cite duas informações que você verificaria na aba Network ao investigar uma falha de CORS.

### 19. Tratamento de erro JSON no cliente HTTP

Analise esta ordem de operações:

```javascript
const contentType = response.headers.get("content-type");
if (contentType && contentType.includes("application/json")) {
    return await response.json();
}

if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
}
```

Se uma resposta `400` tiver `Content-Type: application/json`, qual problema pode ocorrer com a ordem atual? Reorganize ou complemente o tratamento para que a aplicação possa reconhecer o status de erro e, quando possível, continuar tendo acesso ao corpo JSON com a mensagem retornada pela API.

//RESPOSTA: 
O problema é que o código retorna o JSON antes de verificar se a resposta HTTP foi bem-sucedida.

Assim, uma resposta 400 pode ser tratada como sucesso.

Uma solução:
const contentType = response.headers.get("content-type");

let result = null;

if (contentType && contentType.includes("application/json")) {
    result = await response.json();
}

if (!response.ok) {
    throw new Error(result?.message || "Erro na requisição");
}

return result;

Dessa forma, o sistema lê o JSON, verifica o status HTTP e utiliza a mensagem de erro retornada pela API.

### 20. Renderização e estados do DOM

Um elemento de interface é criado a partir de dados enviados pelo backend:

```javascript
function renderRecord(record, list) {
    const item = document.createElement("article");
    item.innerHTML = `<p>${record.title}</p><p>${record.description}</p>`;
    list.appendChild(item);
}
```

Reescreva a função para inserir `title` e `description` como texto, sem interpretá-los como HTML. Em seguida, descreva como a tela deveria comunicar os estados de carregamento, lista vazia e erro de requisição; cite um recurso de acessibilidade apropriado para mensagens de estado.

//RESPOSTA: 

function renderRecord(record, list) {
    const item = document.createElement("article");

    const title = document.createElement("p");
    title.textContent = record.title;

    const description = document.createElement("p");
    description.textContent = record.description;

    item.appendChild(title);
    item.appendChild(description);

    list.appendChild(item);
}

A propriedade textContent insere os valores como texto, sem interpretá-los como HTML.

A tela deve apresentar:
- Carregamento: mensagem informando que os dados estão sendo buscados.
- Lista vazia: mensagem informando que nenhum registro foi encontrado.
- Erro: mensagem informando que não foi possível carregar os dados.
Um recurso de acessibilidade adequado é o aria-live, que permite anunciar mudanças de estado aos leitores de tela.


---

## Questões gerais sobre o TFD e o projeto didático

### 21. Problema, público-alvo e escopo

Escolha a proposta de sistema da sua equipe. Descreva o problema real que ela pretende resolver, a área de atuação e pelo menos dois perfis de usuário. Para cada perfil, cite uma necessidade e uma funcionalidade que o sistema deve oferecer. Explique como essa análise ajuda a evitar funcionalidades sem relação com o objetivo do projeto. SaaS é um sistema disponibilizado como serviço pela Web, geralmente com acesso por conta de usuário.

Considerando um SaaS de gerenciamento de registros, o problema é a dificuldade de organizar, consultar e atualizar informações manualmente.

Área de atuação: gerenciamento de informações.

Perfis de usuários:
1. Administrador:
   - Necessidade: controlar os registros e usuários.
   - Funcionalidade: cadastrar, editar e excluir registros.
2. Usuário comum:
   - Necessidade: consultar informações.
   - Funcionalidade: visualizar e pesquisar registros.
3. Profissional:
   - Necessidade: atualizar informações relacionadas ao seu trabalho.
   - Funcionalidade: cadastrar e editar registros autorizados.
Essa análise ajuda a manter o sistema focado no problema real, evitando funcionalidades desnecessárias.

### 22. Divisão das áreas do sistema

Usando o TFD, proponha uma divisão entre área pública (acessível sem login), área de aplicação (para usuários cadastrados) e área administrativa (para perfis de gestão) para o sistema da sua equipe. Para cada área, indique quem pode acessá-la, quais informações ou operações ela deve oferecer e quais funcionalidades precisam de autenticação.

Área pública:
- Acessível sem login.
- Apresenta informações sobre o sistema.
- Pode conter página inicial, descrição e formulário de contato.
Área de aplicação:
- Acessível aos usuários cadastrados.
- Permite consultar, cadastrar e atualizar informações conforme as permissões.
- Exige autenticação.
Área administrativa:
- Acessível apenas aos administradores.
- Permite gerenciar usuários, registros e permissões.
- Exige autenticação e autorização por perfil.

### 23. Entidades e relacionamentos

Escolha a entidade principal do seu sistema e duas entidades relacionadas. Explique o propósito de cada entidade, indique os principais atributos e descreva a cardinalidade (quantidade de ocorrências que podem se relacionar, como 1:N) dos relacionamentos. Em seguida, cite uma operação CRUD necessária para cada entidade e explique como o modelo de dados apoia essas operações.

Considerando um sistema de gerenciamento de registros:

Entidade 1 – Registro
- Atributos: id, title, description, active.
- Finalidade: armazenar as informações principais.
- CRUD: cadastrar registros.
Entidade 2 – Usuário
- Atributos: id, name, email, password.
- Finalidade: armazenar os usuários do sistema.
- CRUD: cadastrar usuários.
Entidade 3 – Imagem
- Atributos: id, record_id, filename, path.
- Finalidade: armazenar informações das imagens associadas aos registros.
- CRUD: adicionar imagens.
Relacionamentos:
- Usuário 1:N Registro: um usuário pode criar vários registros.
- Registro 1:N Imagem: um registro pode possuir várias imagens.
As chaves estrangeiras permitem relacionar as informações e realizar as operações CRUD corretamente.
### 24. Aplicação do MVC a uma funcionalidade

Considere a funcionalidade de cadastrar a entidade principal do SaaS da sua equipe, usando uma rota genérica como `POST /api/records`. Descreva o percurso da solicitação e separe as responsabilidades do Router, Controller, Model, banco de dados, serviço HTTP JavaScript e interface. Relacione o exemplo à entidade e aos termos de domínio escolhidos pela equipe. MVC (Model–View–Controller) é o padrão que separa os dados, a interface e o controle das requisições.


Considerando o cadastro de um registro:
1. Interface: o usuário preenche o formulário com título e descrição.
2. Serviço HTTP JavaScript: envia uma requisição POST /api/records com os dados.
3. Router: identifica a rota e encaminha a requisição.
4. Controller: recebe os dados, verifica autenticação e valida os campos.
5. Model: realiza a operação de inserção.
6. Banco de dados: armazena o registro.
7. Controller: retorna uma resposta JSON com status 201 Created.
8. Frontend: interpreta a resposta e atualiza a interface.
Cada camada possui uma responsabilidade, facilitando a organização e a manutenção do sistema.

### 25. Perfis e autorização no projeto

Defina três perfis apropriados ao SaaS da sua equipe (por exemplo, administrador, profissional e cliente). Escolha uma operação que cada perfil poderia executar e explique como o sistema deve impedir que um usuário acesse operações ou dados fora de sua permissão. Diferencie o bloqueio de navegação no frontend da autorização efetiva no backend.

--RESPOSTA: 
Três perfis possíveis:
- Administrador: pode cadastrar, editar e excluir usuários e registros.
- Profissional: pode cadastrar e atualizar registros relacionados ao seu trabalho.
- Cliente: pode consultar suas próprias informações.
O backend deve verificar o token e as permissões antes de executar cada operação.

O frontend pode esconder botões e bloquear a navegação, mas isso não substitui a autorização no backend, que é responsável por garantir a segurança.

### 26. Uma API para web e aplicativo móvel

O TFD prevê o uso do Web Service (serviço que expõe operações pela rede) pelo frontend web e por uma aplicação móvel. Explique por que os dois clientes devem consumir um contrato de API (acordo sobre caminhos, métodos, dados e respostas) documentado em vez de acessar diretamente o banco. Cite as informações que a equipe deve registrar para uma rota e explique como essa documentação reduz divergências entre clientes.

--RESPOSTA: 
O frontend web e o aplicativo móvel devem consumir a mesma API porque isso centraliza as regras de negócio, validações e acesso ao banco de dados.

A documentação de cada rota deve conter:
- Nome e descrição da operação.
- Método HTTP.
- Caminho da rota.
- Parâmetros.
- Dados esperados no corpo.
- Necessidade de autenticação.
- Permissões exigidas.
- Exemplos de respostas.
- Códigos de status HTTP.
Isso evita que os diferentes clientes utilizem caminhos, métodos ou formatos de dados incompatíveis.

### 27. Exclusão lógica e estado da interface

No SaaS da sua equipe, um registro pode ser inativado sem apagar seu histórico. Explique a diferença entre exclusão lógica (marcar como inativo, preservando o registro) e exclusão física (remover o registro do banco). Descreva como a API, a interface de consulta e a área administrativa devem refletir o estado de um registro inativo, sem comunicar ao usuário uma exclusão que não ocorreu.

--RESPOSTA: 
Exclusão lógica: o registro continua no banco de dados, mas recebe um estado de inativo.

Exclusão física: o registro é removido permanentemente do banco.

Na exclusão lógica:
- A API atualiza o campo active para false.
- A interface principal deixa de apresentar o registro como ativo.
- A área administrativa pode permitir consultar registros inativos.
- O sistema deve informar que o registro foi inativado, e não excluído permanentemente.
Isso permite preservar o histórico e recuperar informações quando necessário.

### 28. Continuidade entre integração e orientação a objetos

Considere esta separação de responsabilidades:

```javascript
class DomainEntity {
    constructor({ id = null, title = "" }) {
        this.id = id;
        this.title = title;
    }
}

class EntityService extends HttpClientBase {
    create(entity) {
        return this.post("/records", entity);
    }
}

const toastPrototype = {
    show(message) {
        console.log(message);
    }
};
const toast = Object.create(toastPrototype);
```

Explique por que uma refatoração do frontend integrado deve preservar o comportamento funcional. Identifique a responsabilidade da entidade, do serviço HTTP e do objeto baseado em protótipo (objeto que compartilha propriedades e métodos por meio de uma cadeia de herança). Cite como demonstrar que o método `show` é compartilhado entre instâncias.

const toast1 = Object.create(toastPrototype);
const toast2 = Object.create(toastPrototype);

console.log(toast1.show === toast2.show);

### 29. Dados locais, integração e evidências

Considere este carregamento de dados:

```javascript
const exampleRecords = [{ id: 1, title: "Registro de demonstração" }];

function initialize() {
    state.records = exampleRecords;
    renderRecords();
}
```

Explique por que esse trecho, por si só, não demonstra integração com o backend. Descreva como substituir a origem local por uma chamada à API e indique uma evidência que demonstraria que a funcionalidade realmente persiste (grava de forma durável) e recupera dados do servidor.
O código apresentado utiliza dados definidos diretamente no JavaScript. Portanto, não demonstra comunicação com o backend nem persistência no banco de dados.

Para integrar com a API, é necessário:
1. Fazer uma requisição HTTP para buscar os registros.
2. Interpretar a resposta JSON.
3. Atualizar o estado da aplicação.
4. Renderizar os dados na interface.
Uma evidência de integração seria cadastrar um registro pela interface, verificar que ele foi armazenado no banco e atualizar a página para confirmar que o registro continua aparecendo após ser recuperado da API.


Na galeria, um registro pode possuir várias imagens, caracterizando uma relação 1:N.

Se ocorrer uma falha na persistência, o sistema deve evitar manter arquivos sem referência no banco. Se uma imagem for removida, a API deve atualizar ou excluir seus metadados e remover o arquivo físico, respeitando as regras de autorização.


### 30. Fluxo completo de imagens

Considere o envio de uma imagem associada a um registro usando `FormData` (estrutura que empacota campos e arquivos para uma requisição multipart):

```javascript
const formData = new FormData();
formData.append("image", selectedFile);
await imageService.upload(recordId, formData);
```

Planeje para o sistema da sua equipe o fluxo de atualização de uma foto de perfil autenticada e de uma galeria 1:N (uma entidade principal relacionada a várias imagens) associada à entidade principal. Descreva as responsabilidades do frontend, serviço HTTP, Controller, classe de upload, Model, banco de dados e sistema de arquivos. Inclua autenticação/autorização, envio multipart, tratamento de falhas de persistência e o que deve acontecer ao remover uma imagem.

Considerando uma foto de perfil e uma galeria de imagens:
1. Frontend: permite selecionar uma imagem e envia o arquivo utilizando FormData.
2. Serviço HTTP: realiza a requisição multipart para a API, sem definir manualmente o Content-Type.
3. Controller: recebe a requisição, verifica autenticação, autorização e os dados enviados.
4. Classe de upload: verifica o arquivo, seu formato, tamanho e realiza o processamento do upload.
5. Sistema de arquivos: armazena fisicamente a imagem.
6. Model: registra no banco os metadados, como nome, caminho e identificador relacionado.
7. Banco de dados: mantém os dados da imagem e sua relação com o usuário ou registro.
Na foto de perfil, cada usuário deve ter autorização para alterar sua própria imagem, respeitando as permissões administrativas.

Na galeria, um registro pode possuir várias imagens, caracterizando uma relação 1:N.

Se ocorrer uma falha na persistência, o sistema deve evitar manter arquivos sem referência no banco. Se uma imagem for removida, a API deve atualizar ou excluir seus metadados e remover o arquivo físico, respeitando as regras de autorização.


## Questões objetivas

## Fundamentos e integração

### 1. Fluxo de uma requisição

Uma pessoa abre uma tela que precisa listar registros de um sistema Web. Qual alternativa representa melhor o fluxo em uma arquitetura MVC (Model–View–Controller: separação entre dados, interface e controle do fluxo) com API?

A. O JavaScript consulta diretamente o MySQL e envia o resultado ao controller PHP.

B. O navegador solicita uma página HTML ao model, que transforma a resposta em uma rota.

C. O frontend faz uma requisição HTTP; o roteador encaminha a rota ao controller; o controller coordena o acesso ao model; a API responde, normalmente em JSON; o frontend interpreta os dados e atualiza a interface.

D. O navegador chama o model PHP diretamente e recebe uma função JavaScript executável.

RESPOSTA: *C

### 2. Método HTTP para cadastro - RESOSTA: *B

Um formulário enviará os campos `title` e `description` para cadastrar um novo registro em uma API (interface que permite a comunicação entre aplicações). Qual opção é a mais adequada?

A. Enviar uma requisição `GET` para `/records`, colocando a resposta que será criada na URL.

B. Enviar uma requisição `POST` para `/records`, com os dados no corpo da requisição.

C. Enviar uma requisição `DELETE` para `/records`, com os dados no corpo, pois o servidor atualizará o cadastro.

D. Enviar uma requisição `OPTIONS` para `/records`, que executará o cadastro.


### 3. Leitura de uma resposta JSON - RESPOSTA: *A

A API responde com o envelope JSON (estrutura padronizada que agrupa os dados e informações da resposta) abaixo, no qual `data` contém uma lista de registros:

```json
{
  "code": 200,
  "type": "success",
  "status": "success",
  "message": "Lista de registros",
  "data": [{ "title": "Primeiro registro", "description": "..." }]
}
```

Qual trecho acessa corretamente cada registro depois de chamar `response.json()` e armazenar o resultado em `result`?

A. `result.data.forEach(record => console.log(record.title));`

B. `result.json.data.forEach(record => console.log(record.title));`

C. `response.data.forEach(record => console.log(record.title));`

D. `JSON.parse(result.data).forEach(record => console.log(record.title));`

### 4. Tratamento de respostas HTTP - RESPOSTA: *D

Ao usar `fetch`, a API responde com status `404` e um corpo JSON de erro. Qual afirmação está correta? `Promise` é o objeto que representa o resultado futuro de uma operação assíncrona.

A. A Promise de `fetch` sempre é rejeitada automaticamente para qualquer status `4xx` ou `5xx`.

B. O navegador converte automaticamente o corpo JSON de erro em uma exceção PHP.

C. O frontend deve considerar qualquer resposta recebida como sucesso, pois a conexão foi estabelecida.

D. A Promise de `fetch` pode ser resolvida mesmo com status `404`; o frontend deve verificar `response.ok` ou `response.status` e tratar a resposta de erro.

### 5. Rota com parâmetro - RESPOSTA *B

Observe este registro simplificado de rota. O Router (componente que associa caminhos e métodos HTTP aos controllers) agrupa rotas sob um prefixo:

```php
$route->group("/records");
$route->get("/{recordId}", "Records:findById");
$route->group(null);
```

Considerando que a base da API termina em `/api`, qual caminho corresponde à consulta do registro de identificador `6`?

A. `/api/6/records`

B. `/api/records/6`

C. `/api/records/{recordId}=6`

D. `/api/records?GET=6`

### 6. Códigos de status - RESPOSTA *A

Uma chamada a uma rota protegida é feita sem token de autenticação. Qual status HTTP é mais adequado para indicar que a requisição não está autenticada?

A. `401 Unauthorized`.

B. `201 Created`.

C. `404 Not Found`.

D. `500 Internal Server Error`.

### 7. Envio de token - RESPOSTA *D

Como uma chamada protegida deve enviar um token JWT (token assinado que representa informações de autenticação) ao backend?

A. Como parâmetro de caminho, por exemplo, `/api/records/{token}`.

B. No HTML da tela, dentro de um atributo `style`.

C. No corpo de toda requisição `GET`, sem cabeçalho HTTP.

D. No cabeçalho `Authorization`, usando o esquema `Bearer`, enquanto o backend valida o token e as permissões.

### 8. CORS e preflight - RESPOSTA *C

O frontend e a API estão em origens diferentes. CORS (política do navegador para controlar requisições entre origens diferentes) pode exigir um preflight (requisição preliminar `OPTIONS` que verifica se a chamada principal é permitida) antes da requisição principal. Qual é a finalidade mais provável dessa chamada?

A. Executar o cadastro antes de enviar o `POST`.

B. Consultar o banco de dados para testar se a tabela existe.

C. Verificar, por meio do mecanismo CORS, se a origem, o método e os cabeçalhos da requisição principal são permitidos pelo servidor.

D. Converter automaticamente uma resposta JSON em HTML.

### 9. Dados locais e integração - RESPOSTA *A

Considere os dados definidos diretamente no JavaScript:

```javascript
const records = [
    { id: 1, title: "Primeiro registro" },
    { id: 2, title: "Segundo registro" }
];
```

Qual afirmação descreve corretamente a origem desses dados e o que seria necessário para carregá-los de uma API? Dados mockados (valores fictícios ou locais usados para demonstração e teste) não são, por si só, dados recebidos do servidor.

A. São dados locais; para carregá-los da API, o frontend deve fazer uma requisição, tratar a resposta e atualizar o estado/interface.

B. São necessariamente tabelas MySQL, pois cada objeto contém um `id`.

C. São rotas REST executadas quando o usuário abre a tela.

D. São respostas JSON que o browser busca automaticamente ao encontrar a variável `records`.

### 10. JSON e JavaScript - RESPOSTA *C

Qual alternativa diferencia corretamente JSON de JavaScript em uma integração com API?

A. JSON é uma linguagem que executa eventos de clique no navegador.

B. `response.json()` envia automaticamente uma requisição `POST` ao backend.

C. JSON é um formato de dados; `response.json()` lê o corpo da resposta e o converte em um valor JavaScript, como um objeto ou array.

D. Todo objeto JavaScript é, sem conversão, um documento JSON válido transmitido pela rede.

---

## Novas questões com análise de código

### 11. Interpretando o retorno de `fetch` --RESPOSTA *A

Considere o trecho. `response.json()` converte o corpo JSON da resposta para um valor JavaScript:

```javascript
const response = await fetch(url);
const result = await response.json();
console.log(result.data);
```

O que a variável `result` representa após a execução bem-sucedida de `response.json()`?

A. O objeto JavaScript convertido do corpo JSON da resposta HTTP.

B. O código de status HTTP, como `200` ou `404`.

C. O elemento HTML que originou a requisição.

D. Uma nova requisição enviada pelo servidor ao navegador.

### 12. Compatibilidade entre rota e cliente --RESPOSTA *A

O backend registra a rota:

```php
$route->group("/records");
$route->get("/{recordId}", "Records:findById");
$route->group(null);
```

O frontend chama o serviço assim:

```javascript
this.get("/records/items/:recordId", { recordId });
```

Qual ajuste no cliente faz a chamada corresponder à rota do backend?

A. `this.get("/records/:recordId", { recordId });`

B. `this.get("/items/records/:recordId", { recordId });`

C. `this.get("/records", { recordId });`

D. `this.get("/records/:id", { recordId });`

### 13. Substituição de parâmetro no cliente HTTP --RESPOSTA *C

Um serviço de registros usa o método abaixo:

```javascript
async findById(id) {
    return this.get("/records/:record_id", {
        record_id: id
    });
}
```

Se `id` valer `42`, qual URL de caminho deve ser solicitada depois de substituir o marcador `:record_id`?

A. `/records?id=42`

B. `/records/:record_id/42`

C. `/records/42`

D. `/records/{id}`

### 14. Código de sucesso no cadastro -- RESPOSTA *B

Analise o final do método `insert` de um controller PHP genérico:

```php
if (!$record->insert()) {
    $this->call(500, "internal_server_error", "Falha", "error")->back();
    return;
}

$this->call(201, "success", "Registro criado", "success")
    ->back($response);
```

Qual status HTTP será usado quando a inserção terminar com sucesso?

A. `200 OK`.

B. `201 Created`.

C. `400 Bad Request`.

D. `500 Internal Server Error`.

### 15. HTTP não-successo e `fetch` --RESPOSTA *C

Considere a consulta de um registro inexistente:

```javascript
const response = await fetch("/api/records/999");
const result = await response.json();
```

Se o servidor responder com status `404` e corpo JSON válido, qual afirmação é correta?

A. `fetch` necessariamente rejeita a Promise por causa do `404`, então `response` nunca é criado.

B. `response.json()` transforma o `404` em status `200`.

C. O trecho pode ler o JSON; ainda é necessário verificar `response.ok` ou `response.status` para identificar a falha HTTP.

D. O navegador repete automaticamente a solicitação com outro identificador.

### 16. Delegação de eventos no catálogo --RESPOSTA *A

Considere uma lista de elementos criada dinamicamente no DOM:

```javascript
recordsList.addEventListener("click", (event) => {
    const button = event.target.closest("[data-record-id]");
    if (button) {
        showRecordDetail(button.dataset.recordId);
    }
});
```

Qual técnica está sendo usada e por que ela é útil quando os elementos da lista são criados dinamicamente? Delegação de eventos é registrar o listener em um elemento ancestral para tratar eventos de seus descendentes.

A. Delegação de eventos: um listener no contêiner trata cliques em elementos internos, inclusive os criados depois.

B. Polling: o código consulta o backend repetidamente até receber todos os cards.

C. Autenticação: `dataset` valida o token do usuário.

D. Roteamento PHP: `closest()` registra uma rota REST.

### 17. `FormData` e cabeçalho `Content-Type` --RESPOSTA *A

Um cliente HTTP remove o `Content-Type` padrão quando o corpo é `FormData` (estrutura do navegador para enviar campos e arquivos). Qual é a razão principal? O boundary é o delimitador que separa cada parte do conteúdo multipart.

```javascript
if (_isFormData) {
    delete headers["Content-Type"];
}
```

A. O browser precisa definir o `Content-Type` com o `boundary` correto do `multipart/form-data`.

B. `FormData` só pode ser enviado com o método `GET`.

C. O backend PHP não aceita cabeçalhos HTTP.

D. A remoção transforma os campos em parâmetros de caminho.

### 18. Token e rota protegida --RESPOSTA *B

Analise:

```javascript
setAuthToken(token) {
    this.#defaultHeaders["Authorization"] = `Bearer ${token}`;
}
```

Qual afirmação descreve melhor a finalidade desse método em um cliente HTTP?

A. Converte o token em senha e o envia na URL.

B. Configura o cabeçalho usado pelo cliente nas requisições protegidas; o backend ainda precisa validar o token e as permissões.

C. Torna desnecessária a verificação de autenticação no PHP.

D. Converte automaticamente todas as respostas JSON em tokens JWT.

### 19. Renderização de dados recebidos --RESPOSTA *C

Um texto recebido da API é exibido assim no DOM (estrutura de elementos da página manipulada por JavaScript):

```javascript
item.innerHTML = `<p>${record.description}</p>`;
```

Qual cuidado é mais adequado ao apresentar conteúdo textual vindo da API? XSS é a execução de conteúdo malicioso injetado na página por meio de dados tratados como HTML ou script.

A. Usar `eval(record.description)` antes de atribuir o conteúdo.

B. Colocar o valor em um parâmetro da URL para o browser remover caracteres especiais.

C. Preferir criar o elemento `<p>` e definir `textContent` com `record.description`, evitando interpretar o texto como HTML.

D. Desativar a validação do backend para impedir caracteres especiais.

### 20. Dados locais ou dados da API --RESPOSTA *A

Uma classe de domínio e um serviço HTTP são definidos assim:

```javascript
class Record {
    constructor(data) {
        this.id = data.id;
        this.title = data.title;
    }
}

class RecordService extends HttpClientBase {
    create(record) {
        return this.post("/records", record);
    }
}
```

Qual alternativa descreve melhor a separação de responsabilidades nesse exemplo?

A. A entidade representa os dados do domínio e o serviço encapsula a comunicação HTTP com a API.

B. O serviço deve conter o HTML da tela e o Model PHP deve ser instanciado diretamente no browser.

C. O construtor de `Record` deve executar SQL diretamente no banco.

D. O método `create` deve manipular os elementos do DOM em vez de enviar a requisição.

---

## Questões gerais sobre o TFD e o projeto didático

### 21. Delimitação do problema do TFD -- RESPOSTA *B

Uma equipe propõe um micro SaaS (serviço de software disponibilizado pela Web, geralmente com foco e público específicos) para uma empresa ou serviço de sua escolha. Qual abordagem está mais alinhada à definição do trabalho final?

A. Escolher as tecnologias primeiro e depois inventar funcionalidades sem identificar usuários.

B. Descrever o setor e o problema real, identificar o público-alvo e definir objetivos e funcionalidades coerentes com as necessidades desse público.

C. Criar apenas uma página inicial, pois o backend pode ser planejado depois da apresentação final.

D. Reproduzir todas as telas de outro sistema, mesmo que não tenham relação com a proposta da equipe.

### 22. Áreas do sistema -- RESPOSTA *B

O TFD prevê áreas pública, de aplicação e administrativa (áreas que podem ter diferentes requisitos de autenticação e permissões). Qual distribuição de acesso está mais adequada?

A. Todas as áreas devem ser públicas, pois o frontend não pode ter login.

B. A área pública apresenta informações sem login; a área de aplicação atende usuários cadastrados; a área administrativa oferece funções de gestão a perfis autorizados.

C. A área administrativa é destinada a qualquer usuário e a área pública exige JWT.

D. A área de aplicação deve conter apenas documentos de desenvolvimento, como o README.

### 23. Perfis de acesso de um SaaS --RESPOSTA *A

Um SaaS possui perfis de administrador, profissional e cliente. Qual estratégia é mais adequada para controlar o acesso? Autorização é a verificação do que um usuário autenticado pode fazer.

A. Definir permissões por perfil no backend e verificar autorização em cada operação protegida.

B. Ocultar botões no frontend; isso torna desnecessária a validação do servidor.

C. Permitir todas as operações a qualquer usuário autenticado.

D. Guardar o perfil em um campo editável do formulário e confiar no valor enviado pelo navegador.

### 24. Responsabilidades no MVC --RESPOSTA  *B

Uma funcionalidade nova permite editar o perfil de um usuário. Qual alternativa distribui melhor as responsabilidades entre as camadas? Model representa dados e regras de persistência; View é a interface; Controller coordena a requisição e a resposta.

A. O Model atualiza o DOM e o JavaScript executa SQL diretamente no banco.

B. O Controller processa a rota, valida a requisição e coordena a resposta; o Model trata persistência e regras de dados; o frontend consome a API e atualiza a interface.

C. O Controller deve conter todo o HTML, CSS, SQL e JavaScript da funcionalidade.

D. O navegador chama o Model PHP diretamente, sem passar por rota ou Controller.

### 25. API para mais de um cliente --RESPOSTA *C

O TFD prevê que o Web Service (serviço que disponibiliza operações e dados pela rede) possa atender o frontend web e uma aplicação móvel. Qual é a principal vantagem dessa organização?

A. Cada cliente precisa implementar sua própria cópia do banco de dados.

B. O aplicativo móvel pode consultar diretamente os arquivos privados do servidor, sem autenticação.

C. Clientes diferentes podem consumir um contrato de API comum, enquanto o backend centraliza regras, validações e acesso aos dados.

D. A API elimina a necessidade de documentar métodos HTTP e formatos de resposta.

### 26. Escopo dos dados autenticados --RESPOSTA *A

Uma aplicação oferece uma rota `GET /api/me/records` para que uma pessoa consulte seus próprios registros. Qual prática protege melhor os dados? A sessão é o estado de autenticação mantido entre requisições, normalmente identificado por um token.

A. Determinar o usuário a partir da sessão/token validado no backend e retornar apenas os registros autorizados.

B. Receber um `user_id` enviado pela tela e confiar nele como prova de identidade.

C. Esconder no CSS os registros pertencentes a outros usuários.

D. Guardar a senha do usuário na URL para filtrar os registros.

### 27. Exclusão lógica de registros --RESPOSTA *B

Considere a operação de inativação, também chamada exclusão lógica (marcar um registro como inativo sem apagá-lo fisicamente):

```php
$record->setActive(false);
$record->updateById($recordId);
```

O que caracteriza essa abordagem em comparação com a exclusão física?

A. O registro é removido permanentemente do banco e não pode mais ser auditado.

B. O registro permanece armazenado com estado inativo; listagens podem filtrá-lo e a gestão pode continuar consultando-o conforme as permissões.

C. Apenas o elemento visual é removido; o estado do banco não muda.

D. A operação transforma automaticamente o registro em outra entidade.

### 28. Refatoração da Etapa 06 --RESPOSTA *C

Qual alternativa corresponde ao objetivo da etapa de JavaScript orientado a objetos do TFD, que inclui POO prototípica (reutilização de propriedades e métodos por meio de protótipos)?

A. Criar classes apenas para cumprir uma exigência, sem utilizá-las nas telas.

B. Substituir a API por dados mockados para evitar manter o CRUD.

C. Refatorar sem alterar o comportamento integrado, usando entidades e serviços HTTP com responsabilidades separadas e funcionalidades reutilizáveis baseadas em protótipos.

D. Mover toda a persistência SQL para classes JavaScript executadas no navegador.

### 29. Relacionamento para uma galeria de imagens --RESPOSTA *C

Uma entidade principal do sistema precisa ter várias imagens. Qual modelagem representa adequadamente essa relação 1:N (um registro principal relacionado a vários registros de imagem)?

A. Salvar todo o conteúdo binário de todas as imagens em uma única string JSON no registro da entidade.

B. Guardar os arquivos em `FormData` no navegador sem enviá-los à API.

C. Manter cada arquivo no sistema de arquivos e seus metadados em registros relacionados à entidade por uma chave estrangeira, validando autorização no backend.

D. Usar o nome original do arquivo como autorização para permitir a remoção.

### 30. Documentação do contrato da API --RESPOSTA *B

Uma equipe concluiu uma rota para editar uma entidade do seu sistema. O que deve constar na documentação para que o frontend web e um aplicativo móvel possam integrá-la? Contrato da API é a definição acordada de métodos, caminhos, dados e respostas entre cliente e servidor.

A. Somente uma captura de tela da interface.

B. Método HTTP, caminho, parâmetros, corpo esperado, autenticação/permissões, exemplos de resposta e códigos de status.

C. Apenas o nome do arquivo PHP que contém o Controller.

D. A senha do banco de dados e o segredo usado para assinar tokens.

