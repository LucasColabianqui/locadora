# 🏢 LOCADORA - Car Rental System

Sistema de gerenciamento de locadora de carros. Plataforma completa para aluguel de veículos com autenticação, gestão de clientes, veículos e locações.

---

## 📸 Telas

| Login | Dashboard |
|---|---|
| ![Login](docs/screenshots/01-login.jpeg) | ![Dashboard](docs/screenshots/02-dashboard.jpeg) |
| **Clientes** | **Veículos** |
| ![Clientes](docs/screenshots/03-clientes.jpeg) | ![Veículos](docs/screenshots/04-veiculos.jpeg) |
| **Nova locação** | **Relatórios** |
| ![Nova locação](docs/screenshots/05-nova-locacao.jpeg) | ![Relatórios](docs/screenshots/06-relatorios.jpeg) |

### Diagrama de classes

![Diagrama de classes](docs/diagrama-de-classes.jpeg)

---

## 🏗️ Arquitetura

### Visão Geral

```
┌─────────────────────────────┐
│   Frontend (React + TS)     │ ← Aplicação web
│   - Pages                   │
│   - Components              │
│   - Services (API calls)    │
└────────────────┬────────────┘
                 │ HTTP/REST
                 ▼
┌─────────────────────────────┐
│   Backend (NestJS + TS)     │ ← API REST
│   - Controllers             │
│   - Services                │
│   - Entities (TypeORM)      │
└────────────────┬────────────┘
                 │ SQL/ORM
                 ▼
┌─────────────────────────────┐
│   Database (PostgreSQL)     │ ← Dados
│   - Tables/Entities         │
│   - Relationships           │
│   - Queries                 │
└─────────────────────────────┘
```

### 3 Camadas Principais

1. **Frontend (apresentação)** - React + TypeScript
   - Componentes visuais
   - Páginas e rotas
   - Serviço de API

2. **Backend (lógica)** - NestJS + TypeScript
   - Controllers (endpoints HTTP)
   - Services (lógica de negócio)
   - Repositórios (acesso a dados)

3. **Database (persistência)** - PostgreSQL
   - Tabelas
   - Relacionamentos
   - Indíces

---

## 📁 Estrutura do Projeto

```
locadora/
├── backend/                    # API NestJS
│   ├── src/
│   │   ├── main.ts             # Ponto de entrada
│   │   ├── app.module.ts       # Módulo raiz
│   │   ├── app.controller.ts   # Controller raiz
│   │   ├── app.service.ts      # Service raiz
│   │   │
│   │   ├── auth/               # Autenticação
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── jwt.strategy.ts
│   │   │   └── jwt-auth.guard.ts
│   │   │
│   │   ├── clientes/           # CRUD Clientes
│   │   │   ├── clientes.module.ts
│   │   │   ├── clientes.controller.ts
│   │   │   ├── clientes.service.ts
│   │   │   ├── cliente.entity.ts
│   │   │   └── clientes.repository.ts
│   │   │
│   │   ├── veiculos/           # CRUD Veículos
│   │   │   ├── veiculos.module.ts
│   │   │   ├── veiculos.controller.ts
│   │   │   ├── veiculos.service.ts
│   │   │   └── veiculo.entity.ts
│   │   │
│   │   ├── locacoes/           # CRUD Locações
│   │   │   ├── locacoes.module.ts
│   │   │   ├── locacoes.controller.ts
│   │   │   ├── locacoes.service.ts
│   │   │   └── locacao.entity.ts
│   │   │
│   │   ├── funcionario/        # Funcionários
│   │   │   ├── funcionario.module.ts
│   │   │   ├── funcionario.controller.ts
│   │   │   ├── funcionario.service.ts
│   │   │   └── funcionario.entity.ts
│   │   │
│   │   ├── categoria/          # Categorias de Veículos
│   │   │   ├── categoria.module.ts
│   │   │   ├── categoria.controller.ts
│   │   │   ├── categoria.service.ts
│   │   │   └── categoria.entity.ts
│   │   │
│   │   ├── common/             # Utilitários compartilhados
│   │   │   ├── filters/        # Exception filters
│   │   │   ├── logger/         # Logger customizado
│   │   │   ├── utils/          # Funções utilitárias
│   │   │   └── validators/     # Validadores customizados
│   │   │
│   │   └── domain/             # Domain-driven design
│   │       ├── clientes/
│   │       ├── errors/
│   │       └── ...
│   │
│   ├── test/                   # Testes E2E
│   ├── package.json            # Dependências
│   └── tsconfig.json           # Config TypeScript
│
├── frontend/                   # App React
│   ├── src/
│   │   ├── index.tsx           # Ponto de entrada
│   │   ├── App.tsx             # Componente raiz
│   │   │
│   │   ├── pages/              # Páginas (rotas)
│   │   │   ├── Login.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Clientes.tsx
│   │   │   ├── Veiculos.tsx
│   │   │   ├── Locacoes.tsx
│   │   │   └── Relatorios.tsx
│   │   │
│   │   ├── components/         # Componentes reutilizáveis
│   │   │   ├── Layout.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Form.tsx
│   │   │   └── ...
│   │   │
│   │   ├── services/           # Serviços
│   │   │   ├── api.ts          # Cliente Axios
│   │   │   └── auth.ts         # Funções de autenticação
│   │   │
│   │   ├── hooks/              # Custom React Hooks
│   │   ├── context/            # Context API
│   │   ├── types/              # TypeScript types
│   │   └── utils/              # Funções utilitárias
│   │
│   ├── public/                 # Arquivos estáticos
│   ├── package.json
│   └── tsconfig.json
│
├── README.md                   # Este arquivo
├── QUICK_START_FINAL.md        # Como executar
└── SETUP_BANCO_DADOS.md        # Setup do banco de dados
```

---

## 🔄 Como o Código Funciona

### 1. Backend - Fluxo de uma Requisição

```javascript
// 1. Cliente HTTP faz requisição
GET /clientes

↓

// 2. NestJS roteia para Controller
ClientesController.findAll()

↓

// 3. Controller chama Service
ClientesService.findAll()

↓

// 4. Service acessa Database (Repository/Entity)
ClienteRepository.find()

↓

// 5. PostgreSQL retorna dados
SELECT * FROM cliente

↓

// 6. Service formata resposta
return clientes[]

↓

// 7. Controller retorna JSON
@Get()
async findAll() {
  return this.clientesService.findAll();
}

↓

// 8. Cliente recebe JSON
{ clientes: [...] }
```

### 2. Estrutura de um Módulo NestJS

Cada módulo (Clientes, Veículos, Locações) segue este padrão:

```
modulo.module.ts
├── @Module({
│   ├── imports: [outras dependências]
│   ├── controllers: [ModuloController]
│   ├── providers: [ModuloService]
│   └── exports: [ModuloService]
├── Registra o módulo no AppModule
└── Torna tudo disponível para usar
```

### 3. Entidade (Entity)

Define a estrutura de uma tabela do banco:

```typescript
@Entity('cliente')
export class ClienteEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  nome: string;

  @Column({ unique: true })
  cpf: string;

  @OneToMany(() => LocacaoEntity, locacao => locacao.cliente)
  locacoes: LocacaoEntity[];
}
```

### 4. Service (Lógica de Negócio)

Contém toda a lógica:

```typescript
@Injectable()
export class ClientesService {
  constructor(
    @InjectRepository(ClienteEntity)
    private clienteRepository: Repository<ClienteEntity>
  ) {}

  async findAll() {
    return this.clienteRepository.find();
  }

  async create(createClienteDto: CreateClienteDto) {
    const cliente = this.clienteRepository.create(createClienteDto);
    return this.clienteRepository.save(cliente);
  }
}
```

### 5. Controller (Endpoints HTTP)

Expõe os endpoints da API:

```typescript
@Controller('clientes')
export class ClientesController {
  constructor(private clientesService: ClientesService) {}

  @Get()
  findAll() {
    return this.clientesService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.clientesService.findOne(+id);
  }

  @Post()
  create(@Body() createClienteDto: CreateClienteDto) {
    return this.clientesService.create(createClienteDto);
  }

  @Put(':id')
  update(@Param('id') id: string, @Body() updateClienteDto: UpdateClienteDto) {
    return this.clientesService.update(+id, updateClienteDto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.clientesService.remove(+id);
  }
}
```

### 6. Frontend - React Component

```typescript
export function Clientes() {
  const [clientes, setClientes] = useState<Cliente[]>([]);

  useEffect(() => {
    // 1. Chamar API
    api.get('/clientes')
      .then(response => setClientes(response.data))
      .catch(error => console.error(error));
  }, []); // Executa uma vez ao montar

  return (
    <div>
      <h1>Clientes</h1>
      {/* 2. Renderizar dados */}
      {clientes.map(cliente => (
        <div key={cliente.id}>{cliente.nome}</div>
      ))}
    </div>
  );
}
```

---

## 📊 Fluxo de Dados

### Fluxo Completo: Criar um Cliente

```
┌─────────────────────────────────────────────────────────────┐
│ 1. FRONTEND - Usuário preenche formulário                   │
│    nome: "João Silva"                                        │
│    cpf: "123.456.789-00"                                     │
│    email: "joao@email.com"                                   │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. FRONTEND - Envia POST /clientes                           │
│    axios.post('/clientes', {nome, cpf, email})             │
│    Headers: { 'Content-Type': 'application/json' }          │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. BACKEND - ClientesController.create()                    │
│    @Post()                                                   │
│    create(@Body() createClienteDto: CreateClienteDto)       │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. BACKEND - ClientesService.create()                       │
│    - Validar CPF                                             │
│    - Verificar se CPF existe                                │
│    - Criar instância                                         │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. BACKEND - Repository.save()                              │
│    clienteRepository.save(cliente)                           │
│    TypeORM converte para SQL                                 │
└────────────────────┬────────────────────────────────────────┘
                     │ SQL
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. DATABASE - PostgreSQL                                     │
│    INSERT INTO cliente (nome, cpf, email)                   │
│    VALUES ('João Silva', '123...', 'joao@...')              │
│                                                               │
│    Retorna: { id: 1, nome: 'João Silva', ... }             │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. BACKEND - Service retorna Cliente criado                 │
│    { id: 1, nome: 'João Silva', cpf: '...', email: '...' } │
└────────────────────┬────────────────────────────────────────┘
                     │ JSON
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 8. FRONTEND - Recebe resposta                              │
│    response.data = { id: 1, nome: 'João Silva', ... }      │
│    Atualiza lista de clientes                               │
│    Re-renderiza componente                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔗 Como Cada Arquivo se Interliga

### 1. Clientes Module

```
clientes.module.ts
├── imports: [TypeOrmModule.forFeature([ClienteEntity])]
├── controllers: [ClientesController]
└── providers: [ClientesService, ClienteRepository]

        ↓

clientes.controller.ts
├── Recebe requisições HTTP
├── Chama ClientesService
└── Retorna JSON

        ↓

clientes.service.ts
├── Contém lógica de negócio
├── Usa ClienteRepository
└── Valida dados

        ↓

cliente.repository.ts
├── Estende Repository<ClienteEntity>
├── Query builder
└── Métodos customizados

        ↓

cliente.entity.ts
├── @Entity('cliente')
├── Define colunas (@Column)
├── Define relacionamentos (@OneToMany, @ManyToOne)
└── TypeORM cria tabela automaticamente
```

### 2. Relacionamentos entre Entidades

```
ClienteEntity
    ↓ (OneToMany)
    ├─ LocacaoEntity
         ↓ (ManyToOne)
         └─ VeiculoEntity

Estrutura:
- Um Cliente pode ter muitas Locações
- Uma Locação pertence a um Cliente e um Veículo
- Um Veículo pode estar em muitas Locações
- Uma Locação pertence a uma Categoria (via Veículo)
```

### 3. Auth Flow

```
auth.controller.ts
└─ /auth/login (POST)
   └─ /auth/register (POST)

        ↓

auth.service.ts
├─ Verifica email/senha
├─ Gera JWT token
└─ Retorna token

        ↓

jwt.strategy.ts
├─ Strategy para validar token
└─ Extrai usuário do token

        ↓

jwt-auth.guard.ts
├─ Guard para proteger rotas
├─ Valida se tem token
└─ Só deixa passar com token válido

        ↓

@UseGuards(JwtAuthGuard)
@Get('/perfil')  ← Rota protegida
```

---

## 🎯 Módulos Principais

### 1. **Clientes**
- **Entity**: Dados do cliente (id, nome, cpf, email, cnh)
- **Controller**: POST/GET/PUT/DELETE /clientes
- **Service**: CRUD operations
- **Relacionamento**: OneToMany com Locações

### 2. **Veículos**
- **Entity**: Dados do veículo (id, placa, marca, modelo, status)
- **Controller**: POST/GET/PUT/DELETE /veiculos
- **Service**: CRUD + validação de disponibilidade
- **Relacionamento**: OneToMany com Locações, ManyToOne com Categoria

### 3. **Locações**
- **Entity**: Aluguel (id, cliente_id, veiculo_id, data_inicio, data_fim)
- **Controller**: POST/GET/PUT/DELETE /locacoes
- **Service**: CRUD + lógica de cálculo de preço
- **Relacionamento**: ManyToOne com Cliente e Veículo

### 4. **Autenticação**
- **Strategy**: JWT (JSON Web Tokens)
- **Guard**: JwtAuthGuard para proteger rotas
- **Endpoints**: POST /auth/login e /auth/register

### 5. **Categorias**
- **Entity**: Tipos de veículos (economia, executivo, luxo, etc)
- **Service**: CRUD de categorias
- **Relacionamento**: OneToMany com Veículos

### 6. **Funcionários**
- **Entity**: Dados do funcionário (id, nome, cpf, cargo)
- **Service**: CRUD de funcionários
- **Sem relacionamentos** com outras entidades

---

## 🚀 Como Executar

### Backend

```bash
cd backend
npm install
npm run start:dev
```

Será iniciado em `http://localhost:3000`

### Frontend

```bash
cd frontend
npm install
npm start
```

Será iniciado em `http://localhost:3000` (React dev server)

### Banco de Dados

Ver [SETUP_BANCO_DADOS.md](./SETUP_BANCO_DADOS.md) para configurar PostgreSQL

### Testes

```bash
cd backend
npm test              # Testes unitários
npm run test:e2e     # Testes integração
```

---

## 🔑 Variáveis de Ambiente

Criar `.env` no backend:

```
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=seu_password
DATABASE_NAME=locadora

JWT_SECRET=sua_chave_secreta_aqui
JWT_EXPIRES_IN=24h
```

---

## 📝 Endpoints da API

### Clientes

```
GET     /clientes              # Listar todos
POST    /clientes              # Criar novo
GET     /clientes/:id          # Buscar um
PUT     /clientes/:id          # Atualizar
DELETE  /clientes/:id          # Deletar
```

### Veículos

```
GET     /veiculos              # Listar todos
POST    /veiculos              # Criar novo
GET     /veiculos/:id          # Buscar um
PUT     /veiculos/:id          # Atualizar
DELETE  /veiculos/:id          # Deletar
```

### Locações

```
GET     /locacoes              # Listar todas
POST    /locacoes              # Criar nova
GET     /locacoes/:id          # Buscar uma
PUT     /locacoes/:id          # Atualizar
DELETE  /locacoes/:id          # Deletar
```

### Autenticação

```
POST    /auth/register         # Registrar usuário
POST    /auth/login            # Fazer login
GET     /auth/perfil           # Ver perfil (protegido)
```

---

## 🛠️ Tecnologias Utilizadas

- **Backend**: NestJS 10, TypeScript, TypeORM
- **Frontend**: React 18, TypeScript, Axios
- **Database**: PostgreSQL
- **Autenticação**: JWT (JSON Web Tokens)
- **Validação**: class-validator, class-transformer
- **Testing**: Jest

---

## 📚 Estrutura de Arquivos Chave

### Backend

- `main.ts` → Inicializa aplicação NestJS
- `app.module.ts` → Módulo raiz que importa todos os outros
- `*.module.ts` → Define módulo e suas dependências
- `*.controller.ts` → Define endpoints HTTP
- `*.service.ts` → Contém lógica de negócio
- `*.entity.ts` → Define modelo de dados (tabela)
- `*.repository.ts` → Queries customizadas ao banco

### Frontend

- `index.tsx` → Ponto de entrada React
- `App.tsx` → Componente raiz com rotas
- `pages/*.tsx` → Páginas/Rotas
- `components/*.tsx` → Componentes reutilizáveis
- `services/api.ts` → Cliente HTTP (Axios)
- `types/*.ts` → Interfaces TypeScript

---

**Status**: ✅ 100% Operacional
**Última Atualização**: 18/03/2026
