# Fluxo de Trabalho QA - Zuum Wave 2

## 📊 Visão Geral - Fluxo Completo do Processo QA

```mermaid
flowchart TB
    Start([Início: Story/Feature]) --> Discovery[🔍 Discovery & Requirements<br/>Pré-Desenvolvimento<br/>BDD Scenarios]
    
    Discovery --> DoR{⚡ Definition of Ready<br/>DoR}
    DoR -->|❌ Não atende| Block1[🔴 Bloqueio<br/>Ajustes necessários]
    Block1 --> Discovery
    
    DoR -->|✅ Atende| Implementation[⚙️ Implementation<br/>Durante Desenvolvimento<br/>QA em Paralelo]
    
    Implementation --> Validation[✅ Validation<br/>Pós-Desenvolvimento<br/>Manual + E2E Automation]
    
    Validation --> Defects{🐛 Defeitos<br/>Identificados?}
    Defects -->|Sim| Severity[Classificação por Severidade]
    Severity --> Decision{Decisão}
    Decision -->|Corrigir| Implementation
    Decision -->|Aceitar Risco| DoD
    
    Defects -->|Não| DoD{⚡ Definition of Done<br/>DoD}
    DoD -->|❌ Não atende| Block2[🔴 Bloqueio<br/>Correções necessárias]
    Block2 --> Implementation
    
    DoD -->|✅ Atende| Confidence[📊 Confidence Signal<br/>Go / Go with Risk / No-Go]
    
    Confidence --> Reporting[📈 Reporting<br/>Executive Summary + Confluence]
    Reporting --> Release{🚀 Release Decision}
    Release -->|Aprovado| End([✅ Release])
    Release -->|Rejeitado| Implementation
    
    subgraph Automation[🤖 Automação E2E]
        BDD[BDD Scenarios] --> Playwright[Playwright Specs]
        Playwright --> Regression[Regression Safety Net]
    end
    
    Validation -.-> Automation
    
    style Start fill:#667eea,stroke:#764ba2,stroke-width:3px,color:#fff
    style Discovery fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style Implementation fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style Validation fill:#30e8bf,stroke:#ff8235,stroke-width:2px,color:#fff
    style DoR fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style DoD fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style Confidence fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style Reporting fill:#d299c2,stroke:#fef9d7,stroke-width:2px,color:#000
    style Release fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style End fill:#84fab0,stroke:#8fd3f4,stroke-width:3px,color:#000
    style Block1 fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style Block2 fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style Automation fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style Defects fill:#ffa726,stroke:#fb8c00,stroke-width:2px,color:#fff
    style Severity fill:#ffa726,stroke:#fb8c00,stroke-width:2px,color:#fff
    style Decision fill:#ffa726,stroke:#fb8c00,stroke-width:2px,color:#fff
```

---

## 1. Ciclo de Vida Principal do QA (Shift-Left)

```mermaid
flowchart TD
    A[Início: Story/Feature] --> B[3.1 Discovery & Requirements<br/>Pré-Desenvolvimento]
    B --> B1[QA revisa story intent<br/>e acceptance criteria]
    B1 --> B2[Identifica edge cases<br/>e dependências]
    B2 --> B3[Draft de cenários BDD<br/>alinhamento com stakeholders]
    B3 --> C{Definition of Ready<br/>DoR}
    C -->|Não atende| C1[Bloqueio: Requisitos<br/>Ambiente ou Dados indefinidos]
    C1 --> B
    C -->|Atende| D[3.2 Implementation<br/>Durante Desenvolvimento]
    D --> D1[QA opera em paralelo<br/>com desenvolvimento]
    D1 --> D2[Alinha seletores estáveis<br/>para automação]
    D2 --> D3[Valida integrações<br/>e comportamento do ambiente]
    D3 --> D4[Feedback contínuo<br/>previne ping-pong]
    D4 --> E[3.3 Validation<br/>Pós-Desenvolvimento]
    E --> E1[Execução de estratégia<br/>acordada]
    E1 --> E2{Novo/Volátil?}
    E2 -->|Sim| E3[Teste Exploratório/Manual<br/>mais rigoroso]
    E2 -->|Não| E4[Automação E2E<br/>regression safety net]
    E3 --> E5[Confidence Signal]
    E4 --> E5
    E5 --> F{Definition of Done<br/>DoD}
    F -->|Não atende| F1[Bloqueio: Issues críticas<br/>ou evidência faltando]
    F1 --> D
    F -->|Atende| G[Recomendação Estruturada]
    G --> G1[Go]
    G --> G2[Go with Risk]
    G --> G3[No-Go]
    G1 --> H[Release Decision]
    G2 --> H
    G3 --> I[Correções Necessárias]
    I --> D
    H --> J[Fim: Release]
    
    style B fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style D fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style E fill:#30e8bf,stroke:#ff8235,stroke-width:2px,color:#fff
    style C fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style F fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style G fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style J fill:#84fab0,stroke:#8fd3f4,stroke-width:3px,color:#000
    style C1 fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style F1 fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
```

## 2. Gates: Definition of Ready (DoR) e Definition of Done (DoD)

```mermaid
flowchart LR
    A[Ticket Criado] --> B{Definition of Ready<br/>DoR}
    B -->|Requisitos claros?<br/>Ambiente estável?<br/>Dados definidos?| C[✓ Pronto para QA]
    B -->|✗ Não atende| D[Bloqueio: Ajustes necessários]
    D --> A
    C --> E[Desenvolvimento + QA Paralelo]
    E --> F{Definition of Done<br/>DoD}
    F -->|Testes executados?<br/>Resultados compreendidos?<br/>Issues críticas resolvidas?<br/>Evidência registrada?| G[✓ Done]
    F -->|✗ Não atende| H[Bloqueio: Correções necessárias]
    H --> E
    G --> I[Release]
    
    style B fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style F fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style C fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
    style G fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
    style D fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style H fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style E fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style I fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
```

## 3. Gerenciamento de Defeitos

```mermaid
flowchart TD
    A[Defeito Identificado] --> B[Documentação]
    B --> B1[Passos reproduzíveis]
    B --> B2[Evidência]
    B --> B3[Comportamento esperado vs atual]
    B --> B4[Impacto]
    B1 --> C[Classificação por Severidade]
    B2 --> C
    B3 --> C
    B4 --> C
    C --> D{Severidade}
    D -->|Crítica| E[Release Blocker<br/>Alto risco de negócio]
    D -->|Alta| F[Afeta fluxos core<br/>ou integridade de dados]
    D -->|Média| G[Impacto moderado<br/>na experiência do usuário]
    D -->|Baixa| H[Impacto menor<br/>ou cosmético]
    E --> I[Decisão de Release]
    F --> I
    G --> I
    H --> I
    I --> J{Decisão}
    J -->|Corrigir| K[Desenvolvimento corrige]
    J -->|Aceitar risco| L[Documentado como<br/>risco aceito]
    K --> M[Re-teste]
    M --> N{Validado?}
    N -->|Sim| O[Fechado]
    N -->|Não| K
    L --> O
    
    style E fill:#ff6b6b,stroke:#ee5a6f,stroke-width:2px,color:#fff
    style F fill:#ffa726,stroke:#fb8c00,stroke-width:2px,color:#fff
    style G fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style H fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style B fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style C fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style I fill:#d299c2,stroke:#fef9d7,stroke-width:2px,color:#000
    style O fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
```

## 4. Estrutura de Automação (Playwright)

```mermaid
graph TB
    subgraph "BDD Scenarios"
        A[Cenários BDD<br/>Linguagem compartilhada<br/>Consultável pelo cliente]
    end
    
    subgraph "Automation Repository (QA GitHub)"
        B[Domínios de Negócio]
        B --> B1[Shipment]
        B --> B2[Pricing]
        B --> B3[User]
        B --> B4[Outros...]
        
        B1 --> C[Estrutura por Domínio]
        B2 --> C
        B3 --> C
        B4 --> C
        
        C --> D[Pages<br/>Mapeamento UI<br/>Seletores]
        C --> E[Flows<br/>Operações de negócio<br/>reutilizáveis]
        C --> F[Assertions<br/>Validações centralizadas]
        C --> G[Fixtures & Data Factories<br/>Dados de teste controlados]
        C --> H[Tests/Specs<br/>Camada fina<br/>O que validar]
        
        D --> I[Playwright Specs]
        E --> I
        F --> I
        G --> I
        H --> I
    end
    
    A -->|Promoção quando:<br/>Estável, Determinístico, ROI claro| I
    I --> J[Regression Safety Net<br/>Protege fluxos críticos]
    
    subgraph "Ownership"
        K[Unit Tests<br/>Dev-owned<br/>Validação de lógica interna]
        L[E2E Tests<br/>QA-owned<br/>Validação de jornadas completas]
    end
    
    I --> L
    
    style A fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style I fill:#30e8bf,stroke:#ff8235,stroke-width:2px,color:#fff
    style J fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
    style K fill:#d299c2,stroke:#fef9d7,stroke-width:2px,color:#000
    style L fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style B fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style C fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style D fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style E fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style F fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style G fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style H fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
```

## 5. Fluxo de Reporting e Transparência

```mermaid
flowchart TD
    A[Execução de Testes] --> B[Coleta de Resultados]
    B --> C[Análise e Síntese]
    C --> D{Camada de Visibilidade}
    D -->|Executive Summary| E[Resumo Executivo]
    E --> E1[Confidence Signal]
    E --> E2[Escopo validado]
    E --> E3[Issues chave e impacto]
    E --> E4[Próximas ações com ownership]
    D -->|Documentação Detalhada| F[Confluence]
    F --> F1[Cenários BDD]
    F --> F2[Evidências]
    F --> F3[Limitações conhecidas]
    F --> F4[Constraints de ambiente]
    F --> F5[Riscos aceitos]
    E1 --> G[Cliente/Stakeholders]
    E2 --> G
    E3 --> G
    E4 --> G
    F1 --> H[Auditabilidade<br/>Deep Dives]
    F2 --> H
    F3 --> H
    F4 --> H
    F5 --> H
    
    subgraph "Repositórios"
        I[QA GitHub<br/>Código de automação]
        J[Confluence<br/>Documentação e evidências]
    end
    
    style E fill:#d299c2,stroke:#fef9d7,stroke-width:2px,color:#000
    style F fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style G fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
    style H fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style B fill:#30e8bf,stroke:#ff8235,stroke-width:2px,color:#fff
    style C fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style D fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style I fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style J fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
```

## 6. Git Workflow Standards

```mermaid
flowchart LR
    A[Feature/Ticket] --> B[Criar Branch]
    B --> B1[Convenção de nome:<br/>feature/domain-ticket-id<br/>ou fix/domain-issue]
    B1 --> C[Desenvolvimento]
    C --> D[Commits Convencionais]
    D --> D1[feat: descrição]
    D --> D2[fix: descrição]
    D --> D3[refactor: descrição]
    D --> D4[docs: descrição]
    D1 --> E[PR Pequeno e Focado]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> E1[Single primary intent]
    E --> E2[Evidência de validação]
    E --> E3[Histórico limpo]
    E1 --> F[Review]
    E2 --> F
    E3 --> F
    F --> G{Aprovado?}
    G -->|Não| C
    G -->|Sim| H[Merge]
    H --> I[Main/Master]
    
    style B fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style E fill:#a8edea,stroke:#fed6e3,stroke-width:2px,color:#000
    style F fill:#f6d365,stroke:#fda085,stroke-width:2px,color:#000
    style H fill:#84fab0,stroke:#8fd3f4,stroke-width:2px,color:#000
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style C fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style D fill:#30e8bf,stroke:#ff8235,stroke-width:2px,color:#fff
    style I fill:#89f7fe,stroke:#66a6ff,stroke-width:2px,color:#000
```

## 7. Visão Geral: Os 4 Pilares

```mermaid
mindmap
  root((QA Process<br/>Zuum Wave 2))
    Robustness
      Princípios consistentes
      Independente de preferências
      Aplicável em releases e times
    Auditability
      Decisões rastreáveis
      Escopo documentado
      Evidências consultáveis
      Riscos explícitos
    Scalability
      Processo expansível
      Arquitetura de automação escalável
      Sem dívida técnica
      Suite confiável
    Predictability
      Confidence signal claro
      Critérios acordados
      Não subjetivo
      Baseado em evidências
```

**Nota**: O diagrama mindmap acima representa os 4 pilares fundamentais que sustentam todo o processo QA. Cada pilar é essencial para garantir qualidade, transparência e escalabilidade.

## 8. Ownership Boundaries

```mermaid
graph LR
    subgraph "Development Team"
        A[Unit Tests]
        A --> A1[Validação de lógica interna]
        A --> A2[Execução rápida]
        A --> A3[Workflow diário de engenharia]
        A --> A4[Previne regressões básicas]
        A --> A5[Suporta refatoração segura]
    end
    
    subgraph "QA Team"
        B[E2E Tests]
        B --> B1[Validação de jornadas completas]
        B --> B2[UI + APIs + Integrações]
        B --> B3[Sistema funciona como sistema]
        B --> B4[Repositório dedicado QA]
        B --> B5[Evolui independente]
    end
    
    C[Separação de Responsabilidades] --> A
    C --> B
    
    style A fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style B fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style C fill:#d299c2,stroke:#fef9d7,stroke-width:2px,color:#000
```

---

## Legenda de Cores

- 🔵 **Azul Índigo/Roxo** (`#667eea`): Início/Entrada do processo
- 🔵 **Azul Claro** (`#4facfe`): Fases de descoberta, planejamento e BDD
- 🌸 **Rosa/Coral** (`#fa709a`): Desenvolvimento, implementação e E2E Tests
- 🟢 **Verde/Água** (`#30e8bf`): Validação e automação
- 🟡 **Amarelo/Dourado** (`#f6d365`): Gates (DoR/DoD) e pontos de decisão
- 🟢 **Verde Claro** (`#84fab0`): Sucesso, conclusão e release
- 🟣 **Roxo/Rosa** (`#d299c2`): Ownership, responsabilidades e reporting
- 🔴 **Vermelho** (`#ff6b6b`): Bloqueios e riscos críticos
- 🟠 **Laranja** (`#ffa726`): Riscos médios/altos e defeitos
- 💙 **Azul Céu** (`#89f7fe`): Processos neutros e componentes técnicos

---

**Nota**: Estes diagramas representam o fluxo de trabalho descrito no documento oficial de QA Process Guidelines & Standards — Wave 2 (v1, Janeiro 2026).

