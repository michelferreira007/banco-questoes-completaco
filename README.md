# QuestUEM - Banco de Questões UEM

## Descrição
QuestUEM é uma plataforma de estudos focada em questões da Universidade Estadual de Maringá (UEM). Esta é a versão mínima viável (MVP) que inclui as funcionalidades essenciais para comercialização.

## Funcionalidades Implementadas

### ✅ Funcionalidades Essenciais (MVP)
- **Banco de Questões**: Sistema completo com questões de múltipla escolha
- **Filtragem**: Filtros por ano, matéria e tipo de exame (PAS, Vestibular)
- **Interface Responsiva**: Design moderno e responsivo para desktop e mobile
- **Verificação de Respostas**: Sistema de correção automática com feedback
- **Explicações**: Exibição de explicações para as respostas corretas
- **Navegação**: Sistema de navegação entre questões
- **API RESTful**: Backend completo com endpoints para questões e filtros

### 🎯 Dados de Exemplo
O sistema inclui 5 questões de exemplo das seguintes matérias:
- Matemática (Álgebra)
- Português (Gramática)
- História (Brasil Colonial)
- Física (Mecânica)
- Química (Química Orgânica)

## Tecnologias Utilizadas

### Backend
- **Flask**: Framework web Python
- **SQLAlchemy**: ORM para banco de dados
- **SQLite**: Banco de dados
- **Flask-CORS**: Suporte a CORS para integração frontend/backend

### Frontend
- **HTML5/CSS3/JavaScript**: Interface moderna e responsiva
- **Design Responsivo**: Compatível com desktop e mobile
- **Gradientes e Animações**: Interface visual atrativa

## Estrutura do Projeto

```
questuem-backend/
├── src/
│   ├── models/
│   │   ├── user.py          # Modelo de usuário
│   │   └── question.py      # Modelo de questões
│   ├── routes/
│   │   ├── user.py          # Rotas de usuário
│   │   └── question.py      # Rotas de questões
│   ├── static/
│   │   └── index.html       # Interface frontend
│   ├── database/
│   │   └── app.db          # Banco de dados SQLite
│   ├── main.py             # Aplicação principal
│   └── seed_data.py        # Script para popular dados
├── venv/                   # Ambiente virtual Python
└── requirements.txt        # Dependências Python
```

## Como Executar

### 1. Ativar o ambiente virtual
```bash
cd questuem-backend
source venv/bin/activate
```

### 2. Instalar dependências
```bash
pip install -r requirements.txt
```

### 3. Executar a aplicação
```bash
python src/main.py
```

### 4. Acessar no navegador
```
http://localhost:5000
```

## API Endpoints

### Questões
- `GET /api/questions` - Lista questões (com filtros opcionais)
- `GET /api/questions/<id>` - Busca questão específica
- `POST /api/questions` - Cria nova questão
- `POST /api/check-answer` - Verifica resposta

### Filtros
- `GET /api/filters` - Retorna filtros disponíveis (anos, matérias, tipos)

### Parâmetros de Filtro
- `year`: Filtrar por ano
- `subject`: Filtrar por matéria
- `exam_type`: Filtrar por tipo de exame

## Próximos Passos para Expansão

### Funcionalidades Futuras (Não incluídas no MVP)
- Sistema de usuários e autenticação
- Salvamento de progresso
- Explicações com IA
- Divisão de PAS por etapas
- Questões em inglês/espanhol
- Suporte a imagens e textos longos
- Sistema de gamificação
- Comentários dos usuários
- Integração com Mercado Pago

### Expansão do Banco de Dados
- Importação automática de questões do site da UEM
- Categorização mais detalhada por conteúdo
- Histórico de desempenho dos usuários

## Comercialização

### Modelo de Negócio Sugerido
1. **Freemium**: Acesso limitado gratuito + assinatura premium
2. **Integração com Mercado Pago**: Sistema de pagamento já planejado
3. **Deploy**: Pronto para deploy no Render ou similar

### Vantagens Competitivas
- Foco específico na UEM
- Interface moderna e responsiva
- Sistema de filtros eficiente
- Arquitetura escalável

## Contato e Suporte
Este MVP está pronto para uso e pode ser expandido conforme necessário. A arquitetura permite fácil adição de novas funcionalidades e integração com sistemas de pagamento.

