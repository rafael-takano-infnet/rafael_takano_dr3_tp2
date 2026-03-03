# DevCalc API

![CI](https://github.com/yorhadev/rafael_takano_dr3_tp1/actions/workflows/ci.yml/badge.svg)

API REST desenvolvida em Java para disponibilizar operações matemáticas simples. Esta aplicação serve como base para validação de pipelines automatizados com GitHub Actions, implementando um fluxo completo de CI/CD.

## 📋 Objetivo do Projeto

O DevCalc API foi criado para demonstrar a implementação de práticas de Integração Contínua (CI) e Entrega Contínua (CD) utilizando:
- GitHub Actions para automação de workflows
- Testes automatizados
- Build e empacotamento automatizado
- Simulação de deploy

## 🛠️ Tecnologias Utilizadas

- **Java 17** - Linguagem de programação
- **Spring Boot 3.2.2** - Framework para criação da API REST
- **Maven** - Ferramenta de build e gerenciamento de dependências
- **JUnit 5** - Framework de testes

## 📦 Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- Java JDK 17 ou superior
- Maven 3.6+ ou superior
- Git

Verificar instalação:
```bash
java -version
mvn -version
git --version
```

## 🚀 Como Executar Localmente

### 1. Clonar o repositório
```bash
git clone <repository-url>
cd rafael_takano_dr3_tp1
```

### 2. Compilar o projeto
```bash
mvn clean install
```

### 3. Executar a aplicação
```bash
mvn spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080`

### 4. Executar os testes
```bash
mvn test
```

### 5. Gerar o pacote JAR
```bash
mvn package
```

O arquivo `.jar` será gerado em `target/devcalc-api-1.0.0.jar`

## 📡 Endpoints da API

A API disponibiliza os seguintes endpoints para operações matemáticas:

### Adição
```
GET /add?a=10&b=5
Retorna: 15
```

### Subtração
```
GET /subtract?a=10&b=5
Retorna: 5
```

### Multiplicação
```
GET /multiply?a=10&b=5
Retorna: 50
```

### Divisão
```
GET /divide?a=10&b=5
Retorna: 2
```

### Exemplos de uso com curl:
```bash
curl "http://localhost:8080/add?a=10&b=5"
curl "http://localhost:8080/subtract?a=10&b=5"
curl "http://localhost:8080/multiply?a=10&b=5"
curl "http://localhost:8080/divide?a=10&b=5"
```

## 🏗️ Estrutura do Projeto

```
rafael_takano_dr3_tp1/
├── .github/
│   └── workflows/          # GitHub Actions workflows
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── devcalc/
│   │               ├── DevCalcApplication.java
│   │               ├── controller/
│   │               │   └── CalculatorController.java
│   │               └── service/
│   │                   └── CalculatorService.java
│   └── test/
│       └── java/
│           └── com/
│               └── devcalc/
│                   └── service/
│                       └── CalculatorServiceTest.java
├── evidencias/             # Screenshots e evidências do projeto
├── pom.xml                 # Configuração Maven
└── README.md               # Este arquivo
```

## 🔄 CI/CD com GitHub Actions

Este projeto implementa os seguintes workflows automatizados:

### 1. Hello Workflow (`.github/workflows/hello.yml`)
- Executa em push para `main` e em pull requests
- Valida configuração básica do pipeline

### 2. CI Workflow (`.github/workflows/ci.yml`)
- **Checkout**: Faz checkout do código
- **Build**: Compila o projeto com `mvn clean install`
- **Test**: Executa os testes automatizados
- **Package**: Gera o arquivo `.jar`
- **Deploy**: Simula deploy (mensagem de sucesso)

**Gatilhos:**
- Push para branch `main`
- Pull requests que modificam arquivos em `src/`
- Execução manual via `workflow_dispatch`

## 📸 Evidências

Todas as capturas de tela e evidências do desenvolvimento estão organizadas na pasta `evidencias/`:
- Comandos git (init, add, commit, push)
- Execução de testes
- Workflows do GitHub Actions
- Gráficos de dependência de jobs
- Execuções manuais e automáticas

## 🐛 Depuração de Pipeline

### Cenário simulado

Durante o desenvolvimento da TASK2 (Etapa 5), foi introduzido um erro intencional no job `build` do `ci.yml` para demonstrar o fluxo de identificação e correção de falhas em pipelines de CI/CD.

**Erro inserido:**
```yaml
- name: Simulate build failure
  run: exit 1
```

### Como o erro foi identificado

1. Após o push do commit com o `exit 1`, a aba **Actions** do repositório no GitHub exibiu o workflow com ícone vermelho (falha).
2. Clicando na execução com falha, o **gráfico de jobs** mostrou o job `build` em vermelho, com os jobs dependentes (`package`, `deploy`) cancelados automaticamente.
3. Abrindo o job `build` e expandindo o step **"Simulate build failure"**, os logs exibiram:
   ```
   Run exit 1
   Error: Process completed with exit code 1.
   ```

### Ferramenta/interface utilizada

A interface utilizada foi a **aba Actions do GitHub** (`github.com/<owner>/<repo>/actions`), que oferece:
- Visão geral de todas as execuções com status (verde = sucesso, vermelho = falha)
- Gráfico de dependência entre jobs
- Logs detalhados por step dentro de cada job

### Como foi corrigido

O step com `exit 1` foi removido do arquivo `.github/workflows/ci.yml`, restaurando o job `build` ao comportamento correto. Um novo commit foi feito e empurrado para `main`, disparando uma nova execução do pipeline, que concluiu com sucesso.

---

## 👨‍💻 Autor

Rafael Takano - Desenvolvimento para DR3 TP1

## ⚡ Execução Automática vs Manual

### Diferenças de trigger

| Aspecto | Push automático | `workflow_dispatch` (manual) |
|---|---|---|
| **Trigger** | Evento de `push` para `main` com mudanças em `src/` | Botão "Run workflow" na aba Actions do GitHub |
| **Quem dispara** | Git — ocorre automaticamente a cada push | Desenvolvedor — escolha consciente |
| **Parâmetros** | Nenhum; usa valores padrão dos inputs | Formulário interativo permite configurar `run_tests` e `run_lint` |
| **Rastreabilidade** | Vinculado ao commit que gerou o push | Registrado com trigger `workflow_dispatch` nos logs |

### Flexibilidade dos parâmetros no modo manual

Ao executar via `workflow_dispatch`, o desenvolvedor pode:
- Desabilitar o lint (`run_lint: false`) para uma verificação rápida apenas dos testes
- Desabilitar os testes (`run_tests: false`) para validar somente a qualidade do código
- Combinações permitem execuções cirúrgicas, economizando tempo e minutos de runner

### Casos de uso de cada modo

**Push automático** é ideal para:
- Validar todo código que chega à branch principal
- Garantir que nenhuma mudança quebra o pipeline sem revisão
- Feedback contínuo integrado ao fluxo normal de desenvolvimento

**Execução manual (`workflow_dispatch`)** é ideal para:
- Re-executar o pipeline sem fazer um commit vazio
- Executar apenas parte do pipeline (ex.: só lint após ajuste de estilo)
- Testes exploratórios ou verificações pontuais sob demanda
- Situações onde o trigger automático não foi acionado (ex.: push fora de `src/`)

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais.

---
**Última atualização**: Fevereiro 2026
