# LazyReact
**Backend-Agnostic Full-Stack Framework for React**

> **Status:** 🚧 Proof of Concept (Private) | **Language:** Go 1.25 | **License:** Private

Este documento serve como um **Showcase Técnico** para o projeto **LazyReact** (anteriormente PoC React No-Node), detalhando a visão, arquitetura e implementação deste framework full-stack inovador. O repositório é mantido privado deliberadamente para proteger a propriedade intelectual durante a fase de desenvolvimento do core.

---

## 🔎 Visão Geral

O **LazyReact** é um framework que desacopla o React do ecossistema Node.js, permitindo que **qualquer linguagem de backend** (Go, Rust, Python, etc.) sirva e hidrate aplicações React nativamente.

A tese central é que backends modernos são perfeitamente capazes de injetar dados e servir aplicações React sem a necessidade de uma camada intermediária de servidor Node.js (como Next.js ou Remix) para renderização ou proxying.

Esta Prova de Conceito (PoC) utiliza **Go** como backend de referência para validar a arquitetura, demonstrando uma aplicação full-stack com zero loading states iniciais, tipos compartilhados e deploy em binário único.

## 🌐 Live Demo

Veja a arquitetura em ação acessando o deploy de produção:

👉 **[Acessar Demo (Koyeb)](https://helpless-anny-lazyreact-681b542a.koyeb.app/)**

**O que observar:**
*   **Dados Dinâmicos:** A cada atualização da página (F5), o backend Go gera novos dados financeiros e de usuários aleatoriamente.
*   **Zero Loading:** Observe que **não há spinners ou skeletons**. Os dados gerados no servidor são injetados instantaneamente no React via props, renderizando a interface completa no primeiro paint.

## ⚠️ O Problema

O desenvolvimento web moderno tornou-se excessivamente complexo e dependente de Node.js:

1.  **Dual Runtime:** Equipes que usam Go/Rust/Python no backend são forçadas a manter um servidor Node.js separado apenas para servir o frontend (Next.js/Remix).
2.  **Infraestrutura Duplicada:** A necessidade de orquestrar dois serviços aumenta custos de nuvem e complexidade de CI/CD.
3.  **Latência de Rede:** Arquiteturas BFF (Backend for Frontend) introduzem hops adicionais na rede.
4.  **Silos de Desenvolvimento:** A separação física dos repositórios dificulta o compartilhamento de contratos de dados e tipos.

## 💡 A Solução LazyReact

O LazyReact propõe uma arquitetura **MVC Híbrida**:

*   **Backend Soberano:** O servidor Go (ou Python/Rust) é a única fonte da verdade. Ele gerencia o roteamento, a autenticação e a busca de dados.
*   **Props Injection:** Em vez de SSR complexo, o backend injeta as props iniciais diretamente no HTML antes de enviá-lo ao navegador.
*   **Client-Side Hydration:** O React "acorda" (hidrata) usando os dados já presentes na memória, eliminando spinners de carregamento.
*   **Build Simplificado:** O frontend é transpilado para ESM estático; o backend serve esses arquivos.

### LazyReact vs Tradicional

| Característica | Next.js / Remix | LazyReact |
| :--- | :--- | :--- |
| **Runtime de Produção** | Node.js (Obrigatório) | **Qualquer Backend** (Binário Único) |
| **Arquitetura** | JavaScript Meta-Framework | **Protocolo/SDK** |
| **Initial Load** | SSR (Renderiza HTML no server) | **Injection** (Injeta dados no HTML) |
| **Deploy** | Complexo (Vercel/Docker/Node) | **Simples** (1 Binário / Docker Scratch) |

## ✨ Features da PoC

- ✅ **Server-Side Props Injection**: Zero loading states; dados prontos no primeiro paint.
- ✅ **Type-Safe Contracts**: Estruturas Go espelhadas em Interfaces TypeScript.
- ✅ **ESM + Import Maps**: Uso de React via CDN (esm.sh) sem *node_modules* gigantes.
- ✅ **Fast Build Pipeline**: Uso do `esbuild` para transpilação em <100ms.
- ✅ **Static Assets**: Backend Go serve os arquivos JS compilados nativamente.

## 🏗 Arquitetura

### 1. Fluxo de Request/Response

```mermaid
sequenceDiagram
    participant Browser
    participant GoServer as Go Backend
    participant Controller
    participant LazySDK as LazyReact SDK

    Browser->>GoServer: GET /dashboard
    GoServer->>Controller: DashboardHandler()
    Controller->>Controller: Fetch DB/Services
    Controller->>LazySDK: Render("Dashboard", props)
    LazySDK->>LazySDK: Read template.html
    LazySDK->>LazySDK: Serialize props (JSON)
    LazySDK->>LazySDK: Inject <script> with data
    LazySDK-->>GoServer: Final HTML
    GoServer-->>Browser: HTML (Status 200)
    
    Note right of Browser: React hidrata imediatamente<br/>usando window.props
```

### 2. Build e Runtime

```mermaid
graph LR
    subgraph "Build Time"
        TSX["Views (.tsx)"] -->|esbuild| JS["Assets (.js)"]
    end

    subgraph "Run Time"
        Go[Go Server] -->|Reads| HTML[index.html]
        Go -->|Injects| Props[Data Structs]
        Go -->|Serves| JS
    end

    JS --> Browser
    HTML --> Browser
    Props --> Browser
```

### 3. Visão do Framework (Futuro)

```mermaid
graph TD
    CLI[LazyReact CLI] -->|Scaffolds| SDKs
    
    subgraph "Supported Backends"
        Go[Go SDK]
        Py[Python SDK]
        Rust[Rust SDK]
        Node[Node SDK]
    end
    
    CLI --> Go
    CLI --> Py
    CLI --> Rust
    CLI --> Node
    
    Go --> React[React Frontend]
    Py --> React
    Rust --> React
    Node --> React
```

## 🛠 Decisões Técnicas

### 1. Go como Backend (Reference Implementation)
Escolhi Go pela sua performance bruta, modelo de concorrência eficiente e capacidade de gerar binários estáticos pequenos. Isso valida a tese de "single deployment unit".

### 2. ESM & Import Maps
A decisão de não usar bundlers complexos (Webpack) e depender de módulos ES nativos via CDN (`esm.sh`) reduz drasticamente a complexidade do projeto. O navegador faz o cache de bibliotecas como React, e o nosso build só se preocupa com o código da aplicação.

### 3. esbuild
Utilizado pela velocidade extrema. O tempo de transpilação de todo o frontend é imperceptível (<100ms), proporcionando uma DX (Developer Experience) próxima de Hot Reload mesmo sem HMR complexo nesta fase.

### 4. Props Injection vs SSR
Nesta fase, optou-se por **Injection** em vez de **Server-Side Rendering (SSR)** completo.
*   **SSR** requer um runtime JS no servidor (o que quebraria a regra de "No-Node").
*   **Injection** resolve o problema de SEO e Loading State para 90% dos casos de aplicações SaaS/Dashboards, mantendo a arquitetura simples.

## 💻 Stack Tecnológica

| Camada | Tecnologia | Versão | Notas |
| :--- | :--- | :--- | :--- |
| **Backend** | Go | 1.25.5 | Gin Framework |
| **Frontend** | React | 19.2.0 | Via Import Maps |
| **Transpiler** | esbuild | Latest | Target ESM |
| **Styling** | TailwindCSS | v4 | Runtime script (PoC) |
| **Icons** | Lucide React | Latest | Via CDN |

## 👨‍💻 Destaques de Implementação

### O "Motor" de Renderização (`pkg/raw/render.go`)

A mágica acontece aqui. O backend lê o template e injeta o script de inicialização do React com as props serializadas.

```go
func Render(c *gin.Context, viewName string, props interface{}) {
    // 1. Serializa os dados do Go para JSON
    propsJson, _ := json.Marshal(props)

    // 2. Cria o script de hidratação dinâmica
    script := fmt.Sprintf(`
    <div id="root"></div>
    <script type="module">
        import React from 'react';
        import { createRoot } from 'react-dom/client';
        import View from '/assets/%s.js'; // Carrega a View correta

        const props = %s; // Injeta os dados
        const root = createRoot(document.getElementById('root'));
        root.render(React.createElement(View, props));
    </script>
    `, viewName, string(propsJson))

    // 3. Injeta no HTML e retorna
    finalHTML := strings.Replace(htmlTemplate, "{{ CONTENT }}", script, 1)
    c.String(200, finalHTML)
}
```

### Contrato Type-Safe (Go ↔ TypeScript)

Mantemos a consistência dos dados definindo estruturas espelhadas. No futuro, isso será gerado automaticamente pelo CLI.

**Backend (Go):**
```go
type DashboardProps struct {
    Revenue     RevenueStruct `json:"revenue"`
    ActiveUsers int           `json:"activeUsers"`
}
```

**Frontend (TypeScript):**
```typescript
export interface DashboardProps {
    revenue: { total: string; growth: number };
    activeUsers: number;
}
```

## 🚀 Resultados (Estimados)

Com base na execução local da PoC:

*   **Build Time:** ~80ms (Frontend) + ~1.2s (Backend Go)
*   **Cold Start:** Imediato (binário nativo) vs ~300ms+ (Node.js)
*   **Bundle Size Aplicação:** ~14KB (Gzipado)
*   **Latência de Render:** < 5ms (Go template processing)
*   **Infraestrutura:** Imagem Docker de ~20MB (Scratch + Binary) vs ~200MB+ (Node.js Alpine)

## 🔮 Roadmap Simplificado

O LazyReact está em desenvolvimento ativo.

- [x] **Fase 0:** PoC funcional com Go (Concluído)
- [ ] **Fase 1:** CLI para scaffolding e dev server
- [ ] **Fase 2:** Gerador de Tipos (Go Structs -> TS Interfaces)
- [ ] **Fase 3:** SDKs para Python (FastAPI) e Node (Express)
- [ ] **Fase 4:** Suporte a SSR via QuickJS

## 🔐 Por que Privado?

O repositório é mantido como **Shadow Repo** para proteger a inovação arquitetural enquanto a especificação do framework e os SDKs core são solidificados. A abertura do código (Open Source) está planejada para ocorrer após a estabilização da API na versão v1.0, evitando fragmentação prematura e garantindo um lançamento robusto.

