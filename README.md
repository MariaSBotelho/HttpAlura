Aqui está seu conteúdo **formatado em `.md`**, com correções e pequenos ajustes (ortografia + alguns conceitos):

---

# 🌐 Hypertext Transfer Protocol (HTTP)

## 📡 Conceito

* Cliente ↔ Servidor (existem regras para comunicação)
* **HTTP** = protocolo de comunicação
* Clientes: navegadores (ex: Chrome)
* Servidores: sites/aplicações (ex: Alura)
* Porta padrão HTTP: **80**
* **Stateless** → não guarda informações entre requisições

> Para manter estado, usamos **cookies**, sessões, etc.

---

## 🖥️ Modelo Cliente-Servidor

O navegador (cliente) envia uma **requisição HTTP** com dados (ex: login e senha), seguindo as regras do protocolo, e o servidor retorna uma **resposta**.

A requisição pode passar por intermediários (roteador, modem, etc.), o que exige **segurança na transmissão dos dados**.

---

## 🔒 HTTPS (HTTP Seguro)

* **HTTPS = HTTP + TLS (antigo SSL)**
* Camada de segurança que criptografa os dados
* Porta padrão HTTPS: **443**

### 🔑 Certificado Digital

* Garante a identidade do site
* Possui:

  * **Chave pública** (cliente/navegador)
  * **Chave privada** (servidor)

➡️ Apenas cliente e servidor conseguem ler os dados
➡️ Intermediários não conseguem acessar a informação

---

## 🌍 URL e Estrutura

Exemplo:

```
http://www.alura.com.br:443/course/introducao-html-css
```

* `http` → protocolo
* `www.alura.com.br` → domínio
* `.com` → domínio comercial
* `.br` → domínio do Brasil
* `443` → porta
* `/course/introducao-html-css` → recurso

---

## 🌐 DNS (Domain Name System)

* Traduz **nome do domínio → endereço IP**
* Exemplo:

  * `www.site.com` → `52.206.164.173`

➡️ Facilita a navegação (não precisamos decorar IP)

---

## 🔗 URI, URL e URN

* **URI** → identificador geral de recursos
* **URL** → informa onde está e como acessar
* **URN** → apenas nomeia o recurso (não diz onde está)

Exemplos:

* URL: `https://site.com`
* URN: `urn:isbn:123456789`

---

## 🍪 Cookies

* Pequenos dados no formato **chave = valor**
* Armazenam informações úteis (ex: login)

➡️ Evitam precisar logar novamente a cada requisição
➡️ Funcionam durante a sessão do usuário

⚠️ Correção: normalmente **não armazenam senha diretamente**, e sim tokens ou identificadores.

---

## 📊 Status Code (Códigos HTTP)

### 🔹 Categorias

* **2xx** → Sucesso
* **3xx** → Redirecionamento
* **4xx** → Erro do cliente
* **5xx** → Erro do servidor

### 🔹 Mais comuns

* **200 OK** → sucesso

* **201 Created** → criado com sucesso

* **204 No Content** → sucesso sem resposta

* **301 Moved Permanently** → redirecionamento permanente

* **400 Bad Request** → requisição inválida

* **401 Unauthorized** → precisa autenticar

* **403 Forbidden** → acesso negado

* **404 Not Found** → não encontrado

* **500 Internal Server Error** → erro no servidor

* **502 Bad Gateway** → erro entre servidores

* **503 Service Unavailable** → indisponível

---

## 📨 Métodos de Requisição

* **GET** → buscar dados

* **POST** → criar recurso

* **PUT** → atualizar totalmente

* **PATCH** → atualizar parcialmente

* **DELETE** → remover

* **HEAD** → igual ao GET, sem corpo

* **OPTIONS** → mostra métodos permitidos (CORS)

---

## 🧩 REST

* Padrão de comunicação entre aplicações
* Usa HTTP

Estrutura:

```
Recurso (URI) → Operações (GET, POST, PUT, DELETE) → Representação (JSON, XML, HTML)
```

---

## ⚡ HTTP/2

* Usa **TLS (na prática, na web moderna)**
* Comunicação mais eficiente
* Headers comprimidos (binário)
* **Multiplexing** → várias requisições na mesma conexão
* **Server Push** → servidor antecipa respostas

---
