## Este documento descreve a organização de pastas e arquivos do projeto, seguindo as convenções do Next.js com algumas adaptações para melhor manutenibilidade.

### 📂 Estrutura de pastas e arquivos

```
├── infra/
│   └── database/
│       ├── migrations/
│       │   └── example.ts
│       ├── scripts/
│       │   ├── genarate-migration.ts 
│       │   └── wait-for-database.ts
│       ├── data.souce.ts 
│       ├── Docker/
│       │   └── compose-example.yaml
│       └── scripts/
│           └── build-lambda.ts

├── src/
│   ├── app/
│   │   ├── criptography/
│   │   │   ├── bcrypt-hasher.ts
│   │   │   └── cryptography.module.ts
│   │   ├── database/
│   │   │   └── page.tsx
│   │   ├── http/
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   └── auth.module.ts
│   │   │   ├── diagnostics/
│   │   │   │   ├── diagnostics.controller.ts
│   │   │   │   ├── diagnostics.service.ts
│   │   │   │   └── diagnostics.module.ts
│   │   │   ├── patient-supports/
│   │   │   │   ├── patient-supports.controller.ts
│   │   │   │   ├── patient-supports.service.ts
│   │   │   │   └── patient-supports.module.ts
│   │   │   ├── patients/
│   │   │   │   ├── patients.controller.ts
│   │   │   │   ├── patients.service.ts
│   │   │   │   └── patients.module.ts
│   │   │   ├── users/
│   │   │   │   ├── users.controller.ts
│   │   │   │   ├── users.service.ts
│   │   │   │   └── users.module.ts
│   │   ├── app.controller.ts
│   │   ├── app.module.ts
│   │   ├── app.service.ts
│   │   ├── app.ts   
│   │   ├── lambda.ts 
│   │   ├── local.ts 
│   │   ├── main.ts 
│
│   ├── domain/
│   │   ├── criptography/
│   │   │   └── hasher.ts
│   │   ├── entities/
│   │   │   └── all-Entities.ts
│   │   ├── env/
│   │   │   ├── env.module.ts
│   │   │   ├── env.service.ts
│   │   │   └── env.ts
│   │   └── utils/
│   │       ├── brazilian-states.ts
│   │       ├── http.exception.filter.ts
│   │       └── validate.dto.ts
│
├── test/ 
│   ├── brazilian-states.ts  
│   └── jest-e2e.json
```

### 📁 Estrutura de Pastas e Descrição
## infra/
Diretório que concentra toda a infraestrutura do projeto, como banco de dados, scripts e containers Docker.

## infra/database/
Gerencia a camada de persistência de dados da aplicação.

## migrations/
Contém os arquivos de migração do banco de dados, responsáveis por criar, alterar ou remover estruturas de tabelas.

example.ts: Exemplo de script de migração.

## scripts/
Scripts auxiliares para automação e suporte ao ambiente de banco de dados.

genarate-migration.ts: Gera automaticamente arquivos de migração.

wait-for-database.ts: Script que aguarda a inicialização completa do banco de dados.

## Docker/
Configurações de containers Docker.

compose-example.yaml: Arquivo de exemplo do Docker Compose para subir o banco e serviços relacionados.

data.souce.ts
Arquivo de configuração da fonte de dados (DataSource) utilizada pelo ORM (Ex: TypeORM ou Prisma).

scripts/build-lambda.ts
Script de build voltado para deployment em ambiente serverless, como AWS Lambda.

## src/
Diretório principal do código-fonte da aplicação.

## src/app/
Camada de aplicação que integra os módulos do domínio com controladores e serviços.

## criptography/
Implementações de criptografia da aplicação.

bcrypt-hasher.ts: Hasher com algoritmo Bcrypt.

cryptography.module.ts: Módulo de injeção de dependência para criptografia.

## database/
Interfaces e acesso a dados diretos para reuso em controladores.

page.tsx: Exemplo de acesso ou exibição de dados.

## http/
Camada responsável pelos endpoints da aplicação, organizados por domínio.

## auth/
Módulo de autenticação.

auth.controller.ts: Lida com requisições HTTP de autenticação.

auth.service.ts: Contém a lógica de autenticação.

auth.module.ts: Módulo que organiza o domínio de autenticação.

## diagnostics/
Funcionalidades relacionadas a diagnósticos médicos.

diagnostics.controller.ts, diagnostics.service.ts, diagnostics.module.ts: Organização padrão em controller, service e module.

## patient-supports/
Funcionalidade de apoio ao paciente.

Organização padrão (controller, service, module).

## patients/
Domínio de pacientes.

Organização padrão (controller, service, module).

## users/
Domínio de usuários do sistema.

Organização padrão (controller, service, module).

Arquivos principais:
app.controller.ts, app.module.ts, app.service.ts: Arquivos principais da configuração da aplicação.

main.ts: Ponto de entrada padrão da aplicação NestJS.

app.ts, lambda.ts, local.ts: Entrypoints alternativos para execução em diferentes ambientes (ex: serverless ou local).

## src/domain/
Contém as regras de negócio, entidades e contratos do sistema.

## criptography/
Contrato (interface) de abstração de serviços de criptografia.

hasher.ts: Interface usada para implementar qualquer tipo de hash.

## entities/
Entidades principais do domínio da aplicação.

all-Entities.ts: Define e exporta todas as entidades utilizadas.

## env/
Módulo de gerenciamento das variáveis de ambiente.

env.module.ts: Módulo de injeção.

env.service.ts: Serviço que acessa variáveis de ambiente.

env.ts: Define e valida as variáveis necessárias para o ambiente.

## utils/
Utilitários e helpers que dão suporte ao domínio.

brazilian-states.ts: Lista dos estados do Brasil.

http.exception.filter.ts: Filtro global de exceções HTTP.

validate.dto.ts: Função genérica para validação de DTOs.

## test/
Contém os arquivos e scripts de teste.

brazilian-states.ts
Arquivo de teste específico para verificar a consistência da lista de estados.

jest-e2e.json
Configuração do Jest para testes de ponta a ponta (end-to-end).

🏷 Convenções Importantes
Pastas e arquivos em kebab-case;

Pastas de domínio e rotas em português para facilitar a leitura do time;

Componentes e classes em PascalCase;

Interfaces e tipos globais em src/domain ou src/types;

Organização por contexto: cada funcionalidade possui sua própria pasta com controller, service e module;

Evitar colocar lógica de negócio diretamente em controladores — use os services e domain.