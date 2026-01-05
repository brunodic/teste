# Fluxo de Trabalho QA - Zuum Wave 2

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
    
    style B fill:#e1f5ff
    style D fill:#fff4e1
    style E fill:#e8f5e9
    style C fill:#fff9c4
    style F fill:#fff9c4
    style G fill:#f3e5f5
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
    
    style B fill:#ffeb3b
    style F fill:#ffeb3b
    style C fill:#4caf50
    style G fill:#4caf50
    style D fill:#f44336
    style H fill:#f44336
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
    
    style E fill:#f44336
    style F fill:#ff9800
    style G fill:#ffeb3b
    style H fill:#4caf50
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
    
    style A fill:#e1f5ff
    style I fill:#fff4e1
    style J fill:#e8f5e9
    style K fill:#f3e5f5
    style L fill:#f3e5f5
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
    
    style E fill:#e1f5ff
    style F fill:#fff4e1
    style G fill:#e8f5e9
    style H fill:#f3e5f5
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
    
    style B fill:#e1f5ff
    style E fill:#fff4e1
    style F fill:#ffeb3b
    style H fill:#4caf50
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
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#f3e5f5
```

---

## Legenda de Cores

- 🔵 **Azul claro**: Fases de descoberta e planejamento
- 🟡 **Amarelo**: Gates e pontos de decisão
- 🟢 **Verde**: Validação e conclusão
- 🟣 **Roxo**: Ownership e responsabilidades
- 🔴 **Vermelho**: Bloqueios e riscos críticos
- 🟠 **Laranja**: Riscos médios/altos

---

**Nota**: Estes diagramas representam o fluxo de trabalho descrito no documento oficial de QA Process Guidelines & Standards — Wave 2 (v1, Janeiro 2026).

