# 📋 To-Do List em JavaScript

Este projeto é uma aplicação simples e intuitiva de **To-Do List**, desenvolvida utilizando **HTML, CSS e JavaScript puro**, com um diferencial importante:  
✔️ Todas as tarefas são **salvas automaticamente no LocalStorage**, permitindo que o usuário mantenha seus dados mesmo ao atualizar ou fechar a página.

---

## 🚀 Funcionalidades

- ➕ **Adicionar tarefas**  
  O usuário pode inserir novas tarefas rapidamente.

- ✏️ **Editar tarefas**  
  Permite atualizar o texto de qualquer tarefa já cadastrada.

- 🗑️ **Remover tarefas**  
  É possível excluir individualmente uma tarefa da lista.

- 💾 **Persistência com LocalStorage**  
  Todas as ações são salvas automaticamente no navegador:
  - Tarefas adicionadas permanecem na lista.
  - Edições são atualizadas no armazenamento local.
  - Remoções também sincronizam com o LocalStorage.

- ✔️ **Marcar tarefa como concluída** 
  Inclui estilos visuais diferenciados.

---

## 🧠 Tecnologias Utilizadas

- **HTML5** – Estrutura da aplicação  
- **CSS3** – Estilização e layout responsivo  
- **JavaScript (ES6+)** – Manipulação do DOM e lógica da aplicação  
- **LocalStorage** – Armazenamento local das tarefas

---

## 📂 Estrutura de Arquivos

📁 to-do-list/<br>
│<br>
├── 📁 assets/<br> 
│   ├── 📁 img/<br>
│   │   ├── bg.jpg<br>
│   │   └── favicon.ico<br>
│   ├── 📁 css/<br>
│   │   ├── reset.css<br>
│   │   └── styles.css<br>
│   └── 📁 js/<br>
│       └── scripts.js<br>
│<br>
└── index.html<br>


## 🧩 Lógica Principal (resumo)

- As tarefas são armazenadas como um array no **LocalStorage** usando `JSON.stringify()`.
- Ao carregar a página, esse array é recuperado com `JSON.parse()`.
- Toda vez que o usuário:
  - adiciona,
  - edita,
  - remove ou
  - marca como concluída  
  → a lista é atualizada tanto na interface quanto no LocalStorage.
