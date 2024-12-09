
# # **Wiki do PopCorn AI** 🎥🍿

Bem-vindo à Wiki oficial do **PopCorn AI**! Aqui você encontrará informações detalhadas sobre o projeto, incluindo sua visão geral, modelos de dados, guia de desenvolvimento, funcionalidades e muito mais.

---

## 📚 **Índice**
1. [[Introdução](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#introdu%C3%A7%C3%A3o)](#introdução)
2. [[Estrutura de Modelos](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#estrutura-de-modelos)](#estrutura-de-modelos)
3. [[Funcionalidades](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#funcionalidades)](#funcionalidades)
4. [[Guia de Configuração](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#guia-de-configura%C3%A7%C3%A3o)](#guia-de-configuração)
   - Backend (Django)
   - Frontend (Next.js)
5. [[Seed do Banco de Dados](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#seed-do-banco-de-dados)](#seed-do-banco-de-dados)
6. [[Contribuindo com o Projeto](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#contribuindo-com-o-projeto)](#contribuindo-com-o-projeto)
7. [[Contato](https://chatgpt.com/c/67546e45-366c-8011-a13d-b7b1305f2bdf#contato)](#contato)

---

## 📖 **Introdução**
**PopCorn AI** é uma plataforma de recomendação de filmes personalizada, projetada para conectar os usuários a filmes de seu interesse com base em suas avaliações e preferências. O backend utiliza Django e Django REST Framework, enquanto o frontend foi projetado para ser desenvolvido com Next.js e React.

---

## 🏛 **Estrutura de Modelos**

### **1. Usuário (`User`)**
Armazena informações sobre os usuários registrados.  
**Campos principais:**
- `username`
- `email`
- `password`
- Relacionamento: Um para muitos com `Rating`.

---

### **2. Gênero (`Genre`)**
Representa os gêneros dos filmes.  
**Campos principais:**
- `name` (nome único)
- Relacionamento: Muitos para muitos com `Movie`.

---

### **3. Filme (`Movie`)**
Armazena dados dos filmes disponíveis.  
**Campos principais:**
- `title`, `description`, `release_date`, `duration`, `image_url`
- Relacionamento: Muitos para muitos com `Genre`.

---

### **4. Avaliação (`Rating`)**
Registro das avaliações feitas pelos usuários.  
**Campos principais:**
- `user` (relacionamento com `User`)
- `movie` (relacionamento com `Movie`)
- `rating` (nota), `review` (comentário opcional)
- Restrições: `user` e `movie` são únicos juntos.

---

### **5. Preferência (`Preference`)**
Representa as preferências de gênero do usuário.  
**Campos principais:**
- `user`, `genre`, `preference_type` (`favorito` ou `evitar`).

---

## 🚀 **Funcionalidades**

1. **Recomendações Personalizadas:** Baseadas em avaliações e preferências do usuário.
2. **Busca e Filtros:** Por título, gênero, data de lançamento, entre outros.
3. **Sistema de Avaliação:** Permite classificar e comentar sobre filmes.
4. **Configuração de Preferências:** Usuários podem marcar gêneros como favoritos ou evitados.

---

## 🛠️ **Guia de Configuração**

### **Configuração do Backend (Django)**

1. Clone o repositório:
   ```bash
   git clone https://github.com/francemy/PopCorn_AI.git
   cd PopCorn_AI/backend
   ```

2. Crie e ative o ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/MacOS
   venv\Scripts\activate     # Windows
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Realize as migrações e inicie o servidor:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

---

### **Configuração do Frontend (Next.js)**

1. Navegue até o diretório do frontend:
   ```bash
   cd ../frontend
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```

4. Acesse a aplicação em `http://localhost:3000`.

---

## 🌱 **Seed do Banco de Dados**

Popule o banco de dados com dados iniciais utilizando o comando `seed`:

1. Rode o comando:
   ```bash
   python manage.py seed
   ```

2. **Dados inseridos:**
   - Gêneros padrão (Ação, Comédia, Drama, etc.).
   - Filmes fictícios para testes.

---

## 💻 **Contribuindo com o Projeto**

### Passos para Contribuir:
1. Faça um fork do repositório.
2. Crie uma branch para a funcionalidade/bug:
   ```bash
   git checkout -b minha-feature
   ```

3. Faça as alterações, teste localmente e envie um Pull Request.

---

## 📧 **Contato**

- **Autor:** Francemy Eduardo Sebastião  
  🌍 Luanda, Angola  
  📧 [[francemysebastiaofrancemy@gmail.com](mailto:francemysebastiaofrancemy@gmail.com)](mailto:francemysebastiaofrancemy@gmail.com)  
  🔗 [[GitHub](https://github.com/francemy)](https://github.com/francemy)

Sinta-se à vontade para contribuir ou relatar problemas!