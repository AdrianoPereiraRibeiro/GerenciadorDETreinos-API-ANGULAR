# Gerenciador de Treinos

## 1) Problema
Alunos de academias recebem planos de treino em papel, que se perdem facilmente e não registram a evolução.  
Isso causa **falta de acompanhamento do progresso**, **desmotivação** e **dificuldade para o professor ajustar treinos**.  

No início, o foco será em **alunos e professores da academia**, com o objetivo de **digitalizar o treino e permitir acompanhamento simples**.  

---

## 2) Atores e Decisores
- **Usuários principais:** alunos, professores de educação física  
- **Decisores:** professores de educação física  

---

## 3) Casos de uso
- **Todos:** logar/deslogar, manter dados cadastrais  
- **Professor:** manter treinos (inserir, mostrar, editar, remover), acompanhar evolução dos alunos  
- **Aluno:** consultar treino, registrar treino realizado, visualizar histórico  

---

## 4) Limites e Suposições
- **Limites:** entrega final até 2025-11-30; rodar em C# e SQL server; sem uso de serviços pagos  
- **Suposições:** acesso à internet na academia; computadores com windows instalado;  


---

## 5) Hipóteses + Validação
- **H-Valor:** Se o aluno puder visualizar e registrar treinos online, então terá **mais motivação** e registrará **≥80% dos treinos na plataforma**.  
  - *Validação (valor):* teste com 5 alunos; sucesso se pelo menos 4 conseguirem registrar treino sem ajuda.  

- **H-Viabilidade:** Com aplicação C# , cadastrar e listar treinos é prático.  
  - *Validação (viabilidade):* medir no protótipo com 30 ações; meta: ≥27 ações concluídas em até 2s.  

---

## 6) Fluxo Principal e Primeira Fatia
**Fluxo principal:**  
1. Professor cria treino  
2. Sistema salva treino no banco  
3. Aluno acessa treino  
4. Aluno registra treino feito  
5. Professor acompanha histórico  

**Primeira fatia vertical (MVP):**  
- Login simples  
- Professor cadastrar treino  
- Aluno visualizar treino  

**Critérios de aceite:**  
- Treino cadastrado aparece na lista do aluno  
- Login diferencia aluno de professor  

---

## 7) Esboços de Telas (wireframes)
- Tela de login  
- Tela do aluno (lista de treinos + botão “Registrar feito”)  
- Tela do professor (CRUD de treinos + relatório simples de evolução)  



---

## 8) Tecnologias

### 8.1 Aplicação Desktop
- **Interface:** Console 
- **Banco de dados local:** SQL Server
 

### 8.2 Versão Web
- **Front-end:** HTML/CSS/JS ou Angular
- **Back-end:** C#
- **Banco:** SQL Server

---

## 9) Plano de Dados (Dia 0)

### 9.1 Entidades
- **Usuario** — pessoa que acessa o sistema (aluno ou professor)  
- **Treino** — plano de exercícios criado pelo professor  
- **RegistroTreino** — marcação de treino realizado pelo aluno  

### 9.2 Campos por entidade

#### Usuario
| Campo           | Tipo                          | Obrigatório | Exemplo            |
|-----------------|-------------------------------|-------------|--------------------|
| id              | número                        | sim         | 1                  |
| nome            | texto                         | sim         | "Carlos Silva"     |
| email           | texto                         | sim (único) | "carlos@ex.com"    |
| senha_hash      | texto                         | sim         | "$2a$10$..."       |
| papel           | número (0=aluno, 1=professor) | sim         | 0                  |
| dataCriacao     | data/hora                     | sim         | 2025-08-25 14:30   |
| dataAtualizacao | data/hora                     | sim         | 2025-08-25 15:10   |

#### Treino
| Campo           | Tipo        | Obrigatório | Exemplo                 |
|-----------------|-------------|-------------|-------------------------|
| id              | número      | sim         | 2                       |
| professor_id    | número (fk) | sim         | 1                       |
| aluno_id        | número (fk) | sim         | 7                       |
| descricao       | texto       | sim         | "Treino A - Peito/Tríceps" |
| dataCriacao     | data/hora   | sim         | 2025-08-25 14:35        |
| dataAtualizacao | data/hora   | sim         | 2025-08-25 14:50        |

#### RegistroTreino
| Campo           | Tipo        | Obrigatório | Exemplo                 |
|-----------------|-------------|-------------|-------------------------|
| id              | número      | sim         | 5                       |
| treino_id       | número (fk) | sim         | 2                       |
| aluno_id        | número (fk) | sim         | 7                       |
| dataRegistro    | data/hora   | sim         | 2025-08-26 10:20        |
| status          | char        | sim         | 'F' (feito)             |

### 9.3 Relações entre entidades
- Um **Usuario** pode ser professor ou aluno  
- Um **Professor (Usuario)** cria muitos **Treinos** (1→N)  
- Um **Aluno (Usuario)** recebe muitos **Treinos** (1→N)  
- Um **Treino** pode ter muitos **RegistrosTreino** (1→N)  
- Um **RegistroTreino** pertence a um **Treino** e a um **Aluno** (N→1)  

---
